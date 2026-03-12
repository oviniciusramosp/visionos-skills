---
name: visionos-swiftui-ref
description: >
  Comprehensive API reference for visionOS SwiftUI spatial computing APIs. Covers scene types
  (WindowGroup, Window, ImmersiveSpace), RealityView, volumes, ornaments, window management,
  Model3D, glass background effects, scene phases, coordinate conversion between SwiftUI/RealityKit/ARKit,
  platform-specific modifiers, observable entities, PresentationComponent, spatial layouts (depthAlignment,
  rotation3DLayout, onGeometryChange3D), window clipping margins, framework availability on visionOS
  (supported: SwiftUI, UIKit, RealityKit, ARKit, MapKit, Metal, AVKit; deprecated: Storyboards;
  unavailable: SpriteKit), RealityViewContent.convert coordinate helpers, gesture coordinate conversion,
  immersiveSpace coordinate space, Unified Coordinate Conversion API (visionOS 26),
  SpatialContainer, spatialOverlay, DepthAlignmentID/ViewDimensions3D custom depth alignment,
  Model3DAsset with AnimationPlaybackController (Observable), Entity.ConfigurationCatalog,
  realityViewLayoutBehavior (.flexible/.centered/.fixedSize), ViewAttachmentComponent inline creation,
  GestureComponent on entities, Entity.observable, Entity.animate/content.animate,
  CoordinateSpace3D protocol, look to scroll (.scrollInputBehavior), debugBorder3D pattern,
  UIHostingSceneDelegate, UISceneSessionActivationRequest, CompositorContent protocol,
  scene bridging UIKit↔SwiftUI,
  Dynamic Bounds (content overflow beyond window/volume), coordinate system integration
  (cross-scene-type object transfer), spatial web (Safari HTMLMediaElement spatial video,
  Web Backdrop, HTML Model Element).
  Use when building visionOS apps with SwiftUI or answering questions about visionOS spatial APIs.
user-invocable: true
---

# visionOS SwiftUI API Reference

Complete API reference for building spatial experiences with SwiftUI on Apple Vision Pro. Covers visionOS 1.0 through visionOS 26.

---

## 15. Window Clipping Margins (visionOS 26+)

Request additional drawing space beyond volume bounds for visual effects (e.g., fading clouds).

### 15.1 Set Margins

```swift
.preferredWindowClippingMargins(leading: value, trailing: value)
```

### 15.2 Read Environment Value

```swift
@Environment(\.windowClippingMargins) var windowClippingMargins
```

### 15.3 Monitor Changes

```swift
.onChange(of: windowClippingMargins) { _, newValue in
    appModel.clippingMargins = physicalMetrics.convert(
        edges: windowClippingMargins, to: .meters
    )
}
```

### 15.4 Use Case

Save margins to a component, read in a custom System, and use in a ShaderGraph material to fade entities at clipping edges.

---

## 16. ViewAttachment Scale Management

### 16.1 Inverse Scale for ViewAttachmentComponent

When attaching SwiftUI views to scaled entities, apply inverse scale to maintain readable size:

```swift
let positioningEntity = Entity()
positioningEntity.position = SIMD3<Float>(x: 0, y: 1.1, z: 0)
positioningEntity.components.set([viewAttachment, BillboardComponent()])
parentEntity.addChild(positioningEntity)

// Inverse scale so text remains readable
positioningEntity.scale = 1.0 / parentEntity.scale(relativeTo: nil)
```

### 16.2 PresentationComponent Does NOT Need Inverse Scale

Popovers automatically use dynamic scaling built into visionOS.

---

## visionOS SwiftUI Enhancements (WWDC25-256)

