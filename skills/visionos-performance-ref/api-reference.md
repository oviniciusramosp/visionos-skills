# visionOS Performance API Reference

Sources:
- https://developer.apple.com/documentation/visionOS/creating-a-performance-plan-for-visionos-app
- https://developer.apple.com/documentation/visionOS/analyzing-the-performance-of-your-visionOS-app
- https://developer.apple.com/documentation/visionOS/reducing-the-rendering-cost-of-your-UI-on-visionOS
- https://developer.apple.com/documentation/visionOS/reducing-the-rendering-cost-of-RealityKit-content-on-visionOS
- https://developer.apple.com/documentation/visionOS/understanding-the-visionos-render-pipeline

---

## Performance Targets Table

| Category | Metric | Target | Notes |
|----------|--------|--------|-------|
| Frame Rate | Display refresh | 90 Hz | Non-negotiable hardware target |
| Frame Rate | App frame time | < 11.11 ms | CPU update + GPU render combined |
| Frame Rate | Minimum acceptable | 45 fps | Reprojection fills gaps but causes artifacts |
| Launch | Time to first frame | < 2 s | Measured from app process start |
| Launch | Time to interactive | < 3 s | User can begin interacting |
| Memory | App footprint | Minimize | System terminates high-memory background apps |
| Memory | Texture memory | Use ASTC + mipmaps | Compressed textures reduce bandwidth and memory |
| Thermal | Sustained state | .nominal / .fair | Monitor ProcessInfo.thermalState |
| Thermal | Serious threshold | Reduce workload | Lower quality, disable effects |
| Thermal | Critical threshold | Minimal rendering | Bare minimum to remain functional |
| Draw Calls | Shared Space | < 250 | Shared GPU with system + other apps |
| Draw Calls | Full Space | < 500 | More GPU budget but still constrained |
| Power | Sustained usage | No thermal throttling | Design for 30+ minute sessions |

---

## Render Pipeline Stages

| Stage | Owner | Description |
|-------|-------|-------------|
| 1. App Update (CPU) | App | SwiftUI body evaluation, RealityKit ECS system updates, animations, physics, app logic |
| 2. App Render (GPU) | App | RealityKit renders 3D content to offscreen textures; SwiftUI/UIKit rasterizes UI layers |
| 3. Frame Submission | App/System | App submits rendered layers to the compositor |
| 4. Compositor Receive | System | Compositor receives layers from all active apps |
| 5. Reprojection | System | Warps submitted frames to latest head pose to reduce latency |
| 6. Composition | System | Composites all app layers with passthrough camera feed |
| 7. Display | System | Sends final composited frame to display panels (both eyes) |

### Pipeline Timing

- The pipeline is **pipelined**: while frame N is being displayed, frame N+1 is being composited, and frame N+2 is being rendered by the app.
- App work runs **2-3 frames ahead** of display.
- The compositor runs at a **fixed 90 Hz** regardless of app frame rate.
- If the app misses its deadline, the compositor reprojects the last submitted frame.

---

## Draw Call Budget Details

| Scenario | Max Draw Calls | Reasoning |
|----------|---------------|-----------|
| Shared Space | < 250 | GPU shared with system chrome, other apps, passthrough processing |
| Full Space (immersive) | < 500 | Exclusive GPU use but stereoscopic rendering doubles cost |
| Per draw call | Batch geometry | Avoid submitting single-triangle draws |

### What Counts as a Draw Call
- Each unique combination of **mesh + material** is approximately one draw call.
- Entities sharing the same mesh and material can be **instanced** (one draw call for many instances).
- Transparent objects generally cannot be batched with opaque objects.
- Each `ModelComponent` with a unique material contributes at least one draw call.

### Reducing Draw Calls
1. Share materials across entities (same `SimpleMaterial` instance).
2. Use `entity.clone(recursive: true)` -- clones share mesh/material resources.
3. Merge static meshes in Reality Composer Pro.
4. Use texture atlases to consolidate materials.
5. Minimize material variety in a scene.

---

## Instruments Templates

| Template Name | Purpose | Key Metrics |
|---------------|---------|-------------|
| RealityKit Trace | Primary visionOS profiling | Frame time, draw calls, triangle count, entity count, ECS system timing, GPU time |
| SwiftUI | View performance | Body evaluation count, evaluation time, dependency graph |
| Time Profiler | CPU hotspots | Per-function CPU time, call tree, thread utilization |
| Allocations | Memory analysis | Heap allocations, leaked objects, allocation history, memory graph |
| Leaks | Memory leak detection | Unreachable allocated memory blocks |
| Metal System Trace | GPU pipeline | Shader execution time, encoder timing, GPU occupancy, bandwidth |
| Animation Hitches | UI smoothness | Commit hitches, render hitches, hitch duration |
| Hangs | Main thread responsiveness | Hang duration, hang tree, blocked API calls |
| Network | Network performance | Request timing, payload size, connection reuse |
| os_signpost | Custom instrumentation | Developer-defined intervals and events |

