# Examples & Patterns

## 1. CompositorLayer

Entry point for Metal rendering in an ImmersiveSpace.

```swift
@MainActor struct CompositorLayer: ImmersiveSpaceContent
```

### 1.1 Initialization

```swift
init(configuration: any CompositorLayerConfiguration,
     renderer: (LayerRenderer) -> Void)
```

### 1.2 App Structure

```swift
@main
struct MyApp: App {
    var body: some Scene {
        ImmersiveSpace(id: "MetalContent") {
            CompositorLayer(configuration: MyConfiguration()) { layerRenderer in
                Task(executorPreference: RendererTaskExecutor.shared) {
                    let engine = MyEngine(layerRenderer)
                    engine.renderLoop()
                }
            }
        }
    }
}
```

**Important:** Do NOT add `.immersionStyle()` to spaces containing `CompositorLayer` -- the system auto-configures as fully immersive.

---

## 2. CompositorLayerConfiguration

```swift
@MainActor protocol CompositorLayerConfiguration {
    func makeConfiguration(
        capabilities: LayerRenderer.Capabilities,
        configuration: inout LayerRenderer.Configuration
    )
}
```

### 2.1 Typical Implementation

```swift
struct MyConfiguration: CompositorLayerConfiguration {
    func makeConfiguration(
        capabilities: LayerRenderer.Capabilities,
        configuration: inout LayerRenderer.Configuration
    ) {
        let supportsFoveation = capabilities.supportsFoveation
        let supportedLayouts = capabilities.supportedLayouts(
            options: supportsFoveation ? [.foveationEnabled] : []
        )

        configuration.layout = supportedLayouts.contains(.layered) ? .layered : .dedicated
        configuration.isFoveationEnabled = supportsFoveation
        configuration.colorFormat = .rgba16Float      // HDR
        configuration.depthFormat = .depth32Float
    }
}
```

### 2.2 Default Configuration

```swift
CompositorLayer(configuration: .default) { layerRenderer in ... }
```

---

## 9. LayerRenderer.Drawable

### 9.1 Texture Properties

```swift
var colorTextures: [any MTLTexture]
var depthTextures: [any MTLTexture]
var rasterizationRateMaps: [any MTLRasterizationRateMap]   // Foveation
var flippedRasterizationRateMaps: [any MTLRasterizationRateMap]
```

### 9.2 Spatial Properties

```swift
var views: [LayerRenderer.Drawable.View]
var depthRange: simd_float2                   // [far, near] in meters
var deviceAnchor: DeviceAnchor?               // ARKit device position
var target: LayerRenderer.Drawable.Target
var state: LayerRenderer.Drawable.State
var isContentCaptureProtected: Bool
```

### 9.3 Key Methods

```swift
func computeProjection(convention: AxisDirectionConvention, viewIndex: Int) -> matrix_float4x4
func encodePresent(commandBuffer: MTLCommandBuffer)   // Metal 3
func encodePresent()                                   // Metal 4
func addRenderContext(commandBuffer: MTLCommandBuffer) -> LayerRenderer.Drawable.RenderContext
```

### 9.4 Drawable.View

```swift
struct View {
    var textureMap: LayerRenderer.Drawable.View.TextureMap
    var transform: simd_float4x4    // Device space → eye position
    var tangents: simd_float4       // Frustum tangent values
}
```

---

## 11. Render Loop Pattern (Swift)

```swift
func renderLoop() {
    setupPipeline()

    while true {
        switch layerRenderer.state {
        case .paused:
            layerRenderer.waitUntilRunning()
        case .running:
            renderFrame()
        case .invalidated:
            return  // Exit loop
        @unknown default:
            return
        }
    }
}

func renderFrame() {
    guard let frame = layerRenderer.queryNextFrame() else { return }
    guard let timing = frame.predictTiming() else { return }

    // Phase 1: Update (position-independent)
    frame.startUpdate()
    updateGameLogic(timing: timing)
    frame.endUpdate()

    // Wait for optimal input time
    let clock = LayerRenderer.Clock()
    try? clock.wait(until: timing.optimalInputTime)

    // Phase 2: Submission (pose-dependent)
    frame.startSubmission()
    let drawables = frame.queryDrawables()
    for drawable in drawables {
        renderDrawable(drawable, frame: frame)
    }
    frame.endSubmission()
}
```

