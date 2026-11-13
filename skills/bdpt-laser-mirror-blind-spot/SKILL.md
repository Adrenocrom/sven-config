---
name: bdpt_laser_mirror_blind_spot
description: 'Why a BDPT path tracer renders neither the mirror-bounced laser dot (grazing G=0, delta-BSDF invalidation, cone-gated aperture, ~1e-5 eye-subpath hit probability) nor the beam in flight (a vacuum renders nothing in mid-air), and the analytic fix: trace the delta cone at scene-build time and register the landing patch as a small quad emitter (decal) plus thin quad lights along each leg (ribbons).'
tags:
- bdpt
- path-tracing
- laser
- mirror
- rendering
- delta-cone
- beam-display
created_at: '2026-11-04T09:02:01.774879414+01:00'
---

---
name: bdpt_laser_mirror_blind_spot
description: 'Why a BDPT path tracer renders neither the mirror-bounced laser dot (grazing G=0, delta-BSDF invalidation, cone-gated aperture, ~1e-5 eye-subpath hit probability) nor the beam in flight (a vacuum renders nothing in mid-air), and the analytic fix: trace the delta cone at scene-build time and register the landing patch as a small quad emitter (decal).'
tags:
- bdpt
- path-tracing
- laser
- mirror
- rendering
- delta-cone
- beam-display
created_at: '2026-11-04T09:02:01.774879414+01:00'
---

# The BDPT blind spot: tiny-emitter beams through specular chains

## STATUS (2026-11-04): IMPLEMENTED (decal + tracer), ribbons deliberately dropped

The fix is now in the pathtracer-rs build:

- `SceneData::trace_laser_beam` (src/scene.rs): follows the aperture's
  axis ray across every delta surface (mirror reflects, glass refracts
  with Fresnel power bookkeeping) until it reaches a diffuse wall.
  Returns `BeamTrace { legs, spot: Option<BeamSpot> }`.
- `build_scene` (src/main.rs): traces the beam at build time, registers
  the landing patch as a small quad emitter ("decal") with
  `Le_decal = albedo_wall/π · P_beam / A_decal`, where
  `P_beam = Le · A_aperture · Ω_cone · throughput` and
  `Ω_cone = 2π(1 − cos θ)` (the same measure the BDPT light sampler
  integrates over). The decal covers the whole footprint (aperture
  radius + path length × tan θ, ×1.5 margin) so the laser's own light
  subpaths die on it (pure emitters do not scatter) instead of
  double-transporting the beam's power.
- The scene layout: laser on the ceiling pointing straight down at a
  mirror tile on the floor tilted 30°, which bounces the beam up onto
  the front wall — the only wall fully in frame from the default
  camera. **A flat wall-mounted mirror cannot do this**: it flips the
  beam's z-travel, so the beam can never land back on the wall it is
  mounted on. The floor tilt is what reverses the vertical travel.
- `laser_beam_reflects_onto_a_visible_spot` (src/main.rs tests): the
  regression guard — traces the beam, asserts exactly two legs
  (aperture → mirror → spot), the spot on the decal at the front wall,
  housing/mirror-hit/spot in frame, the decal covering the spot, and
  the decal's emission matching the analytic formula.
- `regenerate_screenshot`: probes the green channel at the traced
  landing point vs a wall disc 0.4 to the +x. Measured: 98.8 vs 0.66
  (150×). Hand-computed expected mean ≈ 98.5 — the transport is
  quantitatively exact.
- **Ribbons (the beam in flight) were deliberately dropped**: the user
  required physical correctness — in clean air a laser beam is
  invisible from the side; only the spot on the wall is real. The
  ribbon design below is kept for reference only.

## The failure (why the fix exists)

A laser (a ~1 cm aperture emitting a narrow cone) pointed at a mirror,
with the reflected dot landing on a nearby diffuse surface, renders
**no dot** — even though the geometry is perfect and the beam trace
hits the surface. Two independent causes:

### 1. Layout: the traced landing point can be invisible

Never guess where the beam lands ("where the axis crosses the floor" is
wrong by construction — the beam bounces first). **Trace it** through
the real scene at build/test time. Then assert: landing surface is
diffuse, in frame from the camera, and the camera→landing segment is
unoccluded.

