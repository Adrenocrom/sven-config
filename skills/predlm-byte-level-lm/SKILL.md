---
name: predlm_byte_level_lm
description: 'predlm crate (lm/, bin pred-lm) in the snn workspace: byte-level next-byte prediction with reflex relay layer, surprise-gated e-prop tails, chat REPL, and the opt-in --batched-readback GPU capture API; flags, modes, tail mechanics, verification state'
tags:
- snn
- predlm
- eprop
- surprise
- byte-lm
- chat
- batched-readback
- wgpu
created_at: '2026-12-03T10:45:19.681567463+01:00'
---

# predlm — byte-level "LLM" scenario (lm/ crate, added 2026-12-03; CHAT added same day)

Built on this branch (where `codepred/` is ABSENT from the tree; README was de-staled from codepred to predlm). Workspace members now: `snn`, `snake`, `lm` (crate `predlm`, bin `pred-lm`). 243 workspace tests green (122 predlm / 90 snakesim / 31 snn), zero warnings, live GPU (RTX 5060 Ti Vulkan).

## What the user asked for → how it maps
- **UTF-8 input stream**: corpus read as validated UTF-8 (file or `-` stdin), byte-level (no tokenizer): 256 identity channels (one per byte value), lag-2/lag-3 FNV-1a-64 hashed into 64-bucket bands (salts 0xB0B2/0xB0B3), rates 600/300/150 Hz; prediction target `stream[p+1]`.
- **Reflex layer**: innate fast pathway `identity[b]→reflex[b]→readout[b]` pinned 0.9 (Reflex init; Random init 0.05..0.20) = the repeat prior, untouched by learning unless tails fire.
- **Learning layer trained via e-prop only on surprises**: hidden E (24) + I (8) pools on a second pathway; e-prop rule 1 (eta 0.005, tau_elig 0.02, gamma_pd 0.3) is the train default; `--pair-rule` = rule 0 with reward_k 1.0 calibration.
- **Surprise threshold**: `SurprisePolicy` = OR of miss (b̂≠b), uncertain (readout margin ≤ --margin 3), novel (context key first seen per episode). Only surprised windows plan a consolidation tail → non-surprised windows consolidate NOTHING (plasticity gated off: reward 0 + amplitudes 0). `novelty_step` helper applies the second-occurrence rule.

## Tail mechanics (the novel part)
Phase 1 (outcome): re-sense SAME context, reward −1 (miss, ceil(budget/2) steps) or +1 (hit, full budget). Phase 2 (miss only, if teacher on and floor(budget/2)>0): same context + teacher burst on the TRUE byte's identity channel at 500 Hz with reward +1. Rationale: reward-only e-prop can only modulate pathways that fire. Tail runs at the START of the next window's iteration (eligibility still fresh), final window's tail flushed post-loop; tail spikes never counted into any readout. `tail_steps 0` → no tails at all (frozen).

## Layout (default N=928 / 10 928 synapses, all delays 1)
`0..256 identity | 256..320 band2 | 320..384 band3 | 384..640 reflex | 640..640+E hidden E | +I hidden I (only inhibitory pool) | +256 readout`; wiring blocks w/ salts 0x5EED_B001..B007: identity→reflex (512 relay pins), layer(sensory→hiddenE .5/.25), layer(E→I .5/.3), layer(I→E .5/.3), layer(hiddenE→readout .1/.25), layer(sensory→readout .05/.1). Readout: 256-spike-count argmax, ties to lowest byte; `margin_of` = top1−top2.

## Modes
`train` (default, episodes 2), `eval` (one frozen pass + top-8 confusions; bytes escaped 'c'/\xHH), `generate` (frozen autoregressive; prompt = --prompt or first ≤16 corpus bytes), **`chat`** (see below). Frozen contract (eval/generate/--no-learn/tail-steps-0): rule 0, amps 0, drift lines exactly `(+0.0%)` — pinned. Honest line `repeat-byte host baseline` in every summary. Smoke fixture accuracy 0.000 vs baseline 0.000 = NO beat demonstrated.

