---
name: wgpu_rust_graphics
description: Guide for using wgpu 30 - a cross-platform, safe, pure-Rust graphics API based on WebGPU standard. Covers setup, core concepts, rendering workflow, shaders (WGSL), winit 0.30 integration, the v30 breaking changes (queue.present, CurrentSurfaceTexture enum), and pitfalls like the unstable get_default_config surface format.
tags:
- rust
- graphics
- wgpu
- wgsl
- rendering
- gpu
- winit
created_at: '2026-07-13T20:40:18.638989+00:00'
---

# WGPU Graphics Programming in Rust

## Overview

**`wgpu`** is a cross-platform, safe, pure-Rust graphics API based on the WebGPU standard. It runs natively on Vulkan, Metal, D3D12, and OpenGL; on top of WebGL2 and WebGPU on wasm. MSRV: **1.87**.

**Key characteristics:**
- API is refcounted (all handles are cloneable)
- Uses D3D/Metal coordinate systems (depth ranges from [0, 1])
- Supports WGSL shaders by default, plus SPIR-V and GLSL via features
- Based on WebGPU standard but fully native Rust

## Installation

Add to `Cargo.toml`:
```toml
[dependencies]
wgpu = "30"
# Optional: winit for windowing (native only)
winit = "0.30"
```

**Feature flags:**
- `wgsl` (enabled by default) - WGSL shader support
- `spirv` - SPIR-V shader support
- `glsl` - GLSL support
- Backend features: `vulkan`, `metal`, `dx12`, `gles` (all enabled by default on respective platforms)

## Core Architecture

### Entry Points

The main API follows this hierarchy:

```
Instance → Adapter → Device + Queue
              ↘ Surface (window)
```

1. **Instance** - Entry point to interact with system GPUs
2. **Adapter** - Physical GPU/device handle
3. **Device** - Open connection to graphics/compute device
4. **Surface** - Presentable surface (window, canvas)

### Basic Setup Pattern (wgpu 30)

```rust
use wgpu;

// 1. Create instance
let instance = wgpu::Instance::new(wgpu::InstanceDescriptor::new_without_display_handle());

// 2. Request adapter (GPU)
let adapter = instance.request_adapter(&wgpu::RequestAdapterOptions {
    power_preference: wgpu::PowerPreference::HighPerformance,
    compatible_surface: None, // set if using a surface
    force_fallback_adapter: false,
    ..Default::default()
}).await?;

// 3. Request device and queue
let (device, queue) = adapter.request_device(&wgpu::DeviceDescriptor {
    label: Some("Main Device"),
    required_features: wgpu::Features::empty(),
    experimental_features: wgpu::ExperimentalFeatures::disabled(),
    required_limits: wgpu::Limits::default(),
    memory_hints: wgpu::MemoryHints::Performance,
    trace: wgpu::Trace::Off,
}).await?;

// 4. Configure surface (if using window)
let surface = instance.create_surface(window)?; // window: Arc<Window> or similar
let mut config = surface.get_default_config(&adapter, width, height)?;
config.present_mode = wgpu::PresentMode::AutoVsync; // or Fifo
surface.configure(&device, &config);
```

## wgpu 30 Breaking Changes (vs older tutorials)

⚠️ Many tutorials (learn-wgpu pre-30, etc.) show outdated APIs. Key changes:

1. **`SurfaceTexture::present()` removed** — use `queue.present(frame)` instead:
```rust
let frame = surface.get_current_texture();
// ... render ...
queue.submit(Some(encoder.finish()));
queue.present(frame);
```

2. **`get_current_texture()` returns `CurrentSurfaceTexture` enum**, not `Result`:
```rust
match surface.get_current_texture() {
    wgpu::CurrentSurfaceTexture::Success(f) | wgpu::CurrentSurfaceTexture::Suboptimal(f) => f,
    wgpu::CurrentSurfaceTexture::Outdated => { /* reconfigure surface */ }
    wgpu::CurrentSurfaceTexture::Timeout | wgpu::CurrentSurfaceTexture::Occluded => { /* skip frame */ }
    wgpu::CurrentSurfaceTexture::Lost | wgpu::CurrentSurfaceTexture::Validation => { /* fatal */ }
}
```

