# API Reference

## 1. Volume Coordinate System

- Origin at **center** of volume
- Y-axis **up**, Z-axis **toward viewer**
- 1 unit = 1 **point** in SwiftUI, 1 unit = 1 **meter** in RealityKit
- Content is **clipped** at volume boundaries (unless clipping margins are extended)
- Baseplate is at the bottom of the volume

### 1.1 Viewpoint Detection (visionOS 2.0+)

```swift
// Cardinal direction changes only (default)
.onVolumeViewpointChange { oldValue, newValue in
    rotation = newValue.squareAzimuth.orientation
}

// All updates (not just cardinal)
.onVolumeViewpointChange(updateStrategy: .all) { _, newValue in
    currentViewpoint = newValue
}

// Restrict interaction sides
.supportedVolumeViewpoints([.front, .left, .right])
```

---

## 2. Window Clipping Margins (visionOS 26+)

Request additional drawing space beyond volume boundaries for visual effects.

### 2.1 Request Margins

```swift
.preferredWindowClippingMargins(leading: 50, trailing: 50)
```

### 2.2 Read Granted Margins

```swift
@Environment(\.windowClippingMargins) var windowClippingMargins
```

### 2.3 Monitor Changes

```swift
.onChange(of: windowClippingMargins) { _, newValue in
    let metersMargins = physicalMetrics.convert(edges: windowClippingMargins, to: .meters)
    appModel.clippingMarginEnvironment.clippingMargins = metersMargins
}
```

### 2.4 Shader Integration Pattern (Canyon Crosser)

1. Save margins to a `ClippingMarginPercentageComponent` on entities
2. Custom `FeatherSystem` reads values each frame
3. ShaderGraph material uses margins to **fade entities at clipping edges**
4. Result: smooth visual falloff instead of hard clip

### 2.5 @PhysicalMetric for Unit Conversion

```swift
@PhysicalMetric(from: .points, to: .meters) var pointsToMeters

// Convert clipping margins from points to meters
let metersMargin = pointsToMeters * clippingMarginPoints
```

`@PhysicalMetric` provides accurate points-to-meters conversion that accounts for the volume's current scale and the user's accessibility zoom settings.

---

## 3. Surface Snapping (visionOS 26+) -- WWDC25-290

