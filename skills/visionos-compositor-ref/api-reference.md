# API Reference

## 3. LayerRenderer

The core rendering interface. Provides GPU device, command queue, and frame access.

```swift
class LayerRenderer: NSObject
```

### 3.1 Properties

| Property | Type | Description |
|----------|------|-------------|
| `device` | `any MTLDevice` | GPU device for drawing |
| `commandQueue` | `any MTL4CommandQueue` | Command queue |
| `configuration` | `LayerRenderer.Configuration` | Current config |
| `properties` | `LayerRenderer.Properties` | View count, texture topology |
| `state` | `LayerRenderer.State` | Paused / running / invalidated |
| `renderQuality` | `LayerRenderer.RenderQuality` | Current quality level |
| `minimumFrameRepeatCount` | `Int32` | Extra frames showing same content |
| `onSpatialEvent` | `(SpatialEventCollection) -> Void` | Input callback |

### 3.2 Methods

```swift
func waitUntilRunning()                        // Block until layer leaves paused state
func queryNextFrame() -> LayerRenderer.Frame?  // Get next frame for drawing
```

---

## 4. LayerRenderer.State

```swift
enum State: UInt32 {
    case paused       // Not visible; system confirming user intent
    case running      // Visible, ready to draw
    case invalidated  // Scene dismissed, exit render loop
}
```

---

## 5. LayerRenderer.Layout

```swift
enum Layout: UInt32 {
    case dedicated   // Separate texture per view (separate render passes)
    case shared      // Single texture for all views
    case layered     // Single 2DArray texture, one slice per view (single render pass)
}
```

**Preferred:** `.layered` -- single render pass with `renderTargetArrayLength`.

---

## 6. LayerRenderer.Configuration

All configurable properties (passed as `inout` in `makeConfiguration`):

| Property | Type | Default Info |
|----------|------|-------------|
| `colorFormat` | `MTLPixelFormat` | `.rgba16Float` recommended for HDR |
| `colorUsage` | `MTLTextureUsage` | Usage flags for color textures |
| `depthFormat` | `MTLPixelFormat` | `.depth32Float` typical |
| `depthUsage` | `MTLTextureUsage` | Usage flags for depth textures |
| `defaultDepthRange` | `SIMD2<Float>` | Far/near clipping distances |
| `layout` | `LayerRenderer.Layout` | `.layered` preferred |
| `isFoveationEnabled` | `Bool` | Variable rasterization rates |
| `generateFlippedRasterizationRateMaps` | `Bool` | Y-axis flipped rate maps |
| `drawableRenderContextStencilFormat` | `MTLPixelFormat` | For progressive immersion |
| `drawableRenderContextRasterSampleCount` | `Int` | MSAA sample count |
| `maxRenderQuality` | `LayerRenderer.RenderQuality` | Quality ceiling |
| `supportsMTL4` | `Bool` | Metal 4 support toggle |

---

## 7. LayerRenderer.Capabilities

Query device capabilities before configuring:

```swift
var supportsFoveation: Bool
var defaultRenderQuality: LayerRenderer.RenderQuality
var supportedMinimumNearPlaneDistance: Float         // Meters
var supportedDepthFormats: [MTLPixelFormat]

func supportedColorFormats(options: SupportedColorFormatsOptions) -> [MTLPixelFormat]
func supportedLayouts(options: SupportedLayoutsOptions) -> [LayerRenderer.Layout]
```

---

## 8. Frame Lifecycle

### 8.1 LayerRenderer.Frame

```swift
struct Frame {
    var frameIndex: LayerFrameIndex

    func predictTiming() -> LayerRenderer.Frame.Timing?
    func startUpdate()
    func endUpdate()
    func startSubmission()
    func endSubmission()
    func queryDrawables() -> [LayerRenderer.Drawable]
}
```

### 8.2 Frame.Timing

| Property | Type | Description |
|----------|------|-------------|
| `optimalInputTime` | `LayerRenderer.Clock.Instant` | When to start submission |
| `renderingDeadline` | `LayerRenderer.Clock.Instant` | Hard deadline for GPU work |
| `presentationTime` | `LayerRenderer.Clock.Instant` | When system displays frame |
| `trackableAnchorTime` | `LayerRenderer.Clock.Instant` | Trackable content sync |

