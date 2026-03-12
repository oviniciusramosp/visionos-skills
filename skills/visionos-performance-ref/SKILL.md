---
name: visionos-performance-ref
description: >
  Complete performance optimization reference for visionOS apps.
  Covers render pipeline (7-stage), 90Hz frame targets, draw call budgets
  (<250 shared/<500 full space), CPU/GPU profiling with RealityKit Trace,
  UI rendering cost reduction (transparency, overdraw, dynamic content scaling),
  RealityKit content optimization (mesh complexity, material budgets, animation,
  collision shapes, particles), Instruments templates, thermal management,
  memory optimization, launch time targets, Self._printChanges() debugging.
  Activate when optimizing visionOS app performance, profiling frame rates,
  reducing rendering cost, or diagnosing thermal/memory issues.
user-invocable: true
---

# visionOS Performance Optimization Reference

Comprehensive reference extracted from Apple's official visionOS performance documentation.

Sources:
- https://developer.apple.com/documentation/visionOS/creating-a-performance-plan-for-visionos-app
- https://developer.apple.com/documentation/visionOS/analyzing-the-performance-of-your-visionOS-app
- https://developer.apple.com/documentation/visionOS/reducing-the-rendering-cost-of-your-UI-on-visionOS
- https://developer.apple.com/documentation/visionOS/reducing-the-rendering-cost-of-RealityKit-content-on-visionOS
- https://developer.apple.com/documentation/visionOS/understanding-the-visionos-render-pipeline

---

## 1. visionOS Render Pipeline Overview

visionOS uses a **compositor-based render pipeline** where the system composites content from multiple apps along with passthrough video. The app does NOT render directly to the display. Instead, it renders offscreen and submits frames to the compositor (sometimes called the "server"). The compositor reprojects and composites everything at the display refresh rate.

### Pipeline Stages (per frame)

1. **App Update (CPU)** -- App logic, SwiftUI body evaluations, RealityKit system updates, animations, physics.
2. **App Render (GPU)** -- RealityKit renders 3D content offscreen. SwiftUI/UIKit renders UI layers.
3. **Server Composition** -- The compositor receives rendered layers from the app (and other apps), applies reprojection, and composites with passthrough.
4. **Display** -- Final composited frame sent to the display panels.

### Key Timing Constraints

- Display refresh rate: **90 Hz** (11.11 ms per frame).
- The app CPU and GPU work must complete **well before** the compositor deadline. The system schedules app work roughly **2-3 frames ahead** of display.
- Total frame budget for app: effectively **~11 ms** for update + render combined, though the pipeline overlaps frames.
- If the app misses its deadline, the compositor uses **reprojection** (also called "late-stage reprojection" or "timewarp") to warp the previous frame to the new head pose. This avoids judder but causes visual artifacts on animated content.

### Reprojection

- The compositor always reprojects to account for head movement between render and display.
- Reprojection works well for **static geometry** but causes artifacts on:
  - Moving/animated objects (ghosting, wobble)
  - Transparency and particles
  - Screen-space effects
- The system renders content for **both eyes** (stereoscopic). RealityKit handles this automatically.

---

## 2. Performance Targets & Budgets

### Frame Rate
| Target | Value |
|--------|-------|
| Display refresh rate | 90 Hz |
| Frame time budget | 11.11 ms |
| Target app frame rate | 90 fps (never drop below) |
| Minimum acceptable | 45 fps (reprojection fills in, but artifacts visible) |

### Launch Time
| Metric | Target |
|--------|--------|
| Time to first frame | < 2 seconds |
| Time to interactive | < 3 seconds |
| Stale launch storyboard | Avoid -- update if UI has changed |

### Draw Calls
| Context | Budget |
|---------|--------|
| Shared Space | < 250 draw calls |
| Full Space | < 500 draw calls |
| Each draw call | Avoid 1-triangle draws; batch geometry |

### Memory
| Metric | Guideline |
|--------|-----------|
| Total app memory | Keep as low as possible; system may terminate background apps |
| Texture memory | Use compressed textures (ASTC), mipmaps, and appropriate resolution |
| Mesh memory | Use LODs, reduce vertex count for distant objects |
| Reality Composer Pro assets | Check asset statistics panel for polygon/texture budgets |

