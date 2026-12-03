---
name: snn_snake_scenario
description: 'The snn workspace''s snake subproject (crate snakesim under snake/): game/senses/readout/train split, snake-serve std HTTP server + /state.json contract, reward-gated R-STDP training fix, 104-test state (incl. L1 stagnation terminator + L2 tabu policy, defaults on, --stagnation-limit N with 0=disabled), tail-chase bug fixed, and the model.bin wall-death diagnosis (loading trained/saturated dumps overwrites the reflex prior)'
tags:
- rust
- snn
- snake
- stdp
- reward-gated-plasticity
- http-server
- web-ui
- bugfix
created_at: '2026-12-01T11:11:49.258750163+01:00'
---

---
name: snn_snake_scenario
description: 'The snn workspace''s snake subproject (crate snakesim under snake/): game/senses/readout/train split, snake-serve std HTTP server + /state.json contract, reward-gated R-STDP training fix (reward_k=1.0 + window_reward_plan), 76-test state, tail-chase collision bug fixed, model.bin wall-death diagnosis'
tags:
- rust
- snn
- snake
- stdp
- reward-gated-plasticity
- http-server
- web-ui
- bugfix
- model-bin
created_at: '2026-12-01T11:11:49.258750163+01:00'
---

# snn workspace — snake scenario (standalone subproject `snakesim`)

The WebGPU SNN workspace gained a snake-playing scenario on 2026-12-01 (inside `snn/`), then **extracted the same day into its own workspace subproject**: root `Cargo.toml` is `[workspace] members = ["snn", "snake"]`, crate `snn` keeps only the engine (+ `snn-demo`), and the snake lives in `snake/` (package/lib `snakesim`, bin `snake-serve`) which consumes the engine as a path dependency `snn = { path = "../snn" }`.

## Layout of snake/
- `src/game.rs` — `SnakeGame`, `Action{Up,Down,Left,Right}` (readout indices 12..16), `Senses`, `MoveOutcome`, `DeathCause{Wall,Self,Timeout}` (labels "wall"/"self"/"timeout"; *no starve death in the engine*), pool `Range` consts, `DANGER_RATE_HZ`(800)/`FOOD_RATE_HZ`(400), `EPISODE_SEED_SALT` (pub(crate)). On eat, `spawn_food()` re-rolls food UNIFORMLY over free cells.
- `src/senses.rs` — `set_encoder_rates` maps `Senses` → `snn::PoissonEncoder`.
- `src/readout.rs` — `readout_action` (argmax spike counts; tie→current heading, else lowest index).
- `src/train.rs` — `SnakeOpts`/`Mode{Play,Reflex,Train}`/`Init`, `build_snake_connectome()` (48 neurons/376 synapses, delay 1, sets `reward_k = 1.0`), `scenario_cfg()` (connectome + mode-dependent amplitude zeroing; public, testable), `window_reward_plan(reward, steps) -> (plastic_steps, delivered)` (public, pure), `run_snake` transcript driver, `run_window` (per-window plasticity gate), weight save/load (pub), `NO_ADAPTER`.
- `src/bin/serve.rs` + bin-adjacent `serve_core.rs`/`cli.rs`/`http.rs`/`json.rs` (all std-only, no new deps). `serve_core.rs` mirrors train.rs's gate via the same `window_reward_plan` (pinned by a test so the drivers cannot drift).
- `tests/game.rs` — integration incl. soft-skip GPU transcript tests (live transcripts land in `snake/target/snake_transcript*.txt`).
- `snake/Cargo.toml` needs `autobins = false` because the bin has sibling module files (plain `src/bin/*.rs` files would otherwise auto-become bins — proven on this toolchain; declared targets' unittests still run).

## FIX 1 (2026-12-01): tail-chase off-by-one in `game.rs`
User-reported "agent dies by self-collision too often". Root cause: `apply` checked `cell_danger(next)` against the body BEFORE the same tick's `pop_back`, so stepping onto the cell the tail vacates this very move (legal tail-chase) died as `SelfCollision`. Fix: private helper `vacating_tail(cell)` (cell == `body.back()`, defensively false on empty body) and `cell_danger` reads *out-of-bounds OR (occupied AND NOT vacating_tail)* — ONE shared predicate for both `apply` rules and `sense()` danger bits. 5 new tests. Residual self-deaths are policy artifacts (readout ties keep heading; no reversal guard → 1-move neck-reversal deaths).

## FIX 2 (2026-12-01): training made the snake WORSE — reward-gated plasticity
User-reported "training does not make the snn play better snake". Root cause (verified in `snn/shaders/snn.wgsl` stdp kernel + `snn/src/params.rs`): the engine's modulation is `dw *= (1 + reward_k·reward)` with default `reward_k = 1.5`, so **reward 0.0 ⇒ gain 1.0 ⇒ full-strength UNMODULATED Hebbian STDP** — the driver's "no reward" was the engine's "learn at full amplitude". ~82% of train windows (every plain move) ran reward-free Hebbian drift that grew ALL co-active pathways (+68%/+62% mean |w|) until they hijacked the argmax readout (bins 1.10→0.20, mean 0.65 vs reflex 1.20). Aggravator: the death penalty −1 gave gain **−0.5**, INVERTING the pair rule on the post-death window (potentiating afferents of the fatal move's neurons, depressing the danger→brake safety path). Also: the old module doc claimed the post-eat window "mostly re-senses the same food direction" — FALSE (food respawns uniformly at random on every eat); the death case does re-sense the fatal state (board freezes).