### 8.3 Two-Phase Processing

```
queryNextFrame → predictTiming → startUpdate → [position-independent work] → endUpdate
                                                                                  ↓
                              wait(until: optimalInputTime) ← ← ← ← ← ← ← ← ← ←
                                                                                  ↓
                              startSubmission → queryDrawables → [render] → encodePresent → endSubmission
```

**Update phase:** Game logic, physics, animation -- no device pose needed.
**Submission phase:** Pose-dependent rendering with latest ARKit anchor.

---

## 10. LayerRenderer.Clock

Conforms to Swift Concurrency `Clock`. Used for frame timing synchronization.

```swift
struct Clock: Swift.Clock, Sendable {
    init()
    func wait(until: LayerRenderer.Clock.Instant, tolerance: Duration?)
}
```

---

## 13. ARKit Integration

```swift
let session = ARKitSession()
let worldTracking = WorldTrackingProvider()
try await session.run([worldTracking])

// In render loop -- query device anchor at presentation time
func getDeviceAnchor(timing: LayerRenderer.Frame.Timing) -> DeviceAnchor? {
    let presentationTime = LayerRenderer.Clock().convert(
        timing.presentationTime, to: .continuous
    )
    return worldTracking.queryDeviceAnchor(atTimestamp: presentationTime)
}
```

If no device anchor is set on a drawable, the system cannot perform automatic reprojection correction.

---

## 14. Spatial Event Handling

```swift
layerRenderer.onSpatialEvent = { eventCollection in
    for event in eventCollection {
        // event.kind, event.location3D, event.phase, etc.
        handleSpatialEvent(event)
    }
}
```

**Important:** Events arrive on the main thread. Render loop runs on a dedicated thread. Use locks/synchronization for shared data.

---

## 16. Progressive Immersion (Passthrough Blending)

Uses `RenderContext` with stencil masking:

```swift
let renderContext = drawable.addRenderContext(commandBuffer: commandBuffer)

// In render pass:
renderContext.drawMaskOnStencilAttachment(commandEncoder: encoder, value: 1)
// Render your content...
renderContext.endEncoding(commandEncoder: encoder)
```

---

## 17. Foveated Rendering

```swift
// Check support
guard capabilities.supportsFoveation else { return }

// Enable in configuration
configuration.isFoveationEnabled = true
configuration.generateFlippedRasterizationRateMaps = true  // If needed

// Use rate maps in render pass
if let rateMap = drawable.rasterizationRateMaps.first {
    passDescriptor.rasterizationRateMap = rateMap
}
```

Foveated rendering uses variable rasterization rates -- higher resolution where the user is looking, lower at periphery.

---

## 18. LayerRenderer.Properties

Pre-compute rendering setup before `LayerRenderer` is available:

```swift
let props = try LayerRenderer.Properties(configuration: configuration)
let viewCount = props.viewCount                    // 2 for stereo
let topologies = props.textureTopologies           // Texture organization
```

---

## 20. C API Functions (Key Subset)

### Frame Management

| Function | Description |
|----------|-------------|
| `cp_layer_renderer_query_next_frame()` | Query next frame |
| `cp_frame_predict_timing()` | Predict timing |
| `cp_frame_start_update()` / `cp_frame_end_update()` | Update phase |
| `cp_frame_start_submission()` / `cp_frame_end_submission()` | Submission phase |
| `cp_frame_query_drawables()` | Get drawable array |

### Drawable Access

| Function | Description |
|----------|-------------|
| `cp_drawable_get_color_texture()` | Color texture |
| `cp_drawable_get_depth_texture()` | Depth texture |
| `cp_drawable_get_view_count()` / `cp_drawable_get_view()` | Views |
| `cp_drawable_get_depth_range()` | Near/far planes |
| `cp_drawable_get_rasterization_rate_map()` | Foveation map |
| `cp_drawable_set_ar_device_anchor()` | Set ARKit anchor |
| `cp_drawable_encode_present()` | Encode present |

### Timing

| Function | Description |
|----------|-------------|
| `cp_frame_timing_get_optimal_input_time()` | When to start submission |
| `cp_frame_timing_get_presentation_time()` | Display time |
| `cp_time_wait_until()` | Block until time |
| `cp_time_to_cf_time_interval()` | Convert to CFTimeInterval |

---
