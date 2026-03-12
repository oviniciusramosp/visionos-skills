# Examples & Patterns

## 1. Game Architecture (ECS)

### 1.1 Custom Game Components

```swift
// Character movement state
struct CharacterMovementComponent: Component {
    var inputMoveDirection: SIMD3<Float> = .zero
    var dragDelta: SIMD3<Float> = .zero
    var targetJumpPosition: SIMD3<Float>?
    var jumpBufferTimer: Float = 0
}

// General game entity movement
struct GameMovementComponent: Component {
    var trackedCollisionEntities: [Entity: CollisionClassification] = [:]
    var currentlyTrackedCollisionEntity: Entity?
}

// Collision classification enum
enum CollisionClassification {
    case floor(normal: SIMD3<Float>)
    case top
    case inTheAir(normal: SIMD3<Float>)
}

// Asset markers (applied in Reality Composer Pro)
struct CompoundCollisionMarkerComponent: Component {}
struct IgnoreCompoundCollisionMarkerComponent: Component {}
struct LevelInputTargetComponent: Component {}
struct DropShadowReceiverModelComponent: Component {
    var shadowMaterialIndices: [Int] = []
    var worldToLevelMatrixParameterHandle: ShaderGraphMaterial.ParameterHandle?
}
```

### 1.2 Game Settings Pattern

```swift
enum GameSettings {
    static let jumpBufferTime: Float = 0.15
    static let dragMinimumDistance: Float = 10
    static let dragRadius: Float = 50
    static let scale: Float = 0.01
    static let collisionImpulseThreshold: Float = 0.5
    static let floorThreshold: Float = 0.7
}
```

---

## 2. Input Systems

### 2.1 Single Input -- Look-Based Jump

```swift
struct SingleInputJumpGesture: Gesture {
    @Environment(AppModel.self) private var appModel

    var body: some Gesture {
        SpatialTapGesture()
            .targetedToEntity(where: .has(LevelInputTargetComponent.self))
            .onEnded { event in
                guard let containerEntity = appModel.character.parent else { return }

                // Convert tap position to scene space, then to container space
                var targetPosition = event.convert(event.location3D,
                                                   from: .local, to: .scene)
                targetPosition = containerEntity.convert(position: targetPosition,
                                                        from: nil)

                appModel.character.components[CharacterMovementComponent.self]?
                    .targetJumpPosition = targetPosition
                appModel.character.components[CharacterMovementComponent.self]?
                    .jumpBufferTimer = GameSettings.jumpBufferTime
            }
    }
}
```

### 2.2 Single Input -- Drag Movement

```swift
struct SingleInputDragGesture: Gesture {
    @Environment(AppModel.self) private var appModel
    var isDragActive: GestureState<Bool>
    @State private var dragStartPosition: SIMD3<Float> = .zero
    @State private var isDragging = false

    var body: some Gesture {
        DragGesture(minimumDistance: CGFloat(GameSettings.dragMinimumDistance),
                    coordinateSpace: .local)
            .targetedToAnyEntity()
            .updating(isDragActive) { _, state, _ in state = true }
            .onChanged { event in
                guard let physicsRoot = PhysicsSimulationComponent
                    .nearestSimulationEntity(for: appModel.character) else { return }

                let dragPosition = event.convert(event.location3D,
                                               from: .local, to: .scene)

                if !isDragging {
                    dragStartPosition = dragPosition
                    isDragging = true
                }

                dragStartPosition = updateDragStartPosition(
                    dragStartPosition: dragStartPosition,
                    dragPosition: dragPosition,
                    physicsRoot: physicsRoot,
                    useRelativeDragInput: appModel.rollInputMode == .relative
                )

                let sceneDragDelta = dragPosition - dragStartPosition
                let normalizedDelta = sceneDragDelta == .zero
                    ? .zero : simd_normalize(sceneDragDelta)
                let inputDirection = normalizedDelta *
                    (min(length(sceneDragDelta), GameSettings.dragRadius) /
                     GameSettings.dragRadius)

                appModel.character.components[CharacterMovementComponent.self]?
                    .inputMoveDirection = inputDirection
                appModel.character.components[CharacterMovementComponent.self]?
                    .dragDelta = sceneDragDelta
            }
            .onEnded { _ in isDragging = false }
    }
}
```

