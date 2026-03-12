# Examples & Patterns

## 2. Gesture Composition

### 2.1 Composition Methods

```swift
// Play simultaneously
gesture1.simultaneously(with: gesture2)
// Returns: SimultaneousGesture<Gesture1, Gesture2>

// Play in sequence
gesture1.sequenced(before: gesture2)
// Returns: SequenceGesture<Gesture1, Gesture2>

// First match wins
gesture1.exclusively(before: gesture2)
// Returns: ExclusiveGesture<Gesture1, Gesture2>
```

### 2.2 View Modifiers

```swift
.gesture(myGesture)                    // Standard priority
.simultaneousGesture(myGesture)        // Alongside other gestures
.highPriorityGesture(myGesture)        // Takes precedence
```

### 2.3 @GestureState

Transient state that auto-resets when gesture ends.

```swift
@GestureState private var dragOffset: CGSize = .zero

var body: some View {
    MyView()
        .offset(dragOffset)
        .gesture(
            DragGesture()
                .updating($dragOffset) { value, state, _ in
                    state = value.translation
                }
        )
}
```

### 2.4 Common Composition: Drag + Rotate + Scale

```swift
// Simultaneous drag, rotate, and scale
let dragGesture = DragGesture()
    .targetedToAnyEntity()
    .onChanged { value in /* move */ }

let rotateGesture = RotateGesture3D()
    .targetedToAnyEntity()
    .onChanged { value in /* rotate */ }

let scaleGesture = MagnifyGesture()
    .targetedToAnyEntity()
    .onChanged { value in /* scale */ }

RealityView { content in ... }
    .gesture(dragGesture)
    .simultaneousGesture(rotateGesture)
    .simultaneousGesture(scaleGesture)
```

---

## 3. Entity-Targeted Gestures

### 3.1 Targeting Methods (visionOS 1.0+)

```swift
// Target specific entity
gesture.targetedToEntity(myEntity)

// Target any entity with InputTargetComponent + CollisionComponent
gesture.targetedToAnyEntity()

// Target entities matching a query predicate (iOS 18+)
gesture.targetedToEntity(where: .has(MyComponent.self))
```

All return `some Gesture<EntityTargetValue<Self.Value>>`.

### 3.2 EntityTargetValue\<Value\>

`@dynamicMemberLookup struct EntityTargetValue<Value>`

| Property | Type | Description |
|----------|------|-------------|
| `entity` | `Entity` | The targeted entity |
| `gestureValue` | `Value` | Original gesture value |
| Dynamic members | Various | Forwards to `gestureValue` |

**Coordinate Conversion (RealityCoordinateSpaceConverting):**

```swift
// Convert between coordinate spaces
value.convert(Point3D, from: .local, to: .scene)
value.convert(Vector3D, from: .local, to: .scene)
value.convert(Rotation3D, from: .local, to: .scene)
value.convert(Size3D, from: .local, to: .scene)

// Available coordinate spaces: .local, .scene, .global, .immersiveSpace
// .global = world space, .scene = entity's scene space
value.convert(value.translation3D, from: .global, to: .scene)

// Unproject 2D to 3D
value.unproject(CGPoint, from: .local, ontoPlane: .init(normal: [0,1,0], point: .zero))
```

### 3.3 Interactive 3D Model Pattern (Drag + Scale)

Complete pattern for movable, scalable 3D entities:

