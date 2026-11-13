---
name: sven_spawn_agent_tool
description: 'SpawnAgentTool in sven-rs: sub-agent delegation tool with config reuse, one-level recursion guard, shared MCP connections, per-spawn allowed_tools/blocked_tools filters (v0.4.0), and the RunOutcome/StatsStore changes that support it'
tags:
- sven
- sub-agent
- spawn
- tool
- mcp
- whitelist
- blacklist
created_at: '2026-11-13T08:59:19.314435306+01:00'
---

# SpawnAgentTool in sven-rs

`SpawnAgentTool` (src/sven/tools/spawn_agent_tool.rs) lets the model delegate one task to a fresh sub-agent. Params: `system_prompt` (empty → reuses the session's config system_prompt), `user_prompt` (must be self-contained — the sub-agent sees no parent context), and since v0.4.0 the optional tool filters `allowed_tools` (whitelist: exactly these tools; empty list = pure-reasoning agent with no tools) and `blocked_tools` (blacklist: everything except these; ignored when a whitelist is given — whitelist wins).

## Tool-filter semantics (v0.4.0)

- Names are the ones the model sees: `ReadTool`, `mcp__server__tool`.
- **Unknown names are rejected with an error listing the valid ones** — a typo in a whitelist would silently strip tools the task needs, in a blacklist silently fail to block. Only the *effective* list is validated (a blacklist ignored due to a whitelist is not checked).
- `SpawnAgentTool` is never a valid name → the one-level recursion guard cannot be lifted from the prompt; the filters can only shrink the tool set.
- Implemented in `sub_registry(allowed, blocked) -> Result<ToolRegistry, String>`: builds the candidate list (builtin_tools() + MCP clones), validates, then registers only tools passing `passes(allowed, blocked, name)`.
- `ToolRegistry` gained a manual `fmt::Debug` impl (lists tool names) — needed for `unwrap_err()` on `Result<ToolRegistry, String>` in tests; boxed tools are not Debug.

## Architecture

- **Stateful tool, hand-implemented `Tool` trait** — the `tool!` macro only generates unit structs; the spawn tool captures `SvenConfig` + API key + `Vec<McpTool>` at registration time (in `build_agent`, after CLI overrides, so `--host`/`--model` flags reach sub-agents).
- **Config reuse is the point**: host, model, backend, options, data_dir, api_key, max_tool_calls all cloned from the captured config into a fresh `AgentConfig` with `subagent: true`.
- **Recursion guard**: sub-agents get `builtin_tools()` + clones of the session's MCP tools, but NOT `SpawnAgentTool` — delegation is exactly one level deep.
- **McpTool is `#[derive(Clone)]`** for this: the connection lives behind `Arc<Mutex<McpClient>>`, so parent and sub-agent share one client. The parent is blocked awaiting the spawn result while the sub-agent runs, so the lock is never contended.
- **`builtin_tools()`** lives in `src/sven/tools/mod.rs` — the single list both `build_agent` (main.rs) and `SpawnAgentTool::sub_registry` use. Adding a tool = add it there.

## Supporting changes

- `Agent::run` returns `RunOutcome` (was `()`); `RunOutcome` gained `answer: String`, `answer_truncated: bool` (finish_reason == "length"), `error: Option<String>` + a `RunOutcome::error()` constructor. `run_rounds` fills them at every exit path.
- `AgentConfig.subagent: bool` — sub-agents skip the run-finished `notify-send` (parent's notification covers the whole run; one per sub-agent would be noise). Their streamed output IS printed like any tool's activity.
- `StatsStore::record_run` now **reloads the file first** (`reload()`): a sub-agent finishing mid-run writes statistics.json, and the parent's stale in-memory image would otherwise erase the sub-agent's row on its next save. Reload failure leaves the image unchanged (never lose the run about to be recorded).
- `render_outcome()` maps the outcome to the tool result: answer verbatim on success; notes for truncated ("cut off by the output token cap") and thinking-only answers; RoundCap and Error become tool errors so the parent model can react.

## Testing pattern

End-to-end tests use a **one-shot fake HTTP server** on `127.0.0.1:0`: a std::net::TcpListener thread accepts one request, reads headers byte-wise until `\r\n\r\n`, then Content-Length bytes of body, answers with a raw NDJSON Ollama line (`{"message":{"content":"..."},"done":true,"prompt_eval_count":N,"eval_count":N}`). Asserts: tool result text, the captured request body contains both prompts, and statistics.json in the temp data_dir got the run. No reqwest mock dependency needed. The whitelist e2e test parses the captured request body and asserts `body["tools"]` contains exactly the whitelisted names; the unknown-name test asserts `captured` is still `None` (validation happens before any request).
