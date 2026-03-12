---
name: visionos-ecs-systems-ref
description: >
  Comprehensive API reference for RealityKit Entity Component System (ECS) on visionOS.
  Covers Entity class (properties, methods, subclasses), Component protocol, System protocol,
  EntityQuery/QueryPredicate, Scene class (raycasting, events), RealityView integration,
  built-in components inventory, SceneEvents, CollisionEvents, ComponentEvents,
  ClosureComponent/ClosureSystem pattern, procedural mesh generation (MeshResource.Contents,
  MeshBuffer, MeshResource.Part/Model/Instance, mesh.replace(with:)), spatial painting pipeline,
  PortalComponent/PortalMaterial/WorldComponent/PortalCrossingComponent (portal entities),
  MeshInstancingComponent (efficient instanced rendering visionOS 26),
  EnvironmentBlendingComponent (real-world occlusion visionOS 26),
  ManipulationComponent (pick-up/move/rotate/scale), RealityKit tvOS availability,
  DockingRegionComponent (video player docking region, 2.4:1 cinematic aspect),
  Transform fundamentals (coordinate spaces, matrix math, entity hierarchy),
  FollowSystem device-tracking pattern, AnchorEntity(.head) head positioning.
  Activate when working with RealityKit entities, components, systems, queries, scene
  events, procedural meshes, dynamic mesh updates, transforms, coordinate spaces,
  device/head tracking, or ECS architecture on visionOS / Apple Vision Pro.
user-invocable: true
---

# RealityKit Entity Component System (ECS) -- API Reference

Platform: iOS 13.0+, macOS 10.15+, visionOS 1.0+

---

## 7. Events

### 7.1 SceneEvents

| Event | Properties | Description |
|-------|-----------|-------------|
| `SceneEvents.Update` | `scene`, `deltaTime` | Every frame |
| `SceneEvents.AnchoredStateChanged` | `entity`, `isAnchored` | Anchor tracking changes |
| `SceneEvents.DidAddEntity` | `entity`, `scene` | Entity added to scene |
| `SceneEvents.DidReparentEntity` | `entity` | Entity reparented |
| `SceneEvents.WillRemoveEntity` | `entity`, `scene` | Before entity removed |
| `SceneEvents.DidActivateEntity` | `entity` | Entity became active |
| `SceneEvents.WillDeactivateEntity` | `entity` | Before entity deactivates |
| `SceneEvents.TrackingStateUpdate` | | Device tracking state change |

### 7.2 CollisionEvents

| Event | Properties | Description |
|-------|-----------|-------------|
| `CollisionEvents.Began` | `entityA`, `entityB`, `contacts` | Initial collision contact |
| `CollisionEvents.Updated` | `entityA`, `entityB`, `contacts` | Every frame during contact |
| `CollisionEvents.Ended` | `entityA`, `entityB` | Objects separate |

### 7.3 ComponentEvents

| Event | Description |
|-------|-------------|
| `ComponentEvents.DidAdd` | Component added to entity |
| `ComponentEvents.DidChange` | Component modified |
| `ComponentEvents.WillRemove` | Before component removed |
| `ComponentEvents.DidActivate` | Component activated |
| `ComponentEvents.WillDeactivate` | Before component deactivates |

### 7.4 Event Subscription Patterns

```swift
// In RealityView
RealityView { content in
    // Subscribe to collision events
    _ = content.subscribe(to: CollisionEvents.Began.self) { event in
        print("\(event.entityA.name) hit \(event.entityB.name)")
    }

    // Subscribe on specific entity
    _ = content.subscribe(to: SceneEvents.Update.self, on: myEntity) { event in
        // Per-frame update for this entity
    }
}

// In a System (use scene directly)
class MySystem: System {
    private var subscription: (any Cancellable)?

    required init(scene: Scene) {
        subscription = scene.subscribe(to: CollisionEvents.Began.self) { event in
            // Handle collision
        }
    }

    func update(context: SceneUpdateContext) { }
}
```

---

## 10. visionOS 26 Components (Meet with Apple 217, 220)

