---
name: gemma4_ollama_early_stop_tools
description: 'Why gemma4:12b (Ollama) stops early with empty responses and fails to call tools to persist files — multi-layer protocol bugs around Gemma 4''s native non-JSON tool-call format, with tested workarounds (update Ollama+artifact, schema-in-prompt, stream:false, agent-loop retry healing)'
tags:
- gemma4
- ollama
- tool-calling
- early-stop
- empty-response
- llm
- agent-loop
created_at: '2026-11-13T09:27:56.986456029+01:00'
---

# Gemma 4 (gemma4:12b/26b/31b) early-stop & tool-calling failures — research findings

Task context: gemma4:12b used as an agent model "stops early" and "doesn't use tools to
persist files on its own sometimes". Research (Nov 2026) across Ollama GitHub issues,
HF forums and vendor docs shows this is a **known, multi-layer ecosystem problem**, not
a single user misconfiguration.

## Root cause framing

Gemma 4 uses a **native, non-JSON tool-call protocol**:
`<|tool_call>call:func_name{key:<|"|>value<|"|>,num:42}<tool_call|>`
(unquoted keys, custom string delimiters `<|"|>`, different multi-call behavior).
Every layer that assumes "OpenAI-compatible = JSON tool calls" can corrupt the
conversation: chat template → GGUF artifact → runtime parser → streaming deltas →
OpenAI proxy → client agent → agent-loop retry. Failure at any layer looks like
"model won't use tools" or "model stops early".

## Symptom → cause → fix matrix

| Symptom | Cause | Fix |
|---|---|---|
| Empty response, `eval_count≈2-49`, `done_reason:"stop"` after tool result or long system prompt | 0.20.x gemma4 renderer tokenization inflation (prompt_eval 4.3× too high); parser drops tokens | **Update Ollama ≥0.21.x** (fixed; verified through 0.23.1). Re-pull model |
| Thinking runs 6000-8000 tokens then stops, never emits `<\|tool_call\|>` | Thinking consumes entire `num_predict` budget; model fails thinking→tool_call transition | Raise `num_predict` (8192+); keep prompt/tool schema simple; **put JSON schema in system prompt instead of `tools` array** (3/3 vs 1/3 success, ollama#15428 maxbanton) |
| Tool calls dropped in streaming (data lands in `reasoning` field, empty `content`) | Streaming delta parser bugs | Use `stream:false` for tool-call requests |
| Tool call parse crash "invalid character" (#15241), `<unused50>` spam, HTTP 200 EOF without `done:true` | Ollama gemma4 parser bugs | Update Ollama; or serve via **llama.cpp** (fixes in PRs #21326, #21343) or vLLM v23+ |
| Tool-call args with keys containing spaces silently discarded (empty content, finish stop) | Ollama parser | Avoid spaces in tool arg keys; update Ollama |
| Model answers in prose instead of calling tools | Small-model behavior + weak tool-use directive | Explicit system prompt: "Always use write_file to persist files, never print contents"; re-prompt nudge on miss (Unsloth PR #4783 pattern) |
| Infinite tool loops / self-reinforcing malformed turns | Malformed assistant tool-call turns fed back into history | **Never replay poisoned turns**; cap retries; suppress duplicate calls |

## What actually works (ordered)

1. **Update everything first**: Ollama binary AND re-pull the model tag (old GGUFs embed
   stale chat templates — updating the binary alone is not enough). gemma4 tags were
   re-quantized ~Oct 2026 with Google template fixes.
2. **Keep official sampling**: `temperature=1.0, top_p=0.95, top_k=64` (already in model
   params). Lowering temperature does NOT help (tested, no change).
3. **`num_predict` high** (thinking eats thousands of tokens before the answer/tool call).
4. **`stream:false`** for tool-call turns.
5. **Schema-in-prompt fallback**: describe tools + JSON schema in the system prompt and
   parse the model's JSON `content` yourself — bypasses the broken native tool parser
   entirely. Most reliable workaround for agentic file persistence.
6. **Agent-loop healing** (patchpal commit 9a39b93 pattern, refs ollama#15428):
   bounded auto-retry (default 2) of empty responses, drop the empty assistant message
   before retrying, reset budget after a good turn. Failure is probabilistic; a re-prompt
   usually recovers.
7. **Strip thinking from history** (Gemma 4 best practice: historical turns must contain
   only the final response, never thought blocks).
8. **Moderate `num_ctx`** (~16k): 32768 made tool-calling *worse* in tests.
9. **`think:false` is unreliable**: breaks `format`/structured output on gemma4
   (ollama#15260) and scored 0/3 in one tool-calling test. Don't rely on it.
10. **Alternatives if gemma4:12b stays flaky**: llama.cpp/LM Studio serving with fixed
    templates; gpt-oss:20b or Qwen3.5:27B dense (both reported stable where gemma4 MoE
    failed); gemma4:31b dense handled long prompts correctly where 26b MoE failed.

## Key references

- ollama/ollama#15428 — empty response/stops early, resolved in 0.21.x; contains the
  schema-in-prompt workaround and patchpal auto-retry commit
- ollama/ollama#15241, #15315, #15260, #15288 — parser crashes, think:false breaks format,
  /v1 content moved to reasoning field
- HF discuss "Gemma 4 bug fixes and Research Request" (t/176979) — full multi-layer
  diagnosis, workaround decision tree, regression test list
- Unsloth: re-quantized GGUFs with template fixes; tool-healing utilities (PR #5583),
  re-prompt fix (PR #4783)
- vLLM Gemma4ToolParser docs — confirms native non-JSON tool syntax
- Google Gemma 4 function-calling docs — function calling is an app-level loop, not magic
