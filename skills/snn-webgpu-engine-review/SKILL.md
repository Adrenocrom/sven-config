---
name: snn_webgpu_engine_review
description: 'The snn workspace: WebGPU SNN engine (LIF + pair-STDP default rule, opt-in e-prop rule=1 since 2026-12-02) — architecture, pinned params, session-1 review findings (STDP causality + homeostat fixes), toolchain gotchas.'
tags:
- snn
- webgpu
- wgsl
- stdp
- hebbian
- rust
- code-review
created_at: '2026-12-01T10:36:52.769180435+01:00'
---

---
name: snn_webgpu_engine_review
description: 'The snn workspace: WebGPU SNN engine (LIF + pair-STDP default rule, opt-in e-prop rule=1 since 2026-12-02) — architecture, pinned params, session-1 review findings (STDP causality + homeostat fixes), toolchain gotchas.'
tags:
- snn
- webgpu
- wgsl
- stdp
- eprop
- hebbian
- rust
- code-review
---

# snn WebGPU SNN Engine — Review & Project State (sessions 2026-12-01 / 2026-12-02)

## Project
Virtual workspace `members = ["snn", "snake"]`: `snn/` = engine crate (lib "snn", bin "snn-demo"); `snake/` = snakesim lib ("snake-serve" HTTP bin, autobins = false); `web/` dependency-free UI; two NeSy reports at root; `.cargo/config.toml` nightly fmt_internals workaround. Root `src/lib.rs` inert placeholder.

Engine: GPU-driven LIF SNN with Hebbian/STDP plasticity and **opt-in e-prop (rule = 1, 2026-12-02)** — see skill `snn_eprop_rule1_implementation` for the full paper-verified spec, equation chain ψ→Ē→Δw, test pins and honest scope.
- **Four WGSL kernels** in `snn/shaders/snn.wgsl`: `integrate` / `deliver` / `elig` / `stdp`; one bind group, 18 bindings = 17 storage buffers (incl. 16 ELIG per-synapse eligibility, 17 PDER per-neuron pseudo-derivative) + one 80-B uniform. Q20 fixed point (2^20 units/V, atomic i32 CUR, consume-and-clear inside integrate — host must NOT zero it). Latency: 1 step + synapse delay. Deterministic PoissonEncoder (Bernoulli rate·dt, 2.0 V burst). `snn-demo` CLI bin.

## Default params (SimParams 80 B / 20 × 4-B lanes, NeuronParams 32 B)
dt 0.0005 s; trace tau_pre/tau_post 0.02/0.025 s; a_plus/a_minus 0.012/0.010; reward_k 1.5; w_max 1.0; homeo 8 Hz gain 0.0005; LIF: tau_m 0.02, v −0.07/−0.075/−0.05 V, refrac 4, adapt 0.001; inhibitory: tau_m 0.01, refrac 2. 80/20 E/I split. hist_len ≥ max(max_delay+2, 8). **e-prop append-only lanes**: rule 0 (default pair STDP w/ reward gain) | 1 (e-prop reward-only), tau_elig 0.02 s, eprop_eta 0.005, gamma_pd 0.3 (0 ⇒ voltage-blind ψ=1 fallback).

## Session-1 review findings — ALL FIXED on 2026-12-01 (still pinned)
1. **STDP causality (major bug):** standard pair rule now: `dw = a_plus·TRACE_PRE[pre]·post_sp − a_minus·TRACE_POST[post]·pre_sp` (Markram 1997; Bi&Poo 1998; Morrison/Diesmann/Gerstner 2008).
2. **Homeostat units:** `trace − target·tau_trace_post`.
3. **`layer()` inhibitory sign** negated.
4. thiserror removed from snn/Cargo.toml (stays transitive via naga).
5. Seed-divergence Poisson test compares seeds 1 vs 2.
6. Root src/lib.rs + thiserror_probe documented (probe target keeps the naga→thiserror chain covered).
7. .gitignore; 8. README (kept in sync with every feature change since).

## Rule-0/default guarantees (2026-12-02)
- `stdp` rule-0 path byte-identical to pre-e-prop kernel: `gpu_smoke` pins 0→1 = 0.8045..=0.8069, 1→2 unchanged 0.8.
- rule-1 with reward 0 ⇒ exactly-zero dw ⇒ weights bit-identical while ELIG accumulates (always-live trace layer, rule-agnostic).

## Repo gotchas / environment
- `.cargo/config.toml`: nightly rustc rejects thiserror 2.0.x-derived `fmt_internals` code via naga 30.0.2 → `-Z crate-attr=feature(fmt_internals)` + allow flags; `jobs = 1` (parallel rustc SIGSEGV). Remove when naga/thiserror ship fixed; thethiserror_probe.rs tombstone goes with it.
- `snn/target/demo_transcript.txt` tracked execution evidence; snake transcripts under `snake/target/`.
- GPU present (RTX 5060 Ti, Vulkan); GPU tests soft-skip via `SpikingNetwork::try_new` → `eprintln!("skipping: no WebGPU adapter")`.
- Test counts: snn 30 (15 lib + 2 demo bin + 3 CLI integration + 8 eprop tests + 2 doc-tests); snake 83 (51 lib + 24 serve + 8 game); **workspace total 113**.
- See `snn_workspace_tooling_quirks` for file-tooling/path/autobins constraints and live snake-serve contract.

## Known honest limitations (updated 2026-12-02)
- e-prop is partial/rule-1 only (reward-only form; no L_j/B-matrix, no F_γ second trace, no ALIF ε_a, no teacher mode) — full list in `snn_eprop_rule1_implementation`.
- LIF + adaptation only; no PLIF (Fang 2021), no learnable delays (DCLS 2024), no Tsodyks–Markram STP (Mongillo 2008), no trained readout.
- Per-step host readbacks in demo/snake (control-loop affordance); no CI; no LICENSE.
