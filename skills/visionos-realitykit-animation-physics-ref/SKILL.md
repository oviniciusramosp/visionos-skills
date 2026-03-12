---
name: visionos-realitykit-animation-physics-ref
description: >
  Comprehensive API reference for RealityKit animations and physics on visionOS.
  Covers AnimationResource, FromToByAnimation, OrbitAnimation, SampledAnimation,
  AnimationGroup, BlendTreeAnimation, AnimationPlaybackController, AnimationEvents,
  PhysicsBodyComponent, PhysicsMotionComponent, CollisionComponent, CollisionEvents,
  PhysicsJoints (Fixed, Revolute, Prismatic, Spherical, Distance, Custom),
  ShapeResource, PhysicsMaterialResource, TriggerVolume, forces and impulses,
  Inverse Kinematics (IKRig, IKResource, IKComponent, parent/point constraints),
  SkeletalPosesComponent (runtime joint rotation), BlendShapeWeightsComponent
  (morph targets, procedural weight updates), custom EntityAction protocol,
  solid collision proxy pattern (ManipulationEvents, ForceEffectComponent,
  ConstantRadialForceEffect, DragForceEffect for gesture-driven manipulation
  with physics-respecting collisions).
  Activate when working with RealityKit animations, physics, collisions, joints,
  inverse kinematics, skeletal poses, blend shapes, force effects, manipulation
  events, solid collision proxies, or motion on visionOS / Apple Vision Pro.
user-invocable: true
---

# RealityKit Animations & Physics -- API Reference

Platform: iOS 13.0+, macOS 10.15+, visionOS 1.0+
Physics Joints: iOS 18.0+, visionOS 2.0+
WWDC Sessions: 24-10102 "Compose interactive 3D content in RCP"

---

## 4. Animation Events

### 4.1 AnimationEvents Types

| Event | Description |
|-------|-------------|
| `AnimationEvents.PlaybackStarted` | Animation started |
| `AnimationEvents.PlaybackCompleted` | Reached end of duration |
| `AnimationEvents.PlaybackLooped` | Animation looped |
| `AnimationEvents.PlaybackTerminated` | Terminated (regardless of completion) |
| `AnimationEvents.SkeletalPoseUpdateComplete` | Skeletal pose updated |

### 4.2 Subscribing

```swift
// Combine publisher
scene.publisher(for: AnimationEvents.PlaybackCompleted.self, on: entity)
    .sink { event in
        print("Animation completed on \(event.playbackController.entity?.name ?? "")")
    }

// Direct subscription
content.subscribe(to: AnimationEvents.PlaybackCompleted.self, on: entity) { event in
    // Handle completion
}
```

---

## 5. BindTarget

Specifies which property an animation targets:

| BindTarget | Description |
|------------|-------------|
| `.transform` | Entity transform |
| `.opacity` | Entity opacity |
| `.billboardBlendFactor` | Billboard blend |
| `.jointTransforms` | All joints |
| `.skeletalPose("name")` | Named skeletal pose |
| `.blendShapeWeights` | All blend shapes |
| `.blendShapeWeightsAtIndex(Int)` | Specific blend shape by index |
| `.blendShapeWeightsWithID(String)` | Specific blend shape by ID |
| `.material(MaterialPath)` | Material property |
| `.parameter("name")` | Named parameter |
| `.entity(EntityPath)` | Entity property |
| `.scene(ScenePath)` | Scene property |
| `.path(BindPath)` | Generic bind path |

---

## 13. Shape Resources

```swift
static func generateBox(size: SIMD3<Float>) -> ShapeResource
static func generateBox(width: Float, height: Float, depth: Float) -> ShapeResource
static func generateSphere(radius: Float) -> ShapeResource
static func generateCapsule(height: Float, radius: Float) -> ShapeResource
static func generateConvex(from points: [SIMD3<Float>]) -> ShapeResource
static func generateConvex(from mesh: MeshResource) -> ShapeResource
static func generateStaticMesh(from mesh: MeshResource) -> ShapeResource
static func generateStaticMesh(positions: [SIMD3<Float>], faceIndices: [UInt16]) async throws -> ShapeResource

// Auto-generate collision shapes from entity hierarchy (Happy Beam pattern)
entity.generateCollisionShapes(recursive: true)
// Generates shapes for all ModelComponent descendants. Quick setup for RCP assets.
```

**Performance guidance:**
- Sphere/box/capsule: fastest
- Convex: moderate cost
- Static mesh: most expensive, use only for `.static` bodies

---

## 14. Inverse Kinematics (WWDC24-10102)

