# API Reference

## 13. PresentationComponent (visionOS 26+)

Attach SwiftUI popovers and modals to RealityKit entities.

```swift
// Create popover attached to entity
var popover = PresentationComponent(
    configuration: .popover(arrowEdge: .bottom),
    content: HikeDetailView(hike: hike)
)
popover.isPresented = false

// Add to a positioning entity with BillboardComponent
let positioningEntity = Entity()
positioningEntity.position = SIMD3<Float>(0.0, 1.4, 0.0)
positioningEntity.components.set([popover, BillboardComponent()])
trailheadEntity.addChild(positioningEntity)

// Toggle presentation
popover.isPresented = true
```

**Note:** Popovers use visionOS dynamic scaling -- no inverse scale needed (unlike ViewAttachmentComponent).

---

## 17. Quick Reference: visionOS-Only Modifiers

| Modifier | Availability | Applies To |
|----------|-------------|------------|
| `.windowStyle(.volumetric)` | visionOS 1.0+ | Scene |
| `.defaultSize(width:height:depth:in:)` | visionOS 1.0+ | Scene |
| `.immersionStyle(selection:in:)` | visionOS 1.0+ | ImmersiveSpace |
| `.upperLimbVisibility(_:)` | visionOS 1.0+ | ImmersiveSpace |
| `.ornament(visibility:attachmentAnchor:contentAlignment:ornament:)` | visionOS 1.0+ | View |
| `.glassBackgroundEffect()` | visionOS 1.0+ | View |
| `.hoverEffect()` | visionOS 1.0+ | View |
| `.offset(z:)` | visionOS 1.0+ | View |
| `.transform3DEffect(_:)` | visionOS 1.0+ | View |
| `.frame(depth:)` | visionOS 1.0+ | View |
| `.preferredSurroundingsEffect(_:)` | visionOS 1.0+ | View |
| `.volumeBaseplateVisibility(_:)` | visionOS 2.0+ | View |
| `.volumeWorldAlignment(_:)` | visionOS 2.0+ | Scene |
| `.defaultWorldScalingBehavior(_:)` | visionOS 2.0+ | Scene |
| `.onVolumeViewpointChange(_:)` | visionOS 2.0+ | View |
| `.supportedVolumeViewpoints(_:)` | visionOS 2.0+ | View |
| `.onImmersionChange(_:)` | visionOS 2.0+ | View |
| `.restorationBehavior(_:)` | visionOS 26+ | Scene |
| `.immersiveEnvironmentBehavior(_:)` | visionOS 26+ | ImmersiveSpace |
| `ViewAttachmentComponent` | visionOS 26+ | RealityKit Entity |
| `PresentationComponent` | visionOS 26+ | RealityKit Entity |
| `ManipulationComponent` | visionOS 26+ | RealityKit Entity |
| `.rotation3DLayout(_:)` | visionOS 26+ | View |
| `.onGeometryChange3D(for:_:action:)` | visionOS 26+ | View |
| `.depthAlignment(_:)` | visionOS 26+ | Layout |
| `.preferredWindowClippingMargins(_:_:)` | visionOS 26+ | View |
| `entity.observable.components` | visionOS 26+ | RealityKit Entity |
| `SpatialContainer(alignment:)` | visionOS 26+ | View |
| `.spatialOverlay(alignment:content:)` | visionOS 26+ | View |
| `Model3DAsset` / `AnimationPlaybackController` | visionOS 26+ | SwiftUI/RealityKit |
| `Entity.ConfigurationCatalog` | visionOS 26+ | RealityKit |
| `.realityViewLayoutBehavior(_:)` | visionOS 26+ | RealityView |
| `GestureComponent` | visionOS 26+ | RealityKit Entity |
| `Entity.animate(animation:_:)` | visionOS 26+ | RealityKit Entity |
| `content.animate(_:)` | visionOS 26+ | RealityViewContent |
| `CoordinateSpace3D` protocol | visionOS 26+ | Spatial Framework |
| `.scrollInputBehavior(.enabled, for: .look)` | visionOS 26+ | View |
| `.scaledToFit3D()` | visionOS 26+ | View |

---

## 19. WWDC Sessions Reference

| Session | Year | Topic |
|---------|------|-------|
| What's new in visionOS 26 | WWDC25-317 | Complete visionOS 26 overview |
| Meet SwiftUI Spatial Layout | WWDC25-273 | 3D layout, depth alignment, rotation3DLayout, SpatialContainer |
| Better together: SwiftUI and RealityKit | WWDC25-274 | Model3DAsset, observable entities, manipulation, animation |
| Set the scene with SwiftUI in visionOS | WWDC25 | Scene types, volumes, immersive spaces |
| What's new in SwiftUI | WWDC25 | SwiftUI updates including visionOS 26 |

---

## 18. Dynamic Content Scaling (Core Animation Layers)

visionOS rasterizes content at different resolutions based on eye gaze -- up to @8x in focal area, @2x in periphery. SwiftUI/UIKit handle this automatically for text and SF Symbols. Custom `CALayer` subclasses must opt in.

### 18.1 Enabling Dynamic Scaling

```swift
let layer = CATextLayer()
layer.string = "Hello, World!"
layer.foregroundColor = UIColor.black.cgColor
layer.frame = parentLayer.bounds
layer.wantsDynamicContentScaling = true  // opt in
parentLayer.addSublayer(layer)
```

- `CALayer.wantsDynamicContentScaling: Bool` -- default `false`
- `CAShapeLayer` always enables dynamic scaling automatically (ignores this property)
- Setting to `true` calls `setNeedsDisplay` internally

### 18.2 Drawing Methods

Override `CALayer.draw(in: CGContext)` or implement `CALayerDelegate.draw(_:in:)`. System captures drawing commands and replays at different resolutions as eyes move. Redraw happens **outside app process**.

### 18.3 Incompatible APIs (Auto-Disables Scaling)

- `CGContextSetInterpolationQuality(_:_:)`
- `CGBitmapContext` for drawing
- Core Graphics shaders
- Setting `CALayer.contents` directly (bitmap)

### 18.4 Do NOT Enable When

- Layer draws primarily bitmap-based content
- Layer redraws repeatedly over short time (timer-based animations)
- Content assigned via `CALayer.contents` property

### 18.5 Performance Rules

- Minimize layer size -- memory scales significantly at higher resolutions
- Split complex content into multiple layers; enable scaling only where needed
- Use `CALayer.transform` for effects (scale/rotation) instead of increasing layer size
- Do NOT pre-cache images at multiple resolutions
- Assign images directly to `CALayer.contents` instead of drawing them

---
