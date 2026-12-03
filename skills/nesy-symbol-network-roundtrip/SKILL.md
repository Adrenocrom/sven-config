---
name: nesy_symbol_network_roundtrip
description: 'Neuro-symbolic round-trip pipeline: predicate-logic knowledge → neural network injection (LTN/KENN/semantic loss/DeepProbLog/KG embeddings), retraining dangers (reasoning shortcuts, forgetting, remedies), extraction families (LEN, TREPAN, DeepRED, ComplEx-NNE, PySR), verification loop'
tags:
- neuro-symbolic
- predicate-logic
- knowledge-injection
- semantic-loss
- rule-extraction
- logic-explained-networks
- continual-learning
- knowledge-graph-embeddings
created_at: '2026-12-01T08:47:57.555231329+01:00'
---

# Neuro-Symbolic Round Trip: Predicate Logic → Network → Retrain → Extraction

Synthesis of two research reports (Dec 2026): `symbol_to_network_report.md` + `network_to_symbol_report.md` in workspace root. Paper bibliographies live in skills `nesy_symbol_to_network_bibliography` / `nesy_network_to_symbol_bibliography`.

## Core loop (the "3rd wave" design pattern)

```
formalize KB (FOL/Horn/KG triples) → inject into network → train/retrain
  → extract symbolic theory → VERIFY (solver/model checker) → re-inject refined theory
```

Historically proved in the 1990s (KBANN/M-of-N, Towell & Shavlik 1993; Connectionist Scientist Game, McMillan/Mozer/Smolensky 1991): the extracted/refined theory was simpler AND more accurate than either the data or the injected rules alone. Reality check: most modern systems stop after one round — the robust loop is still open research (Colelough & Regli 2025).

## Why soft logic works at all

Semantic loss (Xu et al. 2018) **exactly equals** the product t-norm semantics of the constraint — differentiable, computable via compiled decision diagrams. T-norm choice ↔ loss function is a principled correspondence (Giannini 2019): product ≈ cross-entropy-like, Gödel min → sparse subgradient signals, Łukasiewicz → bounded subtraction. Full FOL is undecidable → relax truth values to [0,1] via t-norms, or restrict to Horn/Datalog (polynomial data complexity, terminates with recursion).

## 4 injection mechanisms (symbol → network)

| Where KB lives | Methods | Notes |
|---|---|---|
| KB = scoring structure (network IS the knowledge) | KG embeddings: TransE (h+r≈t), ComplEx (Hermitian dot), RotatE (relations as complex rotations) | Misses ontology level — fixable by hierarchy-aware losses (+15.5% MRR on BioKG, Kronström & King 2026) |
| KB = loss: `L = CE(data) + λ·Sat(KB)` | LTN / Real Logic (constants→vectors, predicates→small nets, backprop through logic graph); semantic loss; STE-based discrete constraint loss (works with zero labels!); pseudo-semantic loss for autoregressive LLMs | T-norm choice is a hyperparameter |
| KB = architecture layers | KENN: residual clause layer with **learnable clause weights** — learns to IGNORE wrong rules if data contradicts; LYRICS; concept logic gates (C-CBM) | Robust to imperfect knowledge |
| KB = program | DeepProbLog (neural predicates inside probabilistic program), DeepGraphLog (2025) | Exact by construction, but symbolic inference cost explodes |

Key interfaces: **class→concept implications** (Melacci: KB injection as adversarial detector; knowledge-driven active learning: label only samples that violate the KB), **constraint satisfaction as first-class metric** (accuracy hides reasoning-shortcut drift).

## Retraining dangers (the part nobody expects)

- **Reasoning shortcuts** (Marconato, ICML 2023): network satisfies ALL rules perfectly while grounding concepts degenerately — rules pass, semantics silently dead. Constraint-satisfaction-as-metric alone does NOT detect this.
- **Forgetting**: fine-tuning erodes both the knowledge and the semantic grounding. Naive continual learning ignores the KB.
- **Remedies**: COOL concept rehearsal (replay at CONCEPT level, not data level); NeSyBiCL symbolic retention (symbolic reasoner = long-term store, neural module adapts); version + re-inject KB every fine-tune (cheap in loss/residual layers); freeze/regularize verified clause weights; LTLZinc benchmark for temporal+continual NeSy testing.
- Design maxim: **knowledge is a prior, not a hard constraint** — unless verification-grade compliance is required (only CMR/concept-memory reasoning supports formal pre-deployment checks, Debot 2024).

## Extraction families (network → symbol) — match to representation

| Network type | Extraction | Ref |
|---|---|---|
| Predicate/concept inputs (LEN) | read FOL formulas off semantic top layer — injection & extraction share one representation = native round trip | Ciravegna 2023 (AIJ), PyTorch Explain! 2021 |
| Concept bottleneck | concept→label rule = pre-planted extraction (easy half) | Koh 2020; label-free CBMs Oikarinen 2023 |
| Raw features | TREPAN oracle-query tree distillation (most-used blueprint); DeepRED per-layer Horn recursion (thousands of clauses for 5-layer MNIST — fidelity vs size wall) | Craven 1995; Zilke 2016 |
| KG/relational | ComplEx-NNE: Horn rules FROM embedding geometry, re-scored against facts; differentiable rule learning (weights ARE rule confidences) | Omran 2019; Yang 2017; survey Zeng 2023 |
| Numeric laws | symbolic regression (PySR) on network outputs | Cranmer 2023 |

Permanent tension: **fidelity vs accuracy vs comprehensibility** — no method dominates all three (Tickle 1998). Deep+FOL faithful = combinatorially explosive.

## Verification (the tractable half)

Solvers/model checkers/SMT on the EXTRACTED theory is mature; verifying that extraction completely captures the network (soundness+completeness) is open (Renkhoff et al. 2024, IEEE TAI survey). Extracted rules inherit network overconfidence; rule-level uncertainty calibration is a young niche (Lee & Kim 2021).

## Recommended pipeline (for a from-scratch implementation)

1. Represent KB as predicates/concepts → build a **LEN or concept-bottleneck architecture** (predicates are inputs+outputs ⇒ extraction is native, not retrofitted).
2. Train with `L = CE + λ·Sat(KB)` (LTN/semantic loss style; KENN if rules may be wrong).
3. Protect retraining: concept rehearsal + KB re-injection + monitor constraint satisfaction.
4. Extract FOL from the logic layer (LEN read-off).
5. Verify extracted theory with solver; then iterate — historically this loop beats one-way pipelines.
6. If knowledge is relational (triples/Datalog): TransE/RotatE embeddings → ComplEx-NNE rule induction instead.

## Open problems of the field (late 2026)

Semantic alignment (shortcuts, concept alignment); cost of exact symbolic inference in training (Marra 2026 names these two as the durable challenges); honest temporal/continual benchmarks; LLM-mediated theory proposal/repair: verified knowledge or plausible pseudo-theories?