Source: [What's New in SwiftUI](https://developer.apple.com/videos/play/wwdc2025/256/)

### Alignment3D and Spatial Overlay

```swift
import RealityKit

struct Map: View {
    @Binding var timeAlignment: Alignment3D

    var body: some View {
        Model3D(named: "Map")
            .spatialOverlay(alignment: timeAlignment) {
                Sun()
            }
    }
}
```

New `Alignment3D` type and depth-based modifier variants enable volumetric layout directly in SwiftUI.

### .manipulable() Modifier

```swift
Model3D(named: "waterBottle")
    .manipulable() // People can pick up and move objects
```

### Surface Snapping Info

```swift
@Environment(\.surfaceSnappingInfo) var snappingInfo: SurfaceSnappingInfo

// Check if volume is snapped to a surface
if snappingInfo.classification == .table {
    Pedestal() // Show pedestal when snapped to table
}
```

### RealityKit Entity Observable + PresentationComponent

RealityKit Entities now conform to `Observable`. New `PresentationComponent` for SwiftUI popovers from entities:

```swift
let popover = Entity()
popover.components[PresentationComponent.self] = PresentationComponent(
    isPresented: $popoverPresented,
    configuration: .popover(arrowEdge: .bottom),
    content: DetailsView()
)
mapEntity.addChild(popover)
```

### RemoteImmersiveSpace (macOS → visionOS)

New macOS scene type to render stereo content on Apple Vision Pro:

```swift
RemoteImmersiveSpace {
    // Renders on Apple Vision Pro from Mac app
    // Uses CompositorServices for rendering
    // Supports hover effects and input events
}
```

### Widget Level of Detail (visionOS)

Widgets on visionOS support proximity-based detail levels:

```swift
@Environment(\.levelOfDetail) var levelOfDetail: LevelOfDetail

switch levelOfDetail {
case .default:
    RecentPhotosView() // Detailed when close
case .simplified:
    CountdownView()    // Simple when far
default:
    Text("Unknown")
}
```

### Additional visionOS SwiftUI Features

- Window restoration support
- New scene types for visionOS
- Controls in Control Center on watchOS 26 and macOS
- Live Activities on CarPlay
- Widgets on visionOS and CarPlay

---

## visionOS Scene Management (WWDC25-290)

Source: [Set the scene with SwiftUI in visionOS](https://developer.apple.com/videos/play/wwdc2025/290/)

### Scene Bridging with UIKit

Bridge UIKit scenes with SwiftUI using `UIHostingSceneDelegate`:

```swift
class SceneDelegate: UIHostingSceneDelegate {
    override var hostScene: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

`UISceneSessionActivationRequest` to programmatically request new scenes:

```swift
let request = UISceneSessionActivationRequest(role: .windowApplication)
await UIApplication.shared.activateSceneSession(for: request)
```

### CompositorContent Protocol (visionOS 26)

New builder type for CompositorLayer that brings SwiftUI-like composition:

```swift
struct MyCompositorContent: CompositorContent {
    var body: some CompositorContent {
        CompositorLayer { layerRenderer in
            // Metal rendering code
        }
    }
}
```

CompositorContent enables SwiftUI features (environment, state) within compositor layers.

### RemoteImmersiveSpace Details

Stream immersive content from Mac to Apple Vision Pro:

```swift
// macOS app
RemoteImmersiveSpace {
    CompositorLayer { layerRenderer in
        // Renders stereo content on connected Vision Pro
        renderLoop(layerRenderer)
    }
}

// Check availability
@Environment(\.supportsRemoteScenes) var supportsRemoteScenes
@Environment(\.remoteDeviceIdentifier) var remoteDevice
```

---

## 18. visionOS 26 Interactive Media Enhancements (Meet with Apple 217)

Source: [What's new in interactive media for visionOS](https://developer.apple.com/videos/play/meet-with-apple/217/)

### 18.1 Dynamic Bounds

Content can peek outside window/volume boundaries without clipping margins. Unlike `preferredWindowClippingMargins` (which extends the drawable area), Dynamic Bounds allow visual overflow effects.

```swift
// Clouds extending beyond a window boundary
// Particle effects spilling out of a volume
// Content overflow is system-managed
```

### 18.2 Coordinate System Integration

Seamlessly move objects between different scene types — e.g., a model in a SwiftUI window (2D coordinate space) can be brought into an immersive space (3D coordinate system).

### 18.3 Spatial Web (Safari visionOS 26)

| Feature | Description |
|---------|-------------|
| **Spatial video in Safari** | All supported formats including Apple Immersive Video via `HTMLMediaElement` |
| **Web Backdrop** | Custom immersive environments in web pages |
| **HTML Model Element** | Embed 3D models in web pages; users can drag them into physical space |

---

## 19. Critical Rules

1. **Never use `UIScreen.main.bounds`** on visionOS. There is no screen. Use `GeometryReader` or `GeometryReader3D`.
2. **Always add `.hoverEffect()`** to custom interactive elements for eye-tracking feedback.
3. **Always set `.buttonBorderShape()`** on buttons (`.roundedRectangle`, `.capsule`, `.circle`).
4. **Only one ImmersiveSpace** can be open at a time across all apps.
5. **openImmersiveSpace and dismissImmersiveSpace are async** -- always call inside `Task { }`.
6. **RealityKit coordinates**: 1 unit = 1 meter, y-axis up, z-axis toward viewer.
7. **Volume sizes are immutable** after creation in visionOS 1.x. Use `.windowResizability(.contentSize)` with frame constraints for visionOS 2.0+ resizable volumes.
8. **Zero tolerance for main-thread blocking** -- dropped frames cause motion sickness.
9. **Use `.glassBackgroundEffect()`** on ornaments and attachments for the standard visionOS appearance.
10. **Test with Window Zoom** accessibility setting at Small, Medium, and Large to ensure volumes render correctly.
11. **Observable entities**: never observe and modify the same component property in the same view -- causes infinite loops.
12. **ViewAttachmentComponent needs inverse scale** when parent entity is scaled; **PresentationComponent does NOT**.
13. **Window clipping margins** are requested, not guaranteed -- always handle the actual granted margins via environment.


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
