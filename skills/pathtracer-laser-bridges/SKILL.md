---
name: pathtracer_laser_bridges
description: 'Multi-bounce laser specular bridge ladders in pathtracer-rs: one rung per mirror (the unfolding construction), on-demand derivation for scene movement, the grazing-rung pdf-0 guard, and the Renderer::update_scene pipeline'
tags:
- pathtracer
- laser
- specular-bridge
- bdpt
- unfolding
- scene-movement
- wgpu
- ladder
created_at: '2026-11-05T11:20:28.853306530+01:00'
---

# Laser specular bridges in pathtracer-rs

## The problem
A laser beam is a narrow cone (half-angle ~0.01 rad) that bounces off mirrors. The path
`camera → diffuse wall → mirror₁ → … → mirrorₙ → aperture` is a delta-cone path: no BDPT
connection can sample it (mirrors are delta endpoints) and no light subpath can reach the
aperture (a ~1 cm disc behind the first mirror). Without help the spot is invisible.

## The solution: the specular bridge ladder (unfolding construction)
Each laser carries a **ladder**: one rung per mirror its beam crosses, in beam order. Rung j
is the aperture's **mirror image through the first j mirrors** — a disc. A ray from a
diffuse vertex aimed at rung j's image disc crosses those j mirror planes and reflects onto
the aperture. The BDPT eye walk draws a direction toward one of the qualifying rungs with
probability `BRIDGE_PROB` (0.25) at diffuse vertices (`sample_diffuse_mixture` in
src/bdpt.rs / shaders/bdpt.wgsl); the direct-hit strategy then credits the aperture's
emission, cone-gated.

**Why a ladder, not one bridge:** a diffuse point beside the beam's (j+1)-th leg sees the
aperture through exactly the first j mirrors — rung j's territory. The whole-chain rung
alone lights only the last leg; the middle legs (and their glow) are structurally
unreachable without the intermediate rungs. The rungs are free byproducts: the unfolding
loop reflects the image across each mirror plane as it goes, and every intermediate image
is a valid bridge for the corresponding prefix.

Key derivation (`SceneData::bridges_of_light` in src/scene.rs):
1. Trace the beam's axis ray through the **fully-built** scene (mirrors reflect, glass refracts).
2. Unfold: reflect the current image across each mirror plane **in beam order**
   (`image = image - normal * (2·(image-hit)·normal)`), pushing a rung after each mirror.
3. Empty ladder when the beam never hits a mirror (aperture directly visible), or when glass
   is in the chain (a refracted ray's bend depends on the crossing point — no single image
   disc describes the far side; the rungs before the glass remain valid and are kept).

## Critical design decisions (do not regress)
- **Derived on demand, never stored.** The ladder is *not* a field on `LightData`. It is
  computed by `SceneData::bridges()` from the current geometry. This gives (a)
  registration-order independence — the laser may be added before, after or interleaved
  with the mirrors — and (b) movement readiness: a scene that changes between frames
  simply re-derives every rung.
- **`Renderer::update_scene(&SceneData)`** is the movement hook: CPU rebuilds the BVH +
  lights + bridges; GPU (`GpuRenderer::update_scene`) re-uploads prims/BVH/lights buffers and
  rebuilds the bind group. Both reset the accumulation.
- **GPU light records carry the ladder** (`bridge_rungs: array<vec4<f32>, 8>` in `GpuLight` —
  xyz = image center, w = radius; `n_bridges` = 0 marks none). Pack rungs as **vec4**, not
  center+radius arrays: WGSL aligns `array<vec3<f32>, 8>` to a 16-byte stride while Rust's
  `[[f32;3]; 8]` is 12-byte — the layouts would diverge. And pad the struct's tail with
  **three scalar f32s**, not a vec3 (WGSL aligns vec3 to 16 bytes, pushing the struct to
  272 bytes while Rust stays at 256 — the bind group validation fails at dispatch).
- `MAX_BEAM_BOUNCES = 8` bounds the trace (mirror loops must not spin forever) and is the
  ladder capacity in the GPU light record.