### RealityKit Trace Instrument Tracks

| Track | Shows |
|-------|-------|
| Frame Rate | App FPS over time, missed deadlines highlighted |
| App Update | CPU time for ECS system updates per frame |
| App Render | GPU time for rendering app content |
| Server Composite | Compositor timing (system side) |
| Draw Calls | Number of draw calls per frame |
| Triangle Count | Triangles rendered per frame |
| Entity Count | Active entities in scene |
| ECS Systems | Per-system execution time breakdown |

---

## Debug Options and Profiling APIs

### RealityKit Debug Options

```swift
// In RealityView or ARView setup:
arView.debugOptions = [
    .showStatistics,        // Overlay with FPS, draw calls, triangles
    .showPhysics,           // Visualize collision shapes
    .showAnchorOrigins,     // Show anchor coordinate systems
    .showAnchorGeometry,    // Show anchor detected geometry
]
```

### SwiftUI Debug

| Tool | Usage |
|------|-------|
| `Self._printChanges()` | In view body; prints which property triggered re-evaluation |
| `_logChanges()` | Similar to _printChanges but for @Observable objects |
| Instruments SwiftUI template | Track body evaluation count and time across all views |

### Self._printChanges() -- Detailed Usage

Place `let _ = Self._printChanges()` as the first line inside a view's `body` to log which property triggered re-evaluation.

```swift
struct MyView: View {
    @State private var count = 0
    @State private var name = ""

    var body: some View {
        let _ = Self._printChanges()
        Text("Count: \(count)")
    }
}
// Console output: "MyView: _count changed."
```

| Output Token | Meaning |
|-------------|---------|
| `@self` | The view value itself changed (struct reinitialized) |
| `@identity` | The view's structural identity changed (position in view tree shifted) |
| `_propertyName` | The named `@State` / `@Binding` / `@Environment` property changed |
| Multiple tokens | Multiple properties changed simultaneously |

**Rules:**
- Remove before shipping -- debug-only API, not available in Release builds.
- If a view prints `@self` on every frame, it is likely being recreated unnecessarily; check parent view for over-broad state changes.
- Combine with `@Observable` to reduce false triggers from unrelated `@Published` properties.

### Thermal State API

```swift
// Check current state
let state = ProcessInfo.processInfo.thermalState
// .nominal, .fair, .serious, .critical

// Observe changes
NotificationCenter.default.addObserver(
    forName: ProcessInfo.thermalStateDidChangeNotification,
    object: nil, queue: .main
) { _ in
    let newState = ProcessInfo.processInfo.thermalState
    // Adapt quality
}
```

### Memory Monitoring

```swift
// Check memory footprint
import os

func reportMemory() {
    var info = mach_task_basic_info()
    var count = mach_msg_type_number_t(MemoryLayout<mach_task_basic_info>.size) / 4
    let result = withUnsafeMutablePointer(to: &info) {
        $0.withMemoryRebound(to: integer_t.self, capacity: Int(count)) {
            task_info(mach_task_self_, task_flavor_t(MACH_TASK_BASIC_INFO), $0, &count)
        }
    }
    if result == KERN_SUCCESS {
        let usedMB = Double(info.resident_size) / 1_048_576.0
        print("Memory: \(usedMB) MB")
    }
}
```

### os_signpost for Custom Profiling

```swift
import os

let perfLog = OSLog(subsystem: "com.myapp", category: "Performance")
let signpostID = OSSignpostID(log: perfLog)

// Mark intervals that appear in Instruments
os_signpost(.begin, log: perfLog, name: "SceneLoad", signpostID: signpostID)
// ... loading work ...
os_signpost(.end, log: perfLog, name: "SceneLoad", signpostID: signpostID)

// Mark events (points in time)
os_signpost(.event, log: perfLog, name: "DrawCallSpike", "count: %d", drawCallCount)
```

### MetricKit (Background Monitoring)

