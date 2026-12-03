---
name: snn_hebbian_learning_overview
description: State-of-the-art overview of spiking neural networks (models, training, hardware, frameworks) and the Hebbian/STDP learning rule family, with verified sources as of Dec 2026
tags:
- snn
- hebbian
- stdp
- neuromorphic
- loihi
- e-prop
- oja-rule
created_at: '2026-12-01T07:47:55.398180621+01:00'
---

# SNN & Hebbian Learning Rules: Research Reference (verified Dec 2026)

## Spiking Neural Networks (SNNs)
- **"Third generation"** of neural nets (Maass 1997): communicate via discrete asynchronous **spikes**; neuron integrates membrane potential → fires at threshold → resets. Event-driven, sparse → energy-efficient.
- **Neuron models**: LIF (de-facto standard, 1 ODE), Izhikevich (2003, 2 ODEs, rich dynamics), Hodgkin–Huxley (1952, biophysical gold standard, expensive), AdEx/Adaptive LIF (Brette & Gerstner 2005; SFA improves accuracy/spike), Spike Response Model.
- **Encoding**: rate, temporal (time-to-first-spike), population, delta, direct (trainable first layer). Event cameras/DVS (Lichtsteiner 2008) = natural sensor front-end.
- **Training families**:
  - ANN-to-SNN conversion (Rueckauer 2017; Sengupta 2019)
  - Surrogate gradients (Neftci, Mostafa & Zenke 2019) — dominant; treats SNN as RNN + BPTT; memory-heavy, non-local
  - e-prop (Bellec 2020): online, eligibility traces, bio-plausible; EventProp on SpiNNaker2 (Béna 2024/25)
  - DECOLLE (Kaiser 2020), SpikeProp (Bohte 2002), local Hebbian/STDP rules
  - Deep SNNs with 0.3 spikes/neuron (Stanojević 2024, Nat Commun)
- **Hardware**: Loihi 2 (+Lava; Orchard 2021), Hala Point (Apr 2024: 1.15B neurons, 128B synapses, ≤2600 W, 1152 Loihi 2 chips), Kapoho Point (~2025); TrueNorth (2014, 1M neurons, 70 mW); SpiNNaker2 (2024/25, 32× energy vs GPU for spiking RL); BrainScaleS-2 (analog, ~1000× bio speed). Vendor efficiency claims are workload-specific — contested on static/batch vision workloads.
- **Frameworks**: snnTorch, Norse, BindsNET, SpikingJelly, Spyx (JAX); Brian 2, NEST, Nengo; GeNN; Intel Lava.
- **Benchmarks/open problems**: NeuroBench (Yik 2023); BPTT memory, on-chip local learning behind surrogate gradients, lacking killer app.

## Hebbian Learning ("Hebbsche Lernregel")
- **Origin**: Hebb 1949, *The Organization of Behavior*. Rhyme "fire together, wire together" is NOT his wording — Löwel & Singer 1992 ("wire together if they fire together").
- **Core rule**: Δw_ij = η · a_post · a_pre — **unstable** (grows along largest eigenvector of input correlation matrix).
- **Stabilizations**: Oja 1982 (Δw = η·y·(x − y·w) → PCA), GHA/Sanger 1989, BCM (1982, sliding threshold θ_M), covariance rule (Sejnowski 1977), anti-Hebbian, Hopfield associative memory (1982, capacity ≈0.14N; 2024 Nobel Prize).
- **STDP** = "Hebbian with a clock": Markram 1997, Bi & Poo 1998; pre-before-post → LTP, post-before-pre → LTD, window ±10–20 ms; kernel A₊exp(−Δt/τ₊)/A₋exp(Δt/τ₋); triplet rules (Pfister & Gerstner 2006), voltage-based (Clopath 2010). NMDA receptor = coincidence detector; LTP first shown by Bliss & Lømo 1973.
- **In SNNs**: Diehl & Cook 2015 (unsupervised STDP MNIST, 95%), reward-modulated STDP (Izhikevich 2007; three-factor rule, Frémaux & Gerstner 2016), hybrids with surrogate gradients, on-chip plasticity (Loihi, DYNAP-SE2, memristor synapses).
- **Strengths**: local, online, bio-plausible, energy-frugal. **Weaknesses**: no global error signal, poor credit assignment, instability, gaps (inhibitory = anti-Hebbian, neuromodulatory gates rather than obeys).
- **German resources**: de.wikipedia.org/wiki/Hebbsche_Lernregel (Δw_ij = η·a_i·a_j; Spitzer "Geist im Netz" 1996); Steinbuch Lernmatrix 1961.

Key sources: en.wikipedia.org/wiki/Spiking_neural_network · Hebbian_theory · Spike-timing-dependent_plasticity · Oja%27s_rule · BCM_theory · Hopfield_network · arxiv.org/abs/1901.09049 (e-prop) · 1811.10766 (DECOLLE) · 2304.04640 (NeuroBench) · newsroom.intel.com (Hala Point) · frontiersin.org/articles/10.3389/fncom.2015.00099/full (Diehl & Cook) · ncbi.nlm.nih.gov/pmc/articles/PMC4717313 (Frémaux & Gerstner)
