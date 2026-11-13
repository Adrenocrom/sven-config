---
name: bdpt_mis_diffuse_only
description: How BDPT multiple-importance-sampling weights simplify for diffuse-only scenes with cosine sampling (every edge pdf is G/π, weights reduce to per-edge ratios), plus light-subpath throughput, edge-indexing rules, and WGSL port gotchas (select arg order, both-branch evaluation, sphere light normal); from fixing pathtracer-rs
tags:
- rust
- bdpt
- path-tracing
- mis
- rendering
- monte-carlo
- graphics
- wgsl
created_at: '2026-10-27T17:13:09.299587392+01:00'
---

# BDPT MIS weights for diffuse-only scenes (pathtracer-rs)

## The simplification

In a renderer where **every surface is Lambertian diffuse** and **every direction is sampled cosine-weighted** (pdf = cosθ/π), the area-measure pdf of *every* path edge is `G/π` (G = geometry term), regardless of which subpath sampled it. This collapses the MIS weight computation dramatically:

- Strategy `s'` (s' eye vertices) samples all edges **except its connection edge** e_{s'+1}
- So `p[s'] = (1/nA) · P / (e_{s'+1}/π)` where `P = Π_all(e_m/π)` and `nA = n_lights·area`
- The eye strategy `p[k] = P`
- All strategies share the factor P → weights depend only on ratios `r[s'] = π/(nA·e_{s'+1})`, `r[k] = 1`

Power heuristic: `w[s] = r[s]² / Σ r[m]²`. Normalize by max(r) for float safety.

## Light subpath throughput trick

The light vertex y_0 has no BSDF. When stepping y_0 → y_1, the G(y_0,y_1) factor cancels between the numerator and the direction-sampling pdf, leaving a compensating factor of **π** in the throughput. Later steps multiply by the previous vertex's albedo:

```
ltp(y_0) = Le · nA
ltp(y_1) = ltp(y_0) · π
ltp(y_j) = ltp(y_{j-1}) · albedo(y_{j-1})   for j ≥ 2
```

Connection contribution: `alpha_eye · (albedo_x/π) · G_conn · (albedo_y/π) · alpha_light`, with `f(y_0) = 1` (no BSDF at the emitter).

## Edge indexing (easy to get wrong)

For a connection x_{i+1} ↔ y_j with k = i+j+2 vertices after the camera, edges e_2..e_k are:
- `e_m = eye[m-1].edge_g` for m = 2..=i+1 (eye edges)
- `e_{i+1} = G_conn` (the connection)
- `e_m = light_path[k-m+1].edge_g` for m = i+3..=k (light edges, reversed order)

Store `edge_g = G(prev, this)` on each vertex when building subpaths.

## WGSL port gotchas (fixed 2026-10-29, gpu_matches_cpu oracle)

The GPU port (shaders/bdpt.wgsl) had two value bugs + one latent OOB, all found by the GPU-vs-CPU mean-comparison oracle test (GPU red mean 28% too dark):

- **`select(f, t, cond)` returns `t` when cond is TRUE** — reads like a ternary but the *second* value is the true-branch. `select(ltp * PI, ltp * prev.albedo, light_len == 1u)` was exactly backwards vs the CPU `if light_len == 1 { ltp * PI } else { ltp * prev.albedo }`. Because emitters have zero albedo, this zeroed the throughput of every light vertex after y_0 → all connection strategies to y_1+ silently contributed nothing (image too dark, no NaN).
- **`select` evaluates BOTH branches** (no short-circuit): `select(0.0, g_term(eye[eye_len - 1u]...), eye_len > 0u)` reads `eye[0u - 1u]` = `eye[4294967295]` on the first step — OOB read whose garbage is discarded. Guard array indexing with a real `if`.
- **Sphere light normal**: CPU `AreaLight::sample` returns the *sampling direction* `(p - center)/r` as the sphere-light normal; the WGSL stub returned hardcoded `(0,1,0)`. Wrong normal breaks g_term cosines for connections to y_0, offsets the subpath origin wrongly, and samples the first bounce around the wrong axis (invalidating the G/π pdf assumption). Pass the sampled point into `light_normal(l, p)` and `normalize3(p - l.center)`.

When porting CPU→WGSL, grep every `select(` and check argument order against the source `if`; and never index arrays inside a `select` branch.

## Laser (cone emitter) gotchas (fixed 2026-11-03)

A laser aperture = emissive disc radiating only into a cone of half-angle θ around its normal. Four gates must agree between CPU and WGSL: the direct-hit gate, the connection gate, the light-subpath cone pdf (1/(2π(1−cosθ)) uniform in the cone, replacing cos/π), and the first-edge throughput factor (cos0·2π(1−cosθ), replacing π).

