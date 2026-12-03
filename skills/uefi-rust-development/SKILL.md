---
name: uefi_rust_development
description: 'How to write UEFI apps in Rust (uefi crate): custom target, console I/O via system::with_stdin, keyboard input incl. held-key emulation via countdown arrays, timer events for frame pacing, GOP double buffering, stall/reset, boot vs runtime services, watchdog timer disable for long-running apps.'
tags:
- rust
- uefi
- keyboard-input
- timer-events
- double-buffering
- gop
- no-std-math
- watchdog
created_at: '2026-10-01T21:24:26.767329059+02:00'
---

---
name: uefi_rust_development
description: 'How to write UEFI apps in Rust (uefi crate): custom target, console I/O via system::with_stdin, keyboard input incl. held-key emulation via countdown arrays, timer events for frame pacing, GOP double buffering, stall/reset, boot vs runtime services, watchdog timer disable for long-running apps.'
tags:
- rust
- uefi
- keyboard-input
- timer-events
- double-buffering
- gop
- no-std-math
- watchdog
created_at: '2026-10-01T21:24:26.767329059+02:00'
---

## Watchdog timer: disable it for long-running UEFI apps (causes 5-minute reboots!)

Firmware arms a **300-second (5-minute) watchdog** before launching a UEFI image. The image must either exit boot services (load an OS) or disable the watchdog within that window — otherwise the firmware **resets the system**. Symptom: a UEFI app that runs indefinitely (game, kiosk, demo) reboots the machine after exactly ~5 minutes. Verified in the BrickShot breakout game: no `set_watchdog_timer` call anywhere → reboot at 300 s; adding the call fixed it.

Fix — at the very top of `main()`, right after `uefi::helpers::init()`:
```rust
// EFI_UNSUPPORTED (no watchdog present) is harmless and ignored.
if let Err(e) = boot::set_watchdog_timer(0, 0, None) {
    if e.status() != Status::UNSUPPORTED {
        return e.status();
    }
}
```
- `uefi::boot::set_watchdog_timer(timeout_in_seconds: usize, watchdog_code: u64, data: Option<&mut [u16]>) -> Result` — `(0, 0, None)` disables it.
- `watchdog_code` is only logged if the timer ever expires; 0 is conventional.
- If passing `Some(&mut [u16])` for `data`, the slice must be NUL-terminated (crate asserts).
- The countdown starts at image load, so disarm as early as possible — before opening protocols or entering the event loop.
- A `let _ = boot::set_watchdog_timer(0, 0, None);` one-liner also works (swallows all errors) but distinguishing UNSUPPORTED from real failure is better.

## Other boot/runtime helpers
- `uefi::boot::stall(Duration)` — busy-wait pause (avoid for frame pacing; use timer events). `Duration::new(secs, nanos)` or `from_millis`.
- `uefi::boot::close_event(event)` — takes `Event` by value (not `Copy`); only close events you created.
- `uefi::runtime::reset_system(...)` — reset/reboot; `uefi::boot::shutdown()` — power off.

## no_std game entity management (verified in a breakout game with power-ups)

### Fixed-size `Option` slot arrays instead of `Vec`
`no_std` has `alloc` (the uefi crate ships an allocator), but for a bounded entity count a fixed array of `Option<T>` is simpler and has no failure mode:
```rust
const MAX_BALLS: usize = 8;
balls: [Option<Ball>; MAX_BALLS],   // Ball: Copy
// iterate live ones: for ball in self.balls.iter().flatten() { ... }
// find a free slot: for slot in self.balls.iter_mut() { if slot.is_none() { *slot = Some(b); break; } }
// all gone: self.balls.iter().all(|b| b.is_none())
```
- Requires `T: Copy` for the take-out-by-value pattern (`let Some(mut d) = self.drops[i] else { continue };` — copies out, leaving `self` borrow-free while applying effects).
- `Option<T>` is `Copy` when `T` is, so `[None; N]` works as a reset.

