---
name: wgsl_flat_bvh_traversal
description: Build a flat BVH on the CPU and traverse it in a WGSL compute shader with an explicit stack — kind-tagged prim array, 32-byte pre-order nodes (pbrt LinearBVHNode trick), depth-capped builder, best-hit box culling.
tags:
- wgpu
- wgsl
- bvh
- ray-tracing
- gpu
- rust
- compute-shader
created_at: '2026-11-03T08:33:55.464176314+01:00'
---

# Flat BVH for WGSL Compute Shaders (wgpu)

## Problem
A WGSL compute path tracer that loops over every primitive per ray ("brute force") scales linearly with scene size. WGSL has **no recursion**, so a CPU-style `Box<dyn Intersectable>` BVH tree cannot be ported directly.

## Solution: build on CPU, traverse on GPU

### 1. Kind-tagged prim array (one storage buffer)
Merge all primitive families (sphere/quad/cube/plane) into **one** `#[repr(C)]` struct with a `kind: u32` tag, sharing slots between families (e.g. cube `min`/`max` in `center`/`normal`, quad `half_w` in `radius`). This lets a BVH leaf reference a **contiguous prim range** with no per-prim indirection, and cuts the storage-buffer count (downlevel limits allow only 4 storage buffers; WebGPU allows 8).

Layout rule: every `vec3<f32>` is immediately followed by an `f32`/`u32` so WGSL's implicit 16-byte alignment never inserts padding Rust's `#[repr(C)]` doesn't have. Enforce with a compile-time assert:
```rust
const _: () = { assert!(std::mem::size_of::<GpuPrim>() == 112); };
```

### 2. 32-byte flat nodes (pbrt LinearBVHNode trick)
```rust
#[repr(C)] struct GpuBvhNode {
    min: [f32; 3], right_first: u32,   // leaf: first prim; inner: right child index
    max: [f32; 3], count: u32,          // leaf: prim count (>0); inner: 0
}
```
Emit nodes in **pre-order** (node, left subtree, right subtree). Then an inner node's left child is always `index + 1` — only the right child needs storing. Leaves store `(first_prim, count)`; the prim array is sorted into leaf order during the build, so leaves need no indirection.

### 3. Builder (CPU, same heuristic as the CPU tree)
Median split along the widest axis of the subtree bounds, recursing until 1 prim per leaf. **Cap the depth** (e.g. 24): a pop-based traversal of a depth-d binary tree holds at most d+1 pending nodes, so a fixed 32-entry stack in the shader can never overflow. The depth cap also guarantees termination on degenerate scenes (all prims at one point — the sort is stable on equal keys, each side still gets ≥1 prim).

### 4. Traversal (WGSL, explicit stack)
```wgsl
var stack: array<u32, 32>;
var sp = 0u;
stack[0] = 0u; sp = 1u;              // root
while (sp > 0u) {
    sp = sp - 1u;
    let node = bvh_nodes[stack[sp]];
    if (!aabb_hit(node.min, node.max, origin, dir, inv_dir, best.t)) { continue; }
    if (node.count > 0u) { /* test prims[node.right_first .. +count] */ continue; }
    // inner: push right, then left (pop order visits left first)
    if (sp < 32u) { stack[sp] = node.right_first; sp = sp + 1u; }
    if (sp < 32u) { stack[sp] = cur + 1u;          sp = sp + 1u; }
}
```
Cull every box by the **current best hit distance** (`best.t` as `t_max`) — the GPU analogue of the CPU BVH's subtree early-exit test. Visiting the left subtree first tends to find the near hit early, letting the culling skip the right subtree's boxes.

## Pitfalls
- **`1.0/dir` with a zero component** is a division by zero. Precompute reciprocals per ray, but keep a dummy `1.0` on zero lanes — and make the slab test check the **raw direction** for zero first (never the reciprocal: `1/0` is `inf`, and `0*inf` is NaN, which silently drops valid hits). Mirrors `math.rs::BBox::intersect`.
- **Empty scenes**: storage buffers must be non-empty for WGSL `arrayLength`; pad to one zeroed element, and add an `n_prims: u32` uniform so the shader can skip traversal entirely.
- **Uniform struct padding**: repurposing a `_pad` field (e.g. for `n_prims`) keeps the stride — update the Rust mirror and the compile-time assert together.
- **Infinite planes** get a ±1e6 bbox (matching the CPU's `Plane::bounding_box`); prefer finite quads for walls so the BVH can actually cull.

## Verification
- Offline naga validation of the WGSL (no GPU needed) catches parse/layout errors.
- A structural unit test walks the flat tree: every prim in exactly one leaf, disjoint leaf ranges, inner nodes point in-bounds with left child at `index+1`, node boxes contain their subtree's prim boxes.
- The strongest check is a **GPU-vs-CPU oracle**: render the same scene on both backends and compare channel means within ~15% (RNG streams differ; means agree). A traversal bug (wrong hit, missed occlusion) shows up as a systematic mean shift.
