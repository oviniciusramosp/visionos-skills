# Examples & Patterns

## 1. Volume Creation & Configuration

### 1.1 Basic Volume

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup(id: "volume") {
            VolumeContentView()
        }
        .windowStyle(.volumetric)
        .defaultSize(width: 0.5, height: 0.5, depth: 0.5, in: .meters)
    }
}
```

### 1.2 Sizing Options

```swift
// Points (default unit)
.defaultSize(width: 600, height: 400, depth: 600)

// Physical units
.defaultSize(width: 1, height: 1, depth: 0.5, in: .meters)

// Size3D
.defaultSize(Size3D(width: 600, height: 400, depth: 600))

// Rect3D with unit
.defaultSize(Rect3D(size: Size3D(width: 1, height: 1, depth: 1)), in: .meters)
```

Default volume size: 1280 x 1280 x 1280 points.

### 1.3 Volume Resizing (visionOS 2.0+)

```swift
VolumeContentView()
    .frame(
        minWidth: initialSize.width, maxWidth: initialSize.width * 2,
        minHeight: initialSize.height, maxHeight: initialSize.height * 2
    )
    .frame(minDepth: initialSize.depth, maxDepth: initialSize.depth * 2)
```

### 1.4 Scene Modifiers

| Modifier | Values | Availability |
|----------|--------|-------------|
| `.windowStyle(.volumetric)` | Required for volumes | visionOS 1.0+ |
| `.windowResizability(_)` | `.contentSize` (default for volumes), `.automatic`, `.contentMinSize` | visionOS 1.0+ |
| `.volumeWorldAlignment(_)` | `.automatic` (tilts adaptively), `.gravityAligned` (always flat) | visionOS 2.0+ |
| `.defaultWorldScalingBehavior(_)` | `.dynamic` (scales with distance) | visionOS 2.0+ |
| `.volumeBaseplateVisibility(_)` | `.automatic`, `.visible`, `.hidden` | visionOS 2.0+ |

---

### 1.5 Responsive Volume Sizing (BOT-anist Pattern)

Scale content dynamically when volume is resized:

```swift
private var initialVolumeSize: Size3D = Size3D(width: 900, height: 500, depth: 900)

WindowGroup(id: "RobotExploration") {
    GeometryReader3D { geometry in
        ExplorationView()
            .scaleEffect(geometry.size.width / initialVolumeSize.width)
            .onChange(of: geometry.size) { _, newSize in
                appState.robot?.speedScale = Float(newSize.width / initialVolumeSize.width)
            }
    }
}
.windowStyle(.volumetric)
.defaultWorldScaling(.dynamic)
.defaultSize(initialVolumeSize)
```

### 1.6 Fit Content to Volume Bounds

```swift
let baseExtents = robotVisualBounds.extents / appState.creationRoot.scale
let scaleToFitHeight = Float(viewBounds.extents.y * 0.8) / baseExtents.y
let scaleToFitWidth = Float(viewBounds.extents.x * 0.8) / baseExtents.x
appState.creationRoot.scale = SIMD3<Float>(
    repeating: min(scaleToFitWidth, scaleToFitHeight)
)
```

### 1.7 Multiplatform Volume Pattern

```swift
#if os(visionOS)
WindowGroup(id: "RobotExploration") {
    GeometryReader3D { geometry in
        ExplorationView()
            .volumeBaseplateVisibility(.visible)
            .ornament(attachmentAnchor: .scene(.topBack)) {
                OrnamentView()
            }
    }
}
.windowStyle(.volumetric)
.defaultWorldScaling(.dynamic)
#endif

// Platform-specific scale
#if os(visionOS)
    entity.scale = SIMD3<Float>(repeating: 0.23)
#else
    entity.scale = SIMD3<Float>(repeating: 0.027)
#endif
```

---

## 3. Spatial Layouts (visionOS 26+)

### 3.1 Depth Alignment

Position content along the Z-axis within a layout:

```swift
VStackLayout(spacing: 0).depthAlignment(.center) {
    Spacer()  // Pushes content to baseplate
    ContentView()
}

