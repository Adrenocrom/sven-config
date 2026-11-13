---
name: firefly_clamp_rare_event_caustics
description: Why a per-sample firefly clamp at the tone-map white point destroys rare-event caustic estimators (sample magnitude ~Le, not ~pixel mean), and why the clamp must stay loose (emitter-based) with the mean-aware temporal rejection doing fine-grained removal; plus the off-axis-light caustic-location gotcha in pathtracer-rs
tags:
- path-tracing
- fireflies
- caustics
- monte-carlo
- rendering
- pathtracer-rs
created_at: '2026-11-03T11:12:12.194272921+01:00'
---

# Firefly clamps destroy rare-event caustic estimators

## The bug (found 2026-11-03 in pathtracer-rs)

The firefly clamp was defined as `min(2 * TONE_MAP_WHITE_POINT, 8 * max_emitter_luminance)`
= min(20, 8000) = **20** for the demo scene (emitter luminance 1000). The caustic
disappeared: the probe measured the caustic disc at ~1.6, *darker than the lit floor
around it* (~2.9), instead of ~85.

## Why: rare-event estimators

A caustic pixel's Monte-Carlo estimator is a **rare-event** one: ~8% of samples carry
~Le (the emitter radiance, ~1000) each, and the rest are ~0. The pixel's *mean* is ~85,
but the *sample magnitude* is ~Le. Clamping samples at 20 caps the rare-event samples
far below the pixel's true mean: 0.08 × 20 ≈ 1.6 — exactly the measured value.

The "2W is visually free" rationale (everything ≥ W displays as pure white after
extended Reinhard) is only true when *most* samples succeed (direct emitter hits). For
rare-event paths it is catastrophically wrong: the clamp is applied per-sample, but the
*mean* of many clamped samples is what displays.

## The fix

Per-sample, a legitimate rare caustic sample is **indistinguishable** from a firefly —
both are huge relative to the pixel mean. The only distinguisher is **temporal
persistence** (many bright batches vs one), which is what the mean-aware temporal
outlier rejection (winsorize batch at μ + kσ over an EMA second-moment window)
measures. Therefore:

- **Per-sample clamp = loose, physical bound only**: `8 × max_emitter_luminance`
  (BSDF weights ≤ 1, MIS weights ≤ 1, RR 1/q compensation restores throughput, so a
  sample far above the brightest emitter is a numerical outlier). Measured: the demo
  caustic's samples peak at ~1.1× Le, so 8× headroom passes them untouched.
- **No display/tone-map term** in the per-sample clamp. `firefly_clamp_bound(0) = 0`
  (disabled) when the scene has no lights.
- The tight, statistical removal lives in the accumulation layer
  (`accumulate` in renderer.rs / the `.w`-channel block in shaders/bdpt.wgsl).

After the fix the probe measured caustic 18.2 vs reference 2.5 (ratio 7.2, needs > 1.5).

## Related gotcha: caustic location with off-axis lights

A ball lens focuses **on its axis**: the caustic lands where the light→sphere axis
crosses the floor, `glass.center + axis * (-glass.center.y / axis.y)`. When the demo
light moved from directly overhead to a ceiling panel ~15° off-axis, "directly below
the sphere" became the *umbra* — the probe there measured the shadow (ratio 0.13).
Any test probing the caustic must target the axis crossing, not the point below the
sphere. The two coincide only for an overhead light.

## Debugging technique

The test harness hides stdout (see skill rust_test_stdout_tracing). To locate the
caustic empirically, dump a floor-brightness scan (x, z, HDR value grid) from inside
the test to `target/floor_scan.txt` and read it after the run — the bright spot inside
the sphere's shadow region pinpoints the caustic and its actual magnitude.
