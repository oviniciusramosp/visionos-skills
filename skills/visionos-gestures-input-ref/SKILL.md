---
name: visionos-gestures-input-ref
description: >
  Comprehensive API reference for visionOS gestures and input. Covers SpatialTapGesture,
  DragGesture (3D), RotateGesture3D, MagnifyGesture, LongPressGesture, SpatialEventGesture,
  gesture composition (simultaneously/sequenced/exclusively), entity-targeted gestures
  (targetedToEntity/targetedToAnyEntity), EntityTargetValue, InputTargetComponent,
  ManipulationComponent (configureEntity, ManipulationEvents, audioConfiguration, hand-to-hand pass),
  ManipulationEvents (WillBegin, WillRelease) for lifecycle hooks,
  solid collision proxy entity pattern (physics-driven proxy during manipulation gesture),
  .manipulable() SwiftUI modifier (operations, inertia), GestureComponent on entities,
  HandTrackingProvider (27 joints), eye tracking privacy model,
  spatial accessories (PS VR2 Sense Controller, Logitech Muse, DualSense/Xbox controllers,
  GameController framework discovery, 6DOF tracking),
  Look to Scroll eye-based navigation (.scrollInputBehavior), hand tracking 3x faster (visionOS 26),
  AnchorEntity controller anchoring for spatial accessories,
  hover effects, and input best practices on visionOS / Apple Vision Pro.
user-invocable: true
---

# visionOS Gestures & Input -- API Reference

Platform: visionOS 1.0+

---

## 1. SwiftUI Gestures

### 1.1 TapGesture

```swift
struct TapGesture: Gesture  // iOS 13.0+, visionOS 1.0+
init(count: Int = 1)
```

Value type: `Void` -- **no location data**.

```swift
.onTapGesture(count: 1) {
    // Simple tap, no position info
}
```

### 1.2 SpatialTapGesture

```swift
struct SpatialTapGesture: Gesture  // iOS 16.0+, visionOS 1.0+
init(count: Int = 1, coordinateSpace: some CoordinateSpaceProtocol = .local)
init(count: Int = 1, coordinateSpace3D: some CoordinateSpaceProtocol3D)
```

**SpatialTapGesture.Value:**

| Property | Type | Description |
|----------|------|-------------|
| `location` | `CGPoint` | 2D tap position |
| `location3D` | `Point3D` | 3D tap position |

**Key difference from TapGesture:** provides location data.

```swift
.gesture(SpatialTapGesture()
    .targetedToAnyEntity()
    .onEnded { value in
        let entity = value.entity
        let position3D = value.location3D
    }
)
```

### 1.3 DragGesture

```swift
struct DragGesture: Gesture  // iOS 13.0+, visionOS 1.0+
init(minimumDistance: CGFloat = 10, coordinateSpace: some CoordinateSpaceProtocol = .local)
init(minimumDistance: CGFloat = 10, coordinateSpace3D: some CoordinateSpaceProtocol3D)
```

**DragGesture.Value:**

| Property | Type | Description |
|----------|------|-------------|
| `startLocation` | `CGPoint` | 2D start |
| `location` | `CGPoint` | 2D current |
| `translation` | `CGSize` | 2D delta |
| `velocity` | `CGSize` | 2D velocity |
| `predictedEndLocation` | `CGPoint` | 2D predicted end |
| `predictedEndTranslation` | `CGSize` | 2D predicted delta |
| `startLocation3D` | `Point3D` | 3D start |
| `location3D` | `Point3D` | 3D current |
| `translation3D` | `Vector3D` | 3D delta |
| `predictedEndLocation3D` | `Point3D` | 3D predicted end |
| `predictedEndTranslation3D` | `Vector3D` | 3D predicted delta |
| `startInputDevicePose3D` | `Pose3D?` | Input device start pose |
| `inputDevicePose3D` | `Pose3D?` | Input device current pose |
| `time` | `Date` | Timestamp |

```swift
.gesture(DragGesture()
    .targetedToAnyEntity()
    .onChanged { value in
        let translation = value.translation3D
        value.entity.position += SIMD3<Float>(
            Float(translation.x),
            Float(translation.y),
            Float(translation.z)
        )
    }
)
```

### 1.4 RotateGesture3D

```swift
struct RotateGesture3D: Gesture  // visionOS 1.0+ ONLY (not iOS)
init(constrainedToAxis: RotationAxis3D? = nil, minimumAngleDelta: Angle = .degrees(1))
```

| Property | Type | Description |
|----------|------|-------------|
| `constrainedAxis` | `RotationAxis3D?` | Constraint axis (nil = free) |
| `minimumAngleDelta` | `Angle` | Minimum angle to trigger |

**Value:** `rotation: Rotation3D`, `velocity: Double`

