# Examples & Patterns

## 1. Entity Class

`@MainActor @preconcurrency class Entity`

The fundamental building block. Every object in a RealityKit scene is an Entity with attached Components.

### 1.1 Initializers

```swift
init()
convenience init(components: [any Component])
convenience init(contentsOf: URL, withName: String?) async throws
convenience init(from: Data, named: String?) async throws
convenience init(named: String, in: Bundle?) async throws
convenience init(from: Entity.ConfigurationCatalog, configurations: [String: String]?) async throws
```

### 1.2 Core Properties

| Property | Type | Description |
|----------|------|-------------|
| `name` | `String` | Identifier for lookup via `findEntity(named:)` |
| `id` | `ObjectIdentifier` | Unique identity (Identifiable) |
| `isEnabled` | `Bool` | Local enabled state |
| `isEnabledInHierarchy` | `Bool` | Effective enabled (considers ancestors) |
| `isActive` | `Bool` | Entity is in an active scene |
| `isAnchored` | `Bool` | Has anchoring or anchored ancestor |
| `scene` | `RealityKit.Scene?` | Owning scene |
| `parent` | `Entity?` | Parent entity |
| `children` | `Entity.ChildCollection` | Child entities |
| `components` | `Entity.ComponentSet` | All attached components |
| `anchor` | `(any HasAnchoring)?` | Nearest anchoring ancestor |
| `availableAnimations` | `[AnimationResource]` | Loaded animations |
| `observable` | `Entity.Observable` | Observable version |
| `pins` | `EntityGeometricPins` | Geometric pins |
| `bindableValues` | `BindableValuesReference` | Bindable values |

### 1.3 Transform Properties (HasTransform)

All entities inherit these:

```swift
var transform: Transform          // Relative to parent
var position: SIMD3<Float>        // Relative to parent
var orientation: simd_quatf       // Relative to parent
var scale: SIMD3<Float>           // Relative to parent
```

### 1.4 Transform Methods

```swift
// Get/set relative to any entity (nil = world space)
func position(relativeTo: Entity?) -> SIMD3<Float>
func setPosition(_ position: SIMD3<Float>, relativeTo: Entity?)
func orientation(relativeTo: Entity?) -> simd_quatf
func setOrientation(_ orientation: simd_quatf, relativeTo: Entity?)
func scale(relativeTo: Entity?) -> SIMD3<Float>
func setScale(_ scale: SIMD3<Float>, relativeTo: Entity?)
func transformMatrix(relativeTo: Entity?) -> float4x4
func setTransformMatrix(_ matrix: float4x4, relativeTo: Entity?)

// Instant move
func move(to transform: Transform, relativeTo: Entity?)
func move(to matrix: float4x4, relativeTo: Entity?)

// Animated move (returns controller)
func move(
    to transform: Transform,
    relativeTo: Entity?,
    duration: TimeInterval,
    timingFunction: AnimationTimingFunction
) -> AnimationPlaybackController

// Look at target
func look(
    at targetPosition: SIMD3<Float>,
    from cameraPosition: SIMD3<Float>,
    upVector: SIMD3<Float>,
    relativeTo: Entity?,
    forward: Entity.ForwardDirection
)

// Coordinate conversion
func convert(position: SIMD3<Float>, from: Entity?) -> SIMD3<Float>
func convert(position: SIMD3<Float>, to: Entity?) -> SIMD3<Float>
func convert(direction: SIMD3<Float>, from: Entity?) -> SIMD3<Float>
func convert(direction: SIMD3<Float>, to: Entity?) -> SIMD3<Float>
func convert(normal: SIMD3<Float>, from: Entity?) -> SIMD3<Float>
func convert(normal: SIMD3<Float>, to: Entity?) -> SIMD3<Float>
func convert(transform: Transform, from: Entity?) -> Transform
func convert(transform: Transform, to: Entity?) -> Transform

// Bounding box
func visualBounds(recursive: Bool, relativeTo: Entity?, excludeInactive: Bool) -> BoundingBox
```