3. **`SurfaceConfiguration` gained `color_space: wgpu::SurfaceColorSpace::Auto`** field. Prefer `surface.get_default_config(&adapter, w, h)` which fills format/alpha/color_space correctly.

4. **`RenderPassColorAttachment` gained `depth_slice: Option<u32>`** (must be `None` for 2D views).

5. **`RenderPassDescriptor` / `RenderPipelineDescriptor` gained `multiview_mask: Option<NonZeroU32>`** (use `None` when not using multiview).

6. **`PipelineLayoutDescriptor` gained `immediate_size: u32`** (use 0 unless using immediates/push-constants successor).

7. **`InstanceDescriptor`** is a plain struct with `display: Option<Box<dyn WgpuHasDisplayHandle>>`. Use `InstanceDescriptor::new_without_display_handle()` or `new_with_display_handle(Box::new(event_loop.owned_display_handle()))` (the latter is required for GLES/Wayland when creating a surface from a winit window).

8. **`TextureFormat::is_srgb()`** — still the method name in 30.0.1 (renamed to `has_srgb_suffix()` only in unreleased trunk).

## winit 0.30 Integration

winit 0.30 uses the `ApplicationHandler` callback pattern (no more `EventLoop::run` closure with `Event` enum as primary API):

```rust
struct App { window: Option<Arc<Window>>, config: Option<wgpu::SurfaceConfiguration>, /* device, ... */ }

impl ApplicationHandler for App {
    fn resumed(&mut self, event_loop: &ActiveEventLoop) {
        // Create window + wgpu resources HERE (after first Resumed).
        let window = Arc::new(event_loop.create_window(Window::default_attributes()).unwrap());
        let instance = wgpu::Instance::new(wgpu::InstanceDescriptor::new_with_display_handle(
            Box::new(event_loop.owned_display_handle()),
        ));
        let surface = instance.create_surface(window.clone()).unwrap(); // Arc<Window> works: impl DisplayAndWindowHandle
        // ... adapter, device ...
        // Query the config ONCE and store it:
        let mut config = surface.get_default_config(&adapter, w, h).unwrap();
        config.present_mode = wgpu::PresentMode::AutoVsync;
        surface.configure(&device, &config);
        self.config = Some(config); // single source of truth for the format
        self.window = Some(window);
    }
    fn window_event(&mut self, event_loop: &ActiveEventLoop, _id: WindowId, event: WindowEvent) {
        match event {
            WindowEvent::CloseRequested => event_loop.exit(),
            WindowEvent::Resized(_) => { /* update config.width/height, reconfigure */ }
            WindowEvent::RedrawRequested => { /* render + queue.present(frame) } */
            WindowEvent::KeyboardInput { event: KeyEvent { physical_key: PhysicalKey::Code(code), state: ElementState::Pressed, .. }, .. } => { /* keys */ }
            _ => {}
        }
    }
}

// Run: event_loop.run_app(&mut app)
```

Key points:
- Store `Arc<Window>` (not `Window`) so `create_surface` can produce `Surface<'static>`; keep the Arc alive in the app struct.
- **Store the `SurfaceConfiguration`, not the `Adapter`.** On resize, mutate `config.width`/`config.height` and call `surface.configure` again — do NOT re-run `get_default_config` (see pitfall 8 below).
- `window.request_redraw()` drives the render loop; call it at the end of each render to keep animating.

## Rendering Workflow

### 1. Create Shader Module

```rust
let shader = device.create_shader_module(wgpu::include_wgsl!("shader.wgsl"));
```

### 2. Fullscreen triangle (no vertex buffer)

```wgsl
@vertex
fn vs_main(@builtin(vertex_index) vi: u32) -> @builtin(position) vec4<f32> {
    var pos = array<vec2<f32>, 3>(
        vec2<f32>(-1.0, -1.0),
        vec2<f32>(3.0, -1.0),
        vec2<f32>(-1.0, 3.0),
    );
    return vec4<f32>(pos[vi], 0.0, 1.0);
}
```

