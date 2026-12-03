---
name: snn_memory_papers
description: Curated, web-verified bibliography of key SNN memory-mechanism papers (PLIF, LSNN/ALIF, e-prop, delays, LSM, ESN, Tsodyks-Markram, Mongillo, Izhikevich, PSN).
tags:
- snn
- memory
- plif
- lsnn
- eprop
- reservoir
- delays
- short-term-plasticity
created_at: '2026-12-01T07:53:30.123224181+01:00'
---

# Verified key papers on memory mechanisms in SNNs (verified Dec 2026)

## Neuron level
- **PLIF**: Fang, Yu, Chen, Masquelier, Huang, Tian, "Incorporating Learnable Membrane Time Constant to Enhance Learning of SNNs", arXiv:2007.05785, ICCV 2021. Learnable membrane time constants + weights.
- **LSNN/ALIF**: Bellec, Salaj, Subramoney, Legenstein, Maass, "Long short-term memory and learning-to-learn in networks of spiking neurons", NeurIPS 2018, arXiv:1803.09574. ALIF (adaptive threshold) → LSNN ≈ LSTM capability; SFA threshold adaptation, tau_a seconds.
- **e-prop**: Bellec, Scherr, Subramoney, Hajek, Salaj, Legenstein, Maass, "A solution to the learning dilemma for recurrent networks of spiking neurons", Nat Commun 11:3625 (2020). ALIF + eligibility traces Eq. 24-26; eps_a decays with rho = exp(-dt/tau_a).
- **PSN**: Fang, Yu, Zhou, Chen, Ma, Masquelier, Tian, "Parallel Spiking Neurons with High Efficiency and Ability to Learn Long-term Dependencies", NeurIPS 2023, arXiv:2304.12760. Drop reset → non-iterative closed form = higher-order memory, parallel.
- **Izhikevich**: "Simple model of spiking neurons", IEEE TNN 14(6):1569-72, 2003 (PMID 18244602). Receptive field = slow recovery variable.
- **GLIF (Allen)**: GLIF2-4 models = LIF + adaptable threshold/threshold dynamics via spike-triggered currents; used by ALIF paper (ALIF = GLIF2).
- AdLIF: adaptive LIF baseline in modern SNN papers (e.g. arXiv 2605.11835 multi-timescale conductance SNNs).
- LT-Gate (arXiv 2510.12843): dual time constants + learned gate, Loihi 2 on-chip.

## Synapse level
- **Tsodyks-Markram**: "Neural networks with dynamic synapses" is often cited as Tsodyks & Markram 1997 (Neural Netw 10:821); related verified TM-model papers: Tsodyks, Uziel, Markram, "Synchrony generation in recurrent networks with frequency-dependent synapses", J Neurosci 20(1):RC50 (2000); Fuhrmann, Segev, Markram, Tsodyks, "Coding of temporal information by activity-dependent synapses", J Neurophysiol 87:140 (2002).
- **Mongillo-Barak-Tsodyks**: "Synaptic theory of working memory", Science 319(5869):1543-6 (2008), PMID 18339943. Presynaptic Ca as WM buffer via synaptic facilitation in recurrent neocortical networks. Companion: Barak & Tsodyks, "Persistent activity in neural networks with dynamic synapses", PLoS Comput Biol 3:e35 (2007).
- **e-prop eligibility traces**: Gerstner, Lehmann, Liakoni, Corneil, Brea, "Eligibility traces and plasticity on behavioral time scales: experimental support of neohebbian three-factor learning rules", Front Neural Circuits 12:53 (2018).
- **Learnable delays**: Mészáros, Knight, Nowotny, "Learning Delays Through Gradients and Structure: Emergence of Spatiotemporal Patterns in SNNs", arXiv:2407.18917 (DCLS = Dilated Convolutions with Learnable Spacings); also arXiv:2512.01906 "Delays in SNNs: A State Space Model Approach" (delays as extra state variables, works with LIF/adLIF).
- STDP window: Bi & Poo 1998/2001 (~20 ms LTP window); Cassenaer & Laurent 2012 Nature 482:47 (conditional STDP); Yagishita et al. 2014 Science 345:1616 (dopamine time window for spine plasticity).

## Network level
- **LSM**: Maass, Natschläger, Markram, "Real-Time Computing Without Stable States: A New Framework for Neural Computation Based on Perturbations", Neural Computation 14(11):2531-60 (2002), PMID 12433288.
- **ESN**: Jaeger, "Harnessing nonlinearity: predicting chaotic systems and saving energy in wireless communication", Science 304(5667):78-80 (2004), PMID 15064413.
- Reservoir computing review: Tanaka et al., Neural Networks 115:100-123 (2019).
- **SFA**: Pozzorini, Naud, Mensi, Gerstner, "Temporal whitening by power-law adaptation in neocortical neurons", Nat Neurosci 16:942 (2013).

State vs weight memory framing: e-prop paper argues eligibility traces are the synaptic state memory tag; weights = slow storage. LIF membrane memory horizon is set by tau_m (order 10-100 ms); recurrent/reservoir loops extend to seconds; weights store learned mappings effectively indefinitely.
