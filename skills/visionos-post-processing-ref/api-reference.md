# Post-Processing Effects -- API Reference

Complete API signatures for all RealityKit post-processing types.

---

## PostProcessEffect (Protocol)

**Availability:** iOS 26.0+, iPadOS 26.0+, Mac Catalyst 26.0+, macOS 26.0+, tvOS 26.0+

**Declaration:**
```swift
protocol PostProcessEffect : Sendable
```

**Conformance:** `Sendable`, `SendableMetatype`

**Description:** Defines hooks for custom post-processing effects. RealityKit calls each method at a predefined time. Adopt this protocol in a custom object and apply it to your `RealityViewCameraContent` for fine-grained control over the render loop.

### Required Instance Methods

#### postProcess(context:)
```swift
func postProcess(context: borrowing PostProcessEffectContext<any MTLCommandBuffer>)
```
Called every frame after RealityKit renders the scene but before displaying it. You must encode to the output texture or the frame will not display.

#### prepare(for:)
```swift
func prepare(for: any MTLDevice)
```
Called once for initial Metal device setup. A default (empty) implementation is provided.

**Source:** https://developer.apple.com/documentation/realitykit/postprocesseffect

---

## PostProcessEffectContext\<CommandBuffer\> (Struct)

**Availability:** iOS 26.0+, iPadOS 26.0+, Mac Catalyst 26.0+, macOS 26.0+, tvOS 26.0+

**Declaration:**
```swift
struct PostProcessEffectContext<CommandBuffer>
```

**Generic Parameter:** `CommandBuffer` -- typically `any MTLCommandBuffer`

**Description:** Contains all data needed by a post-process effect method. Passed to `postProcess(context:)` every frame.

### Instance Properties

| Property | Type | Description |
|----------|------|-------------|
| `commandBuffer` | `CommandBuffer` | The Metal command buffer for encoding the frame |
| `device` | `any MTLDevice` | The Metal device where the scene renders |
| `projection` | `float4x4` | The projection matrix used to render the frame |
| `sourceColorTexture` | `any MTLTexture` | The rendered frame buffer (input) |
| `sourceDepthTexture` | `any MTLTexture` | The frame's depth buffer |
| `targetColorTexture` | `any MTLTexture` | The output texture for the modified frame buffer |
| `time` | `TimeInterval` | The scene's elapsed time |

**Source:** https://developer.apple.com/documentation/realitykit/postprocesseffectcontext

---

## ARView.PostProcessContext (Struct) -- Legacy API

**Availability:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 26.0+

**Declaration:**
```swift
struct PostProcessContext
```

**Description:** Passed to the `arView.renderCallbacks.postProcess` callback every frame.

### Initializer

```swift
init(_ device: any MTLDevice,
     _ commandBuffer: any MTLCommandBuffer,
     _ sourceColorTexture: any MTLTexture,
     _ sourceDepthTexture: any MTLTexture,
     _ targetColorTexture: any MTLTexture,
     _ projection: float4x4,
     _ time: TimeInterval)
```

### Instance Properties

| Property | Type | Description |
|----------|------|-------------|
| `commandBuffer` | `any MTLCommandBuffer` | The Metal command buffer for encoding the frame |
| `device` | `any MTLDevice` | The Metal device where the scene renders |
| `projection` | `float4x4` | The projection matrix used to render the frame |
| `sourceColorTexture` | `any MTLTexture` | The rendered frame buffer (input) |
| `sourceDepthTexture` | `any MTLTexture` | The frame's depth buffer |
| `targetColorTexture` | `any MTLTexture` | The output texture for the modified frame buffer |
| `time` | `TimeInterval` | The scene's elapsed time |

### Recommended Extension -- compatibleTargetTexture

```swift
extension RealityKit.ARView.PostProcessContext {
    var compatibleTargetTexture: MTLTexture! {
        if self.device.supportsFamily(.apple2) {
            return targetColorTexture
        } else {
            return targetColorTexture.makeTextureView(pixelFormat: .bgra8Unorm)!
        }
    }
}
```

