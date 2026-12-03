---
name: snn_eprop_rule1_implementation
description: 'e-prop (Bellec et al. 2020) in the snn WebGPU engine as opt-in SimParams.rule=1 (reward-only eligibility Δw=η·reward·ē, tent ψ, delay-shifted presyn trace) plus snake wiring: SnakeOpts.use_eprop + snake-serve --eprop train-only flag; paper-verified equations, test pins, honest scope'
tags:
- snn
- eprop
- eligibility-trace
- stdp
- wgsl
- reward-modulated
- bellec
- snake-scenario
created_at: '2026-12-02T11:58:52.132787058+01:00'
---

---
name: snn_eprop_rule1_implementation
description: e-prop (Bellec et al. 2020) implemented in the snn WebGPU engine as opt-in SimParams.rule=1 — reward-only eligibility Δw=η·reward·ē with tent pseudo-derivative ψ and delay-shifted presyn trace; paper-verified equations, snake/CLI wiring (--eprop), test pins, honest scope
tags:
  - snn
  - eprop
  - eligibility-trace
  - stdp
  - wgsl
  - reward-modulated
  - bellec
  - snake-scenario
---

# e-prop in the snn engine (rule = 1) + snake wiring — implemented 2026-12-02

## What shipped (engine; verified by git diff + live test run on RTX 5060 Ti / Vulkan)

- **SimParams 64→80 B** (append-only, `pad` stays last): `rule: u32` (0 = classic pair-STDP w/ reward gain, DEFAULT; 1 = e-prop reward-only), `tau_elig: f32` 0.02 s, `eprop_eta: f32` 0.005, `gamma_pd: f32` 0.3. F32-lane pins (0-indexed): 15=rule, 16=tau_elig, 17=eta, 18=gamma_pd, 19=pad; lanes ≤15 unchanged.
- **New buffers**: binding 16 `ELIG` per-synapse f32; binding 17 `PDER` per-neuron f32. 17 storage buffers total; uniform min_binding_size now 80.
- **WGSL 4th entry point `elig`** (dispatch order: integrate → deliver → elig → stdp):
  `ELIG[s] = exp(−dt/tau_elig)·ELIG[s] + PDER[POST[s]] · (TRACE_PRE[PRE[s]] · exp(−DEL[s]·dt/tau_trace_pre))`
- **ψ (tent pseudo-derivative) in `integrate`**: PDER[i] = 0.0 exactly while refractory; else `psi = (gamma_pd/|v_th|)·max(0, 1 − |v−A|/|v_th|)`, A = v_thresh + ADAPT[i], computed on LOCAL pre-reset v BEFORE the reset. `gamma_pd == 0` ⇒ ψ = 1 (single `select`, voltage-blind fallback).
- **`stdp` rule-1 branch at top**: `dw_e = clamp(eprop_eta·reward·ELIG[s], ±0.05·w_max)` + sign-preserving clamps by `NP[pre].inhib`, then `return`. Rule-0 path byte-identical.
- **API**: `eligibility()`, `pseudo_derivs()`, `rule()`; runtime switch via `write_params_direct`.

## Behavioral contracts (pinned by tests)

- reward == 0 under rule 1 ⇒ dw exactly 0 ⇒ weights bit-identical while ELIG keeps accumulating.
- rule-0 default bit-identical to pre-e-prop engine (`gpu_smoke` hand pins pass).
- **Lag bridging (THE feature)**: single pre-only spike, reward ≈5.5 ms later ⇒ potentiation up to cap (pair rule structurally cannot).
- ψ numbers caveat: v_rest −0.07 vs threshold −0.05 ⇒ resting ψ ≈ 3.6 (inside tent band) → elig grows ≈ 3.6·z̄ per active step. Pin with bounds/ratios, never exact scalars (except bit-identity).
- Two fresh identical rule-1 runs produce `==`-exact weight vectors.

## SNAKE WIRING (shipped same day — snake/ only, snn/ untouched)