### 3. Render Pipeline (wgpu 30)

```rust
let pipeline = device.create_render_pipeline(&wgpu::RenderPipelineDescriptor {
    label: Some("pipeline"),
    layout: Some(&pipeline_layout),
    vertex: wgpu::VertexState {
        module: &shader,
        entry_point: Some("vs_main"),
        buffers: &[],
        compilation_options: wgpu::PipelineCompilationOptions::default(),
    },
    fragment: Some(wgpu::FragmentState {
        module: &shader,
        entry_point: Some("fs_main"),
        targets: &[Some(wgpu::ColorTargetState {
            format: surface_format,
            blend: Some(wgpu::BlendState::REPLACE),
            write_mask: wgpu::ColorWrites::ALL,
        })],
        compilation_options: wgpu::PipelineCompilationOptions::default(),
    }),
    primitive: wgpu::PrimitiveState::default(),
    depth_stencil: None,
    multisample: wgpu::MultisampleState::default(),
    multiview_mask: None,
    cache: None,
});
```

### 4. Render Loop

```rust
let frame = match surface.get_current_texture() { /* see above */ };
let view = frame.texture.create_view(&wgpu::TextureViewDescriptor::default());
let mut encoder = device.create_command_encoder(&wgpu::CommandEncoderDescriptor { label: Some("encoder") });
{
    let mut pass = encoder.begin_render_pass(&wgpu::RenderPassDescriptor {
        label: Some("pass"),
        color_attachments: &[Some(wgpu::RenderPassColorAttachment {
            view: &view,
            depth_slice: None,
            resolve_target: None,
            ops: wgpu::Operations {
                load: wgpu::LoadOp::Clear(wgpu::Color { r: 0.1, g: 0.2, b: 0.3, a: 1.0 }),
                store: wgpu::StoreOp::Store,
            },
        })],
        depth_stencil_attachment: None,
        timestamp_writes: None,
        occlusion_query_set: None,
        multiview_mask: None,
    });
    pass.set_pipeline(&pipeline);
    pass.set_bind_group(0, &bind_group, &[]);
    pass.draw(0..3, 0..1);
} // scope ends the mutable borrow of encoder
queue.submit(Some(encoder.finish()));
queue.present(frame);
```

## Compute Shaders

```rust
let pipeline = device.create_compute_pipeline(&wgpu::ComputePipelineDescriptor {
    label: Some("compute"),
    layout: Some(&compute_pipeline_layout),
    module: &shader,
    entry_point: Some("main"),
    compilation_options: Default::default(),
    cache: None,
});

let mut encoder = device.create_command_encoder(&wgpu::CommandEncoderDescriptor { label: Some("compute") });
{
    let mut pass = encoder.begin_compute_pass(&wgpu::ComputePassDescriptor { label: Some("pass"), timestamp_writes: None });
    pass.set_pipeline(&pipeline);
    pass.set_bind_group(0, &bind_group, &[]);
    pass.dispatch_workgroups(wg_x, wg_y, 1);
}
queue.submit(Some(encoder.finish()));
```

## Buffers

```rust
let buffer = device.create_buffer(&wgpu::BufferDescriptor {
    label: Some("buffer"),
    size: (len * std::mem::size_of::<T>()) as u64,
    usage: wgpu::BufferUsages::STORAGE | wgpu::BufferUsages::COPY_DST,
    mapped_at_creation: false,
});
queue.write_buffer(&buffer, 0, bytemuck::cast_slice(&data));
```

**Readback pattern** (compute → CPU):
```rust
encoder.copy_buffer_to_buffer(&accum_buf, 0, &readback_buf, 0, readback_buf.size());
queue.submit(Some(encoder.finish()));
let slice = readback_buf.slice(..);
slice.map_async(wgpu::MapMode::Read, |_| {});
device.poll(wgpu::PollType::wait_indefinitely())?;
let data = slice.get_mapped_range().expect("not mapped");
let floats: Vec<f32> = bytemuck::cast_slice(&data).to_vec();
drop(data);
readback_buf.unmap();
```

