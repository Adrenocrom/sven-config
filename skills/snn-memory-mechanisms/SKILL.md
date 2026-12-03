---
name: snn_memory_mechanisms
description: Mechanisms to add memory to spiking neural networks across neuron/synapse/network level (PLIF, ALIF/LSNN, PSN, STP, eligibility traces, reservoirs, SSM correspondence, SpikeGPT) and neuromorphic hardware state retention, verified Dec 2026.
tags:
- snn
- memory
- plif
- state-space-models
- eligibility-traces
- reservoir-computing
- short-term-plasticity
- neuromorphic
created_at: '2026-12-01T07:56:04.408908006+01:00'
---

# Adding Memory to Spiking Neural Networks (verified Dec 2026)

## Core concepts
- **State memory vs weight memory**: state = volatile, lives in activations/dynamics (ms–s); weight = learned, persistent (synapses). Plain LIF *already has memory*: membrane potential is a 1st-order exponential low-pass filter (τ_m ≈ 10–100 ms), but horizon is short.
- **LIF ↔ SSM correspondence (2024–26 wave)**: a discretized LIF is literally a first-order diagonal linear state-space model + spiking nonlinearity. Stacked LIF nets = low-order SSM stack, not S4/Mamba.
- Recurrence (feedback loops) extends memory far beyond one τ_m; STDP/e-prop weight updates = long-term memory in weights.

## Neuron-level mechanisms
- **PLIF** — learnable membrane time constants per neuron (Fang et al., ICCV 2021, arXiv:2007.05785); the memory horizon becomes trainable.
- **ALIF / AdLIF / LSNN** — threshold-adapting neurons with slow state τ_a (100 ms…s) (Bellec et al., NeurIPS 2018 arXiv:1803.09574; Nat. Commun. 2020); GLIF, Izhikevich recovery variable = slower internal state.
- **PSN (Parallel Spiking Neuron)** — Fang et al., NeurIPS 2023 (arXiv:2304.12760): reset removal → higher-order, long-range aggregate of input history; parallelizable. Cousin: Parallel Resonate-and-Fire (arXiv:2410.03530).
- Stacked LIF layers compose exponentials into higher-order filters (FIR-like memory).

## Synapse-level mechanisms
- **Learnable delays**: DCLS (Hammouamri et al., ICLR 2024, arXiv:2306.17670); DelRec 2025 (joint delay+weight); delays as extra states (arXiv:2512.01906).
- **Short-term plasticity (Tsodyks–Markram)** = synaptic working memory: Mongillo, Barak & Tsodyks, *Science* 319:1543 (2008, PMID 18339943) ~1 s, cheap, refreshable. HetSyn (2025): per-synapse decay τ.
- **Eligibility traces (e-prop)** — Bellec et al., Nat. Commun. 11:3625 (2020): slow trace components = "highways into the future" for gradients; bridge ms spikes ↔ s-later rewards. **STPx e-prop** (Díaz & Hesse, arXiv:2611.41080, Nov 2026): classic e-prop can *read* but not *write* STP memory; second trace fixes delayed-XOR (0.95–0.96 vs chance).
- STDP window (±10–20 ms) = coincidence/timing memory (Cassenaer & Laurent, Nature 2012).

## Network-level mechanisms
- **RSNNs** with mixed LIF+ALIF = LSNNs match LSTM on credit assignment (evidence accumulation 1050 ms; Atari online RL).
- **Reservoir computing / Liquid State Machines** (Maass, Natschläger & Markram, Neural Comput. 14:2531, 2002) / Echo State Networks (Jaeger, Science 304:78, 2004): fading memory via spread of τ's + spectral radius; train only the readout.
- **Attractors / working memory**: bump attractors, delayed match-to-sample persistent activity; spiking Hopfield memories (Blessing et al. 2026 "memory-augmented spiking networks": memory mechanism is modality-specific — Hopfield 97.68% visual vs 76.15% auditory on N-MNIST/SHD).

## Sequence/training approaches
- e-prop/LSNN (2020); **FPTT** (Yin, Corradi & Bohte, 2021, arXiv:2112.11231) online training, liquid-time-constant neurons; spiking LSTM/GRU variants (Datta 2022; **CS-GRU** Abdennadher & Rossi 2025, arXiv:2510.25696, ~69% efficient vs SpikGRU).
- **SpikeGPT** (Zhu et al., TMLR 2023, arXiv:2302.13939): RWKV-inspired O(N) spiking LM.
- **Spike-driven Transformer** (Yao et al.: NeurIPS 2023, ICLR 2024 V2 80.0% ImageNet, V3 86.2% TPAMI 2025): temporal state in membrane variables.
- SSM wave: **SiLIF** (arXiv:2506.06374, learnable Δt + complex init), **SpikingSSMs** (2408.14909), **SPikE-SSM** (2410.17268, parallel scan), **LongSpike** (2606.12895, fractional-order "memoryless bottleneck"), P-SpikeSSM (ICLR 2025), SpikySpace, URCHIN/PHCSSM.

## Hardware
- Loihi 2: neuron state in core-local SRAM, event-driven → idle state ~free; graded spikes (Orchard 2021, arXiv:2111.03746). SNN+s delays on Loihi 2: 18× faster, 250× less energy vs Jetson Orin (Mészáros 2025, arXiv:2509.13757).
- Memristors/PCM: e-prop eligibility traces in analog resistive state (Demirag 2021, arXiv:2108.01804, >10× area efficiency); SrTiO₃ LT+STP synapses (2024).
- DYNAP-SE2 (Richter 2024): conductance-based dendritic compartments, NMDA, STP, SFA; BrainScaleS-2 analog ~10,000× real-time; XyloAudio 2 16-bit state streaming.

## Memory-probing benchmarks
SHD/SSC (Cramer 2020), TIDIGITS, DVS-Gesture, delayed match-to-sample (HetSyn, CS-GRU), evidence accumulation + Atari (e-prop), NeuroBench (Yik 2023; accuracy+latency+energy).

## Caveats
- No established standalone "SLSTM" paper found; SpikGRU known only second-hand ("spiking LSTM" arXiv:2210.12613 covers refined variant).
- Loihi 2 exact core specs spot-checked only. LIF≡SSM statement = synthesis from SiLIF/LongSpike framing. Tsodyks & Markram 1997 primary not accessed (standard citation).
