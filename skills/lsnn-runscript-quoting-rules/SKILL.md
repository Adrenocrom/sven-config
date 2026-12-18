---
name: lsnn_runscript_quoting_rules
description: 'run_experiments.sh wiring rules after the L1024 bash syntax break: apostrophes inside single-quoted printf format strings kill the whole script; use B2 not B'', keep prose in heredocs, require bash -n pre-commit gate'
tags:
- lsnn
- bash
- wiring
- quoting
- run-experiments
- pre-commit
- gotcha
created_at: '2026-12-18T12:05:53.433583583+01:00'
---

# run_experiments.sh wiring: bash quoting + syntax-safety rules (L1024 incident)

## Context
2026-12-18: the t9alt wiring pass introduced a bash syntax error that broke EVERY task in run_experiments.sh (not just the new one). Root cause: contingency letter `(B')` — copied verbatim from task.md prose — was written inside a printf **single-quoted format string**; the apostrophe terminated the quote early and bash errored at line 1024 (`syntax error near unexpected token ')'`). Bash parses the whole file, so one bad quote kills every task.

## The rules
1. **Text destined for `printf '…'` plan/history lines must be apostrophe-free by construction.**
   - Contingency letters: use `(B2)` / `(B-prime)` in shell strings; reserve `(B')` for task.md/markdown only.
   - No possessives/contractions (`t5's`, `don't`) in single-quoted strings — rewrite ("the t5 value", "do not").
2. **Safe zones for apostrophes** (verified in the file's structure):
   - `cat <<'HELP'` / `cat <<'USAGE'` heredoc bodies — literal text, not quote-parsed. Collisions ruled out: terminator words appear only at their declared lines; grep `^HELP$` / `^USAGE$` must return exactly one hit each.
   - Full-line `#` comments (quote-blind).
   - Double-quoted strings.
3. **If an apostrophe is unavoidable**, only the `'\''` idiom: close the quote, backslash-escaped literal `'`, reopen. Current single legitimate case: run_experiments.sh L1024, `(B'\'')` inside the t9alt plan printf (renders `(B')`).

## Verification protocol for ANY wiring edit (static — repo env has no shell executor)
- Walk every single-quoted string in live code for embedded apostrophes (44 sites as of 2026-12-18; t7/t9/t9alt plan lines are each ~2 kB — the highest-risk text).
- Structural balance counts as the parse-shift detector: if/fi 35/35, for/done 5/5, case/esac 6/6 (L605, 831, 887, 932, 954, 1350), 50 functions / 49 column-0 `}` + 2 one-liners, braces 52:52. A discrepancy anywhere ⇒ hunt for a quote-induced shift elsewhere before concluding.
- Heredoc inventory: exactly 2, quoted delimiters (L87 USAGE→L91, L1030 HELP→L1231).
- Failure-point corroboration: bash aborts at the FIRST unbalanced quote — an error at L1024 proves L1–1023 parsed complete; use this to bound the suspect region to text added since the last run-verified state.

## Enforcement (the real fix)
**`bash -n run_experiments.sh` as a pre-commit gate** — one command would have caught L1024 instantly. Note: `sh run_experiments.sh` (dash) gives misleading usage output because of bash arrays; always `bash run_experiments.sh`. User-side parse check remains cheap insurance on every wiring wave: `bash -n run_experiments.sh` before running any task.