---

## 12. Stereoscopic Rendering

### 12.1 Layered Layout (Preferred)

Single render pass with `renderTargetArrayLength`:

```swift
let pass = MTLRenderPassDescriptor()
pass.colorAttachments[0].texture = drawable.colorTextures[0]
pass.colorAttachments[0].storeAction = .store
pass.depthAttachment.texture = drawable.depthTextures[0]
pass.depthAttachment.storeAction = .store
pass.renderTargetArrayLength = drawable.views.count  // 2 for stereo
if let rateMap = drawable.rasterizationRateMaps.first {
    pass.rasterizationRateMap = rateMap
}
```

Use `[[render_target_array_index]]` in vertex shader to select eye.

### 12.2 Per-Eye Uniforms

```swift
for (viewIndex, view) in drawable.views.enumerated() {
    let projection = drawable.computeProjection(convention: .rightUpBack, viewIndex: viewIndex)
    let cameraTransform = simd_mul(deviceAnchor.originFromAnchorTransform, view.transform)
    uniforms[viewIndex].viewMatrix = simd_inverse(cameraTransform)
    uniforms[viewIndex].projectionMatrix = projection
}
```

---

## 19. Key Architectural Patterns

1. **Triple buffering:** Use `MaxBuffersInFlight = 3` for uniform buffers to avoid GPU stalls
2. **Reverse-Z depth:** Projection uses reverse-Z (near = 1.0, far = 0.0) for better precision
3. **Late-latching:** Query device anchor at `optimalInputTime` for minimal latency
4. **Pre-visibility setup:** Load shaders, textures, pipeline state before scene becomes visible
5. **Stereo instanced rendering:** With `.layered` layout, render both eyes in one pass via `[[render_target_array_index]]`

---

## 20. C/C++ Engine Integration (WWDC23-10089)

