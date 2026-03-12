# Examples & Patterns

## 1. AnimationResource

`@MainActor @preconcurrency class AnimationResource: Resource, Sendable`

### 1.1 Creating Animations

```swift
// From a definition
static func generate(with: any AnimationDefinition) throws -> AnimationResource

// Combine animations
static func sequence(with: [AnimationResource]) throws -> AnimationResource
static func group(with: [AnimationResource]) throws -> AnimationResource

// Repeat
func `repeat`(count: Int) -> AnimationResource
func `repeat`(duration: TimeInterval) -> AnimationResource
```

### 1.2 Properties

```swift
var name: String?
var definition: any AnimationDefinition
```

### 1.3 Playing on Entity

```swift
func playAnimation(
    _ animation: AnimationResource,
    transitionDuration: TimeInterval = 0,
    startsPaused: Bool = false
) -> AnimationPlaybackController

func playAnimation(
    _ animation: AnimationResource,
    transitionDuration: TimeInterval = 0,
    blendLayerOffset: Int = 0,
    separateAnimatedValue: Bool = false,
    startsPaused: Bool = false,
    clock: CMClockOrTimebaseRef? = nil,
    handoffType: AnimationHandoffType = .bind
) -> AnimationPlaybackController

func stopAllAnimations(recursive: Bool = false)
var availableAnimations: [AnimationResource]
```

---

## 2. Animation Types

### 2.1 AnimationDefinition Protocol

All animation types conform to this protocol.

**Required properties:**
`name`, `bindTarget`, `blendLayer`, `speed`, `delay`, `duration`, `offset`, `trimStart`, `trimEnd`, `trimDuration`, `repeatMode`, `fillMode`

**Methods:**
```swift
func trimmed(start: TimeInterval?, end: TimeInterval?, duration: TimeInterval?) -> Self
func repeated(count: Int) -> Self
func repeatingForever() -> Self
```

**Conforming types:** `FromToByAnimation`, `OrbitAnimation`, `SampledAnimation`, `AnimationGroup`, `AnimationView`, `BlendTreeAnimation`, `ActionAnimation`

### 2.2 FromToByAnimation\<Value\>

Interpolates between values. `Value` must conform to `AnimatableData`.

**Supported Value types:** `Float`, `Double`, `Transform`, `simd_quatf`, `SIMD2<Float>`, `SIMD3<Float>`, `SIMD4<Float>`, `JointTransforms`, `BlendShapeWeights`

```swift
init(
    name: String = "",
    from: Value? = nil,
    to: Value? = nil,
    by: Value? = nil,
    duration: TimeInterval = 1.0,
    timing: AnimationTimingFunction = .default,
    isAdditive: Bool = false,
    bindTarget: BindTarget? = nil,
    blendLayer: Int32 = 0,
    repeatMode: AnimationRepeatMode = .none,
    fillMode: AnimationFillMode = .none,
    trimStart: TimeInterval? = nil,
    trimEnd: TimeInterval? = nil,
    trimDuration: TimeInterval? = nil,
    offset: TimeInterval = 0,
    delay: TimeInterval = 0,
    speed: Float = 1.0
)
```

**Interpolation rules:**

| Provided | Behavior |
|----------|----------|
| from + to | Interpolate from → to |
| from + by | Interpolate from → (from + by) |
| from only | from → default |
| to only | default → to |
| to + by | (to - by) → to |
| by only | default → (default + by) |

**Example -- Transform animation:**
```swift
let animation = FromToByAnimation<Transform>(
    name: "moveUp",
    to: Transform(translation: [0, 1, 0]),
    duration: 2.0,
    timing: .easeInOut,
    bindTarget: .transform
)
let resource = try AnimationResource.generate(with: animation)
let controller = entity.playAnimation(resource)
```

### 2.3 OrbitAnimation

Revolves entity around (0,0,0) in local coordinate space.

```swift
init(
    name: String = "",
    duration: TimeInterval = 1.0,
    axis: SIMD3<Float> = [0, 1, 0],
    startTransform: Transform = .identity,
    spinClockwise: Bool = true,
    orientToPath: Bool = true,
    rotationCount: Float = 1.0,
    bindTarget: BindTarget? = nil,
    blendLayer: Int32 = 0,
    repeatMode: AnimationRepeatMode = .none,
    fillMode: AnimationFillMode = .none,
    isAdditive: Bool = false,
    trimStart: TimeInterval? = nil,
    trimEnd: TimeInterval? = nil,
    trimDuration: TimeInterval? = nil,
    offset: TimeInterval = 0,
    delay: TimeInterval = 0,
    speed: Float = 1.0
)
```

