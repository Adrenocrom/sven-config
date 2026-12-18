---
name: lsnn_p7_state_independence
description: 'lsnn repo P7 wave (burn-in resets, noise, I_bias savefile v4, drift instrumentation, probe tests T17-T21): flags, contracts, findings'
tags:
- lsnn
- wgpu
- eprop
- spiking-networks
- savefile
- gpu-contract-tests
- p7
created_at: '2026-12-08T15:21:18.246069905+01:00'
---

# lsnn P7 — state-independence of score (ideas.md fixes), implemented 2026-12-08

Supervised 5 sequential subagent waves (all uncommitted in the tree at that date, plan.md P7 complete, 212 tests green incl. ~73 gpu-contract on RTX 5060 Ti).

## Flags added (train-only, mirrored governance in main.rs TRAIN_FLAGS/KNOWN_FLAGS)
- `--burn-in B` (default 0, accepted no-op alone): first min(B,W) steps after each in-training reset run with NO_TARGET targets (>= n_out) ⇒ loss 0, DELTA untouched.
- `--reset-every K` + `--reset-jitter J` (J < K; J requires K): deterministic randomized in-training state resets (`engine.reset_state()`, schedule from SplitMix64 salt 0x5EED_0005 in train.rs). Reset order: reset_state() → fresh read_model() baseline → window.
- `--noise-std S` (default 0.0, bit-identical zero path): per-step Gaussian current noise on hidden neurons in `integrate` (`v0 = alpha*v + CUR + NOISE[...]`); buffer NOISE always allocated+uploaded (zeros when off); salt `SALT_NOISE = 0x5EED_0006` in rng.rs, substream = salt(salt(seed, SALT_NOISE), window_index), Box-Muller.
- `--learn-bias on|off` (default off): learnable hidden bias I_bias, eligibility e_bias = ψ_j (no presyn trace), DELBIAS = LJ·ψ per step, reduce mirrors reduce_apply (eta/T, batch mean, ±0.05 clamp); kernel update_ibias (P5, after update_out) + reduce_ibias (P8).
- No flag: end-of-run init-relative drift block (B4): rel_l1 = L1(cur−init)/L1(init) per family W/WOUT/BIAS/HBIAS; reservoir-regime verdict at W rel_l1 < 0.01 (weak-to-moderate < 0.05), diagnostic only, exit 0.

## Savefile v4 (src/savefile.rs)
VERSION=4, MIN_VERSION stays 2, STATE_VERSION stays 3; new `SEC_HBIAS: u32 = 8` (SEC_COUNT=9), always written in v4 (even zeros); v3 files load with hbias=zeros; section 8 rejected in version < 4. Section 8 is a parameter section — NOT part of the all-four-state-sections-present rule.

## Key contracts pinned
- reset_state() zeroes NEUR/Y/X1IN/EPSA + scratch DELW/DELWOUT/DELBIAS/DELTA, never parameters (T20 asserts IBIAS/W/WOUT/BIAS/FB bit-identity across reset).
- Masked burn-in windows: WOUT + readout BIAS bit-frozen (δ=0); W (and IBIAS) may drift ONLY via the rate-regularizer term λ(rate−r_target) (rate EMA needs ~O(100) steps post-reset, τ_r=100).
- P8 applies DELW/DELBIAS per step INSIDE the window loop (eta/T, clamp ±0.05) — accumulate-once-then-reduce would double-count.

## New tests (tests/gpu_contract.rs)
T17 burn-in+resets (masked-loss==0, DELTA-cold), T18 noise (bit-identical same-seed runs, zero-path bit-identity, strong masked pin), T19 learn-bias (v4 roundtrip, zero path, 7 savefile unit tests), T20 firing-rate probe (post-reset firing recovered: 43 vs 38 spikes, z∈{0,1}, rate≥0), T21 re-convergence probe (T11's [64,64] rig: n1=57, n2=38, ratio 0.67 ⇒ weights encode the task). e2e: n_train_reset_burnin_smoke, o_train_learn_bias_smoke, p_train_drift_summary_smoke.

## Findings
- Probes SUPPORT ideas.md thesis: re-convergence after full state reset is faster than initial learning.
- Tiny fixtures ([3,6,3]) sit in reservoir regime (W rel_l1 ≈ 1e-4) and below the I_bias-activation regime (cold firing there is noise-driven) — distinctive value needs real corpora.
- B6 candidates: real-corpus reset-protected vs unprotected comparison; firing probe on larger net; rate-vs-r_target per-window logging; warm --learn-bias smoke.

## Process lessons
- Subagent waves on shared files must be strictly sequential (train.rs/gpu.rs plan.md collisions).
- Two subagents transiently destroyed whole files by misusing ReplaceFileTool for appends (it replaces entire files) — both recovered byte-verified; skill `replacefiletool_whole_file_semantics` stored by the subagent.