Source: [Compose interactive 3D content in RCP](https://developer.apple.com/videos/play/wwdc2024/10102/)

### 14.1 IK Components

| Component | Description |
|-----------|-------------|
| `IKRig` | Defines skeleton + constraints |
| `IKResource` | Compiled rig for runtime |
| `IKComponent` | Applied to entity |

### 14.2 Constraint Types

```swift
let rig = IKRig(for: skeleton)

// Parent constraint — pin joint to follow a target
rig.constraints.append(.parent(
    named: "FollowHand",
    on: jointPath,
    positionWeight: SIMD3(repeating: 1.0),
    orientationWeight: SIMD3(repeating: 1.0)
))

// Point constraint — position only, no rotation
rig.constraints.append(.point(
    named: "ReachTarget",
    on: jointPath,
    positionWeight: SIMD3(repeating: 1.0)
))
```

### 14.3 Runtime IK Updates (System Pattern)

```swift
struct IKUpdateSystem: System {
    static let query = EntityQuery(where: .has(IKComponent.self))

    func update(context: SceneUpdateContext) {
        for entity in context.entities(matching: Self.query) {
            var ik = entity.components[IKComponent.self]!
            ik.target(named: "FollowHand")?.position = currentHandPosition
            entity.components[IKComponent.self] = ik
        }
    }
}
```

---

## 15. Blend Shapes & Skeletal Poses (WWDC24-10102)

### 15.1 BlendShapeWeightsComponent

```swift
var blendShapes = entity.components[BlendShapeWeightsComponent.self]!
let mapping = BlendShapeWeightsMapping(meshResource: mesh)
let smileIndex = mapping.index(forName: "Smile")!

// Set weight (0.0 to 1.0)
blendShapes.weightVector[smileIndex] = 1.0
entity.components[BlendShapeWeightsComponent.self] = blendShapes
```

### 15.2 SkeletalPosesComponent

```swift
var poses = entity.components[SkeletalPosesComponent.self]!
poses["idle"]?.jointTransforms[jointIndex].rotation = newRotation
entity.components[SkeletalPosesComponent.self] = poses
```

---

## 16. Solid Collision Proxy Pattern (visionOS 26.0+)

Source: [Manipulating Entities with Solid Collisions](https://developer.apple.com/documentation/visionos/manipulating-entities-with-solid-collisions)
Sample: ManipulateWithSolidCollisions.zip

**Problem:** ManipulationComponent moves entities by gesture, but gesture-driven motion bypasses physics -- entities pass through other colliders.

**Solution -- Proxy Entity Pattern:**
1. Create real entity (gesture target) + proxy entity (physics-driven visible copy)
2. On gesture start: copy ModelComponent, GroundingShadowComponent, PhysicsBodyComponent, CollisionComponent from real to proxy; hide real entity with `OpacityComponent(opacity: 0)`
3. Apply `ForceEffectComponent` on real entity with `ConstantRadialForceEffect` to pull proxy toward real entity
4. Add `DragForceEffect` to prevent orbiting
5. Proxy respects solid collisions because it is force-driven, not gesture-driven
6. On gesture end: transfer components back from proxy to real entity

**Key Guidelines:**
- Use `CollisionGroup` to control which entities forces affect via masks
- Always pair `ConstantRadialForceEffect` with `DragForceEffect` to prevent orbiting
- Transfer components, don't duplicate -- remove from real, set on proxy
- Subscribe to events in layered pattern: `ComponentEvents.DidAdd` -> `ManipulationEvents`

---

## 17. Critical Rules

1. **PhysicsBodyComponent + CollisionComponent** are BOTH required for physics simulation
2. **InputTargetComponent + CollisionComponent** are BOTH required for gesture input
3. **Forces** are continuous (apply in System.update); **impulses** are instantaneous (one-time events)
4. **Static bodies** cannot move -- use kinematic if you need to move it programmatically
5. **Kinematic PhysicsMotionComponent**: you set velocity, simulation uses it. **Dynamic**: simulation overwrites it
6. **OrbitAnimation** orbits around local origin -- set `startTransform.translation` for orbit radius
7. **AnimationFillMode.forwards** holds the final value; without it, entity snaps back
8. **BlendTree weights must sum to 1.0** within each blend node
9. **CCD** (`isContinuousCollisionDetectionEnabled`) is needed for fast/small objects to prevent tunneling
10. **generateStaticMesh** is only valid for `.static` physics bodies -- use convex for dynamic
11. **Compound collision**: offset each child shape relative to the collision root entity
12. **PhysicsSimulationComponent entity as camera**: transforming it moves/rotates the entire physics world


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
