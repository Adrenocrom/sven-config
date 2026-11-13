---
name: sven_python_vs_rust_comparison
description: Feature comparison between the Python sven agent and the Rust sven-rs rewrite; comparison docs in sven-rs root evolved note.md/note2.md → review.md (round 7, 2026-10-14); several gaps closed since
tags:
- sven
- sven-rs
- feature-comparison
- rust
- python
- review-md
created_at: '2026-10-07T10:07:34.857581069+02:00'
---

# sven vs sven-rs feature comparison

The workspace is `sven-rs` (Rust rewrite, github.com/Adrenocrom/sven-rs) of the
Python agent `sven` (github.com/Adrenocrom/sven). Comparison history in the
sven-rs repo root:

- `note.md` / `note2.md` (2026-10-07) — earliest comparisons, **deleted since**.
- `review.md` (2026-10-14, "round 7") — iterative code review of sven-rs with
  carried findings; its headline bug (M1: `content.is_empty()` guard dropping the
  assistant tool-call echo, breaking tool calling on OpenAI/vLLM) has since been
  **fixed in code** (`records_assistant()` in agent.rs now checks
  `!tool_calls.is_empty() || !content.is_empty()`, with a test).

## Python features still missing in sven-rs (verified 2026-11-13)

1. FIFO task queue persisted to `tasks.json` (`task.py`, `tools/task.py`) — no task tool in sven-rs
2. Conversation summarization when history exceeds `max_messages` (`core.py`) — sven-rs only has `max_tool_calls` round trimming
3. Cross-session conversation history (`history.py` → `chat_history.json`) — sven-rs persists input history (rustyline) but not the conversation
4. `touch` tool (`tools/touch.py`)
5. `replaceline` tool (line-number edit)
6. Per-file compile (sven-rs compiles whole projects only)
7. Config profiles (`SVEN_PROFILE`)
8. Ollama `keep_alive` + `repeat_penalty` options
9. `memory.py`/`memory_tools.py` persistent memory — sven-rs's skills store covers a similar role
10. Multi-agent orchestrator + prompt optimizer "Greg" — inactive in Python anyway; sven-rs has SpawnAgentTool (one-level sub-agents) instead

## Gaps CLOSED since note2.md (verified in current code)

- Token usage tracking → sven-rs `statistics.json` with per-model/per-host buckets, `/stats` command ✅
- Git diff tool → `git_tools.rs` exists ✅
- Tool-call echo regression (review.md M1) → fixed via `records_assistant()` ✅
- `MAX_TOOL_OUTPUT` now 350_000 chars (was 10K → 100K → 35K in review rounds)
- New tools since: `LoadAttachmentTool` (load_attachment_tool.rs), `SpawnAgentTool`

## sven-rs features absent from Python

OpenAI/vLLM backends (SSE streaming), MCP client (stdio + Streamable HTTP,
hand-rolled JSON-RPC), CLI flags, non-interactive mode (`--end-of-prompt`),
multimodal `@path` attachments, sub-agents with allowed/blocked tool lists,
strict path confinement (symlink-aware, no y/N bypass), run-finished desktop
notifications, 73+ unit tests across 13 files.

## Other notes

- Python repo has `REWRITE_SPEC.md` at its root — full technical spec of the
  Python implementation intended for the rewrite; consult it when porting.
- Python `SVEN_WORKDIR` is documented in its README but never read by config.py
  (security.py pins PROJECT_ROOT to cwd) — not a real gap.
- Python tools dir also has per-language compile tools (rust.py, java.py,
  dotnet.py, python.py) — sven-rs has one multi-language CompileTool.
- Licenses differ: Python GPL-3.0, sven-rs MIT (independent reimplementation,
  no code copied — see sven-rs README "Provenance").
