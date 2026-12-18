---
name: lsnn_reset_rates_cli_priority_load
description: 'lsnn --reset-rates implemented & verified 2026-12-18: CLI-priority override of loaded meta rates (eta/eta_out/eta_bias/l2_wout/lambda_reg) gated on per-arm Option<()> markers; bitwise no-op without the flag; pairwise-injection superseded for reset-covered eta/eta_out; explicit CLI 0.0 is a real zero for all five rates; 262 tests green'
tags:
- lsnn
- reset-rates
- load
- warm-start
- t11
- cli-priority
- sentinel
- eta-out
created_at: '2026-12-18T14:24:22.614869050+01:00'
---

# lsnn `--reset-rates` — CLI-priority rate override on `--load` (implemented 2026-12-18)

## What was built (262 tests green, 84 unit + 58 CPU + 98 GPU + 17 CLI + 3 chat + 2 harnesses, two consecutive full passes)

Train-only boolean `--reset-rates` (no value, `--allow-big` shape; requires `--load`):

- **Semantics**: on a loaded model, each of the five persisted schedule
  floats explicitly passed on THIS invocation (`eta`, `eta_out`, `eta_bias`,
  `l2_wout`, `lambda_reg`) REPLACES the stored meta value. Unpassed rates
  keep the stored values (field-wise; a partial reset is fine). Without the
  flag everything is BIT-IDENTICAL to the old stored-wins precedence.
- **Presence mechanism**: `Flags` gained `reset_rates: bool` plus one
  `Option<()>` marker per rate (`eta_given`, `eta_out_given`,
  `eta_bias_explicit`, `l2_wout_explicit`, `lambda_reg_given`) — stamped in
  each rate's parse arm. main.rs:458 builds `train::RateReset` as
  `marker.map(|_| value)`; an explicit CLI 0.0 lands as `Some(0.0)`. No
  value==default heuristics (they misfire exactly on pass-the-default).
- **Validation**: `--reset-rates` without `--load` is the exit-2 cross-flag
  error (main.rs:1219, message names the fresh-build rationale — the
  `--reset-jitter`-requires-`--reset-every` style). With `--load` + zero
  rates it is an ACCEPTED NO-OP (help text + test).
- **0.0-sentinel interaction** (the t8 trap class): reset pass runs BEFORE
  the sentinel fills; `reset.<field>.is_none()` guards BOTH fills
  (eta_bias train.rs:1363, l2_wout train.rs:1381), so an explicit CLI 0.0
  passed with the flag stays a REAL zero (`--reset-rates --eta-bias 0`
  disables the bias channel; `--reset-rates --l2-wout 0` zeroes a stored
  dose). meta.eta_out has NO sentinel of its own (the t8 skill's finding) —
  an explicit `--eta-out 0.0` reset is the rate-zero, honored verbatim.
- **Pairwise-injection supersession** (train.rs:1327-1356): when the reset
  named eta OR eta_out, the schedule-agnostic bootstrap
  (`meta.eta==0.0 && eta_out==0.0 ⇒ stamp CLI eta/eta_out/lambda_reg`
  — src/train.rs:1345-1356) is SKIPPED. Necessary, not cosmetic:
  `--reset-rates --eta 0.0` on a t8-class file leaves both rates 0.0 (the
  injection's own trigger) and an unguarded injection would restamp
  eta_out/lambda_reg from the CLI, silently undoing the user's schedule.
  Arm-pinned in the merge test (5b/5c).
- **Banner order (VERIFIED, unchanged)**: train merge at train.rs:1299-1356
  runs inside `load_or_build_model` (called train.rs:251); `meta0 =
  model.meta.clone()` at train.rs:294 snapshots AFTER the merge; banner
  prints meta0 at train.rs:313. The `hyper:` line therefore already states
  post-merge effective values in every mode (run.rs 279→303→313,
  chat.rs 334→359→375, gen.rs 70→94→99) — the experiment's silent-merge
  detector is sound with NO reorder.
- **No savefile change**: no new meta field; `RateReset` lives only in the
  host call. Roundtrip byte-identity pinned in the merge test (6).
- **Exclusions** (learning rates ONLY): weights, state, seed, Adam
  moments/gates (`--adam*`/`--kp*` stay per-run schedule flags),
  window/batch, topology/neuron hyperparameters.

## Call-site shape (host-side only; shaders/uniform untouched)

`load_or_build_model` gained a `reset: RateReset` parameter (train.rs:1270)
inserted between `l2_wout` and `lambda_reg`. Train passes `cfg.rate_reset`
(TrainCfg gained the field, train.rs:139-148); run/chat/generate pass
`crate::train::NO_RESET` (train.rs:1204, all-None constant) — the flag is
governance-rejected in those modes at the parse layer.

## The t11 command the feature enables (campaign next step)

`lsnn train --source corpus.txt --load runs/t8.lsnn --reset-rates
--eta-out 0.002 --eta-bias 0.05 --eta 0.01 --seed 42 --steps 3000 ...`
— loads the t8 artifact (eta 0.01/eta_out 0.0/eta_bias 0.05 stored), which
without the flag would silently keep eta_out 0.0 (stored wins) and continue
the bias-only regime. With the flag the banner `hyper:` line must show
`eta_out 0.002` post-merge (the detection contract). NOTE a CLI-polarity
trap for the register: `--reset-rates --eta-out 0.0` (explicit zero) is
ALSO a valid arm (freeze twin) — never read an explicit 0.0 as "unset".

## Tests (254→260→262; the wave added 2 unit tests to src/tests.rs)

- `reset_rates_parse_default_values_and_governance` (src/tests.rs:1338):
  default off, bare-boolean shape, per-arm markers, valueless guard
  (`--reset-rates on` → unknown flag 'on'), run/chat/generate governance,
  train membership, the no-load usage error, help-row fragments.
- `reset_rates_cli_priority_merge_default_identity_and_trap`
  (src/tests.rs:1665), 8 arms on REAL savefile fixtures (t8-class
  eta 0.01/eta_out 0.0/eta_bias 0.05): (1) default bit-identity (stored
  wins; l2_wout unset-sentinel fill from CLI dose = today's behaviour),
  no-op arm == plain load bit-for-bit; (2) override (eta_out 0.002 class)
  + field-wise partial reset; (3) full five-rate reset; (4a/4b) explicit
  CLI 0.0 survives the eta_bias sentinel; (4c) unset-sentinel fill with
  flag-unpassed l2_wout + explicit `--l2-wout 0` overriding a stored 0.3
  dose; (5a) all-zero file: injection fires pre-flag; (5b/5c) injection
  superseded under reset (incl. the `--eta 0.0` both-zero trigger trap);
  (6) savefile byte-identity roundtrip.

## Gotchas hit in-session

- The sentinel fills are PART of the legacy precedence: an unpassed l2_wout
  on a stored-0.0 file resolves from the CLI dose with AND without the
  flag (the two wrong-way test expectations I wrote first). The reset is
  not "no CLI reads at all" — it is "no WRITES for unpassed fields except
  the pre-existing sentinel fills".
- `validate_flags` runs INSIDE `parse_flags`, so `parse_err(&["--reset-rates"])`
  already hits the no-load error; the parse-shape pins need `--load`.
- First GPU suite run of the session SIGSEGV'd after t19 (driver flake,
  known workspace class); the two follow-up full runs passed 98/98 both.