```swift
struct InteractiveModelView: View {
    @State var initialPosition: SIMD3<Float>? = nil
    @State var initialScale: SIMD3<Float>? = nil

    // Lock y-axis to keep entity grounded
    var grounded: (SIMD3<Float>) -> SIMD3<Float> = { .init(x: $0.x, y: 0, z: $0.z) }

    var dragGesture: some Gesture {
        DragGesture()
            .targetedToAnyEntity()
            .onChanged { value in
                let entity = value.entity
                if initialPosition == nil { initialPosition = entity.position }
                let movement = value.convert(value.translation3D, from: .global, to: .scene)
                entity.position = (initialPosition ?? .zero) + grounded(SIMD3<Float>(movement))
            }
            .onEnded { _ in initialPosition = nil }
    }

    var scaleGesture: some Gesture {
        MagnifyGesture()
            .targetedToAnyEntity()
            .onChanged { value in
                let entity = value.entity
                if initialScale == nil { initialScale = entity.scale }
                entity.scale = (initialScale ?? .one) * Float(value.magnification)
            }
            .onEnded { _ in initialScale = nil }
    }

    var body: some View {
        RealityView { content in
            guard let model = try? await ModelEntity(named: "MyModel") else { return }

            // Bounds-based collision setup
            let bounds = model.visualBounds(relativeTo: nil)
            let meshBounds = model.model!.mesh.bounds
            let boxShape = ShapeResource.generateBox(
                width: meshBounds.max.x - meshBounds.min.x,
                height: meshBounds.max.y - meshBounds.min.y,
                depth: meshBounds.max.z - meshBounds.min.z
            )
            model.components.set(CollisionComponent(shapes: [boxShape]))
            model.components.set(InputTargetComponent())

            // Ground entity and push back by bounding radius
            model.position.y -= bounds.min.y
            model.position.z -= bounds.boundingRadius

            content.add(model)
        }
        .gesture(dragGesture)
        .gesture(scaleGesture)
    }
}
```

**Key patterns:**
- Store `initialPosition`/`initialScale` on gesture start, reset to `nil` on end
- Convert drag `translation3D` from `.global` to `.scene` coordinate space
- Ground entity: `position.y -= bounds.min.y`
- Lock y-axis during drag to prevent floating
- `ShapeResource.generateBox(width:height:depth:)` from mesh bounds for precise collision
- Both `CollisionComponent` AND `InputTargetComponent` required for interaction

---

## 5. Hand Tracking (ARKit)

### 5.1 HandTrackingProvider

```swift
final class HandTrackingProvider: DataProvider  // visionOS 1.0+

// Async stream of updates
var anchorUpdates: AnchorUpdateSequence<HandAnchor>

// Latest data (polling)
var latestAnchors: (leftHand: HandAnchor?, rightHand: HandAnchor?)

// Historical data
func handAnchors(at timestamp: TimeInterval) -> (leftHand: HandAnchor?, rightHand: HandAnchor?)

static var isSupported: Bool
static var requiredAuthorizations: [ARKitSession.AuthorizationType]
```

### 5.2 HandAnchor

```swift
struct HandAnchor {
    var originFromAnchorTransform: simd_float4x4  // World-space transform
    var handSkeleton: HandSkeleton?                // Skeleton data
    var chirality: HandAnchor.Chirality            // .left or .right
    var isTracked: Bool
}
```

### 5.3 HandSkeleton

```swift
struct HandSkeleton {
    func joint(_ name: JointName) -> Joint
    var allJoints: [Joint]
    static var neutralPose: HandSkeleton
}
```

### 5.4 HandSkeleton.Joint

```swift
struct Joint {
    var anchorFromJointTransform: simd_float4x4   // Joint transform relative to hand anchor
    var parentFromJointTransform: simd_float4x4   // Joint transform relative to parent joint
    var parentJoint: Joint?
    var isTracked: Bool
}
```

### 5.5 All 27 Joint Names

**Wrist/Forearm:**
- `.wrist`, `.forearmWrist`, `.forearmArm`

**Thumb (4):**
- `.thumbKnuckle`, `.thumbIntermediateBase`, `.thumbIntermediateTip`, `.thumbTip`

**Index Finger (5):**
- `.indexFingerMetacarpal`, `.indexFingerKnuckle`, `.indexFingerIntermediateBase`, `.indexFingerIntermediateTip`, `.indexFingerTip`