### 1.5 Hierarchy Methods (HasHierarchy)

```swift
func addChild(_ entity: Entity, preservingWorldTransform: Bool = false)
func removeChild(_ entity: Entity, preservingWorldTransform: Bool = false)
func setParent(_ parent: Entity?, preservingWorldTransform: Bool = false)
func removeFromParent(preservingWorldTransform: Bool = false)
func findEntity(named: String) -> Entity?
func clone(recursive: Bool) -> Self
```

### 1.6 Animation & Audio Methods

```swift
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

func playAudio(_ resource: AudioResource) -> AudioPlaybackController
func prepareAudio(_ resource: AudioResource) -> AudioPlaybackController
func stopAllAudio()
```

### 1.7 Loading Methods

```swift
// Load from Reality Composer Pro bundle
init(named: String, in: Bundle?) async throws
// Example: let scene = try await Entity(named: "Scene", in: realityKitContentBundle)

// Load model and extract ModelComponent
static func loadModel(named: String) throws -> ModelEntity
// Example: let rock = try Entity.loadModel(named: "rock"); let model = rock.model!

// Load from URL
init(contentsOf: URL) async throws

// Load from USDZ
static func load(named: String, in: Bundle?) throws -> Entity  // synchronous
```

### 1.8 Other Methods

```swift
func generateCollisionShapes(recursive: Bool)
func generateCollisionShapes(recursive: Bool, static: Bool)
func write(to: URL) async throws
static func animate(_ animation: Animation, body: () -> Void, completion: (() -> Void)?)
```

### 1.9 Entity.ComponentSet

```swift
subscript<T: Component>(_ type: T.Type) -> T?  // Get/set by type
func set<T: Component>(_ component: T)          // Add/replace
func set(_ components: [any Component])          // Add/replace multiple
func remove(_ type: any Component.Type)          // Remove by type
func removeAll()
func has(_ type: any Component.Type) -> Bool
var count: Int
```

### 1.10 Entity.ChildCollection

```swift
subscript(_ index: Int) -> Entity
func append(_ entity: Entity, preservingWorldTransform: Bool = false)
func append<S: Sequence>(contentsOf: S, preservingWorldTransforms: Bool = false)
func remove(_ entity: Entity, preservingWorldTransform: Bool = false)
func remove(at: Int, preservingWorldTransform: Bool = false)
func removeAll(preservingWorldTransforms: Bool = false)
func replaceAll(_ entities: [Entity], preservingWorldTransforms: Bool = false)
var startIndex: Int
var endIndex: Int
```

### 1.11 Protocol Conformances

`HasHierarchy`, `HasTransform`, `HasSynchronization`, `EventSource`, `Observable`, `Identifiable`, `Hashable`, `Equatable`, `Sendable`, `CoordinateSpace3D`

---

## 3. Component Protocol

```swift
protocol Component
```

Marker protocol. All data attached to entities must conform to `Component`.

### 3.1 Custom Component Pattern

```swift
struct MyComponent: Component {
    var speed: Float = 1.0
    var health: Int = 100

    // MUST register once before use
    static func registerComponent() // Call in app init
}

// Registration
MyComponent.registerComponent()

// Usage
entity.components.set(MyComponent(speed: 2.0))
let comp = entity.components[MyComponent.self]
```

### 3.2 Codable Components

```swift
struct MyComponent: Component, Codable {
    var value: Float
}
```

Codable components can be serialized with entities and used in Reality Composer Pro.

---

## 4. System Protocol

Systems run logic every frame on entities matching a query.

```swift
protocol System {
    init(scene: Scene)                            // Required
    func update(context: SceneUpdateContext)       // Required -- called every frame
    static var dependencies: [SystemDependency]   // Order relative to other systems
}
```

### 4.1 SceneUpdateContext