### 2.3 Drag Position Clamping (Relative Input)

```swift
func updateDragStartPosition(
    dragStartPosition: SIMD3<Float>,
    dragPosition: SIMD3<Float>,
    physicsRoot: Entity,
    useRelativeDragInput: Bool
) -> SIMD3<Float> {
    let dragPosPhysics = physicsRoot.convert(position: dragPosition, from: nil)
    var startPosPhysics = physicsRoot.convert(position: dragStartPosition, from: nil)

    // Project to XZ-plane parallel to current drag position
    startPosPhysics.y = dragPosPhysics.y

    let dragDelta = dragPosPhysics - startPosPhysics
    let dragDistance = length(dragDelta)
    let dragRadius = GameSettings.dragRadius / GameSettings.scale

    if useRelativeDragInput && dragDistance > dragRadius {
        let normalized = dragDelta / dragDistance
        startPosPhysics = dragPosPhysics - normalized * dragRadius
    }

    return physicsRoot.convert(position: startPosPhysics, to: nil)
}
```

### 2.4 Dual Input -- SpatialEventGesture (Simultaneous Move + Jump)

Allows one hand to drag (move) while the other pinches (jump):

```swift
struct DualInputGesture: Gesture {
    enum SpatialEventClassification {
        case pinch
        case drag
        case unresolved
    }

    struct SpatialEventState {
        var classification: SpatialEventClassification = .unresolved
        var chirality: Chirality
        var startPosition: SIMD3<Float>
        var translation: SIMD3<Float> = .zero
        var startTime: TimeInterval
        var duration: TimeInterval = 0
    }

    @Environment(AppModel.self) private var appModel
    var isDragActive: GestureState<Bool>
    @State var activeSpatialEvents: [SpatialEventCollection.Event.ID: SpatialEventState] = [:]

    var body: some Gesture {
        SpatialEventGesture()
            .targetedToAnyEntity()
            .updating(isDragActive) { _, state, _ in
                state = activeSpatialEvents.values
                    .contains { $0.classification == .drag }
            }
            .onChanged { event in
                updateActiveSpatialEvents(event: event)
                classifyUnresolvedSpatialEvents()
                respondToActiveSpatialEvents()
            }
            .onEnded { event in
                for value in event.gestureValue {
                    if value.phase == .ended {
                        handleSpatialEventEnded(
                            spatialEvent: activeSpatialEvents[value.id])
                    }
                    activeSpatialEvents[value.id] = nil
                }
            }
    }
}
```

### 2.5 Gesture Classification Logic

The key insight: classify gestures based on context (is another hand already dragging?):

```swift
private func classifyUnresolvedSpatialEvents() {
    for (id, event) in activeSpatialEvents where event.classification == .unresolved {
        if activeSpatialEvents.values.contains(where: { $0.classification == .drag }) {
            // Another hand is already dragging -> this must be a pinch (jump)
            activeSpatialEvents[id]?.classification = .pinch
        } else if activeSpatialEvents.values.contains(where: { $0.classification == .pinch }) ||
                  length_squared(event.translation) > GameSettings.dragMinimumDistance {
            // Another hand is pinching, or this hand moved enough -> this is a drag
            activeSpatialEvents[id]?.classification = .drag
        }
    }
}

private func respondToActiveSpatialEvents() {
    for spatialEvent in activeSpatialEvents.values {
        switch spatialEvent.classification {
        case .drag:
            var inputDirection = spatialEvent.translation / GameSettings.dragRadius
            let magnitude = length(inputDirection)
            if magnitude > 1 { inputDirection /= magnitude }
            appModel.character.components[CharacterMovementComponent.self]?
                .inputMoveDirection = inputDirection
        case .pinch:
            if spatialEvent.duration == 0 {
                appModel.character.components[CharacterMovementComponent.self]?
                    .jumpBufferTimer = GameSettings.jumpBufferTime
            }
        default: break
        }
    }
}
```