**Middle Finger (5):**
- `.middleFingerMetacarpal`, `.middleFingerKnuckle`, `.middleFingerIntermediateBase`, `.middleFingerIntermediateTip`, `.middleFingerTip`

**Ring Finger (5):**
- `.ringFingerMetacarpal`, `.ringFingerKnuckle`, `.ringFingerIntermediateBase`, `.ringFingerIntermediateTip`, `.ringFingerTip`

**Little Finger (5):**
- `.littleFingerMetacarpal`, `.littleFingerKnuckle`, `.littleFingerIntermediateBase`, `.littleFingerIntermediateTip`, `.littleFingerTip`

### 5.6 Usage Pattern

```swift
let session = ARKitSession()
let handTracking = HandTrackingProvider()

// Request authorization
let auth = await session.requestAuthorization(for: [.handTracking])
guard auth[.handTracking] == .allowed else { return }

// Run provider
try await session.run([handTracking])

// Process updates
for await update in handTracking.anchorUpdates {
    let hand = update.anchor
    guard hand.isTracked, let skeleton = hand.handSkeleton else { continue }

    let thumbTip = skeleton.joint(.thumbTip)
    let indexTip = skeleton.joint(.indexFingerTip)

    // Get world-space positions
    let thumbPos = hand.originFromAnchorTransform * thumbTip.anchorFromJointTransform
    let indexPos = hand.originFromAnchorTransform * indexTip.anchorFromJointTransform

    // Calculate pinch distance
    let distance = simd_distance(
        SIMD3<Float>(thumbPos.columns.3.x, thumbPos.columns.3.y, thumbPos.columns.3.z),
        SIMD3<Float>(indexPos.columns.3.x, indexPos.columns.3.y, indexPos.columns.3.z)
    )
}
```

Info.plist required: `NSHandsTrackingUsageDescription`

### 5.3 Custom Two-Hand Gesture Recognition (Happy Beam Pattern)

Detect a custom gesture (e.g., heart shape) by comparing joint positions across both hands:

```swift
// Get joint world positions for both hands
let leftThumbTip = matrix_multiply(
    leftHand.originFromAnchorTransform,
    leftHand.handSkeleton!.joint(.thumbTip).anchorFromJointTransform
).columns.3.xyz

let rightIndexTip = matrix_multiply(
    rightHand.originFromAnchorTransform,
    rightHand.handSkeleton!.joint(.indexFingerTip).anchorFromJointTransform
).columns.3.xyz

// Distance threshold for gesture recognition (e.g., 4cm)
let fingersClose = distance(leftIndexTip, rightIndexTip) < 0.04
let thumbsClose = distance(leftThumbTip, rightThumbTip) < 0.04
guard fingersClose && thumbsClose else { return nil }

// Compute gesture midpoint and orientation
let midpoint = (leftThumbTip + rightIndexTip) / 2
let xAxis = normalize(rightThumbKnuckle - leftThumbKnuckle)
let yAxis = normalize(rightIndexTip - rightThumbTip)
let zAxis = normalize(cross(xAxis, yAxis))

// Build transform matrix for beam/effect origin
let gestureTransform = simd_matrix(
    SIMD4(xAxis.x, xAxis.y, xAxis.z, 0),
    SIMD4(yAxis.x, yAxis.y, yAxis.z, 0),
    SIMD4(zAxis.x, zAxis.y, zAxis.z, 0),
    SIMD4(midpoint.x, midpoint.y, midpoint.z, 1)
)
```

Key pattern: use `cross()` of two hand axes to derive the beam/effect direction, `normalize()` all axes.

---

## 6. Eye Tracking & Hover

### 6.1 Privacy Model

- **Apps never receive raw eye position data**
- System uses gaze internally for "look + pinch" interaction
- Hover effects are rendered out-of-process by the system
- Eye position is exposed only through hover state (boolean)

### 6.2 SwiftUI Hover

