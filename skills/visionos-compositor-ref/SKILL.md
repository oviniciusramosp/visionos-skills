---
name: visionos-compositor-ref
description: >
  Comprehensive API reference for Compositor Services on visionOS. Covers CompositorLayer,
  LayerRenderer, Frame/Drawable lifecycle, Metal rendering pipeline, stereoscopic rendering,
  foveated rendering, LayerRenderer.Clock timing, texture layouts (dedicated/shared/layered),
  ARKit device anchor integration, spatial event handling, render loop state machine,
  projection matrices, C API functions, C/C++ engine integration (os_unfair_lock thread
  safety, spatial event bridging, dedicated render thread pattern), frame timing diagram
  (update section, optimal input time, submission section, rendering deadline, presentation
  time), Info.plist immersive-only configuration (CPSceneSessionRoleImmersiveSpaceApplication),
  upperLimbVisibility for hand passthrough control.
  visionOS 26: hover effects for Metal apps (tracking areas texture, .r8Uint format, fragment shader
  render values, MSAA tile resolver), dynamic render quality (LayerRenderer.RenderQuality, maxRenderQuality,
  runtime adjustment), macOS spatial rendering via RemoteImmersiveSpace (\.supportsRemoteScenes,
  \.remoteDeviceIdentifier, ARKitSession(device:), CompositorContent protocol), progressive immersion
  with stencil masking (drawableRenderContextStencilFormat, drawMaskOnStencilAttachment, portal stencil),
  queryDrawables() array (builtIn/capture targets), SpatialEventCollection.Event.trackingAreaIdentifier,
  CompositorContent protocol for SwiftUI-like compositor layer composition (WWDC25-290).
  Activate when working with Metal rendering, Compositor Services, custom render engines,
  LayerRenderer, fully immersive Metal experiences, C/C++ game engine porting, or low-level
  GPU rendering on visionOS.
user-invocable: true
---

# Compositor Services -- API Reference

Platform: visionOS 1.0+
Color space: P3 (all pixel values)

WWDC Sessions: 23-10089 "Discover Metal for immersive apps", 24-10092 "Render Metal with passthrough in visionOS", 23-10082 "Meet Compositor Services", 25-290 "Set the scene with SwiftUI in visionOS"

---

## 15. Dedicated Render Thread

Required for consistent frame timing:

```swift
final class RendererTaskExecutor: TaskExecutor {
    static let shared = RendererTaskExecutor()
    private let queue = DispatchQueue(label: "RenderThread", qos: .userInteractive)

    func enqueue(_ job: UnownedJob) {
        queue.async {
            job.runSynchronously(on: self.asUnownedSerialExecutor())
        }
    }

    nonisolated func asUnownedSerialExecutor() -> UnownedTaskExecutor {
        UnownedTaskExecutor(ordinary: self)
    }
}

// Usage in CompositorLayer
Task(executorPreference: RendererTaskExecutor.shared) {
    engine.renderLoop()
}
```

---

## 20. CompositorContent Protocol (visionOS 26) — WWDC25-290

Source: [Set the scene with SwiftUI in visionOS](https://developer.apple.com/videos/play/wwdc2025/290/)

New SwiftUI-like builder type for defining compositor layers:

### 20.1 Basic Usage

```swift
struct MyRenderer: CompositorContent {
    var body: some CompositorContent {
        CompositorLayer { layerRenderer in
            let engine = try await RenderEngine(layerRenderer)
            engine.renderLoop()
        }
    }
}

// Use in ImmersiveSpace
ImmersiveSpace {
    MyRenderer()
}
```

### 20.2 Benefits

- Brings SwiftUI composition model to CompositorLayer
- Access SwiftUI environment values within compositor content
- Combine multiple compositor layers with SwiftUI overlays
- Works with RemoteImmersiveSpace for Mac → Vision Pro streaming

---

## 21. Critical Rules

1. **Do NOT add `.immersionStyle()` to ImmersiveSpace with CompositorLayer** -- system auto-configures
2. **Always check `layerRenderer.state`** in render loop -- handle paused/invalidated
3. **Use dedicated render thread** via `TaskExecutor` -- never render on main thread
4. **Set device anchor on every drawable** -- without it, no reprojection correction
5. **Prefer `.layered` layout** -- single render pass for both eyes
6. **Use reverse-Z depth** for better floating-point precision
7. **Triple buffer uniforms** -- `MaxBuffersInFlight = 3`
8. **Wait for `optimalInputTime`** before submission -- reduces latency
9. **Update phase is position-independent** -- do not query device anchor during update
10. **Exit render loop on `.invalidated`** -- scene has been dismissed
11. **Spatial events arrive on main thread** -- synchronize with render thread
12. **Use `rgba16Float` color format** for HDR rendering on Apple Vision Pro


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