## Bind Groups

```rust
let bgl = device.create_bind_group_layout(&wgpu::BindGroupLayoutDescriptor {
    label: Some("bgl"),
    entries: &[wgpu::BindGroupLayoutEntry {
        binding: 0,
        visibility: wgpu::ShaderStages::FRAGMENT,
        ty: wgpu::BindingType::Buffer {
            ty: wgpu::BufferBindingType::Storage { read_only: true },
            has_dynamic_offset: false,
            min_binding_size: None,
        },
        count: None,
    }],
});
let bind_group = device.create_bind_group(&wgpu::BindGroupDescriptor {
    label: Some("bg"),
    layout: &bgl,
    entries: &[wgpu::BindGroupEntry { binding: 0, resource: buffer.as_entire_binding() }],
});
```

## Important Constants and Limits

- `COPY_BUFFER_ALIGNMENT` - Buffer copy alignment requirement
- `MAP_ALIGNMENT` - Minimum buffer mapping alignment
- Storage buffers must be non-empty for WGSL `arrayLength` (pad empty arrays to one zeroed element)
- WGSL aligns `vec3<f32>` to 16 bytes — every vec3 in a `#[repr(C)]` Rust mirror struct needs an explicit f32 pad after it

## Debugging Tips

1. Enable validation layers (default on debug builds)
2. Use error scopes:
   ```rust
   device.push_error_scope(wgpu::ErrorFilter::Validation);
   // ... GPU work ...
   let err = device.pop_error_scope().await; // wait via pollster::block_on
   ```
3. Offline-validate WGSL with naga (same version as wgpu):
   ```rust
   let module = naga::front::wgsl::Frontend::new().parse(source)?;
   naga::valid::Validator::new(naga::valid::ValidationFlags::all(), naga::valid::Capabilities::all()).validate(&module)?;
   ```

## Common Pitfalls

1. **Resource lifetime** - wgpu uses refcounting, but ensure resources aren't dropped before GPU finishes using them
2. **Buffer alignment** - Respect `COPY_BUFFER_ALIGNMENT` and `MAP_ALIGNMENT`
3. **Texture format** - Use `*Srgb` formats for sRGB color spaces (wgpu applies transfer function automatically); if the surface is linear, apply gamma in the shader
4. **Present modes** - `Fifo` = VSync (always supported), `AutoVsync`/`AutoNoVsync` have fallback support
5. **Shader compilation errors** - Check `CompilationInfo` after creating shader modules
6. **WGSL reserved keywords** - e.g. `filter` is reserved and cannot be used as a struct field name; naga parse fails with "name `filter` is a reserved keyword"
7. **Old tutorial APIs** - `frame.present()`, `get_current_texture() -> Result`, `SurfaceConfiguration` without `color_space` are all pre-30; see the breaking changes section above
8. **`get_default_config` format is NOT stable across calls** — it returns `*caps.formats.first()`, and the adapter's capability list can change between queries (observed on X11/Vulkan: flips between `Rgba8UnormSrgb` and `Bgra8UnormSrgb` once the window is mapped, e.g. at the first `Resized` event). If you re-run it on resize and the format differs from the one your render pipeline was built for, you get: *"Render pipeline targets are incompatible with render pass ... RenderPass uses [Bgra8UnormSrgb] but RenderPipeline uses [Rgba8UnormSrgb]"*. **Fix:** call `get_default_config` exactly once at startup, store the `SurfaceConfiguration`, and on resize only mutate `width`/`height` before `surface.configure`. The pipeline format and the surface format then can never diverge.

## Resources

- **Official Docs:** https://docs.rs/wgpu/latest/wgpu/
- **Learn WGPU Tutorial (updated for 30):** https://sotrh.github.io/learn-wgpu/
- **Examples Repository:** https://github.com/gfx-rs/wgpu/tree/v30/examples
- **WGSL Spec:** https://gpuweb.github.io/gpuweb/
