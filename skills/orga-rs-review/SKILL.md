---
name: orga_rs_review
description: 'Review history of orga-rs: session-1 review findings (all resolved in session 2), session-3 agent-runner feature (configurable agents, task assignment, supervised runs, MCP tools), session-4 per-task workdir + per-agent FIFO queue; 49/49 tests pass.'
tags:
- orga-rs
- rust
- axum
- sqlite
- mcp
- code-review
- agent-runner
- workdir-queue
created_at: '2026-11-10T09:42:53.404978779+01:00'
---

# orga-rs — review + feature history

## Session 1 (review)
Findings written to `review.md`: due_date never validated (garbage silently never counts
as overdue), list filters unvalidated (bogus → misleading empty list), blank-title policy
divergence between web and DB layers, `Db::update` read-modify-write without transaction,
stale WAL comment, no auth but README advertises 0.0.0.0, mutex-poisoning unwrap in
handlers, internal error strings leaked to clients, dashboard unhandled promise
rejection, `Db::create` row-vanish unwrap, plus nits (json.clone, client-only maxlength,
tokio full features, no graceful shutdown).

## Session 2 (fixes — all resolved)
- `check_due_date`: canonical YYYY-MM-DD via chrono parse + round-trip; enforced on
  POST/PUT/MCP; tool schemas carry pattern `^(\d{4}-\d{2}-\d{2})?$` (empty = clear).
- List filters validated → 400 with precise message.
- Blank title unified: `UpdateError::BlankTitle` → 400 at both layers.
- `Db::update` in IMMEDIATE transaction; WAL comment corrected.
- Mutex poisoning → 500 (`lock_db`); internal errors logged with `#N` reference, client
  sees only "internal server error (reference #N)".
- Dashboard `load()` catches + toasts.
- `ORGA_TOKEN` bearer auth (constant-time-ish compare, MCP forwards, dashboard prompts
  once on 401 and retries); README security warning before the 0.0.0.0 example.
- Nits: enums as single source of truth, server-side MAX_TITLE_LEN, MCP `instructions`,
  `outputSchema`+`structuredContent` for task_stats, compact list output, `--help`/
  `--version`, tokio features trimmed, graceful shutdown, UTC choice documented.
- Tests 16 → 25.

## Session 3 (agent runner feature)
Agent config mask (dashboard `<details>`: name, command, optional prompt template with
{id} {title} {description} {status} {priority} {due_date}, timeout; edit/delete).
`POST /api/tasks/{id}/run` (body `{}` → assigned agent or `{"agent_id": n}`; running
assigns the agent). Runner: `sh -c` spawn, prompt on **stdin only** (no shell injection
from task content), stdin closed after write so `cat`-style agents terminate, supervision
(running → completed/failed/timed_out/cancelled), output tail-capped 64 KiB, cancel via
DELETE /api/runs/{id} (409 when not running), orphaned runs failed at startup. Runs view
with polling. MCP tools: list_agents, run_task, get_run, list_runs. Agents are
user-configured only. Tests 25 → 40. **Original timeout semantics: 0 → default 600 s.**

## Session 4 (workdir + per-agent queue)
- **Per-task workdir**: optional absolute path (relative rejected — would silently
  resolve against wherever serve was started), ≤1024 chars, `check_workdir`; set via task
  create/update, `PUT/DELETE /api/tasks/{id}/workdir`, dashboard form field + 📁 badge;
  agent process spawned with `current_dir(workdir)`; missing dir at run time → run failed
  with clear message (not a spawn in the wrong place). `{workdir}` prompt placeholder.
  Migration `ALTER TABLE tasks ADD COLUMN workdir` (pragma-guarded).
- **Per-agent queue**: `AgentSlots` (HashSet, try_acquire/release) — one live instance per
  agent; busy agent → run recorded `queued`, FIFO pickup on slot release
  (`release_and_pull_next`: release → next_queued_run → start_run (skips cancelled) →
  re-read task+agent (current config wins) → re-acquire → spawn). `RunStatus::Queued`
  added (RUN_STATUSES now 6). Cancel works on queued (DB flip) and running (kill) runs.
  Dashboard: queued badge, cancel while queued, polls while queued or running, toast
  explains queueing. MCP: run_task hint differs for queued, schemas + instructions
  updated. `delete_agent` fails queued runs first (FK would orphan them). Startup fails
  queued+running runs (no surprise spawns).
