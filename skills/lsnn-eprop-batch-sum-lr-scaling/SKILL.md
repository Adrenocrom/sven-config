---
name: lsnn_eprop_batch_sum_lr_scaling
description: 'lsnn batch-sum e-prop update FIXED + EMPIRICALLY VALIDATED 2026-12-07 (b1/b8/b32 controls + abc-rotation baseline-crossing; b32 reaches 1.000 on learnable fixture, no oscillation/saturation): mean-reduce in reduce_apply/reduce_out/reduce_bias (shaders.wgsl ~543/558/576), batch-1 bit-identical, pinned by T14/T15 in tests/gpu_contract.rs, E2E harness tests/batch_control_e2e.rs'
tags:
- lsnn
- eprop
- batch
- learning-rate
- wgsl
- reduce-sum
- training-plateau
- regression-test
created_at: '2026-12-07T12:19:21.198991600+01:00'
---

# lsnn post-guard-removal training plateaus: batch-sum e-prop update = LR × batch

Symptom (user, RTX 5060 Ti 16 GB, after removing the 4 GiB guard in gpu.rs): training "stuck", accuracy oscillates around low values. Audit verdict: **pipeline intact, config-scale cause**.

## Root cause (CONFIRMED) — FIXED 2026-12-07
Batch reduction was a **SUM, not a mean** — src/shaders.wgsl reduce_apply (~543), reduce_out (~558), reduce_bias (~576):
```wgsl
for (var b = 0u; b < P.batch; b = b + 1u) { sum = sum + DELW[b * syn + g]; }
let dw = clamp(P.eta * sum, -CLAMP_DW, CLAMP_DW);
```
- `P.eta = meta.eta / window` (src/gpu.rs params_of) — window-mean, **not** batch-mean ⇒ effective LR = η × batch. Batch 32 → 32×.
- `CLAMP_DW = 0.05` applied once per window AFTER the batch sum ⇒ saturates every window, hides sign reversals → stuck/oscillating signature.
- **FIX APPLIED**: `sum = sum / f32(P.batch);` inserted after the accumulation loop in all THREE reduce kernels (before the eta multiply / clamp). Batch=1 stays bit-identical (d0/1.0 == d0 exactly in IEEE 754 round-to-nearest). The P8 doc comment above reduce_apply was also updated.

## EMPIRICAL VALIDATION 2026-12-07 (post-fix, RTX 5060 Ti / Vulkan, `lsnn train` CLI)
Harness: `tests/batch_control_e2e.rs` (validation-only, spawns the real CLI binary; writes /tmp/lsnn_batch_ctrl_b{1,8,32}.log + /tmp/lsnn_batch_control_report.md + _data.txt). Config `--hidden 64,64 --window 32 --eta 0.01 --eta-out 0.004 --seed 11`, batch only varied flag. All 141 tests green incl. T14/T15 GPU pins.

- Corpus 1 (3.4 MB structured English, majority byte 0x20 = 0.207), 3200 windows: **b1 / b8 / b32 all climb 0.03→~0.2 and plateau**; tail (win 2600–3200) mean acc 0.206 / 0.202 / 0.201 (b32−b1 = −0.006), tail amplitude 0.156 / 0.035 / 0.027 (**b32 is smoother than b1** — averaging over 32 streams), drift L1 ≈ 0 everywhere (clamped-update count 0 of 25 in every tail ⇒ no ±0.05 saturation). All runs plateau AT the 0.207 majority baseline — corpus 1 is too hard for [64,64] in 3200 windows, so the baseline-crossing criterion needs corpus 2.
- Corpus 2 (abcabc… rotation, 3.3 MB, baseline 0.333), 400 windows (README fixture protocol): **abc-b1 hits 1.000 by win 50; abc-b32 climbs monotonically 0.000→0.442(50)→0.539(150)→0.730(175)→0.842(200)→1.000(300) and holds 1.000 through win 400** — no oscillation, no saturation, beats baseline decisively. Old pre-fix batch-32 signature (oscillation around low plateau, clamp saturation) is absent.
- Release-binary probe (same b32 command, out-of-tree `cargo build --release` with the fix): trajectory identical to dev b32 (first diverging checkpoint: none at |Δacc|>0.005) ⇒ WGSL fix compiled into release as expected.
- Update-per-byte asymmetry noted: every run does the same number of weight updates; b32 sweeps 32× the corpus bytes. Judged on trajectory shape/plateau level per plan.
- Wall time: b32 ≈ 2× b1 for 32× data/bytes (host dispatch partially dominates).

## Secondary factors (CONFIRMED, untouched)
- Accuracy metric (src/train.rs:138, 155-167): per-window argmax-match over the SAME window just trained on (`logged = i==0 || (i+1)%25==0`); final acc at train.rs:205; `repeat_baseline` (majority byte) train.rs:213-224.
- **No shuffle / no epochs**: single linear sweep, `pos0 += t * b` (train.rs:197) → accuracy varies by corpus region; big batch ⇒ ~1/32 updates per byte ⇒ slower plateau.
- EPSA decay fine (rho=exp(-1/2000)); train never calls reset_state; no reward/miss-tail mechanism in this tree (that's predlm/lm: LJ = Σ FB·δ + λ(rate − r_target)).
- MAX_BATCH=32 still stands (gpu.rs:38); 4 GiB DELW/EPSA guard commented out; **1 GiB staging guard still live** (gpu.rs:59/739-744; window×batch×256 B).
- Verified clean: softmax CE + host recompute bit-identical, batch-major LJ (T12), per-layer dispatch (T13), T14/T15 pin the mean reduce experimentally (reverted-sum gives ~batch× error, e.g. out[0] 0.0039960938 vs 0.0009990234).
