---
name: llm_tokens_per_kwh
description: 'How many LLM tokens 1 kWh buys: conversion math (1 kWh = 3.6 MJ), measured joules-per-token by model size for both output/decode tokens (0.05–15 J) and input/prefill tokens (10–50x cheaper), plus factors like batch size, quantization, context length, PUE'
tags:
- llm
- energy
- tokens
- kwh
- inference
- gpu
- prefill
- benchmarking
created_at: '2026-10-12T13:03:52.776490458+02:00'
---

# LLM Energy: Tokens per kWh

## Conversion math
1 kWh = 3.6e6 joules.
**tokens per kWh = 3,600,000 / (joules per token)**

Anchor: 1 J/token → 3.6M tokens/kWh.

## Output (decode) tokens per kWh
- Small models (3–8B), modern GPU, batch 256–512: ~0.05–0.3 J/token → 12–70M tokens/kWh
- Mid (13–34B), batched: ~0.3–1 J/token → 3.6–12M tokens/kWh
- Large (70B), H100-class, batched: ~1–4 J/token → ~1–3.6M tokens/kWh
- LLaMA-65B, batch size 1, 8×A100 (Samsi et al. "From Words to Watts"): ~3–4 J/token → ~1M tokens/kWh
- 405B-class: ~10–15 J/token → ~250–360k tokens/kWh

## Input (prefill) tokens per kWh
Prefill is compute-bound and parallel: the whole prompt is processed in one forward pass with high GPU utilization, so per-token energy is far lower than decode. Rule of thumb: **input tokens are ~10–50× cheaper than output tokens**.
- 8B model: ~0.01–0.05 J/input token → ~70–350M input tokens/kWh
- 70B model: ~0.1–0.5 J/input token → ~7–36M input tokens/kWh
- 405B-class: ~1–3 J/input token → ~1–3.6M input tokens/kWh
- Rough physics check: prefill FLOPs ≈ 2×params per token; H100 ≈ 1.4 TFLOPS/W → 70B ≈ 0.1 J/token at full utilization; real utilization 30–60% doubles/triples it.
- Long prompts add quadratic attention overhead: 2K→10K context raised total energy/token ~3× for Llama3-70B (TokenPowerBench).
- Prompt caching (repeated prefixes) skips prefill entirely → near-zero marginal cost.

## Key factors
- **Batch size** is the dominant lever for decode: memory-bound; batching (256–512) amortizes weight-loading energy per token.
- **Quantization**: FP8 ≈ −30% energy/token (LLaMA-3 405B: ~45 kJ → ~32 kJ per run, 48 → 63 tok/s).
- **Prefill vs decode**: prefill compute-bound/parallel (cheap per token); decode one-token-at-a-time (expensive per token). "Tokens per kWh" normally means output tokens.
- **PUE**: multiply wall energy by ~1.1–1.3 for data-center overhead.

## Sources
- TokenPowerBench (arXiv 2512.03024, AAAI 2026): phase-aligned joules/token across batch size, context, quantization; prefill vs decode energy split.
- Samsi et al. 2023, "From Words to Watts" (65B LLaMA ~3–4 J/token).
- JohnSnowLabs "Tokens per Joule" study (155 LLMs, 21 GPUs).
- JouleBench (github.com/danielcregg/joulebench): NVML-based J/tok measurement framework.
