---
name: snn_workspace_tooling_quirks
description: 'snn workspace quirks: relative-only file tool paths, tombstone-instead-of-delete, autobins re-verification + sibling-module bin layout, nightly format-string field-access rejection, live snake-serve contract'
tags:
- snn
- workspace
- rust
- cargo
- autobins
- tooling
- path-deps
created_at: '2026-12-01T11:52:21.341781494+01:00'
---

---
name: snn_workspace_tooling_quirks
description: 'snn workspace quirks: relative-only file tool paths, tombstone-instead-of-delete, autobins/autotests behaviour (re-verified), nightly rustflags + format-string field-access rejection, post-extraction layout incl. live snake-serve'
tags:
- snn
- workspace
- rust
- cargo
- autobins
- tooling
- path-deps
created_at: '2026-12-01T11:52:21.341781494+01:00'
---

# snn workspace — tooling constraints & facts (as of 2026-12-01)

## File tooling (no shell available)
- The ReadTool/ReplaceFileTool/SearchAndReplaceTool/ListFiles/GrepTool REQUIRE paths
  RELATIVE to the agent CWD (/home/david/work/snn). Absolute paths like
  `/home/david/work/snn/snn/Cargo.toml` fail with "path ... is outside the
  current directory". always use `snn/src/lib.rs` style paths.
- There is NO file-deletion primitive. `mcp__orga__list_agents`/`run_task`
  (orga-rs) is an alternative spawn path if the server is up. For a stale
  auto-discoverable source file: overwrite with a tombstone comment + empty
  `fn main(){}` (see snn/src/bin/snake.rs).
- Multi-file edits: when splitting a bin into sibling module files under
  src/bin/, REPLACE the entry file LAST (writing a partial `mod` list first
  makes cargo auto-discover the siblings as separate bin targets and fail
  weirdly on the manifest).

## Cargo quirks in this environment (RE-VERIFIED 2026-12-01, snake-serve session)

