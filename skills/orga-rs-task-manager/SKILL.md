---
name: orga_rs_task_manager
description: 'The orga-rs Rust project: SQLite-backed task manager with axum web dashboard, MCP stdio bridge and configurable agent runner (per-task workdir, per-agent FIFO queue with supervised runs, optional run timeout, workdirs config file manageable via API/dashboard/MCP, raw/markdown conversation view, collapsible run output, non-disturbing background refresh); module layout, validation/auth/update semantics, agent/run lifecycle, MCP design decisions, and test structure as of session 11.'
tags:
- orga-rs
- rust
- sqlite
- axum
- mcp
- agent-runner
- dashboard-refresh
- markdown-renderer
created_at: '2026-11-10T09:05:42.002302694+01:00'
---

# orga-rs — SQLite task manager with web dashboard + MCP server + agent runner

Location: `~/Dokumente/orga-rs`. Rust binary (axum 0.8 + rusqlite 0.32 bundled + tokio), one
crate, git repo (github.com/Adrenocrom/orga-rs). Two modes, one SQLite file (WAL + 5 s busy
timeout for a second `serve` instance or external sqlite3 CLI — the MCP bridge never touches the DB):

- `orga-rs [serve [ADDR]]` — web dashboard (default 127.0.0.1:3000); `--help`/`--version` supported
- `orga-rs mcp` — MCP stdio server (JSON-RPC 2.0, protocol 2025-06-18)
- Env: `ORGA_DB` (default ~/.config/orga/tasks.db), `ORGA_URL` (default http://127.0.0.1:3000),
  `ORGA_TOKEN` (optional bearer auth; `serve` requires it on /api/*, `mcp` sends it along),
  `ORGA_WORKDIRS` (default ~/.config/orga/workdirs.json — the workdirs config file)

## Layout
- `src/models.rs` — `Status`/`Priority` enums with `as_str()`; `STATUSES`/`PRIORITIES` derived
  from them (single source of truth). `MAX_TITLE_LEN = 200` matches dashboard `maxlength`;
  `MAX_WORKDIR_LEN = 1024`. Validation: `check_title` (blank + length), `check_enum`,
  `check_due_date` (canonical YYYY-MM-DD via chrono parse + round-trip format check; "" and
  None = no due date), `check_workdir` (absolute path only — relative paths would silently
  resolve against wherever `serve` was started; "" and None = no workdir).
  `Task` keeps status/priority as Strings deliberately (hand-edited DB rows still round-trip);
  `agent_id: Option<i64>` and `workdir: Option<String>` fields.
  Agents: `Agent`/`CreateAgent`/`UpdateAgent` (name ≤100, command ≤2000, prompt_template
  ≤2000, **timeout_secs optional: absent/None or 0 → no timeout, max 86400** — `check_timeout`
  accepts None and Some(0), rejects > MAX_RUN_TIMEOUT_SECS), `RunStatus` enum (queued/running/
  completed/failed/timed_out/cancelled) + `RUN_STATUSES` (6 values), `Run` struct,
  `render_prompt()` — placeholders {id} {title} {description} {status} {priority} {due_date}
  {workdir} ("none" when unset), empty template → default prompt.
- `src/workdirs.rs` — **workdirs config** (session 7): JSON array of absolute paths, default
  `~/.config/orga/workdirs.json` (override `ORGA_WORKDIRS`). `load(path)` re-reads per request
  (edits apply without restart). Error policy: missing file → empty list (feature is optional);
  malformed JSON / non-array → Err (surfaced as 500 with the real reason in the body —
  user-fixable config feedback, not hidden internals); invalid entries (relative, non-string,
  blank) skipped with a log line. Entries trimmed + de-duplicated, order preserved. Reuses
  `check_workdir` so config-entry validity and task-workdir validity cannot drift.
  **Management (session 10, task #13)**: `add(path, dir)` validates (absolute, ≤1024) + trims,
  appends, de-duplicates (existing entry → no-op, position kept), creates the file when
  missing; `remove(path, dir)` trims + literal compare (no canonicalization), unknown entry →
  no-op; both return the updated list and only write when something changed. `save()` writes
  pretty JSON, `create_dir_all`s the parent (ORGA_WORKDIRS may point anywhere). `ConfigError`
  enum: `Invalid` (caller's fault → 400), `Load`/`Save` (file's fault → 500 with reason);
  a malformed config blocks mutations and is left untouched.
- `src/db.rs` — `Db` (own `Connection`), CRUD + `stats()`. `update(&mut self, ...)` runs
  read-modify-write inside an IMMEDIATE transaction, rejects blank titles via
  `UpdateError::BlankTitle`, returns `Ok(None)` for unknown id. Tables: tasks (agent_id FK,
  workdir), agents (timeout_secs INTEGER nullable), runs (agent_id FK ON DELETE SET NULL,
  agent_name snapshot, status/exit_code/output/started_at/ended_at). Agent CRUD
  (`update_agent` in an IMMEDIATE tx, "" prompt_template → None, **timeout merge: None → keep,
  Some(t) → set (0 is a real value = no timeout)**), `assign_agent`/`unassign_agent`/
  `set_workdir` (bump updated_at), run persistence: `create_run(task_id, agent, status)`
  takes the initial status (queued or running), `start_run` flips queued→running (only when
  still queued — cancelled runs are skipped naturally), `next_queued_run(agent_id)` = oldest
  queued run (FIFO), `finish_run`, `unfinished_runs` (queued+running, for startup cleanup),
  `cancel_run` works on queued AND running rows, `requeue_run` (running→queued, safety net).
  `delete_agent` first fails the agent's queued runs ("agent deleted while this run was
  queued") — after deletion the FK nulls runs.agent_id, so nothing would ever pick them up.
- `src/runner.rs` — agent process supervision + **per-agent queue** + **live SSE streaming**.
  `RunRegistry` (Mutex<HashMap<id, mpsc::Sender>> of live runs; `cancel()` uses try_send, Full
  counts as cancelled; plus `streams` map of RunStream for queued/running runs).
  `RunStream`: replay buffer (tail-capped 64 KiB, seq numbers for SSE Last-Event-ID) +
  broadcast channel; `RunEvent::{Prompt,Output,Status,End}`. `AgentSlots` (Mutex<HashSet>):
  `try_acquire` = insert (false when present = busy), `release` removes. `start(db, registry,
  slots, task, agent)`: under the db lock — assign agent, try_acquire the slot, create the
  run with status running (slot free) or queued (slot taken). Queued runs return immediately,
  no process. Fresh runs call `spawn_and_supervise`: spawn `sh -c <command>` with
  `current_dir(task.workdir)` when set (missing dir → spawn error → run failed with clear
  message + slot released), write the rendered prompt to stdin then close. **stdin write
  errors (EPIPE) are NOT run failures**: the child exiting without reading stdin is
  legitimate (`true`, `echo boom >&2; exit 3`); supervision continues and the run's outcome
  is the child's own exit status. **`resolve_timeout(configured)`: Some(t>0) arms a timer,
  None/Some(0) → no timer at all** (`std::future::pending()` in the select! arm — the run
  ends only by exit or cancellation). `supervise()`: select! over child.wait / timeout sleep
  / cancel recv; kill on timeout/cancel; stdout+stderr read to EOF in parallel tasks keeping
  only the last MAX_RUN_OUTPUT_BYTES (64 KiB) per stream, every chunk also pushed to the
  live stream; persist outcome; then `release_and_pull_next(db, registry, slots, agent_id)`:
  release the slot, read the next queued run, `start_run` it (skips cancelled), re-read the
  task AND agent (they may have changed while queued — the run uses the *current* config),
  re-check the run row (deleted/cancelled-after-flip runs never start), re-acquire the slot,
  spawn. `fail_orphaned_runs(db)` at startup flips queued+running rows to failed ("server
  restarted while this run was waiting or active"); queued runs are NOT re-queued (honest
  failure beats surprise spawn). SECURITY: task content travels ONLY on stdin, never on the
  command line — a task title cannot inject shell syntax. The command itself is trusted
  user configuration. **Run output is persisted only at `finish_run`** — during a live run
  the polled `/api/runs` payload is byte-identical every tick (the live output is only in
  the SSE stream), which is what makes the dashboard's render-signature skip effective.
- `src/web.rs` — `AppState { db, registry, slots, workdirs: PathBuf }` (registry + slots are
  Arcs; workdirs is the config path, re-read per request). Routes: tasks CRUD,
  `/api/tasks/{id}/agent` PUT/DELETE, `/api/tasks/{id}/workdir` PUT (body
  `{"workdir": "/abs/path"}`, validated) / DELETE (clear), `/api/tasks/{id}/run` POST (body
  `{}` → assigned agent, or `{"agent_id": n}`; returns 201 with the running OR queued run),
  `/api/agents` CRUD, `/api/runs` (list, ?task_id=&status=&limit= clamp 1..500, status
  validated against RUN_STATUSES incl. queued), `/api/runs/{id}` GET/DELETE,
  `/api/runs/{id}/cancel` POST (queued → DB flip; running → kill via registry; finished →
  409), `/api/runs/{id}/stream` GET (SSE: live runs replay buffer then broadcast; finished
  runs replay stored output; `event: prompt/output/status/resync/end`, replayed events
  carry `id:` seq for Last-Event-ID), **`/api/workdirs` GET (session 7: the configured
  directories; malformed config → 500 with the real reason in the body, unlike other
  internal errors which hide details behind a reference number) + POST (session 10: add an
  entry, body `{"workdir": "/abs/path"}`, 201 + updated list; relative → 400; duplicate →
  no-op) + DELETE (session 10: `?workdir=/abs/path`, 200 + updated list; unknown entry →
  no-op; malformed config → 500, file untouched)**, `/api/stats`.
  `delete_run` handler holds the DB lock across status check + delete so a queued run
  cannot be started in between.
- `src/dashboard.html` — vanilla JS SPA. Slim one-line header (stat pills, filters, count);
  master–detail two-pane layout (task list left, detail right, collapses ≤900px). Task form
  is a native `<dialog>` (add + edit share it; `close` event resets the form so Esc leaves
  no half-finished edit); task cards show a 📁 badge. **Workdir select (session 7)**: the
  task dialog's workdir field is a `<select id="workdir">` built by `renderWorkdirSelect(current)`
  from `state.workdirs` (fetched via `/api/workdirs` in `load()`'s Promise.all) — options:
  "— none —" (value ""), one per configured dir (value = the path), a "(current)" option
  when the task's workdir is not in the config (so saving does not silently change it),
  and "custom path…" (sentinel value `__custom__`) which reveals `#workdir-custom`, a text
  input. `formWorkdir()` returns the effective value (custom input's text when the sentinel
  is selected). The change listener is registered once at script load; `renderWorkdirSelect`
  only replaces the select's *options* (innerHTML), never the element, so the listener
  survives re-renders. **Projects section (session 10, task #13)**: a collapsible
  `<details id="projects-section">` (same pattern as the Agents section) between the task
  layout and the Agents section — an input `#project-input` (Enter or "+ Add project" →
  `addProject()` → POST /api/workdirs) and one `.project-card` per configured dir with a
  Copy button (navigator.clipboard) and a Remove button (`removeProject(dir)` → confirm →
  DELETE with encodeURIComponent). Both update `state.workdirs` from the response and call
  `renderProjects()`; the task dialog's dropdown picks changes up on the next open (every
  open re-renders the select — no live-sync needed while the modal is closed).
  **Agents section** (collapsible `<details>`) holds a "+ Add agent"
  button and the agent cards; the agent form itself is a native `<dialog id="agent-dialog">`
  (same pattern as the task dialog): name, command, prompt template, **timeout (optional;
  empty field → null on create, 0 while editing — the API treats null as "keep", so clearing
  the field while editing must send the real value 0 to actually remove the timeout)**.
  Agent cards show a "no timeout" badge for 0, "timeout Ns" for positive values, nothing for
  null. Runs section: status badges, Cancel for queued+running, Delete for any run, the
  👁 button (Live for queued/running, View for finished) opens the conversation dialog;
  polls every 3 s while any run is live. **Collapsible run output (session 9, task #11)**:
  a finished run's captured output (up to 64 KiB each, 50 runs on the page) is a native
  `<details class="run-output">` with `<summary>output (N characters)</summary>`, collapsed
  by default (the run list is a list, not a log reader — the 👁 conversation view is for
  reading). The open/closed state is kept in `state.expandedRuns` (a Set of run ids) via a
  `toggle` listener, because `renderRuns()` re-runs every 3 s while any run is live and a
  naive `<details>` would snap shut under the user's cursor; `deleteRun` removes the id from
  the set. Live runs have no stored output yet, so the block only appears for finished runs.
  **Non-disturbing background refresh (session 11, task #16)**: the 3 s poll used to rebuild
  every region via innerHTML on every tick, resetting scroll offsets (the run output `<pre>`
  blocks, the panes) and closing an open `<select>` dropdown in the detail pane. Now every
  region renders through `renderIfChanged(region, getData, build, opts)`:
  1. **signature skip** — `sig(value)` is a stable JSON stringification (object keys
     sorted, so key order never matters); `state.sig[region]` caches the last-rendered
     signature and an unchanged one means the DOM is left completely alone. Regions: stats,
     list (`{tasks, selected, agents}`), detail (`{task, agents}`), runs (`state.runs` —
     `expandedRuns` deliberately NOT in the signature: a toggle needs no rebuild, the native
     `<details>` already shows it and the listener records it).
  2. **focus guard** — `opts.guard` (the detail pane) defers the rebuild while it contains
     `document.activeElement`: an open native `<select>` dropdown keeps focus on the select,
     so this is what keeps it open. The deferred render retries on `focusout` (covers
     dismissing the dropdown without picking — no `change` event fires); `pendingRetry`
     (a Set of region names) dedupes so multiple ticks while the dropdown stays open stack
     no listeners, and the retry re-reads the data so it catches up everything.
  3. **`opts.force`** — user-initiated renders bypass both checks (a click/submit must be
     reflected immediately even though focus may sit in the pane). `load({force: true})`
     forwards force ONLY to `renderDetail` — never to `renderRuns`, so a user action while
     reading a run's output does not reset that scroll. All user flows (assign/run/cycle/
     delete task, agent CRUD, form submits, filter changes) call `load({force: true})`;
     `selectTask` forces the detail pane (different task → top).
  4. **scroll preservation** — `buildList`/`buildDetail` capture `scrollTop` before the
     innerHTML rebuild and restore it after (detail: only when the SAME task re-renders —
     `lastDetailTaskId`; a different task starts at the top; filter changes reset the list
     pane to the top via `applyFilters`). `buildRuns` captures each output `<pre>`'s state
     (keyed by `data-run-id`) before the rebuild and restores it after the list is back in
     the document — **scrollTop cannot be set on a detached element** (no layout), so the
     restore loop runs after `appendChild`, not while building. `atBottom` only counts when
     the block was actually scrollable (`scrollHeight > clientHeight + 2` — a collapsed
     `<details>` has no height and would degenerate to "at bottom"); at-bottom blocks stay
     pinned to the tail as output grows, scrolled-up blocks keep their offset.
- **Conversation view (session 8, task #10)** — the 👁 dialog shows the prompt + output of a
  run (live via SSE, or replayed for finished runs — the stream endpoint already serves
  both). **Raw output is the default** (a `<pre class="raw">`, monospace, exactly what the
  agent wrote); a **"Render as Markdown" toggle** (`#stream-md`, `aria-pressed`, choice
  remembered in localStorage key `orga-stream-mode`) re-renders the accumulated output as
  a document (`<div class="md">`). Architecture: output chunks accumulate in `streamOutput`;
  raw mode appends text nodes, md mode re-renders the WHOLE text (blocks can span chunks)
  at most once per animation frame (`requestAnimationFrame` + `mdRenderPending` flag).
  Prompt/status/resync/end segments are always plain-text `<span>`s appended around the
  output element; `rebuildStreamOutput()` swaps the output element in place
  (`replaceChild`) so segment order is preserved when toggling. **Follow-mode auto-scroll
  (session 11)**: every append used to force `log.scrollTop = log.scrollHeight`, so
  scrolling up to read was yanked back down by the next chunk. Now `streamFollowing()`
  (at/near bottom, 4 px slack) is sampled BEFORE the append (after it, the new content
  makes the old position look "scrolled up") and the scroll happens only when it was true —
  scrolling up pauses following, scrolling back to the bottom resumes it. `renderMarkdown(src)` +
  `mdInline(text)` are a hand-written escape-first markdown-subset renderer (headings ATX +
  setext, bullet/numbered lists incl. GFM `[ ]`/`[x]` task items, fenced ```/~~~ code
  blocks, GFM tables, blockquotes, hr, bold/italic/strike, inline code, links/images):
  1. **escape-first**: every text slice runs through `esc()` before any tag is introduced;
     the only tags generated are the fixed literals in the renderer, so untrusted agent
     output can never inject HTML/handlers. Code spans are extracted BEFORE escaping and
     parked behind `\u0000<n>\u0000` placeholders (restored last); literal NULs are stripped
     from the input first so they cannot forge a placeholder.
  2. **URL allow-list**: `mdSafeUrl()` accepts only `http:`, `https:`, `mailto:` and
     relative URLs; `javascript:`, `data:`, other schemes and protocol-relative `//` are
     rejected (left as plain text). Images become `🖼` links, never `<img>` — agent output
     must not make the dashboard fetch things. Links get
     `target="_blank" rel="noopener noreferrer"`.
  3. The URL arrives HTML-escaped (it is a slice of escaped text) — scheme checks are prefix
     tests and the escaped form is what goes into `href=`; a NUL inside a "URL" (code-span
     placeholder) is rejected too.
- `src/mcp.rs` — **14 tools**: list_tasks, get_task, create_task, update_task, delete_task,
  task_stats, list_agents, list_workdirs, **add_workdir, remove_workdir (session 10)**,
  run_task, get_run, list_runs, delete_run. create_task/update_task schemas have a `workdir`
  property with pattern `^(/.*)?$` (empty alternative = clear). `validate_task_body` checks
  workdir client-side. add/remove_workdir take a required non-empty `workdir` string
  (`req_workdir` rejects missing/blank before the round-trip; the server validates
  absoluteness), forward to POST/DELETE /api/workdirs and render the updated list with a
  confirmation line ("Added /tmp/x. 2 configured working directories:"). `instructions`
  mention the queue, workdir and the add/remove tools. Agents are user-configured —
  the model can list/spawn but not create/edit them; the workdirs list IS manageable through
  the tools. Tool-level failures → `isError: true` results (not JSON-RPC errors).

## Tests (83, all passing)
models validation (enums, due dates, title length, workdir absolute-path rule, agent fields
incl. timeout None/0/max, render_prompt incl. {workdir}), workdirs config (trim/dedupe/order,
invalid entries skipped, malformed JSON error, non-array error, missing file → empty,
real-file load, **add: creates file/appends/dedupes/trims/rejects-relative, remove: deletes/
tolerates-unknown/empty-array-left-in-file, malformed config blocks add and is untouched,
save creates missing parent dirs**), db CRUD/merge/blank-title/stats/delete-agent-fails-
queued-runs/timeout-0-survives-updates, REST integration via `tower::ServiceExt::oneshot`
(incl. workdir set/validate/clear, workdirs endpoint: missing file → [], config picked up
without restart, malformed → 500 with reason, **POST/DELETE /api/workdirs: add/duplicate-
no-op/relative-400/DELETE-removes/unknown-no-op, malformed config blocks both mutations and
file stays untouched**; run-in-workdir via `pwd`, queue: second run queued → cancel first →
queued run completes, queued-run cancel, timeout 0 round-trips as 0 not null, SSE streaming
live/finished/queued/unknown, dashboard smoke test asserts the stream-md toggle +
renderMarkdown + the collapsible run-output details/expandedRuns + the projects section
(projects-section/renderProjects/addProject/removeProject) + **the non-disturbing refresh
machinery (renderIfChanged, `function sig(`, `guard: $('#detail')`, streamFollowing,
data-run-id=) are embedded**, **`dashboard_script_brackets_are_balanced`: a small Rust
lexer walks the `<script>` block skipping comments, strings, regex literals and template
literals (incl. nested `${…}` interpolations, tracked via a depth stack) and asserts
brackets balance — catches stray braces in template literals / truncated regexes without a
JS runtime**), runner against real commands (`cat` lifecycle, failing command exit code +
stderr capture, timeout kill, timeout 0 = no timer, resolve_timeout matrix, no-timeout run
still cancellable, cancel, queue: second run queued + different agent unaffected + pickup
after cancel, cancelled-queued-run skipped at pickup, workdir via `pwd`, missing workdir →
failed run, streaming: prompt/output/end order, late subscriber replay, queued-run stream,
replay buffer tail cap), MCP stdio end-to-end against a real axum server (incl. agent tools +
list_workdirs empty-list hint + **add/remove_workdir: add/duplicate/list/remove/unknown-
no-op/relative-path-error/missing-argument-error**).

## Gotchas hit during build
- `&args[1..]` on empty Vec panics — use `args.get(1)`.
- axum 0.8 path syntax is `{id}` (not `:id`).
- `Connection::transaction*` needs `&mut Connection` → `Db::update(&mut self)`.
- chrono parses "2026-1-5" with %Y-%m-%d — validate by re-formatting and comparing.
- MCP inputSchema patterns must allow "" where empty string is a documented value.
- `format!` with raw strings containing JSON braces: build lines with `json!().to_string()`
  instead of fighting `{{`/`}}` escaping (a stray brace made a test line silently unparseable).
- tokio::process::Child stdin must be dropped after writing the prompt, or `cat`-style
  agents never see EOF and hang until timeout.
- rusqlite FK constraints are enforced in tests: runner tests must insert real rows, not
  fabricate structs with made-up ids.
- **Queue tests must not rely on wall-clock sleeps**: `sleep 0.3` can finish before the
  second run request arrives under parallel test load → the second run is `running`, not
  `queued`. Hold the slot with `sleep 30` and free it at a known moment by *cancelling*
  the first run; reconfigure the agent to a fast command before the pickup (a queued run
  re-reads the agent config when it starts).
- **EPIPE on the prompt write is not a failure**: `echo boom >&2; exit 3` exits before
  reading stdin; treating the broken pipe as a run failure produced a misleading error
  and a flaky test. The child's own exit status is the truth — keep supervising.
- `tokio::process::Command::spawn()` is not async (unlike `Child::wait`) — no `.await`.
- **Optional-field update semantics need a "clear" value distinct from "absent"**: the API
  treats an omitted/null field on PUT as "keep current value", so a UI form that wants
  "empty field = cleared" must send a real sentinel (due_date/workdir: `""`; timeout: `0`)
  — sending null silently keeps the old value. The dashboard's agent form originally sent
  null for an empty timeout field, so clearing it while editing did nothing.
- **A no-timeout select! arm needs `std::future::pending()`**: `tokio::select!` requires
  all arms to be futures; `None => no timer` is expressed as a never-resolving future so
  the arm exists but never fires.
- **Native `<dialog>` pattern for dashboard forms (task + agent)**: one shared dialog for
  add and edit; `dialog.addEventListener('close', resetForm)` makes Esc leave no half-
  finished edit (the close event fires for both Esc and explicit `.close()`, so the reset
  must be idempotent); `showModal()` + focus the first input; the Cancel button is always
  visible (no `hidden` toggling like the old inline form).
- **`dashboard.html` is embedded via `include_str!` at compile time**: a running `serve`
  process keeps serving the HTML copy it was built from. After editing the dashboard you
  must rebuild AND restart the server — otherwise the browser shows the old UI while the
  source already contains the new feature. Verify what a server actually serves with
  `curl http://127.0.0.1:3000/` before concluding a dashboard feature is missing.
- **Test helpers that generate unique paths must not be called twice for one fixture**:
  build the app with an explicitly passed path (`app_with(token, path)`) when a test needs
  to write the file the endpoint reads; keep the no-arg `app()` for tests that don't care.
  The same applies to MCP `spawn_server()` — give each spawned server a unique workdirs
  config path (atomic counter) once any test mutates the config, or parallel tests share
  (and clobber) one file.
- **A dashboard `<select>` whose options are re-rendered keeps its event listeners** —
  replace only `select.innerHTML` (the options), never the select element.
- **`for c in iter.by_ref()` holds the mutable borrow — cannot call `iter.next()` inside
  the loop body** (E0499). Use `while let Some(c) = iter.next()` when the loop body must
  consume an extra element (escape sequences in the JS-balance lexer test).
- **A regex-vs-division heuristic in a hand-written JS lexer is only safe if the script
  contains no division** — grep for `\w / \w` patterns first; the dashboard script has
  none, so every non-comment `/` starts a regex literal.
- **Markdown rendering of untrusted agent output must be escape-first, not sanitize-last**:
  escape every text slice before introducing any tag, generate only fixed literal tags,
  allow-list link schemes (http/https/mailto/relative), never emit `<img>`, and strip NULs
  if they double as internal placeholders. A `marked`-style parse-then-sanitize pipeline in
  a no-dependency dashboard is both heavier and riskier.
- **Streaming markdown must re-render the whole accumulated text, not append parsed
  chunks** (a fenced block or table can span chunk boundaries); throttle with
  requestAnimationFrame so a chatty agent cannot re-parse megabytes per chunk.
- **A collapsible UI element in a periodically re-rendered list needs its open state kept
  outside the DOM** (session 9): `renderRuns()` rebuilds the run list every 3 s while any
  run is live, so a native `<details>` would snap shut under the user's cursor on the next
  poll. Track open ids in a `Set` (`state.expandedRuns`), restore `open` from it when
  rendering, update it from the `toggle` event, and prune it when the row is deleted.
  Native `<details>/<summary>` needs zero JS for the toggle itself and matches the existing
  collapsible Agents section.
- **A periodically re-rendered region destroys the user's reading position and open
  dropdowns** (session 11): an innerHTML rebuild resets every scroll offset inside it and
  closes an open native `<select>` (the dropdown lives in the OS layer but the select is
  gone). Three layers fix it, cheapest first: (1) skip the rebuild entirely when the data
  did not change — compare a stable signature (sorted-key JSON) of the region's data, not
  the fetched objects; (2) when a rebuild is needed but the region holds the focus (open
  dropdown), defer it and retry on `focusout`, deduped per region; (3) when it does
  rebuild, capture scrollTop before and restore after — but only for elements already in
  the document, because **scrollTop on a detached element is a silent no-op** (no layout).
  User-initiated renders must bypass all of this (`force`), or the UI feels dead after a
  click; and force must be scoped to the region the user acted on, not broadcast — forcing
  the runs list because the user cycled a status would reset the run output scroll the
  user was reading.
- **"Am I at the bottom?" must be sampled BEFORE appending content** (session 11): after
  the append, the new content makes the old position look "scrolled up", so a check taken
  after would never follow the tail. Sample first, append, then scroll only if it was true.
  Also require the element to be genuinely scrollable first — a collapsed `<details>` has
  no height and every position degenerates to "at the bottom".
- **A tool response that echoes its input breaks naive `!contains` assertions** (session 10):
  `remove_workdir` answers "Removed /tmp/project-a. …" — the confirmation line itself
  contains the removed path, so asserting the whole text does NOT contain it fails. Scope
  such assertions to the list portion (`text.lines().skip(1)`), or assert on the
  confirmation + a different entry instead.
- **Config-file mutations must fail closed on a malformed file** (session 10): `add`/`remove`
  load-then-save; a malformed config surfaces the load error (500 with the reason) and the
  file is left byte-identical — never parse-tolerantly rewrite a config the user broke,
  and never let a mutation silently discard entries the parser skipped.
