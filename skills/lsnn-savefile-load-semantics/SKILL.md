---
name: lsnn_savefile_load_semantics
description: 'lsnn savefile load semantics: --load works in train/run/chat/generate; meta merge rule keeps stored eta/eta_out unless file is schedule-agnostic (both-zero) — CLI rate overrides on loaded models are silently ignored; sentinel rules (eta_bias/l2_wout 0.0=unset) and warm-start reference baselines.'
tags:
- lsnn
- savefile
- load
- warm-start
- merge-rule
- sentinel
- eta-out
- adam
created_at: '2026-12-18T13:24:26.860151699+01:00'
---

# lsnn savefile loading — merge order, sentinels, warm-start semantics

## Verdict
Train-mode warm start exists: `--load PATH` works in **all four modes** (train, run, chat, generate; chat requires it). Shared helper `load_or_build_model` (src/train.rs:1176); train dispatch at main.rs:406-410; `--hidden` XOR `--load` enforced in the loader (train.rs:1193). Full-state restore: weights + meta + biases + NEUR/Y/X1IN/EPSA + corpus cursor; Adam moments deliberately NOT persisted (warm-restart contract).

## THE TRAP — meta merge order on load+CLI (src/train.rs:1195-1227)
1. File meta is the baseline (Model::load).
2. **eta / eta_out / lambda**: CLI values reach the loaded model ONLY when the file meta is schedule-agnostic: `meta.eta == 0.0 && meta.eta_out == 0.0`. **Any nonzero stored eta keeps the stored rates; the CLI is silently ignored** (README:642-647 states this verbatim).
3. **eta_bias**: sentinel 0.0 = UNSET → CLI `--eta-bias` (or falls back to cli eta_out). Stored >0 is **authoritative** (CLI ignored); `--eta-bias 0` stays 0 through save/load.
4. **l2_wout**: same sentinel shape. Note: the decay is k = clamp(eta_out·l2_wout) per step — a stored `l2_wout` is a **no-op if eta_out == 0** (shaders.wgsl decay kernel).
5. `--state off` strips the state blob in the load arm (single cold-boot lever).
6. `--init-wout` is a **no-op on load** (`let _ = wout_init;`, train.rs:1226-1227) — a loaded model keeps its file's WOUT; it is a fresh-model flag only.

Case study (unigram campaign, 2026-12-18): a model saved with `eta 0.01, eta_out 0.0` (bias-only regime) cannot get a weak-alive WOUT via CLI on load — `--eta-out 0.002` is silently ignored and the run would quietly continue the bias-only regime. Fix design: an explicit CLI-priority override flag (e.g. `--reset-rates`) applied in the load arm + sentinel-style unit test; rejected alternatives: header-JSON edit (strict loader, `json_len` u32 at bytes 12..16 must stay consistent) and re-scoping to the sentinel knobs (both dead for the rate).

## Warm-run runtime semantics (every number's reference changes)
- Banner: `state: warm (restored N stream(s))` vs `state: cold` (train.rs:1266-1271, banner at :317); corpus prints `train: resuming at corpus offset N (warm start)` (train.rs:455-490); ring cursor resumes mid-corpus (corpus length mismatch ignored with notice).
- **Init-drift reference = the model AS LOADED** (train.rs:276-281, T28 hot-start precedent gpu_contract.rs:6831-6837): WOUT/OUTBIAS drift read as delta from the loaded values, not from a fresh init. Per-window `drift L1` is a separate recent-baseline metric (train.rs:509-527).
- Adam after load: m=v=0, adam_t=0 (T35) → first post-load steps are the boosted small-v Adam steps (README "small-v" caveat) — expect a transient unrelated to the warm weights.
- `steps_trained` accumulates base (loaded) + added (train.rs:284/832/940-951).
- The banner `hyper:` line states the EFFECTIVE meta rates → a successful rate override is directly visible there.

## Test map
- cli_e2e.rs `j_state_survives_save_load`: train → save → `train --load` resumption (warm banner, offset line, warm ≥ cold acc).
- gpu_contract.rs: t16 full-state roundtrip (bit-exact), t6 predictions identical, **t35** adam warm restart (moments all-zero after load, adam_t 0), T28 hot-start arms (cfg.load into run_train; init snapshot from the loaded file).
- Unit: `eta_bias_rate_resolution_fresh_load_and_sentinel`, `l2_wout_rate_resolution_fresh_load_and_sentinel` (src/tests.rs:1089-1521).

## Gotchas
- `--adam*/--kp*/--learn-bias` gates are per-run schedule flags, NOT persisted — restate them on every CLI run.
- Batch prefix restore: min(blob.batch, engine.batch) (gpu.rs:3305-3307); window-independent.
- RNG/noise state is not persisted; noise payloads re-derive from `--seed` keyed by window ordinal.
- Run-id namespace: gpu contract test names like `t11_learning_sanity` collide cosmetically with campaign run ids — pick distinct run ids (e.g. t11w).