```swift
struct SceneUpdateContext {
    var scene: Scene
    var deltaTime: TimeInterval
    func entities(
        matching: EntityQuery,
        updatingSystemWhen: SystemUpdateCondition
    ) -> QueryResult<Entity>
}
```

### 4.2 SystemDependency

```swift
enum SystemDependency {
    case before(any System.Type)
    case after(any System.Type)
}
```

### 4.3 SystemUpdateCondition

```swift
struct SystemUpdateCondition {
    static var rendering: SystemUpdateCondition  // Match display refresh rate
}
```

### 4.4 Complete Custom System Example

```swift
struct MovementComponent: Component {
    var velocity: SIMD3<Float> = .zero
}

class MovementSystem: System {
    static let query = EntityQuery(where: .has(MovementComponent.self))
    static var dependencies: [SystemDependency] { [] }

    required init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        let dt = Float(context.deltaTime)
        for entity in context.entities(matching: Self.query,
                                        updatingSystemWhen: .rendering) {
            guard let movement = entity.components[MovementComponent.self] else { continue }
            entity.position += movement.velocity * dt
        }
    }
}

// Registration (in App init or RealityView make)
MovementComponent.registerComponent()
MovementSystem.registerSystem()
```

---

## 5. EntityQuery & QueryPredicate

### 5.1 EntityQuery

```swift
struct EntityQuery {
    init()                                        // All entities
    init(where predicate: QueryPredicate<Entity>) // Filtered
}
```

### 5.2 QueryPredicate Operators

```swift
.has(ComponentType.self)             // Entity has component
!.has(ComponentType.self)             // Entity does NOT have component
.has(A.self) && .has(B.self)         // AND
.has(A.self) || .has(B.self)         // OR
```

### 5.3 Executing Queries

```swift
// In a System
context.entities(matching: query, updatingSystemWhen: .rendering)

// Directly on Scene
scene.performQuery(query) -> QueryResult<Entity>
```

### 5.4 Complex Query Example

```swift
let query = EntityQuery(where:
    .has(PhysicsBodyComponent.self) &&
    .has(ModelComponent.self) &&
    !.has(AnchoringComponent.self)
)
```

---

## 6. Scene Class

`@MainActor class Scene`

### 6.1 Properties

```swift
var anchors: Scene.AnchorCollection
var name: String
var timebase: CMTimebase
var synchronizationService: (any SynchronizationService)?
```

### 6.2 Entity Management

```swift
func addAnchor(_ anchor: any HasAnchoring)
func removeAnchor(_ anchor: any HasAnchoring)
func findEntity(named: String) -> Entity?
func findEntity(id: Entity.ID) -> Entity?
func performQuery(_ query: EntityQuery) -> QueryResult<Entity>
```

### 6.3 Raycasting

```swift
// Ray from origin in direction
func raycast(
    origin: SIMD3<Float>,
    direction: SIMD3<Float>,
    length: Float,
    query: CollisionCastQueryType,
    mask: CollisionGroup,
    relativeTo: Entity?
) -> [CollisionCastHit]

// Ray between two points
func raycast(
    from: SIMD3<Float>,
    to: SIMD3<Float>,
    query: CollisionCastQueryType,
    mask: CollisionGroup,
    relativeTo: Entity?
) -> [CollisionCastHit]

// Convex shape cast
func convexCast(
    convexShape: ShapeResource,
    fromPosition: SIMD3<Float>,
    fromOrientation: simd_quatf,
    toPosition: SIMD3<Float>,
    toOrientation: simd_quatf,
    query: CollisionCastQueryType,
    mask: CollisionGroup,
    relativeTo: Entity?
) -> [CollisionCastHit]

// Pixel-accurate cast
func pixelCast(
    origin: SIMD3<Float>,
    direction: SIMD3<Float>,
    length: Float
) async throws -> PixelCastHit?
```

### 6.4 Event Subscription

