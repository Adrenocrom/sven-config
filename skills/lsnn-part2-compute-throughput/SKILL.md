---
name: lsnn_part2_compute_throughput
description: 'lsnn improvements.md Part-2 status: spike-skip (deliver/readout guards, bit-exact) + --steps-per-byte K implemented, adversarial review BLOCK fixed (C1 self-prediction targets, M1 empty-line, train.rs mask leak), 225/225 green twice, +13.7% learn throughput'
tags:
- lsnn
- wgpu
- wgsl
- spike-sparse
- steps-per-byte
- eprop
- gpu-contract
- performance
created_at: '2026-12-09T20:37:54.041129771+01:00'
---

# lsnn improvements.md Part 2 (Compute & Shader Throughput) — status + decisions (2026-12-09)

## Status
- **2.1 spike-skip + 2.3 --steps-per-byte: IMPLEMENTED, adversarially reviewed (BLOCK → fix wave → cleared), 225/225 green twice on RTX 5060 Ti.** 2.2 declined by design evidence. Artifacts in repo root: `part2_design.md` (binding spec), `part2_review.md` (+ FIX WAVE section), DONE blockquote in improvements.md §2.
- Wave order was: design agent + baseline probe → wave 1 (2.1) → wave 2 (2.3) → adversarial review → fix wave (C1/M1/M2/M3/m1/n1/m2-doc).

## 2.1 spike-skip (event-driven) facts
- Guards in `deliver` (workgroup-uniform: gid.z/gid.y shared per 64 lanes) and `readout` (per-lane predication): `let zc = NEUR[...].z; if (zc != 0.0) { acc = acc + W[...]*zc; }` — accumulation expression VERBATIM, order untouched.
- Bit-exactness proof: z is exactly +0.0/+1.0 (produced via `select(0.0, 1.0, z)` CT_Z_BINARY pattern); `acc + ±0.0 == acc` incl. fma contraction; NVIDIA-615-safe control-flow-only guards (`let keep`/materialized-bool banned by drift guard strings CT_SKIP_GUARD/CT_Z_BINARY/CT_EPROP_STORE/CT_DENSE_REF).
- Input layer needs NO skip: one-hot byte feed is already event-driven (1 weight element/thread).
- e-prop kernels are NOT z-gateable: eligibility consumes leaky trace history even on silent steps (skip would change the gradient) — spike-skip scoped to FORWARD deliver/readout only.
- Active-spike lists REJECTED with numbers: prefix-scan compaction is deterministic but needs host sync → violates no-in-window-sync contract, <5% additional win over the plain guards.
- Test-only `deliver_dense`/`readout_dense` verbatim copies live in shaders.wgsl, NOT in gpu.rs Pipelines; zero new GPU buffers; T26 pins: 19 `@workgroup_size(64)` kernels (17 production + 2 dense), 4 GiB guard exact message, guard breakeven B=23/22 arithmetic (B=22 additionally dies in wgpu binding-size limit — engine uses B=13 as just-under fixture).
- T23: raw-buffer-bits identity across 4 pipelines; arms mixed (~2.7% firing)/all-silent/all-firing; silent arm pins exact CUR/Y passthrough (±0.0, incl. −0.0 dense terms). T24: production-engine frozen determinism, all-silent `Y == kappa·Y_prev + bias` bit-exact vs host op-order, learn determinism, all-layers-advance.
- Perf (debug in-process rig [1024,2048] B=32, 1 MiB SplitMix64 ring seed 0xBA51_1E7E, 20 warmup + 60 measured learn windows): baseline 0.562 windows/s / 575.0 byte-steps/s → 0.635/0.639 / 649.9/654.6 (+13–13.7%). Frozen ~10.0–10.9 w/s. Learn still bounded by update_eprop EPSAP traffic.

