---
name: snn_subproject_recipe
description: How to add a new scenario subproject crate (snake/codepred pattern) to the snn WebGPU SNN workspace
tags:
- snn
- rust
- workspace
- stdp
- eprop
- test-conventions
- cli
created_at: '2026-12-02T12:56:24.351949848+01:00'
---

# Recipe: adding a scenario subproject to the snn WebGPU workspace

The repo `~/Dokumente/snn` is a virtual Cargo workspace (`snn` engine + `snake/` snakesim + `codepred/` next-token-prediction). Third+ subprojects follow the snake/codepred pattern:

- New member crate: `autobins = false`, `[lib] name = "<x>sim"`, thin `[[bin]]` (`src/bin/cli_main.rs` + sibling `cli.rs` parser + report/json helpers), deps exactly `wgpu 30, pollster 0.4, rand 0.8, snn = { path = "../snn" }` (+ bytemuck only if needed). Add to root `Cargo.toml` members.
- Engine API idioms (from snake/src/train.rs, best reference): `NetworkConfig::new(n)` + `set_neuron(i, NeuronSpec::inhibitory_default())` + `add_synapse(pre,post,w,delay)` + `cfg.sim(|p| …)` builder chain; `snn::connectome::layer(cfg, Range, Range, density, w_scale, seed)`; `cfg.build()` (grows hist_len, validates); `SpikingNetwork::try_new(cfg) -> Option<_>` (None = no WebGPU); `set_input(Vec<f32>)` (membrane volts, PoissonEncoder::current_step frames carry 2.0 bursts, dt fixed 0.0005); `set_reward` + `write_params_direct` act on the NEXT step; readbacks: `spikes_now()`, `weights()`, `mean_abs_weight(inhib)`, `adapter_name()`.
- Driver loop: per "window" (move/prediction) re-set encoder rates, gate plasticity per `window_reward_plan(reward, steps)` = reward 0 → amplitudes 0 (no STDP at all), else base amplitudes + reward for first `(steps/2).max(1)` steps then gate off mid-window; rewards are carried `pending` and applied to the FOLLOWING window (one-step lag); accumulate pool spike counts over the whole window; argmax readout decides.
- Reward calibration: set `cfg.sim.reward_k = 1.0` so gains map {0→1 (gated off), +1→2, −1→0 = exact no-op} under rule 0. Under e-prop rule 1 (`SimParams.rule=1`, `tau_elig=0.02, eprop_eta=0.005, gamma_pd=0.3`) a −1 actively depresses through the stored per-synapse eligibility — the reason codepred made rule 1 the train default.
- House conventions: deterministic `StdRng::seed_from_u64` with per-block XOR salts (e.g. 0x5EED_0B0x, ENCODER salt); byte-identical transcripts per identical args except the adapter line; NO_ADAPTER = "no WebGPU adapter available"; weight files = one f32/line, validated (count, finite, |w|≤1, sign vs presynaptic type); soft-skip GPU tests (`else { eprintln!("skipping: no WebGPU adapter"); return; }`); honest README voice — never claim "learns", always print a trivial host baseline to compare against.
- Pools as pinned constants + configurable Topology{hidden_e 4..=256, hidden_i 2..=64} validated with error strings naming the knob.
- Tests: unit tests per module, unit tests INSIDE bin modules (parse matrix, 1:1 conversion to Opts), process-level CLI tests via `env!("CARGO_BIN_EXE_<name>")` (help→0, bad args→2, run errors→1), end-to-end integration + transcript persistence under ignored `target/`.

Note: this machine has an NVIDIA RTX 5060 Ti (Vulkan) so GPU-dependent tests run for real; workspace has ~195 tests after codepred. `.cargo/config.toml` pins nightly + `jobs = 1` (slow serialized builds — batch edits before compiling; thiserror/naga fmt_internals workaround). orga task server on 127.0.0.1:3000 was unreachable (not running) during this work.