```swift
.gesture(RotateGesture3D()
    .targetedToAnyEntity()
    .onChanged { value in
        let rotation = value.rotation
        value.entity.orientation = simd_quatf(rotation)
    }
)
```

### 1.5 MagnifyGesture

```swift
struct MagnifyGesture: Gesture  // iOS 17.0+, visionOS 1.0+
init(minimumScaleDelta: CGFloat = 0.01)
```

Replaces deprecated `MagnificationGesture`.

**Value:** `magnification: CGFloat`, `velocity: CGFloat`

```swift
.gesture(MagnifyGesture()
    .targetedToAnyEntity()
    .onChanged { value in
        let scale = Float(value.magnification)
        value.entity.scale = SIMD3<Float>(repeating: scale)
    }
)
```

### 1.6 LongPressGesture

```swift
struct LongPressGesture: Gesture  // iOS 13.0+, visionOS 1.0+
init(minimumDuration: Double = 0.5)
init(minimumDuration: Double = 0.5, maximumDistance: CGFloat = 10)
```

Value type: `Bool`

### 1.7 SpatialEventGesture

Low-level spatial event stream for custom gesture recognition.

```swift
struct SpatialEventGesture: Gesture  // iOS 18.0+, visionOS 1.0+
init(coordinateSpace: some CoordinateSpaceProtocol = .local)
init(coordinateSpace3D: some CoordinateSpaceProtocol3D)
```

**Value:** `SpatialEventCollection` (Collection of events)

**SpatialEventCollection.Event:**

| Property | Type | Description |
|----------|------|-------------|
| `id` | `ID` | Unique event ID |
| `timestamp` | `TimeInterval` | Event time |
| `kind` | `Kind` | Event kind |
| `phase` | `Phase` | `.active`, `.ended`, `.cancelled` |
| `location` | `CGPoint` | 2D position |
| `location3D` | `Point3D` | 3D position |
| `selectionRay` | `Ray3D?` | Selection ray |
| `chirality` | `Chirality?` | `.left` or `.right` hand |
| `modifierKeys` | `EventModifiers` | Modifier keys |
| `inputDevicePose` | `Pose3D?` | Input device pose |
| `targetedEntity` | `Entity?` | Entity under input |

---

## 10. visionOS 26 Input Enhancements (Meet with Apple 217)

Source: [What's new in interactive media for visionOS](https://developer.apple.com/videos/play/meet-with-apple/217/)

### 10.1 Hand Tracking — 3x Faster

visionOS 26 hand tracking is up to **3x faster** than previous versions. No additional code required — built into the system. Makes apps and games feel significantly more responsive.

### 10.2 Look to Scroll

Lightweight eye-based content navigation using just eyes. Works alongside traditional hand scrolling.

```swift
// SwiftUI
ScrollView {
    // content
}
.scrollInputBehavior(.lookToScroll) // Enable eye-based scrolling
```

Available in both SwiftUI (`.scrollInputBehavior`) and UIKit.

### 10.3 Spatial Accessories (visionOS 26)

Two new spatial accessories supported via the **Game Controller** framework:

| Accessory | Features | Best For |
|-----------|----------|----------|
| **PS VR2 Sense Controller** (Sony) | Buttons, joysticks, triggers, 6DoF tracking, adaptive haptics | High-performance gaming, fully immersive experiences |
| **Logitech Muse** | Pressure-sensitive tip, two side buttons | Precision tasks (drawing, sculpting) |

**Anchor virtual content to accessories:**

```swift
// Anchor a virtual paddle to a controller grip using AnchorEntity
let paddleAnchor = AnchorEntity(.controller(.left))
paddleAnchor.addChild(virtualPaddle)
```

Both accessories support haptic feedback via Game Controller framework alongside RealityKit and ARKit.

---

## 11. Critical Rules

1. **InputTargetComponent + CollisionComponent** are BOTH required for entity to receive gestures
2. **SpatialTapGesture provides location**; `TapGesture` does not -- use Spatial for 3D
3. **RotateGesture3D is visionOS-only** -- no iOS equivalent
4. **Apps never get raw eye data** -- use hover state and system-provided interaction model
5. **Entity-targeted gestures** (`.targetedToAnyEntity()`) are the standard pattern for RealityKit interaction
6. **@GestureState auto-resets** when gesture ends -- use for transient visual feedback
7. **CollisionFilter(group: [], mask: [])** for input-only collision (no physics response)
8. **HandTrackingProvider** requires `NSHandsTrackingUsageDescription` in Info.plist
9. **60pt minimum tap target** is mandatory on visionOS
10. **Support all input modes** -- never assume eye+hand is the only input method
11. **Dual-input games**: use `SpatialEventGesture` with chirality classification, not simultaneous gesture composition


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
