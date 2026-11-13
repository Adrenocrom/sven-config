---
name: pathtracer_laser_collimated_beam
description: 'Phase-6 laser model in pathtracer-rs: power-parametrized collimated beam (P = Φ/(A·Ω), spot irradiance θ-invariant), the f32 cosine collapse at physical divergence (cos(2e-4) rounds to 1.0 → cone solid angle 0) fixed by carrying the cone as a versine with |d−n|²≤2v gates, and the bridge rung''s gate-mapped cone (the emission cone''s isometric image) so the spot''s draws are zero-waste'
tags:
- pathtracer
- laser
- collimated-beam
- versine
- numerical-precision
- bridge-ladder
- spectral
- wgsl
created_at: '2026-11-09T11:40:46.433352815+01:00'
---

# Laser as a collimated beam in pathtracer-rs (Phase 6, implemented 2026-11-09)

The spotlight→laser fix, implemented end to end (CPU + WGSL 1:1 port + tests). Two numerical walls the plan's "machinery is θ-agnostic" claim missed, both worth remembering:

## 1. The f32 cosine collapse → carry the cone as its VERSINE

At a laser's physical divergence (θ = M²λ/(πw₀) ~ 10⁻⁴ rad), the f32 `theta.cos()` rounds to **exactly 1.0** (diffraction limit, M²=1) or keeps ~1 significant digit (M²=30: an 8% solid-angle error). The cone's solid angle 2π(1−cosθ) collapses to zero → the beam gates to black and the pdf 1/(2π(1−cosθ)) divides by zero.

**Fix:** the cone travels as its **versine** (1 − cosθ), computed in **f64** once at scene construction (`cone_versine(theta)`), through `Bsdf::Laser { versine }`, `LightShape::Laser`, `LightData::half_w`, and the GPU prim's `ior` slot. Every consumer uses versine-native forms:
- solid angle = 2π·versine
- **gate = |d − n|² ≤ 2·versine** (unit vectors) — the component differences are Sterbenz-exact where `1 − dot` cancels catastrophically, AND exactly absorb the cone sampler's f32 cos-quantization (a reconstructed `1 − v` cos may sit an ulp outside the `1 − dot ≤ versine` gate; the squared-norm form cancels the same error on both sides)
- cone sampler draws the versine directly: `v = u·versine`, `cos = 1 − v`, `sin = √(2v − v²)` — never `√(1 − cos²)` from the rounded cos
- disc-cone versine (asin(r/D)) in the cancellation-free form `x/(1+√(1−x))`, x = (r/D)² — the naive `1 − √(1−x)` loses half its bits

## 2. The bridge rung must sample the GATE-MAPPED cone

The rung (the aperture's mirror image) sampled the full image-disc cone (angular radius w₀/D ~ 10⁻²), but the aperture's emission cone gate accepts only a **(Dθ/w₀)²** fraction of those aims — ~10⁻⁴ at the demo's divergence. The spot would converge ~10⁴× slower and fall below the accumulation layer's winsorization threshold (a rare-event mode passes iff p ≥ 1/(1+K²) = 0.1 at K=3), never appearing.

**Fix:** the unfolding is an isometry — it maps the emission cone exactly onto a cone of half-angle θ around the **reversed beam direction** at the image. Each rung carries `beam_dir` + `versine` and samples the **binding** cone — the smaller of the disc cone and the gate-mapped cone, **about its own axis** (sampling the smaller cone about the *disc* axis renders a half-width stripe in the narrow regime and regresses the wide one). At wide test angles the disc binds → exactly the old behavior; at physical divergences the gate binds → zero-waste at the spot. `GpuLight` grew 256→384 bytes (one rung = two vec4s: [center,radius][beam_dir,versine]).

## 3. Power parametrization + demo constants

`from_laser_beam(…, power_w, theta)`: P = Φ/(A_ap·Ω(θ)) → spot irradiance E = Φ/(πw₀²) is **θ-invariant** (the old radiance form coupled them: Φ ∝ Ω at fixed Le, so θ was secretly a brightness knob — why it was left artificially wide = spotlight look).

Demo: red 650 nm **50 mW**, green 532 nm **5 mW**, both M² = 30. Green is ~6× more luminous per watt (ȳ(532)≈0.86 vs ȳ(650)≈0.107), so equal-luminance spots; the plan's "5 mW red" would render ~6× dimmer than the lit floor. E ≈ 160 W/m² (red) vs floor-under-panel ≈ 10 W/m².

## 4. The analytic spot value (exact closed form)

The plan's E = Φ/(πw₀²) is the θ→0 limit. The exact on-axis irradiance of a uniform-radiance cone over a disc aperture: E(0) = L·π·sin²(min(α₀,θ)) with α₀ = asin(w₀/d); with L = Φ/(A·2π(1−cosθ)) and sin²θ = (1−cosθ)(1+cosθ) this collapses to **E(0) = Φ(1+cosθ)/(2πw₀²)** in the tight regime (θ < α₀). Test tolerance: the connection strategy's pass rate is (dθ/w₀)² (Bernoulli) — 4% at θ=1e-3 → SE ~1.9% at N=65536; the demo's M²=30 regime (pass ~1e-5) is carried by the bridge rungs, pinned by their own unit test, not by a rendered MC test.
