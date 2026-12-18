---
name: lsnn_part2_fixwave
description: 'lsnn Part-2 fix wave 2026-12-09: C1 run/chat next-byte targets restored (K=1 byte-identical, T27 pins), M1 empty-line K>1 (expand single \n byte), M2 found+fixed ungated train burn-in kinds patch (T28 real-path freeze/transition pins incl. K=1==t17-rig bitwise), M3 x1-continues docs, m1 run_burnin_window frozen shape restored (T29 guard-message pins)'
tags:
- lsnn
- eprop
- steps-per-byte
- burn-in
- gpu-contract
- t27
- t28
- t29
created_at: '2026-12-09T20:29:48.292278401+01:00'
---

# lsnn Part-2 FIX WAVE (2026-12-09) — C1/M1/M2/M3/m1/n1 resolved, 225 tests ×2 green

Fix wave over the adversarial part2_review.md BLOCK. All findings' demanded pins landed; suite 225/225 green three times (70 unit + 1 batch + 3 chat + 14 cli + 54 cpu + 83 gpu; gpu_contract +T27/T28/T29, cli_e2e +q_run_k3_empty_line). Do NOT re-derive:

## C1 fix pattern (run/chat feed_line next-byte targets)
- The 2.3 kinds refactor had callers pass `exp_targets = fed bytes repeated K×` — self-prediction. Correct per-batch B=1 streaming rule: boundary step's target = the byte AFTER the group: (a) in-line: the next expanded-row byte (`exp[ts+1]`, equals next fed byte since every slot of a group carries the same byte); (b) interior chunk end: NEXT CHUNK's first byte (`line[done+n_bytes]`) — the legacy full-line target vector `line[1..]+tail` sliced verbatim; (c) final slot: `tail_target` (line's own '\n' / EOF-follow byte / empty feed's '\n'). Never invent a byte.
- Held (Frozen) slots carry the inert fed byte (engine uploads NO_TARGET on learn-path Frozen steps). Pass the SAME slice for frozen calls (learn=false) — the legacy shape passed targets on frozen line feeds too (host recompute scores them).
- K=1 degenerates to the exact legacy slice (regression bar: byte-identical pre-part-2).

## M2 discovered a REAL extra bug: ungated burn-in kinds patch
- train.rs's kinds patch was `mask_group = wtt < burn_bytes` — UNGATED to reset windows (pre-2.3: `if masked_steps > 0 { run_burnin_window(.., masked) } else { run_window(..) }`), leaking the mask into EVERY window whenever --burn-in>0. Fixed to `wtt < masked_steps` (masked_steps = burn_bytes on reset windows, 0 elsewhere). T28 (A2) pins the fix negatively: run_train at K=1 (burn=2,reset=3) == t17_train(2,Some(3)) rig BITWISE — the ungated patch fails there.
- Freeze algebra for clean burn pins: λ_reg=0 + DELTA cold from reset_state ⇒ LJ = ΣFB·δ + λ(rate−rt) = 0 EXACTLY on masked steps ⇒ W/WOUT/BIAS all bit-frozen (with λ>0, W creeps — the e-prop-gotchas skill says never pin W no-drift; with λ=0 you may).
- Masked→unmasked per-call transition needs reset+mask on the SAME window (reset_every=1 at K>1: every i≥1 both resets AND masks — cold DELTA). A mask WITHOUT same-window reset = stale-DELTA masked groups ⇒ losses ≠ 0 (first T28 draft did exactly that; loss 5.43 ≠ 0 exposed it).
- run_train observability trick: run_train(steps=n) is prefix-consistent (deterministic schedule; readbacks state-free) ⇒ run steps=1..N saving to distinct files reconstructs the per-window trajectory through the REAL path.
- Hot-start (×16 input weights) still mandatory even for REAL-path freeze pins (silent cold [3,6,3] makes freeze==unfreeze comparisons vacuous).

## M3: x1 does NOT pause — doc truth
- `traces` (P7) dispatches UNCONDITIONALLY in encode_step (outside both `if learn` blocks) and writes NEUR.x1 = α·x1 + z every step incl. held ones. Only X1IN (trace_input, learn-gated) and EPSA (update_eprop) pause on held steps. Boundary eligibility e = ψ·(x1^{t−1} − β·ε_a) includes trace history ACROSS held steps. Old "NEUR.x1/X1IN deliberately PAUSE" phrasing was FALSE in README/gpu.rs module docs/cfg comments.

## m1+n1: run_burnin_window frozen masked call
- Pre-2.3-legal (learn=false, targets=None, masks>0) must stay accepted: tail kind = Scored on learn calls, Frozen on frozen calls (Frozen tail + learn=false = legacy `Some(tg) if !masked` upload verbatim; host Frozen arm = legacy recompute/0.0). Accepted/rejected matrix now in the wrapper doc; T29 pins all shapes bitwise + every guard message exactly (kinds-len, Scored-needs-targets, kinded stale-DELTA, legacy stale-DELTA, bytes-len, steps-range) and the all-Frozen learn call stays LEGAL.

## Test-infrastructure conventions landed
- `feed_line`/`Totals`(+loss_sum) made `pub(crate)` in run.rs/chat.rs = TEST HOOK ONLY (gpu_contract.rs textually includes src/run.rs, src/chat.rs, src/train.rs via `#[path] mod` + `mod train` addition — train.rs needs `mod rng` too). The T27/T28 pins drive the REAL production paths from the include, not copies. Behavior-neutral; production call sites unchanged.
- engine-level vs e2e split justified in-test: raw-loss/W-bit comparisons need the engine (gpu_contract); user-visible K=3 session shape (exit 0, tapes, steps_trained) rides cli_e2e.
- gpu_contract append-only held: only additions (mod train/run/chat, helpers, T27/T28/T29).