**Fix (all snake-side, engine untouched):**
1. `reward_k = 1.0` set unconditionally in `build_snake_connectome` → gains {0 → 1 (gated off), +1 → 2×, −1 → 0 = exact no-op}; no reward can invert the rule (needs reward < −1/reward_k).
2. `window_reward_plan`: reward 0.0 → (0, 0.0) = amplitudes forced 0 (no STDP at all); else ((steps/2).max(1), reward) — reward delivered for only the FIRST HALF of the following window, where the earning move's residual eligibility traces are strongest (the post-eat window senses a NEW random state, so a full window would amplify noise). Readout counts still cover the whole window.
3. Gate applied via `net.write_params_direct` (a_plus/a_minus) + `set_reward`, before the loop and re-applied at the mid-window switch (both take effect on the NEXT `step()`).
4. `scenario_cfg(opts)` factored out of `run_snake` (connectome + mode-dependent zeroing; play/reflex carry (0,0) so the gate is inert there); serve's `assemble_engine` reuses it and threads `base_amplitudes` through.
5. The −1 death penalty is now a DELIBERATE no-op under the multiplicative-gain engine (documented honestly in train.rs module docs + README): it stays in the reward channel so a future eligibility-gated dopamine rule could act on it.

**Results (seed 42, grid 8, 20 eps, live RTX 5060 Ti):** train mean 0.65→**1.75** (bins 2.40→1.10, max 8), weights −4.7%/+12.1% (was +68%/+62%); reflex transcript byte-identical (1.20, ±0.0%). Generalization verified by a paired experiment (temp test, then removed): train beats frozen reflex on s7 (3.55 vs 1.40), s1234 (2.35 vs 1.60); decisive frozen replay of trained seed-42 weights on identical episodes: **2.45 mean / max 14 vs reflex-init 1.55 / max 5**. Learning is real but noisy/non-monotonic (bin swings ≈ episode variance; a frozen net swings ±0.8 between bins). Consolidation acts mostly through inhibitory pathways (|w_i| grows, |w_e| shrinks/flat).

## DIAGNOSIS 3 (2026-12-01): "keeps crashing into the wall" — model.bin loaded-weights artifact, sensors NOT broken
User-reported repeated `death=wall`. Full sensory→reflex pipeline audit (senses → Poisson encoding → danger→brake wiring → readout timing → both drivers) found **every stage correct**; a fatal-move audit (12 episodes, frozen nets, replicating the driver loop) showed the danger bit was ON for the chosen fatal direction in **12/12 deaths** — the sensors always reported the wall; the policy overrode them.

**Root cause: the workspace-root `model.bin`** (despite the name, a 376-line plain-text weights file in exactly the `save_weights_file` format, one f32 per line in synapse order) is being loaded via `--load-weights` / `SnakeOpts::load_weights`. It is a trained/saturated weight dump (neuro-symbolic round-trip experiment artifact, sits next to `network_to_symbol_report.md`/`symbol_to_network_report.md`; no code path references it by name — it only enters through `--load-weights`). `load_weights_into` (train.rs:490) validates only line count, |w| ≤ 1.0 and sign-vs-presynaptic-type, so it cannot detect semantic damage. Loading it **fully overrides the reflex prior** (both drivers apply the load AFTER the connectome build: train.rs:585–588, serve_core.rs:560–562):
- `danger_d → act_*`: designed weak 0.05–0.20 (danger channels must never command a direction, README.md:323) → **0.95–1.00 saturated** (e.g. danger_0→act = [0.950, 0.911, 1.000, 0.953]) — a danger channel now directly commands directions including the dangerous one.
- `food_d → act_d` diagonal: designed 0.900 pinned → **[0.188, 0.004, 0.210, 0.150]**, with food_3→act_up/down = 0.966/1.000 instead — food-following reflex eroded AND rotated.
- `brake_3 → act_3`: designed −0.850 → **−0.434** (line 40 of model.bin) — the "don't move right into danger" brake at half strength.
- hidden pools: mean |w| 0.16–0.20 → 0.62–0.68, many at the 1.0 clamp — saturated recurrent drive hijacks the argmax.

