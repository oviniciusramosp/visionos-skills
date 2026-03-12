# API Reference

## 3. Animation Playback & Control

### 3.1 AnimationPlaybackController

`@MainActor class AnimationPlaybackController: Hashable, Observable, Sendable`

**State:**

| Property | Type | Description |
|----------|------|-------------|
| `isPlaying` | `Bool` | Currently playing |
| `isPaused` | `Bool` | Paused |
| `isStopped` | `Bool` | Stopped |
| `isComplete` | `Bool` | Reached end |
| `isValid` | `Bool` | Controller still valid |

**Control:**

```swift
func pause()
func resume()
func stop()
func stop(blendOutDuration: TimeInterval)
```

**Timing:**

| Property | Type | Description |
|----------|------|-------------|
| `duration` | `TimeInterval` | Total duration |
| `time` | `TimeInterval` | Current time (get/set) |
| `clock` | `CMClockOrTimebaseRef` | Animation clock |

**Influence:**

| Property | Type | Description |
|----------|------|-------------|
| `speed` | `Float` | Playback speed multiplier |
| `blendFactor` | `Float` | Blend weight (0.0-1.0) |

**Entity:**
```swift
var entity: Entity?
```

### 3.2 AnimationHandoffType

Controls what happens when playing a new animation on an entity that already has one:

| Type | Behavior |
|------|----------|
| `.default` | System decides |
| `.compose` | Layer on top of existing |
| `.stop` | Stop existing, play new |
| `.replace(applyToAllLayers:)` | Replace existing |
| `.snapshotAndReplace(applyToAllLayers:)` | Snapshot current state, then replace |

---

## 6. AnimationLibraryComponent (visionOS 2.0+)

Store named animations on entities.

```swift
struct AnimationLibraryComponent: Component, ExpressibleByDictionaryLiteral

init()
init(animations: [String: AnimationResource])
var animations: AnimationLibraryComponent.AnimationCollection
var defaultAnimation: AnimationResource?
```

**Usage:**
```swift
var library = AnimationLibraryComponent()
library.animations["walk"] = walkAnimation
library.animations["run"] = runAnimation
entity.components.set(library)

// Retrieve
let walk = entity.components[AnimationLibraryComponent.self]?.animations["walk"]
```

---

## 8. Common Animation Enums

### AnimationRepeatMode

| Value | Description |
|-------|-------------|
| `.none` | Play once |
| `.repeat` | Loop from start |
| `.cumulative` | Loop, accumulating values |
| `.autoReverse` | Ping-pong |

### AnimationFillMode (OptionSet)

| Value | Description |
|-------|-------------|
| `.none` | No fill |
| `.forwards` | Hold final value |
| `.backwards` | Apply initial value during delay |
| `.both` | Both forwards and backwards |

### AnimationTimingFunction

| Value | Description |
|-------|-------------|
| `.default` | System default easing |
| `.linear` | Constant speed |
| `.easeIn` | Accelerate |
| `.easeOut` | Decelerate |
| `.easeInOut` | Accelerate then decelerate |
| `.cubicBezier(controlPoint1:controlPoint2:)` | Custom cubic bezier |

---

## 8. Physics Bodies

### 8.1 PhysicsBodyComponent

```swift
struct PhysicsBodyComponent: Component, Equatable

// Initializers
init()
init(massProperties: PhysicsMassProperties, material: PhysicsMaterialResource?, mode: PhysicsBodyMode)
init(shapes: [ShapeResource], density: Float, material: PhysicsMaterialResource?, mode: PhysicsBodyMode)
init(shapes: [ShapeResource], mass: Float, material: PhysicsMaterialResource?, mode: PhysicsBodyMode)
```

| Property | Type | Description |
|----------|------|-------------|
| `mode` | `PhysicsBodyMode` | .static / .dynamic / .kinematic |
| `material` | `PhysicsMaterialResource` | Friction and restitution |
| `massProperties` | `PhysicsMassProperties` | Mass, inertia, center of mass |
| `isContinuousCollisionDetectionEnabled` | `Bool` | CCD for fast objects |
| `isAffectedByGravity` | `Bool` | Gravity influence |
| `linearDamping` | `Float` | Linear velocity damping |
| `angularDamping` | `Float` | Angular velocity damping |
| `isTranslationLocked` | `(x: Bool, y: Bool, z: Bool)` | Lock translation axes |
| `isRotationLocked` | `(x: Bool, y: Bool, z: Bool)` | Lock rotation axes |

**Requires BOTH `PhysicsBodyComponent` AND `CollisionComponent`.**

### 8.2 PhysicsBodyMode

| Mode | Description |
|------|-------------|
| `.static` | Never moves. Infinite mass. Use for floors, walls. |
| `.kinematic` | You control movement. Not affected by forces. |
| `.dynamic` | Physics simulation controls movement. Responds to forces/collisions. |

---

## 12. Physics Joints (visionOS 2.0+)