- **Robustness fix found by a flaky test**: EPIPE on the prompt write is NOT a run
  failure — `echo boom >&2; exit 3` exits before reading stdin; the child's own exit
  status is the truth, supervision continues.
- Tests 40 → 49. Queue tests hold the slot with `sleep 30` and free it by cancelling
  (wall-clock sleeps race under parallel test load); the agent is reconfigured to a fast
  command before pickup since queued runs re-read the config.

## Session 4.5 (uncommitted in worktree, found during session 5)
- `delete_run` feature: `DELETE /api/runs/{id}` (stops live run first), cancel moved to
  `POST /api/runs/{id}/cancel`, MCP tool `delete_run` (11 tools now), queue pickup
  re-checks the run row before spawning (deleted/cancelled-after-flip runs never start).
- `END_OF_INPUT_MARKER` appended to every prompt (not duplicated when the template ends
  with it) so agents can detect end-of-task without stdin EOF.
- **Bug found in session 5**: the marker constant had been corrupted to
  `"###END_OF_INPUT###\n/close\n###END_OF_INPUT###"` (stray `/close` line) — 2 runner
  tests failed; fixed to plain `"###END_OF_INPUT###"`.
- Tests 49 → 54.

## Session 5 (dashboard redesign — task "better gui")
- **Slim one-line header** (sticky): title · stat pills (Total/To do/In progress/Done/
  Overdue as inline `b+small` pills, not cards) · + Add task · status/priority filters ·
  task count. Old `.toolbar` removed.
- **Master–detail layout**: `.layout` grid `minmax(280px,2fr) minmax(340px,3fr)`, collapses
  to one column ≤900px (select scrolls detail into view there). Left pane = compact list
  cards (button elements, keyboard-focusable, selected state ring) showing **task id**
  (`#7` monospace), title, status/priority/due/agent badges. Right pane = detail: id,
  title, description (pre-wrap), status badge (click cycles), priority/due/workdir
  badges, agent select + ▶ Run agent + Edit + Delete, created/updated timestamps.
- **Taller description fields**: task dialog textarea rows 2→6, agent prompt template
  rows 2→4.
- JS: `state.tasks` + `state.selected` kept in state; `renderList()`/`renderDetail()`
  re-render from state; `load()`/`refreshRuns()` update both panes; deleting or
  filtering away the selected task → detail shows placeholder.
- README dashboard section updated to match. Tests still 54/54.

## Session 5.5 (live conversation streaming — task "stream the agent conversation")
- `RunStream` per run: replay buffer (tail-capped 64 KiB, seq numbers) + broadcast
  channel; `RunEvent::{Prompt,Output,Status,End}`; registered from run creation (queued
  runs stream too), removed when the run ends.
- `GET /api/runs/{id}/stream` SSE: live runs replay buffer (with `id:` seq for
  Last-Event-ID) then broadcast; finished runs replay stored output; unknown → 404;
  `event: resync` on broadcast lag; keep-alive.
- Dashboard 👁 Live dialog: fetch + ReadableStream reader (not EventSource — cannot send
  Authorization header), frame parser, colored prompt/output/status/end spans.
- Tests 54 → 67.

## Session 6 (timeout optional — task "timeout should be optional")
- **Semantics changed from "0 → default 600 s" to "absent or 0 → no timeout at all"**:
  `resolve_timeout()` in runner (None/Some(0) → no timer arm, expressed as
  `std::future::pending()` in the select!); `check_timeout` accepts None/Some(0), caps at
  86400; `update_agent` merge keeps Some(0) as a real value (None = keep).
- Tests pin the matrix: `timeout_resolution_absent_and_zero_mean_no_timer`,
  `timeout_zero_means_no_timer_at_all` (sleep 2 completes), `a_run_without_timeout_can_
  still_be_cancelled`, `agent_timeout_zero_is_a_real_value_and_survives_updates`,
  web test `timeout 0 round-trips as 0, not null`.
- **Bug found in session 6**: the dashboard agent form sent `null` for an empty timeout
  field on *update* — the API treats null as "keep current value", so clearing the field
  while editing silently kept the old timeout. Fixed: empty field → `0` while editing
  (real value = no timeout), `null` on create. Placeholder now says "empty = none".
- README: agent fields documented as `timeout_secs` (optional; absent or 0 → no timeout,
  max 86400); dashboard section says "optional timeout".
- Tests 67/67 pass.