```swift
import MetricKit

class MetricsSubscriber: NSObject, MXMetricManagerSubscriber {
    func didReceive(_ payloads: [MXMetricPayload]) {
        for payload in payloads {
            // Analyze launch time, hang rate, memory, GPU time
            if let launchMetrics = payload.applicationLaunchMetrics {
                print("Resume time: \(launchMetrics.histogrammedResumeTime)")
            }
            if let gpuMetrics = payload.gpuMetrics {
                print("GPU time: \(gpuMetrics.cumulativeGPUTime)")
            }
        }
    }
}

// Register in app startup
let subscriber = MetricsSubscriber()
MXMetricManager.shared.add(subscriber)
```

---

## Key Optimization APIs

### AdaptiveResolutionComponent

Allows the system to dynamically adjust rendering resolution for an entity based on distance, gaze direction, and system load. Reduces GPU fill rate for content that does not need full resolution.

```swift
import RealityKit

// Opt in to adaptive resolution for an entity
entity.components.set(AdaptiveResolutionComponent())
```

| Behavior | Description |
|----------|-------------|
| System-managed | Resolution scales automatically; no manual tuning required |
| Distance-based | Farther entities rendered at lower resolution |
| Gaze-aware | Content outside foveal region may render at reduced resolution |
| Thermal-aware | System may lower resolution under thermal pressure |

### ModelDebugOptionsComponent

Enables visual debugging modes on a per-entity basis. Use during development to understand rendering characteristics.

```swift
import RealityKit

// Apply debug visualization to an entity
entity.components.set(ModelDebugOptionsComponent(
    visualizationMode: .lightingDiffuse
))

// Remove when done debugging
entity.components.remove(ModelDebugOptionsComponent.self)
```

| Visualization Mode | Shows |
|--------------------|-------|
| `.none` | Normal rendering (default) |
| `.baseColor` | Base color / albedo only, no lighting |
| `.normal` | Surface normals as RGB colors |
| `.textureCoordinates` | UV coordinates as colors |
| `.lightingDiffuse` | Diffuse lighting contribution only |
| `.finalColor` | Final composited color |

### Entity Visibility & Lifecycle APIs

| API | Use | Performance Impact |
|-----|-----|--------------------|
| `entity.isEnabled = false` | Hide entity, keep in scene graph | Still iterated by some ECS systems; overhead for large subtrees |
| `entity.removeFromParent()` | Remove from scene entirely | Best for large subtrees; entity must be re-added to show again |
| `entity.clone(recursive: true)` | Clone entity tree sharing mesh/material data | Enables GPU instancing; much cheaper than loading a new copy |
| `Entity(named:in:)` async | Async asset loading | Non-blocking; always prefer over synchronous `Entity.load` |
| `entity.components.set(OpacityComponent(opacity:))` | Fade entity | Cheaper than SwiftUI `.opacity()` for 3D content |

### MeshResource Generation (Primitives)

Use generated primitives instead of imported meshes for simple shapes -- cheaper to create and render.

| API | Geometry |
|-----|----------|
| `MeshResource.generateBox(size:)` | Box / cube |
| `MeshResource.generateSphere(radius:)` | Sphere |
| `MeshResource.generatePlane(width:depth:)` | Flat plane |
| `MeshResource.generateCylinder(height:radius:)` | Cylinder |
| `MeshResource.generateCone(height:radius:)` | Cone |
| `MeshResource.generateText(_:)` | 3D extruded text |

### ShapeResource (Collision Primitives)

| API | Cost | Accuracy | Use Case |
|-----|------|----------|----------|
| `ShapeResource.generateBox(size:)` | Cheapest | Low | Box-like objects |
| `ShapeResource.generateSphere(radius:)` | Cheapest | Low | Round objects |
| `ShapeResource.generateCapsule(height:radius:)` | Cheap | Medium | Character / elongated shapes |
| `ShapeResource.generateConvex(from:)` | Medium | Medium-High | Irregular but convex objects |
| `entity.generateCollisionShapes(recursive:)` | Expensive | Exact | Avoid in production; use only for debugging |

---

## RealityKit Statistics in Reality Composer Pro

### Statistics Panel Metrics

Access via Reality Composer Pro menu: **Editor > Show Statistics** (or the statistics icon in the viewport toolbar).

| Metric | Description | What to Watch For |
|--------|-------------|-------------------|
| Polygon Count | Total triangles in the scene | Keep within budget; use LODs for distant objects |
| Draw Calls | Number of render draw calls | < 250 (shared space) / < 500 (full space) |
| Texture Memory | Total GPU memory used by textures | Use ASTC compression, mipmaps, smallest acceptable resolution |
| Entity Count | Number of active entities | Each entity has ECS iteration overhead; minimize |
| Material Count | Number of unique materials | Fewer unique materials = better draw call batching |
| Mesh Count | Number of unique mesh resources | Share via cloning/instancing to reduce count |
| Vertex Count | Total vertices across all meshes | Strip unused vertex attributes (tangent, color) if not needed |