```swift
// Boolean hover state
.onHover { isHovering in
    // true when user looks at this view
}

// Continuous hover with coordinates
.onContinuousHover(coordinateSpace: .local) { phase in
    switch phase {
    case .active(let location):
        // User is looking here
    case .ended:
        // User looked away
    }
}
```

### 6.3 Hover Effects

```swift
// SwiftUI built-in
.hoverEffect()                    // .automatic (system decides)
.hoverEffect(.highlight)          // Brightens
.hoverEffect(.lift)               // Lifts toward user

// Custom hover effect (visionOS 2+)
struct MyHoverEffect: CustomHoverEffect {
    func body(content: Content) -> some CustomHoverEffect {
        content
            .hoverEffect { effect, isActive, _ in
                effect.scaleEffect(isActive ? 1.1 : 1.0)
                    .animation(.easeInOut, value: isActive)
            }
    }
}

.hoverEffect(MyHoverEffect())
```

### 6.4 RealityKit HoverEffectComponent

```swift
// Required: InputTargetComponent + CollisionComponent + HoverEffectComponent
entity.components.set(HoverEffectComponent())                                    // Default spotlight
entity.components.set(HoverEffectComponent(.spotlight(color: .white, strength: 1.0)))
entity.components.set(HoverEffectComponent(.highlight(color: .blue, strength: 0.5)))
entity.components.set(HoverEffectComponent(.shader(fadeInDuration: 0.15, fadeOutDuration: 0.15)))
```

---

## 9. Input Best Practices

### 9.1 Comfort Guidelines

| Guideline | Value |
|-----------|-------|
| Minimum tap target | **60pt** (size + spacing) |
| Comfortable interaction zone | Arms-length, slightly below eye level |
| Avoid sustained arm raise | Keep interactions below shoulder height |
| Provide visual feedback | Hover effects on all interactive elements |
| Support all input modes | Eyes + hands, Pointer Control, Dwell Control, Voice Control |

### 9.2 Direct vs Indirect Interaction