- **Connection-gate direction inversion (the beam-killer)**: in the connection strategy, `d_conn` points **eye → light** (x_{i+1} → y_0), but the emission direction is **light → eye**. The CPU gate tested `in_beam(normal, y0.p, x1.p)` (correct); the WGSL tested `dot(y0.normal, d_conn)` — inverted, so `dot(normal, up) = −1 < cosθ` zeroed **every** connection to the aperture on the GPU. The demo runs on the GPU → no beam, while all CPU tests passed. Fix: test `dot(y0.normal, d_conn * -1.0)`. Direction conventions in BDPT connection code are per-edge and easy to flip; the emission direction is always *away from* the light vertex.
- **`in_beam` disc test**: gating "the hit is on the aperture" with `(p - center).length() < 1e-3` (distance from the disc *center*) blacks out every off-center point of the disc — the aperture renders black except at its exact center. The correct test is "p lies on the disc": `|local·normal| < eps && |local|² ≤ r² + eps` (same as `contains`).
- **Spot occlusion**: a narrow-cone emitter paints a tiny floor disc; if any object sits between the camera and that disc, the beam is invisible. Pin the placement with a scene-layout test: project the spot into the frame AND cast a camera→spot ray asserting no hit before the spot. (The first placement painted floor *behind* the cube stack.)
- **Spot brightness physics**: the cone is so narrow that a floor point sees only a tiny central patch of the aperture inside the beam — spot irradiance ≈ L·π·tan²θ. With θ = 0.02 rad even L = 8000 gives a spot radiance ~2.6 against ~1.8 ambient floor: an invisible ~20% bump. A real laser's radiance is astronomically high; scale the emission (same chromaticity) until the spot clears the tone-map white point by a wide margin, and pin it with a screenshot probe (disc mean at the spot vs a nearby floor disc, ratio ≥ 2).
- **The ignored GPU oracle is the only test that catches CPU/WGSL divergence**: `gpu_matches_cpu` is `#[ignore]`d (needs a real GPU), so the inverted WGSL gate passed the whole default suite. On a machine with a GPU, run `cargo test -- --ignored gpu_matches_cpu` after any WGSL change — the CPU-side laser tests all passed while the GPU (the demo's actual backend) rendered no beam.
- **Coplanar base cap**: a laser housing whose base cap sits exactly in the ceiling plane ties with the ceiling quad at the same t; the winner depends on BVH ordering. Sink the base cap ~1 cm into the ceiling so the ceiling quad always shades the mount patch.

## Other gotchas found in this codebase

- **`is_visible` inversion**: `hit.t < dist - eps` as the *occluded* condition returns true when blocked — the correct test is `hit.t + 2·eps >= dist` means *visible*.
- **Cube normals**: checking only min-face distances gives wrong normals on top/+x/+z faces. Compare distance to all six face planes.
- **Sphere far root**: rejecting `(-b + sqrt_d)/(2a)` makes spheres invisible from inside; fall back to it when the near root is behind the origin.
- **Double tone mapping**: if `apply_filters` tone-maps in place and `to_string`/`save_as_png` tone-map again, gamma is applied twice. Filter on linear HDR values only.
- **`apply_filters(&mut buffer.clone())`** filters a temporary — the toggle silently does nothing.
- **Infinite planes as "lights"**: cannot be area-sampled; use finite `Quads` and mirror their params in an `AreaLight` enum (Sphere/Quad) so BDPT connects to real geometry.
- **One wasted light vertex**: connections need k = i+j+2 ≤ max_depth, so the last light vertex (j = max_depth-1) can never connect — build one fewer.
- **Back-face hits**: `hit.normal.dot(ray.direction) > 0` means the ray hit a one-sided surface from behind; break the subpath there.
- **BVH early-exit `min_t_intersect`**: must handle axis-parallel rays explicitly (d == 0.0 → check origin inside slab) or NaN from `0·∞` silently drops hits.
- **Half-buried light spheres**: a sphere light with center y < radius pokes through the floor; samples on the buried hemisphere contribute nothing on both backends (consistent, but wasteful and easy to misdiagnose as a backend mismatch).

## Test design lessons

- A bilateral filter *preserves* an outlier close in color to a bright neighbor (d² < σ_r²) — don't assert it smooths such spikes; test noise within flat regions and hard edges separately.
- Shadow tests: compare the *same point* with and without the occluder, not two different points (distance falloff confounds the comparison). Use a dark occluder so indirect bounce doesn't mask the shadow.
- Analytic check: a 1×1 quad light (Le=1) at height 3 above a floor point directly below gives direct ≈ 0.8·(1/9)·(1/π)·π ≈ 0.0205 — useful for validating scale.
- GPU-vs-CPU oracle: compare per-channel *means* over a small image (32×32, 64 frames), tolerance = max(15% relative, 0.02 absolute). Catches systematic porting errors (missing strategy, wrong epsilon, sign errors) while tolerating MC noise. Panic-hook-to-file because the test harness hides stdout.
- Visual-acceptance probes: for each showcase feature (caustic, laser spot), extend the screenshot test with a disc-mean comparison at the feature's world position vs a nearby reference disc, dumping the numbers to `target/*.txt` (the harness hides stdout). This turns "is it visible?" into a regression test — it caught both the occluded spot and the inverted WGSL gate.