```swift
func subscribe<E: Event>(
    to eventType: E.Type,
    on source: (any EventSource)?,
    _ handler: @escaping (E) -> Void
) -> any Cancellable

func subscribe<E: Event>(
    to eventType: E.Type,
    on source: (any EventSource)?,
    componentType: (any Component.Type)?,
    _ handler: @escaping (E) -> Void
) -> any Cancellable

func publisher<E: Event>(
    for eventType: E.Type,
    on source: (any EventSource)?
) -> Scene.Publisher<E>
```

---

## 9. RealityView Integration

### 9.1 Initializers

```swift
// Basic
RealityView { content in
    let entity = try await Entity(named: "Scene", in: realityKitContentBundle)
    content.add(entity)
}

// With update
RealityView { content in
    content.add(entity)
} update: { content in
    // Called when SwiftUI state changes
}

// With attachments (visionOS)
RealityView { content, attachments in
    content.add(entity)
    if let attachment = attachments.entity(for: "label") {
        entity.addChild(attachment)
    }
} attachments: {
    Attachment(id: "label") {
        Text("Hello").glassBackgroundEffect()
    }
}

// With placeholder
RealityView { content in
    // Async loading...
} placeholder: {
    ProgressView()
}
```

### 9.2 RealityViewContent

```swift
var entities: RealityViewEntityCollection
func add(_ entity: Entity)
func remove(_ entity: Entity)
func subscribe<E: Event>(to: E.Type, on: (any EventSource)?, _ handler: (E) -> Void) -> EventSubscription
```

---

## 10. Common ECS Patterns

### 10.1 Loading from Reality Composer Pro

```swift
RealityView { content in
    if let scene = try? await Entity(named: "MyScene", in: realityKitContentBundle) {
        // Find named entities
        let sphere = scene.findEntity(named: "Sphere")

        // Add components
        sphere?.components.set(InputTargetComponent(allowedInputTypes: .indirect))
        sphere?.components.set(HoverEffectComponent())

        content.add(scene)
    }
}
```

### 10.2 Entity Traversal

```swift
func traverse(_ entity: Entity) {
    for child in entity.children {
        if child.components.has(ModelComponent.self) {
            // Process model entity
        }
        traverse(child) // Recursive
    }
}
```

### 10.3 System + State Pattern

```swift
@Observable
class GameState {
    var score: Int = 0
    var isRunning: Bool = false
}

struct GameStateComponent: Component {
    var state: GameState
}

class GameSystem: System {
    static let query = EntityQuery(where: .has(GameStateComponent.self))

    required init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        for entity in context.entities(matching: Self.query, updatingSystemWhen: .rendering) {
            guard let game = entity.components[GameStateComponent.self],
                  game.state.isRunning else { continue }
            // Game logic here
        }
    }
}
```

### 10.4 Component Event Observation

```swift
RealityView { content in
    _ = content.subscribe(to: ComponentEvents.DidAdd.self, componentType: ModelComponent.self) { event in
        // A ModelComponent was added to an entity
        let entity = event.entity
    }
}
```

---

## 11. ClosureComponent & ClosureSystem Pattern

Per-frame closure execution using ECS. Useful for attaching update logic directly to entities without creating a full custom System.

### 11.1 Definition

```swift
struct ClosureComponent: Component {
    let closure: (TimeInterval) -> Void
}

class ClosureSystem: System {
    static let query = EntityQuery(where: .has(ClosureComponent.self))

    required init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        for entity in context.entities(matching: Self.query,
                                        updatingSystemWhen: .rendering) {
            guard let comp = entity.components[ClosureComponent.self] else { continue }
            comp.closure(context.deltaTime)
        }
    }
}

// Registration (in App init)
ClosureComponent.registerComponent()
ClosureSystem.registerSystem()
```

### 11.2 Usage

```swift
let entity = Entity()
entity.components.set(ClosureComponent { deltaTime in
    // Per-frame logic here
    print("Frame delta: \(deltaTime)")
})
```

### Key Notes

