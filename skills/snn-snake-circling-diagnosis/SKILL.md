---
name: snn_snake_circling_diagnosis
description: 'Why the snakesim snake orbits endlessly (tail-chase legal+pinned, guard rotation lock, reward channel can''t punish) and the L1-L3 fix design — STATUS: L1 stagnation terminator + L2 tabu policy IMPLEMENTED and verified 2026-12-02 (104/104 tests); L3 (progress afferent, SNN reset) still open'
tags:
- snn
- snake
- circling
- stagnation
- danger-guard
- timeout
- fix-design
- rust
created_at: '2026-12-02T10:13:07.429826942+01:00'
---

# Snake "endless circling" diagnosis (session 2026-12-02, second question)

User asked how to fix "sometimes the snake turns in circles endless". Investigated via static recon + 3-arm GPU campaign. Companion to snn_snake_session2_training_vs_reflex and snn_snake_scenario.

## Why circling happens (mechanisms, exact refs)
1. **Tail-chase patrol is legal AND stable by design**: vacating-tail exemption (game.rs:315-337, "provably safe" doc), pinned by `tail_chase_loop_survives_until_timeout` — but in `snake/src/game.rs:798-829` (unit test, NOT tests/game.rs!). A curled snake patrols its 2x2 forever; only `max_steps` ends it.
2. **Rotation-lock**: readout guard (readout.rs:64-80) = argmax-over-SAFE directions + heading-biased tie-break ("keep heading when tied", readout.rs:74-76). On silent senses the heading wins every tick → 2x2/period-N rotation lock. No revisit memory anywhere; no reversal guard (neck = death, so guard must veto reverse each move → structurally favors 90° turns).
3. **Guard can entrench orbit**: food-best direction masked when approach cell reads dangerous; snake has no enclosure sense; food sensing is 4-bit quadrant only (game.rs:357-366, NO distance decay) → starvation never weakens the food stimulus.
4. **Learning CANNOT break an orbit**: plain-move windows have reward 0 → `window_reward_plan(0.0) = (0,0.0)` → zero amplitudes → weights bit-identical (pinned by `reward_zero_windows_leave_weights_bit_identical`). Even a -1 penalty is a gain-0 NO-OP: `1 + 1.0*(-1) = 0` (reward_k=1.0, train.rs:120-127). Fix must change termination or action selection, NOT the reward channel.
5. **No stagnation mechanism in the engine path** (grep-verified; only hits are doc prose). Timeout (max_steps=300, train.rs:631 feeds ONLY summary-counter slot 2, no penalty; serve_core.rs:452-453 "no penalty window") is the designed escape hatch.
6. **`DeathCause::Timeout => 2` = array index into `deaths[0usize;3]`** (train.rs:627-633, 717-719) — counter only.
7. **SNN state never resets**: no `reset` fn exists in snn/src; V/REFRAC/ADAPT/TRACE_PRE/POST persist across steps AND episodes (net built once, reused); homeostat ADAPT ∈ [0,0.5V] can flip argmax ties ≠ shutdown. Secondary factor only.
8. **KEY GAP — the UI already has the fix pattern**: web/main.js:18 `starveFactor: 6`, main.js:140 `sinceFood >= starveLimit → _die('starve')` — browser-LOCAL game only. Server agent + SnakeGame have no `sinceFood`; /state.json never emits "starve" (README documents starve as local-only).

## Measurements (seed 42, RTX 5060 Ti, frozen reflex; logs snake/target/diag_orbit_arm{1,2,3}.log + campaign + traj)
- Grid 8, 48 eps: mean 11.90, deaths 12/36/**0 timeout**, zero score==0.
- Grid 16, 32 eps: mean 14.28, deaths 2/9/**21 timeout (66%)** — but fed: timeout scores 9-21 (mean 15.10). "Circling-looking" = slow forage: revisit fraction 0.42-0.48, ZERO fixed-period repeats, food dist shrinking (8.64→5.93 late).
- Grid 8 + model.bin, 32 eps: mean 12.53, deaths 4/28/0.
- VERDICT: no starving limit cycle on seed 42; score==0 episodes zero everywhere. User's circling unreproduced on this seed — need their settings (serve vs local, seed, grid, max-steps, weights).
- CLI has NO --episodes (snake-serve runs forever); batch = library `run_snake(&SnakeOpts)` (train.rs:642) via temp cargo tests (self-deleting source pattern). model.bin = 4116 B, 376 synapses, loads clean.
- Baseline cross-check: frozen per-episode list from 12-02 skill has ep-7=10 but self-consistent value is 16 (mean 11.06 + deaths hold) → transcription artifact likely.
- Pre-existing FAILING test unchanged (danger_guard_reduces... snake/tests/game.rs:247, 10 vs 10); unrelated uncommitted working-tree change found: web/main.js restartDefaultSec 3→1 (not ours).

## Fix design (presented, NOT implemented — awaiting user go-ahead)
- L1 (engine, MUST): stagnation terminator — `moves_since_food` in SnakeGame::apply or driver epilogues; new `DeathCause::Stagnation` (death_slot → 4 slots, /state.json label passes through automatically); generous N (60-100 moves, NOT UI's 6) to keep legit tail-chase waiting. Terminates but cannot teach (see #4).
- L2 (policy, SHOULD): host-side tabu mask of last-K visited head cells applied like danger mask (all-tabu → boxed-in fallback to raw argmax); demote heading tie-break on tied silent senses. Directly kills rotation lock.
- L3 (learning, LATER): progress signal afferent (food-dist delta) so STDP has something to shape; SNN per-episode reset (needs new engine reset API — none exists).
- LATER: veto-consolidation ordering (guard veto after window STDP, train.rs:740-756 / serve_core.rs:396-430).

## Workflow
- run_snake via temp integration tests in snake/tests/ = reliable batch runner; mirror-check transcripts against direct calls; log to snake/target/. cargo test exit 101 when ANY pre-existing test fails — check which test died before blaming your arm runs.