VStackLayout(spacing: 20).depthAlignment(.front) {
    BackLayerView()
    FrontLayerView()
}
```

### 3.2 3D Layout Rotation

Rotate layout contents in 3D space:

```swift
// Rotate the layout 90 degrees around X-axis (lay flat on baseplate)
RadialLayout(angleOffset: angleOffset) {
    ForEach(items) { item in
        ItemView(item: item)
            // Counter-rotate children to keep them upright
            .rotation3DLayout(Rotation3D(angle: .degrees(-90), axis: .x))
    }
}
.rotation3DLayout(Rotation3D(angle: .degrees(90), axis: .x))
```

### 3.3 3D Geometry Tracking

Track 3D position of views for opacity, layout decisions, etc.:

```swift
.onGeometryChange3D(for: Rect3D.self) { proxy in
    proxy.frame(in: .global)
} action: { newValue in
    let zPosition = backOfVolume.z - newValue.origin.z
    item.zPosition = zPosition
}
```

### 3.4 Custom Spatial Layout (RadialLayout Pattern)

From Canyon Crosser -- circular arrangement on a flat plane:

```swift
struct RadialLayout: Layout {
    var angleOffset: Angle

    func sizeThatFits(proposal: ProposedViewSize, subviews: Subviews, cache: inout ()) -> CGSize {
        let maxSize = subviews.reduce(CGSize.zero) { current, subview in
            let size = subview.sizeThatFits(proposal)
            return CGSize(
                width: max(current.width, size.width),
                height: max(current.height, size.height)
            )
        }
        return CGSize(width: maxSize.width * 3, height: maxSize.height * 3)
    }

    func placeSubviews(in bounds: CGRect, proposal: ProposedViewSize, subviews: Subviews, cache: inout ()) {
        let radius = min(bounds.width, bounds.height) / 3
        let angleStep = Angle.degrees(360.0 / Double(subviews.count))

        for (index, subview) in subviews.enumerated() {
            let angle = angleStep * Double(index) + angleOffset
            let x = bounds.midX + cos(angle.radians) * radius
            let y = bounds.midY + sin(angle.radians) * radius
            subview.place(at: CGPoint(x: x, y: y), anchor: .center, proposal: proposal)
        }
    }
}
```

### 3.5 Carousel Pattern (Complete)

```swift
VStackLayout(spacing: 0).depthAlignment(.center) {
    Spacer()

    RadialLayout(angleOffset: angleOffset) {
        ForEach(Array(zip(0..., $carouselModel.items)), id: \.1.id) { (index, $item) in
            LandmarkItemView(item: item)
                .opacity(1 - carouselModel.normalizedZPosition[index])
                .rotation3DLayout(Rotation3D(angle: .degrees(-90), axis: .x))
                .onGeometryChange3D(for: Rect3D.self) { proxy in
                    proxy.frame(in: .global)
                } action: { newValue in
                    item.zPosition = backOfVolume.z - newValue.origin.z
                }
        }
    }
    .rotation3DLayout(Rotation3D(angle: .degrees(90), axis: .x))

    CarouselPlatter()
}
```

---

## 4. SwiftUI + RealityKit Interoperability

### 4.1 ViewAttachmentComponent (visionOS 26+)

Attach SwiftUI views directly to RealityKit entities without the RealityView attachments builder:

```swift
RealityView { content in
    let entity = Entity()
    entity.position = [0, 1.5, -2]

    let attachment = ViewAttachmentComponent(rootView:
        Text("Status: Active")
            .padding()
            .glassBackgroundEffect()
    )
    entity.components.set(attachment)
    content.add(entity)
}
```

### 4.2 Billboard Positioning Helper

Position SwiftUI attachments at offset from entity, always facing camera:

```swift
func addBillboardingPositioningEntity(
    for viewComponent: Component,
    offset: SIMD3<Float>,
    relativeTo entity: Entity
) -> Entity {
    let positioningEntity = Entity()
    positioningEntity.position = offset
    positioningEntity.name = entity.name + ".positioningEntity"
    positioningEntity.components.set([viewComponent, BillboardComponent()])
    entity.addChild(positioningEntity)
    return positioningEntity
}
```

### 4.3 Scale Management

**ViewAttachmentComponent** -- apply inverse scale to maintain readable size:

```swift
let positioningEntity = addBillboardingPositioningEntity(
    for: trailNameAttachment,
    offset: SIMD3<Float>(x: 0, y: 1.1, z: 0),
    relativeTo: trailheadEntity
)
// Inverse scale so text remains readable regardless of parent scale
positioningEntity.scale = 1.0 / trailheadEntity.scale(relativeTo: nil)
```

**PresentationComponent** -- NO inverse scale needed (uses system dynamic scaling):

```swift
var popover = PresentationComponent(
    configuration: .popover(arrowEdge: .bottom),
    content: HikeDetailView(hike: hike)
)
popover.isPresented = false