### Asset Inspector (Per-Asset Detail)

| Field | Description |
|-------|-------------|
| Polygon count | Triangles for the selected mesh |
| Texture dimensions | Width x height of each texture map |
| Texture format | Compression type (ASTC, uncompressed, etc.) |
| Material type | PBR, Unlit, ShaderGraph, etc. |
| Bounding box | Spatial extents of the asset |

### Runtime Statistics Overlay

```swift
// For ARView-based apps
arView.debugOptions = [.showStatistics]
// Displays: FPS, draw calls, triangle count, entity count
```

---

## Thermal Management APIs

### Core API Surface

| API / Property | Type | Description |
|---------------|------|-------------|
| `ProcessInfo.processInfo.thermalState` | `ProcessInfo.ThermalState` | Current thermal state (read-only, poll or observe) |
| `ProcessInfo.thermalStateDidChangeNotification` | `Notification.Name` | Posted on main queue when thermal state transitions |

### Thermal States Reference

| State | Raw Value | Temperature | Recommended Action |
|-------|-----------|-------------|-------------------|
| `.nominal` | 0 | Normal | Full quality; all effects enabled |
| `.fair` | 1 | Slightly elevated | Reduce non-essential effects; begin monitoring |
| `.serious` | 2 | High | Significantly reduce workload; lower quality |
| `.critical` | 3 | Throttling imminent | Minimal rendering; disable all non-essential systems |

### Adaptive Quality Matrix by Thermal State

| Subsystem | `.nominal` | `.fair` | `.serious` | `.critical` |
|-----------|-----------|---------|------------|-------------|
| Particles | Full birth rate, full count | Reduce birth rate 25% | Reduce 50%, lower max count | Disable all particles |
| LOD Bias | 0 (highest detail) | +1 | +2 | +3 (lowest detail) |
| Post-effects | All enabled | All enabled | Disable non-essential (blur, bloom) | All disabled |
| Physics | Full simulation | Full simulation | Reduce active body count | Sleep all non-essential |
| Animations | All active | All active | Pause non-visible | Essential only |
| Texture quality | Full resolution | Full resolution | Reduce mip bias | Force lowest mip |
| Entity culling | Normal distance | Normal distance | Aggressive cull distance | Maximum cull distance |

---

## Material Cost Comparison

| Material Type | Relative Cost | Lighting | Textures | Use Case |
|---------------|--------------|----------|----------|----------|
| `UnlitMaterial` | Lowest | None | 1 (color) | UI elements, emissive surfaces, flat-shaded |
| `SimpleMaterial` | Low | Basic | 1-2 | Simple objects, prototyping |
| `PhysicallyBasedMaterial` | High | Full PBR | 4-6 (base color, normal, roughness, metallic, AO, emissive) | Realistic objects |
| `ShaderGraphMaterial` | Variable | Custom | Variable | Custom effects, depends on graph complexity |
| Glass material (SwiftUI) | System-optimized | Special | N/A | `.regularMaterial`, `.thinMaterial`, `.ultraThinMaterial` |

---

## Collision Shape Cost Comparison

| Shape Type | Relative Cost | Accuracy | API |
|------------|--------------|----------|-----|
| Box | Lowest | Low | `ShapeResource.generateBox(size:)` |
| Sphere | Lowest | Low | `ShapeResource.generateSphere(radius:)` |
| Capsule | Low | Medium | `ShapeResource.generateCapsule(height:radius:)` |
| Convex Hull | Medium | Medium-High | `ShapeResource.generateConvex(from:)` |
| Mesh-based | Highest | Exact | `generateCollisionShapes(recursive:)` |

---

## SwiftUI Modifier Cost (visionOS Context)

| Modifier | Cost Impact | Notes |
|----------|------------|-------|
| `.opacity()` | High | Forces separate compositing layer |
| `.blur(radius:)` | Very High | Cost scales with radius; multiplicative when stacked |
| `.shadow()` | Medium-High | Additional render pass |
| `.background(.regularMaterial)` | Medium | System-optimized glass effect |
| `.background(Color.red)` | Low | Simple fill |
| `.clipShape()` | Low-Medium | Adds clipping mask |
| `.mask()` | Medium | Additional compositing |
| `.drawingGroup()` | Special | Flattens view tree into Metal texture; can help or hurt |
| `.compositingGroup()` | Special | Groups effects for correct compositing order |

---

## Optimization Checklist