## 2.3 --steps-per-byte K facts
- Flag: default 1 = bit-identical legacy on every path (T25(i) pins train/run/chat/generate + burn-in(masks=0) raw bits); validation 1..=16 AND K ≤ --window; in TRAIN_FLAGS/RUN_FLAGS/GEN_FLAGS + KNOWN_FLAGS; CHAT aliases RUN_FLAGS.
- Engine: `StepKind {Scored, Frozen, MaskedLearn}`; kinds are PER ENGINE STEP (one kind per batch row; phase-major emission: chunk ts = group ts/K, phase ts%K). Helpers `expand_steps_per_byte(bytes,k,kind)`, `boundary_slots(steps,k)` (boundary row = (m·K+K−1)·B); `run_window_steps_kinds`; `encode_window(kinds)`; `host_outputs(kinds)`. kinds==None keeps the legacy STEPDATA upload expression BYTE-FOR-BYTE; learn-path Frozen slots upload a sentinel; `learn_gates[t] = learn && kind != Frozen`.
- Losses.len() == steps·B ALWAYS; callers consume boundary rows only; Frozen slots on learn calls = GPU 0.0 column (recomputation would fabricate); frozen calls keep legacy recomputation. MaskedLearn = GPU column regardless of no_target_steps (legacy path preserved for kinds==None).
- SAFETY DESIGN: intermediate steps are Frozen, NEVER MaskedLearn — re-teaching a stale DELTA (which survives NO_TARGET steps, see skill lsnn_eprop_state_gotchas) is the hazard.
- Held steps: input repeated; X1IN + EPSA kernels are learn-gated (paused); membrane/Y/rate-EMA/**NEUR.x1 (α·x1+z)** continue every step (`traces` dispatches unconditionally). The first docs falsely said x1 pauses — CORRECTED (review M3).
- Noise cadence: K=1 unchanged; K>1 advances per chunk (README-documented).
- train.rs: phase-major K-group loop, bytes_per_call = window/K; burn-in kinds patch gates on `wtt < masked_steps` (initial version was UNGATED `wtt < burn_bytes` → masked EVERY window when burn-in>0 — leak found by fix-wave coverage, fixed); metrics re-keyed to boundary slots; steps_trained counts scored macro-steps.
- run/chat/gen: feed_line builds NEXT-BYTE targets at group boundaries (interior chunk end → next chunk's first byte; line end → tail_target; empty feed → b'\n'); chat argmax reads pred[K−1]; temperature>0 samples snapshot y after the full group. `run::Totals`/`feed_line` (run+chat) are pub(crate) so T27 drives the REAL production paths.
- T25: (i) K=1 4-shape identity raw bits (ii) one FFF call == 3× 1-step frozen (iii) K=3 learn == manual frozen+scored, held losses exactly 0.0, learn=false control leaves W==init (iv) e2e ×16 HOT START required — cold [3,6,3] never spikes (any K pin would be vacuous) (v) burn-in ×K freeze.

## Review findings (part2_review.md) and fixes
- **C1 CRITICAL:** run/chat learn feeds trained on the FED byte (self-prediction) at EVERY K incl. default 1 → next-byte targets now, K=1 bitwise-identical to legacy replay; T27 pins include b2 NEGATIVE pin (fed-byte targets produce different loss/W bits → regression detectable). Suite was structurally blind (e2e asserted step counts, never losses/weights) — lesson: caller-level target semantics need value-level pins.
- **M1:** empty REPL line fed `vec![b'\n'; k]` pre-expansion → k·k bytes vs steps=k → engine error aborting K>1 sessions → now one K-group; e2e `q_run_k3_empty_line_does_not_error`.
- **M2:** T25(v) had hand-built kinds bypassing train.rs patch + claimed-but-absent rerun pin → T28 on REAL run_train (freeze/unfreeze transition across boundary, run-to-run raw-bits identity, K=1 == t17-rig bitwise) — implementing it EXPOSED the ungated mask leak (extra real bug, fixed one-liner).
- **M3:** false "x1 pauses" doc corrected everywhere (grep-verified).
- **m1:** run_burnin_window kinds rebuild had rejected a legacy-legal frozen masked call (learn=false, no targets, masks>0) → tail kind follows learn gate; accepted/rejected matrix in doc comment; T29 `t29_engine_kinds_validation_guards` pins every new engine Validation guard message + restored shape.
- n1 (nonexistent "kinds=None tail slot" doc) + m2-doc (K>1 noise cadence README note) fixed.

## Test state after part 2
225 green twice: unit 70, batch_control_e2e 1, chat_e2e 3, cli_e2e 14, cpu_contract 54, gpu_contract 83 (T3–T29 + drift guards). tests/baseline_probe_tmp.rs and tests/tmp_bench_part2.rs are comment-only 0-test harnesses preserving metric lines.

## Perf ledger (same debug rig)
| stage | windows/s | byte-steps/s |
|---|---|---|
| baseline (post part-1) | 0.562 | 575.0 |
| after 2.1 spike-skip | 0.635–0.639 | 649.9–654.6 |
| after 2.3 (K=1 default) | 0.628–0.634 (noise) | 643–649 |
| K=3 insight sample | 0.569 @ 96 sim-steps/window | 582.3 (scored slots) |

Release-binary protocol (design §F.8) remains future work. Remaining improvements.md section 2 bullet: none open (2.2 declined with evidence). Section 3 (BPE tokenizer, Adam, Kolen-Pollack FB) is next per the recommended path.
