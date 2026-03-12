# visionOS Performance Optimization -- Code Examples

Sources:
- https://developer.apple.com/documentation/visionOS/reducing-the-rendering-cost-of-your-UI-on-visionOS
- https://developer.apple.com/documentation/visionOS/reducing-the-rendering-cost-of-RealityKit-content-on-visionOS
- https://developer.apple.com/documentation/visionOS/analyzing-the-performance-of-your-visionOS-app

---

## 1. SwiftUI: Debugging View Re-evaluations

Use `Self._printChanges()` to identify why a view body is being called:

```swift
struct MyView: View {
    @State private var count = 0

    var body: some View {
        let _ = Self._printChanges() // Prints which property triggered re-evaluation
        Text("Count: \(count)")
            .onTapGesture { count += 1 }
    }
}
```

Output example: `MyView: @self, @identity, _count changed.`

Remove `Self._printChanges()` before shipping.

---

## 2. SwiftUI: Avoiding Unnecessary Re-evaluations with @Observable

**Bad** -- entire view re-evaluates when any property changes:

```swift
class AppModel: ObservableObject {
    @Published var score = 0
    @Published var playerName = ""
    @Published var highScores: [Int] = []
}

struct ScoreView: View {
    @ObservedObject var model: AppModel
    var body: some View {
        // Re-evaluates when playerName or highScores change too
        Text("Score: \(model.score)")
    }
}
```

**Good** -- only re-evaluates when accessed properties change:

```swift
@Observable
class AppModel {
    var score = 0
    var playerName = ""
    var highScores: [Int] = []
}

struct ScoreView: View {
    var model: AppModel
    var body: some View {
        // Only re-evaluates when model.score changes
        Text("Score: \(model.score)")
    }
}
```

---

## 3. SwiftUI: Reducing Overdraw and Transparency Cost

**Bad** -- stacking transparent layers:

```swift
ZStack {
    Color.blue.opacity(0.3)
    Color.red.opacity(0.2)
    VStack {
        Text("Hello")
            .background(.ultraThinMaterial)
    }
    .opacity(0.8) // Forces another compositing layer
}
```

**Good** -- minimize transparent layers:

```swift
VStack {
    Text("Hello")
        .background(.regularMaterial) // System-optimized glass
}
// Use a single material layer instead of stacking opacities
```

---

## 4. SwiftUI: Efficient List Rendering

**Bad** -- eager loading all items:

```swift
ScrollView {
    VStack {
        ForEach(items) { item in
            ExpensiveRow(item: item)
        }
    }
}
```

**Good** -- lazy loading:

```swift
ScrollView {
    LazyVStack {
        ForEach(items) { item in
            ExpensiveRow(item: item)
        }
    }
}
```

---

## 5. SwiftUI: Moving Animated Content to RealityKit

**Bad** -- continuous animation in a SwiftUI window (forces layer re-render every frame):

```swift
struct AnimatedBackground: View {
    @State private var phase: CGFloat = 0

    var body: some View {
        TimelineView(.animation) { context in
            Canvas { ctx, size in
                // Expensive per-frame drawing in UI layer
                // Forces window layer to re-render at 90fps
            }
        }
    }
}
```

**Good** -- use RealityKit for continuous animations:

```swift
// In a RealityView, animate via transform (very cheap)
RealityView { content in
    let sphere = ModelEntity(mesh: .generateSphere(radius: 0.1),
                             materials: [SimpleMaterial(color: .blue, isMetallic: false)])
    sphere.components.set(SpinComponent())
    content.add(sphere)
}

// Custom RealityKit System for animation
struct SpinSystem: System {
    static let query = EntityQuery(where: .has(SpinComponent.self))

    func update(context: SceneUpdateContext) {
        for entity in context.entities(matching: Self.query, updatingSystemWhen: .rendering) {
            entity.transform.rotation *= simd_quatf(angle: Float(context.deltaTime), axis: [0, 1, 0])
        }
    }
}

struct SpinComponent: Component {}
```