### Mesh Optimization
- [ ] Using LODs -- multiple mesh resolutions, switch by distance
- [ ] Stripped unused vertex attributes (tangent, color if not needed)
- [ ] Using generated primitives (`MeshResource.generateBox/Sphere`) for simple shapes
- [ ] Entity hierarchies flattened; pre-computed world transforms
- [ ] Static meshes merged in Reality Composer Pro
- [ ] Triangle count budgeted per entity and monitored in RealityKit Trace

### Material Optimization
- [ ] Using cheapest viable material type (`Unlit` > `Simple` > `PBR`)
- [ ] Materials consolidated; fewer unique materials = better batching
- [ ] Texture atlases used to share materials across entities
- [ ] Textures ASTC compressed with mipmaps enabled
- [ ] Texture resolution minimized (512-1024 for most; rarely 2048+)
- [ ] Procedural shaders replaced with baked textures where possible
- [ ] Stereoscopic cost accounted for (shaders run 2x, one per eye)

### Animation Optimization
- [ ] Preferring transform animations (translate, rotate, scale) -- cheapest
- [ ] Skeletal bone count limited (< 100 per character)
- [ ] Blend shape count minimized
- [ ] Off-screen animations paused (disable animation components)
- [ ] Continuous animations moved from SwiftUI to RealityKit Systems
- [ ] No `TimelineView` / `Canvas` continuous rendering in windows

### Collision Optimization
- [ ] Using primitive shapes (box, sphere, capsule) -- not mesh-based
- [ ] `generateConvex` used sparingly; only when primitives insufficient
- [ ] `generateCollisionShapes(recursive:)` not used in production
- [ ] Collision group filtering enabled to reduce broadphase pair checks
- [ ] Active dynamic physics bodies minimized
- [ ] Static/resting bodies allowed to sleep; not woken unnecessarily

### Particle Optimization
- [ ] Total particle count kept low across all emitters
- [ ] Particle textures small and ASTC compressed
- [ ] Transparency overlap minimized (transparent particles compound overdraw)
- [ ] Emitter count reduced (each emitter has CPU overhead)
- [ ] Birth rate lowered; lifetime shortened for fewer simultaneous particles
- [ ] Size vs count balanced (larger = more fill rate; smaller = more draw overhead)
- [ ] Particles adapt to thermal state (reduce or disable under pressure)

### UI / SwiftUI Optimization
- [ ] Overdraw minimized; no stacking of transparent layers
- [ ] Using system materials (`.regularMaterial`) over custom transparencies
- [ ] `.opacity()` and `.blur()` modifiers used sparingly
- [ ] Views decomposed into small subviews for fine-grained SwiftUI diffing
- [ ] Using `@Observable` instead of `@ObservedObject` where applicable
- [ ] Using `LazyVStack`/`LazyHStack` for scrollable content
- [ ] No heavy computation in view `body` -- offloaded to `.task` or background
- [ ] `Self._printChanges()` used to identify unnecessary re-evaluations
- [ ] Ornaments kept simple with minimal effects
- [ ] Dynamic content scaling verified -- UI legible at reduced resolution

### System Health
- [ ] Thermal state monitored via `ProcessInfo.thermalStateDidChangeNotification`
- [ ] Quality adapted progressively across thermal states
- [ ] Memory footprint minimized; unused assets unloaded
- [ ] Launch time < 2s to first frame, < 3s to interactive
- [ ] Profiled on device (Apple Vision Pro), not just simulator
- [ ] RealityKit Trace used regularly during development
- [ ] No main thread hangs > 250ms
- [ ] Memory tested under pressure (background/foreground cycling)
- [ ] Allocations instrument run to check for leaks
- [ ] Tested with other apps running in shared space
- [ ] Metal System Trace used for GPU bottleneck analysis

---

## Quick Reference: Cost Hierarchy

### Rendering Cost (Low to High)

```
Static opaque UI < Static glass material < Animated UI < Continuous Canvas/TimelineView
UnlitMaterial < SimpleMaterial < PhysicallyBasedMaterial < Complex ShaderGraphMaterial
Box collision < Sphere collision < Capsule collision < Convex collision < Mesh collision
Transform animation < Skeletal animation < Blend shape animation
```

### Memory Cost (Low to High)

```
Generated primitive mesh < Optimized imported mesh < Unoptimized imported mesh
ASTC compressed texture < BC compressed texture < Uncompressed texture
64x64 texture < 256x256 < 512x512 < 1024x1024 < 2048x2048 < 4096x4096
```

### CPU Cost Per Frame (Low to High)

```
Static entity < Animated entity < Physics body < Complex ECS system
Cached/cloned entity < Freshly loaded entity
isEnabled=false (still iterated) < removeFromParent() (fully removed)
```
