---
name: wgpu30_toolchain_fmt_internals
description: Fixing nighty-rustc build failures of wgpu 30 dependency graph (fmt_internals E0658) plus wgpu 30.0.2 API changes (mapped views, pipeline layout, limits)
tags:
- wgpu
- naga
- thiserror
- rustc
- nightly
- cargo-config
- compile-error
- webgpu
created_at: '2026-12-01T09:59:11.320106281+01:00'
---

# Nightly rustc vs. wgpu 30 / naga 30 / thiserror 2.0.x: `fmt_internals` E0658

## Symptom
Building `wgpu = "30"` (e.g. 30.0.x -> naga 30.0.2) fails with:

```text
error[E0658]: use of unstable library feature `fmt_internals`: internal to format_args!
  --> naga-30.0.2/src/proc/constant_evaluator.rs:907
907 |     #[error("Not implemented as constant expression: {0}")]
```

This is a thiserror 2.0.x-generated `Display` impl inside the *dependency*;
it is not a bug in the consuming crate. It appears with very fresh nightly
rustc builds (e.g. built 2026-10) where `fmt_internals` was re-gated and
thiserror's expansion had not been updated for that std. Current stable
std accepts it — docs.rs builds the same version set with stable.

## Diagnosis checklist
1. Confirm the error path is under `~/.cargo/registry/src/...` (dependency
   source), not under the workspace.
2. `cargo build` with `wgpu` removed from Cargo.toml compiles fine ->
   dependency/toolchain mismatch, not crate code.
3. Check if a stable toolchain exists
   (`~/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/`).

## Fix hierarchy (prefer 1, then 2, then 3)
1. **Install/switch to a stable toolchain** — cleanest, no flags needed.
   In-repo hint (does NOT work as-is): `[env] RUSTUP_TOOLCHAIN = "stable"` is
   rejected by cargo ("setting ... is not supported in the [env] table").
   Use `rustup default stable`, or cargo's `[build] rustc` with the absolute
   path to the stable rustc binary (works, inherits to proc-macro hosts).
2. **Nightly kept: enable the feature gate crate-wide** via the documented
   `-Z crate-attr` flag (rust-lang/rust#138287) in `.cargo/config.toml`:
   ```toml
   [build]
   rustflags = [
       "-Z", "crate-attr=feature(fmt_internals)",
       "-A", "internal_features",   # silences the notice that injection provokes
       "-A", "unused_features",     # the gate is unused in crates not using `#[error]`
   ]
   ```
   Note `jobs = 1` may be needed: the same dev nightly can SIGSEGV (ICE)
   compiling `syn` when many rustc jobs compile proc-macro crates in parallel.
3. **Pin an older thiserror**: `thiserror = "=2.0.x"` (older than the gate
   change) — only helps if no transitive dependency needs the newer one; wgpu
   requires `thiserror = "2"` so this merely unifies resolution.

## wgpu 30.0.2 API gotchas encountered alongside (verified vs docs.rs 30.0.1/30.0.2)
- `Instance::new(InstanceDescriptor::new_without_display_handle())`.
- `instance.request_adapter(&RequestAdapterOptions { ..Default::default() })`
  resolves to `Result<Adapter, RequestAdapterError>` — NOT Option (older docs
  say Option); use `.ok()?`. `RequestAdapterOptions` has extra fields
  (`apply_limit_buckets`) -> use `..Default::default()`.
- `RequestAdapterOptions` lifetime-parameterized; `adapter.limits()` should be
  requested when the bind group uses >8 storage buffers (default
  `Limits::default()` caps `max_storage_buffers_per_shader_stage` at 8; the
  SNN bind group needs 15).
- `DeviceDescriptor` fields: `label, required_features, required_limits,
  experimental_features, memory_hints, trace` (no `downlevel`).
- `device.poll(wgpu::PollType::wait_indefinitely())` -> `Result<PollOutcome, PollError>`;
  `PollType<T>` is generic, `Wait { submission_index, timeout }` has fields — do not
  write `PollType::Wait` without payload.
- `Buffer::get_mapped_range()` and `get_mapped_range_mut()` now return
  `Result<BufferView(Mut), MapRangeError>`; `BufferViewMut` has NO `Index` —
  use `view.copy_from_slice(src)` (lengths must equal).
- `PipelineLayoutDescriptor.bind_group_layouts: &[Option<&BindGroupLayout>]`
  (bare slice of Options — `&[Some(&bgl)][..]`, not `Some(&[&bgl])`);
  also has extra `immediate_size` field -> `..Default::default()`.
- `BindGroupLayoutEntry` with runtime-sized array of structs needs
  `min_binding_size` >= per-element struct size (`NeuronParams` 32 B, not 4).
- `ComputePipelineDescriptor.entry_point: Some("integrate")`;
  `Queue::write_buffer`; `queue.submit(Some(encoder.finish()))`.
