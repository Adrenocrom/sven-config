---
name: lsnn_part2_ksteps_kinds_semantics
description: 'lsnn Part-2 2.3 K-steps-per-byte implemented 2026-12-09: StepKind {Scored,Frozen,MaskedLearn} is PER ENGINE STEP (one kind = whole batch row), phase-major training expansion, learn-path Frozen host losses = GPU column verbatim; T25 pins + bench numbers'
tags:
- lsnn
- wgpu
- eprop
- steps-per-byte
- stepkind
- gpu-contract
- t25
created_at: '2026-12-09T15:21:33.067478837+01:00'
---

---
name: lsnn_part2_ksteps_kinds_semantics
description: 'lsnn Part-2 2.3 K-steps-per-byte implemented 2026-12-09: StepKind {Scored,Frozen,MaskedLearn} is PER ENGINE STEP (one kind = whole batch row), phase-major training expansion, learn-path Frozen host losses = GPU column verbatim; T25 pins + bench numbers'
tags: [lsnn, wgpu, eprop, steps-per-byte, stepkind, gpu-contract, t25]
created_at: '2026-12-09'
---

# lsnn Part 2 sub-step 2.3 (K steps per byte) — implemented 2026-12-09, 221 tests green ×2

Status: SHIPPED in the same session as the wave-2 part-2 assignment. src/train.rs,
run.rs, chat.rs, gen.rs, main.rs (+4 cfg structs), README; tests/gpu_contract.rs
APPENDED t25_ksteps_drift_guard_strings + t25_steps_per_byte_semantics (i)–(v);
src/tests.rs appended flag pins. NO WGSL/savefile/topology/rng edits, zero new GPU
buffers, T26 count 19 unchanged.

## The two gotchas that cost the most (do not re-derive)

1. **StepKind is PER ENGINE STEP, not per slot.** `kinds.len() == steps` (the
   engine validates with `GpuError::Memory("kinds length must equal steps …")`).
   One kind covers the WHOLE batch row of that step (§D.2(2): "per step t").
   First implementation expanded per stream (group-first, B-major), producing
   kinds of len steps·batch → `batch_control_e2e` b8/b32 died instantly and a
   B>1 engine step would have MIXED phases across streams with no per-step kind
   able to describe the row. Fix: PHASE-MAJOR emission — engine step ts of a
   call = byte group `ts / K`, phase `ts % K`; the row carries every stream's
   byte of that group; boundary slot of group m = `(m·K + K−1)·B + bb`.
2. **host_outputs Frozen on a LEARN call must take the GPU loss column
   verbatim (exactly 0.0)** — the held step uploaded the sentinel (learn-path
   Frozen ⇒ NO_TARGET upload rule), so recomputing from the caller's inert
   target bytes gave 5.5 in T25 (iii). Rule: `Frozen` ⇒ GPU column (0.0) when
   learn, legacy frozen path (recompute when targets present) when learn=false.
   MaskedLearn ⇒ GPU column always; Scored ⇒ host recompute (legacy arm).

## Contracts landed

- gpu.rs: `pub enum StepKind {Scored, Frozen, MaskedLearn}`; `encode_window(…,
  kinds: Option<&[StepKind]>)`; `run_with_kinds` (None = byte-identical legacy);
  `run_window_steps_kinds(.., &kinds, steps)`; run_burnin_window = kinds wrapper
  (`masks==0` ⇒ None kinds run); `run_window_steps` still exists (test-target
  contract API, #[allow(dead_code)]); pub `expand_steps_per_byte(bytes,k,
  boundary_kind) -> (Vec<u8>, Vec<StepKind>)` + `boundary_slots(steps_expanded,
  k) -> Vec<usize>`; learn_gates[t] = learn && k[t] != Frozen.
- Engine::from_model signature UNCHANGED (K lives in mode cfgs — no test churn).
- train.rs: chunking bytes_per_call = window/K floor; burn-in at BYTE-group
  granularity (`burn.min(T)` byte groups MaskedLearn via kinds patch); metrics
  keyed on boundary slots only; `trained_added += window` counts BYTES.
- run/chat: feed_line carries K; empty-line feed = ONE K-group; frozen tail/
  seam/reply bytes = one Frozen K-group per call; pred read at boundary (K−1).
  chat/generate: debug_assert now `pred.len() == K`, message "steps K, batch 1".
- main.rs: `--steps-per-byte` in TRAIN_FLAGS/RUN_FLAGS(=CHAT alias)/GEN_FLAGS/
  KNOWN_FLAGS; Flags default 1; validate `1..=16` AND `K <= window`
  (MAX_STEPS_PER_BYTE = 16); banner line in all four modes
  `steps-per-byte: K (each input byte held K simulation steps; scored at the group boundary)`.
- Pre-existing test that had to change: src/tests.rs
  mode_governance_rejects_foreign_flags' exact `accepted:` literal (GEN_FLAGS
  grew) — semantic pin unchanged, literal follows the list.
- Bench (pinned protocol, K=1, ×2): windows/s 0.634 / 0.628 (wave-1 band
  0.635–0.639 — no regression beyond noise); K=3 insight sample: 0.569
  windows/s at steps_per_window=96 — only −10% vs K=1 because K−1 of every 3
  steps per group are FROZEN (skip update_eprop's 1.34 GB/step), NOT the naive
  1/3 rate. Bench re-neutralized comment-only with the lines preserved.