| Property | Description |
|----------|-------------|
| `axis` | Rotation axis (default Y-up) |
| `startTransform` | Initial transform (offset from origin = orbit radius) |
| `spinClockwise` | Rotation direction |
| `orientToPath` | Entity faces direction of travel |
| `rotationCount` | Number of full orbits |

**Example:**
```swift
let orbit = OrbitAnimation(
    duration: 5.0,
    axis: [0, 1, 0],
    startTransform: Transform(translation: [2, 0, 0]),
    spinClockwise: true,
    orientToPath: true,
    rotationCount: 1.0,
    bindTarget: .transform
)
let resource = try AnimationResource.generate(with: orbit.repeatingForever())
entity.playAnimation(resource)
```

### 2.4 SampledAnimation\<Value\>

Keyframe-based animation from an array of samples.

```swift
init(
    frames: [Value],
    name: String = "",
    tweenMode: TweenMode = .linear,
    frameInterval: Float = 1.0 / 30.0,
    isAdditive: Bool = false,
    bindTarget: BindTarget? = nil,
    blendLayer: Int32 = 0,
    repeatMode: AnimationRepeatMode = .none,
    fillMode: AnimationFillMode = .none,
    trimStart: TimeInterval? = nil,
    trimEnd: TimeInterval? = nil,
    trimDuration: TimeInterval? = nil,
    offset: TimeInterval = 0,
    delay: TimeInterval = 0,
    speed: Float = 1.0
)
```

| TweenMode | Description |
|-----------|-------------|
| `.linear` | Interpolate between frames |
| `.hold` | Step/snap to each frame |

### 2.5 AnimationGroup

Play multiple animations simultaneously.

```swift
init(
    group: [any AnimationDefinition],
    name: String = "",
    repeatMode: AnimationRepeatMode = .none,
    fillMode: AnimationFillMode = .none,
    trimStart: TimeInterval? = nil,
    trimEnd: TimeInterval? = nil,
    trimDuration: TimeInterval? = nil,
    offset: TimeInterval = 0,
    delay: TimeInterval = 0,
    speed: Float = 1.0
)
```

Use different `delay` values on child animations for sequencing within the group.

### 2.6 AnimationView

Creates a clip/variation by overriding properties of a source animation.

```swift
init(
    source: any AnimationDefinition,
    name: String = "",
    bindTarget: BindTarget? = nil,
    blendLayer: Int32 = 0,
    repeatMode: AnimationRepeatMode = .none,
    fillMode: AnimationFillMode = .none,
    trimStart: TimeInterval? = nil,
    trimEnd: TimeInterval? = nil,
    trimDuration: TimeInterval? = nil,
    offset: TimeInterval = 0,
    delay: TimeInterval = 0,
    speed: Float = 1.0
)
```

`blendLayer` controls compositing order -- higher layers override lower.

### 2.7 BlendTreeAnimation\<Value\>

Blends between multiple animation sources based on weights.

```swift
init(
    _ root: any BlendTreeNode,
    name: String = "",
    isAdditive: Bool = false,
    bindTarget: BindTarget? = nil,
    blendLayer: Int32 = 0,
    repeatMode: AnimationRepeatMode = .none,
    fillMode: AnimationFillMode = .none,
    ...
)
```

**Node types:**
- `BlendTreeSourceNode` -- leaf with animation + weight
- `BlendTreeBlendNode` -- combines child nodes

**BlendWeight:**
- `.value(Float)` -- static weight
- `.bindTarget(_:defaultWeight:)` -- runtime-controllable weight

Weights in a blend node must sum to 1.0.

---

## 7. Blend Shape Animation (BOT-anist Pattern)

Animate mesh deformations using blend shape weights (morph targets):

```swift
// Setup blend shapes from mesh
let meshResource = modelComponent.mesh
let mapping = BlendShapeWeightsMapping(meshResource: meshResource)
var blendComp = BlendShapeWeightsComponent(weightsMapping: mapping)

// Set initial weights (e.g., 7 blend targets: [0, 1, 0, 0, 0, 0, 0])
blendComp.weightSet[0].weights = BlendShapeWeights([0, 1, 0, 0, 0, 0, 0])
entity.components.set(blendComp)
```

### GeometricPinsComponent & Joint Pinning

Attach static entities to animated skeleton joints:

```swift
// Access geometric pins (named transforms on entities)
let pins = entity.pins

// Read skeleton joint transforms
let transforms = skeleton.jointTransforms
var headTransform = jointIndices.reduce(matrix_identity_float4x4) { result, index in
    transforms[index].matrix * result
}

// Position static entity at joint location
headEntity.setTransformMatrix(headTransform * headOffset, relativeTo: skeleton)
```