Sources:
- [What's new in interactive media for visionOS](https://developer.apple.com/videos/play/meet-with-apple/217/)
- [Build spatial experiences with RealityKit](https://developer.apple.com/videos/play/meet-with-apple/220/)

### 10.1 MeshInstancingComponent (visionOS 26)

Efficiently render hundreds of copies of a 3D object using low-level instanced drawing. Each instance maintains individual position, rotation, scale, and customizable appearance.

**Use cases:** Pebbles on a beach, flocking birds, schooling fish, swirling rocks.

**Advantage over cloning:** Avoids large memory and processing footprint from creating individual Entity clones. System draws all instances in a single pass.

### 10.2 EnvironmentBlendingComponent (visionOS 26)

Virtual content blends with physical space; real-world objects occlude virtual content realistically.

```swift
// Add environment blending to make virtual objects get occluded by real-world objects
entity.components.set(EnvironmentBlendingComponent(.blend))
```

### 10.3 PortalComponent & WorldComponent

Portal entities create windows into virtual worlds within the real environment.

```swift
// 1. Create portal shape entity with PortalMaterial
let portalEntity = Entity()
portalEntity.components.set(ModelComponent(mesh: portalMesh, materials: [PortalMaterial()]))
portalEntity.components.set(PortalComponent())

// 2. Create world entity containing the virtual scene
let worldEntity = Entity()
worldEntity.components.set(WorldComponent())
worldEntity.addChild(skyDome)
worldEntity.addChild(sceneContent)

// 3. Link portal to world
portalEntity.components[PortalComponent.self]?.target = worldEntity

// 4. Allow entities to render outside portal boundary
crossingEntity.components.set(PortalCrossingComponent(mode: .positiveY))
```

**Key types:**
- `PortalComponent` — marks entity as a portal window
- `PortalMaterial` — renders the portal surface
- `WorldComponent` — designates the virtual world container
- `PortalCrossingComponent` — allows entities to extend beyond portal boundary (`.positiveY`, etc.)

### 10.4 ManipulationComponent (visionOS 26)

Enable pick-up, move, rotate, scale, and hand-to-hand pass for entities without complex gesture code:

```swift
entity.components.set(ManipulationComponent())
// People can now pick up, move, rotate, scale the entity naturally
```

**SwiftUI equivalent:** `.manipulable()` view modifier.

### 10.5 RealityKit on tvOS

RealityKit is now available on tvOS (new in 2025), in addition to iOS, iPadOS, macOS, and visionOS.

### 10.6 DockingRegionComponent (visionOS 2.0+)

Source: [DockingRegionComponent](https://developer.apple.com/documentation/RealityKit/DockingRegionComponent)

Establishes a fixed docking area for video player windows in immersive environments. Prevents manual repositioning.

```swift
let entity = Entity()
var dockingRegion = DockingRegionComponent()
entity.position = [0, 10, -65]  // Docking position in meters
dockingRegion.width = 75          // 2.4:1 cinematic aspect ratio
entity.components.set(dockingRegion)
```

**Properties:** `width: Float` (meters). Height = width / 2.4 (fixed cinematic ratio).

**RCP template:** Insert > Environment > Video Dock

---

## 11. Transform Fundamentals

Source: [Understanding Transforms](https://developer.apple.com/documentation/visionos/understanding-transforms)

### 11.1 Entity Hierarchy & Coordinate Spaces

- **Tree structure**: every entity has its own coordinate system relative to its parent
- **Transform component**: `translation`, `scale`, `orientation` -- all relative to parent (container), NOT world space
- **Model Space** (local): raw vertex positions as authored
- **World Space**: final position after multiplying transforms up the hierarchy

### 11.2 Transform Math

- 4x4 matrices encode translation, rotation, and scale in a single structure
- `Final Position = Translation x Rotation x Scale x Vertex`
- Matrix multiplication is **associative** but **NOT commutative** -- order matters
- Combined transform of a child = `ParentWorld x ChildLocal`

### 11.3 Root Entity Positioning

- Root entity position is controlled by SwiftUI (`RealityView`) or `SpatialTrackingSession`
- In a volume: RealityView places root at center of volume
- In an immersive space: root is at the world origin

---

## 12. Head & Device Tracking Patterns

Source: [Placing Entities Using Head and Device Transform](https://developer.apple.com/documentation/visionos/placing-entities-using-head-and-device-transform)
Sample: PlacingEntitiesUsingHeadAndDeviceTransform.zip

### 12.1 AnchorEntity(.head)

- `AnchorEntity(.head)` = center of wearer's head (NOT device position) -- immersive space only
- Cannot read `AnchorEntity(.head)` transform directly (returns identity) -- no authorization needed but no access to raw values
- `TrackingMode.once` = anchor at initial head position then stop tracking
- For hand anchor transforms, use `SpatialTrackingSession` with authorization

### 12.2 FollowSystem (Device Tracking via queryDeviceAnchor)

- `queryDeviceAnchor` = device transform (NOT head center) -- immersive space only, no authorization needed
- Uses `WorldTrackingProvider` + `ARKitSession` to get device anchor each frame
- Pattern: create a `FollowComponent`, register a `FollowSystem` that queries device anchor and calls `entity.move(to:relativeTo:duration:timingFunction:)` with `easeInOut` for smooth following
- Register both `FollowSystem` and `FollowComponent`

### 12.3 Guidelines

- Use `entity.move(to:relativeTo:duration:timingFunction:)` with `.easeInOut` for smooth head/device following
- Refer to WWDC2023-10078 and HIG Motion for head-tracked entity best practices

---

## 14. Critical Rules

1. **Always register** custom Components and Systems before use: `MyComponent.registerComponent()`, `MySystem.registerSystem()`
2. **nil relativeTo = world space** in all transform methods
3. **Entity.ComponentSet subscript returns optional** -- always unwrap safely
4. **Systems run on @MainActor** -- avoid blocking operations in `update()`
5. **QueryResult is lazy** -- iterating performs the actual query
6. **Event subscriptions return Cancellable** -- store the token to keep alive
7. **clone(recursive: true)** clones the entire subtree
8. **preservingWorldTransform** controls whether world position is maintained when reparenting
9. **InputTargetComponent + CollisionComponent** are both required for entity to receive gestures
10. **OpacityComponent multiplies down hierarchy** -- parent at 0.5 + child at 0.5 = effective 0.25


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
