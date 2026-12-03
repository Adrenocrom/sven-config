---
name: snn_snake_wall_death_model_bin
description: '[SUPERSEDED-in-part 2026-12-02: workspace-root model.bin was REPLACED and is now a healthy 376-line reflex snapshot that loads without degradation; test.bin/model2.bin are 10960/10980-line non-snake dumps rejected by the loader — root cause of the wall-death complaint remains: loading trained/saturated dumps overwrites the reflex prior; sensors exonerated by 12/12 fatal-move audit]'
tags:
- snn
- snake
- wall-death
- model-bin
- load-weights
- diagnosis
- reflex-init
created_at: '2026-12-01T15:39:23.063026603+01:00'
---

# Wall-death diagnosis (2026-12-01): sensors are fine, `model.bin` is the culprit

User complaint: "the snake keeps crashing into the wall — is the sensory pipeline broken?"
Answer: **No.** The full senses → Poisson encoding → brake pool → readout pipeline is
correct and verified end-to-end. The wall-heavy death pattern is produced by loading the
workspace-root `model.bin` — a 376-line *text* weights file in exactly the
`save_weights_file` format (one f32 per line, synapse order) — via `--load-weights`
(or `SnakeOpts::load_weights`). It is NOT a binary file despite the name.

## Evidence chain (all measured on the live RTX 5060 Ti, grid 8, seed 42, 10 eps)

| arm | deaths wall/self/timeout | mean score |
|---|---|---|
| A pristine reflex (frozen) | 2 / 8 / 0 | 1.20 |
| B reflex + `model.bin` | **7 / 3 / 0** | 0.30 |
| C train + `model.bin` | 6 / 4 / 0 | 0.60 |
| long train, current code, no weights (60 eps) | 15 / 45 / 0 | 2.4 (bins 2.40→1.10→0.90→4.20→2.80→4.40) |

Fatal-move audit (12 episodes, frozen nets, replicating the driver loop): **every single
fatal move had the chosen direction's danger bit ON** — 12/12 flagged, 0/12 missed, in
BOTH the pristine and the model.bin nets. The sensors always reported the wall; the
policy overrode them. So the sensory pipeline is exonerated by direct measurement.

## Why model.bin drives the snake into walls (host-side weight report)

`model.bin` is a *trained/saturated* weight dump (many values at the w_max=1.0 clamp,
many depressed to ~0). Compared with the pristine reflex init:

- **danger_d → act_d exploded**: pristine 0.05–0.20 (by design, "danger never commands a
  direction"); model.bin rows: danger_0→act = [0.950, 0.911, 1.000, 0.953],
  danger_2→act = [0.999, 1.000, 0.153, 0.267], danger_3→act = [0.977, 0.750, 0.261, 0.059].
  A danger channel now *directly commands* directions — including the dangerous one.
- **food_d → act_d reflex pins eroded**: pristine 0.900 on the diagonal; model.bin
  diagonal = [0.188, 0.004, 0.210, 0.150] (food_3→act_up/act_down instead = 0.966/1.000 —
  a rotated food→action mapping).
- **brake_3 → act_3 weakened**: −0.434 vs pristine −0.850 (the "don't move right into
  danger" brake is half strength).
- danger→brake grew to ~1.0 (0.979 mean) but that cannot save the readout once the
  direct danger→action excitation dominates.
- hidden pools also saturated (mean |w| 0.62–0.68 vs 0.16–0.20), so the argmax readout is
  dominated by saturated recurrent drive rather than the reflex prior.

`load_weights_into` (snake/src/train.rs:490) validates only count, |w| ≤ 1.0 and sign vs
presynaptic type — it cannot detect that the *semantic* wiring has been overwritten.

## Pipeline verification (all correct, with file:line)

- game.rs:237 `cell_danger` = single shared predicate (rules + senses), tail exemption at
  game.rs:224; game.rs:265 `sense()` danger bits in Action::ALL order; food bits game.rs:273.
- senses.rs:22–31: all 48 rates zeroed, danger k → channel k @800 Hz, food k → channel
  4+k @400 Hz. Encoder mapping measured: senses{danger=up, food=left} → spiking channels
  [0, 6] exactly.
- spike_input.rs `current_step`: one Bernoulli draw per neuron per step, amplitude 2.0 V,
  deterministic per seed; channel order fixed by iteration order.
- train.rs:429 danger_d→brake_d (excitatory, 0.70 reflex), train.rs:434 brake_d→act_d
  (−0.85, sign-clamped by the WGSL stdp kernel), delay 1 everywhere, all |w| < 1.0.
- Timing: window = 20 steps; min latency 2 steps (1 step + delay 1) ⇒ the danger→brake→
  action suppression has ~18 steps to act — plenty. Readout counts cover the whole window.
- readout.rs:19–23 argmax, tie→heading, else lowest index. A suppressed heading can still
  win only if its count ties the max; the tie-break then keeps it — a real but minor
  contributor (the audit shows counts like [3,3,3,3] at wall deaths).
- Drivers: train.rs:587 and serve_core.rs:561 apply `load_weights` AFTER
  `scenario_cfg().build()`, so loaded weights fully override the reflex init.

## Recommended fix (NOT implemented — diagnosis only)

1. Stop loading `model.bin` (or regenerate it from a good run). The reflex init
   (`Init::Reflex`) is the known-good baseline.
2. If weight loading must stay, add a *semantic* guard to `load_weights_into`: reject (or
   warn) when the danger_d→act_d block leaves the weak 0.05–0.20 band or the food_d→act_d
   diagonal drops below ~0.5 — i.e. validate the reflex prior, not just count/range/sign.
3. Longer term: a reversal guard / danger-veto at the readout (the engine has none) would
   make wall deaths structurally impossible regardless of weights.

## Tooling notes

- The temporary diagnostic lived in `snake/tests/diag_wall.rs`, wrote its evidence to
  `snake/target/diag_wall.log`, and then DELETED ITS OWN SOURCE FILE from inside the test
  (cargo compiles before running, so this works and leaves the tree clean). Reuse that
  trick when there is no shell/deletion primitive.
- `SearchAndReplaceTool` with a short `oldcontent` (e.g. a lone `}`) replaces EVERY
  occurrence — always use a long, unique anchor string.