### 12.1 PhysicsJoint Protocol

```swift
protocol PhysicsJoint: Equatable {
    var pin0: GeometricPin { get }
    var pin1: GeometricPin { get }
    var isActive: Bool { get set }
    var checksForInternalCollisions: Bool { get set }
    func addToSimulation() throws -> Entity
}
```

### 12.2 Joint Types

| Type | DOF | Use Case |
|------|-----|----------|
| `PhysicsFixedJoint` | 0 | Weld objects rigidly |
| `PhysicsRevoluteJoint` | 1 rotation | Hinges, wheels, doors |
| `PhysicsPrismaticJoint` | 1 translation | Sliders, pistons |
| `PhysicsSphericalJoint` | 3 rotation | Ball-and-socket |
| `PhysicsDistanceJoint` | distance constraint | Springs, ropes |
| `PhysicsCustomJoint` | 6 configurable | Custom constraints per axis |

### 12.3 GeometricPin

Defines attachment point on an entity.

```swift
init(named: String, offsetPosition: SIMD3<Float>, offsetOrientation: simd_quatf)
init(named: String, skeletalJointName: String, offsetPosition: SIMD3<Float>, offsetOrientation: simd_quatf)

// Create via entity:
entity.pins.set(named: "hinge", position: [0, 0.5, 0], orientation: .identity)
let pin = entity.pins[named: "hinge"]
```

### 12.4 Joint Example

```swift
// Create pins
doorFrame.pins.set(named: "hingePoint", position: [0.5, 0, 0])
door.pins.set(named: "hingePoint", position: [-0.5, 0, 0])

// Create revolute joint (hinge)
var joint = PhysicsRevoluteJoint(
    pin0: doorFrame.pins[named: "hingePoint"]!,
    pin1: door.pins[named: "hingePoint"]!
)
joint.checksForInternalCollisions = false

// Add to simulation
try joint.addToSimulation()
```

### 12.5 Joint Best Practices

- `pin0` should be on the kinematic/heavier entity
- Match masses of connected entities when possible
- Ensure initial entity positions satisfy joint constraints
- Set `checksForInternalCollisions = false` for connected entities

---

## 14. Physics Simulation

### 14.1 PhysicsSimulationComponent (visionOS 1.0+)

Add to a root entity to customize physics for its subtree.

```swift
struct PhysicsSimulationComponent: Component

var gravity: SIMD3<Float>                    // Default: [0, -9.81, 0]
var collisionOptions: CollisionOptions
var solverIterations: SolverIterations
var clock: CMClockOrTimebase

static func nearestSimulationEntity(for entity: Entity) -> Entity?
```

### 14.2 PhysicsSimulationEvents

| Event | Description |
|-------|-------------|
| `PhysicsSimulationEvents.WillSimulate` | Before simulation step |
| `PhysicsSimulationEvents.DidSimulate` | After simulation step |

---

## 15. Force Effects & Manipulation Events (visionOS 26.0+)

Source: [Manipulating Entities with Solid Collisions](https://developer.apple.com/documentation/visionos/manipulating-entities-with-solid-collisions)

### 15.1 ForceEffectComponent

Defines force effects that an entity exerts on nearby physics bodies.

```swift
struct ForceEffectComponent: Component
init(effects: [ForceEffect])
```

### 15.2 ForceEffect

Wrapper combining a force effect with a collision group mask to control which bodies are affected.

```swift
struct ForceEffect
init(effect: any ForceEffectProtocol, mask: CollisionGroup)
```

### 15.3 ConstantRadialForceEffect

Pulls objects toward the entity's center with constant strength.

```swift
struct ConstantRadialForceEffect: ForceEffectProtocol
init(strength: Float)
```

### 15.4 DragForceEffect

Slows physics bodies proportional to their velocity. Use alongside `ConstantRadialForceEffect` to prevent orbiting.

```swift
struct DragForceEffect: ForceEffectProtocol
init(strength: Float)
```

### 15.5 ManipulationEvents

| Event | Description |
|-------|-------------|
| `ManipulationEvents.WillBegin` | Fires when a manipulation gesture starts on an entity |
| `ManipulationEvents.WillRelease` | Fires when the entity is released from manipulation |

### 15.6 ComponentEvents

| Event | Description |
|-------|-------------|
| `ComponentEvents.DidAdd` | Fires after a component is added to an entity |

Subscribe with component type filter:
```swift
scene.subscribe(to: ComponentEvents.DidAdd.self,
                componentType: SomeComponent.self,
                handler).store(in: &subscriptions)
```

### 15.7 CollisionGroup for Force Masking

```swift
struct CollisionGroup: OptionSet {
    init(rawValue: UInt32)
}

// Define custom group for proxy entities
static let proxyGroup = CollisionGroup(rawValue: 1 << 10)

// Assign group to collision filter
collision.filter.group = proxyGroup

// Target force effects to specific groups via mask
ForceEffect(effect: someEffect, mask: proxyGroup)
```

---
