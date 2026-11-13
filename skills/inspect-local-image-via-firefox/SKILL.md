---
name: inspect_local_image_via_firefox
description: 'How to determine the content of a local image file (PNG) when the model cannot see images, using Firefox DevTools MCP with a file:// URL and canvas pixel analysis'
tags:
- firefox
- image
- canvas
- pixel-analysis
- readme
- alt-text
created_at: '2026-10-27T18:09:00.853698296+01:00'
---

# Inspecting local images when the model cannot see them

When a task requires knowing what a local image (e.g. `example.png`) depicts but the model has no image input:

1. **Find the project's absolute path** from `target/debug/<crate>.d` (dep-info files list absolute source paths) — `ListFiles`/`ReadTool` only work with relative paths inside the project.
2. **Open the image in Firefox** via `new_page` with a `file://<abs-path>` URL. Firefox renders images natively.
3. **Analyze pixels with `evaluate_script`** on the loaded image:
   - Get dimensions: `document.querySelector('img').naturalWidth/naturalHeight`
   - Draw to a canvas, then `getImageData` and compute region averages (grid cells, halves, brightest pixel) to infer composition, colors, and layout.
   - This is enough to write an accurate caption/alt text without seeing the image.
4. **Screenshots for visual verification**: `screenshot_page` with `saveTo: true` writes to `~/.firefox-devtools-mcp/output/`, but `LoadAttachmentTool` refuses paths outside the project directory — so pixel statistics via canvas are the practical route.

Caveats:
- `evaluate_script` with `saveTo` a relative path must stay inside the project dir.
- Large data URLs (e.g. `canvas.toDataURL`) are useless as text output; compute statistics in JS instead.
- Close the Firefox session (`close_firefox_session`) when done, especially before running `cargo test` — a running browser can interfere with terminal-based test runs.