---

## 4. World Rotation System

### 4.1 Math Utilities

```swift
private func dampingFactor(smoothing: Float, deltaTime: Float) -> Float {
    smoothing == 0 ? 0 : 1 - exp2(-deltaTime / smoothing)
}

extension Float {
    mutating func lerpTo(_ target: Float, smoothing: Float, deltaTime: Float) {
        self = simd_mix(self, target,
                       dampingFactor(smoothing: smoothing, deltaTime: deltaTime))
    }
}

func angleBetween(from: SIMD3<Float>, to: SIMD3<Float>) -> Float {
    acos(simd_clamp(dot(normalize(from), normalize(to)), -1, 1))
}

func signedAngleBetween(from: SIMD3<Float>, to: SIMD3<Float>,
                        axis: SIMD3<Float>) -> Float {
    let sign: Float = dot(cross(from, to), axis) > 0 ? 1 : -1
    return angleBetween(from: from, to: to) * sign
}
```

### 4.2 Follow-Target Rotation with Deadzone

```swift
// In a System update:
var toTarget = rotComp.followTarget.position(relativeTo: rotationEntity)
toTarget.y = 0

var forward = rotationEntity.convert(direction: .forward, from: nil)
forward.y = 0

let angleBetweenForward = signedAngleBetween(
    from: toTarget, to: forward, axis: [0, 1, 0])
let isOutsideThreshold = abs(angleBetweenForward) > rotComp.rotationThreshold

// Check deadzone (cylindrical area where rotation pauses)
let distance = length(SIMD3<Float>(
    rotComp.followTarget.position.x, 0,
    rotComp.followTarget.position.z))
let isInDeadzone = distance <= rotComp.deadZoneRadiusAndHeight.radius
    && rotComp.followTarget.position.y >= rotComp.deadZoneRadiusAndHeight.height

// Only rotate when outside threshold AND not in deadzone
if isOutsideThreshold && !isInDeadzone {
    let angleDiff = angleBetweenForward > 0
        ? angleBetweenForward - rotComp.rotationThreshold
        : angleBetweenForward + rotComp.rotationThreshold
    rotComp.targetAngle = rotComp.angle + angleDiff
}

// Dynamic smoothing: slower in deadzone, faster outside
if isInDeadzone {
    rotComp.dynamicSmoothing.lerpTo(1, smoothing: 1, deltaTime: deltaTime)
} else {
    rotComp.dynamicSmoothing.lerpTo(rotComp.rotationSmoothing,
                                    smoothing: 1.5, deltaTime: deltaTime)
}

// Apply damped rotation
rotComp.angle.lerpTo(rotComp.targetAngle,
                     smoothing: rotComp.dynamicSmoothing, deltaTime: deltaTime)
```

---

## 5. Runtime Collision Shape Generation

### 5.1 Entity Hierarchy Traversal

```swift
extension Entity {
    func forEachDescendant<T: Component>(
        withComponent componentClass: T.Type,
        _ closure: (Entity, T) -> Void
    ) {
        for child in children {
            if let component = child.components[componentClass] {
                closure(child, component)
            }
            child.forEachDescendant(withComponent: componentClass, closure)
        }
    }
}
```

### 5.2 Compound Collision from Meshes

Generate collision shapes from all mesh descendants, offset to a common root:

```swift
func generateCompoundCollision(
    collisionRoot: Entity,
    collisionMode: CollisionComponent.Mode,
    isStatic: Bool,
    deleteModel: Bool = false
) async {
    var meshes = [(entity: Entity, mesh: MeshResource)]()

    collisionRoot.forEachDescendant(withComponent: ModelComponent.self) {
        entity, modelComponent in
        guard !entity.components.has(IgnoreCompoundCollisionMarkerComponent.self)
        else { return }
        meshes.append((entity: entity, mesh: modelComponent.mesh))
        if deleteModel { entity.components.remove(ModelComponent.self) }
    }

    var shapes = [ShapeResource]()
    for (entity, mesh) in meshes {
        guard var shape = if isStatic {
            try? await ShapeResource.generateStaticMesh(from: mesh)
        } else {
            try? await ShapeResource.generateConvex(from: mesh)
        } else { continue }

        // Offset shape relative to collision root
        shape = shape.offsetBy(
            rotation: entity.orientation(relativeTo: collisionRoot),
            translation: entity.position(relativeTo: collisionRoot)
        )
        shapes.append(shape)
    }

    collisionRoot.components.set(
        CollisionComponent(shapes: shapes, mode: collisionMode))
}
```

### 5.3 Auto-Setup via ComponentEvents

```swift
scene.subscribe(to: ComponentEvents.DidAdd.self,
                componentType: CompoundCollisionMarkerComponent.self) { event in
    Task {
        await generateCompoundCollision(
            collisionRoot: event.entity,
            collisionMode: .default,
            isStatic: true
        )
    }
}.store(in: &subscriptions)
```

---

## 6. Collision Event Handling

### 6.1 Game Movement System

```swift
class GameMovementSystem: System {
    var subscriptions: [AnyCancellable] = []

    required init(scene: RealityKit.Scene) {
        scene.subscribe(to: CollisionEvents.Began.self,
                       componentType: GameMovementComponent.self,
                       onCollisionBegan).store(in: &subscriptions)
        scene.subscribe(to: CollisionEvents.Updated.self,
                       componentType: CharacterMovementComponent.self,
                       onCollisionUpdated).store(in: &subscriptions)
        scene.subscribe(to: CollisionEvents.Ended.self,
                       componentType: GameMovementComponent.self,
                       onCollisionEnded).store(in: &subscriptions)
    }
}
```

### 6.2 Collision Classification from Contact Normals

```swift
private func updateCollisionClassification(
    entityA: Entity, entityB: Entity, contacts: [Contact]
) {
    guard var normal = contacts.first?.normal else { return }
    normal = normalize(normal)
    let dot = dot(normal, [0, 1, 0])

    let classification: CollisionClassification =
        if dot < -GameSettings.floorThreshold { .top }
        else if dot >= GameSettings.floorThreshold { .floor(normal: normal) }
        else { .inTheAir(normal: normal) }

    entityA.components[GameMovementComponent.self]?
        .trackedCollisionEntities[entityB] = classification
}
```

### 6.3 Impulse-Based Audio Trigger

```swift
@MainActor
func onCollisionBegan(event: CollisionEvents.Began) {
    updateCollisionClassification(entityA: event.entityA,
                                 entityB: event.entityB,
                                 contacts: event.contacts)

    // Play sound only if collision is strong enough
    if event.impulse > GameSettings.collisionImpulseThreshold {
        let audioEvent = AudioEventComponent(resourceName: "CollisionSound")
        event.entityA.components.set(audioEvent)
    }
}
```

### 6.4 CollisionEvents Properties

| Property | Type | Description |
|----------|------|-------------|
| `entityA` | Entity | First colliding entity |
| `entityB` | Entity | Second colliding entity |
| `impulse` | Float | Proportional to collision force |
| `contacts` | [Contact] | Contact points with normals |

---

## 7. Drop Shadow System

### 7.1 Raycast for Shadow Position

```swift
func calculateParametersForShadow(
    _ entity: Entity, _ physicsRoot: Entity
) -> (characterPosition: SIMD3<Float>, shadowYPosition: Float)? {
    let origin = entity.position(relativeTo: physicsRoot)

    if let hit = entity.scene?.raycast(
        origin: origin,
        direction: [0, -1, 0],
        query: .nearest,
        mask: GameCollisionGroup.shadowReceiver.collisionGroup,
        relativeTo: physicsRoot
    ).first {
        return (origin, hit.position.y)
    }
    return nil
}
```

### 7.2 Shadow System Update

