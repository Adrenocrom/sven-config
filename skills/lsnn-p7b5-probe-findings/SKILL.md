---
name: lsnn_p7b5_probe_findings
description: 'Measured P7 B5 probe results on lsnn: n1=57/n2=38 (ratio 0.67, re-convergence faster than Phase 1), silent noise-free firing equilibrium on tiny fixtures, noise_std 0.5 engages firing, bias-stripped control 18 vs 43 spikes.'
tags:
- lsnn
- p7
- eprop
- probes
- t20
- t21
- ideas-md
created_at: '2026-12-08T15:05:23.050256537+01:00'
---

# lsnn P7 B5 probe-test results (ideas.md state-vs-weights question)

Project: /home/mike/Projects/lsnn (wgpu e-prop spiking net). P7 item B5 added
the two ideas.md sanity probes as GPU contract tests T20/T21 in
tests/gpu_contract.rs (tests-only; measured 2026-12-08 on RTX 5060 Ti).

## Measured probe numbers (the ideas.md thesis verdict)

- **T21 (reset → re-convergence speed), T11's [64,64] abcabc rig, seed 11,
  learn_bias = true**:
  - Phase 1: **n1 = 57** learn windows to the first trailing-30 acc mean
    > 0.5 (well under T11's pinned 120-window budget; 2× = 240 cap).
  - full `reset_state()` (B1 order + re-baseline; W/WOUT/BIAS/IBIAS survive
    bit-identically), Phase 2 re-crossed at **n2 = 38** windows (trailing-30
    acc 0.505, same metric).
  - **n2/n1 = 0.67 — re-convergence FASTER than original learning** ⇒ the
    abcabc knowledge lives in the WEIGHTS on this engine (state
    contribution is a re-warmable burn-in, not the stored task). Supports
    ideas.md's constructive story; B1 resets + B3 I_bias do not hurt.
- **T20 (reset → frozen firing-rate check), [3,6,3] W=4 B=2, seed 0xB17**:
  - The NOISE-FREE trained equilibrium (12 learn windows, hbias moved off
    zero, L1 ≈ 1.1e-2) is SILENT at a 4-step frozen control: 0 z-lanes,
    rate_max 5.975e-3 (rate EMA decay; last spike ~50 steps upstream). Even
    the ×16 input hot start + 12 learn windows stays silent. Tiny fixtures
    at the trained equilibrium are QUIET — a silent control is the EXPECTED
    measurement, not a probe failure.
  - Engaging the firing control needs the B2 noise regime: noise_std = 0.5
    (deterministic per T18; σ_eff ≈ σ·sqrt(1/(1−α²)) ≈ 1.6 v_th, ~27%/step
    firing probability). Then (32 × 1-step frozen windows, T8's 8-lane
    NEUR decode, lane 3 = z, lane 5 = rate): control sweep = 38 z-lanes
    (mean rate EMA 1.811e-2) vs post-reset cold sweep = 43 z-lanes (EMA
    9.050e-3): firing RECOVERED from the zeroed state (43/38 > 1).
  - Bias-stripped control (hbias zeroed via the existing `upload_model`
    API, B = 1 engine): **18 z-lanes, rate EMA 8.823e-3** → firing
    survives the stripping in the noise regime (at this fixture scale the
    cold firing is noise-driven; I_bias's distinct contribution needs a
    real-corpus / larger-net experiment — B6 candidate).
- Whole-run spike accounting matters: one 4-step window's endpoint z-lanes
  (~1e-4 rate) can't see activity a 32-step sweep catches (rate_mean 1e-2).

## Test-file structure worth keeping

- GPU tests serialize on a process `Mutex` (`gpu_lock(name)`), soft-skip on
  `GpuError::NoAdapter`; probes run `learn_bias = true` engines
  (`from_model(model, batch, window, noise_std, noise_seed, learn_bias)`).
- The reset-state pins use T8b's bit-identity shape over every learned
  family (W/WOUT/bias/FB/HBIAS) plus a "frozen window is byte-neutral"
  non-vacuity control — the pattern to copy for any future reset-related
  pin.
- T21's metric: first index whose trailing-30 acc mean crosses 0.5
  (`t21_first_cross`), budgets documented as `T21_N_TOTAL = 240`
  (2× T11's 120), reported (never exactly pinned) ratio line.

## Follow-up candidates (B6+)

- Real-corpus training experiment with noise_std on, comparing
  reset-protected vs unprotected accuracy over longer runs.
- A larger probe net (e.g. [64,64] with learn-bias on) for T20-style firing
  probes — the [3,6,3] fixture is below the I_bias-activation threshold.
- Per-window rate-EMA vs r_target reporting in train logs would make the
  I_bias's activation regime visible.
