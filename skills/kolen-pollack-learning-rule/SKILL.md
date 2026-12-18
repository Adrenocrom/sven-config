---
name: kolen_pollack_learning_rule
description: 'Kolen-Pollack weight-transport-free learning rule: mirrored updat'
tags:
- kolen-pollack
- weight-transport
- feedback-alignment
- biologically-plausible-learning
- weight-decay
- neuromorphic-hardware
created_at: '2026-12-11T11:53:24.254970731+01:00'
---

# Kolen–Pollack (KP) weight-transport-free learning — key facts

## Problem
Backprop needs weight transport: the same weights W are used forward and, transposed, in the feedback path (Grossberg 1987; Crick 1989). Impossible biologically and awkward for analog/on-chip hardware.

## Mechanism (Kolen & Pollack 1994, ICNN'94, DOI 10.1109/ICNN.1994.374486)
- Idea: don't transport *weights*, transport weight *changes*. Two synapses W (forward) and B (feedback) start unequal but get identical updates A(t) and identical per-step decay λ:
  ΔW(t)=A(t)−λW(t); ΔB(t)=A(t)−λB(t)
- ⇒ W(t)−B(t) = (1−λ)^t [W(0)−B(0)] → geometric convergence of the two banks.
- 1994 caveat: transporting weight *changes* is no more biological than weights (Akrout §5.1).

## Modern formulation (Akrout et al., NeurIPS 2019, arXiv:1904.05391)
- Local circuit version, per-layer, matrices W and B:
  W ← (1−λ)W − η_W δ_{l+1} y_l^T   (Eq. 16 / Alg.2)
  B ← (1−λ)B − η_B y_l δ_{l+1}^T   (Eq. 17 / Alg.2)
  (same λ on both; δ flows via B, forward activations via W)
- Decay on BOTH matrices is essential: without it, B integrates a signal merely proportional to W^T with no bound → norm diverges; with decay, random init in B shrinks out and B → scalar multiple of W^T. Appendix A: decay converts f=−x^T B y (no minimum) into proper loss L = f + (λ/2η)‖B‖².
- λ vs η trade-off: "A big λ speeds up alignment, but may hamper learning… at present we have no proof that a good balance can always be found between λ and learning rate η_W" (Akrout §7). This λ/η balance is the known weak point, not a proven theorem.
- Convergence of W–B difference is independent of the kick size (difference decays geometrically regardless), so alignment survives small kicks; usefulness of the weights does depend on the equilibrium scale.

## Fixed-point arithmetic (kick k, decay factor 1−d)
W_{t+1}=(1−d)W_t+k ⇒ W* = k/d (attractor, geometric approach). Consistent with the Akrout λ/η balance caveat; the *literal* |W*|=k/d formula and a documented "collapse below init scale → chance accuracy" failure study were NOT found in the literature reviewed. In standard KP the kick is signal-dependent (η·δ y^T), so equilibrium tracks the gradient, not init scale; a *fixed* k (as in bounded hardware pulses) with k/d < init scale pins weights below init scale — plausible hardware failure, UNCONFIRMED in published papers.

## Performance vs BP (Akrout 2019, ImageNet)
- ResNet-18: KP 29.2% top-1 err vs BP 30.1% (KP ties/slightly better); ResNet-50: KP 23.9% vs BP 22.9% (slightly worse). Framing: "nearly matched backprop", far better than FA (97.4%/98.9% error ≈ chance) and sign-symmetry (39.2%/33.8%).
- Purpose = MATCH while removing weight transport (biology + ASICs, where forward/feedback weights can live locally; Akrout §7).
- Direct-feedback variant DKP (Webster et al. 2021; Casnici et al. 2026 arXiv:2602.15571): KP on direct FA; matches/exceeds PC variants, trains faster than BP when parallelized, but DKP alone trails BP on deep CNNs; appendix proves DKP feedback matrices → transposed-weight chain up to Moore–Penrose pseudoinverses.

## Failure-mode evidence (closest documented)
- Akrout §7: big λ "may hamper learning"; no proof λ/η balance is always findable.
- FA at ImageNet = ~97–99% error (chance) — attributed to random feedback, not decay.
- PC error decay → vanishing updates → "collapsing accuracies" (Casnici et al. App. C; Goemaere 2025) — different mechanism (error decay, not weight decay).