```swift
class DropShadowSystem: System {
    var dropShadowReceiverQuery: EntityQuery
    var rockFriendQuery: EntityQuery

    func update(context: SceneUpdateContext) {
        guard let physicsRoot = context.first(
            withComponent: PhysicsSimulationComponent.self)?.entity,
              let character = context.first(
            withComponent: CharacterMovementComponent.self)?.entity
        else { return }

        let worldToLevelMatrix = physicsRoot.transformMatrix(relativeTo: nil).inverse

        if let (charPos, charShadowY) =
            calculateParametersForShadow(character, physicsRoot) {

            // Collect rock friend shadow positions
            var friendPositions = [(SIMD3<Float>, Float)]()
            for friend in context.entities(matching: rockFriendQuery,
                                          updatingSystemWhen: .rendering) {
                if let (pos, shadowY) =
                    calculateParametersForShadow(friend, physicsRoot) {
                    friendPositions.append((pos, shadowY))
                }
            }

            // Dispatch Metal compute shader for shadow texture
            // ... metal dispatch ...

            // Apply world-to-level matrix to shadow receiver materials
            for receiver in context.entities(matching: dropShadowReceiverQuery,
                                            updatingSystemWhen: .rendering) {
                setShadowShaderParameters(entity: receiver,
                                        worldToLevelMatrix: worldToLevelMatrix)
            }
        }
    }
}
```

### 7.3 ShaderGraph Material Parameter Update

```swift
func setShadowShaderParameters(entity: Entity,
                              worldToLevelMatrix: simd_float4x4) {
    guard let comp = entity.components[DropShadowReceiverModelComponent.self]
    else { return }

    for materialIndex in comp.shadowMaterialIndices {
        guard var material = entity.components[ModelComponent.self]?
            .materials[materialIndex] as? ShaderGraphMaterial else { continue }

        try? material.setParameter(
            handle: comp.worldToLevelMatrixParameterHandle,
            value: .float4x4(worldToLevelMatrix))

        entity.components[ModelComponent.self]?
            .materials[materialIndex] = material
    }
}
```

---

## 8. Audio Patterns for Games

### 8.1 Audio Components

```swift
// Spatial ambient background
AmbientAudioComponent

// Event-driven one-shot sounds
AudioEventComponent(resourceName: "SoundName")

// Asset loading & caching
AudioResourcesComponent
AudioLibraryComponent

// Randomized variety (no repeats)
AudioFileGroupResource(audioFiles)
```

### 8.2 Dynamic Audio Mixing

- **Height-based crossfade**: Two ambient tracks blended by altitude (calm below, windy above)
- **Stereo music spread**: Decorrelated stereo reduces spatial distraction
- **Layered sequences**: Mono spatial layer (high-freq point source) + stereo layer (low-freq panning)
- **Nonlinear music scoring**: Cleanly loopable segments, randomized start times
- **Categories**: `.gameplayMusic`, `.tutorialMusic`, `.menuMusic`

### 8.3 Playback Control

```swift
let controller = entity.playAudio(audioResource)
// AudioPlaybackController: volume, pitch, speed, stop, fade
```

---

## 10. Modular Assembly Pattern (Swift Splash)

### 10.1 Connectable Component

```swift
// Marker for connectable pieces (configured in RCP)
struct ConnectableComponent: Component, Codable {
    var pieceType: String = "straight"
}

// Runtime state -- linked list of connected pieces
struct ConnectableStateComponent: Component {
    var nextPiece: Entity?
    var previousPiece: Entity?
}
```

### 10.2 Connection Points via Named Entities

Each modular piece has two transform markers in RCP:
- `connect_in` -- entry point
- `connect_out` -- exit point

```swift
// Snap new piece to existing piece's output
func connectPiece(_ newPiece: Entity, to existingPiece: Entity) {
    guard let connectOut = existingPiece.findEntity(named: "connect_out"),
          let connectIn = newPiece.findEntity(named: "connect_in") else { return }

    // Align new piece's input to existing piece's output
    let targetTransform = connectOut.transformMatrix(relativeTo: nil)
    let inputOffset = connectIn.position(relativeTo: newPiece)
    newPiece.setTransformMatrix(targetTransform, relativeTo: nil)
    newPiece.position -= inputOffset

    // Link in both directions
    existingPiece.components[ConnectableStateComponent.self]?.nextPiece = newPiece
    newPiece.components[ConnectableStateComponent.self]?.previousPiece = existingPiece
}
```