- **autobins = false is REQUIRED for bin targets with sibling module files**
  (e.g. src/bin/serve.rs with `mod cli; mod http;`): otherwise cargo treats
  every src/bin/*.rs as its own bin target and compilation fails
  ("main function not found in crate `cli`").
- **Counter-evidence to an earlier recorded claim** (which said autobins=false
  silently skips unittests of declared bin targets): on the CURRENT toolchain
  the full suite ran 66/66 tests with `autobins = false` under [package] in
  snake/Cargo.toml, INCLUDING the 19 snake-serve `[[bin]]` unittests, the 22
  snakesim lib tests, the 4 auto-discovered snakesim tests/game.rs tests, and
  every snn target (demo bin 2, demo integration 3, tombstone snake.rs 0,
  doc-test 1). If bin unittests appear missing again, compare per-target test
  COUNTS against this list rather than trusting "0 failed".
- Nightly toolchain, rustflags in `.cargo/config.toml` inject
  `-Z crate-attr=feature(fmt_internals)` (thiserror 2.0.x via naga 30 needs
  it) plus `-A internal_features`, `-A unused_features`; `jobs = 1`
  (parallel rustc segfaults). Applies workspace-wide.
- **This nightly rejects field access in format strings**:
  `format!("{o.grid}")` errors with "invalid format string: field access
  isn't supported" — bind to a local first
  (`let grid = o.grid; format!("{grid}")`).
- **Impl-trait lifetime capture**: `fn f(list: &[&str]) -> impl Iterator` in
  test helpers errors "captures lifetime that does not appear in bounds" —
  return a concrete type (`std::vec::IntoIter<String>`) instead.
- `.ok()?` cannot convert Option->Result in a fn returning
  `Result<_, ()>` (E0277: "? can only be used on Results") — use
  `.ok_or(())?` / `.map_err(|_| ())?`.
- Test tool prints per-target blocks; GPU tests are "soft-skip" (pass w/o
  adapter by printing `skipping: no WebGPU adapter`) — with adapter present
  they do live runs (~1-3 s each). A GPU IS present in this environment.

## Live snake-serve HTTP server (replaced the stub, 2026-12-01)

- Layout: src/bin/serve.rs (entry, mod wiring) + serve_core.rs (snapshots,
  driver thread, engine assembly, main, tests) + cli.rs + http.rs + json.rs;
  snake/Cargo.toml: `autobins = false`.
- Endpoints (all responses `Access-Control-Allow-Origin: *`, `Connection:
  close`): GET / and /index.html (text/html), /style.css (text/css), /main.js
  (text/javascript, all charset=utf-8), /state.json (application/json,
  Cache-Control: no-store); POST /reset,/restart -> {"ok":true} sets an
  AtomicBool the driver consumes before its next move; OPTIONS -> 204 +
  Allow-Methods GET, POST, OPTIONS; else 404/405(+Allow)/400/503.
- /state.json exactly: {"tick","alive","done","cause","score","moves",
  "episode","grid","wrap","snake":[[x,y]...] head-first,"food":[x,y],
  "mode","actions":[4 floats],"spikes":[[neuron,step]...]}. cause ∈
  wall|self|timeout|null — **no starve (engine has no starvation death)**;
  wrap always false (borderless grid; --wrap rejected at CLI); rates/v never
  sent (no engine readback); actions = action-neuron spike counts normalized
  to winner, order Up,Down,Left,Right (= Action::ALL = UI DIR_NAMES).
- Driver: episodes forever, >= --interval-ms (default 100) between moves,
  3000 ms inter-episode pause (dying snapshot stays visible), episode seed
  = base_seed ^ EPISODE_SEED_SALT*episode (formula in SnakeGame::new),
  one-step-lagged R-STDP reward incl. post-death window in train mode
  (mirrors train.rs run_snake). train.rs save_weights_file/load_weights_into
  + ENCODER_SEED_SALT are now `pub` and re-exported from snakesim root for
  the bin (EPISODE_SEED_SALT likewise, from game).
- CLI: --help/-h exit 0 (usage printed), unknown args/values exit 2;
  flags --mode reflex|train (default reflex), --grid 8, --seed (clock-
  derived if absent, printed), --steps-per-move 20, --max-steps 300,
  --port 8123, --web-dir web (cwd fallback then repo-root relative),
  --interval-ms 100, --save-weights F (startup + per episode),
  --load-weights F; --wrap rejected with an explanation.
- Test suite now 66 total: snakesim lib 22, snake-serve bin 19, snakesim
  tests/game.rs 4, snn lib 15, snn-demo bin 2, snn integration 3, doc 1.
- web/main.js expectations matched (no UI changes needed): polls
  GET {base}/state.json or same-origin /state.json if the server field is
  emptied; POST {base}/reset after death countdown; checks actions before
  rates/v; raster parses [[neuron,tick],...]; cause timeout gets neutral
  overlay styling.

## Workspace structure (post snake-extraction)
- Virtual workspace members: `snn` (engine, lib "snn", bin "snn-demo") and
  `snake/` (package/lib "snakesim", bin "snake-serve" — now the live server).
- `web/`: dependency-free browser UI (index.html, style.css, main.js,
  README.md). Local mode = built-in JS engine; agent mode polls /state.json.
- snakesim deps: snn path dep + wgpu 30, bytemuck 1 (derive), pollster 0.4,
  rand 0.8. Action order everywhere: Up=0, Down=1, Left=2, Right=3.
- lib.rs re-exports: Action, DeathCause, EPISODE_SEED_SALT, MoveOutcome,
  Senses, SnakeGame, readout_action, set_encoder_rates,
  build_snake_connectome, run_snake, Init, Mode, NO_ADAPTER, SnakeOpts,
  load_weights_into, save_weights_file, ENCODER_SEED_SALT.
- README.md documents the whole repo (layout tree, snake-serve flags +
  endpoints + /state.json contract, 66-test paragraph); web/README.md gains
  a "what snake-serve actually sends" section. Keep both in sync.