## The grazing-rung division-by-zero (found by the ladder, fixed)
A rung's image disc can lie nearly **in** the surface plane (a beam hugging a surface
produces an image barely above it), so the bridge cone (half-angle asin(r/dist)) can be
wider than the axis elevation — a uniform draw inside it can land **below the horizon**.
`mixture_pdf` correctly returns 0 there (cos_o < 0), and the naive weight
`albedo·cos/(π·pdf)` divides by that zero → ±inf samples. The fix: pdf 0 ⇒ weight 0
(the BSDF is zero below the horizon; the draw is merely wasted, the estimator stays
unbiased). Guard **both** `sample_diffuse_mixture` (CPU + WGSL) — `PathView::event_weight`
already had the guard.

## Movement demo
`M` in the window frontend (src/window.rs) pivots the red laser on its table mount
(aim height 1.0 ± 0.2 on the back-wall mirror — the sweep must stay inside the mirror's
y-extent or the beam misses it), rebuilding the scene per frame via
`build_scene_with(aim_y)` + `renderer.update_scene()`. The spot, the glow beside every
leg, and the ladder follow live.

## Tests that pin the contract (src/scene.rs, src/main.rs, src/renderer.rs)
- `bridge_unfolds_across_the_whole_mirror_chain` — the last rung is the double reflection.
- `bridge_ladder_has_one_rung_per_mirror_in_beam_order` — one rung per mirror; rung j is
  the aperture unfolded across exactly the first j mirrors; each rung qualifies at a
  diffuse point beside its leg.
- `bridge_follows_a_moved_mirror` — moved mirror ⇒ moved rungs; the unfolding preserves
  path length (spot→image distance == total beam path length, ±0.01 for EPS offsets).
- `beam_without_mirrors_has_no_bridge` — empty ladder.
- `update_scene_moves_the_derived_bridge` — the renderer serves the *new* scene's ladder.
- `laser_aim_sweep_keeps_the_beam_valid` — across the whole animated range the beam still
  bounces, lands in frame, and the ladder is correct.
- `laser_beam_reflects_onto_a_visible_spot` — the demo scene's full showcase regression guard.
- `middle_leg_glow_is_carried_by_the_ladder` — the ladder's whole point, measured directly:
  a synthetic scene (white floor, black walls, beam hugging the floor between two 45°
  mirrors), the estimator at a floor point inside the cone footprint **with vs without**
  the ladder. Ratio ~60000×. The with/without comparison is the robust form — an ambient
  reference point is noisy and geometry-dependent.
- `temp_spot_probe_cpu` vs `target/spot_analytic.txt`: the CPU estimator's mean at the spot
  must match `albedo/π · Le · Rⁿ · cos · Ω_image` (Ω = π r²/d², cos from the trace's last leg).

## Gotchas
- The analytic spot formula needs the mirror albedo to the power of the bounce count and the
  arrival cosine **from the trace** (hard-coding 0.866 was only right for the old one-bounce
  30°-mirror geometry).
- A flat wall mirror moving *vertically* does not move the spot (the beam crosses the plane at
  a fixed point) and can miss the mirror at the sweep extremes — animate the **tilt** around
  the beam's crossing point, or pivot the laser, instead.
- The middle-leg glow is the **cone footprint** on the surface the beam grazes, arriving at
  a grazing angle — faint compared to any ambient. To *see* it in a demo, the beam must run
  close above a surface with a cone wide enough to reach it (footprint starts at
  height/tan(θ) past the mirror); a 0.01-rad cone 1 cm above a surface needs ~1 m of leg.
  To *test* it, kill the ambient (black walls) and compare with/without the ladder.
- A one-sided wall (quad) blocks camera rays from behind: a spot on the far face of a
  partition is invisible. Check which face the beam hits (the trace's spot normal) before
  promising visibility.
- `bridges()` builds the CPU BVH once and shares it across all lasers
  (`bridges_of_light_in`); the per-laser `bridges_of_light` rebuilds it.
- Demo tests pin the *current* showcase geometry; when the scene is reworked, re-derive the
  pinned values from the trace (`trace_laser_beam`) rather than hard-coding coordinates.
