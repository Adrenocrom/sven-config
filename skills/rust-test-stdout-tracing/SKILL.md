---
name: rust_test_stdout_tracing
description: 'How to find failing Rust tests when TestTool shows only stderr (test results go to stdout): file-based tracing, cfg(any()) bisection, and serde_json Display gotchas'
tags:
- rust
- cargo-test
- debugging
- stdout
- tracing
- serde-json
- bisect
created_at: '2026-10-15T13:20:11.270273259+02:00'
---

# Finding failing Rust tests when the harness hides stdout

## The problem

The `TestTool` (cargo test) only surfaces **stderr**. Rust's libtest prints test results
(`test foo ... FAILED`, assertion messages, backtraces) to **stdout**, so a failing test
produces only `error: test failed, to rerun pass --bin …` with no clue which test or why.
Compile errors and warnings (stderr) show up fine.

## The workaround: file-based tracing

Instrument the suspect tests to append progress lines to a file, then read the file
after the run. The last line written before the run ends marks the failing assertion.

```rust
fn trace(msg: &str) {
    use std::io::Write;
    let mut f = std::fs::OpenOptions::new()
        .create(true)
        .append(true)
        // absolute path: other tests may change the process cwd
        .open(concat!(env!("CARGO_MANIFEST_DIR"), "/target/test-trace.log"))
        .unwrap();
    writeln!(f, "{}", msg).unwrap();
}
```

Clear the file between runs (`ReplaceFileTool` with empty content works).

## Gotchas learned the hard way

- **Use an absolute path** for the trace file (`CARGO_MANIFEST_DIR`). Tests run in
  parallel and some change the process-global cwd (`std::env::set_current_dir`), which
  breaks relative paths mid-run — the trace itself then lies about where execution
  stopped.
- **Bisect with `#[cfg(any())]`** instead of `#[cfg(test)]` on `mod tests` to disable
  test modules wholesale; re-enable in halves to isolate the failing module. Remember
  to restore every module afterwards (grep for `cfg(any())` before finishing).
- **`format!("{}", serde_json::Value)` serializes as JSON** — a string Value prints
  with surrounding quotes and escapes (`"image"`, not `image`). Use
  `.as_str().unwrap_or("unknown")` when interpolating into human-readable text.
  This caused a real bug in sven-rs `content_parts`: the placeholder for a binary
  MCP content item without data printed `["image" content without data]`.
- **Base64 padding**: 8 bytes → 12 chars including one `=` (`iVBORw0KGgo=` for the PNG
  magic). Unpadded forms only appear mid-stream. RFC 4648 with padding is what chat
  APIs expect.
- **`history.get().last()`** on a method returning an owned `Vec` is E0716 (temporary
  dropped while borrowed) — bind the Vec to a `let` first.

## sven-rs specifics

- The test suite had never been executed before (CompileTool was build-only for
  5+ review rounds), so latent failures accumulated: wrong base64 expectation,
  JSON-quoted placeholder text, E0716 borrow errors in new tests.
- `security.rs`'s confinement test calls `set_current_dir` — process-global state
  that can race with cwd-dependent tests (attachment tests write to relative
  `target/…` paths). It is currently sequential-safe but fragile by design.