Source: [Set the scene with SwiftUI in visionOS](https://developer.apple.com/videos/play/wwdc2025/290/)

### 3.1 Reading Snapping State

```swift
@Environment(\.surfaceSnappingInfo) var snappingInfo

var body: some View {
    RealityView { content in
        // ...
    }
    .onChange(of: snappingInfo) { _, newValue in
        if newValue.isSnapped {
            showPedestal()
        }
    }
}
```

### 3.2 Surface Classification

```swift
switch snappingInfo.classification {
case .table:
    // Volume is snapped to a table
case .floor:
    // Volume is snapped to the floor
default:
    // Floating or unknown surface
}
```

### 3.3 Info.plist Keys

Enable surface snapping by adding appropriate keys to Info.plist for the supported snap surfaces.

---

## 4. Dynamic Bounds (visionOS 26) -- Meet with Apple 217

Source: [What's new in interactive media for visionOS](https://developer.apple.com/videos/play/meet-with-apple/217/)

Dynamic Bounds relax content clipping restrictions, allowing app content to peek outside the bounds of a window or volume. Unlike clipping margins (which extend the drawable area), Dynamic Bounds let content visually overflow for more immersive effects.

### 4.1 Use Cases

- Clouds extending beyond a window boundary
- Particle effects spilling out of a volume
- Characters or objects partially emerging from containers

### 4.2 Position Persistence (visionOS 26)

Windows and volumes remember their positions across reboots. visionOS 26 logs window/volume locations to the user's physical surroundings. Windows snap to vertical surfaces; volumes snap to horizontal surfaces.

### 4.3 Viewpoint-Adaptive Content

Volumes can customize content based on viewing direction -- for example, a sidewall fades away when viewed from the side. Combined with surface snapping and position persistence, this creates "living diorama" experiences on furniture.

---

## 5. Scene Modifiers

| Modifier | Values | Availability |
|----------|--------|-------------|
| `.windowStyle(.volumetric)` | Required for volumes | visionOS 1.0+ |
| `.windowResizability(_)` | `.contentSize` (default for volumes), `.automatic`, `.contentMinSize` | visionOS 1.0+ |
| `.volumeWorldAlignment(_)` | `.automatic` (tilts adaptively), `.gravityAligned` (always flat) | visionOS 2.0+ |
| `.defaultWorldScalingBehavior(_)` | `.dynamic` (scales with distance) | visionOS 2.0+ |
| `.volumeBaseplateVisibility(_)` | `.automatic`, `.visible`, `.hidden` | visionOS 2.0+ |
| `.defaultSize(width:height:depth:in:)` | Points (default) or physical units (.meters) | visionOS 1.0+ |
| `.onVolumeViewpointChange(updateStrategy:_:)` | `.cardinal` (default), `.all` | visionOS 2.0+ |
| `.supportedVolumeViewpoints(_:)` | Set of viewpoint directions | visionOS 2.0+ |
| `.preferredWindowClippingMargins(leading:trailing:)` | Edge insets in points | visionOS 26+ |

---

## 6. Environment Values

| Environment Key | Type | Availability |
|----------------|------|-------------|
| `\.windowClippingMargins` | Edge insets (points) | visionOS 26+ |
| `\.surfaceSnappingInfo` | `SurfaceSnappingInfo` | visionOS 26+ |
| `\.openWindow` | `OpenWindowAction` | visionOS 1.0+ |
| `\.dismissWindow` | `DismissWindowAction` | visionOS 1.0+ |

---

## 7. Spatial Layout APIs (visionOS 26+)

### 7.1 depthAlignment

Position content along the Z-axis within a layout:

```swift
VStackLayout(spacing: 0).depthAlignment(.center)
VStackLayout(spacing: 20).depthAlignment(.front)
```

### 7.2 rotation3DLayout

Rotate layout contents in 3D space. Children need counter-rotation to stay upright:

```swift
.rotation3DLayout(Rotation3D(angle: .degrees(90), axis: .x))
```

### 7.3 onGeometryChange3D

Track 3D position of views:

```swift
.onGeometryChange3D(for: Rect3D.self) { proxy in
    proxy.frame(in: .global)
} action: { newValue in
    let zPosition = backOfVolume.z - newValue.origin.z
    item.zPosition = zPosition
}
```

---

## 8. SwiftUI + RealityKit Interop Components

### 8.1 ViewAttachmentComponent (visionOS 26+)

Attach SwiftUI views directly to RealityKit entities without the RealityView attachments builder.

```swift
let attachment = ViewAttachmentComponent(rootView:
    Text("Status: Active")
        .padding()
        .glassBackgroundEffect()
)
entity.components.set(attachment)
```

**Requires inverse scale** to maintain readable size:

```swift
positioningEntity.scale = 1.0 / trailheadEntity.scale(relativeTo: nil)
```

### 8.2 PresentationComponent (visionOS 26+)

Attach SwiftUI popovers and modals to RealityKit entities. Uses system dynamic scaling -- **NO inverse scale needed**.

```swift
var popover = PresentationComponent(
    configuration: .popover(arrowEdge: .bottom),
    content: DetailView(item: item)
)
popover.isPresented = false
entity.components.set(popover)

// Toggle presentation
entity.components[PresentationComponent.self]?.isPresented = true
```

### 8.3 Scale Comparison

| Component | Inverse Scale Needed? | Why |
|-----------|----------------------|-----|
| `ViewAttachmentComponent` | YES | Manual positioning, no system scaling |
| `PresentationComponent` | NO | Uses system dynamic scaling |

### 8.4 BillboardComponent

Always face the camera:

```swift
positioningEntity.components.set([viewComponent, BillboardComponent()])
```

---

## 9. Observable Entities (visionOS 26+)

### 9.1 Observable Access

```swift
entity.observable.components[MyComponent.self]
```

### 9.2 Modification Rules

| Context | Can Modify? |
|---------|------------|
| Custom Systems (`update()`) | Yes |
| Gesture closures | Yes |
| RealityView `make:` closure | Yes |
| View body | NO |
| RealityView `update:` closure | NO (read only) |

### 9.3 Key Behaviors

- Modifying **any** property in an observable component triggers the **entire** component update
- **Never observe and modify the same variable in the same view** (infinite loop)
- Scope observable components carefully -- group related state, separate unrelated state

---

## 10. Utility APIs

### 10.1 Coordinate Conversion

```swift
content.convert(geometry.frame(in: .local), from: .local, to: .scene)
```

### 10.2 Entity Bounds

```swift
entity.visualBounds(relativeTo: nil)  // → BoundingBox with .extents, .min, .max
```

### 10.3 Entity Discovery

```swift
scene.findEntity(named: "Trailhead")
```

### 10.4 Transparency Sorting

```swift
let sortGroup = ModelSortGroupComponent(order: 1)
entity.components.set(sortGroup)
// Higher order = renders later (on top)
```

### 10.5 Info.plist for Volumetric-Only App

```xml
<key>UIApplicationPreferredDefaultSceneSessionRole</key>
<string>UIWindowSceneSessionRoleVolumetricApplication</string>
```