let positioningEntity = addBillboardingPositioningEntity(
    for: popover,
    offset: SIMD3<Float>(0.0, 1.4, 0.0),
    relativeTo: trailheadEntity
)
// No inverse scale needed for PresentationComponent!
```

### 4.4 PresentationComponent (visionOS 26+)

Attach SwiftUI popovers and modals to RealityKit entities:

```swift
var popover = PresentationComponent(
    configuration: .popover(arrowEdge: .bottom),
    content: DetailView(item: item)
)
popover.isPresented = false
entity.components.set(popover)

// Toggle presentation
entity.components[PresentationComponent.self]?.isPresented = true
```

---

## 5. Observable Entities (visionOS 26+)

### 5.1 Observable Component Pattern

Use `entity.observable.components` to make RealityKit state reactive in SwiftUI:

```swift
// Define components
struct HikerProgressComponent: Component {
    var hikeProgress: Float = 0.0
}

struct HikeTimingComponent: Component {
    var speed: Float = 1.0
    var arrivalTime: Date?
    var departureTime: Date?
}

struct HikeDragStateComponent: Component {
    var isDragging: Bool = false
}

struct HikePlaybackStateComponent: Component {
    var isPlaying: Bool = false
}
```

### 5.2 Observable Access Pattern

```swift
@Observable
class AppModel {
    var hikerEntity: Entity!

    var hikerProgressComponent: HikerProgressComponent {
        get {
            guard let component = hikerEntity.observable.components[HikerProgressComponent.self]
            else { fatalError("Missing HikerProgressComponent") }
            return component
        }
        set {
            hikerEntity.observable.components[HikerProgressComponent.self] = newValue
        }
    }
}
```

### 5.3 Reacting in RealityView

```swift
RealityView { content in
    // make: setup
} update: { content in
    // Automatically called when observable component changes
    setSunlight(
        for: calculateTimeOfDay(from: appModel.hikerProgressComponent.hikeProgress),
        shouldAnimateChange: appModel.shouldAnimateSunlightChange
    )
}
```

### 5.4 Observable Rules

| Context | Can Modify? |
|---------|------------|
| Custom Systems (`update()`) | Yes |
| Gesture closures | Yes |
| RealityView `make:` closure | Yes |
| View body | NO |
| RealityView `update:` closure | NO (read only) |

- Modifying **any** property in an observable component triggers the **entire** component update
- **Never observe and modify the same variable in the same view** (infinite loop)
- Scope observable components carefully -- group related state, separate unrelated state

---

## 7. Volume Lifecycle & Content Patterns

### 7.1 Content Positioning

```swift
// Position content at baseplate (bottom of volume)
VStackLayout(spacing: 0).depthAlignment(.center) {
    Spacer()
    Content3DView()
}