Source: [Discover Metal for immersive apps](https://developer.apple.com/videos/play/wwdc2023/10089/)

### 20.1 C/C++ Render Engine with CompositorLayer

CompositorServices supports bridging to C/C++ rendering engines:

```swift
@main
struct MyApp: App {
    var body: some Scene {
        ImmersiveSpace {
            CompositorLayer(configuration: MyConfiguration()) { layerRenderer in
                // Create C engine, passing LayerRenderer
                let engine = my_engine_create(layerRenderer)

                // Dedicated render thread (never render on main)
                let renderThread = Thread {
                    my_engine_render_loop(engine)
                }
                renderThread.name = "Render Thread"
                renderThread.start()

                // Spatial events arrive on main thread
                layerRenderer.onSpatialEvent = { eventCollection in
                    var events = eventCollection.map { my_spatial_event($0) }
                    my_engine_push_spatial_events(engine, &events, events.count)
                }
            }
        }
        .upperLimbVisibility(.hidden) // Hide real hands when rendering virtual ones
    }
}
```

### 20.2 Spatial Event Thread Safety

Events are delivered on main thread but consumed on render thread. Use lock:

```c
// Push events from main thread
void my_engine_push_spatial_events(my_engine *engine,
                                   my_spatial_event *events,
                                   size_t count) {
    os_unfair_lock_lock(&engine->input_event_lock);
    // Copy events into internal queue
    os_unfair_lock_unlock(&engine->input_event_lock);
}

// Pop events on render thread
my_input_state my_engine_gather_inputs(my_engine *engine,
                                       cp_frame_timing_t timing) {
    my_input_state state = my_input_state_create();

    os_unfair_lock_lock(&engine->input_event_lock);
    state.current_pinch_collection = my_engine_pop_spatial_events(engine);
    os_unfair_lock_unlock(&engine->input_event_lock);

    // Hand tracking (no lock needed -- thread-safe API)
    ar_hand_tracking_provider_get_latest_anchors(
        engine->hand_tracking_provider,
        state.left_hand,
        state.right_hand
    );
    return state;
}
```

### 20.3 C Render Loop with Frame Phases

```c
void my_engine_render_loop(my_engine *engine) {
    my_engine_setup_render_pipeline(engine);

    bool is_rendering = true;
    while (is_rendering) @autoreleasepool {
        switch (cp_layer_renderer_get_state(engine->layer_renderer)) {
            case cp_layer_renderer_state_paused:
                cp_layer_renderer_wait_until_running(engine->layer_renderer);
                break;
            case cp_layer_renderer_state_running:
                my_engine_render_new_frame(engine);
                break;
            case cp_layer_renderer_state_invalidated:
                is_rendering = false;
                break;
        }
    }
    my_engine_invalidate(engine);
}

void my_engine_render_new_frame(my_engine *engine) {
    cp_frame_t frame = cp_layer_renderer_query_next_frame(engine->layer_renderer);
    if (frame == nullptr) return;

    cp_frame_timing_t timing = cp_frame_predict_timing(frame);
    if (timing == nullptr) return;

    // UPDATE SECTION (position-independent work)
    cp_frame_start_update(frame);
    my_input_state input = my_engine_gather_inputs(engine, timing);
    my_engine_update_frame(engine, timing, input);
    cp_frame_end_update(frame);

    // Wait for optimal input time (minimizes latency)
    cp_time_wait_until(cp_frame_timing_get_optimal_input_time(timing));

    // SUBMISSION SECTION (pose-dependent work)
    cp_frame_start_submission(frame);
    cp_drawable_t drawable = cp_frame_query_drawable(frame);
    if (drawable == nullptr) return;

    cp_frame_timing_t final_timing = cp_drawable_get_frame_timing(drawable);
    ar_pose_t pose = my_engine_get_ar_pose(engine, final_timing);
    cp_drawable_set_ar_pose(drawable, pose);

    my_engine_draw_and_submit_frame(engine, frame, drawable);
    cp_frame_end_submission(frame);
}
```

### 20.4 Spatial Event Properties

| Property | Description |
|----------|-------------|
| `phase` | `.active`, `.ended`, `.cancelled` |
| `selectionRay` | Ray determining which scene content was focused |
| `manipulatorPose` | Updated pinch pose each frame during gesture |

### 20.5 Info.plist for Immersive-Only Apps

To launch directly into immersive mode (skip window):

```xml
<key>UIApplicationPreferredDefaultSceneSessionRole</key>
<string>CPSceneSessionRoleImmersiveSpaceApplication</string>
```

### 20.6 Frame Timing Diagram

```
←─── Update Section ───→←─── Wait ───→←─── Submission Section ───→
                                ↑                    ↑                    ↑
                         Optimal Input Time    Rendering Deadline   Presentation Time
```

- **Update Section**: Animations, game logic, non-latency-critical input
- **Optimal Input Time**: Best moment to query device pose (minimum latency)
- **Submission Section**: Query drawable, set AR pose, render, submit GPU work
- **Rendering Deadline**: CPU/GPU work must complete before this
- **Presentation Time**: Frame displayed to user

---

## 21. Metal Rendering for Immersive Apps (visionOS 26) -- WWDC25-294

Source: [What's new in Metal rendering for immersive apps](https://developer.apple.com/videos/play/wwdc2025/294/)

### 21.1 New Render Loop: queryDrawables()

Replaces single `queryDrawable()` — returns an array (1 for display, 2 when recording with RCP):

```swift
func renderFrame(with scene: MyScene) {
    guard let frame = layerRenderer.queryNextFrame() else { return }

    frame.startUpdate()
    scene.performFrameIndependentUpdates()
    frame.endUpdate()

    let drawables = frame.queryDrawables()
    guard !drawables.isEmpty else { return }

    guard let timing = frame.predictTiming() else { return }
    LayerRenderer.Clock().wait(until: timing.optimalInputTime)
    frame.startSubmission()
    for drawable in drawables {
        scene.render(to: drawable)
    }
    frame.endSubmission()
}
```

Drawable `.target` property: `.builtIn` (Vision Pro display) or `.capture` (RCP recording).

### 21.2 Hover Effects for Metal Apps

Configure tracking areas texture, register interactive objects, render values in fragment shader:

```swift
// Layer configuration
struct MyConfiguration: CompositorLayerConfiguration {
    func makeConfiguration(capabilities: LayerRenderer.Capabilities,
                           configuration: inout LayerRenderer.Configuration) {
        let trackingAreasFormat: MTLPixelFormat = .r8Uint
        if capabilities.supportedTrackingAreasFormats.contains(trackingAreasFormat) {
            configuration.trackingAreasFormat = trackingAreasFormat
        }
    }
}
```

```swift
// Object render with tracking areas
func render(drawable: Drawable, renderEncoder: MTLRenderCommandEncoder) {
    var renderValue: LayerRenderer.Drawable.TrackingArea.RenderValue? = nil
    if self.isInteractive {
        let trackingArea = drawable.addTrackingArea(identifier: self.identifier)
        if self.usesHoverEffect {
            trackingArea.addHoverEffect(.automatic)
        }
        renderValue = trackingArea.renderValue
    }
    self.draw(with: renderEncoder, trackingAreaRenderValue: renderValue)
}
```

```metal
// Fragment shader with tracking area output
struct FragmentOut {
    float4 color [[color(0)]];
    uint16_t trackingAreaRenderValue [[color(1)]];
};

fragment FragmentOut fragmentShader(/* ... */) {
    return FragmentOut {
        float4(outColor, 1.0),
        uniforms.trackingAreaRenderValue
    };
}
```

### 21.3 Spatial Event with Tracking Area Identifier

```swift
func processEvent(_ event: SpatialEventCollection.Event) {
    let object = scene.objects.first {
        $0.identifier == event.trackingAreaIdentifier
    }
    if let object { object.performAction() }
}
```

### 21.4 MSAA with Tracking Areas

Cannot resolve tracking areas texture the same way as color. Use custom tile resolver with `dontCare` store option — choose the render value appearing most frequently in the MSAA sampling window.

### 21.5 Dynamic Render Quality

Control foveated rendering quality at runtime:

```swift
// Define quality constants
extension MyScene {
    struct Constants {
        static let menuRenderQuality: LayerRenderer.RenderQuality = .init(0.8)
        static let worldRenderQuality: LayerRenderer.RenderQuality = .init(0.6)
        static var maxRenderQuality: LayerRenderer.RenderQuality { menuRenderQuality }
    }
}

// Layer configuration
func makeConfiguration(capabilities: LayerRenderer.Capabilities,
                       configuration: inout LayerRenderer.Configuration) {
    if configuration.isFoveationEnabled {
        configuration.maxRenderQuality = MyScene.Constants.maxRenderQuality
    }
}

// Runtime adjustment
func adjustRenderQuality(for scene: MyScene) {
    guard layerRenderer.configuration.isFoveationEnabled else { return }
    layerRenderer.renderQuality = scene.renderQuality
}
```

Higher quality → expanded high-relevance area → larger texture → more memory/power. Text/UI benefits from higher quality; complex 3D scenes may need lower quality.

### 21.6 Progressive Immersion with Stencil Masking

```swift
// Layer configuration
func makeConfiguration(capabilities: LayerRenderer.Capabilities,
                       configuration: inout LayerRenderer.Configuration) {
    if configuration.layout == .layered {
        let stencilFormat: MTLPixelFormat = .stencil8
        if capabilities.drawableRenderContextSupportedStencilFormats.contains(stencilFormat) {
            configuration.drawableRenderContextStencilFormat = stencilFormat
        }
        configuration.drawableRenderContextRasterSampleCount = 1
    }
}

// Render loop with portal stencil
let portalStencilValue: UInt8 = 200

func renderFrame(drawable: LayerRenderer.Drawable, commandBuffer: MTLCommandBuffer) {
    let drawableRenderContext = drawable.addRenderContext(commandBuffer: commandBuffer)
    let renderEncoder = configureRenderPass(commandBuffer: commandBuffer)
    drawableRenderContext.drawMaskOnStencilAttachment(commandEncoder: renderEncoder,
                                                      value: portalStencilValue)
    renderEncoder.setStencilReferenceValue(UInt32(portalStencilValue))
    scene.render(to: drawable, renderEncoder: renderEncoder)
    drawableRenderContext.endEncoding(commandEncoder: renderEncoder)
    drawable.encodePresent(commandBuffer: commandBuffer)
}
```

SwiftUI setup:

```swift
ImmersiveSpace(id: "MyImmersiveSpace") {
    CompositorLayer(configuration: MyConfiguration()) { @MainActor layerRenderer in
        Renderer.startRenderLoop(layerRenderer)
    }
}
.immersionStyle(selection: $immersionStyle, in: .progressive, .full)
```

### 21.7 macOS Spatial Rendering (Remote Immersive Space)

Use Mac GPU to render and stream immersive content directly to Vision Pro:

```swift
@main
struct MyImmersiveMacApp: App {
    @State var immersionStyle: ImmersionStyle = .full

    var body: some Scene {
        WindowGroup { MyAppContent() }

        RemoteImmersiveSpace(id: "MyRemoteImmersiveSpace") {
            MyCompositorContent()
        }
        .immersionStyle(selection: $immersionStyle, in: .full, .progressive)
    }
}

struct MyAppContent: View {
    @Environment(\.supportsRemoteScenes) private var supportsRemoteScenes
    @Environment(\.openImmersiveSpace) private var openImmersiveSpace
    @State private var spaceState: OpenImmersiveSpaceAction.Result?

    var body: some View {
        if !supportsRemoteScenes {
            Text("Remote SwiftUI scenes are not supported on this Mac.")
        } else if spaceState != nil {
            MySpaceStateView($spaceState)
        } else {
            Button("Open remote immersive space") {
                Task { spaceState = await openImmersiveSpace(id: "MyRemoteImmersiveSpace") }
            }
        }
    }
}

struct MyCompositorContent: CompositorContent {
    @Environment(\.remoteDeviceIdentifier) private var remoteDeviceIdentifier

    var body: some CompositorContent {
        CompositorLayer(configuration: MyConfiguration()) { @MainActor layerRenderer in
            guard let remoteDeviceIdentifier else { return }
            let arSession = ARKitSession(device: remoteDeviceIdentifier)
            Renderer.startRenderLoop(layerRenderer, arSession)
        }
    }
}
```

### 21.8 C Interop for macOS Spatial Rendering

```swift
// Swift side
let remoteDevice: ar_device_t = remoteDeviceIdentifier.cDevice
Renderer.start_rendering(layerRenderer, remoteDevice)
```

```c
// C side
void start_rendering(cp_layer_renderer_t layer_renderer, ar_device_t remoteDevice) {
    ar_session_t session = ar_session_create_with_device(remoteDevice);
    // ...
}
```

### 21.9 New APIs Summary

| API | Description |
|---|---|
| `frame.queryDrawables()` | Returns array of drawables (1 for display, 2 when recording) |
| `drawable.target` | `.builtIn` or `.capture` |
| `drawable.addTrackingArea(identifier:)` | Register interactive object |
| `trackingArea.addHoverEffect(.automatic)` | System hover effect |
| `trackingArea.renderValue` | Value to write in fragment shader |
| `event.trackingAreaIdentifier` | Nullable ID on spatial events |
| `configuration.trackingAreasFormat` | `.r8Uint` (supports 255 objects) |
| `LayerRenderer.RenderQuality` | `.init(Float)` — 0 to 1 |
| `configuration.maxRenderQuality` | Quality ceiling |
| `layerRenderer.renderQuality` | Runtime quality adjustment |
| `RemoteImmersiveSpace` | macOS scene type for Mac → Vision Pro |
| `\.supportsRemoteScenes` | Environment check for Mac capability |
| `\.remoteDeviceIdentifier` | Environment for ARKit session on Mac |
| `ARKitSession(device:)` | Init with remote device (macOS) |
| `CompositorContent` protocol | Content type for compositor layer |
| `drawable.addRenderContext(commandBuffer:)` | Progressive immersion stencil |
| `drawMaskOnStencilAttachment(commandEncoder:value:)` | Portal stencil mask |
| `configuration.drawableRenderContextStencilFormat` | Stencil format for progressive |

---