**Measured (live RTX 5060 Ti, grid 8, seed 42, 10 eps):** pristine frozen reflex = wall 2 / self 8 / timeout 0, mean 1.20; reflex + model.bin = **wall 7 / self 3 / 0**, mean 0.30 (reproduces the complaint exactly); train + model.bin = wall 6 / self 4, mean 0.60. Long train without weights stays healthy (60 eps: 15 wall / 45 self, bins up to 4.40). 76/76 tests green throughout; working tree clean; diagnostic evidence in `snake/target/diag_wall.log` (ignored artifact).

**Recommended fixes (NOT implemented, diagnosis only):** (1) immediate: stop loading model.bin, run the reflex init; (2) durable: add a semantic guard to `load_weights_into` — reject/warn when `danger_d→act_d` leaves the weak 0.05–0.20 band or the `food_d→act_d` diagonal drops below ~0.5 (validate the reflex prior, not just count/range/sign); (3) structural: a danger-veto/reversal guard at the readout would make wall deaths impossible regardless of weights.

## snake-serve (std::net HTTP server, port 8123)
Serves the `web/` UI from the same port + `GET /state.json` + `POST /reset`|`/restart`; CORS `*` on all responses, OPTIONS 204. Driver thread mirrors train.rs's loop incl. the plasticity gate; snapshot under `Arc<Mutex<_>>`. `/state.json` contract: `{"tick","alive","done","cause"(null|"wall"/"self"/"timeout"),"score","moves","episode","grid","wrap":false,"snake":[[x,y]…] head-first,"food":[x,y],"mode","actions":[up,down,left,right] normalized-to-winner 3-decimals,"spikes":[[neuron,step_within_move]…]}`. CLI: `--mode reflex|train --grid N --seed N --steps-per-move N --max-steps 300 --port 8123 --interval-ms 100 --web-dir web --save-weights F --load-weights F`; `--wrap` rejected (borderless engine); GPU-less start = soft-skip wording, exit 1. A `POST /reset` consumed during the post-death penalty window aborts before the −1 lands (UI affordance, documented).

## web/ UI (dependency-free, offline)
`index.html` + `style.css` + `main.js`: dual mode — LOCAL (JS engine, arrows/WASD, speed slider 40–600 ms, grid 6–12, wrap toggle) and AGENT (polls `/state.json`, editable base URL, auto-retry banner, best-effort POST /reset after death countdown). SNN panel: spike-raster strip consumes `spikes` pairs, bar strip prefers `actions` (order = `DIR_NAMES = ['up','down','left','right']`). Every JSON field optional; malformed frames never throw.

## Engine gotchas (still true)
- `set_input` is volts added per step — write every window step for Poisson variability; `set_reward` persists — reset to 0.0 for non-reward windows; every `spikes_now()`/`weights()` is a GPU readback (control loop = per-move readback is fine, avoid extras).
- `write_params_direct` / `set_reward` take effect on the NEXT `step()` (step() re-uploads `self.params` each step) — apply gates BEFORE the steps they must cover.
- The reward channel is a multiplicative gain on the same-step pair rule, NOT a dopamine-eligibility R-STDP rule: reward 0 can never mean "off" through the reward channel alone (1 + k·0 ≡ 1) — gate the amplitudes instead. A negative gain inverts the pair rule (potentiates anti-causal, depresses causal) — avoid reward < −1/reward_k.
- Reward is one window lagged by design (outcome known only after the readout window); eligibility traces (τ_pre 20 ms / τ_post 25 ms vs 10 ms window) bridge it at ~0.61/0.67 residual.
- `Mode::Reflex` forces `Init::Reflex`, but `load_weights` is applied AFTER the connectome build, so loaded weights fully override the init (verified: loaded run's `initial mean |w_e|` = train run's final).

## Verification state (RTX 5060 Ti, live GPU, 2026-12-01)
**76/76 tests green workspace-wide** (was 71 pre-fix-2): snakesim 30 lib (27 + `window_reward_plan_gates_and_halves`, `scenario_cfg_pins_gain_schedule_and_amplitudes`, `reward_zero_windows_leave_weights_bit_identical` — the primary-bug regression: reward-0 windows must leave weights BIT-identical) + 21 snake-serve (19 + `window_plan_matches_train_rs_semantics`, `assemble_engine_config_carries_the_gain_calibration`) + 4 integration; snn 15 lib + 2 demo + 3 integration + 1 doc-test; zero skips on live GPU. Run: `cargo run -p snakesim --bin snake-serve [-- --mode train]` then open `web/index.html` or http://127.0.0.1:8123/.

## Debris note
`snn/src/snake.rs`, `snn/src/bin/snake.rs`, `snn/tests/snake.rs` remain comment-only tombstones (no deletion primitive in the toolset): `rm` those three + `cargo test` → cargo drops the leftover bin target and the zero-test test target itself; nothing references them (grep-verified 2026-12-01).