### Thermal
| Metric | Guideline |
|--------|-----------|
| Sustained thermal state | .nominal or .fair |
| Action on .serious | Reduce workload (lower quality, disable effects) |
| Action on .critical | Minimal rendering only |
| Monitor via | ProcessInfo.processInfo.thermalState, NotificationCenter `.thermalStateDidChangeNotification` |

### Power
| Guideline | Detail |
|-----------|--------|
| Target | Sustained use without overheating |
| GPU usage | Minimize overdraw, reduce shader complexity |
| CPU usage | Avoid unnecessary per-frame work |

---

## 3. Creating a Performance Plan

### Step 1: Define Performance Goals
- Identify target frame rate (90 fps).
- Set memory budget for your app.
- Define acceptable launch time.
- Plan thermal envelope (sustained use scenario).

### Step 2: Identify Critical Paths
- SwiftUI view body evaluations on the main thread.
- RealityKit entity updates (transforms, animations, custom systems).
- Asset loading (models, textures) -- do asynchronously.
- Physics simulation updates.
- Network/data processing -- move off main thread.

### Step 3: Instrument Early and Often
- Profile on device (Apple Vision Pro), NOT just simulator.
- Use RealityKit Trace template in Instruments.
- Establish baseline measurements early in development.
- Automate performance tests with XCTest performance metrics.

### Step 4: Set Budgets Per Subsystem
- Allocate frame time budget across: app logic, SwiftUI, RealityKit update, RealityKit render.
- Leave headroom (~20%) for system variance.

---

## 4. Analyzing Performance (Instruments & Tools)

### Instruments Templates for visionOS

| Template | Use For |
|----------|---------|
| **RealityKit Trace** | Primary template for visionOS. Shows app update, render, compositor timing. Frame rate, draw calls, GPU time. |
| **SwiftUI** | View body evaluation frequency, slow body evaluations, dependency tracking. |
| **Time Profiler** | CPU hotspots, main thread usage. |
| **Allocations** | Memory usage, leaks, growth over time. |
| **Metal System Trace** | GPU pipeline details, shader execution, encoder timing. |
| **Animation Hitches** | Detect commit and render hitches in UI. |
| **Hangs** | Main thread hangs > 250ms. |
| **Network** | Network request timing and payload sizes. |
| **Thermal State** | Track thermal state transitions over time. |

### RealityKit Trace Details
- Shows per-frame timeline: **App Update**, **App Render**, **Server Composite**.
- Displays **draw call count**, **triangle count**, **entity count**.
- Tracks **ECS system execution time** (each RealityKit System).
- Highlights frames that miss deadline (red markers).
- Measures **GPU frame time** for the app's render pass.

### Key Profiling Techniques

1. **Profile on device** -- Simulator does not reflect real GPU/thermal behavior.
2. **Use Release builds** for profiling (or at minimum, optimized Debug).
3. **Record for 10-30 seconds** of representative usage.
4. **Compare baselines** -- profile before and after changes.
5. **Watch for spikes** -- occasional frame drops matter for comfort.

### SwiftUI Debugging

- `Self._printChanges()` in view body to log what triggered re-evaluation.
- Instruments SwiftUI template tracks body evaluation count and time.
- Look for views that re-evaluate every frame unnecessarily.
- Check `@Observable` / `@State` / `@Binding` usage for unnecessary dependencies.

### Xcode Tools
- **Xcode GPU Report** -- real-time GPU utilization gauge.
- **Memory Report** -- live memory usage in debug navigator.
- **RealityKit Statistics overlay** -- `arView.debugOptions = [.showStatistics]` or via Reality Composer Pro.
- **Reality Composer Pro Statistics** -- shows polygon count, texture memory, draw calls for a scene.

---

## 5. Reducing the Rendering Cost of Your UI

### How UI Rendering Works on visionOS
- SwiftUI views are rendered into **offscreen layers** that the compositor composites.
- Each window/volume is a separate composited layer.
- UI elements with transparency, blur, or effects require **additional render passes**.
- The compositor must handle **both eyes** for stereoscopic display, doubling rasterization cost.

### Critical Rules for UI Performance

#### Minimize Overdraw
- **Overdraw** = multiple layers of transparent content stacked on each other.
- Each transparent layer requires a separate blend operation in the compositor.
- Prefer **opaque backgrounds** where possible.
- Use `.background(.regularMaterial)` instead of custom semi-transparent colors when you need glass effects (the system optimizes glass materials).