| Aspect | Direct (.direct) | Indirect (.indirect) |
|--------|------------------|---------------------|
| Range | Close (arm's length) | Far-field |
| Input | Hand touch/grab | Look + pinch ray |
| Use case | Manipulation, precision | Selection, UI interaction |
| Fatigue | Higher (arms extended) | Lower (hands at side) |

### 9.3 Gesture Affordances

- Always add `HoverEffectComponent` to interactive RealityKit entities
- Use `.hoverEffect()` on interactive SwiftUI views
- Provide visual cues for draggable, rotatable, scalable objects
- Use `InputTargetComponent` with appropriate input types

---

## 10. Dual-Input Gesture Classification (Game Pattern)

Use `SpatialEventGesture` with chirality to allow simultaneous actions (e.g., one hand moves, other hand jumps):

```swift
// Track active spatial events by ID
@State var activeSpatialEvents: [SpatialEventCollection.Event.ID: SpatialEventState] = [:]

// Classification logic: if one hand is already dragging, the other must be a pinch
func classifyUnresolvedSpatialEvents() {
    for (id, event) in activeSpatialEvents where event.classification == .unresolved {
        if activeSpatialEvents.values.contains(where: { $0.classification == .drag }) {
            activeSpatialEvents[id]?.classification = .pinch
        } else if length_squared(event.translation) > dragMinimumDistance {
            activeSpatialEvents[id]?.classification = .drag
        }
    }
}
```

See `visionos-game-patterns-ref` for complete dual-input implementation (Petite Asteroids).

---

## 11. Object Manipulation API (visionOS 26) -- WWDC25-274

Source: [Better together: SwiftUI and RealityKit](https://developer.apple.com/videos/play/wwdc2025/274/)

### 11.1 SwiftUI `.manipulable()` Modifier

One-line natural hand interaction for 3D models. Objects rotate intuitively as if held in a real hand.

```swift
// Basic manipulation (move, rotate, scale)
Model3D(url: url)
    .manipulable()

// Selective operations
Model3D(url: url)
    .manipulable(
        operations: [.translation, .primaryRotation, .secondaryRotation]
    )

// With inertia
Model3D(url: url)
    .manipulable(inertia: .high)
```

### 11.2 RealityKit ManipulationComponent

`ManipulationComponent.configureEntity()` automatically adds: `ManipulationComponent`, `CollisionComponent`, `InputTargetComponent`, `HoverEffectComponent`.

```swift
RealityView { content in
    let sparky = await loadSparky()
    content.add(sparky)
    ManipulationComponent.configureEntity(sparky)
}
```

#### Customized Configuration

```swift
ManipulationComponent.configureEntity(
    sparky,
    hoverEffect: .spotlight(.init(color: .purple)),
    allowedInputTypes: .all,
    collisionShapes: myCollisionShapes()
)
```

### 11.3 ManipulationEvents

Subscribe to lifecycle events for custom behavior:

```swift
public enum ManipulationEvents {
    public struct WillBegin: Event { }
    public struct DidUpdateTransform: Event { }
    public struct WillRelease: Event { }
    public struct WillEnd: Event { }
    public struct DidHandOff: Event { }
}
```

#### Custom Audio on Handoff

```swift
RealityView { content in
    let sparky = await loadSparky()
    content.add(sparky)

    var manipulation = ManipulationComponent()
    manipulation.audioConfiguration = .none
    sparky.components.set(manipulation)

    didHandOff = content.subscribe(to: ManipulationEvents.DidHandOff.self) { event in
        sparky.playAudio(handoffSound)
    }
}
```

### 11.4 Manipulation Capabilities

| Capability | Input |
|---|---|
| Move | Single hand |
| Rotate | One or both hands |
| Scale | Pinch + drag both hands |
| Hand-to-hand pass | Release from one hand, grab with other |
| Default sounds | On begin, handoff, release |

### 11.5 GestureComponent (visionOS 26)

Attach SwiftUI gestures directly to RealityKit entities without going through RealityView as intermediary.

```swift
bolts.components.set(GestureComponent(
    TapGesture().onEnded {
        nameSign.isEnabled.toggle()
    }
))
```

**Pro tip:** Always add both `InputTargetComponent` and `CollisionComponent` to gesture targets. Gesture values are reported in entity's coordinate space by default.

---

## 12. Spatial Accessories (visionOS 26) -- WWDC25-317

Source: [What's new in visionOS 26](https://developer.apple.com/videos/play/wwdc2025/317/)

### 12.1 PlayStation VR2 Sense Controller

- Tracked wirelessly in 6 degrees of freedom
- Supports hand breakthrough and system navigation
- System-level gestures (e.g., tap) work out of the box
- Haptic feedback integration

### 12.2 Logitech Muse

- Designed for precision tasks (drawing, sculpting)
- Four sensors with variable input on tip and side button
- Haptic feedback integration

### 12.3 Game Controllers (DualSense, Xbox)

- DualSense, Xbox Series X|S, Xbox One controllers
- Now break through virtual content by default, even during immersive gameplay

### 12.4 Discovery & Tracking APIs

```swift
import GameController

// Discover Bluetooth controllers (GameController framework)
NotificationCenter.default.addObserver(
    forName: .GCControllerDidConnect,
    object: nil,
    queue: .main
) { notification in
    if let controller = notification.object as? GCController {
        // Configure controller input handling
    }
}

// For tracking spatial accessories:
// - Use RealityKit for standard spatial apps
// - Use ARKit for custom Metal/Compositor Services renderers
```

---

## 13. ManipulationComponent Physics Pattern (WWDC25-287)

Source: [What's new in RealityKit](https://developer.apple.com/videos/play/wwdc2025/287/)

### 13.1 Setup with Physics

Complete pattern for grab-and-drop with physics:

```swift
// Setup entity with ManipulationComponent + PhysicsBodyComponent
let entity = try await ModelEntity(named: "object.usdz")
let shapes = try await ShapeResource.generateConvex(from: entity.model!.mesh)

ManipulationComponent.configureEntity(entity, collisionShapes: [shapes])
var manipulationComponent = ManipulationComponent()
manipulationComponent.releaseBehavior = .stay  // Don't snap back
entity.components.set(manipulationComponent)

entity.components.set(PhysicsBodyComponent(mode: .dynamic))
```

### 13.2 Physics Mode Switching on Manipulation Events

```swift
// Pause physics while object is held
willBegin = content.subscribe(to: ManipulationEvents.WillBegin.self) { event in
    if var physicsBody = event.entity.components[PhysicsBodyComponent.self] {
        physicsBody.mode = .kinematic  // No gravity while held
        event.entity.components.set(physicsBody)
    }
}

// Resume physics when released — object drops with gravity
willEnd = content.subscribe(to: ManipulationEvents.WillEnd.self) { event in
    if var physicsBody = event.entity.components[PhysicsBodyComponent.self] {
        physicsBody.mode = .dynamic  // Gravity resumes
        event.entity.components.set(physicsBody)
    }
}
```

### 13.3 Scene Understanding for Environmental Collisions

Enable room mesh collision so dropped objects land on real surfaces:

```swift
let configuration = SpatialTrackingSession.Configuration(
    tracking: [.plane],
    sceneUnderstanding: [.collision, .physics]
)
await spatialTrackingSession.run(configuration)
```

## Section 13.4: ManipulationEvents Subscription & Solid Collision Proxy Pattern

Source: [Manipulating Entities with Solid Collisions](https://developer.apple.com/documentation/visionos/manipulating-entities-with-solid-collisions)
Sample: ManipulateWithSolidCollisions.zip (visionOS 26.0+)

ManipulationComponent enables fluid pick-up/move/rotate/scale, but entities pass through colliders during gesture (motion is gesture-driven, not physics-driven).

### ManipulationEvents API

| Event | When |
|---|---|
| `ManipulationEvents.WillBegin` | Manipulation gesture starts |
| `ManipulationEvents.WillRelease` | Entity is released |

### Subscribing to ManipulationEvents on a Specific Entity

```swift
// Subscribe to manipulation events on a specific entity
event.entity.scene?.subscribe(to: ManipulationEvents.WillBegin.self,
                              on: event.entity,
                              onManipulationWillBegin).store(in: &subscriptions)
event.entity.scene?.subscribe(to: ManipulationEvents.WillRelease.self,
                              on: event.entity,
                              onManipulationWillRelease).store(in: &subscriptions)
```

### Solid Collision Workaround -- Proxy Entity Pattern

During manipulation gesture, ManipulationComponent motion bypasses physics -- entities pass through colliders. To get solid collision behavior during manipulation, use the proxy entity pattern:

1. At `WillBegin`: create a proxy entity driven by `ForceEffectComponent` (physics-driven)
2. Proxy respects solid collisions while real entity follows hand
3. Transfer `PhysicsBodyComponent` + `CollisionComponent` from real entity to proxy
4. At `WillRelease`: transfer components back from proxy to real entity

**Key rules:**
- ManipulationComponent motion bypasses physics -- entities pass through colliders
- For solid collision behavior during manipulation, use the proxy entity pattern
- Subscribe to ManipulationEvents only after ManipulationComponent is added (use `ComponentEvents.DidAdd`)
- Use `CollisionGroup` masks to isolate proxy physics interactions
- See `visionos-realitykit-animation-physics-ref` for full ForceEffect details

---

## Section 14: Spatial Accessory Input (WWDC25-289)

Source: [Explore spatial accessory input on visionOS](https://developer.apple.com/videos/play/wwdc2025/289/)

### 14.1 Discover Spatial Accessory Connection (GCStylus)

```swift
import GameController

NotificationCenter.default.addObserver(
    forName: NSNotification.Name.GCStylusDidConnect,
    object: nil,
    queue: nil
) { notification in
    if let stylus = notification.object as? GCStylus,
       stylus.productCategory == GCProductCategorySpatialStylus {
        // Spatial stylus connected
        setupSpatialAccessory(device: stylus)
    }
}
```

### 14.2 Discover Spatial Controller Connection

```swift
NotificationCenter.default.addObserver(
    forName: NSNotification.Name.GCControllerDidConnect,
    object: nil,
    queue: nil
) { notification in
    if let controller = notification.object as? GCController,
       controller.productCategory == GCProductCategorySpatialController {
        // Spatial controller connected (e.g., PS VR2 Sense)
    }
}
```

### 14.3 Anchor Virtual Content to Accessory

```swift
import RealityKit

func setupSpatialAccessory(device: GCDevice) async throws {
    let source = try await AnchoringComponent.AccessoryAnchoringSource(device: device)

    guard let location = source.locationName(named: "aim") else { return }

    let sculptingEntity = AnchorEntity(
        .accessory(from: source, location: location),
        trackingMode: .predicted  // Low latency, may overshoot on jerky movements
    )
    // .continuous tracking mode: higher accuracy, no overshoot, higher latency
}
```

**Accessory Anchor Locations:**

| Accessory | Available Locations |
|-----------|-------------------|
| PS VR2 Sense Controller | `aim`, `grip`, `gripSurface` |
| Logitech Muse | `aim` |

**Tracking Modes:**

| Mode | Latency | Accuracy | Overshoot |
|------|---------|----------|-----------|
| `.predicted` | Low | Good | May overshoot on jerky moves |
| `.continuous` | Higher | Higher | No overshoot |

### 14.4 SpatialTrackingSession for Accessory Transforms

```swift
let session = SpatialTrackingSession()
let configuration = SpatialTrackingSession.Configuration(
    tracking: [.accessory]
)
await session.run(configuration)
// Now AnchorEntity transforms for accessories are available
```

### 14.5 Get ARKit AccessoryAnchor from RealityKit AnchorEntity

```swift
import ARKit

func getAccessoryAnchor(entity: AnchorEntity) -> AccessoryAnchor? {
    if let component = entity.components[ARKitAnchorComponent.self],
       let accessoryAnchor = component.anchor as? AccessoryAnchor {
        return accessoryAnchor
    }
    return nil
}

// AccessoryAnchor properties:
// - heldChirality: which hand holds the accessory (.left, .right)
// - relativeMotion: relative movement in space
// - relativeRotation: relative rotational movement
// - trackingState: tracking quality
```

### 14.6 Haptics on Spatial Accessory

```swift
import CoreHaptics

let stylus: GCStylus = ...

guard let haptics = stylus.haptics else { return }
guard let engine: CHHapticEngine = haptics.createEngine(
    withLocality: .default
) else { return }

try? engine.start()
// Use CHHapticPattern to play haptic feedback
```

### 14.7 SwiftUI Gesture + Game Controller Input

```swift
// Receive both standard hand gestures AND game controller input
MyView()
    .handlesGameControllerEvents(.gamepad)
    .receivesEventsInView()

// SpatialEventGesture chirality is populated for spatial accessories
```

### 14.8 Design Considerations

- Works in both **Full Space** and **Shared Space** apps
- Only the currently focused and authorized app can track accessory movements
- Use `.persistentSystemOverlays(.hidden)` and `.upperLimbVisibility(.hidden)` for immersive full space apps
- Offer adaptive support for both hands and accessories
- App Store badges: "Spatial game controller support" or "Spatial game controller required"
- Xcode capability: tick "Spatial Gamepad" under spatial game controller support
- Info.plist: add Accessory Tracking Usage description

---
