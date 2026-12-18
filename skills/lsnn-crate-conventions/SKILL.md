---
name: lsnn_crate_conventions
description: 'lsnn crate conventions: CLI flag governance, REPL patterns, engine API, banner/save helpers, P6 chat mode — NOTE: all test code stripped 2026-12-09 (recoverable via git history)'
tags:
- lsnn
- rust
- wgpu
- cli
- repl
- chat
- conventions
- tests-stripped
created_at: '2026-12-08T09:48:34.175406086+01:00'
---

---
name: lsnn_crate_conventions
description: 'lsnn crate conventions: CLI flag governance, REPL patterns, engine API, banner/save helpers, P6 chat mode — tests IN TREE again (strip note reversed 2026-12-09)'
tags: [lsnn, rust, wgpu, cli, repl, chat, conventions]
created_at: '2026-12-08T09:48:34.175406086+01:00'
---

# lsnn crate conventions (wgpu-30 LSNN byte-level LM, e-prop)

## 2026-12-09 update: tests ARE back in the working tree (strip note REVERSED)

The entry "all test code stripped" (same day) no longer holds: verified 2026-12-09
morning that all test files carry their full `#[test]` sets again — 39 test fns
total: `tests/gpu_contract.rs` (20, incl. T14 rig / T15 batch invariance / T16
state round-trip / T17–T21 P7 probes), `tests/cli_e2e.rs` (13),
`tests/chat_e2e.rs` (3), `tests/cpu_contract.rs` (2), `tests/batch_control_e2e.rs`
(1) — so the strip was undone (git checkout) before it had lasting effect. Do NOT
cite the strip as current state; contract strings like `CT_EPSA_SEED` are live.
Caveat: user has also complained "testbench takes ages" — prefer targeted runs /
compile checks during development, full `cargo test` sparingly.

## Historical conventions (still valid)

- Binary crate, edition 2024, stable toolchain; modes in src/*.rs; `src/gen.rs` is declared
  `#[path = "gen.rs"] mod textgen;` (gen is a reserved keyword).
- Exit codes: 0 ok, 2 usage/validation (parse_flags/validate/governance), 1 runtime (dispatch Err).
  Per-mode flag governance consts: TRAIN_FLAGS/RUN_FLAGS/GEN_FLAGS; `const CHAT_FLAGS: &[&str] =
  RUN_FLAGS;` is a const ALIAS so chat and run cannot drift. `mode_flagset(mode)` + `flag_allowed` +
  `accepted_list` build the "{key} is not valid in {mode} mode (accepted: ...)" message.
- Hand-rolled --key value CLI (no clap). KNOWN_FLAGS gate unknown flags. --help/-h at any position.
- Mode-cfg usage errors: chat's missing --load checked in real_main via `cfg_usage_error`
  (pre-dispatch, exit 2); run/generate keep the identical wording inside dispatch (exit 1).
- REPL pattern (src/run.rs, chat mirrors it; chat.rs self-contained, re-implements ~40 lines):
  `BufRead::read_until(b'\n')`, `had_nl = buf.last() == Some(&b'\n')`,
  `strip_trailing_cr`, commands only on valid-UTF-8 lines starting with '/',
  parse_command -> Result<Option<Command>, String> (Err prints, session continues),
  command IO errors caught at boundary (save failed:/stats unavailable:/drift baseline unavailable:),
  single-empty-line policy, EOF-final line: body scored, final byte fed frozen,
  host-maintained steps_trained = loaded base + learn steps, autosave per learned turn/line, stdout flush.
- Engine API: Engine::from_model(model, batch, window); run_window_steps(&[u8], Option<&[u8]>, learn, steps)
  -> WindowOut{losses, pred}; pred len = steps*batch; state persists across calls.
- Shared helpers in train.rs: print_banner(...), load_or_build_model(...),
  param_drift_l1(before, after), state_line(restored_streams), repeat_baseline(corpus).
- print `loaded: {path} (steps_trained {N})` BEFORE print_banner when --load.
- Save semantics in REPLs: engine.read_model() fresh, stamp meta.steps_trained, attach
  read_state() when state on / None when off; train additionally stamps blob.cursor/corpus_len.
- chat.rs specifics (P6): MAX_REPLY_BYTES = 160 module const (no CLI flag); seam = one frozen b'\n'
  step after a scored feed; empty line is NOT a turn but its step joins steps_trained when learn on;
  EOF-fragment turn feeds the final byte frozen and still replies.
- Old per-binary dev totals (pre-strip): 55 unit + 47 cpu-contract + 61 gpu-contract + 13 cli-e2e (+1 harness).
- Doc-comment style: exhaustive `//!` module docs, honest deviations, honest error strings, ASCII tape `.`/`x`.
- Bit-reproducibility is a hard project contract (README "Caveats", plan.md Batching, gpu.rs module
  docs): fixed iteration order, one owner per address per pass. Any new parallel accumulation must be
  order-independent (e.g. integer atomics) or it breaks T5/T15/T17-style byte-identity tests.
