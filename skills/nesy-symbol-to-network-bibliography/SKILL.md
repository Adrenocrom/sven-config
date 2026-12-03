---
name: nesy_symbol_to_network_bibliography
description: 'Web-verified bibliography (Dec 2026) of neuro-symbolic AI papers in the "symbolic knowledge → neural network" direction: LTN, DeepProbLog, semantic loss, KENN, KG embeddings, continual learning.'
tags:
- neuro-symbolic
- bibliography
- logic
- knowledge-graph-embeddings
- continual-learning
- first-order-logic
created_at: '2026-12-01T08:00:53.578969549+01:00'
---

# Neuro-symbolic AI: symbol → network direction — verified bibliography (checked Dec 2026)

All entries verified via arXiv API / NeurIPS proceedings pages. Citations as Name (Year).

## Knowledge representation & surveys
- Badreddine, Garcez, Serafini, Spranger (2022) — Logic Tensor Networks, Artificial Intelligence 303:103649 (arXiv:2012.13635). Real Logic: many-valued, differentiable FOL grounded on feature vectors.
- Serafini & Garcez (2016) — original LTN (arXiv:1606.04422).
- Garcez & Lamb (2023) — Neurosymbolic AI: The 3rd Wave, Artif. Intell. Rev. (arXiv:2012.05876).
- De Raedt, Dumančić, Manhaeve, Marra (2020) — From Statistical Relational to Neuro-Symbolic AI, IJCAI (arXiv:2003.08316) — 7-dimension mapping of SRL ↔ NeSy.
- Dumbrava & Tsamoura (2026) — Rule-Based Languages for Neurosymbolic AI, RuleML+RR 2026 (arXiv:2610.07313) — surveys Datalog/ASP/probabilisticLP, >50 systems.
- Marra, Genevès, Bienvenu, Schiex, Thiébaux, Maniu (2026) — Challenges, Opportunities, and Misconceptions in NeSy AI (arXiv:2611.09356) — semantic alignment + symbolic-inference cost are the two central challenges.
- Yang, Shao, Guo et al. (2025) — NeSy for LLM reasoning survey, IJCAI survey track (arXiv:2508.13678) — Symbolic→LLM / LLM→Symbolic / LLM+Symbolic.

## KG embeddings
- Bordes, Usunier, Garcia-Duran, Weston, Yakhnenko (2013) — TransE, NIPS 2013 (papers.nips.cc/paper/5071) — relations as translations e_s + e_r ≈ e_t.
- Trouillon, Welbl, Riedel, Gaussier, Bouchard (2016) — ComplEx, ICML 2016 (arXiv:1606.06357) — Hermitian dot product; symmetric+antisymmetric.
- Sun, Deng, Nie, Tang (2019) — RotatE, ICLR 2019 (arXiv:1902.10197) — relations as rotations in complex space; self-adversarial negative sampling.
- Chen, Hu, Jimenez-Ruiz, Holter, Antonyrajah, Horrocks (2021) — OWL2Vec*, Semantic Web journal (arXiv:2009.14654) — OWL ontology embedding: graph structure + lexical info + logical constructors.
- Kronström & King (2026) — hierarchy-aware semantic losses for KG link prediction (arXiv:2608.22981) — box-embedding subclass losses, MRR gains on AIFB/CoDEx/BioKG.

## Network construction from logic
- Manhaeve, Dumančić, Kimmig, Demeester, De Raedt (2018/2019) — DeepProbLog, NeurIPS 2018; extension arXiv:1907.08194. Neural predicates inside ProbLog.
- Xu, Zhang, Friedman, Liang, Van den Broeck (2018) — Semantic loss, ICML 2018 (arXiv:1711.11157) — L(x) = -log P(∧(v↔x)) of constraints.
- Ahmed et al. (2024) — Semantic loss compendium chapter (arXiv:2405.07387); pseudo-semantic loss for autoregressive models (arXiv:2312.03905).
- Yang, Lee, Park (2022) — Injecting logical constraints via straight-through estimators, ICML 2022 (arXiv:2307.04347, PMLR 162:25096).
- Daniele & Serafini (2020) — KENN: Knowledge Enhanced Neural Networks (arXiv:2009.06087); relational extension (2022, arXiv:2205.15762) on Citeseer. Weighted clauses as residual layer, learnable clause weights, robustness to wrong knowledge.
- Marra, Giannini, Diligenti, Gori (2019) — LYRICS, ECML PKDD 2019 (arXiv:1903.07534) — FOL constraints bind to any TF graph.
- Marra et al. (2020) — Deep Logic Models (arXiv:1901.04195); Relational Neural Machines (arXiv:2002.02193).
- Ciravegna, Barbiero, Giannini, Gori, Lió, Maggini, Melacci (2022/2023) — Logic Explained Networks, AI Journal 2022 (arXiv:2108.05149); entropy-based LENs (Barbiero, Ciravegna et al., AAAI 2022, arXiv:2106.06804).
- Melacci, Ciravegna, Sotgiu, Demontis, Biggio, Gori, Roli (2022) — Domain knowledge alleviates adversarial attacks in multi-label classifiers, IEEE TPAMI 44(12) (arXiv:2006.03833) — FOL constraints in semi-supervised learning.
- Ciravegna, Precioso, Betti, Mottin, Gori (2023) — Knowledge-driven Active Learning, ECML 2023 (arXiv:2110.08265).
- Debot, Barbiero, Giannini, Ciravegna, Diligenti, Marra (2024) — Concept-based Memory Reasoner (arXiv:2407.15527).
- Kikaj, Marra, Geerts, Manhaeve, De Raedt (2025) — DeepGraphLog (arXiv:2509.07665) — layered NeSy with graph neural predicates.

## Training under constraints / continual learning
- Marconato, Bontempo, Ficarra, Calderara, Passerini, Teso (2023) — Neuro-symbolic continual learning: reasoning shortcuts & concept rehearsal (COOL), ICML 2023 (arXiv:2302.01242). Combating "reasoning shortcuts"; bears paper (Marconato et al. 2022) is its antecedent.
- Lorello, Manginas, Lippi, Melacci (2025) — LTLZinc: LTL over MiniZinc constraints + image datasets for NeSy temporal & continual benchmarks (arXiv:2507.17482).
- Banayeeanzade & Rostami (2025) — NeSyBiCL: NN adapts to new task, symbolic reasoner retains old knowledge (arXiv:2503.12635).
- Giannini, Marra, Diligenti, Maggini, Gori (2019) — t-norm ↔ loss-function correspondence (arXiv:1907.07904).
- Mao, Tenenbaum, Wu (2026) — Building Intelligent Agents with Neuro-Symbolic Concepts, CACM 69(2) (arXiv:2505.06191).
- Carraro, Serafini, Aiolli (2024) — LTNtorch (arXiv:2409.16045).

## Well-known but NOT individually web-verified this session (cite cautiously)
- Rocktäschel & Riedel (2017) — End-to-End Differentiable Proving, NeurIPS 2017.
- Dai (Wang-Zhou), Yu, Zhou et al. (2019) — Abductive Learning, AAAI 2019.
- Richardson & Domingos (2006) — Markov Logic Networks, MCC.
- Richardson & Spelke-style: NELL (Carlson et al. 2010, AAAI) — read-the-web KB; WordNet, DBpedia, FB15k-237, WN18RR standard KG benchmarks.
