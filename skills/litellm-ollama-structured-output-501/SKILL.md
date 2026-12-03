---
name: litellm_ollama_structured_output_501
description: 'Why LiteLLM→Ollama tool-calling fails with 501 "structured output is unavailable" (LiteLLM''s JSON-mode tool fallback sets Ollama `format`, which grammar-less runners like MLX reject) and how to fix it'
tags:
- litellm
- ollama
- structured-output
- json-mode
- tool-calling
- mlx
- xgrammar
- 501
created_at: '2026-11-12T09:10:59.662407036+01:00'
---

# LiteLLM → Ollama: 501 "structured output is unavailable"

## Symptom
A client (e.g. sven-rs with `backend: openai`) talking to a LiteLLM proxy that routes to Ollama gets:

```
501 Not Implemented — litellm.APIError: OllamaException - {"error":"structured output is unavailable"}
LiteLLM: model group '<model>' failed with the error above. No fallback was attempted.
```

while the same model works fine used directly against Ollama (`ollama run`, or `/api/chat` with `tools`). ("No fallback was attempted" is just the proxy's standard no-fallbacks-configured message.)

## Mechanism
- The inner `{"error":"structured output is unavailable"}` is **Ollama's own** runner-level error (HTTP 501), returned when a request carries `format` (JSON mode / JSON schema = grammar-constrained decoding) but the runner serving the model has no grammar support.
- Tool-based clients (sven-rs) only send `tools` — never `format`/`response_format`. Native tool calling on Ollama needs **no** grammar: tools are rendered into the prompt via the chat template and tool calls are parsed from the output.
- **LiteLLM synthesizes the structured-output request.** Confirmed from source (litellm/llms/ollama/) and issue #18922:
  - Current `main` `ollama_chat` passes `tools` natively (fix for BerriAI/litellm#18922, PR #18924, commit f76938a, merged Jan 13–14 2026) and sets `format` **only** when the client sends `response_format` (`json_object` → `"json"`, `json_schema` → the schema).
  - **Before that fix**, `ollama_chat` probed model capability via `get_model_info()` (network call to localhost:11434); when the probe failed (e.g. Ollama on a remote host) it fell back to "JSON-mode tool calling": inject tool definitions into the prompt, set `format: "json"`, parse `{"name","arguments"}` from the reply → 501 on grammar-less runners. Documented in LiteLLM's Ollama docs: "litellm defaults to json mode tool calls if native tool calling not supported".
  - The legacy `ollama/` prefix routes to `/api/generate`; in current versions its supported params don't include `tools` at all — with the proxy, tools either raise an unsupported-param error or are silently dropped under `drop_params: true`. Never use `ollama/` for tool calling.
- Runner side: the llama.cpp (GGUF) runner always supports `format` (GBNF/xgrammar). The **MLX runner** needs `libollama_xgrammar.dylib`; Homebrew builds ship without it (ollama/ollama#18597, Homebrew/homebrew-core#302645, fix PR homebrew-core#303240). On Apple Silicon the *default* model tags often resolve to MLX builds (e.g. `qwen3.5:9b` → mlx), so any `format` request 501s there. Ollama collaborator confirmed it's a Homebrew packaging issue, not an Ollama bug.

## Verify
1. `ollama ps` → check the RUNNER column for the model (mlx vs llama.cpp).
2. Reproduce without LiteLLM:
   `curl -s http://<ollama>:11434/api/chat -d '{"model":"<model>","messages":[{"role":"user","content":"hi"}],"format":"json","stream":false}'`
   → 501 "structured output is unavailable" confirms the runner gap.
3. Native tools probe (no `format`) works:
   `curl -s http://<ollama>:11434/api/chat -d '{...,"tools":[{"type":"function","function":{"name":"TimeTool","parameters":{"type":"object","properties":{}}}}]}'`
4. LiteLLM proxy with `--detailed_debug` shows the Ollama request body carrying `"format"`.

## Fix
- **LiteLLM config**: use `model: ollama_chat/<model>` (not `ollama/`) and set `model_info: supports_function_calling: true` → tools are passed natively, no `format` is set. Also upgrade LiteLLM to a release containing the #18924 fix (≥ Jan 2026): tools pass through natively for `ollama_chat`, no capability probe.
- **Ollama side**: if RUNNER is mlx, pull a GGUF tag (`…-q4_K_M` style) so the model runs on the llama.cpp runner; or fix the install (the official ollama.com build ships xgrammar; the Homebrew formula gap is tracked in homebrew-core issue #302645 / PR #303240).
- **Bypass LiteLLM for Ollama**: clients that speak Ollama natively (sven-rs `backend: "ollama"`) hit `/api/chat` directly — native tools, no `format`, works out of the box.

## References (verified 2026-11-12)
- BerriAI/litellm#18922 (qwen3 tool_calls dropped; root cause: broken `get_model_info()` capability probe → JSON/`format` fallback) + PR #18924 / commit f76938a ("pass tools directly without model capability check", merged Jan 13–14 2026)
- ollama/ollama#18597 (Homebrew MLX xgrammar missing → 501; log: `grammar.go:71 "Structured output is unavailable" error="xgrammar library not found at .../libollama_xgrammar.dylib"`), Homebrew/homebrew-core#302645 + PR #303240
- LiteLLM Ollama docs (docs.litellm.ai/docs/providers/ollama): "litellm defaults to json mode tool calls if native tool calling not supported"; recommends `ollama_chat` prefix + `supports_function_calling: true` registration