### Disjoint borrows: physics as a free function, not a method
Per-entity physics that also mutates shared state (e.g. a ball destroying a brick) fights the borrow checker as a method — `self.balls[i].as_mut()` borrows `self.balls`, then `self.bricks` is a second borrow of `self`. Fix: make the step a **free function** taking disjoint borrows explicitly:
```rust
let step = {
    let Some(ball) = self.balls[i].as_mut() else { continue };
    step_ball(ball, self.width, self.height, self.paddle_x, self.paddle_w,
              paddle_top, grid_left, &mut self.bricks)   // two disjoint fields — fine
};  // borrow ends here; `self` fully usable again (spawn drops, decrement counters)
```
The block scopes the ball borrow; the function returns an event struct (`struct BallStep { lost: bool, brick: Option<usize> }`) so the caller reacts afterwards. This is the standard no-borrow-conflict pattern for multi-entity games.

### Randomness: xorshift32 (UEFI has no entropy source)
There is no RNG protocol for apps and no `std::time` clock; seed from something device-specific (e.g. screen resolution) and use xorshift32:
```rust
rng: (0x9E37_79B9 ^ (width as u32) ^ ((height as u32) << 16)) | 1,  // never 0!
fn rand(&mut self) -> u32 {
    let mut x = self.rng;
    x ^= x << 13; x ^= x >> 17; x ^= x << 5;
    self.rng = x; x
}
// percent roll: self.rand() % 100 < DROP_CHANCE
```
- State must never be 0 (xorshift gets stuck) — `| 1` guarantees it.
- Fine for gameplay variety; not for anything adversarial.

### Power-up/collectible pattern (breakout)
- Destroyed brick rolls a spawn chance; drop = colored square with a letter glyph (`G` grow / `S` shrink / `M` multiball), falls at constant speed, caught by AABB overlap with the paddle, discarded below the screen.
- Multiball: clone a live ball and rotate its velocity vector ±25° (`dx' = dx·cos a − dy·sin a`, `dy' = dx·sin a + dy·cos a`) — rotation preserves speed, so paddle bounce math stays consistent.
- Life is lost only when the **last** ball falls off (`balls.iter().all(|b| b.is_none())`), not per ball.
- Reset transient effects (paddle size, drops) on life loss and level clear; carry score/lives across levels.

### Paddle collision: crossing check, not overlap (fixes the "climbing ball" bug)
A naive AABB overlap + `ball.y = paddle_top - BALL_R` snap makes a ball arriving steeply from the side teleport *up* onto the paddle top and visibly climb it. Distinguish top hits from side entries by whether the bottom edge **crossed** the paddle top during this frame's move (position was already updated, so `bottom - dy` is the pre-move edge):
```rust
let bottom = ball.y + BALL_R;
if bottom >= paddle_top && bottom - ball.dy <= paddle_top {
    // top hit: snap up, bounce angle from hit offset
    ball.y = paddle_top - BALL_R;
    let hit = ((ball.x - paddle_x) / half_w).clamp(-0.95, 0.95);
    let angle = hit * 60.0_f32.to_radians();
    ball.dx = BALL_SPEED * math::sin(angle);
    ball.dy = -BALL_SPEED * math::cos(angle);
} else if bottom > paddle_top && bottom <= paddle_top + PADDLE_H {
    // side entry: reflect dx away from the paddle center; nudge a zero-dx
    // ball so it cannot fall straight through the paddle's side
    let min_dx = BALL_SPEED * 0.2;
    ball.dx = if ball.x < paddle_x { -ball.dx.abs().max(min_dx) } else { ball.dx.abs().max(min_dx) };
}
// below the paddle entirely: no branch fires, ball is lost (correct for breakout)
```
Gate the whole block on `ball.dy > 0.0` and the x-range; a ball below `paddle_top + PADDLE_H` must NOT re-collide.

### Minimum display size guard
Compute the playfield's hard minimum from the layout, not a guess: grid width = `COLS * (BRICK_W + GAP) - GAP` (e.g. 10×(64+6)−6 = 694 px). On narrower screens the outer brick columns render off-screen (drawing clips) and can never be hit — the level becomes unclearable. Reject the mode (`Status::UNSUPPORTED`) below that width; check height similarly (grid bottom + paddle zone + menu footer).