Use this pattern for modular character assembly (head + body + backpack as separate entities pinned to a shared skeleton).

---

## 9. Physics Motion & Forces

### 9.1 PhysicsMotionComponent

```swift
struct PhysicsMotionComponent: Component

init()
init(linearVelocity: SIMD3<Float>, angularVelocity: SIMD3<Float>)

var linearVelocity: SIMD3<Float>   // meters/second
var angularVelocity: SIMD3<Float>  // radians/second
```

| Body Mode | Behavior |
|-----------|----------|
| Static | Ignored |
| Kinematic | Simulation uses your values each frame |
| Dynamic | Simulation writes its computed values (read-only effectively) |

### 9.2 Forces & Impulses (HasPhysicsBody)

```swift
// Continuous forces (apply every frame)
func addForce(_ force: SIMD3<Float>, relativeTo: Entity?)
func addForce(_ force: SIMD3<Float>, at position: SIMD3<Float>, relativeTo: Entity?)
func addTorque(_ torque: SIMD3<Float>, relativeTo: Entity?)
func clearForcesAndTorques()

// Instantaneous impulses
func applyLinearImpulse(_ impulse: SIMD3<Float>, relativeTo: Entity?)
func applyAngularImpulse(_ impulse: SIMD3<Float>, relativeTo: Entity?)
func applyImpulse(_ impulse: SIMD3<Float>, at position: SIMD3<Float>, relativeTo: Entity?)

// Reset
func resetPhysicsTransform(recursive: Bool)
```

**Force vs Impulse:**
- **Force**: applied continuously each frame. Effect depends on frame rate. Use in System.update().
- **Impulse**: instantaneous velocity change. Frame-rate independent. Use for one-time events (explosions, jumps).

---

## 10. Collision Detection

### 10.1 CollisionComponent

```swift
struct CollisionComponent: Component

init(shapes: [ShapeResource], mode: CollisionComponent.Mode = .default, filter: CollisionFilter = .default)

var shapes: [ShapeResource]
var mode: CollisionComponent.Mode    // .default or .trigger
var filter: CollisionFilter
```

| Mode | Description |
|------|-------------|
| `.default` | Physical collision response |
| `.trigger` | Detect overlap only, no physical response |

### 10.2 CollisionFilter & CollisionGroup

```swift
struct CollisionFilter {
    init(group: CollisionGroup, mask: CollisionGroup)
    static let `default`: CollisionFilter
    static let sensor: CollisionFilter
    var group: CollisionGroup
    var mask: CollisionGroup
}

struct CollisionGroup: OptionSet {
    init(rawValue: UInt32)
    static let `default`: CollisionGroup
    static let all: CollisionGroup
    static let sceneUnderstanding: CollisionGroup
}
```

Two entities collide only when: `(A.group & B.mask) != 0 && (B.group & A.mask) != 0`

### 10.3 CollisionEvents

| Event | Key Properties | Description |
|-------|---------------|-------------|
| `CollisionEvents.Began` | `entityA`, `entityB`, `position`, `impulse`, `impulseDirection`, `penetrationDistance`, `contacts` | First contact |
| `CollisionEvents.Updated` | Same as Began | Every frame during contact |
| `CollisionEvents.Ended` | `entityA`, `entityB` | Objects separated |

```swift
content.subscribe(to: CollisionEvents.Began.self) { event in
    let entityA = event.entityA
    let entityB = event.entityB
    let contactPoint = event.position
}
```

### 10.4 TriggerVolume

Invisible entity that detects overlap without physical response.

```swift
class TriggerVolume: Entity
init(shape: ShapeResource, filter: CollisionFilter = .default)
init(shapes: [ShapeResource], filter: CollisionFilter = .default)
```

Fires `CollisionEvents.Began` / `.Ended` when entities enter/exit.

---

## 11. Physics Materials & Mass

### 11.1 PhysicsMaterialResource

```swift
static let `default`: PhysicsMaterialResource

static func generate(friction: Float, restitution: Float) -> PhysicsMaterialResource

static func generate(
    staticFriction: Float,
    dynamicFriction: Float,
    restitution: Float
) -> PhysicsMaterialResource
```

| Property | Range | Description |
|----------|-------|-------------|
| `friction` | 0.0 - 1.0 | Surface friction |
| `staticFriction` | 0.0 - 1.0 | Friction when stationary |
| `dynamicFriction` | 0.0 - 1.0 | Friction when moving |
| `restitution` | 0.0 - 1.0 | Bounciness (0 = no bounce, 1 = full bounce) |

