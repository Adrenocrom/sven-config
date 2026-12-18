---
name: lsnn_l2_wout_decoupled_decay
description: 'lsnn --l2-wout feature implemented & verified 2026-12-17: DECOUPLED WOUT weight decay (AdamW-form w←w·(1−min(eta_out·l2_wout,0.5)) per optimizer step in reduce_out, all four arms; FB NOT decayed), train-only flag, meta.l2_wout persisted with eta_bias''s sentinel shape; WGSL placement = the former adam_pad1 word RENAMED IN PLACE (l2_wout must REPLACE the pad field, not append — appending grows the struct to 100 B and breaks min_binding_size 96); uniform stays exactly 96 B with a new compile-time const assert; 260 tests green (T40 new: rig formula + bit-neutral default-off + engine WOUT-only dose)'
tags:
- lsnn
- wgsl
- weight-decay
- adam
- l2
- uniform-layout
- gpu-contract
- savefile
created_at: '2026-12-17T15:15:47.971852520+01:00'
---

# lsnn `--l2-wout` — decoupled WOUT weight decay (implemented 2026-12-17)

## What was built (all verified, 260 tests green on GPU host)

Train-only flag `--l2-wout <rate>` (default 0.0 = OFF, bit-identical):

- **Kernel (shaders.wgsl `reduce_out`)**: after the WOUT update on EVERY branch (Adam/SGD × kp on/off), `WOUT[g] = clamp((updated) * w_keep, ±8)` with `w_keep = 1 − clamp(P.eta_out · P.l2_wout, 0, 0.5)` computed once per lane. FB is NEVER decayed (KP mirror keeps its own `--kp-decay`); `reduce_bias` (readout bias) has no decay; hidden-side λ (learn_signal/r_target) untouched. Routing through the gradient would be Adam-normalized away — hence the direct multiply (the t6-insight).
- **Uniform**: `l2_wout: f32` IS the second former pad word (the previous `adam_pad1`, **renamed in place**). Struct stays exactly 96 B; new compile-time pin `const _: () = assert!(size_of::<ParamsStatic>() == 96);` in gpu.rs. min_binding_size 96 unchanged; no new bindings/buffers/dispatches.
- **Persistence** (exact eta_bias sentinel shape): Meta.l2_wout f32, header key `"l2_wout"` optional-on-read, always written (between `"eta_bias"` and `"lambda_reg"`), 0.0 = unset sentinel; train.rs load injection `if m.meta.l2_wout == 0.0 { m.meta.l2_wout = cli.unwrap_or(0.0) }` — stored >0 is authoritative; fresh build stamps `cli.unwrap_or(0.0)`.
- **Banner**: `hyper: eta … eta_out … eta_bias … l2_wout … lambda …` (shown even when 0.0).
- **Semantics note**: unlike eta_bias (divided by window in params_of), l2_wout travels RAW: `P.eta_out` is already per-window, so `k = (eta_out/T)·l2_wout` is window-independent — decay dose is per optimizer step, not per simulated step. One optimizer step fires per learn step (reduce cadence is per-step, not per-window).

## Critical implementation gotchas (hit & fixed in-session)

1. **Pad word replacement, not append**: adding `l2_wout` AFTER `adam_pad1` grew `#[repr(C)]` ParamsStatic to 100 B → `min_binding_size 96` device error at pipeline creation ("Buffer structure size 100 … greater than min_binding_size 96", caught by tests/adam_kp_e2e as exit 101). The fix: l2_wout REPLACES/renames the pad field in all three mirrors (shaders.wgsl, gpu.rs, T14ParamsStatic in tests/gpu_contract.rs).
2. **NVIDIA-615 drift guard bans the identifier spelling** `let keep =` in shaders.wgsl (gpu_contract `shader_source_drift_guard` pins it out — comparison-result-as-value SIGILL shape). Use `w_keep`. Also: do not mention the banned spelling inside WGSL comments (the guard greps raw source).
3. **T40 test math**: with kp ON the kernel applies the compound (kp mirror `a·w − dw` THEN the decay multiply); the host reference must include BOTH factors — omitting `a` gives a ~4e-4 mismatch that fails at the 2-ulp tolerance.
4. Savefile old-header splice fixtures (eta_bias precedent): the cut is `[find("\"l2_wout\":"), find(",\"lambda_reg\"") + 1)` — keeping the NEXT key's comma; duplicate-key planting must run on the FULL header (the spliced one has no key left).

## Test count: 254 → 260 (4 unique new: l2_wout_parse_default_values_and_governance, l2_wout_rate_resolution_fresh_load_and_sentinel, l2_wout_roundtrip_bit_exact_and_old_files_load_unsent, t40_l2_wout_decoupled_decay_rig_and_engine; counted ×6 across binaries that textually include the modules). Per-binary: 82 unit + 58 CPU + 98 GPU + 17 CLI + 3 chat + 1 adam_kp + 1 batch = 260.

## t7 experiment readiness
Pre-registered t7 = t4b base (zero init, eta-out 0.025) + `--l2-wout`; registration is another engineer's job (run_experiments.sh/tasks) — untouched here per contract.
