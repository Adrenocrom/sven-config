---
name: compile_probe_execution_evidence
description: 'How to generate real execution evidence for scripts when only a suspected compile-check tool exists: syntax-error probe/revert pattern plus honest reporting of unexecuted shell tests'
tags:
- testing
- evidence
- sandbox
- python
- compile
- honesty
- agent-tooling
created_at: '2026-11-30T10:44:00.318695081+01:00'
---

# Proving a "compile-only" tool really executes your language

## Problem

In sandboxed agent runs there is often no shell and no `TestTool` for the
language at hand (e.g. Python "Unsupported language"). A `CompileTool` that
"compiles" may or may not actually parse/execute the file. If it silently
no-ops, you have verified nothing — and you cannot claim testing evidence.

## Pattern to generate real evidence

1. `CompileTool(language)` on the real file → expect clean. This alone is
   weak evidence.
2. **Inject a deliberate syntax error** (e.g. a stray `)` after the imports),
   run the compile again, and **require an explicit failure with a non-zero
   exit / error message**.
3. Revert the probe (exact string replace of the two-line diff) and compile a
   final time → clean.
4. Record all three outcomes in the test report. If step 2 does NOT fail,
   the compile check is a no-op and you must NOT claim "tested/verified" —
   only desk-checking evidence exists, and the report must say so plainly.

## Related environment checks worth doing

- Try `TestTool` for the language (accept "Unsupported language" as a finding).
- Probe any task-server MCP (`list_agents`, `task_stats`) and one direct HTTP
  fetch of its port to confirm it is down (connection refused) rather than
  assuming; retry at least once late in the session.
- If a server exists, spawning an agent run is the way to execute real shell
  acceptance tests; log run output as proof.

## Honesty rule for the report

Shell commands that could not be executed must be listed as "not executed".
Their expected output may be given as a source trace, clearly labelled as
traced (not run). Never paste a fabricated transcript as executed output.
