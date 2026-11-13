---
name: sven_rs_multimodal_data
description: 'Multimodal support in sven-rs: implemented design (Attachment enum, @path mentions, per-backend wire formats for Ollama/OpenAI/vLLM, ToolOutput, MCP image/audio forwarding), the tool-attachment delivery fix (flush user message on OpenAI-compatible backends, records_assistant/M1 fix) and the strip-and-retry for text-only models.'
tags:
- multimodal
- images
- ollama
- openai
- vllm
- sven-rs
created_at: '2026-10-15T10:42:16.997502476+02:00'
---

# Multimodal Data Handling in sven-rs (images, video, sound)

**Status: implemented (2026-10-15), tool-attachment delivery fixed same day.** The analysis below was the plan; the
implementation followed it with these concrete decisions:

## What was built

- `src/sven/attachment.rs` — the `Attachment` enum (`Image`/`Audio`/`Video`
  `{data: base64, mime}`), `@path` mention parsing (whitespace-delimited
  token starting with `@`, supported extension, trailing punctuation
  trimmed, `user@example.com` not a mention), MIME by extension, 10 MB cap,
  hand-rolled RFC 4648 base64 (no new dependency), `expand()` (loads
  mentions behind `security::is_inside_cwd`, dedups, returns warnings) and
  `filter_supported()` (drops what the backend can't carry, one note per
  dropped modality).
- `src/sven/tools/load_attachment_tool.rs` — `LoadAttachmentTool` (added
  2026-10-15, after the user asked for a tool so media does not have to be
  `@`-mentioned in every prompt): the tool-call counterpart of an `@path`
  mention. Takes `path`, checks `is_inside_cwd`, loads via
  `Attachment::from_file`, returns `ToolOutput { text, attachments }` where
  text is only a confirmation ("attached image 'x.png' (image/png, 12.3
  KB)") — the bytes travel in the attachment, never in the text, so the
  agent's `MAX_TOOL_OUTPUT` truncation can never cut a base64 string.
  Hand-written `Tool` impl (like `McpTool`) because the `tool!` macro only
  wraps `Result<String>`; registered in `main.rs` after `GitDiffTool`.
  Tests: image/audio/video loading, unsupported extension, missing file,
  oversize, path confinement.
- `Backend::supports_attachment` / `apply_user_attachments` /
  `apply_tool_attachments` / `content_part` in `backend.rs` — the wire
  formats: Ollama message-level `images` array (works on user AND tool
  messages, confirmed in docs/api.md); OpenAI `image_url` data URIs +
  `input_audio` (raw base64 + `format: wav|mp3`, only these two mimes);
  vLLM `image_url`/`audio_url`/`video_url` data URIs.
- `Tool::execute` returns `Result<ToolOutput, …>` where `ToolOutput` is
  `{text, attachments}`. The `tool!` macro keeps tool bodies as
  `Result<String, …>` and wraps via `From<String>` — existing tools needed
  no body changes except `CompileTool` (match arms now return the Result
  directly) and `SearchSkillsTool` (early return became an if/else).
  Truncation (`MAX_TOOL_OUTPUT`) applies to text only.
- MCP `tools/call` results: image/audio content items become attachments
  (base64 + mimeType are already in the protocol); items without data
  become placeholders; `structuredContent` fallback unchanged.
- `Agent::run` expands mentions itself (both REPL and
  `--end-of-prompt` mode get them), appends warnings as bracketed notes
  to the prompt, and `process_tool_call` backend-filters tool
  attachments with a note per dropped modality.
- `ChatHistory` stores the `Backend` and serializes attachments into each
  message at push time — stored `Value`s are sent verbatim every round,
  no re-encoding.

## Tool-attachment delivery (fixed 2026-10-15, after a real "model can't read the image" report)

The original design replaced tool attachments on OpenAI/vLLM with a text
note "[the tool also returned 1 attachment(s): image — not visible in this
tool result]" — so a multimodal model behind those backends *truthfully*
reported it could not read the image: it never received it. Verified live
on Ollama (gemma4:12b, vision): an image on a tool message reaches the
model fine when the round is well-formed; the shape the M1 regression
produced (tool message without its assistant `tool_calls` echo) fails with
400 "Failed to tokenize prompt" — an orphaned tool message *without*
images still answers 200, so the 400 is specific to media on the orphaned
message.

The fix, in `agent.rs` + `chat_history.rs` + `backend.rs`:

- `records_assistant(message)` — the assistant echo is recorded when
  `!tool_calls.is_empty() || !content.is_empty()` (the round-7 review's M1
  fix). A tool-call round normally has empty content; without the echo,
  OpenAI-compatible servers 400 ("messages with role 'tool' must be a
  response to a preceding message with 'tool_calls'") and Ollama renders
  an untokenizable prompt. A pure-thinking final answer (empty content,
  no calls) is still not recorded — pre-existing cosmetic gap, kept.
- `ChatHistory::pending_tool_attachments` — on OpenAI/vLLM, `tool()`
  buffers the attachments instead of writing a note; `user()` and
  `clear()` drop the buffer with the round.
- `ChatHistory::flush_tool_attachments()` — called by the agent after all
  tool results of a round are recorded; delivers the buffered media as
  ONE user message ("[the tool result(s) above included the following
  attachment(s) — use them as if they were part of the tool output]")
  built with `apply_user_attachments` (the one role every
  OpenAI-compatible server accepts image/audio parts on). Flushing after
  the round keeps the tool results contiguous and the `tool_calls` →
  `tool` adjacency intact. No-op on Ollama (media rides on the tool
  message itself).
- `apply_tool_attachments` on OpenAI/vLLM is now a no-op (the message is
  left untouched); the old note-writing code is gone.

## Wire formats (verified against Ollama docs/api.md, OpenAI, vLLM docs)

| Modality | Ollama `/api/chat` | OpenAI `/v1/chat/completions` | vLLM |
|---|---|---|---|
| Image | `message.images: ["<b64>", …]` (any role) | `{"type":"image_url","image_url":{"url":"data:<mime>;base64,…"}}` | same as OpenAI |
| Audio | not supported | `{"type":"input_audio","input_audio":{"data":"<b64>","format":"wav"\|"mp3"}}` | `{"type":"audio_url","audio_url":{"url":"data:<mime>;base64,…"}}` |
| Video | not supported | not supported | `{"type":"video_url","video_url":{"url":"data:<mime>;base64,…"}}` |

Note: OpenAI's *Responses* API supports image contents in tool call
outputs (`call_id`), but sven speaks Chat Completions (`tool_call_id`),
where the tool role takes text-only content — hence the flush user
message. vLLM's chat-completions tool messages likewise have no binary
parts.

## Ollama audio/video status (re-verified 2026-10-16)

- The local Ollama API (`/api/chat`, `/api/generate`, and the
  `/v1` OpenAI-compat subset) still has **no audio or video fields** —
  only `images` (base64). Confirmed in docs.ollama.com/api/* and
  github docs/api.md.
- ollama.com/library/gemma4 shows an **"audio" capability tag** (plus
  "cloud"), and Gemma 4 is natively audio+video capable as a model — but
  every local gemma4 tag lists input as "Text, Image" only. The audio
  path is at best a cloud-API (ollama.com/api) feature with an
  undocumented wire format; do not assume it works locally.
- Open GitHub feature requests (#11243 multi-modal, audio-input request
  for Qwen2-Audio-style models) confirm audio/video input is not in the
  local API yet. Ollama's "new engine for multimodal models" blog lists
  speech/image+video generation as future direction.
- Practical fallbacks: audio → transcribe (whisper.cpp) and send text;
  video → extract keyframes with ffmpeg and send as multiple images.

## Text-only models: strip-and-retry (added 2026-10-15, after a real 400)

The support matrix describes the *protocol*; whether the **model** accepts
a modality only the server knows. A text-only model (DeepSeek-V41-Flash
was the real-world case) behind any backend rejects the **whole request**:
litellm in front of vLLM answers
`400 {"error":"this model does not support image input (ref: …)"}`.
Without handling, the run dies.

The fix, in `agent.rs` + `chat_history.rs` + `backend.rs`:

- `is_unsupported_modality_error(body)` — shape match, not exact string:
  body contains "does not support" AND one of image/audio/video/multimodal
  (covers litellm's "image input" and Ollama's "does not support images").
- On such a 400: `ChatHistory::strip_attachments()` removes media from all
  stored messages (`Backend::strip_message_attachments` per message:
  Ollama drops the `images` key; OpenAI-compatible collapses the content
  parts back to the joined text parts), appends a note
  `[image attachment(s) removed: this model does not support image input]`
  so the model knows the file was mentioned but never delivered, and
  returns whether anything was stripped.
- The agent retries once (`continue` in the round loop) only when something
  was stripped — a persistent error fails the run instead of looping.
  Result: the model answers "I can't see the image" instead of the run
  dying with the 400.

## Caveats that still apply

- Base64 inflates payloads 33%; history is re-sent every round — the 10 MB
  per-file cap bounds this, but many attachments still add up.
- Vision/audio tokens count against `num_ctx`/context.
- Video on Ollama: not implemented (frame extraction via ffmpeg was the
  suggested fallback — still open).
- OpenAI `input_audio` accepts only wav/mp3; other audio mimes are
  filtered with a note.
- The flush user message means the media sits in `tool_history`, which is
  dropped when the next user message arrives — follow-up questions in the
  same session see it, a new prompt does not (same lifetime as the tool
  round itself).

## Tests added

`attachment.rs` (base64 vectors incl. PNG magic, mime table, mention
parsing, file loading, oversize rejection, expand warnings per backend),
`load_attachment_tool.rs` (per-modality loading, error cases, confinement),
`backend.rs` (support matrix, user/tool wire formats per backend),
`chat_history.rs` (per-backend serialization, tool-note on OpenAI,
strip_attachments per backend + idempotence), `mcp/mod.rs` (attachments
forwarded, data-less items placeholdered), `agent.rs`
(`is_unsupported_modality_error` shape matching incl. negative cases,
`records_assistant` covering tool rounds and thinking answers).