---

## 6. RealityKit: Async Asset Loading

**Bad** -- blocking the main thread:

```swift
// This blocks if called on main thread
let entity = try! Entity.load(named: "MyModel")
```

**Good** -- async loading with preloading:

```swift
// Async load
func loadScene() async {
    do {
        let entity = try await Entity(named: "MyModel", in: realityKitContentBundle)
        // Add to scene on main actor
        await MainActor.run {
            rootEntity.addChild(entity)
        }
    } catch {
        print("Failed to load: \(error)")
    }
}

// Preload and cache
actor AssetCache {
    private var cache: [String: Entity] = [:]

    func preload(named name: String) async throws {
        let entity = try await Entity(named: name, in: realityKitContentBundle)
        cache[name] = entity
    }

    func get(named name: String) -> Entity? {
        cache[name]?.clone(recursive: true) // Clone to reuse
    }
}
```

---

## 7. RealityKit: Simple Collision Shapes

**Bad** -- mesh-based collision (expensive):

```swift
let entity = try await Entity(named: "ComplexModel", in: realityKitContentBundle)
// Generates collision from mesh geometry -- slow and expensive
entity.generateCollisionShapes(recursive: true)
```

**Good** -- use primitive collision shapes:

```swift
let entity = try await Entity(named: "ComplexModel", in: realityKitContentBundle)

// Use a simple box approximation
let bounds = entity.visualBounds(relativeTo: nil)
let boxShape = ShapeResource.generateBox(size: bounds.extents)
entity.components.set(CollisionComponent(shapes: [boxShape]))

// Or sphere for roughly spherical objects
let sphereShape = ShapeResource.generateSphere(radius: 0.5)
entity.components.set(CollisionComponent(shapes: [sphereShape]))

// Or capsule for character-like objects
let capsuleShape = ShapeResource.generateCapsule(height: 1.8, radius: 0.3)
entity.components.set(CollisionComponent(shapes: [capsuleShape]))
```

---

## 8. RealityKit: Material Optimization

**Choose the cheapest material that meets your needs:**

```swift
// Cheapest -- no lighting calculation
let unlitMaterial = UnlitMaterial(color: .red)

// Mid-range -- basic lighting
let simpleMaterial = SimpleMaterial(color: .blue, isMetallic: false)

// Most expensive -- full PBR with multiple texture maps
var pbrMaterial = PhysicallyBasedMaterial()
pbrMaterial.baseColor = .init(tint: .white, texture: .init(baseColorTexture))
pbrMaterial.roughness = .init(floatLiteral: 0.5)
pbrMaterial.metallic = .init(floatLiteral: 0.0)

// Consolidate materials -- fewer unique materials = fewer draw calls
// Instead of 10 entities with 10 different SimpleMaterials,
// use texture atlases or vertex colors to share one material.
```

---

## 9. RealityKit: Entity Lifecycle Management

```swift
// Remove entities from scene when not visible (cheaper than disabling)
func hideDistantEntities(from cameraPosition: SIMD3<Float>) {
    for entity in allEntities {
        let distance = length(entity.position - cameraPosition)
        if distance > maxViewDistance {
            entity.removeFromParent() // Fully removed from scene graph
            offscreenEntities.insert(entity)
        }
    }
}

// Re-add when needed
func showEntity(_ entity: Entity) {
    offscreenEntities.remove(entity)
    rootEntity.addChild(entity)
}

// For temporary hiding, isEnabled is simpler but has overhead for large subtrees
entity.isEnabled = false // Still iterated by some systems
```

---

## 10. Thermal State Monitoring and Adaptation

