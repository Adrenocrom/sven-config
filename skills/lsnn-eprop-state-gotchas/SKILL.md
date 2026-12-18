---
name: lsnn_eprop_state_gotchas
description: 'lsnn e-prop engine gotchas: DELTA survives NO_TARGET steps and pre-reset windows (reset_state must clear it), burn-in masking protocol, rate-EMA startup transient'
tags:
- lsnn
- wgpu
- eprop
- burn-in
- reset-state
- gpu-contract
- delta
- training-resets
created_at: '2026-12-08T11:54:04.645476515+01:00'
---

# lsnn e-prop engine: state-persistence gotchas (P7 B1 verified on GPU)

Project: /home/mike/Projects/lsnn (byte-level LSNN on wgpu 30, e-prop). Verified 2026-12-08,
RTX 5060 Ti / Vulkan, all 182 tests green.

## THE DELTA gotcha (cost T17 its first run)
`loss_delta`'s no-target branch (`tgt >= n_out`, sentinel 0xFFFF_FFFF) writes LOSS = 0
but leaves **DELTA untouched** — while the SAME step's P4/P6/P8
(`learn_signal → update_out → reduce_out/reduce_bias`) still read DELTA.
Consequence: a `learn=true` window whose targets are masked (NO_TARGET) does NOT freeze
WOUT/bias — it re-teaches whatever readout error the last real step produced.
**Fix contract (plan.md GPU layout "P7 burn-in semantics"):** before any masked learn
window, call `reset_state()` — P7 made it zero DELTA too (`chunk(&self.bufs.delta, 0,
b*n_out)`). With DELTA = 0: DELWOUT = δ·e = 0 and delbias = 0 exactly ⇒ WOUT/BIAS are
bit-frozen across a fully masked window (pinned by `t17_burnin_masking_and_resets (v)`).
Hidden **W is not frozen**: `learn_signal` still adds the target-independent rate
regularizer `λ·(rate − r_target)` ⇒ W creeps ~η_window·λ·|e| per masked window. Never
pin W to no-drift across NO_TARGET windows.

## Burn-in masking (P7 B1) — the working protocol
- Mask is **per call**: `Engine::run_burnin_window(bytes, targets, learn, masks)` uploads
  NO_TARGET (u32::MAX) into the target column of the first `min(masks, T)` steps' whole
  batch row; bytes/corpus cursor still advance (cur column untouched). Plain
  `run_window`/`run_window_steps` NEVER mask (no engine burn-in field — a field-based
  mask leaked into plain windows once; per-call is the final contract).
- Reset-window ordering (train.rs, run/chat /reset convention): (1) `reset_state()`,
  (2) fresh `read_model()` drift baseline, (3) the masked window. Exactly one baseline
  per reset, before stepping.
- `targets: &[u8]` cannot carry the sentinel (validated `< readout`) — the mask must be
  applied at STEPDATA-upload time inside gpu.rs, never by pushing 0xFF into the host slice.
- train.rs metrics: masked slots count nowhere (loss/hits/slots/tot_slots); fully masked
  window prints loss/acc 0.000; `steps_trained` still counts every fed step.

## Facts that matter for B2–B5
- `Engine::reset_state()` zero-fills NEUR/Y/X1IN/EPSA + DELW/DELWOUT/delbias scratch +
  DELTA (P7); the learned BIASBUF prefix [0, n_out) survives (v2 review contract, T8b).
- NEUR.rate EMA τ_r = 100 ms (alpha_r ≈ 0.99/step): after a cold reset, rate is ~0 and
  takes O(100) steps to reach r_target — any B5 firing-rate probe right after a reset
  sees the transient, not steady state.
- savefile VERSION = 3, section ids 0..7 used; **id 8 is the next free one** (B3's plan).
- New CLI flags mirror: TRAIN_FLAGS + KNOWN_FLAGS + Flags/Default + parse arm +
  validate_flags + dispatch TrainCfg; chat/run/generate reject them via governance
  (exit 2, "not valid in {mode} mode").