## Main menu / difficulty selection (verified in a UEFI breakout game)

### Menu as a game phase
Add `Phase::Menu` as the initial state; the game struct holds `menu_sel: usize`, `cursor_x/cursor_y: f32` and `quit: bool`. Entries are a const table pairing a label with an action payload:
```rust
const MENU_ITEMS: [(&str, Option<Difficulty>); 4] = [
    ("SIMPLE - 10 LIVES - BIG BAR", Some(Difficulty::Simple)),
    ("NORMAL - 5 LIVES", Some(Difficulty::Normal)),
    ("HARD - 3 LIVES - SMALL BAR", Some(Difficulty::Hard)),
    ("QUIT", None),
];
```
`primary_action()` (the shared click/space handler) dispatches on phase: menu → start game or set `quit`; game over → back to menu (keeps last selection highlighted). ESC in-game → menu; ESC in menu → quit. `wants_quit()` is polled by the main loop.

### Mouse needs both axes for menus
Gameplay only tracks x, but menus need y. Extend the pointer abstraction to return `(Option<(x, y)>, rel_dx, rel_dy, clicked)`; for `AbsolutePointer` scale both axes from `mode().absolute_min/max_x/y` (fall back to /32767 if the range is degenerate). Keep a **virtual cursor** (accumulated from relative deltas) and **draw it as a small dot** in the menu — with a PS/2 mouse the position is otherwise invisible and hover is guesswork.

### Input ordering pitfall
Process the click **after** `game.update()` in the frame: update refreshes the hover highlight from the current cursor position, so a fast move+click in the same frame still activates the intended entry. Clicking before updating can act on a stale selection.

### Hover vs. keyboard selection conflict (classic menu bug)
If hover re-selects the entry **every frame**, arrow-key selection appears dead: the key handler changes `menu_sel`, but the next frame's update snaps it back — and since rendering happens after update, the change is never even drawn. Worst case: the virtual cursor starts at the screen center, which is exactly inside an entry's hit box, so the menu is permanently stuck on that entry.
Fix — hover only takes over while the cursor actually moves (last input wins):
```rust
let moved = (mouse_x - self.cursor_x).abs() > 0.5 || (mouse_y - self.cursor_y).abs() > 0.5;
self.cursor_x = mouse_x; self.cursor_y = mouse_y;
if moved {
    if let Some(i) = self.menu_hit(mouse_x, mouse_y) { self.menu_sel = i; }
}
```
Also gate LEFT/RIGHT paddle steering on `!game.in_menu()` — otherwise held arrow keys push the cursor dot around and fight the UP/DOWN selection.

### Difficulty presets
Store the chosen `Difficulty` in the game struct; derive lives and base paddle width from it (`fn lives(self)`, `fn paddle_w(self)`). Reset paddle width to `self.difficulty.paddle_w()` (not a global constant) on life loss and level clear, so collectible effects reset to the *chosen* base size. Arrow UP/DOWN move the menu selection only in the menu phase — do not fall back to paddle movement (UP≠LEFT). Menu navigation methods should return `()` — nothing needs the "did the selection change" result.

## QEMU/OVMF testing notes
- Modern form for an absolute-pointer device: `-usb -device usb-tablet`. The legacy `-usbdevice tablet` still works but is old-style CLI (only its `audio`/`ccid` variants were formally removed, in QEMU 6.0).
- OVMF path varies by distro: Arch `/usr/share/edk2/x64/OVMF.4m.fd`, Debian/Ubuntu `/usr/share/OVMF/OVMF_CODE.fd` — make it overridable (`OVMF="${OVMF:-default}"`).
- Build/pack scripts: `set -euo pipefail` with sequential commands; don't rely on `cmd && if [ ... ]` chains (a skipped `if` returns 0, masking intent).
- **OVMF arms the watchdog too** — the 5-minute reboot reproduces in QEMU, so test long-running sessions there after applying the `set_watchdog_timer(0, 0, None)` fix.
