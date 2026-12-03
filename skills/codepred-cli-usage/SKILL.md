---
name: codepred_cli_usage
description: 'codepred crate (snn workspace): code-predict CLI usage — flags, defaults, modes, weights round-trip, exit codes, artifacts; full option table extracted 2026-12-02'
tags:
- snn
- codepred
- cli
- rust
- eprop
- stdp
- next-token-prediction
created_at: '2026-12-02T13:12:50.966707877+01:00'
---

# codepred — next-token prediction scenario (snn workspace)

Crate `~/Dokumente/snn/codepred`, binary name is **`code-predict`** (`autobins = false`, exactly one target). Invoke: `cargo run -p codepred --bin code-predict -- <flags>`.

## What it does
Lexical tokens (a scanner, not AST — no comment/string awareness) → last 3 tokens FNV-1a-64 hashed into one of 32 vocab buckets → 3-lag Poisson band rates (600/300/150 Hz recency-weighted) over 96-neuron sensory pool → 32-neuron readout, argmax over spike counts after N engine steps predicts next-token bucket. Train mode: reward +1 hit / −1 miss applied one window late, reward-gated per window, **e-prop rule 1 by default** (−1 must act through eligibility trace; `--pair-rule` = classic pair rule where −1 is gain-0 no-op). Accuracy honestly compared to host repeat baseline printed in every transcript.

## Flags (verified from codepred/src/bin/cli.rs parse + defaults :95-112, USAGE in src/bin/cli_main.rs:29-94)
- SOURCE / `--source PATH` — required exactly once, corpus text file (paths starting `-` need `--source`; second positional = second source → error)
- `--mode train|eval` — default train; eval = one frozen pass (ignores --episodes/--init)
- `--init random|repeat` — default repeat ("copy last bucket" prior, 0.60 band-0 diagonal)
- `--episodes N` — default 8, ≥1 (train only; 0 → exit 2)
- `--steps-per-window N` — default 20, ≥1
- `--seed N` — default clock-derived (odd nanos, fallback 0x5EED_5EED), printed in header
- `--hidden-e N` — default 24, range 4..=256
- `--hidden-i N` — default 8, range 2..=64; N_neurons = 128 + hidden_e + hidden_i
- `--pair-rule` — flag, STDP pair rule instead of e-prop (frozen runs force rule 0 anyway)
- `--no-learn` — train mode, plasticity off
- `--no-fold` — disable ASCII case folding (also changes --stats)
- `--load-weights F` / `--save-weights F` — one f32/line in synapse order (src/builder.rs save_weights_file :335-343); save writes to EXACT path F, no imposed naming scheme
- `--stats` — corpus stats instead of run, no GPU (only source + fold consulted)
- `-h/--help` — exits 0 even after bad flags; unknown flag → exit 2

## Behavior
- Exit codes: 0 success / 1 run errors (bad corpus, weights, --stats IO, no WebGPU adapter + driver hints) / 2 argument or validation errors. Pinned by tests/cli.rs via env!("CARGO_BIN_EXE_code-predict").
- Transcript to stdout; byte-identical per identical args (StdRng + salts) except adapter line.
- Tests: `cargo test -p codepred` (GPU tests soft-skip without adapter).
- Same snake driver pattern (window_reward_plan, one-window reward lag); documented inversions: no heading-bias tie rule, rule-flag direction flipped.
- Caveat: stale doc comment at src/train.rs:279 says `--no-fold-case`, real flag is `--no-fold`.