#### Reduce Transparency and Blur
- `.opacity()` modifier on a view forces it into a separate compositing layer.
- Avoid animating opacity if possible.
- `.blur()` is expensive -- each blur radius increase adds cost.
- Stack of blurred views is multiplicatively expensive.
- Glass material (`.regularMaterial`, `.thinMaterial`, `.thickMaterial`, `.ultraThinMaterial`) is optimized by the system but still has cost.

#### Minimize Dynamic Content in Windows
- Static or infrequently-updated UI is cheap -- the compositor caches the layer.
- Continuously animating UI (e.g., progress spinners, animated gradients) forces the layer to re-render every frame.
- Move animated content to **RealityKit** (volumes/spaces) when possible -- RealityKit is optimized for per-frame rendering.
- Use `TimelineView` sparingly; it forces continuous updates.
- `Canvas` view with continuous rendering is expensive in a window.

#### Efficient SwiftUI Patterns
- Keep view `body` computations lightweight.
- Avoid heavy computation in `body` -- use `.task` or background threads.
- Use `EquatableView` or custom `Equatable` conformance to prevent unnecessary re-evaluations.
- Break large views into smaller subviews so SwiftUI can diff efficiently.
- Use `@Observable` (Observation framework) instead of `@ObservedObject` where possible for finer-grained tracking.
- Prefer `LazyVStack`/`LazyHStack`/`LazyVGrid` for scrolling content.

#### Text and Images
- Large amounts of text in a single view increase rendering cost.
- Use appropriately sized images -- do not load 4K textures for thumbnail-sized views.
- Use `AsyncImage` or manual async loading for remote images.
- Prefer vector assets (SF Symbols, PDF) for resolution-independent icons.

#### Ornaments and Attachments
- Ornaments are separate layers composited on the window edge.
- Keep ornaments simple; avoid heavy effects or animations in ornaments.
- Attachments in RealityKit volumes are SwiftUI views rendered as textures -- minimize complexity.

#### Dynamic Content Scaling
- visionOS may apply **dynamic content scaling** to reduce rendering cost when the system is under pressure.
- The system can rasterize UI at a lower resolution and upscale.
- Ensure your UI looks acceptable at slightly reduced resolution.
- Avoid thin 1px lines or tiny text that would be lost at lower resolution.

---

## 6. Reducing the Rendering Cost of RealityKit Content

### Mesh Complexity
| Guideline | Detail |
|-----------|--------|
| Total triangles (shared space) | Keep low; share GPU with other apps |
| Total triangles (full space) | More budget but still optimize |
| Per-entity triangles | Use LODs (Level of Detail) |
| Vertex attributes | Only include attributes you need (position, normal, UV); remove unused (tangent, color) |
| Use MeshResource.generateBox/Sphere | For simple primitives instead of imported meshes |

### Level of Detail (LOD)
- Use multiple mesh resolutions and switch based on distance.
- Reality Composer Pro supports automatic LOD generation.
- Manual LOD: use `Entity` with distance-based component swapping.
- For large scenes, aggressively cull off-screen entities.

### Materials
| Guideline | Detail |
|-----------|--------|
| Prefer `SimpleMaterial` | When physically-based shading not needed |
| Prefer `UnlitMaterial` | For UI-like or emissive surfaces (cheapest) |
| `PhysicallyBasedMaterial` | Full PBR -- most expensive but most realistic |
| `ShaderGraphMaterial` | Custom -- cost depends on graph complexity |
| Texture count per material | Minimize; each texture binding has cost |
| Texture resolution | Use smallest resolution that looks acceptable |
| Texture format | ASTC compressed, use mipmaps |
| Material variety | Fewer unique materials = better batching |

### Draw Call Optimization
- Each unique material + mesh combination = 1 draw call (approximately).
- Batch entities that share the same material.
- Use **instancing** when rendering many copies of the same mesh.
- Merge static meshes where possible in Reality Composer Pro.
- Monitor draw calls in RealityKit Trace.

### Shader Complexity
- Custom `ShaderGraphMaterial` nodes: minimize math operations.
- Avoid procedural patterns that require per-pixel computation (noise, fractals) unless necessary.
- Use baked textures instead of procedural generation where possible.
- Surface shaders run for **both eyes** -- cost is doubled vs. single-eye rendering.