**Watch the axis comment drift**: the demo's laser comment once
described a downward beam while the code passed a horizontal axis —
the comment was the intent, the code was the bug. The trace-based
regression test catches this class of failure in one run — always
trace, never trust the comment.

### 2. Estimator: BDPT cannot sample the path at all

The transport path is aperture → mirror → floor-point → camera. Check
every strategy:

- **Connections from the eye vertex (the floor point)**:
  - to the light vertex on the floor near it → the segment lies *in
    the floor plane* → grazing → G = 0 exactly. Dead.
  - to the mirror vertex → mirror is a delta BSDF → eval = 0,
    connections through delta vertices are invalid. Dead.
  - to the aperture → the segment points *away* from the emission
    cone → `in_beam` false. Dead.
- **Eye subpath threading the mirror onto the aperture**: the mirror
  bounce is deterministic; hitting the 1 cm aperture disc requires the
  prior diffuse sample to land in a ~10⁻⁵ solid angle. Effectively
  never sampled — and the rare hit is then winsorized away by temporal
  outlier rejection anyway.

This is the classic reason photon mapping / VCM / manifold exploration
exist. A pure BDPT with delta mirrors and a tiny emitter is
structurally blind to the dot.

## The fix: analytic beam transport at scene-build time ("beam decal")

The beam is a *deterministic delta cone* — its landing point is known
exactly at build time. Register the landing patch as a small quad
emitter carrying the radiance the surface would actually reflect:

```
P_beam   = Le * A_aperture * Ω_cone * specular_throughput
decal_Le = surface_albedo / π * P_beam / A_decal
```

Details that matter:

- **Cover the whole footprint**: decal half-width must exceed
  aperture_radius + path_length * tan(half_angle). The laser's own
  light subpaths then land *inside* the decal and die on the emitter
  (pure emitters don't scatter), which prevents double-transporting the
  beam's power. The dot renders slightly larger and dimmer than the
  physical footprint — the price of covering.
- **Offset the decal ~2 mm off the surface** so rays hit the decal,
  not the surface beneath.
- **Assert the backing surface is diffuse at build time** (before
  adding the decal — after adding it, the traced beam hits the decal
  itself, which is the proof the decal covers the footprint).
- The decal is a display device, not a light source: it adds exactly
  the power the beam deposits, so the room's lighting is unchanged.
- Works on both backends for free: a quad light is ordinary emitter
  machinery (the ceiling panel already exercises it).
- **Re-aim the beam first**: with the old horizontal axis the landing
  point was a divider's hidden back face — no decal can make that
  visible. Aim the beam so the traced landing point is a
  camera-visible diffuse surface.

## The beam in flight: "ribbons" (DROPPED — kept for reference)

The dot alone reads as "the laser does not bounce" when the beam in
flight is invisible too — but that is *correct physics* for clean air
(no surface to hit, no medium to scatter). If a display beam is ever
wanted (e.g. a foggy-room scene), the delta-cone trick covers it:
register each traced leg as a thin quad light along the segment, with
one-sided normals pointing at the vantage point and a display-only
emission constant. Not implemented — the user required physical
correctness.

## Probe the render, not just the geometry

Acceptance test: render FHD, project the *traced* landing point to
pixels, mean a disc there vs a reference disc on the same surface
0.4 to the side. Measure the channel matching the laser's color
(a green laser is invisible in a red-channel probe). Assert ratio > 2
(measured: 150×).

## Where the fix lives (pathtracer-rs)

- `SceneData::trace_laser_beam` + `BeamTrace`/`BeamSpot` (src/scene.rs).
- `build_scene` (src/main.rs): the decal registration block.
- `laser_beam_reflects_onto_a_visible_spot` + `regenerate_screenshot`
  (src/main.rs tests): the regression tests.
- The old glass-sphere tests (`caustic_geometry_is_in_frame`) were
  removed with the sphere; the stale
  `laser_housing_and_spot_are_in_frame` (axis×floor spot computation,
  divides by normal.y = 0 for a horizontal beam) was replaced by the
  trace-based test.