**Source:** https://developer.apple.com/documentation/realitykit/arview/postprocesscontext

---

## RealityViewPostProcessEffect (Struct)

**Availability:** iOS 26.0+, iPadOS 26.0+, Mac Catalyst 26.0+, macOS 26.0+, tvOS 26.0+

**Declaration:**
```swift
struct RealityViewPostProcessEffect
```

**Conformance:** `Sendable`, `SendableMetatype`

**Description:** Enables or disables post-processing effects for all content a RealityView contains.

### Type Properties

#### none
```swift
static var none: RealityViewPostProcessEffect
```
A mode that does not apply post-processing effects.

### Type Methods

#### effect(_:)
```swift
static func effect<some PostProcessEffect>(_ effect: some PostProcessEffect) -> RealityViewPostProcessEffect
```
Accepts a conforming `PostProcessEffect` type for post-processing.

### Usage

```swift
// Enable
content.renderingEffects.customPostProcessing = .effect(MyEffect())

// Disable
content.renderingEffects.customPostProcessing = .none
```

**Source:** https://developer.apple.com/documentation/realitykit/realityviewpostprocesseffect

---

## RealityViewRenderingEffects (Struct)

**Availability:** iOS 18.0+, iPadOS 18.0+, Mac Catalyst 18.0+, macOS 15.0+, tvOS 26.0+

**Declaration:**
```swift
struct RealityViewRenderingEffects
```

**Conformance:** `Sendable`, `SendableMetatype`

**Description:** Enables and disables rendering effects for RealityKit content. Accessed via `content.renderingEffects` on a `RealityViewCameraContent`.

### Instance Properties

| Property | Type | Description | Availability |
|----------|------|-------------|--------------|
| `antialiasing` | `AntialiasingMode` | Smooths edges of virtual content | iOS 18.0+ |
| `cameraGrain` | `RealityViewRenderingEffectMode` | Image noise effect for virtual content | iOS 18.0+ |
| `customPostProcessing` | `RealityViewPostProcessEffect` | Custom post-processing effects configuration | iOS 26.0+ |
| `depthOfField` | `RealityViewRenderingEffectMode` | Depth of field effect for virtual content | iOS 18.0+ |
| `dynamicRange` | `RealityViewDynamicRange` | High dynamic range rendering for virtual content | iOS 18.0+ |
| `motionBlur` | `RealityViewRenderingEffectMode` | Motion blur effect for virtual content | iOS 18.0+ |

### Related Types

- `RealityViewRenderingEffectMode` -- Determines whether a rendering effect is enabled or disabled
- `AntialiasingMode` -- Rendering technique used to smooth edges
- `RealityViewDynamicRange` -- Options for HDR rendering

**Source:** https://developer.apple.com/documentation/realitykit/realityviewrenderingeffects

---

## ARView.RenderCallbacks (Struct) -- Legacy API

**Availability:** iOS 15.0+, macOS 12.0+

**Declaration:**
```swift
struct RenderCallbacks
```

**Description:** A container that holds the view's render callbacks.

### Key Properties

| Property | Type | Description |
|----------|------|-------------|
| `prepareWithDevice` | `((MTLDevice) -> Void)?` | Called once after RealityKit setup, before first render. Use for one-time setup (CIContext, pipeline states). |
| `postProcess` | `((ARView.PostProcessContext) -> Void)?` | Called every frame after rendering, before display. Set to `nil` to disable. |

### Usage

```swift
arView.renderCallbacks.prepareWithDevice = { device in
    // One-time Metal setup
}
arView.renderCallbacks.postProcess = { context in
    // Per-frame post-processing
}
// Disable:
arView.renderCallbacks.postProcess = nil
```

**Source:** https://developer.apple.com/documentation/realitykit/arview/rendercallbacks-swift.struct