// Center content in volume
GeometryReader3D { proxy in
    let bounds = proxy.frame(in: .local)
    RealityView { content in
        entity.position = SIMD3<Float>(
            Float(bounds.midX),
            Float(bounds.midY),
            Float(bounds.midZ)
        )
        content.add(entity)
    }
}
```

### 7.2 Coordinate Conversion (Local ↔ Scene)

Convert between SwiftUI (GeometryReader3D) and RealityKit coordinate spaces:

```swift
GeometryReader3D { geometry in
    RealityView { content in
        // ...
    } update: { content in
        // Convert SwiftUI local frame to RealityKit scene coordinates
        let viewBounds = content.convert(
            geometry.frame(in: .local),
            from: .local,
            to: .scene
        )
        // viewBounds.extents → SIMD3<Float> size in scene space
        // viewBounds.min / .max → corners in scene space
    }
}
```

### 7.3 Fit Entity to Volume (Responsive Scaling)

```swift
RealityView { content in
    guard let model = try? await ModelEntity(named: "MyModel") else { return }
    content.add(model)
} update: { content in
    guard let model = content.entities.first else { return }
    let viewBounds = content.convert(geometry.frame(in: .local), from: .local, to: .scene)

    // Calculate base extents (extents at scale 1.0)
    let baseExtents = model.visualBounds(relativeTo: nil).extents / model.scale

    // Uniform scale to fit width
    let scale = Float(viewBounds.extents.x) / baseExtents.x
    model.scale = SIMD3<Float>(repeating: scale)

    // Align to bottom of volume
    model.position.y -= model.visualBounds(relativeTo: nil).min.y
    model.position.y += viewBounds.min.y
}
```

**Key APIs:**
- `Entity.visualBounds(relativeTo:)` → `BoundingBox` with `.extents`, `.min`, `.max`
- `content.convert(_:from:to:)` → coordinate space conversion
- `SIMD3<Float>(repeating:)` → uniform scale

### 7.4 Volumetric-Only App (Info.plist)

Launch directly into a volume (no 2D window):

```xml
<key>UIApplicationPreferredDefaultSceneSessionRole</key>
<string>UIWindowSceneSessionRoleVolumetricApplication</string>
```

### 7.5 Mixed SwiftUI + RealityKit

```swift
ZStack {
    // RealityKit 3D content fills the volume
    RealityView { content in
        let scene = try await Entity(named: "Scene", in: realityKitContentBundle)
        content.add(scene)
    }

    // SwiftUI overlay (ornament style)
    VStack {
        Spacer()
        HStack {
            Button("Play") { }
            Button("Pause") { }
        }
        .padding()
        .glassBackgroundEffect()
    }
}
```

### 7.6 Programmatic Volume Management

```swift
@Environment(\.openWindow) private var openWindow
@Environment(\.dismissWindow) private var dismissWindow

// Open volume
openWindow(id: "preview-volume")

// Close volume
dismissWindow(id: "preview-volume")
```

---

## 8. Advanced Patterns from Apple Samples

### 8.1 Parallel Asset Loading (Swift Splash)

```swift
try await withThrowingTaskGroup(of: Entity.self) { group in
    for name in ["Part1", "Part2", "Part3"] {
        group.addTask {
            try await Entity(named: name, in: realityKitContentBundle)
        }
    }
    for try await entity in group {
        content.add(entity)
    }
}
```

### 8.2 Transparency Sorting (Swift Splash)

```swift
let sortGroup = ModelSortGroupComponent(order: 1)
entity.components.set(sortGroup)
// Higher order = renders later (on top). Essential for correct transparency.
```

### 8.3 Entity Discovery in Volumes

```swift
// Find named entities from RCP scene
let trailhead = scene.findEntity(named: "Trailhead")

// Traverse hierarchy
func processDescendants(_ entity: Entity) {
    for child in entity.children {
        if child.components.has(ModelComponent.self) {
            // Process model
        }
        processDescendants(child)
    }
}
```

### 8.4 Dynamic Content Updates

Update 3D content from observable state changes:

```swift
// In a custom System
class HikerProgressSystem: System {
    static let query = EntityQuery(where: .has(HikerProgressComponent.self))

    required init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        for entity in context.entities(matching: Self.query, updatingSystemWhen: .rendering) {
            guard let progress = entity.components[HikerProgressComponent.self] else { continue }
            // Update entity position along trail path
            let position = trailPath.point(at: progress.hikeProgress)
            entity.position = position
        }
    }
}
```

---
