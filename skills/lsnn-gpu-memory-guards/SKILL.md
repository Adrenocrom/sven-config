---
name: lsnn_gpu_memory_guards
description: lsnn GPU memory guards state, batch-mean gradient fix, and parameter reference pointers for the lsnn wgpu SNN project
tags:
- lsnn
- wgpu
- gpu-memory
- eprop
- batch-mean
- cli-parameters
- rust
created_at: '2026-12-07T11:59:41.956350768+01:00'
---

# lsnn GPU memory guards & gradient scaling (state as of 2026-12-07)

## Memory guards (src/gpu.rs)
- Per-model guard `Engine::from_model`: `batch × synapses × 8 B > 4 GiB` → error.
  **Currently COMMENTED OUT in the working tree** (user removed it to train big nets on
  RTX 5060 Ti 16 GB). Oversized combos now fail at wgpu buffer-allocation time instead
  of the friendly pre-flight message.
- Readback staging guard `STAGING_GUARD_BYTES` (gpu.rs:56): window×batch×256×4 B > 1 GiB
  → still ACTIVE. Trips next on big batch×window combos (batch capped 32).
- Memory math: DELW+EPSA = synapses×8 B per batch element (8 B = 2× f32: e-prop
  eligibility + ALIF ε_a). [1024,2048] ⇒ 10.5 M syn ⇒ 80 MiB/stream, 2.56 GiB at B=32.
  NEUR 32 B/hidden-neuron/stream; LJ+CUR 4 B/stream; DELWOUT 256·hidden_total·4 B (fixed).

## Gradient scaling (src/shaders.wgsl) — BATCH-MEAN FIX APPLIED
- `reduce_apply`, `reduce_out`, `reduce_bias` now compute mean over `P.batch`
  (previously SUM ⇒ effective η was η×batch ⇒ oscillation/low-acc plateau at high batch).
- `P.eta = meta.eta / window` (params_of) — η values are window-MEAN rates (η/T episode form).
- batch=1 bit-identical to pre-fix. Clamps: |ΔW| ≤ 0.05, |W| ≤ 8.
- Regression tests: `t14_reduce_kernels_batch_mean_on_gpu` (T14), 
  `t15_engine_batch_invariance_end_to_end` (T15). Suite total now 140 (45+38+51+6).
- Control run: abcabc corpus b32 now climbs monotonically to acc 1.0 (pre-fix: oscillated ~0.3).

## Guard removal history / re-enabling
- Original constraint: B=1 max 536,870,912 batch×syn ⇒ batch cap 32 bit only at ≤16.8 M syn.
- If re-enabling, prefer configurable limit (flag/env) over hard 4 GiB literal (gpu.rs ~670-678).

## Parameter reference
- README.md now has a full `## Parameters` section (added 2026-12-07): per-mode governance
  tables (TRAIN_FLAGS/RUN_FLAGS/GEN_FLAGS in src/main.rs; hand-rolled parser, exit 2 on
  foreign flags), all 18 train + 5 run + 6 generate flags with defaults/ranges/mechanisms,
  learning-rate scaling, memory sizing, savefile persistence & --load override semantics
  (CLI η stamped only when loaded meta.eta==0 && eta_out==0; topology + neuron
  hyperparams always come from the file; --seed/--steps/--learn NOT persisted).
- Key defaults: eta 0.005 / eta-out 0.001 / lambda-reg 0.001 / window 32 / batch 1 (cap 32)
  / hidden cap 2048/layer (--allow-big) / tau-a 2000 ms / beta 0.07 / alif-fraction 0.25
  / refrac 2 / r-target 10 Hz / fb-scale 1.0 / seed 42 / len 64 / temperature 0 (argmax).
- Fixed constants (not flags): τ_m 20 ms, γ_pd 0.3, dt 1 ms, v_th 1.0, τ_out 20 ms, τ_r 100 ms.

## Project quirk
- Source files: src/main.rs (CLI+governance), src/topology.rs, src/gpu.rs, src/shaders.wgsl,
  src/savefile.rs, src/train.rs — NOT src/engine.rs / src/cli.rs / src/topo.rs.
