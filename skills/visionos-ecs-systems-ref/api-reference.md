# API Reference

## 2. Entity Subclasses

### 2.1 ModelEntity

`@MainActor class ModelEntity: Entity`

Conforms to: `HasModel`, `HasPhysics`, `HasPhysicsBody`, `HasPhysicsMotion`, `HasCollision`

```swift
init()
init(mesh: MeshResource, materials: [any Material])
init(mesh: MeshResource, materials: [any Material], collisionShape: ShapeResource, mass: Float)
init(mesh: MeshResource, materials: [any Material], collisionShapes: [ShapeResource], mass: Float)
```

### 2.2 MeshResource (Primitive Generation)

```swift
class MeshResource: Resource, @unchecked Sendable
```

| Method | Parameters | Description |
|--------|-----------|-------------|
| `generateBox(size:)` | `Float` | Cube with uniform size |
| `generateBox(size:cornerRadius:)` | `SIMD3<Float>`, `Float` | Rounded box |
| `generateSphere(radius:)` | `Float` | Sphere |
| `generateCone(height:radius:)` | `Float`, `Float` | Cone |
| `generateCylinder(height:radius:)` | `Float`, `Float` | Cylinder |
| `generatePlane(width:depth:)` | `Float`, `Float` | Horizontal plane |
| `generatePlane(width:height:)` | `Float`, `Float` | Vertical plane |
| `generateText(_:)` | `String` | 3D extruded text |
| `generateText(_:extrusionDepth:font:containerFrame:alignment:lineBreakMode:)` | Full params | Detailed text mesh |

```swift
// Examples
let box = MeshResource.generateBox(size: 0.1)
let roundedBox = MeshResource.generateBox(size: [0.2, 0.1, 0.2], cornerRadius: 0.02)
let sphere = MeshResource.generateSphere(radius: 0.05)
let cone = MeshResource.generateCone(height: 0.1, radius: 0.05)
let cylinder = MeshResource.generateCylinder(height: 0.1, radius: 0.05)
let plane = MeshResource.generatePlane(width: 0.5, depth: 0.5)
let text = MeshResource.generateText("Hello", extrusionDepth: 0.01, font: .systemFont(ofSize: 0.05))
```

### 2.3 Material Types

| Type | Description |
|------|-------------|
| `SimpleMaterial(color:isMetallic:)` | Basic PBR material responding to scene lighting |
| `UnlitMaterial(color:)` | Flat color, ignores lighting |
| `PhysicallyBasedMaterial` | Full PBR with roughness, metallic, normal maps |
| `ShaderGraphMaterial` | Custom material from Reality Composer Pro |
| `VideoMaterial(avPlayer:)` | Video texture playback |
| `OcclusionMaterial()` | Invisible — hides content behind it |

```swift
// SimpleMaterial
let white = SimpleMaterial(color: .white, isMetallic: false)
let metal = SimpleMaterial(color: .gray, isMetallic: true)

// UnlitMaterial
let unlit = UnlitMaterial(color: .red)

// PhysicallyBasedMaterial
var pbr = PhysicallyBasedMaterial()
pbr.baseColor = .init(tint: .blue)
pbr.roughness = .init(floatLiteral: 0.3)
pbr.metallic = .init(floatLiteral: 0.8)

// Combining mesh + material into entity
let entity = ModelEntity(mesh: .generateSphere(radius: 0.1), materials: [white])
```

### 2.4 AnchorEntity

`@MainActor class AnchorEntity: Entity` -- Conforms to `HasAnchoring`

```swift
init()
convenience init(world: SIMD3<Float>)
convenience init(world: float4x4)
init(_ target: AnchoringComponent.Target)
convenience init(_ target: AnchoringComponent.Target, trackingMode: AnchoringComponent.TrackingMode)
convenience init(plane alignment: AnchoringComponent.Target.Alignment,
                 classification: AnchoringComponent.Target.Classification,
                 minimumBounds: SIMD2<Float>)
```

### 2.5 Other Subclasses

- `PerspectiveCamera` -- camera entity
- `DirectionalLight`, `PointLight`, `SpotLight` -- light entities
- `TriggerVolume` -- trigger collision volume
- `ViewAttachmentEntity` -- SwiftUI attachment in RealityKit
- `BodyTrackedEntity` -- body tracking