- Lightweight alternative to creating a dedicated System for simple per-frame logic.
- The closure captures references — be mindful of retain cycles (use `[weak entity]` when referencing the entity itself).
- For complex game logic with multiple entities, prefer a dedicated System with proper EntityQuery.

---

## 12. Procedural Mesh Generation (MeshResource.Contents)

### 12.1 Core Types

| Type | Description |
|------|-------------|
| `MeshResource.Contents` | Top-level container for mesh data |
| `MeshResource.Model` | Named model containing parts |
| `MeshResource.Part` | Geometry subset with material index |
| `MeshResource.Instance` | Placed instance of a model |
| `MeshBuffer` | Typed buffer for vertex data (positions, normals, UVs, indices) |

### 12.2 Creating a Procedural Mesh

```swift
func buildMesh(positions: [SIMD3<Float>],
               normals: [SIMD3<Float>],
               triangleIndices: [UInt32]) throws -> MeshResource {
    var contents = MeshResource.Contents()

    let meshPositions = MeshBuffer(positions)
    let meshNormals = MeshBuffer(normals)
    let meshIndices = MeshBuffer(triangleIndices)

    let part = MeshResource.Part(
        id: "mainPart",
        materialIndex: 0,
        triangleIndices: meshIndices,
        positions: meshPositions,
        normals: meshNormals
    )

    let model = MeshResource.Model(id: "mainModel", parts: [part])
    contents.models = MeshModelCollection([model])

    let instance = MeshResource.Instance(id: "mainInstance", model: "mainModel")
    contents.instances = MeshInstanceCollection([instance])

    return try MeshResource.generate(from: contents)
}
```

### 12.3 Dynamic Mesh Updates

Replace mesh contents at runtime without creating a new MeshResource:

```swift
// Update an existing mesh with new geometry
func updateMesh(_ mesh: MeshResource, with newContents: MeshResource.Contents) throws {
    try mesh.replace(with: newContents)
}
```

**Performance Notes:**
- `mesh.replace(with:)` is more efficient than creating a new `MeshResource` each frame.
- Reuse `MeshResource.Contents` structures when possible — only update the buffers that changed.
- For frequently updated meshes (e.g., painting), batch point collection and update at a lower rate than the render loop.

### 12.4 Painting Pipeline Pattern (Hand Tracking + Procedural Mesh)

Combines ARKit hand tracking with procedural mesh generation for spatial drawing.

```swift
/// Collect stroke points from hand pinch gestures
struct StrokePoint {
    var position: SIMD3<Float>
    var direction: SIMD3<Float> // Tangent direction for ribbon mesh
}

/// Generate a ribbon mesh from stroke points
func buildStrokeMesh(from points: [StrokePoint], width: Float) throws -> MeshResource {
    guard points.count >= 2 else { throw MeshError.insufficientPoints }

    var positions: [SIMD3<Float>] = []
    var normals: [SIMD3<Float>] = []
    var indices: [UInt32] = []

    for (i, point) in points.enumerated() {
        // Create two vertices per point (ribbon edges)
        let right = normalize(cross(point.direction, SIMD3<Float>(0, 1, 0))) * (width / 2)
        positions.append(point.position - right)
        positions.append(point.position + right)

        let normal = normalize(cross(point.direction, right))
        normals.append(normal)
        normals.append(normal)

        // Create triangles between consecutive pairs
        if i > 0 {
            let base = UInt32((i - 1) * 2)
            // Triangle 1
            indices.append(contentsOf: [base, base + 2, base + 1])
            // Triangle 2
            indices.append(contentsOf: [base + 1, base + 2, base + 3])
        }
    }

    return try buildMesh(positions: positions, normals: normals, triangleIndices: indices)
}
```

### 12.5 Detecting Hand Pinch for Spatial Drawing

