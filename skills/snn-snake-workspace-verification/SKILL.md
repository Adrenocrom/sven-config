---
name: snn_snake_workspace_verification
description: 'How to compile/test the snn+snake Cargo workspace and the stagnation/tabu feature''s engine-semantics and twin-replay pitfalls'
tags:
- snn
- snake
- rust
- cargo-test
- stagnation
- tabu
- workspace
created_at: '2026-12-02T10:55:23.312410084+01:00'
---

# Verifying the snn/snake workspace (L1 stagnation + L2 tabu features)

Workspace root = repo root (`Cargo.toml` with members `snn` and `snake`; all tools run there).

## Facts that cost time to rediscover

- `CompileTool(language=Rust)` does re-check code (`Compiling …` lines); incremental no-ops just print `Finished` fast. To force a real build, drop a temp `mod probe;` into a crate and declare its file — but there is **no file-delete tool**, so prefer truncating to 0 bytes via `ReplaceFileTool` (0-byte unused `.rs` files are inert; ask the user to `rm` them).
- **Engine semantics pinned by green unit tests** (`snake/src/game.rs`):
  - Fatal stagnation move **lands** (safe-move side effects) and returns `Died(Stagnation)` — with `stagnation_limit = n`, exactly `n-1` moves survive and the n-th no-eat move is the death move; `moves_since_food == n`.
  - `moves()` counts fatal moves (timeout test: `max_steps = 8` → 8 applies → `moves() == 8`).
  - An eat resets `moves_since_food` to 0. `apply` checks stagnation *before* the timeout verdict (same-move tie → stagnation wins).
- `scenario_cfg`/`build_snake_connectome` never read `stagnation_limit` or `tabu_enabled` — both are pure host-side policy. Therefore two `run_snake` episodes that differ only in those opts are **bit-identical twin replays**: L1 can only *end* a replay early or *not at all*; it can never divert it. A regularly-eating agent (each eat resets the streak) may never open the stagnation window — integration tests must not unconditionally assert a live `Stagnation` death; see `orbit_snake_terminates_by_stagnation_not_timeout` (its live-GPU part asserts twin-replay theorems and only strictly-earlier-than-timeout under the premise `stag_cause == Stagnation`).
- GPU tests in `snake/tests/game.rs` soft-skip via `Err(NO_ADAPTER)` / `SpikingNetwork::try_new == None` (prints "skipping: no WebGPU adapter") — expected, not a failure. The dev box usually has an adapter, so they really run (~40 s for the integration suite).
- Test counts (post-L1/L2): 51 snakesim lib + 24 snake-serve lib + 8 snake integration + 15 snn lib + 2 snn demo + 3 snn CLI + 1 doc-test = 104 (README's "76 tests" is stale — do not "fix" tests to match it).
- `TestTool(language=Rust)` covers the **whole workspace** (both member crates, all suites) but `cargo test` stops at the first failing suite binary — an early failure message may look root-only.
- Repo convention: strict, long doc-commented test pins; when a test contradicts the code and the code is pinned elsewhere, the file's own "AUTHORIZED REPAIR" pattern (required comment justifying the mechanical repair) is the accepted way to fix the test, never by weakening assertions.

## Test-suite layout
- `snake/src/{game,policy,readout,train}.rs` unit tests; `snake/src/bin/{cli,serve_core}.rs` unit tests; `snake/tests/game.rs` integration; `snn/src/*` unit tests; `snn/tests/{integration,snake}.rs` (snake.rs = tombstone, 0 tests); `snn/tests/thiserror_probe.rs` (0 tests).
