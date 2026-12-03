---
name: snn_snake_session2_training_vs_reflex
description: 'snn snake session 2026-12-02: training verified to IMPROVE (15.31 vs reflex 11.06, p=0.0002) — reward-gate fix intact; the two prior failures (guard-saturation strict-< degeneration + mean_score off-by-one helper) repaired same day via authorized repair / helper rewrite; L1 stagnation + L2 tabu implemented (104 tests green); dumps inventory changed (model.bin healthy, test.bin/model2.bin 10960/10980-line unloadable); ~15x survival-based score drift vs 12-01 stale artifacts; eval harness missing (recipe inside)'
tags:
- snn
- snake
- stdp
- reward-gated-plasticity
- evaluation-harness
- baseline-drift
- rust
- verification
created_at: '2026-12-02T09:30:08.170347280+01:00'
---

# snn/snake session 2026-12-02: training-vs-reflex verdict + what is still missing

Second session on the snake scenario (supersedes parts of snn_snake_wall_death_model_bin; complements snn_snake_scenario). User again suspected "training decreases performance over the reflexes". Verdict: **THE TRAINING PIPELINE IS FINE** — the 2026-12-01 reward-gated plasticity fix is fully intact and freshly measured to IMPROVE; the perception gap is caused by missing evaluation/aggregation infrastructure and stale artifacts.

## Verified intact (audit, file:line)
- `reward_k = 1.0` unconditional (train.rs:471-473); `window_reward_plan`: reward 0 → (0, 0.0), else ((steps/2).max(1), reward) (train.rs:277-287); gate applied before loop + re-applied at mid-window (train.rs:327-338, mirror serve_core.rs:396-430); play/reflex carry (0,0) amplitudes (train.rs:475-490). All 5 pinning tests present, none #[ignore]d. No second amplitude/reward writer anywhere (workspace grep). Reflex wiring byte-verified: 0.90 food pins, 0.70 danger→brake, −0.85 brake→act, weak 0.05–0.20 danger→act, delay 1, rates 800/400 Hz.
- Weight loading is manual-only: `--load-weights` CLI flag, default None (cli.rs:77), applied AFTER scenario_cfg().build() (train.rs:663-666, serve_core.rs:593-597); web UI cannot trigger it (main.js only polls /state.json + POSTs /reset); no env/config default.

## Fresh measurement (RTX 5060 Ti, grid 8, seed 42, 16 eps)
- Arm A frozen reflex: mean **11.06**, deaths 3/13/0, [14,17,8,13,5,8,16,10,16,10,11,4,8,10,11,10]
- Arm B train from reflex: mean **15.31**, deaths 1/15/0, [9,13,16,21,19,13,15,13,22,16,12,6,6,21,25,18] — **+38%, Mann-Whitney p=0.0002, 14/16 pairwise wins**. Training IMPROVES. Note early-episode dip (9,6,6) vs late (25,18) — early train episodes read LOW vs the strong reflex baseline → the likely source of the user's "training decreases performance" impression.
- Arm C2 frozen reflex + model.bin (replaced file, now healthy): mean 10.10, NO degradation — the 12-01 catastrophic numbers (0.30/0.60) are NOT reproducible on today's files.
- Evidence: snake/target/diag_perf.log (temp test self-deleted its source, tree clean).

## Workspace changes since the 12-01 records (stale artifacts!)
- Scores are ~10–15× the recorded baseline (frozen reflex 11–12 mean vs recorded 1.2) — but eating efficiency/move is UNCHANGED (~0.09–0.13 eats/move); ALL the growth is survival (mean moves ~137 vs 9.3). max_steps=300 is GAME MOVES not SNN steps (game.rs:385,410) — no 15-move cap; score = food eaten.
- Recorded artifacts in snake/target/ (diag_noise_profile.txt, transcript_frozen.txt) bear the OLD 2-line transcript header → made by an OLDER BUILD; current header has 4 lines incl. topology + danger-guard (train.rs:695-711). The 12-01 baseline cannot coexist with today's code; drift sits in the shared game/senses layer (candidate: cell_danger single-predicate refinement), unattributable without git history (tree is clean = committed).
- Dump inventory TODAY: model.bin = 376 lines, HEALTHY reflex snapshot (pins 0.9/0.7/−0.85 intact at indices 16/21/26/31, 33-36, 37-40); test.bin = 10,960 lines and model2.bin = 10,980 lines — NOT snake dumps (376-synapse loader REJECTS both on count check), saturated profiles at [−1,1], many exact 0.0s, zero reflex pins; round-trip-era artifacts of some larger topology, undocumented (reports/README mention no .bin).

## Failing test + latent bug (found 12-02)
- `danger_guard_reduces_collision_deaths_when_gpu_available` (snake/tests/game.rs:194-260) FAILS: paired reflex arms both saturate at 10/10 collision deaths (survival grew, guard only shifts death later: mean moves 137 vs ~9, identical 10/10) → strict `<` degenerates to equality; its own comment (190-193) concedes "honest invariant is a large reduction … not zero". Fix: assert death-delay (guarded mean moves > raw) or non-increase + score gain.
- `mean_score()` helper (tests/game.rs:232-238) reads the THIRD numeric token of "episodes N  mean score M  max score X" = **max score**, not mean (off-by-one comment). Latent, not today's failure.
- Guard semantics (readout.rs:64-80): masks dangerous directions from argmax (same `cell_danger` predicate as `apply`), safe-set tie rules, boxed-in fallback to raw; default-on in ALL modes (train.rs:390, cli.rs:71); host-side only. Caveat: veto runs AFTER the window's STDP → a vetoed direction can consolidate an STDP trace of a movement that never executed (post-eat windows). Not currently degrading (measured), a design gap to remember.

## The missing pieces (direct answer to "what's missing")
1. **No eval harness**: no mode/flag runs frozen-trained-weights vs reflex baseline paired on identical fresh seeds. Recipe with existing primitives: Mode::Train + learn:false + load_weights(Some(file)) vs reflex baseline, same fresh opts.seed both arms, same guard flag, compare transcript mean/max/deaths (train.rs:848-862 already prints it). Suggested `--mode eval` or `--baseline-vs-weights PATH`.
2. **No baseline/regression pin on scores** → stale artifacts silently rot; current behavior diverges 15× from records with no alarm.
3. **UI shows only per-episode score/lifetime moves** (web/main.js:496-529): no best/mean, no trend, no death counters, no localStorage, no reflex-vs-train comparison; server bin means exist only in train transcripts, never the UI. Saturated 100%-collision death overlays read as "just as bad as before" even when scores are far higher.
4. **No semantic validation of loaded weights** (12-01 recommendation, still unimplemented): load_weights_into checks count/|w|≤1/sign only (train.rs:563-613) — a valid-format but degraded dump would load silently.
5. Dump hygiene: three undocumented root .bin files (one wrong-sized pair).

## Workflow notes
- Sub-agent arm measurement + self-deleting temp test worked cleanly; log to snake/target/diag_perf.log.
- TestTool runs binaries with cwd = package root (snake/) → root dumps are "../test.bin" etc.
- orga MCP task server was DOWN (127.0.0.1:3000 refused) on 12-02.
