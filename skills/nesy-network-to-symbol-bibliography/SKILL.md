---
name: nesy_network_to_symbol_bibliography
description: Verified bibliography and method landscape for rule/knowledge extraction from trained neural networks (network→symbol neuro-symbolic direction, Dec 2026)
tags:
- neuro-symbolic
- rule-extraction
- bibliography
- logic-explained-networks
- symbolic-regression
- knowledge-graph-rules
- interpretability
created_at: '2026-12-01T08:06:40.469983482+01:00'
---

# Neuro-symbolic "network → symbol" bibliography (verified Dec 2026)

Companion to skill `nesy_symbol_to_network_bibliography` (opposite direction). All entries verified via OpenAlex metadata API (title/authors/year/DOI) or arXiv pages. Report saved at `~/network_to_symbol_report.md` (home dir, alongside `symbol_to_network_report.md`).

## Classic era
- Andrews, Diederich, Tickle (1995). *Survey and critique of techniques for extracting rules from trained ANNs*. Knowledge-Based Systems. doi:10.1016/0950-7051(96)81920-4. ~1437 cites.
- Tickle, Andrews, Golea, Diederich (1998). *The truth will come to light...* IEEE TNN 9(6). doi:10.1109/72.728352. ~499 cites. Canonical taxonomy: decompositional vs pedagogical (+eclectic); fidelity/accuracy/comprehensibility trade-off.
- McMillan, Mozer, Smolensky (1991). *The Connectionist Scientist Game: Rule Extraction and Refinement in a NN*. First explicit extract→evaluate→revise loop.
- Towell & Shavlik (1993). *Extracting Refined Rules from Knowledge-Based Neural Networks* (KBANN + M-of-N). doi:10.1007/bf00993103. ~872 cites. Archetype of inject→train→extract-refine round trip.
- Craven & Shavlik (1995). *Extracting Tree-Structured Representations of Trained Networks* (TREPAN). ~1023 cites. Pedagogical, oracle queries.
- Setiono & Leow (2000). Function-approximating NN rule extraction. Saad & Wunsch (2006) neural explanation by inversion. Jacobsson (2005) RNN rule extraction taxonomy (Neural Computation, doi:10.1162/0899766053630350).
- Lee & Kim (2021). *Uncertainty of Rules Extracted from ANNs*. doi:10.1080/08839514.2021.1922845.

## Deep era
- Zilke, Loza Mencía, Janssen (2016). *DeepRED – Rule Extraction from Deep Neural Networks*. ECML-PKDD, doi:10.1007/978-3-319-46307-0_29. ~321 cites. Per-layer CRED recursion; scalability wall.
- Hailesilassie (2016). *Rule Extraction Algorithm for Deep NNs: A Review*. arXiv:1610.05267.
- Negro & Pons (2024). Cosine-similarity + logic rule extraction for feedforward deep NNs. doi:10.4018/ijaiml.347988.

## Modern logic-aware
- Ciravegna, Barbiero, Giannini, Gori, Lió, Maggini, Melacci (2023). *Logic Explained Networks*. Artificial Intelligence 314:103822, doi:10.1016/j.artint.2022.103822. ~158 cites. Semantic layer of literals → FOL formulas; library *PyTorch, Explain!* arXiv:2105.11697 (Ciravegna et al. 2021).
- Koh et al. (2020). *Concept Bottleneck Models*. arXiv:2007.04612. ~571 cites. Oikarinen et al. (2023) *Label-Free CBMs* arXiv:2304.06129.
- Cranmer (2023). *Interpretable ML for Science with PySR and SymbolicRegression.jl*. arXiv:2305.01582. ~1302 cites. Tonda (2024) PySR review. Makke & Chawla (2024) SR review doi:10.1007/s10462-023-10622-0.

## Relational / KG route
- Omran, Wang, Wang (2019/2020 TKDE). *An Embedding-Based Approach to Rule Learning in Knowledge Graphs* = **ComplEx-NNE**. doi:10.1109/tkde.2019.2941685.
- Yang, Yang, Cohen (2017). *Differentiable Learning of Logical Rules for KB Reasoning*. arXiv:1702.08367. ~770 cites.
- TLogic (AAAI 2022) temporal rules, doi:10.1609/aaai.v36i4.20330. Zeng, Cheng, Si (2023) KG rule survey doi:10.3390/math11214486.

## Cycle / surveys / verification
- Garcez & Lamb (2023). *Neurosymbolic AI: the 3rd wave*. doi:10.1007/s10462-023-10448-w. ~1218 cites.
- Colelough & Regli (2025). *Neuro-Symbolic AI in 2024: A Systematic Review*. arXiv:2501.05435.
- Renkhoff, Feng, Meier-Doernberg, Velasquez, Song (2024). *Survey on Verification and Validation, Testing and Evaluations of NeSy AI*. IEEE TAI, doi:10.1109/tai.2024.3351798.

## Research-method notes
- WebSearch tool returned empty in this session; OpenAlex REST (`api.openalex.org/works?search=...&select=...`) and arXiv abstract pages worked well. Semantic Scholar API and arXiv export API hit 429s; dblp is Anubis-blocked; ScienceDirect 403.
- OpenAlex gotchas: title.search treats AND literally (escape or omit); select doesn't accept nested paths like `authorships.author.display_name`.
- LLM-theorem-proving verified anchors: HyperTree Proof Search (Lample et al. 2022), LEGO-Prover (2024).
