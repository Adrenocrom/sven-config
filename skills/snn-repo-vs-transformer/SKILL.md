---
name: snn_repo_vs_transformer
description: 'Feasibility analysis: the WebGPU SNN engine (LIF+STDP, snake demo) cannot power a transformer-like programming assistant; documents what it IS suited for and the field evidence (SpikeGPT, e-prop)'
tags:
- snn
- webgpu
- stdp
- transformer
- feasibility
- rust
created_at: '2026-12-02T11:29:03.705442407+01:00'
---

# SNN repo (`snn` + `snake/) vs. transformer-style assistants

The repo is a WebGPU/WGSL simulator of LIF spiking networks with **local** pair-based STDP (reward = scalar multiplicative gain `dw *= 1 + reward_k·reward`), Poisson rate input, spike-count argmax readout. No transformer.

## Why it cannot be a programming assistant / transformer
- Transformers need: global content-addressed attention, dense learnable projection matrices (matmul), BPTT + surrogate-gradient autodiff, large continuous embeddings, batched training.
- Engine has: sparse ±1-clamped per-synapse weights, one 0.5 ms timestep per GPU submission (no multi-step batching, readbacks block via pollster), 15-buffer bind group already at adapter limits (`gpu.rs` requests `adapter.limits()`), only 2 fixed-τ eligibility traces, no backprop anywhere (`snn.wgsl` kernels: integrate/deliver/stdp only).
- Field evidence: best spiking LM SpikeGPT (2023, 46M/216M, RWKV-style + surrogate gradients) is ~0.1–0.14 BPC / several PPL points *worse* than dense models half its size; Spikformer/SpikingBERT etc. all use backprop; e-prop (Bellec 2020) is the best local rule → only ~10³ neurons, TIMIT/Atari, "approaches but trails BPTT"; **zero** published SNN code-generation models.

## Suited tasks in this engine (today)
Temporal/rate pattern classification, small control loops (snake: 48 neurons/376 synapses proved), reservoir-computing readouts, interpretable weight inspection, neuro-symbolic inject/extract loop experiments (see symbol_to_network_report.md / network_to_symbol_report.md).

## If asked for a toy sequence model anyway
Feasible additions: token→rate encoder (host-side), bigger input layer + spike-count readout (existing builders), possibly eligibility-based reward rule → touches pinned 64 B SimParams (`params.rs`) + WGSL mirror + buffer repacking (bind group near limit). Still no gradient learning → will not approach transformer quality.
