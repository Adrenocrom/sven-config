---
name: nvidia_615_sigill_shader_compiler_bug
description: NVIDIA 615.78.08 shader compiler crashes with SIGILL during vkCreateComputePipelines on certain WGSL patterns (f32 compare materialized as bool value in a bool-heavy loop); workaround by restructuring the comparison to feed control flow
tags:
- nvidia
- vulkan
- wgpu
- sigill
- shader-compiler
- wgsl
- driver-bug
created_at: '2026-11-06T10:59:57.875741625+01:00'
---

# NVIDIA 615.78.08 shader-compiler SIGILL crash (wgpu/Vulkan)

## Symptom
`cargo run --release` (or any wgpu app) dies with the shell message
"Ungültiger Maschinenbefehl (Speicherabzug geschrieben)" — SIGILL, core dumped.
No Rust panic, no wgpu validation error. The process dies inside
`vkCreateComputePipelines` → `libnvidia-gpucomp.so` (the driver's shader compiler).

Observed on: NVIDIA GeForce RTX 5060 Ti, driver 615.78.08, Vulkan backend, Linux.
Known public reports of the same driver-version bug class: GTX 1660 SUPER
("Unsupported: extractelement <8 x i4>" before the crash), RTX 5080
(test `gc_driver_f32_compare_constant`), Cyberpunk 2077 2.5 startup crash under Proton.

## Diagnosis method
SIGILL kills the process before any error reporting, so bisect with **marker files**:
write a file before each GPU-API step; the last marker present names the crashing step.
For shader-level bisection, load the WGSL from disk at runtime
(`ShaderSource::Wgsl(Cow::Owned(fs::read_to_string(...)))`) instead of
`include_wgsl!` so shader edits take effect without touching Rust code.
A trivial probe shader (write constant to storage buffer) distinguishes
"driver broken for everything" from "this specific shader triggers it".

## The trigger (in this case)
An f32 comparison between a buffer-loaded value and a dynamic value
(`l.lambda == lambda`), **materialized as a bool value** (returned from a
function / stored in a variable), inside a loop body that already carries
several other dynamic bools. The driver's vectorizer packs the bools into
`<8 x i4>` and hits an internal `ud2`. The *same comparison* compiled fine
when it only fed control flow (`if (eq) { return power; }`) — the crash needs
the comparison result to become a value.

## Workarounds (in order of preference)
1. **Restructure so the comparison feeds control flow, not a value**:
   `if (cond) { return true; } return false;` instead of `return cond;`.
2. **Drop redundant predicates**: if the guarded expression already returns
   0/neutral for the excluded case (e.g. `max(x, 0.0)` with `x >= 0` start),
   the filter is a no-op — remove it and lower the loop's dynamic-bool count.
3. **Bitcast the f32 equality to u32**: `bitcast<u32>(a) == bitcast<u32>(b)`
   (exact for whole-float values like wavelengths; avoids the f32-compare path).
   Note: the bitcast alone did NOT fix it here — the value-materialization was
   the load-bearing part; combine with restructuring.
4. Updating the driver is the real fix (NVIDIA bug, not app bug) — but the
   shader-side restructure keeps the app working on affected drivers.

## Regression guard
Keep a GPU smoke test (create device → create compute pipeline → dispatch →
read back) in the test suite. It needs a real adapter, so `#[ignore]` it and
run with `cargo test -- --ignored`; on driver-bug machines it is the canary.
