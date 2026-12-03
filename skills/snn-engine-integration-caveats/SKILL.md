---
name: snn_engine_integration_caveats
description: Hard-won caveats for building closed-loop scenarios on the snn WebGPU SNN engine (snake-style agent loops)
tags:
- snn
- webgpu
- stdp
- reward
- poisson
- game-loop
- determinism
created_at: '2026-12-01T11:09:26.913946031+01:00'
---

# snn engine: building closed-loop scenarios (Snake-style)

Verified facts from `snn/src/` (sim.rs, config.rs, connectome.rs, spike_input.rs) while
implementing `snn::snake` (a snake-playing SNN agent with R-STDP).

## Timing/latency
- `step()` = integrate → deliver → stdp. Contributions arrive **next step**; min latency = 1 step + synapse `delay`. With delay 1 a sensory window must run ≥2 steps before readout matters.
- A move's outcome is unknown until its readout window finished ⇒ reward for a move can only be applied to the **window that follows** ("one-step-lagged assignment"). On death run one extra full window so the −1 lands; discard its readout.

## Host API gotchas
- `set_input` pads with zeros to n_neurons; **re-write every step** to get Poisson variability; skip to let the last frame persist.
- `set_reward` **persists** across steps until overwritten — reset to 0.0 between windows.
- `spikes_now()`/`weights()` are GPU readbacks each call; per-step spikes_now is OK but costly.
- No reset API: membrane/weight state persists for the network's life; one `SpikingNetwork` per run.
- `PoissonEncoder::current_step` draws ONE rng number per neuron per step (channel order matters for determinism); amplitude 2.0 V, Bernoulli rate·dt.

## Topology invariants (STDP kernel sign-clamps!)
- `layer()` helper NEGATES drawn magnitudes for inhibitory presynapses — use it for hidden→X wiring to satisfy the sign invariant for free.
- Keep ALL initial |w| < 1.0 (w_max clamp = 1.0). Danger→brake excitatory, brake→action negative: "suppression via brake pool" pattern avoids commanding a fatal direction.
- `NetworkConfig::new(n)` + `set_neuron(i, NeuronSpec::inhibitory_default())` only touches indices ≥ current len... actually it pads with excitatory up to i then sets i — safe for arbitrary i.
- `build()` backfills neurons and grows hist_len to max(max_delay+2, 8).

## Determinism
- One StdRng per concern: episode game rng `seed ^ 0x9E3779B97F4A7C15.wrapping_mul(episode)`, encoder `seed ^ 0xAAAA`, weight blocks `seed ^ per-block salt` (0x5EED_0A01..).
- Poisson encoder is created ONCE per run and rates are re-set per window (not recreated) — recreating resets the stream and breaks frame determinism only if done inconsistently.

## Real R-STDP behavior observed (RTX 5060 Ti, grid 8, seed 42, 20 steps/move)
- Reflex baseline (plasticity off): mean score 1.80 over 10 episodes.
- Train mode: bins 1.30 → 0.30 over 20 episodes while mean |w_e|/+77.5%, |w_i|/+52.5% — pair-STDP drifts away from the reflex prior under reward-gain-only plasticity. Do not overclaim learning.