### 10.3 Template Cloning

```swift
// Load templates once, clone for each placed piece
var templates: [String: Entity] = [:]

func loadTemplates() async throws {
    try await withThrowingTaskGroup(of: (String, Entity).self) { group in
        for piece in PieceType.allCases {
            group.addTask {
                let entity = try await Entity(named: piece.sceneName,
                                              in: realityKitContentBundle)
                return (piece.rawValue, entity)
            }
        }
        for try await (key, entity) in group {
            templates[key] = entity
        }
    }
}

func spawnPiece(_ type: String) -> Entity? {
    templates[type]?.clone(recursive: true)
}
```

### 10.4 Linked-List Traversal

```swift
func traverseRide(from startPiece: Entity, _ action: (Entity) -> Void) {
    var current: Entity? = startPiece
    while let piece = current {
        action(piece)
        current = piece.components[ConnectableStateComponent.self]?.nextPiece
    }
}

func calculateRideDuration(from startPiece: Entity) -> TimeInterval {
    var total: TimeInterval = 0
    traverseRide(from: startPiece) { piece in
        if let anim = piece.components[RideAnimationComponent.self] {
            total += anim.duration
        }
    }
    return total
}
```

---

## 11. Animation Persistence Pattern (Swift Splash)

### 11.1 Ride Animation Component

```swift
struct RideAnimationComponent: Component, Codable {
    var duration: TimeInterval = 1.0
    var isPersistent: Bool = false  // Always visible vs. only during ride
}
```

### 11.2 Visibility Toggle Based on State

```swift
// Persistent animations: always visible, animate only during ride
// Non-persistent animations: hidden until ride reaches that piece

func startRide(from startPiece: Entity) {
    var delay: TimeInterval = 0
    traverseRide(from: startPiece) { piece in
        guard let animComp = piece.components[RideAnimationComponent.self] else { return }

        if !animComp.isPersistent {
            piece.isEnabled = true  // Show non-persistent effects
        }

        // Schedule animation with cumulative delay
        playPieceAnimation(piece, delay: delay)
        delay += animComp.duration
    }
}

func stopRide(from startPiece: Entity) {
    traverseRide(from: startPiece) { piece in
        guard let animComp = piece.components[RideAnimationComponent.self] else { return }
        if !animComp.isPersistent {
            piece.isEnabled = false  // Hide non-persistent effects
        }
    }
}
```

---

## 12. Gesture Disambiguation (Swift Splash)

### 12.1 Single Tap vs Double Tap

```swift
@State private var shouldSingleTap = true
let doubleTapTolerance: TimeInterval = 0.25

var body: some View {
    RealityView { content in /* ... */ }
    .simultaneousGesture(
        TapGesture(count: 2)
            .targetedToAnyEntity()
            .onEnded { value in
                shouldSingleTap = false
                handleDoubleTap(value.entity)
            }
    )
    .simultaneousGesture(
        TapGesture()
            .targetedToAnyEntity()
            .onEnded { value in
                Task {
                    shouldSingleTap = true
                    try? await Task.sleep(for: .seconds(doubleTapTolerance))
                    if shouldSingleTap {
                        handleSingleTap(value.entity)
                    }
                }
            }
    )
}
```

### 12.2 App Phase State Machine

```swift
enum AppPhase {
    case buildingTrack
    case placingStartPiece
    case draggingStartPiece
    case ridesRunning
}

@Observable
class AppModel {
    var phase: AppPhase = .buildingTrack

    var canAddPieces: Bool { phase == .buildingTrack }
    var canStartRide: Bool { phase == .buildingTrack && hasValidTrack }
    var isInteractionLocked: Bool { phase == .ridesRunning }
}
```

---