### 11.2 PhysicsMassProperties

```swift
static let `default`: PhysicsMassProperties  // 1 kg unit sphere

init(mass: Float, inertia: SIMD3<Float>, centerOfMass: (position: SIMD3<Float>, orientation: simd_quatf))
init(shape: ShapeResource, density: Float)
init(shape: ShapeResource, mass: Float)

var mass: Float
var inertia: SIMD3<Float>
var centerOfMass: (position: SIMD3<Float>, orientation: simd_quatf)
```

---

## 15. Compound Collision from Meshes (Game Pattern)

Generate collision shapes from all mesh descendants, offset to a common root:

```swift
func generateCompoundCollision(collisionRoot: Entity, isStatic: Bool) async {
    var shapes = [ShapeResource]()
    collisionRoot.forEachDescendant(withComponent: ModelComponent.self) { entity, model in
        guard var shape = if isStatic {
            try? await ShapeResource.generateStaticMesh(from: model.mesh)
        } else {
            try? await ShapeResource.generateConvex(from: model.mesh)
        } else { return }

        shape = shape.offsetBy(
            rotation: entity.orientation(relativeTo: collisionRoot),
            translation: entity.position(relativeTo: collisionRoot)
        )
        shapes.append(shape)
    }
    collisionRoot.components.set(CollisionComponent(shapes: shapes, mode: .default))
}
```

### PhysicsSimulationComponent as World Root

Transform the simulation entity to move/rotate the entire physics world (camera effect):

```swift
// All physics entities are descendants of the simulation root
let physicsRoot = PhysicsSimulationComponent.nearestSimulationEntity(for: entity)!
let worldToLevel = physicsRoot.transformMatrix(relativeTo: nil).inverse
// Rotating physicsRoot rotates the entire world (inverted camera)
```

See `visionos-game-patterns-ref` for complete game physics patterns (Petite Asteroids).

---

## 16. Solid Collision Proxy Pattern (visionOS 26.0+)

Source: [Manipulating Entities with Solid Collisions](https://developer.apple.com/documentation/visionos/manipulating-entities-with-solid-collisions)

### 16.1 Subscribe to Component Addition

```swift
// Subscribe to component addition to set up manipulation event handlers
scene.subscribe(to: ComponentEvents.DidAdd.self,
                componentType: ManipulateWithSolidCollisionsComponent.self,
                onDidAddManipulateWithSolidCollisionsComponent).store(in: &subscriptions)
```

### 16.2 Subscribe to Manipulation Events

```swift
// Subscribe to manipulation events on entity
event.entity.scene?.subscribe(to: ManipulationEvents.WillBegin.self,
                              on: event.entity,
                              onManipulationWillBegin).store(in: &subscriptions)
event.entity.scene?.subscribe(to: ManipulationEvents.WillRelease.self,
                              on: event.entity,
                              onManipulationWillRelease).store(in: &subscriptions)
```

### 16.3 Transfer Components to Proxy at Gesture Start

```swift
// Transfer physics components from real entity to proxy at gesture start
if let physicsBody = event.entity.components[PhysicsBodyComponent.self] {
    proxy.components.set(physicsBody)
    event.entity.components.remove(PhysicsBodyComponent.self)
}
if var collision = event.entity.components[CollisionComponent.self] {
    collision.filter.group = ManipulateWithSolidCollisionsComponent.proxyGroup
    proxy.components.set(collision)
    event.entity.components.remove(CollisionComponent.self)
}
if let opacity = event.entity.components[OpacityComponent.self] {
    proxy.components.set(opacity)
}
event.entity.components[OpacityComponent.self]?.opacity = 0
```

### 16.4 Apply Force Effects to Pull Proxy

```swift
// Apply force effects to pull proxy toward real entity
let constantForceEffect = ConstantRadialForceEffect(strength: strength * strengthMultiplier)
let dragForceEffect = DragForceEffect(strength: strength)
entity.components.set(ForceEffectComponent(effects: [
    ForceEffect(effect: constantForceEffect, mask: ManipulateWithSolidCollisionsComponent.proxyGroup),
    ForceEffect(effect: dragForceEffect, mask: ManipulateWithSolidCollisionsComponent.proxyGroup)
]))
```

**Flow summary:**
1. `ComponentEvents.DidAdd` fires -> subscribe to `ManipulationEvents`
2. `ManipulationEvents.WillBegin` fires -> create proxy, transfer components, apply forces
3. During gesture: real entity follows hand (invisible), proxy follows via forces (visible, respects collisions)
4. `ManipulationEvents.WillRelease` fires -> transfer components back from proxy to real

---