- **`SnakeOpts::use_eprop: bool`** (default false) in snake/src/train.rs; `scenario_cfg` sets `p.rule = 1` ONLY for `use_eprop && effective_learn()` (train + learn on), and sets tau_elig/eta/gamma_pd explicitly (self-describing config); every other combination **force-pins rule 0** ⇒ rule-0 configs + transcripts byte-identical. Matrix: Train+eprop+learn→1; Train+eprop,no-learn→0; Play/Reflex+eprop→0; defaults→0.
- **`run_snake` header** appends `  eprop(rule=1 eta=0.005 tau_elig=0.02 gamma_pd=0.3)` only when active.
- **CLI `--eprop`** (snake/src/bin/cli.rs): boolean flag (no value, like `--no-danger-guard`); post-loop order-free rejection `--eprop: only valid in train mode` (mirrors `--wrap` style); serve_core `assemble_engine` threads `use_eprop` into SnakeOpts; `banner` gets ` · eprop(rule=1 …)` suffix; **state.json `mode` wire field unchanged** (play/reflex/train only) — web UI untouched.
- Test count: 113 → **118** (train +4, serve_core +2/+2 extended, snake/tests/game.rs +1 e2e twin smoke `runs_eprop_train_when_gpu_available` with per-arm replay determinism).
- **Semantics caveat**: under rule 1 `reward_k` is irrelevant (kernel applies it only to rule 0), so train mode's "death penalty gain 0 = no-op" property does NOT carry over — lagged ±1 rewards genuinely move weights via stored eligibility. Long-run dynamics under --eprop are uncalibrated (demonstration wiring, not a tuned recipe).
- Usage: `cargo run -p snakesim --bin snake-serve -- --mode train --eprop`; library: `SnakeOpts { use_eprop: true, ..default }`.

## What rule 1 is NOT (honest list, mirrored in README + lib.rs docs)

- No learning signal L_j = Σ_k B_jk·(π_k−π*_k) (Eq. 37; no teacher/feedback path), no policy-softmax, no second F_γ trace (single tau_elig), no ALIF ε_a (Eqs. 24–26; our ADAPT is a homeostat), no teacher forcing, no Adam (η plain per-step; paper's 0.005 was an effective step under Adam batch-64).
- It IS the Frémaux & Gerstner 2016 bare three-factor (reward-modulated eligibility) family PLUS e-prop's ψ weighting + delay shift; the L_j-before-δ ingredient is future work.

## Paper facts (web-verified against primary sources 2026-12-02)

- Version of record: Bellec et al., "A solution to the learning dilemma **for** recurrent networks of spiking neurons", Nat. Commun. 11:3625 (2020), doi:10.1038/s41467-020-17236-y. **arXiv:2007.10183 is UNRELATED** (Mendelian randomisation); companion preprint = **arXiv:1901.09049**; official code: github.com/IGITUGraz/eligibility_propagation.
- LIF-case eligibility: ε^{t+1} = F_α(z^t) — unit-gain accumulator (do NOT divide by (1−α)); e = ψ·ε; α = exp(−dt/τ_m) ⇒ **τ_e ≡ τ_m**.
- ψ: γ_pd = 0.3 tent, 0 during refractory. NOT a sigmoid.
- Verified params: dt 1 ms (0.5 ms fine), τ_m 20 ms ⇒ α = 0.9753 at 0.5 ms, refrac 2–5 ms, readout κ = exp(−dt/20 ms), η 0.005 + Adam + batch 64, B ~ N(0,1) dense fixed broadcast, firing target 10 Hz, ALIF fraction 25–40 %.
- e-prop ≈ BPTT on TIMIT/Atari-class tasks; fails long-horizon without ALIF; symmetric e-prop fails with hidden feedforward layers; complexity O(S).

## Test state (post-implementation)

**118 total** via cargo test. snn: 15 lib + 2 demo bin + 8 eprop (`snn/tests/eprop.rs`, soft-skip convention: decay pin, lag-bridging, zero-reward bit-identity, gamma_pd=0 fallback ≈ 0.9512, inhibitory sign clamp, rule0-trace-live, ψ refractory-zero + bounded, two-run bit-identity) + 3 CLI-integration + 2 doc-tests. snake: 55 lib (train +4 eprop pins: default-rule-0, rule-1 hyperparam, ignored-outside-train, ignored-without-learn) + 26 serve (CLI train-only flag, assemble_engine pin) + 9 game integration (incl. e-prop e2e twin smoke). 0 warnings.

## Extension roadmap (remaining, in order of value)

1. Learning signal L_j via dense fixed B ~ N(0,1) + per-neuron LEARN buffer (binding 18) + softmax policy readout ⇒ supervised classification / teacher forcing (readout trains by ordinary gradient, Suppl. Note 3).
2. Second per-synapse trace for F_γ (binding 19) ⇒ full Eq. 36.
3. ALIF ε_a (Eqs. 24–26) — requires NeuronParams change (paper's βa adaptation, not our ADAPT homeostat).
4. ~~Wire rule 1 as a third snakesim mode~~ **DONE as opt-in `--eprop` under train mode** (keeps mode enum + wire format stable; CLI rejects eprop outside train).
5. η tuning: several episodes with eta ∈ {0.001, 0.005, 0.01} — snake gain-schedule sensitivity dominates outcomes; also uncalibrated under rule 1's larger effective per-window movement (cap applies per STEP, 20-step windows ⇒ up to ~1.0·w_max drift per window minus eligibility decay).
