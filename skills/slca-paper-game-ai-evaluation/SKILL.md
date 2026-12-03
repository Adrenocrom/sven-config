---
name: slca_paper_game_ai_evaluation
description: 'nca snake project: why ES plateaus (deceptive death-vs-survival gradient), Track 2 train-es2 trainer (score-primary fitness + potential shaping) with deep-campaign results and CLI traps'
tags:
- nca
- cellular-automata
- evolution-strategy
- snake
- reinforcement-learning
- reward-shaping
- rust
- troubleshooting
created_at: '2026-11-20T12:52:55.875334892+01:00'
---

# Paper: "Learning NCA without Backpropagation" (paper.md) — evaluation for a game-playing AI

## Paper core (S-LCA proposal, all unmeasured)
- Neural cellular automaton: lattice of cells, Moore r=1 neighborhood, per-cell state a∈R^16 (12 functional + 4 class channels), kernel w∈R^9, update MLP ~8.3k params (NCA-style, per-cell Bernoulli mask p=0.5).
- Three LOCAL learning mechanisms, strictly no backprop: (i) per-synapse coincidence rule + Lenia-style kernel normalization; (ii) per-cell Forward-Forward goodness supervised by a *diffusing teacher field*; (iii) Sipper cellular programming.
- Paper admits (§6): NO temporal credit assignment anywhere — the central open problem.

## Verdict for a small game-playing AI
- PURE S-LCA does not transfer to games: game gives only a GLOBAL, TEMPORAL score.
- "NCA-as-controller + backprop-free training via evolution" is verified precedent (Variengien arXiv:2106.15240 NCA cart-pole; HyperNCA arXiv:2204.11674 ES-trained NCA brains). The exact mix is novel but each pillar is verified.

## Why the original trainer plateaus (2026-11-30 audit, verified)
- Rewards (snake.rs): REWARD_STEP=−0.01/step, REWARD_FOOD=+0.1, REWARD_DEATH=−1.0, score=len−3, no shaping.
- **Deceptive gradient**: dying at step s ≈ −1.0−0.01s, but surviving 220 steps w/o food = −2.2. Return-primary ES fitness therefore *prefers quick death* until the policy eats ≥1 food/11 steps. This, not lack of depth, caused every plateau (ES ret −0.90/score_best 1, σ floor by gen 90; local rpe/foodgated flat ≈−1.02 over 800 eps; foodgated 0.083 = worse than random).
- CLI traps (cli.rs): `train --mode es` CLI default is interpolation **lr 0.01** (≈frozen), NOT the library clone-replace lr 1.0 — always pass `--lr 1.0`. `eval` defaults 9×9/seed42; no held-out seeds existed originally (local trainer trained on the eval list).

## Track 2 (IMPLEMENTED 2026-11-30, tests green): `train --mode es2` / nca `train-es2`
- New trainer `src/train_es2.rs`, untouched snake.rs/trainer Es/local. Fitness**score-primary** (mean score → mean shaped ret → survival steps) via `Fitness::better_than` triple.
- Potential-based shaping (Ng et al., γ-compatible): Φ = −manhattan(head,food); r' = r + coef·(γΦ(s′)−Φ(s)); terminal credit γ·1.0 − Φ(s_T) (Φ(term)=1.0 convention); timeout earns no terminal credit. coef default 0.05.
- CLI `train-es2` defaults lr **1.0**, pop 32 (alias --pop-size), σ-floor 0.08, γ 0.99, h/w 8, max-steps 220, `--shaping true|false`, `--shaping-coef`; CLI↔library default parity is test-guarded (tests/probe_scratch.rs).
- Tests: 166 lib unit (incl. 15 es2) + 6 contract tests (tests/train_es2_track2.rs): score-primary ordering, terminal credit algebra (+7.0 for Φ=−6 @ γ=1), approach>retreat shaped gradient, raw-return bit-parity with plain rollout.

## Deep campaign result (345,618 episodes, 3 seeds × 115,206, ~21 min test-profile)
- pop 48, k 6, gens 400, σ 0.3→decay 0.995→floor 0.08, γ 0.99, coef 0.05, h/w 8, 220 steps → `EXPERIMENTS_ES2_DEEP.md`, rules `target/rule_es2_deep_s{7,21,99}.bin`, regen: `cargo test --test train_es2_track2 -- --ignored`.
- Held-out seed 777, 64 eps: eval mean score 0.328 (s7) / 0.500 (s21) / 0.453 (s99), max ≤3, mean ret ≈ −1.0. **Success bar (score ≥2, ret >−0.5): 0/3.**
- Knob scan (100 gens): k=2 fitness locks onto seed luck (train score_best 2.5, eval 0.167 < random); k=4 fixed generalization (eval 0.708 on its 24-ep list). **k is the most sensitive knob.**
- **Eval hygiene gotcha**: "random baseline" differs per episode list — random scored 0.25/−1.003 on the base-7 24-ep list but 0.047/−1.025 on the seed-777 64-ep list. Always compare on the same held-out list.
- Diagnosis of the remaining gap: train best-so-far plateaus 1.5–1.67, σ floors by gen ~264, episodes still die early (ret ≈ −1.0). Next levers: multi-episode fitness (k ↑ or rank-based/CMA), BFS instead of manhattan Φ, higher coef, slower σ anneal, ES parallelism (embarrassingly parallel; ~1.6 ms/ep single-thread release).

## Runtime facts
- ≈1.6 ms/episode (8×8, single-thread); 34.3 s for 9.6k eps in test profile. 1M eps ≈ 27 min (release, single-thread).
- Long experiments pattern: `#[ignore]`d report-writing tests, executed by temporarily removing `#[ignore]` when only cargo test is available as an executor (restore afterward), or `-- --ignored` from a shell.
- Eval honestly: held-out seed, 64 eps, compare against random on the SAME episode list.

Status: Track 2 implemented + tested (174 pass). Score-primary fixes the *direction* of the gradient, but deep runs still land below the bar — objective fixed, capacity/search-strategy is the next frontier.