### Animations
| Guideline | Detail |
|-----------|--------|
| Prefer transform animations | Translate, rotate, scale are cheapest |
| Skeletal/blend shape animations | More expensive; limit bone count |
| Bone count per skeleton | Keep reasonable (< 100 for complex characters) |
| Animation update | Runs on CPU; budget accordingly |
| Pause off-screen animations | Disable animation components for non-visible entities |

### Physics and Collision
| Guideline | Detail |
|-----------|--------|
| Collision shape complexity | Use simple shapes (box, sphere, capsule) not mesh-based collision |
| `ShapeResource.generateConvex` | Better than mesh but still heavier than primitives |
| `ShapeResource.generateBox/Sphere` | Cheapest collision shapes |
| Physics body count | Minimize active dynamic bodies |
| Sleeping bodies | Physics engine sleeps static bodies; avoid waking them unnecessarily |
| Collision group filtering | Use collision groups/masks to reduce pair checks |

### Particles (RealityKit ParticleEmitterComponent)
| Guideline | Detail |
|-----------|--------|
| Particle count | Keep total particle count low |
| Particle texture | Use small textures, ASTC compressed |
| Particle transparency | Each transparent particle adds overdraw |
| Emitter count | Fewer emitters = less CPU overhead |
| Birth rate | Reduce spawn rate; use shorter lifetimes |
| Particle size | Larger particles = more fill rate; balance size vs count |

### Entity Hierarchy
- Deep hierarchies increase transform propagation cost.
- Flatten hierarchies where possible.
- Avoid thousands of entities; each has overhead for systems to iterate.
- Use `Entity.setParent(nil)` to remove entities from the scene when not needed (cheaper than hiding via `.isEnabled = false` for large subtrees).

### Asset Loading
- Load assets asynchronously: `Entity(named:in:)` is async.
- Preload assets before they are needed (e.g., during a loading screen).
- Use `RealityKit.Entity.load(named:in:)` for async loading.
- Cache loaded entities and clone them: `entity.clone(recursive: true)`.
- Unload assets when no longer needed to free memory.

---

## 7. Optimization Checklist

### Pre-Development
- [ ] Define 90 fps target and per-subsystem budgets
- [ ] Plan asset pipeline (LODs, compressed textures, mesh budgets)
- [ ] Choose rendering approach (shared space vs full space) and understand draw call budget

### During Development
- [ ] Profile on Apple Vision Pro regularly (not just simulator)
- [ ] Use RealityKit Trace template in Instruments
- [ ] Monitor draw calls (<250 shared, <500 full space)
- [ ] Keep SwiftUI body evaluations lightweight; use `Self._printChanges()`
- [ ] Load assets asynchronously
- [ ] Use simple collision shapes
- [ ] Minimize transparency and overdraw in UI
- [ ] Use LODs for 3D content
- [ ] Test thermal behavior during sustained use

### Pre-Release
- [ ] Profile launch time (< 2s to first frame)
- [ ] Test memory under pressure (background/foreground cycling)
- [ ] Verify thermal state stays at .nominal/.fair during typical use
- [ ] Test with other apps running in shared space
- [ ] Validate dynamic content scaling behavior
- [ ] Run Instruments Allocations to check for leaks
- [ ] Profile with Metal System Trace for GPU bottlenecks

---

## 8. Common Performance Pitfalls

1. **Re-evaluating the entire view tree every frame** -- Break views into small components, use `@Observable` for fine-grained updates.
2. **Loading assets synchronously on the main thread** -- Always use async loading APIs.
3. **Using mesh-based collision shapes** -- Use primitive shapes (box, sphere, capsule).
4. **Too many unique materials** -- Consolidate materials to improve draw call batching.
5. **Animating opacity/blur continuously** -- Extremely expensive in the compositor.
6. **Not using LODs** -- Rendering high-poly meshes at all distances wastes GPU time.
7. **Forgetting stereoscopic cost** -- Everything renders twice (both eyes); your effective GPU budget is half what you might expect.
8. **Ignoring thermal state** -- App should monitor and adapt to thermal pressure.
9. **Testing only in simulator** -- GPU, thermal, and memory behavior differ dramatically on device.
10. **Deep entity hierarchies** -- Flatten where possible to reduce transform propagation overhead.

See `examples.md` for code patterns and `api-reference.md` for detailed tables and API listings.