```swift
// In an immersive space with hand tracking
func detectPinch(hand: HandAnchor) -> SIMD3<Float>? {
    guard hand.handSkeleton != nil else { return nil }

    let thumbTip = hand.handSkeleton!.joint(.thumbTip)
    let indexTip = hand.handSkeleton!.joint(.indexFingerTip)

    guard thumbTip.isTracked && indexTip.isTracked else { return nil }

    let thumbPos = matrix_multiply(
        hand.originFromAnchorTransform,
        thumbTip.anchorFromJointTransform
    ).columns.3
    let indexPos = matrix_multiply(
        hand.originFromAnchorTransform,
        indexTip.anchorFromJointTransform
    ).columns.3

    let distance = simd_distance(
        SIMD3<Float>(thumbPos.x, thumbPos.y, thumbPos.z),
        SIMD3<Float>(indexPos.x, indexPos.y, indexPos.z)
    )

    // Pinch threshold ~2cm
    if distance < 0.02 {
        // Return midpoint between thumb and index as stroke position
        let mid = (SIMD3<Float>(thumbPos.x, thumbPos.y, thumbPos.z) +
                   SIMD3<Float>(indexPos.x, indexPos.y, indexPos.z)) / 2
        return mid
    }
    return nil
}
```

### Key Architecture Notes

- **Point collection**: Use `ClosureComponent` or a dedicated System to poll hand tracking each frame and collect pinch positions into a stroke buffer.
- **Mesh generation**: Build/update the ribbon mesh periodically (not every frame) using `mesh.replace(with:)`.
- **Entity setup**: One `ModelEntity` per stroke, with a `ModelComponent` using `UnlitMaterial` or `PhysicallyBasedMaterial`.
- **`HandTrackingProvider.isSupported`**: Always check device capability before enabling hand-tracking features.

---

## 13. Transform Fundamentals