---

## 8. Built-in Components Inventory

### 8.1 Transform & Positioning

| Component | Key Properties |
|-----------|---------------|
| `Transform` | `scale: SIMD3<Float>`, `rotation: simd_quatf`, `translation: SIMD3<Float>`, `matrix: float4x4` |
| `AnchoringComponent` | `target`, `trackingMode`, `physicsSimulation` |
| `BillboardComponent` | Orients entity toward camera |
| `AttachedTransformComponent` | Source/target pins |

### 8.2 Visual Rendering

| Component | Key Properties |
|-----------|---------------|
| `ModelComponent` | `mesh: MeshResource`, `materials: [any Material]`, `boundsMargin: Float` |
| `OpacityComponent` | `opacity: Float` (multiplies down hierarchy) |
| `ModelSortGroupComponent` | Render ordering |
| `ModelDebugOptionsComponent` | Debug visualization |

### 8.3 Lighting

| Component | Key Properties |
|-----------|---------------|
| `DirectionalLightComponent` | `color`, `intensity`, `shadow` |
| `PointLightComponent` | `color`, `intensity`, `attenuationRadius` |
| `SpotLightComponent` | `color`, `intensity`, `innerAngle`, `outerAngle`, `attenuationRadius` |
| `ImageBasedLightComponent` | Environment lighting |
| `ImageBasedLightReceiverComponent` | Receives IBL |
| `GroundingShadowComponent` | Contact shadows |
| `DynamicLightShadowComponent` | Dynamic shadows |
| `VirtualEnvironmentProbeComponent` | Environment probes |

### 8.4 Physics

| Component | Key Properties |
|-----------|---------------|
| `PhysicsBodyComponent` | `mode` (.dynamic/.static/.kinematic), `massProperties`, `material`, `isAffectedByGravity`, `linearDamping`, `angularDamping`, `isContinuousCollisionDetectionEnabled` |
| `PhysicsMotionComponent` | `linearVelocity`, `angularVelocity` |
| `PhysicsJointsComponent` | Joint constraints |
| `PhysicsSimulationComponent` | Simulation settings |
| `CollisionComponent` | `shapes: [ShapeResource]`, `mode` (.default/.trigger), `filter: CollisionFilter` |
| `CharacterControllerComponent` | `radius`, `height`, `slopeLimit`, `stepLimit` |

### 8.5 Audio

| Component | Key Properties |
|-----------|---------------|
| `SpatialAudioComponent` | `directivity`, `distanceAttenuation`, `gain` |
| `AmbientAudioComponent` | `gain` |
| `ChannelAudioComponent` | `gain` |
| `ReverbComponent` | Reverb presets |
| `AudioMixGroupsComponent` | Mix groups (visionOS 2+) |
| `AudioLibraryComponent` | Audio asset library |

### 8.6 Interaction & Input

| Component | Key Properties |
|-----------|---------------|
| `InputTargetComponent` | `allowedInputTypes` (.direct, .indirect, .gaze), `isEnabled` |
| `HoverEffectComponent` | `hoverEffect` (spotlight/highlight/shader) |
| `GestureComponent` | Gesture handling |
| `ManipulationComponent` | Direct manipulation |
| `ForceEffectComponent` | Force fields |

### 8.7 Portals & Worlds

| Component | Key Properties |
|-----------|---------------|
| `PortalComponent` | `targetEntity`, `clippingMode`, `crossingMode` |
| `PortalCrossingComponent` | Portal traversal |
| `WorldComponent` | Defines portal world |

### 8.8 Content & Presentation

| Component | Key Properties |
|-----------|---------------|
| `TextComponent` | `text: AttributedString?`, `size: CGSize`, `backgroundColor`, `cornerRadius` |
| `VideoPlayerComponent` | Video playback |
| `ViewAttachmentComponent` | SwiftUI view attachment |
| `ImagePresentationComponent` | Image display |
| `PresentationComponent` | Presentation settings |

### 8.9 Animation & Skeletal

