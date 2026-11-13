---
name: pathtracer_spectral_bdpt
description: 'Spectral hero-wavelength BDPT with dispersion and GGX microfacets in pathtracer-rs: the branch-aware λ mixture (structural, not sign-based activity), the CMF-comb spectrum construction, uniform-λ vs ȳ-proportional, the spectral firefly clamp, WGSL port gotchas, and the dispersion test design'
tags:
- pathtracer
- spectral-rendering
- bdpt
- dispersion
- ggx
- wgsl
created_at: '2026-11-06T10:18:24.143904735+01:00'
---

# Spectral hero-wavelength BDPT in pathtracer-rs (paper §9.2 + §9.5)

Implemented 2026-11-06 in `Dokumente/pathtracer-rs`: spectral transport with
dispersion and GGX glossy microfacets, on both the CPU backend and the 1:1
WGSL port. `plan.md` in the repo root has the full design + session log;
Phases 3–5 (polarization, media, wave optics) are designed there for follow-up.

## The branch rule (the load-bearing subtlety)

The hero wavelength is sampled from a **branch-aware mixture over emitters**:
pick an emitter uniformly, then take its branch — a laser *line's* λ is
deterministic (its own λ), a smooth emitter's λ is uniform over [380, 780] nm.
`inv_pdf` = n/k₀ on a line branch (k₀ = lines at that exact λ), 400·n/n_smooth
on the smooth branch. The estimator credits, on a line branch, only the lines
at that λ (full power — the atom's mass), and on a smooth branch only the
smooth SPDs (their density). Crediting a smooth density on a line branch is a
bias.

**The `active` test must be STRUCTURAL, not sign-based.** The CMF-comb smooth
spectrum `S(λ) = CMF(λ)ᵀ·G⁻¹·XYZ(intent)` (G = the CMF Gram matrix) evaluates
NEGATIVE at some wavelengths — it is the unique XYZ-matching combination, not
a physically nonnegative SPD. Testing `eval(λ) > 0` to decide "active" drops
those wavelengths and biases every smooth emitter ~4% dark (found via
`smooth_emitter_renders_exactly_its_intent` failing at (0.965, 0.965, 0.988)).
Active = "is a smooth SPD on the smooth branch / is the line at this λ on a
line branch". The firefly clamp bound separately takes `max(0, eval)`.

## Why uniform-λ, not ȳ-proportional

ȳ-proportional sampling blows up X/Z: x̄/ȳ reaches ~12 at the blue end, so the
occasional blue-end draw carries a sample ~10³× the mean. Uniform-λ has no
tail (bounded integrand) and costs ~2–4× luminance variance — the range the
paper predicts. Consequence for tests: **exact single-sample color asserts
become mean-over-N asserts**; the direct-view per-sample SD is ~2× the mean,
so SE ≈ 2/√N — N = 65536 for a 3% (≈4σ) tolerance.

## What §9.2 promised and held

- MIS untouched: λ factorizes out of every incremental ratio. True — zero
  changes to `mis_weight`/`pdf_eye`/`pdf_light`/RR products; only the
  throughputs went scalar and the BSDF methods gained a `lambda` parameter.
- The bridge ladder survives unchanged (mirrors achromatic); the beam trace
  crosses glossy mirrors along the specular mean and the rung stays the exact
  image disc (unbiased as a sampling technique regardless of downstream).
- The firefly clamp goes spectral: bound(λ) = 8·ȳ(λ)·max_active[Le(λ)]/p(λ) —
  "8× the direct-hit sample's luminance", the faithful generalization. The
  GPU uniform now carries the *multiplier*; the bound is computed per-λ
  in-shader (`spectral_clamp_bound`), and `bdpt_trace` clamps internally so
  `main` must NOT clamp again (double-clamp bug avoided).

## WGSL port gotchas (beyond the known ones)

- `-(a.dot(b))` is a parse error — write `-dot(a, b)`.
- A vec3 field before an `array<vec4>` field misaligns the array: WGSL aligns
  vec3 to 16 bytes, Rust `#[repr(C)]` to 4. Carry such scalars as three
  separate f32 fields (the `GpuLight` spectrum coefficients).
- The background's CMF-basis coefficients are inlined as shader constants;
  `spectrum::background_coeffs()` + the test
  `background_coeffs_match_the_wgsl_constants` pin them so CPU and WGSL
  cannot drift. Real values for (0.02, 0.02, 0.05): (5.4379e-5, 2.1023e-4,
  3.3559e-4) — do not guess.
- `GpuPrim` grew to 128 bytes (sellmeier[6] + rough + f0 replaced emission);
  layout asserts + the naga validation test are the gates.

## Dispersion test design

BK7's real Δn ≈ 0.015 separates the red/blue caustic foci by less than a
probe spacing — the signal drowns. The test
(`dispersive_glass_splits_the_caustic`) uses a *strongly* dispersive
Sellmeier ([1.5, 0, 0, 0.06, 1, 1], Δn ≈ 0.11) to verify the machinery
(n(λ) steers transport per-λ); the BSDF-level test pins BK7's actual values.
The scene carries BOTH lines (450 + 650 nm) simultaneously; the measure is
the R/B ratio *difference between dispersive and achromatic glass at the
same probe* (same mean n) — the lines' constant power ratio cancels. Probes
must aim inside the sphere's shadow (straight down at the floor), or the
direct light from the two offset panels swamps the caustic.

## GGX (§9.5) notes

- `is_delta()` excludes Glossy — that single exclusion is what makes
  connections through glossy vertices valid (the generic eval path carries
  them; no MIS changes).
- `specular_weight` returns None for glossy (no specular pair); hypothetical
  extensions use the continuous pdf like diffuse.
- The near-mirror-limit test must use the 99th-percentile angle, not the max:
  the GGX NDF tail produces large θ_h even at α = 0.001.
- Single-scatter GGX loses energy at high α (documented; the DHR test asserts
  ≤ 1 + ε with a sane floor; the demo uses low α).

## Environment

The build/test tools run cargo from `/home/josef`; a workspace shim
`Cargo.toml` there (`members = ["Dokumente/pathtracer-rs"]`) makes the crate
reachable. `gpu_renderer_smoke` is `#[ignore]`d alongside `gpu_matches_cpu`:
a driver crash kills the test process with SIGILL instead of failing the
test (SIGILL after "running 87 tests" with tests missing from the list =
process-level crash, not a test failure — check target/test_panic.txt).
