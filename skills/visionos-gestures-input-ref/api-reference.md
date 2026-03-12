# API Reference

## 4. RealityKit Input Components

### 4.1 InputTargetComponent

**Required** for entity to receive gesture input.

```swift
struct InputTargetComponent: Component  // iOS 18.0+, visionOS 1.0+

init(allowedInputTypes: InputType = [.direct, .indirect])

var allowedInputTypes: InputType
var isEnabled: Bool
```

**InputType Options:**

| Type | Description |
|------|-------------|
| `.direct` | Hand touch (direct manipulation, close range) |
| `.indirect` | Pinch ray (far-field, look + pinch) |
| `.gaze` | Eye tracking |

Propagates to descendants hierarchically.

### 4.2 CollisionComponent (Required for Input)

Entities must have both `InputTargetComponent` AND `CollisionComponent` for hit testing.

```swift
// Input-only collision (no physics interaction)
entity.components.set(InputTargetComponent(allowedInputTypes: [.indirect]))
entity.components.set(CollisionComponent(
    shapes: [.generateSphere(radius: 0.1)],
    filter: CollisionFilter(group: [], mask: [])  // No physics, input only
))
```

### 4.3 ManipulationComponent (visionOS 26.0+)

High-level drag/rotate/scale with built-in dynamics and inertia.

```swift
struct ManipulationComponent: Component

// Quick setup
static func configureEntity(
    _ entity: Entity,
    hoverEffect: HoverEffect? = nil,
    allowedInputTypes: InputTargetComponent.InputType = [.direct, .indirect],
    collisionShapes: [ShapeResource]? = nil
)
```

**ManipulationComponent Events:**

| Event | Description |
|-------|-------------|
| `WillBegin` | Manipulation about to start |
| `DidHandOff` | Handed off between direct/indirect |
| `DidUpdateTransform` | Transform changed |
| `WillRelease` | About to release (inertia begins) |
| `WillEnd` | Manipulation ending |

### 4.4 ManipulationEvents (visionOS 26.0+)

Source: [Manipulating Entities with Solid Collisions](https://developer.apple.com/documentation/visionos/manipulating-entities-with-solid-collisions)

Lifecycle events fired by ManipulationComponent. Subscribe via `Scene.subscribe(to:on:_:)`.

**ManipulationEvents.WillBegin**

```swift
struct ManipulationEvents.WillBegin: Event
```

Fired when a manipulation gesture starts on an entity with ManipulationComponent. Use to set up physics state (e.g., switch to kinematic mode, create proxy entity for solid collisions).

**ManipulationEvents.WillRelease**

```swift
struct ManipulationEvents.WillRelease: Event
```

Fired when the entity is released from a manipulation gesture. Use to restore physics state (e.g., switch back to dynamic mode, transfer components back from proxy entity).

**Subscribing:**

```swift
event.entity.scene?.subscribe(to: ManipulationEvents.WillBegin.self,
                              on: event.entity,
                              onManipulationWillBegin).store(in: &subscriptions)
event.entity.scene?.subscribe(to: ManipulationEvents.WillRelease.self,
                              on: event.entity,
                              onManipulationWillRelease).store(in: &subscriptions)
```

**Important:** Subscribe to ManipulationEvents only after ManipulationComponent is added to the entity. Use `ComponentEvents.DidAdd` to detect when ManipulationComponent is set.

---

## 7. Keyboard, Pointer & Game Controllers

### 7.1 Hardware Keyboard

- Full hardware keyboard support via Bluetooth
- Standard keyboard shortcuts work
- `.keyboardShortcut()` modifier

### 7.2 Trackpad / Mouse

- Bluetooth trackpad/mouse supported on visionOS
- Maps to indirect input type
- Scroll gestures supported

### 7.3 Game Controllers

- Bluetooth game controllers (MFi, Xbox, PlayStation)
- Use `GCController` framework
- Map controller input to entity manipulation

---

## 8. HandActivationBehavior & HandGestureShortcut

```swift
// Control how hand gestures activate controls
.handActivationBehavior(.automatic)  // All input modes
.handActivationBehavior(.pinch)      // Pinch only

// Assign hand gesture shortcuts
.handGestureShortcut(.primaryAction)
```

---
