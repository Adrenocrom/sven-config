---
name: lsnn_part1_memory_vram
description: 'lsnn improvements.md Part-1 status: subtask A (fused shared fixed-point DELW + f16-pair EPSA) implemented & reviewed SHIP 2026-12-09; designs for B (rank-1 eligibility O(N)) and C (CSR sparsity) summarized with recommended order'
tags:
- lsnn
- wgpu
- eprop
- vram
- f16
- atomics
- wgsl
- memory-optimization
created_at: '2026-12-09T09:34:20.668421449+01:00'
---

# lsnn improvements.md Part 1 (Memory & VRAM) — status + designs

## Status (2026-12-09)

- **Subtask A (A.2.1 fused DELW + A.2.2 f16 EPSA): IMPLEMENTED, reviewed (SHIP), 214 tests green twice on RTX 5060 Ti.**
  - A.2.1: DELW = ONE shared `array<atomic<i32>>` (syn slots, 4 B/syn TOTAL, no batch factor). Streams `atomicAdd` fixed-point contributions `clamp(i32(round(d·2^23)), ±(2^26−1))` (DEW_SCALE=8388608.0, DEW_I_CLAMP=67108863). reduce_apply = read-mean-reset: `mean = f32(sum)/(2^23·B)`, unchanged clamp math (|ΔW|≤0.05, |W|≤8), `atomicStore(&DELW[g],0)`. Integer atomics are order-independent ⇒ bit-reproducible (replaces "no atomics" contract). 32·(2^26−1) < 2^31 — no wrap, pinned by coupling test.
  - A.2.2: EPSA = `array<u32>` packed RTNE f16 PAIRS (`b·ceil(syn/2)` words, low=even syn). Recurrence in f32, only storage quantizes. Manual `f16_pack`/`f16_unpack` in WGSL + bit-for-bit host mirrors (`f16_pack_host`/`f16_unpack_host`), NO `enable f16` feature. Sign at bit 15 (of the 16-bit half), subnormals exact, overflow saturates ±65504. update_eprop PAIR-VECTORIZED (one lane = one word = 2 synapses; single packed store; odd-span tail stays 0.0). Savefile section 7 stays f32 (VERSION 4 unchanged); upload_state validates |v| ≤ 65504 (`GpuError::Validation("epsa value out of f16 range")`).
  - 4 GiB pre-flight guard re-enabled (DELW syn·4 + EPSA b·ceil(syn/2)·4 + DELWOUT b·osyn·4).
  - Memory: [1024,2048] B=32: was 2.68 GiB eligibility → ~0.7 GiB (−75%). Tests: T22 (`t22_epsa16_pair_boundaries` on odd-span [3,6] — NOT [3,6,3], span is even there; `t22_delw_saturation_pin`). T15 tolerance-based (1.5e-6) stays green; T16 bit-exact via pack∘unpack identity.
  - Gotcha: WGSL `round` = ties-to-even vs Rust `f32::round` = half-away-from-zero; host mirror `dew_quant_host` handles this + f64 clamp compare (DEW_I_CLAMP not f32-representable).
- **Subtasks B (rank-1 factorization) and C (sparsity): NOT implemented — designed only.**

## B design summary (rank-1 eligibility, O(B·N) state)

- e_t = G_j·χ_i with `G_j = ψ_j·(1 − β_j·P_j)`, `P_j = ᾱ_j·P_j + ψ_j` (ᾱ = layer ρ frozen; EXACT for LIF β=0 incl. ALL input synapses; approx for ALIF, low single-digit % error, e-prop itself is already an approximation).
- Deletes EPSA (B×syn), DELW (B×syn), DELWOUT (B×osyn) → P (B×hidden_total), EOUT (B×hidden_total): 2.79 GiB → ~1.2 MiB @ [1024,2048] B=32 (−99.96%). Apply stays O(syn) (batch-mean of B rank-1 terms is rank ≤ B) but drops B×syn streaming reads (~340 MB/step → <1 MB).
- update_out is hideously simple: DELWOUT = δ ⊗ e_out exactly → store EOUT[e_j], reduce_out computes η·mean_b(δ_k·EOUT_j) on the fly.
- Savefile VERSION 5, new SEC_EPSR=9 (P accumulator f32); v2–4 files load with P=0 (cold ε history, documented). Keep dense kernels as `_dense_ref` test-only; new rig test dense-vs-factorized ([3,6,3] mixed LIF/ALIF, ≤1e-3 LIF / ≤1e-2 ALIF); t11 golden stays.
- Effort 2–3 weeks. A.2's f16 packing is discarded if B lands; A.2.1's shared-DELW apply machinery survives in modified form.

## C design summary (80–90% block/CSR sparsity, concept)

- Per block CSR: indptr/indices u32 + values f32 in place of dense span; masks derived deterministically from topology hash (NOT --seed, which isn't persisted). deliver inner loop walks CSR row. W_sparse ≈ syn·p·8 B (break-even p=0.5, win at ≤60% density). Masks fixed ⇒ no gradient to pruned synapses. Savefile stays dense. Effort 2–4 weeks.

## Recommended global order (from the design pass)

1. A.2.1 → 2. A.2.2 → 3. verification sweep (done 2026-12-09) → 4. B **only if** VRAM still binds or bandwidth matters → 5. C on top.