| Component | Key Properties |
|-----------|---------------|
| `AnimationLibraryComponent` | Animation assets |
| `SkeletalPosesComponent` | Skeletal pose data |
| `BlendShapeWeightsComponent` | `weightsMapping: BlendShapeWeightsMapping`, `weightSet` -- morph target animation |
| `GeometricPinsComponent` | Named transforms on entities; access via `entity.pins` |
| `BodyTrackingComponent` | Body tracking |
| `IKComponent` | Inverse kinematics |

### 8.10 System & Organization

| Component | Key Properties |
|-----------|---------------|
| `AccessibilityComponent` | `isAccessibilityElement`, `label`, `value`, `traits`, `customActions`, `customContent` |
| `SynchronizationComponent` | `identifier`, `isOwner`, `ownershipTransferMode` |
| `SceneUnderstandingComponent` | Scene understanding |
| `ARKitAnchorComponent` | ARKit anchor binding |
| `AdaptiveResolutionComponent` | Dynamic resolution |

---

## 9. Transform API

Source: [Understanding Transforms](https://developer.apple.com/documentation/visionos/understanding-transforms)

### 9.1 Transform Initializers

```swift
struct Transform: Component, Hashable {
    init()
    init(scale: SIMD3<Float> = .one,
         rotation: simd_quatf = simd_quatf(ix: 0, iy: 0, iz: 0, r: 1),
         translation: SIMD3<Float> = .zero)
    init(pitch: Float, yaw: Float, roll: Float)
    init(matrix: float4x4)

    // Convenience single-parameter initializers
    init(translation: SIMD3<Float>)
    init(scale: SIMD3<Float>)
    init(rotation: simd_quatf)

    var scale: SIMD3<Float>
    var rotation: simd_quatf
    var translation: SIMD3<Float>
    var matrix: float4x4
}
```

### 9.2 Quaternion & Math

```swift
// Create quaternion from angle-axis
simd_quatf(angle: Float, axis: SIMD3<Float>)

// Normalize a vector (required for rotation axis)
func normalize(_ x: SIMD3<Float>) -> SIMD3<Float>
```

### 9.3 MeshDescriptor (Low-Level Mesh)

```swift
struct MeshDescriptor {
    init(name: String = "")
    var positions: MeshBuffer<SIMD3<Float>>
    var normals: MeshBuffer<SIMD3<Float>>?
    var textureCoordinates: MeshBuffer<SIMD2<Float>>?
    var primitives: MeshDescriptor.Primitives

    enum Primitives {
        case triangles(MeshBuffer<UInt32>)
        case trianglesAndQuads(triangles: MeshBuffer<UInt32>, quads: MeshBuffer<UInt32>)
    }
}

// Generate MeshResource from descriptors
static func MeshResource.generate(from descriptors: [MeshDescriptor]) throws -> MeshResource
```

---

## 10. Head & Device Tracking API

Source: [Placing Entities Using Head and Device Transform](https://developer.apple.com/documentation/visionos/placing-entities-using-head-and-device-transform)

### 10.1 AnchorEntity (.head)

```swift
// AnchorEntity targeting head position (immersive space only)
AnchorEntity(.head)

// Tracking modes
AnchoringComponent.TrackingMode.continuous  // Default — keep tracking
AnchoringComponent.TrackingMode.once        // Anchor at initial position, stop tracking

// Set tracking mode
anchorEntity.anchoring.trackingMode = .once
```

### 10.2 WorldTrackingProvider & Device Anchor

```swift
class WorldTrackingProvider: DataProvider {
    var state: DataProviderState  // .initialized, .running, .paused, .stopped
    func queryDeviceAnchor(atTimestamp: TimeInterval) -> DeviceAnchor?
}

struct DeviceAnchor {
    var originFromAnchorTransform: simd_float4x4
}

// Convert to RealityKit Transform
Transform(matrix: deviceAnchor.originFromAnchorTransform)
```

### 10.3 Animated Move

```swift
// Smooth entity following with animation
func Entity.move(
    to target: Transform,
    relativeTo referenceEntity: Entity?,
    duration: TimeInterval,
    timingFunction: AnimationTimingFunction  // .easeInOut, .linear, .easeIn, .easeOut
) -> AnimationPlaybackController
```

---