## CHAT mode (--mode chat, lm/src/chat.rs + lm/tests/chat_e2e.rs, +40 tests)
- **Flags**: `--weights F` (default `chat-weights.json` — name is historical, content is the one-f32-per-line format, NOT JSON), `--temperature T` (default 0.0 = argmax; >0 samples readout counts via a host `rand` mirror since the engine PRNG isn't host-reproducible; weights are never sampled), `--max-reply-bytes N` (default 80, stop also at '\n'/NUL, never splits a UTF-8 char — `is_utf8_boundary`), `--train-on-echo` (train on bot's own reply bytes, reward-ONLY, no teacher bursts; default off, echo windows excluded from accuracy population — self-fulfilling), `--no-autosave`. `--source` in chat = optional warmup corpus; `-` is REJECTED in chat (REPL owns stdin); empty source = start empty.
- **Per turn**: prompt `you> `, read line, append to live byte stream, byte-by-byte predict→reveal→surprise-gated tail (SAME `run_prediction_window`/`run_tail`, now `pub(crate)` with the `batched: bool` tail parameter; chat passes `false`), then generate a reply from the frozen net and append reply bytes to the stream context without training them. Auto-save after each learning turn. End-of-turn line: `turn k: windows N  hits H  accuracy A  weight-drift L1 D…`.
- **Commands**: `/help /learn on|off /save /reload /reset /stats /quit`; unknown → friendly error. `--no-learn` sessions REFUSE `/learn on` (honest refusal: frozen rule-0 arm can't re-arm; uncalibrated reward_k would invert −1 tails).
- **Gate = runtime state**: `lm_cfg_with` puts chat in the SAME trainable matrix as train (`trainable = matches!(mode, Train|Chat) && learn`); `/learn off` gates at runtime by dropping pending tails (windows stay reward-0 → bit-identity, the engine's zero-reward pin). `/learn on` after `/learn off` re-arms. `effective_learn()` still Train-only (chat decided at runtime).
- **Summary** prints honest comparison: turns, bytes (user+bot separately), windows/hits/accuracy vs repeat-baseline with explicit "does not beat" verdict, surprise counts by type, echo/autosave counters, weight-drift L1 (`l1_delta` pub helper in train.rs) — learning happened iff L1>0.
- **Verified chat smoke** (fixture corpus, seed 42, transcript `lm/target/chat_transcript.txt`): per-turn accuracies 0.000/0.000/0.000 — the 2nd "hello" did NOT predict better; summary accuracy 0.007 vs baseline 0.023 = does not beat; drift L1 340→356 proves real weight motion. Chat-e2e process tests pipe stdin into the real binary.
- **Known caveat (documented, pinned as-is)**: surprise tails consolidate into ALL seven blocks including identity→reflex (0.9 → 0.83–0.95 observed) — train mode's established behavior, chat reuses it; no reflex protection was invented for chat that train lacks.
- Session exit codes: 0 finished, 1 run error, 2 args (chat knobs validated via shared `PredLmOpts::validate`, `--max-reply-bytes ≥ 1` chat-only).

## BATCHED READBACK (--batched-readback, added same day)
- **Engine API** (`snn/src/sim.rs`): `begin_spike_capture(&mut self, base_idx: usize, n_out: usize, max_steps: usize)` + `end_spike_capture(&mut self) -> Vec<u32>`. While armed, `step()` piggybacks a `copy_buffer_to_buffer(spike[base..], arena[rows*row..])` INSIDE the step's own command encoder (verified: `step()` builds and owns its encoder — no extra submit). `end` = ONE map_async + ONE `PollType::wait_indefinitely()` poll (mirrors `read_buffer`), sums rows host-side with bytemuck. Begin/end panic when double-armed/unarmed (catch_unwind-pinned in `snn/tests/eprop.rs::T10`).
- **wgpu 30 GOTCHA (cost one test iteration)**: `MAP_READ` buffers may NOT also be `COPY_SRC` — validation error "`MAP` usage can only be combined with the opposite `COPY`". So a mappable staging arena CANNOT be regrown via migrate-copy; it is sized ONCE in `begin_spike_capture` from `max_steps × n_out u32` and reused across windows (grows only at arm). `step()` therefore never allocates; steps beyond the declared budget silently drop rows (caller bug).
- **No new buffer-usage flags needed**: `buffers.spike` gets `COPY_SRC` from the shared `storage = STORAGE|COPY_DST|COPY_SRC` mask in `SpikingNetwork::assemble`.
- **Wiring**: `run_prediction_window(.., batched: bool)` — `true` = begin/no-readback-loop/end + assert len == 256; `false` = legacy per-step `spikes_now` byte-for-byte. Both train.rs call sites (run_prediction_passes ~line 736, run_generate_pass ~line 872) pass `opts.batched_readback`; both chat.rs call sites pass literal `false`. Generate mode DOES honor the flag (frozen windows, same counts).
- **CLI**: `--batched-readback` flag (flag-presence style like `--pair-rule`), `CliOpts.batched_readback` → `PredLmOpts.batched_readback` 1:1, default false. Header line appends `  batched-readback on/off` after `stdp` — tests assert `stdp true`/`stdp false` substrings only, so appending is safe. Transcript-format sample in README.md updated.
- **Equivalence**: results are byte-identical to legacy (passive readback). Pinned by `lm/tests/e2e.rs::batched_readback_train_matches_legacy_decisive_output` (same fixture file — the header carries the source path, so twin arms must share one file — same seed 42; body below the mode header byte-equal, header differs only in the token).
- **Where the speedup is**: legacy = one staging alloc + submit + `poll(wait_indefinitely)` CPU-block PER STEP; batched = those once per WINDOW (`steps_per_window` steps) → removes ~steps_per_window−1 CPU↔GPU sync stalls per window, engine stays GPU-resident.

## Gotchas (found/decided while building)
- Engine has no weight-write API → reflex prior must be wired at construction (Init::Reflex pins), never "loaded then protected".
- `set_reward`/`write_params_direct` act on the NEXT step → set gates BEFORE the phase step loop.
- Under rule 1 amps are inert but the driver still gates them (driver structurally identical for both rules).
- Homeostasis (ADAPT integrator) runs ungated — shapes firing, never weights.
- Margin semantics `margin <= threshold` (0 marks exactly margin-0 windows).
- Teacher vs lag-1 rate collision on the same identity channel: last `set_rate` wins (teacher set last → 500 Hz).
- Tooling: relative-only file paths, `.gitignore` gained `/lm/target`, `chat_transcript.txt` persisted by chat-e2e like the pred_transcript ones.
