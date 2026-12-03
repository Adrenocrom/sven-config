---
name: nca_play_visualizer
description: 'viz/index.html single-file JS visualizer for nca play ASCII traces: format contract, cargo command to generate input, http.server auto-fetch loop, NcaViz console hooks'
tags:
- nca
- visualizer
- html
- javascript
- canvas
- snake
- play-output
created_at: '2026-11-30T11:37:28.611453869+01:00'
---

# nca `play` visualizer (viz/index.html)

Single-file, zero-dependency HTML+JS viewer for `nca play` ASCII traces. Lives at `viz/index.html` + `viz/README.md` (do not touch anything else in the repo when editing it).

## Input contract (stdout of `nca play`)
Per step: `t=<int> action=<0..3> reward=<+|-d.dd>` meta line (reward may be absent), then H lines of frame glyphs `@ o t x # .` (head>food>wall>tail>body.priority), then H lines of arrow glyphs `^ v < >` (per-cell argmax of action channels 12..15). Final line: `steps=<int> return=<+|-d.ddd> died=<true|false>`. Source: `src/cli.rs` (`play` fn) and `src/render.rs`.

## Generate fresh input
```sh
cargo run --release -- play --rule target/rule_es.bin --seed 1 --steps 40 --h 9 --w 9 > viz/play_output.txt
```

## View
- `python3 -m http.server 8000 --directory viz` then open http://localhost:8000/ → auto-fetches `play_output.txt`. Fast loop: regenerate txt, hit reload.
- Or open `viz/index.html` as file:// → paste output / drag-drop .txt / "use demo data" (embedded 30-step 9×9 episode, returns −0.74, dies on south wall).

## Debug hooks
Browser console: `NcaViz.parse(text)`, `NcaViz.load(text)`, `NcaViz.state`. Keyboard: Space play/pause, ←/→ step. Parser infers H×W from first frame block, skips malformed steps with warnings, pads truncated last frames.