Source: [Understanding Transforms](https://developer.apple.com/documentation/visionos/understanding-transforms)

### 13.1 Building an Entity Hierarchy

```swift
// Entity hierarchy — child B inherits A's transform, so B's world position = A.translation + B.translation
RealityView { content in
    let a = ModelEntity(mesh: .generateBox(size: 0.05), materials: [SimpleMaterial(color: .orange, isMetallic: false)])
    a.name = "A"
    a.transform = Transform(translation: SIMD3<Float>(0.05, 0.0, 0.0))
    content.add(a)

    let b = ModelEntity(mesh: .generateBox(size: 0.05), materials: [SimpleMaterial(color: .purple, isMetallic: false)])
    b.name = "B"
    b.transform = Transform(translation: SIMD3<Float>(0.1, 0.0, 0.0))
    a.addChild(b)
}
```

### 13.2 Custom Cube Mesh from MeshDescriptor

```swift
// Build a cube from raw vertices and triangle indices using MeshDescriptor
func createCube() -> ModelEntity? {
    let material = SimpleMaterial(color: .blue, isMetallic: false)
    var descriptor = MeshDescriptor(name: "Simple Cube")
    let allVerts: Array<SIMD3<Float>> = [[0.05,  0.05, -0.05],
                                         [-0.05,  0.05, -0.05],
                                         [-0.05,  0.05,  0.05],
                                         [0.05,  0.05,  0.05],
                                         [0.05, -0.05, -0.05],
                                         [-0.05, -0.05, -0.05],
                                         [-0.05, -0.05,  0.05],
                                         [0.05, -0.05,  0.05]]
    let allTris: Array<UInt32> = [
        0, 1, 2,  0, 2, 3,
        4, 6, 5,  4, 7, 6,
        0, 3, 7,  7, 4, 0,
        0, 4, 1,  4, 5, 1,
        2, 1, 5,  5, 6, 2,
        3, 2, 6,  6, 7, 3
    ]
    descriptor.positions = MeshBuffer(allVerts)
    descriptor.primitives = .triangles(allTris)
    if let resource = try? MeshResource.generate(from: [descriptor]) {
        return ModelEntity(mesh: resource, materials: [material])
    }
    return nil
}
```

### 13.3 Transform Operations (Translation, Scale, Rotation, Combined)

```swift
// Translation — move 10cm along X axis
cube.transform = Transform(translation: SIMD3<Float>(0.1, 0.0, 0.0))

// Uniform scale — double size on all axes
cube?.transform = Transform(scale: SIMD3<Float>(2.0, 2.0, 2.0))

// Rotation around X-axis (45 degrees)
cube?.transform = Transform(rotation: simd_quatf(angle: .pi/4, axis: SIMD3<Float>(1.0, 0.0, 0.0)))

// Combined scale, rotation, and translation in one Transform
cube?.transform = Transform(scale: SIMD3<Float>(2.0, 2.0, 2.0),
                            rotation: simd_quatf(angle: .pi/4, axis: normalize(SIMD3<Float>(1.0, 1.0, 1.0))),
                            translation: SIMD3<Float>(0.1, 0.0, 0.0))
```

---

## 14. Head & Device Tracking Patterns

Source: [Placing Entities Using Head and Device Transform](https://developer.apple.com/documentation/visionos/placing-entities-using-head-and-device-transform)
Sample: PlacingEntitiesUsingHeadAndDeviceTransform.zip

### 14.1 AnchorEntity(.head) with .once Tracking Mode

```swift
// Place entities at initial head position, then stop tracking
func startHeadPositionMode(content: RealityViewContent) {
    hummingbird.transform.rotation = simd_quatf()
    let headAnchor = AnchorEntity(.head)
    headAnchor.anchoring.trackingMode = .once
    headAnchor.name = "headAnchor"
    headAnchorRoot.addChild(headAnchor)
    headPositionedEntitiesRoot.addChild(feeder)
    headPositionedEntitiesRoot.addChild(hummingbird)
    hummingbird.setPosition([0, 0, -0.15], relativeTo: headPositionedEntitiesRoot)
    headAnchor.addChild(headPositionedEntitiesRoot)
    headPositionedEntitiesRoot.setPosition([0, 0, -0.6], relativeTo: headAnchor)
}
```

### 14.2 FollowSystem — Device Transform Tracking via ECS

```swift
// FollowComponent marks entities that should track the device position
struct FollowComponent: Component {}

// FollowSystem queries device anchor each frame and smoothly moves entities
public struct FollowSystem: System {
    static let query = EntityQuery(where: .has(FollowComponent.self))
    private let arkitSession = ARKitSession()
    private let worldTrackingProvider = WorldTrackingProvider()

    public init(scene: RealityKit.Scene) {
        startSession()
    }

    func startSession() {
        Task {
            do {
                try await arkitSession.run([worldTrackingProvider])
            } catch {
                print("Error: \(error)")
            }
        }
    }

    public func update(context: SceneUpdateContext) {
        guard worldTrackingProvider.state == .running else { return }
        guard let deviceAnchor = worldTrackingProvider.queryDeviceAnchor(atTimestamp: CACurrentMediaTime()) else { return }
        let deviceTransform = Transform(matrix: deviceAnchor.originFromAnchorTransform)
        let entities = context.entities(matching: Self.query, updatingSystemWhen: .rendering)
        for entity in entities {
            entity.move(to: deviceTransform, relativeTo: entity.parent, duration: 1.2, timingFunction: .easeInOut)
        }
    }
}

// Registration (in App init or RealityView make)
FollowComponent.registerComponent()
FollowSystem.registerSystem()
```

### Key Rules

- `AnchorEntity(.head)` = center of wearer's head (NOT device position) -- immersive space only
- `queryDeviceAnchor` = device transform (NOT head center) -- immersive space only, no authorization needed
- `TrackingMode.once` = anchor at initial position then stop tracking
- Cannot access `AnchorEntity(.head)` transform (returns identity) -- no authorization
- For hand anchor transforms, use `SpatialTrackingSession` with authorization
- Register both System and Component
- Use `entity.move(to:relativeTo:duration:timingFunction:)` with `.easeInOut` for smooth following
- Refer to WWDC2023-10078 and HIG Motion for head-tracked entity best practices

---