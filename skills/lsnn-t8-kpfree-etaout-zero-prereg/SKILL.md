---
name: lsnn_t8_kpfree_etaout_zero_prereg
description: 'lsnn t8 registered 2026-12-18 (kp-free t1 replication: eta-out 0.0 + eta-bias 0.05; --eta-out validates finite>=0, 0.0 accepted; meta.eta_out has NO 0.0-sentinel — the frozen-model injection is pairwise and t8''s loaded artifact is immune'
tags:
- lsnn
- t8
- eta-out
- eta-bias
- savefile
- pre-registration
- unigram-attractor
- kp
created_at: '2026-12-18T10:47:47.077533201+01:00'
---

## t8 — kp-free replication of the t1 channel (registered 2026-12-18, PRE-RUN)

### Validated engine facts (the two pre-edit checks)
1. `--eta-out` accepts **0.0**: src/main.rs parse arm (`"--eta-out" => f.eta_out = num_f32(...)`), validation pass (src/main.rs:1000-1002) `finite >= 0`, and the field doc says explicitly "0 = a legitimate off switch for the readout-bias learning". NOT strictly > 0. (Same rule for `--eta-bias` and `--l2-wout`.)
2. **Load-sentinel finding**: `meta.eta_out` has NO 0.0-sentinel of its own. The only eta_out-sentinel behaviour is the PAIRWISE frozen-model injection in train.rs `load_or_build_model` (src/train.rs:1193-1197): `if m.meta.eta == 0.0 && m.meta.eta_out == 0.0 { m.meta.eta = cli.eta; m.meta.eta_out = cli.eta_out; ... }` — it fires only for OLD all-zero-rates files, never when eta ≠ 0. The 0.0-sentinel-with-substitution convention belongs to `meta.eta_bias` (`if m.meta.eta_bias == 0.0 { fill from CLI }`) and identically `meta.l2_wout` — both IRRELEVANT for t8 because t8 stores eta_bias 0.05 > 0 (authoritative) and l2_wout 0.0 (injection resolves 0.0 → 0.0, a no-op; and a resolved 0 is never rewritten). Engine learn-guard (src/gpu.rs:2571-2575) rejects only the all-three-zero meta; the documented bias-only learner (--eta-out 0 with eta_bias > 0) is explicitly accepted. ⇒ a loaded `runs/t8.lsnn` (eta 0.01 / eta_out 0.0 / eta_bias 0.05) keeps the WOUT-frozen + bias-learning schedule unchanged; no trap.

### t8 registration state
- Command = t5 with EXACTLY ONE delta `--eta-out 0.008` → `0.0` (rate-freeze of WOUT at exact zero, NO --l2-wout flag): `lsnn train --source corpus.txt --hidden 1024,1024 --window 64 --batch 1 --steps 3000 --adam on --kp off --learn-bias off --eta 0.01 --eta-out 0.0 --eta-bias 0.05 --init-wout zero --seed 42 --save runs/t8.lsnn`
- Wired into run_experiments.sh: header chain, TASKS, write_usage, build_t8 (after build_t7), gate_escape comment + verdict dispatch alternation, show_plan printf (rewritten: "(D) analysis DONE ... t8 REGISTERED"), heredoc t8 paragraph, main dispatch. task.md: t8 PRE-REGISTRATION after the t7 RESULT (task.md:381).
- Banner: hyper line prints `eta_out 0 eta_bias 0.05 l2_wout 0` (print_banner states EFFECTIVE meta rates, src/train.rs:1377-1408).
- Pre-registered success criterion (task.md): final loss in [3.0, 3.3] AND OUTBIAS l1 >= 50 with continued growth (t1 signature without kp: t1 = 3.240/0.144, WOUT rel_l1 1.0123, BIAS l1 174.4896); DECISIVE discriminator vs t5/t5b = NO ~win-225 OUTBIAS freeze. Verdict file rides gate_escape and may print STALLED for a SUCCESS (~3.1/0.15 is under the literal loss < 2.7 / acc > 0.20 4-of-6 thresholds) — classify ESCAPED_EFF vs STALLED in the RESULT block per pre-registration, record the verdict word as-is.
- Contingency (B) (flat + win-225 re-freeze) = the designated BUG-DETECTOR outcome → full bias-path runtime audit (reduce_bias, onehot delta, eval path) before any new register. (C) any 11-21-band row with WOUT ~ 0 = true anomaly (band needs WOUT mass per the one-step-event finding). (D) OUTBIAS >= 50 but loss plateaus > 3.4 → eta-bias ladder t8b 0.15 or logit temperature/|Y| clamp.
