---
name: sven_windows_compat
description: 'Windows compatibility fixes for sven-rs: windows-sys 0.61 console API (GetStdHandle returns HANDLE not Result, BOOL is i32), dunce for verbatim-path canonicalization, drive-prefix seeding in path confinement, and Unix-only test gating'
tags:
- rust
- windows
- cross-platform
- windows-sys
- dunce
- canonicalize
- ansi
created_at: '2026-11-13T11:35:52.751887109+01:00'
---

# Windows compatibility fixes in sven-rs (from windows.md §1–§3, §5)

Verified against Cargo.lock: `dunce 1.0.5`, `windows-sys 0.61.2` (an unrelated
`windows-sys 0.52` also exists in the lock from one transitive dep — always
check which version your code actually resolves).

## windows-sys 0.61 API differs from the commonly-copied 0.52 snippet

The widely-circulated `enable_ansi` snippet (`if let Ok(handle) = GetStdHandle(...)`,
`GetConsoleMode(...).as_bool()`) is the **0.52 API** and does not compile
against 0.61:

- `GetStdHandle(STD_OUTPUT_HANDLE)` returns `HANDLE` (`*mut c_void`) directly,
  **not** `Result`. There is no `Ok(...)` to match.
- `BOOL` is a plain `type BOOL = i32` alias in `windows_sys::core`, **not** a
  struct — `.as_bool()` does not exist. Compare `!= 0` instead.
- `CONSOLE_MODE` is `type CONSOLE_MODE = u32`, so `let mut mode: CONSOLE_MODE = 0;`
  (not `CONSOLE_MODE::default()`).
- `HANDLE`/`BOOL` live in `Win32::Foundation`; the console functions and
  `STD_OUTPUT_HANDLE`/`ENABLE_VIRTUAL_TERMINAL_PROCESSING` in
  `Win32::System::Console` (feature `Win32_System_Console`).

Working 0.61 body:

```rust
unsafe {
    let handle = GetStdHandle(STD_OUTPUT_HANDLE);
    let mut mode: CONSOLE_MODE = 0;
    if GetConsoleMode(handle, &mut mode) != 0 {
        SetConsoleMode(handle, mode | ENABLE_VIRTUAL_TERMINAL_PROCESSING);
    }
}
```

## Declaring windows-sys without tripping `unused_dependencies`

Code that uses it is `#[cfg(windows)]`, so on Linux cargo's
`cargo::unused_dependencies` lint (warn-by-default in this toolchain) fires on
an unconditional `[dependencies]` entry. Declare it as a target dependency:

```toml
[target.'cfg(windows)'.dependencies]
windows-sys = { version = "0.61", default-features = false, features = ["Win32_System_Console"] }
```

## Path confinement: the three Windows breakages (security.rs)

1. **Verbatim paths.** `std::fs::canonicalize` returns `\\?\C:\…` on Windows
   while `current_dir()` returns non-verbatim `C:\…`; `starts_with` then fails
   for *every* existing path. Fix: `dunce::canonicalize` on **both** sides
   (passthrough on Unix).
2. **Drive prefixes.** Seeding absolute paths with `PathBuf::from("/")` and
   rejecting `Component::Prefix` also rejects absolute paths *inside* the
   workspace. Fix: seed with `PathBuf::new()` and **push** the components —
   including `RootDir`. CRITICAL: `RootDir` must be *pushed*, not skipped;
   skipping it makes Unix absolute paths resolve relative to the cwd (a
   security hole). `PathBuf::push` on Windows handles `C:` + `\` correctly
   ("a root with no prefix replaces everything except the prefix of self").
   A different drive then simply lands outside the workspace and is rejected
   by the containment check — correct, not a hard error.
3. **Case-insensitivity.** NTFS treats `C:\users` == `C:\Users`; compare
   component iterators with `OsStr::eq_ignore_ascii_case` under
   `#[cfg(windows)]`, plain `starts_with` under `#[cfg(not(windows))]`.

Not-yet-existing tails work because `resolve()` canonicalizes the existing
prefix: `sub/new.txt` → `canonical(cwd/sub)` + `/new.txt`, which still
starts_with `canonical(cwd)`.

## Test gating

- `use std::os::unix::fs::symlink` inside `#[cfg(test)]` breaks `cargo test`
  (not `cargo build`) on Windows. Gate the import *and* the symlink
  setup/assertions with `#[cfg(unix)]` blocks inside the test fn. Do NOT write
  a Windows symlink variant — symlink privileges are unreliable there.
- Tests spawning `sh -c` (subprocess.rs) get `#[cfg(unix)]` on the test fn.

## Home directory

`$HOME` is rarely set on Windows; `$USERPROFILE` is. One shared helper
(`HOME` or `USERPROFILE`, `None` if neither) serves both `expand_tilde` and
the config default path. Keep the stderr message mentioning the fallback:
"neither HOME nor USERPROFILE is set; using default config".