```swift
import Foundation

class ThermalManager {
    init() {
        NotificationCenter.default.addObserver(
            self,
            selector: #selector(thermalStateChanged),
            name: ProcessInfo.thermalStateDidChangeNotification,
            object: nil
        )
    }

    @objc func thermalStateChanged() {
        adaptToThermalState(ProcessInfo.processInfo.thermalState)
    }

    func adaptToThermalState(_ state: ProcessInfo.ThermalState) {
        switch state {
        case .nominal:
            // Full quality
            setParticleQuality(.high)
            setLODBias(0)
        case .fair:
            // Slightly reduced
            setParticleQuality(.medium)
            setLODBias(1)
        case .serious:
            // Significantly reduced
            setParticleQuality(.low)
            setLODBias(2)
            disableNonEssentialEffects()
        case .critical:
            // Minimal rendering
            setParticleQuality(.off)
            setLODBias(3)
            disableNonEssentialEffects()
            reduceFrameRate()
        @unknown default:
            break
        }
    }

    private func setParticleQuality(_ quality: ParticleQuality) { /* ... */ }
    private func setLODBias(_ bias: Int) { /* ... */ }
    private func disableNonEssentialEffects() { /* ... */ }
    private func reduceFrameRate() { /* ... */ }
}

enum ParticleQuality { case high, medium, low, off }
```

---

## 11. RealityKit: Efficient Instancing via Cloning

```swift
// Load once, clone many times (shares mesh/material data)
let templateEntity = try await Entity(named: "Tree", in: realityKitContentBundle)

for i in 0..<100 {
    let clone = templateEntity.clone(recursive: true)
    clone.position = SIMD3<Float>(Float(i % 10) * 2.0, 0, Float(i / 10) * 2.0)
    rootEntity.addChild(clone)
}
// Clones share the same MeshResource and Material instances,
// enabling the renderer to batch/instance them efficiently.
```

---

## 12. RealityKit: Flattening Entity Hierarchies

**Bad** -- deeply nested hierarchy:

```swift
// 10 levels deep -- expensive transform propagation
let root = Entity()
var current = root
for _ in 0..<10 {
    let child = Entity()
    current.addChild(child)
    current = child
}
current.components.set(ModelComponent(mesh: mesh, materials: [material]))
```

**Good** -- flat hierarchy:

```swift
let root = Entity()
let modelEntity = ModelEntity(mesh: mesh, materials: [material])
modelEntity.position = finalWorldPosition // Pre-compute world position
root.addChild(modelEntity)
```

---

## 13. Texture Optimization

```swift
// Use ASTC-compressed textures (configured in asset catalog or Reality Composer Pro)
// In Reality Composer Pro:
// - Set texture compression to ASTC
// - Enable mipmaps for 3D content
// - Choose appropriate resolution:
//   - UI icons: 64x64 to 256x256
//   - Material textures: 512x512 to 1024x1024 (rarely need 2048+)
//   - Environment maps: 512x512 to 1024x1024

// Programmatic texture loading with options
let textureResource = try await TextureResource(
    named: "diffuse",
    in: realityKitContentBundle
)
// TextureResource respects asset catalog compression settings
```

---

## 14. SwiftUI: Breaking Up Large Views

**Bad** -- monolithic view:

```swift
struct ContentView: View {
    @State private var items: [Item] = []
    @State private var selectedTab = 0
    @State private var searchText = ""

    var body: some View {
        // Entire body re-evaluates when ANY @State changes
        VStack {
            SearchBar(text: $searchText)
            TabSelector(selected: $selectedTab)
            ItemList(items: filteredItems)
            StatusBar(count: items.count)
        }
    }
}
```

**Good** -- decomposed views with targeted updates:

```swift
struct ContentView: View {
    var body: some View {
        VStack {
            SearchBarView()
            TabSelectorView()
            ItemListView()
            StatusBarView()
        }
    }
}

// Each sub-view only re-evaluates when its specific data changes
struct ItemListView: View {
    @Environment(AppModel.self) var model

    var body: some View {
        LazyVStack {
            ForEach(model.filteredItems) { item in
                ItemRow(item: item)
            }
        }
    }
}
```
