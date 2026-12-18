---
name: lsnn_kp_adam_etaout_collapse
description: 'lsnn --kp semantics source-verified 2026-12-11: per-step multiplicative decay a=1−kp_decay applied to WOUT AND FB with the same dw (Kolen-Pollack alignment, FB learnable), gradient NOT attenuated; WOUT annihilated ×(1−kp_decay·64)/window at K=1; --kp-decay 0 = alignment without decay (pinned T34); supersedes the old gradient-crush break-even formula'
tags:
- lsnn
- kp
- kolen-pollack
- wout
- fb
- adam
- eta-out
- unigram-attractor
created_at: '2026-12-11T11:40:00.915987632+01:00'
---

# lsnn --kp: what it actually does (source-verified 2026-12-11; supersedes the old "gradient crush" story)

Implementation (src/shaders.wgsl, kernel reduce_out — the ONLY kernel touching WOUT/FB; Adam branch ~1070-1078,
SGD branch ~1081-1090):
    let a = 1.0 - P.kp_decay;
    WOUT[g] = clamp(a*WOUT[g] - dw, ...);   FB[g] = clamp(a*FB[g] - dw, ...);
- Applied EVERY learn step (K=1 ⇒ 64 applies/window at T=64), to WOUT and FB only — never to packed recurrent W,
  BIAS or IBIAS.
- dw is the UNMODIFIED optimizer step: kp does not scale or crush the gradient. It is multiplicative weight decay
  on the readout + feedback matrices, with the identical dw applied to both = Kolen–Pollack feedback alignment
  (FB becomes learnable, pulled toward WOUT's dynamics; README.md:288-301, main.rs:131-135).
- `--kp on --kp-decay 0` is a pinned tested arm (a = 1.0; tests/gpu_contract.rs T34) = alignment WITHOUT decay.
- The old break-even formula "eta_out ≈ WOUT_init_rms · kp_decay · window" from the first version of this skill is
  WRONG in mechanism while roughly right in outcome. The driver is geometric annihilation, not gradient
  attenuation: at kp_decay 0.001 the WOUT scale shrinks ×0.938 per window regardless of eta_out; init-scale WOUT
  (std 1/√2048 ≈ 0.022, init L1 ≈ 9249) is destroyed within a few hundred windows. Equilibrium: a persistent
  (same-sign) dw component settles at W* = −dw/(1−a); a zero-mean oscillatory dw leaves only a diffusive floor
  (std ≈ 22·σ_dw; with Adam normalized steps bounded by |m/√v| ≤ 1 and η_out/T = 1.25e-4 at eta_out 0.008, the
  floor is rel_l1 ≈ 0.03–0.15 vs init).
- Consequence (see lsnn_unigram_plateau_diagnosis): --kp on @ 0.001 annihilates WOUT ⇒ bias-only softmax ⇒ CE
  fixed point = empirical byte frequency ⇒ the old run's loss ≈ 3.0052 = H1 plateau. kp is effectively the
  "unigram attractor switch" on a tiny corpus. With kp OFF, random-init WOUT stays alive and Adam churns it
  (terminal rel_l1 0.27-0.28 cumulative churn with near-zero net progress; batch 16 even ends WORSE than uniform,
  loss 5.678 > ln256 = 5.545).
- Recipe guidance: use kp ON only when you WANT readout annihilation (attractor/baseline studies). To keep
  feedback alignment with a LIVING readout use `--kp on --kp-decay 0` (or 0.0001 for a 10× slower decay), and
  raise the effective readout step (`--eta-out ≥ 0.05`) because Adam's net |m/√v| motion collapses on noisy
  e-prop signals (BIAS moved only ~2e-8/entry/step ≈ 1.5e-4 of nominal in kp-off runs).
- The original observation that motivated this skill (kp + eta-out 0.0005 ⇒ frozen-looking training) reconciles
  as: annihilation + too-small BIAS steps ⇒ stuck near uniform. Not gradient crushing.
