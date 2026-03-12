# Examples & Patterns

## 1. Scene Types

visionOS apps use three scene types: **windows**, **volumes**, and **immersive spaces**. Apps can combine all three.

### 1.1 WindowGroup

The standard container for 2D window content. Supports multiple instances.

**Availability:** visionOS 1.0+

```swift
// Basic window
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}

// Named window with identifier (for programmatic opening)
WindowGroup(id: "detail-window") {
    DetailView()
}

// Window with value type for data-driven windows
WindowGroup(id: "item", for: Item.ID.self) { $itemId in
    ItemDetailView(itemId: itemId)
}
```

**Scene modifiers for WindowGroup:**

```swift
WindowGroup {
    ContentView()
}
.defaultSize(width: 800, height: 600)                          // visionOS 1.0+
.defaultSize(CGSize(width: 800, height: 600))                  // visionOS 1.0+
.windowResizability(.contentSize)                               // visionOS 1.0+
.windowStyle(.plain)                                            // visionOS 1.0+
.windowStyle(.volumetric)                                       // visionOS 1.0+
```

### 1.2 Window (Unique Window)

Creates a unique window that cannot be duplicated. Only one instance can exist at a time.

**Availability:** visionOS 26+

```swift
@main
struct MyApp: App {
    var body: some Scene {
        // Unique window -- only one instance at a time
        Window("Now Playing", id: "now-playing") {
            NowPlayingView()
        }
        .defaultSize(width: 400, height: 300)

        // Standard windows can still coexist
        WindowGroup(id: "browser") {
            BrowserView()
        }
    }
}
```

Use `Window` instead of `WindowGroup` when the interface should not be duplicated (game windows, video calls, media players).

### 1.3 ImmersiveSpace

Creates a full spatial experience. Only one ImmersiveSpace can be open at a time across all apps.

**Availability:** visionOS 1.0+

```swift
@main
struct MyApp: App {
    @State private var currentStyle: ImmersionStyle = .mixed

    var body: some Scene {
        WindowGroup {
            ContentView()
        }

        ImmersiveSpace(id: "solar-system") {
            SolarSystemView()
        }
        .immersionStyle(selection: $currentStyle, in: .mixed, .progressive, .full)
    }
}
```

**Immersion styles:**

| Style | Description | Availability |
|-------|-------------|-------------|
| `.mixed` | Virtual content blended with passthrough | visionOS 1.0+ |
| `.progressive` | Partial replacement of physical view | visionOS 1.0+ |
| `.full` | Complete replacement of physical surroundings | visionOS 1.0+ |

```swift
// Progressive with custom range and initial amount
ImmersiveSpace(id: "environment") {
    EnvironmentView()
}
.immersionStyle(
    selection: .constant(.progressive),
    in: .progressive(0.2...1.0, initialAmount: 0.8)  // visionOS 2.0+
)
```

**ImmersiveSpace scene modifiers:**

```swift
ImmersiveSpace(id: "mySpace") {
    ImmersiveView()
}
.immersionStyle(selection: $style, in: .mixed, .full)           // visionOS 1.0+
.upperLimbVisibility(.visible)                                   // visionOS 1.0+
.preferredSurroundingsEffect(.systemDark)                        // visionOS 1.0+
.immersiveEnvironmentBehavior(.coexist)                          // visionOS 26+
```

**Upper limb visibility options:**

```swift
.upperLimbVisibility(.visible)     // Show user's hands/arms
.upperLimbVisibility(.hidden)      // Hide user's hands/arms
.upperLimbVisibility(.automatic)   // System decides
```

---

## 2. RealityView

The bridge between SwiftUI and RealityKit for displaying 3D content.

**Availability:** visionOS 1.0+

### 2.1 Initializers

**Basic initializer with make closure:**

```swift
RealityView { content in
    // Asynchronous setup -- runs once
    if let model = try? await ModelEntity(named: "Robot") {
        content.add(model)
    }
}
```

**With update closure:**

```swift
RealityView { content in
    if let model = try? await ModelEntity(named: "Scene") {
        content.add(model)
    }
} update: { content in
    // Called when SwiftUI state changes
    if let entity = content.entities.first {
        entity.transform.scale = [scale, scale, scale]
    }
}
```

**Full signature with make, update, placeholder, and attachments:**

```swift
// init(make:update:placeholder:attachments:)
RealityView { content, attachments in
    // make: async setup
    if let scene = try? await Entity(named: "Scene", in: realityKitContentBundle) {
        content.add(scene)
    }

    // Access SwiftUI attachments
    if let label = attachments.entity(for: "info-label") {
        label.position = [0, 0.2, 0]
        content.add(label)
    }
} update: { content, attachments in
    // update: called on state changes
} placeholder: {
    // Shown while make closure loads
    ProgressView()
} attachments: {
    // Define SwiftUI views as 3D attachments
    Attachment(id: "info-label") {
        Text("Hello, World!")
            .font(.title)
            .padding()
            .glassBackgroundEffect()
    }
}
```

### 2.2 RealityViewContent Methods

```swift
RealityView { content in
    let entity = ModelEntity(mesh: .generateSphere(radius: 0.1))

    content.add(entity)                     // Add entity to the scene
    content.remove(entity)                  // Remove entity from scene

    // Access all entities
    for entity in content.entities {
        // iterate
    }
    let first = content.entities.first      // First entity
}
```

### 2.3 Coordinate Conversion

RealityView uses a coordinate system where 1 unit = 1 meter, y-axis points up, z-axis points toward viewer.

```swift
RealityView { content in
    // Convert from SwiftUI coordinate space to RealityKit entity space
    let rkPoint = content.convert(
        swiftUIPoint,
        from: .local,           // SwiftUI coordinate space
        to: entity              // Target entity
    )

    // Convert transforms between coordinate spaces
    let transform = content.transform(
        from: .local,           // Source coordinate space
        to: .scene              // Target coordinate space
    )

    // Convert from entity space to immersive space
    let immersiveTransform = content.transform(
        from: entity,
        to: .immersiveSpace
    )
}
```

**Coordinate spaces available:**

| Space | Description |
|-------|-------------|
| `.local` | Current SwiftUI view coordinate space (points) |
| `.global` | Window coordinate space |
| `.immersiveSpace` | Immersive space origin (at floor level, below user) |
| `.scene` | RealityKit scene coordinate space |
| Entity reference | Specific entity's local coordinate space |

**Gesture coordinate conversion:**

```swift
.gesture(
    SpatialTapGesture(coordinateSpace: .immersiveSpace)
        .targetedToAnyEntity()
        .onEnded { value in
            // Convert tap location from immersive space to entity local space
            let localPos = value.convert(
                value.location3D,
                from: .immersiveSpace,
                to: targetEntity
            )
        }
)
```

### 2.4 Attachments (Classic Pattern)

**Availability:** visionOS 1.0+

```swift
RealityView { content, attachments in
    let scene = try? await Entity(named: "Scene", in: realityKitContentBundle)

    if let scene {
        content.add(scene)
    }

    // Retrieve attachment by ID -- returns ViewAttachmentEntity
    if let attachment = attachments.entity(for: "price-tag") {
        attachment.position = [0, 0.15, 0]
        scene?.addChild(attachment)     // Add as child of model
    }
} attachments: {
    Attachment(id: "price-tag") {
        VStack {
            Text("$29.99")
                .font(.headline)
            Text("Add to Cart")
                .font(.caption)
        }
        .padding()
        .glassBackgroundEffect()
    }
}
```

### 2.5 ViewAttachmentComponent (New Pattern)

Declare SwiftUI views inline with RealityKit entity code, without using the RealityView attachments builder.

**Availability:** visionOS 26+

```swift
RealityView { content in
    let entity = Entity()
    entity.position = [0, 1.5, -2]

    // Attach SwiftUI view directly via component
    let attachment = ViewAttachmentComponent(rootView:
        VStack {
            Text("Status: Active")
                .font(.title2)
            Image(systemName: "checkmark.circle.fill")
        }
        .padding()
        .glassBackgroundEffect()
    )
    entity.components.set(attachment)
    content.add(entity)
}
```

### 2.6 Gestures with RealityView

```swift
RealityView { content in
    let cube = ModelEntity(mesh: .generateBox(size: 0.2))
    cube.components.set(InputTargetComponent())
    cube.generateCollisionShapes(recursive: false)
    content.add(cube)
}
.gesture(
    TapGesture()
        .targetedToAnyEntity()
        .onEnded { value in
            print("Tapped entity: \(value.entity.name)")
        }
)
.gesture(
    DragGesture()
        .targetedToAnyEntity()
        .onChanged { value in
            value.entity.position = value.convert(
                value.location3D,
                from: .local,
                to: value.entity.parent!
            )
        }
)
```

---

## 3. Volumes

Volumes are 3D containers that display content in a bounded box. Users can reposition them but content is clipped to the volume boundary.

### 3.1 Creating a Volume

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

### 3.2 Volume Sizing

```swift
// Default size in points
.defaultSize(width: 600, height: 400, depth: 600)              // visionOS 1.0+

// Default size in physical units
.defaultSize(width: 1, height: 1, depth: 0.5, in: .meters)     // visionOS 1.0+

// Using Size3D
.defaultSize(Size3D(width: 600, height: 400, depth: 600))      // visionOS 1.0+

// With Rect3D and unit
.defaultSize(
    Rect3D(size: Size3D(width: 1, height: 1, depth: 1)),
    in: .meters
)                                                                // visionOS 1.0+
```

**Default volume size:** 1280 x 1280 x 1280 points.

**Important:** Volume size is immutable after creation in visionOS 1.0. Users cannot resize volumes in visionOS 1.x.

### 3.3 volumeWorldAlignment

Controls whether the volume stays gravity-aligned or tilts adaptively when lifted.

**Availability:** visionOS 2.0+

```swift
WindowGroup {
    ContentView()
}
.windowStyle(.volumetric)
.volumeWorldAlignment(.gravityAligned)
```

| Value | Behavior |
|-------|----------|
| `.automatic` | (Default) Adaptive tilting -- parallel to floor at eye level, tilts when raised above horizon. Best for interactive content. |
| `.gravityAligned` | Always parallel to the floor. Matches visionOS 1.x behavior. Best for ambient or display content. |

### 3.4 defaultWorldScalingBehavior

Controls how volume content scales as it moves further from the user.

**Availability:** visionOS 2.0+

```swift
WindowGroup {
    ContentView()
}
.windowStyle(.volumetric)
.defaultWorldScalingBehavior(.dynamic)
```

| Value | Behavior |
|-------|----------|
| `.dynamic` | Content scales to remain readable at distance, similar to how windows and toolbars behave. |
| Default | Content maintains its physical size regardless of distance. |

### 3.5 volumeBaseplateVisibility

Controls whether the baseplate guide appears at the bottom of volumes.

**Availability:** visionOS 2.0+

```swift
WindowGroup {
    ContentView()
        .volumeBaseplateVisibility(.hidden)
}
.windowStyle(.volumetric)
```

| Value | Behavior |
|-------|----------|
| `.automatic` | System decides based on context |
| `.visible` | Baseplate always shown (default in visionOS 2.0+) |
| `.hidden` | Baseplate never shown |

### 3.6 windowResizability

Controls how users can resize the window/volume.

**Availability:** visionOS 1.0+

```swift
// Automatic -- default for windows, users resize freely
WindowGroup {
    ContentView()
}
.windowResizability(.automatic)

// Content size -- size determined by content frame
// This is the DEFAULT for volumes
WindowGroup {
    ContentView()
        .frame(minWidth: 400, maxWidth: 800,
               minHeight: 300, maxHeight: 600)
}
.windowResizability(.contentSize)

// Content min size -- minimum from content, user can grow larger
WindowGroup {
    ContentView()
        .frame(minWidth: 400, minHeight: 300)
}
.windowResizability(.contentMinSize)
```

| Value | Behavior | Default For |
|-------|----------|-------------|
| `.automatic` | Standard resizable behavior | Windows |
| `.contentSize` | Window size matches content frame constraints | Volumes |
| `.contentMinSize` | Minimum from content, users can grow larger | -- |

### 3.7 Volume Resizing (visionOS 2.0+)

```swift
VolumeContentView()
    .frame(
        minWidth: initialSize.width,
        maxWidth: initialSize.width * 2,
        minHeight: initialSize.height,
        maxHeight: initialSize.height * 2
    )
    .frame(
        minDepth: initialSize.depth,
        maxDepth: initialSize.depth * 2
    )
```

### 3.8 Volume Viewpoint Detection

**Availability:** visionOS 2.0+

```swift
Model3D(named: "Trophy")
    .onVolumeViewpointChange { oldValue, newValue in
        // React to user moving around the volume
        rotation = newValue.squareAzimuth.orientation
    }

// With update strategy
.onVolumeViewpointChange(updateStrategy: .all) { _, newValue in
    // Receives ALL viewpoint changes, not just cardinal directions
    currentViewpoint = newValue
}

// Restrict which sides receive interaction
.supportedVolumeViewpoints([.front, .left, .right])
```

---

## 4. Ornaments

Ornaments present floating controls around windows and volumes without obscuring content.

### 4.1 Toolbar Placement (Simple)

**Availability:** visionOS 1.0+

```swift
ContentView()
    .toolbar {
        ToolbarItem(placement: .bottomOrnament) {
            HStack {
                Button("Play", systemImage: "play.fill") { }
                Button("Pause", systemImage: "pause.fill") { }
                Button("Stop", systemImage: "stop.fill") { }
            }
        }
    }

// With toolbar item groups
.toolbar {
    ToolbarItemGroup(placement: .bottomOrnament) {
        Button("Option 1") { }
        Button("Option 2") { }
        Button("Option 3") { }
    }
}
```

### 4.2 Custom Ornament Modifier

**Availability:** visionOS 1.0+

```swift
// Full API signature:
// .ornament(
//     visibility: Visibility,
//     attachmentAnchor: OrnamentAttachmentAnchor,
//     contentAlignment: Alignment,
//     @ViewBuilder ornament: () -> some View
// )

ContentView()
    .ornament(
        visibility: .visible,
        attachmentAnchor: .scene(.bottom),
        contentAlignment: .center
    ) {
        HStack(spacing: 12) {
            Button("New", systemImage: "pencil") { }
            Button("Save", systemImage: "square.and.arrow.down") { }
            Button("Share", systemImage: "square.and.arrow.up") { }
        }
        .labelStyle(.iconOnly)
        .padding()
        .glassBackgroundEffect()
    }
```

**Attachment anchor positions (2D scenes):**

```swift
.attachmentAnchor: .scene(.top)
.attachmentAnchor: .scene(.bottom)
.attachmentAnchor: .scene(.leading)
.attachmentAnchor: .scene(.trailing)
.attachmentAnchor: .scene(.topLeading)
.attachmentAnchor: .scene(.topTrailing)
.attachmentAnchor: .scene(.bottomLeading)
.attachmentAnchor: .scene(.bottomTrailing)
```

**3D anchor positions (volumes) using UnitPoint3D:**

```swift
.ornament(attachmentAnchor: .scene(.topBack)) {
    ProgressView()
        .padding()
        .glassBackgroundEffect()
}

.ornament(attachmentAnchor: .scene(.bottomFront)) {
    Text("Label")
        .padding()
        .glassBackgroundEffect()
}
```

### 4.3 TabView Ornaments

TabView automatically generates ornament-based tab navigation on visionOS.

```swift
TabView {
    Tab("Home", systemImage: "house") {
        HomeView()
    }
    Tab("Settings", systemImage: "gear") {
        SettingsView()
    }
}
```

---

## 5. Window Management

### 5.1 openWindow / dismissWindow

**Availability:** visionOS 1.0+

```swift
struct ContentView: View {
    @Environment(\.openWindow) private var openWindow
    @Environment(\.dismissWindow) private var dismissWindow

    var body: some View {
        VStack {
            // Open a window by identifier
            Button("Open Detail") {
                openWindow(id: "detail-window")
            }

            // Open with value
            Button("Open Item") {
                openWindow(id: "item", value: selectedItem.id)
            }

            // Dismiss a specific window
            Button("Close Detail") {
                dismissWindow(id: "detail-window")
            }
        }
    }
}
```

### 5.2 openImmersiveSpace / dismissImmersiveSpace

**Availability:** visionOS 1.0+

Both actions are **asynchronous** and must be called within a `Task`.

```swift
struct ContentView: View {
    @Environment(\.openImmersiveSpace) private var openImmersiveSpace
    @Environment(\.dismissImmersiveSpace) private var dismissImmersiveSpace

    var body: some View {
        VStack {
            Button("Enter Space") {
                Task {
                    let result = await openImmersiveSpace(id: "solar-system")
                    switch result {
                    case .opened:
                        // Successfully opened
                        break
                    case .userCancelled:
                        // User declined
                        break
                    case .error(let error):
                        print("Error: \(error)")
                    @unknown default:
                        break
                    }
                }
            }

            Button("Exit Space") {
                Task {
                    await dismissImmersiveSpace()
                    // No ID needed -- dismisses the currently open space
                }
            }
        }
    }
}
```

**OpenImmersiveSpaceAction.Result cases:**

| Case | Description |
|------|-------------|
| `.opened` | Space was successfully opened |
| `.userCancelled` | User declined to open the space |
| `.error(Error)` | An error occurred while opening |

**Constraint:** Only one ImmersiveSpace can be open at a time across all apps on the device.

---

## 6. 3D Content

### 6.1 Model3D

Displays 3D models from USDZ or .reality files asynchronously.

**Availability:** visionOS 1.0+

**Simple usage:**

```swift
// From app bundle
Model3D(named: "Robot")

// From bundle reference
Model3D(named: "Scene", bundle: realityKitContentBundle)

// From URL
Model3D(url: Bundle.main.url(forResource: "model", withExtension: "usdz")!)
```

**With placeholder:**

```swift
Model3D(named: "Robot") { model in
    model
        .resizable()
        .aspectRatio(contentMode: .fit)
} placeholder: {
    ProgressView()
}
```

**Phase-based control with Model3DPhase:**

```swift
Model3D(url: modelURL) { phase in
    switch phase {
    case .empty:
        ProgressView()

    case .success(let resolvedModel):
        resolvedModel
            .resizable()
            .aspectRatio(contentMode: .fit)
            .scaleEffect(0.4)

    case .failure(let error):
        ContentUnavailableView(
            error.localizedDescription,
            systemImage: "exclamationmark.triangle.fill"
        )

    @unknown default:
        EmptyView()
    }
}
```

**Model3DPhase enum:**

| Case | Associated Value | Description |
|------|-----------------|-------------|
| `.empty` | -- | Initial state, no model loaded |
| `.success` | `ResolvedModel3D` | Model loaded, ready for display |
| `.failure` | `Error` | Loading failed |

**ResolvedModel3D modifiers:**

```swift
resolvedModel
    .resizable()                              // Enable responsive sizing
    .aspectRatio(contentMode: .fit)           // Maintain proportions
    .scaledToFit()                            // Scale to fit container
    .scaleEffect(0.5)                         // Scale transform
```

### 6.2 RealityView Content Entities

```swift
RealityView { content in
    // Create entities programmatically
    let sphere = ModelEntity(
        mesh: .generateSphere(radius: 0.1),
        materials: [SimpleMaterial(color: .blue, isMetallic: true)]
    )
    sphere.position = [0, 1.5, -1]
    content.add(sphere)

    // Load from Reality Composer Pro
    if let scene = try? await Entity(named: "MainScene", in: realityKitContentBundle) {
        content.add(scene)
    }
}
```

### 6.3 Entity Manipulation

```swift
// Positioning (units are meters)
entity.position = SIMD3<Float>(0, 1.5, -2)
entity.position = [0, 1.5, -2]     // Shorthand

// Scaling
entity.transform.scale = [2, 2, 2]
entity.scale = SIMD3<Float>(repeating: 0.5)

// Rotation
entity.transform.rotation = simd_quatf(
    angle: .pi / 4,
    axis: [0, 1, 0]
)

// Make entity interactive
entity.components.set(InputTargetComponent())
entity.generateCollisionShapes(recursive: false)

// Parent-child
parentEntity.addChild(childEntity)
```

---

## 7. Glass Background Effect

Applies the signature visionOS glass material to views. Works on windows, volumes, ornaments, and attachments.

**Availability:** visionOS 1.0+

### 7.1 API Signature

```swift
.glassBackgroundEffect(
    _ effect: GlassBackgroundEffect = .automatic,
    in shape: (some InsettableShape)? = nil,
    displayMode: GlassBackgroundDisplayMode = .always
)
```

### 7.2 Effect Types

```swift
// Default glass
.glassBackgroundEffect()

// Automatic (same as default)
.glassBackgroundEffect(.automatic)

// Solid glass plate
.glassBackgroundEffect(.plate)

// Feathered soft edges with customization
.glassBackgroundEffect(
    .feathered(padding: 16, softEdgeRadius: 8)
)
```

### 7.3 Display Modes

```swift
// Always show glass (default)
.glassBackgroundEffect(displayMode: .always)

// Only show if no glass exists in parent hierarchy
.glassBackgroundEffect(displayMode: .implicit)

// Never show glass effect
.glassBackgroundEffect(displayMode: .never)
```

### 7.4 With Shape

```swift
// Circular glass background
Text("Moon")
    .font(.extraLargeTitle)
    .padding(48)
    .glassBackgroundEffect(.plate, in: .circle, displayMode: .always)

// Rounded rectangle
Text("Hello")
    .padding()
    .glassBackgroundEffect(in: .rect(cornerRadius: 20))

// Capsule shape
Label("Status", systemImage: "checkmark")
    .padding()
    .glassBackgroundEffect(in: .capsule)
```

### 7.5 Practical Usage Patterns

```swift
// Ornament with glass
.ornament(attachmentAnchor: .scene(.bottom)) {
    HStack {
        Button("A") { }
        Button("B") { }
    }
    .padding()
    .glassBackgroundEffect()    // Standard practice for ornaments
}

// RealityView attachment with glass
Attachment(id: "label") {
    Text("Info Panel")
        .padding()
        .glassBackgroundEffect()
}

// Nested glass with implicit mode
VStack {
    Text("Outer container")
}
.glassBackgroundEffect()
.overlay {
    Text("Inner -- uses .implicit to avoid double glass")
        .glassBackgroundEffect(displayMode: .implicit)
}
```

---

## 8. Scene Phases and Restoration

### 8.1 ScenePhase

Standard SwiftUI lifecycle, with visionOS-specific behaviors.

**Availability:** visionOS 1.0+

```swift
struct ContentView: View {
    @Environment(\.scenePhase) private var scenePhase

    var body: some View {
        MainContentView()
            .onChange(of: scenePhase) { oldPhase, newPhase in
                switch newPhase {
                case .active:
                    // Fully visible and interactive
                    resumeActivity()
                case .inactive:
                    // Visible but not receiving input
                    pauseActivity()
                case .background:
                    // Not visible, still running
                    saveState()
                @unknown default:
                    break
                }
            }
    }
}
```

| Phase | Description | visionOS Behavior |
|-------|-------------|-------------------|
| `.active` | Foreground, interactive | Scene is visible and user can interact |
| `.inactive` | Foreground, not interactive | Brief interruptions (e.g., system overlay) |
| `.background` | Off-screen | Scene is hidden but process may continue |

**ImmersiveSpace phases:** Immersive spaces use the same scene phases. Opening a space moves it to `.active`; the system may transition to `.inactive` at any time.

### 8.2 Scene Restoration (visionOS 26+)

Control whether scenes persist and restore when users return to a room or restart the device.

```swift
@main
struct MyApp: App {
    var body: some Scene {
        // Restorable window -- will come back when user returns
        WindowGroup(id: "main") {
            MainView()
        }

        // Non-restorable -- transient UI like a welcome screen
        WindowGroup(id: "welcome") {
            WelcomeView()
        }
        .restorationBehavior(.disabled)

        // Automatically restorable (default)
        WindowGroup(id: "dashboard") {
            DashboardView()
        }
        .restorationBehavior(.automatic)
    }
}
```

**SceneRestorationBehavior values:**

| Value | Behavior |
|-------|----------|
| `.automatic` | System manages restoration (default). Locked windows restore when user returns to room. |
| `.disabled` | Scene is never restored. Use for transient or context-dependent UI. |

**Surface persistence (visionOS 26+):** Users can snap windows and volumes to physical surfaces. Locked content persists even after device restart, restoring in the same physical location.

---

## 9. Platform-Specific Modifiers

### 9.1 Conditional Compilation

```swift
// Check for visionOS platform
#if os(visionOS)
import RealityKit
#endif

struct ContentView: View {
    var body: some View {
        VStack {
            Text("Hello")

            #if os(visionOS)
            Model3D(named: "Globe")
                .frame(depth: 200)
            #endif
        }
    }
}
```

**Cross-platform toolbar placement:**

```swift
.toolbar {
    #if os(visionOS)
    ToolbarItem(placement: .bottomOrnament) {
        controlButtons
    }
    #else
    ToolbarItem(placement: .bottomBar) {
        controlButtons
    }
    #endif
}
```

### 9.2 .windowStyle()

**Availability:** visionOS 1.0+

```swift
// Standard 2D window (default)
WindowGroup {
    ContentView()
}
.windowStyle(.plain)

// 3D volumetric window
WindowGroup {
    ContentView()
}
.windowStyle(.volumetric)
```

| Style | Description |
|-------|-------------|
| `.plain` | Standard flat window with glass background (default) |
| `.volumetric` | 3D bounded container with depth |

### 9.3 .defaultSize(width:height:depth:)

**Availability:** visionOS 1.0+

```swift
// 2D window sizing
WindowGroup {
    ContentView()
}
.defaultSize(width: 800, height: 600)

// 3D volume sizing in points
WindowGroup {
    ContentView()
}
.windowStyle(.volumetric)
.defaultSize(width: 600, height: 400, depth: 600)

// 3D volume sizing in meters
WindowGroup {
    ContentView()
}
.windowStyle(.volumetric)
.defaultSize(width: 0.5, height: 0.5, depth: 0.5, in: .meters)
```

### 9.4 Hover Effects

**Availability:** visionOS 1.0+

Always add hover effects to custom interactive elements for eye-tracking highlight feedback.

```swift
Button("Action") { }
    .hoverEffect()                           // Default highlight
    .hoverEffect(.automatic)                 // System decides
    .hoverEffect(.highlight)                 // Subtle highlight
    .hoverEffect(.lift)                      // Lift toward user
```

### 9.5 Surroundings Effects

**Availability:** visionOS 1.0+

```swift
// Dim passthrough for focused experience
ImmersiveSpace(id: "theater") {
    TheaterView()
}
.preferredSurroundingsEffect(.systemDark)

// Custom color tint on passthrough
.preferredSurroundingsEffect(
    SurroundingsEffect.colorMultiply(.blue)
)
```

### 9.6 Immersive Environment Coexistence

**Availability:** visionOS 26+

```swift
ImmersiveSpace(id: "mixed-content") {
    MixedContentView()
}
.immersionStyle(selection: .constant(.mixed), in: .mixed)
.immersiveEnvironmentBehavior(.coexist)
// Allows content to appear alongside system environments
```

### 9.7 Z-Axis Depth Modifiers

**Availability:** visionOS 1.0+

Add depth to 2D window content without using volumes:

```swift
// Push view forward along z-axis (in points)
Text("Hello").offset(z: 50)

// 3D transform (rotation, scale, translation)
view.transform3DEffect(
    AffineTransform3D(translation: .init(x: 0, y: 0, z: 100))
)

// 3D rotation
view.rotation3DEffect(.degrees(45), axis: (x: 0, y: 1, z: 0))

// Frame depth for 3D content in windows
Model3D(named: "Globe").frame(depth: 200)
```

| Modifier | Purpose |
|----------|---------|
| `.offset(z:)` | Translate view along z-axis (points) |
| `.transform3DEffect(_:)` | Full 3D affine transform |
| `.rotation3DEffect(_:axis:)` | Rotate around arbitrary axis |
| `.frame(depth:)` | Set depth dimension for 3D content |

**Depth text pattern** (stacked layers with progressive z-offset):

```swift
ZStack {
    // Shadow at z=0
    text.foregroundStyle(.black).blur(radius: 12).opacity(0.6)
    // Middle layers with progressive offset
    ForEach(1..<5, id: \.self) { layer in
        text.offset(z: Double(100 * layer) * progress)
            .opacity(Double(layer) / 5.0)
    }
    // Front layer with max offset
    text.offset(z: 500 * progress)
}
.onAppear {
    withAnimation(.interpolatingSpring(stiffness: 200, damping: 10).delay(1)) {
        progress = 1.0
    }
}
```

---

## 10. Complete App Examples

### 10.1 Multi-Scene visionOS App

```swift
import SwiftUI
import RealityKit

@main
struct SpatialApp: App {
    @State private var immersionStyle: ImmersionStyle = .mixed

    var body: some Scene {
        // Main window
        WindowGroup {
            ContentView()
        }
        .defaultSize(width: 800, height: 600)

        // Detail window (multiple instances allowed)
        WindowGroup(id: "detail", for: String.self) { $itemId in
            if let itemId {
                DetailView(id: itemId)
            }
        }
        .defaultSize(width: 400, height: 300)

        // Volume for 3D preview
        WindowGroup(id: "preview-volume") {
            VolumePreviewView()
        }
        .windowStyle(.volumetric)
        .defaultSize(width: 0.4, height: 0.4, depth: 0.4, in: .meters)
        .volumeWorldAlignment(.gravityAligned)
        .volumeBaseplateVisibility(.hidden)

        // Immersive space
        ImmersiveSpace(id: "immersive") {
            ImmersiveExperienceView()
        }
        .immersionStyle(selection: $immersionStyle, in: .mixed, .progressive, .full)
        .upperLimbVisibility(.visible)
    }
}
```

### 10.2 Volume with RealityView and Ornaments

```swift
struct VolumePreviewView: View {
    @State private var scale: Float = 1.0
    @State private var rotation = Rotation3D.identity

    var body: some View {
        RealityView { content in
            if let model = try? await ModelEntity(named: "Trophy") {
                model.components.set(InputTargetComponent())
                model.generateCollisionShapes(recursive: false)
                content.add(model)
            }
        } update: { content in
            if let entity = content.entities.first {
                entity.transform.scale = [scale, scale, scale]
            }
        }
        .rotation3DEffect(rotation)
        .onVolumeViewpointChange { _, newValue in
            rotation = Rotation3D.slerp(
                from: rotation,
                to: newValue.squareAzimuth.orientation,
                t: 1.0,
                along: .longest
            )
        }
        .ornament(
            visibility: .visible,
            attachmentAnchor: .scene(.bottomFront),
            contentAlignment: .center
        ) {
            HStack {
                Button(action: { scale = max(0.5, scale - 0.1) }) {
                    Image(systemName: "minus.magnifyingglass")
                }
                Button(action: { scale = min(2.0, scale + 0.1) }) {
                    Image(systemName: "plus.magnifyingglass")
                }
            }
            .padding()
            .glassBackgroundEffect()
        }
        .volumeBaseplateVisibility(.hidden)
    }
}
```

### 10.3 Window Management Controller

```swift
struct WindowController: View {
    @Environment(\.openWindow) private var openWindow
    @Environment(\.dismissWindow) private var dismissWindow
    @Environment(\.openImmersiveSpace) private var openImmersiveSpace
    @Environment(\.dismissImmersiveSpace) private var dismissImmersiveSpace

    @State private var isImmersiveSpaceOpen = false

    var body: some View {
        VStack(spacing: 20) {
            // Window controls
            Button("Open Detail") {
                openWindow(id: "detail", value: "item-123")
            }

            Button("Close Detail") {
                dismissWindow(id: "detail")
            }

            Button("Open Volume") {
                openWindow(id: "preview-volume")
            }

            // Immersive space toggle
            Button(isImmersiveSpaceOpen ? "Exit Immersive" : "Enter Immersive") {
                Task {
                    if isImmersiveSpaceOpen {
                        await dismissImmersiveSpace()
                        isImmersiveSpaceOpen = false
                    } else {
                        let result = await openImmersiveSpace(id: "immersive")
                        if case .opened = result {
                            isImmersiveSpaceOpen = true
                        }
                    }
                }
            }
        }
        .padding()
        .toolbar {
            ToolbarItem(placement: .bottomOrnament) {
                Label("Spatial App", systemImage: "visionpro")
            }
        }
    }
}
```

---

## 11. Additional visionOS 2.0+ APIs

### 11.1 Immersion Amount Detection

**Availability:** visionOS 2.0+

```swift
ImmersiveSpace(id: "adjustable") {
    ImmersiveView()
        .onImmersionChange { context in
            let currentAmount = context.amount
            adjustContentForImmersion(currentAmount)
        }
}
.immersionStyle(
    selection: .constant(.progressive),
    in: .progressive(0.2...1.0, initialAmount: 0.5)
)
```

### 11.2 ManipulationComponent

**Availability:** visionOS 26+

```swift
RealityView { content in
    let object = try? await ModelEntity(named: "Figurine")
    if let object {
        let mc = ManipulationComponent()
        object.components.set(mc)
        content.add(object)
    }
}
```

### 11.3 Spatial Tracking Session

**Availability:** visionOS 2.0+

```swift
@State var spatialTrackingSession = SpatialTrackingSession()

func runSpatialTracking() async {
    let configuration = SpatialTrackingSession.Configuration(
        tracking: [.plane]
    )
    let _ = await spatialTrackingSession.run(configuration)
}

// Use with plane anchors
let floorAnchor = AnchorEntity(
    .plane(.horizontal, classification: .floor,
           minimumBounds: SIMD2<Float>(0.01, 0.01))
)
```

---

## 12. Observable Entities (visionOS 26+)

### 12.1 Observable Components

Access entity components reactively in SwiftUI via `entity.observable`:

```swift
// Define observable component
struct HikerProgressComponent: Component {
    var hikeProgress: Float = 0.0
}

// Access via observable -- triggers SwiftUI updates
var hikerProgressComponent: HikerProgressComponent {
    get {
        guard let component = hikerEntity.observable.components[HikerProgressComponent.self]
        else { fatalError("Missing component") }
        return component
    }
    set {
        hikerEntity.observable.components[HikerProgressComponent.self] = newValue
    }
}
```

### 12.2 Observable Rules

- **OK to modify in:** custom Systems, gesture closures, `make:` closure
- **AVOID modifying in:** view bodies or `update:` closure
- Modifying any property in an observable component triggers the entire component update
- **Never observe and modify the same variable in the same view** (causes infinite loops)

### 12.3 RealityView Update from Observable

```swift
RealityView { content in
    // make: setup
} update: { content in
    // Reacts to observable component changes
    setSunlight(
        for: calculateTimeOfDay(from: appModel.hikerProgressComponent.hikeProgress),
        shouldAnimateChange: appModel.shouldAnimateSunlightChange
    )
}
```

---

## 14. Spatial Layouts (visionOS 26+)

### 14.1 Depth Alignment

```swift
VStackLayout(spacing: 0).depthAlignment(.center) {
    // Content positioned at depth center
}

VStackLayout(spacing: 20).depthAlignment(.front) {
    // Content pushed to front of volume
}
```

### 14.2 3D Layout Rotation

```swift
// Rotate layout contents in 3D
.rotation3DLayout(Rotation3D(angle: .degrees(90), axis: .x))

// Counter-rotate child content to maintain upright
.rotation3DLayout(Rotation3D(angle: .degrees(-90), axis: .x))
```

### 14.3 3D Geometry Tracking

```swift
.onGeometryChange3D(for: Rect3D.self) { proxy in
    proxy.frame(in: .global)
} action: { newValue in
    // Track 3D position for opacity, layout decisions, etc.
    let zPosition = backOfVolume.z - newValue.origin.z
}
```

### 14.4 Custom Layout Protocol for Spatial

Use Swift's `Layout` protocol to create custom spatial arrangements (e.g., RadialLayout for carousel):

```swift
struct RadialLayout: Layout {
    var angleOffset: Angle

    func sizeThatFits(proposal: ProposedViewSize, subviews: Subviews, cache: inout ()) -> CGSize {
        // Calculate size
    }

    func placeSubviews(in bounds: CGRect, proposal: ProposedViewSize, subviews: Subviews, cache: inout ()) {
        // Place subviews in circular pattern
    }
}
```

---

## 15. Framework Availability on visionOS

### Supported Frameworks

| Framework | Status on visionOS | Notes |
|-----------|-------------------|-------|
| **SwiftUI** | Full support | Primary UI framework. Foundation for all visionOS apps. |
| **UIKit** | Full support | Works seamlessly with SwiftUI. Storyboards/XIBs are **deprecated** on visionOS. |
| **RealityKit** | Full support | Primary 3D rendering engine. Deeply integrated with SwiftUI via `RealityView`. |
| **ARKit** | Full support | Spatial understanding, hand tracking, plane detection, scene reconstruction. Full APIs require Full Space. |
| **MapKit** | Full support | Maps render in 2D windows. `Map` SwiftUI view works as on iOS. |
| **Metal** | Available | Used by CompositorServices for fully custom rendering. Not for direct window rendering. |
| **Core Animation** | Available | Underlies UIKit/SwiftUI rendering. No direct layer manipulation for 3D. |
| **AVKit / AVFoundation** | Full support | Spatial video, spatial audio, immersive video playback. |
| **SceneKit** | Available (limited) | Renders 3D content in a 2D `SCNView`. **Not recommended** — use RealityKit instead. Deprecated at WWDC25. |
| **SpriteKit** | **Not available** | Cannot be used in native visionOS apps. Not supported on the platform. |
| **Storyboards / XIBs** | **Deprecated** | `UIStoryboard` and `UIStoryboardSegue` are deprecated. Migrate to SwiftUI. |

### Framework Roles in Spatial Apps

```
┌──────────────────────────────────────────────────────┐
│                     visionOS App                      │
│                                                       │
│  ┌─────────┐  ┌────────────┐  ┌──────────────────┐  │
│  │ SwiftUI │←→│ RealityKit │←→│      ARKit       │  │
│  │  (UI)   │  │   (3D)     │  │ (world sensing)  │  │
│  └─────────┘  └────────────┘  └──────────────────┘  │
│       ↑              ↑               ↑               │
│  Windows/Volumes  RealityView   ImmersiveSpace       │
│  Ornaments        Entities      Hand/World Tracking  │
│  Attachments      Materials     Plane Detection      │
│                   Physics       Scene Reconstruction  │
└──────────────────────────────────────────────────────┘
```

- **SwiftUI** provides windows, volumes, immersive spaces, and all 2D/3D UI layout
- **RealityKit** renders 3D entities, materials, physics, animation via `RealityView`
- **ARKit** provides real-world understanding (requires Full Space for full APIs)
- **UIKit** bridges existing iOS views via `UIViewRepresentable` / `UIViewControllerRepresentable`
- **Metal** is used via `CompositorServices` for fully custom per-frame rendering (games, custom renderers)

---

## 16. Coordinate Conversion Between Frameworks

### Coordinate System Differences

| Space | Origin | Y-axis | Units | Z-axis |
|-------|--------|--------|-------|--------|
| **SwiftUI** | Top-left of view | Down | Points | Into screen |
| **RealityKit** | Center of RealityView | Up | Meters | Toward viewer |
| **ARKit** | User's feet (immersive) | Up | Meters | Toward viewer |

RealityKit and ARKit share the same coordinate conventions. SwiftUI's convention is different (y-axis inverted, units in points not meters).

### RealityViewContent Conversion Helpers

`RealityViewContent` provides methods to convert between SwiftUI and RealityKit coordinate spaces:

```swift
RealityView { content in
    // ...
} update: { content in
    // Convert a SwiftUI global-space bounding box to RealityKit scene space
    let sceneBounds = content.convert(
        proxy.frame(in: .global),
        from: .global,
        to: .scene
    )
    // sceneBounds.min.x, .min.y, .min.z — in meters
    // sceneBounds.max.x, .max.y, .max.z — in meters
}
```

### Gesture Coordinate Conversion

When using `targetedToEntity` gestures, the gesture value provides conversion helpers:

```swift
RealityView { content in
    // ...
}
.gesture(
    DragGesture()
        .targetedToEntity(myEntity)
        .onChanged { value in
            // value.location3D is in SwiftUI local space (points)
            // Convert to RealityKit scene space (meters)
            let scenePos = value.convert(
                value.location3D,
                from: .local,
                to: .scene
            )
            myEntity.position = scenePos
        }
)
```

### ImmersiveSpace Coordinate Space

The immersive space coordinate space has its origin at the floor beneath the user when the immersive space opens:

```swift
// Named coordinate space for immersive space
GeometryReader3D { proxy in
    let frame = proxy.frame(in: .immersiveSpace)
    // frame is a Rect3D with min/max in the immersive space
}
```

### Converting Entity Transforms Between Spaces

```swift
RealityView { content in
    // ...
} update: { content in
    // Get entity's transform in scene space
    let sceneTransform = entity.transform(relativeTo: nil)

    // Convert entity position from RealityKit scene to SwiftUI immersive space
    let swiftUIPosition = content.convert(
        entity.position(relativeTo: nil),
        from: .scene,
        to: .immersiveSpace
    )
}
```

### Available Coordinate Spaces

| Space | Description |
|-------|-------------|
| `.local` | SwiftUI local coordinate space of the RealityView |
| `.global` | SwiftUI global coordinate space |
| `.scene` | RealityKit scene coordinate space (meters, y-up) |
| `.immersiveSpace` | Immersive space coordinate space (origin at user's feet) |

### Unified Coordinate Conversion (visionOS 26+)

visionOS 26 introduces a Unified Coordinate Conversion API that simplifies moving views and entities between scenes, including between SwiftUI views, RealityKit entities, and ARKit accessory anchors.

> **Cross-reference:** See [visionos-gestures-input-ref](../visionos-gestures-input-ref/examples.md) for gesture coordinate conversion patterns. See [visionos-arkit-ref](../visionos-arkit-ref/examples.md) for ARKit world coordinate system.

---

## 17. SwiftUI Spatial Layout (visionOS 26) -- WWDC25-273

Source: [Meet SwiftUI Spatial Layout](https://developer.apple.com/videos/play/wwdc2025/273/)

### 17.1 3D View Depth Categories

| Category | Examples | Depth Behavior |
|---|---|---|
| **Fixed depth** | `Model3D`, `Image` (3D assets) | Intrinsic 3D depth |
| **Zero depth** | `Text`, `Color`, `Image` (2D) | No depth (behaves as on iOS) |
| **Flexible depth** | `RealityView`, `GeometryReader3D`, `Model3D.resizable()` | Adapts to proposed depth |

**Windows** propose a fixed depth to content (content may be clipped beyond it). **Volumes** propose a resizable depth.

### 17.2 Resizable 3D Models

```swift
struct ResizableRobotView: View {
    let asset: Model3DAsset

    var body: some View {
        Model3D(asset: asset) { resolved in
            resolved
                .resizable()
        }
        .scaledToFit3D()
    }
}
```

### 17.3 Depth Alignment

Standard depth alignment guides: `.front`, `.back` (default), `.center`.

```swift
struct RobotProfile: View {
    let robot: Robot

    var body: some View {
        VStackLayout().depthAlignment(.front) {
            ResizableRobotView(asset: robot.model3DAsset)
            RobotNameCard(robot: robot)
        }
        .frame(width: 300)
    }
}
```

### 17.4 Custom Depth Alignment

```swift
struct DepthPodiumAlignment: DepthAlignmentID {
    static func defaultValue(in context: ViewDimensions3D) -> CGFloat {
        context[.front]
    }
}

extension DepthAlignment {
    static let depthPodium = DepthAlignment(DepthPodiumAlignment.self)
}

// Usage with custom alignment guide
struct FavoritesRow: View {
    let robots: [Robot]

    var body: some View {
        HStackLayout().depthAlignment(.depthPodium) {
            RobotProfile(robot: robots[2])
            RobotProfile(robot: robots[0])
                .alignmentGuide(.depthPodium) {
                    $0[DepthAlignment.back]
                }
            RobotProfile(robot: robots[1])
                .alignmentGuide(.depthPodium) {
                    $0[DepthAlignment.center]
                }
        }
    }
}
```

### 17.5 rotation3DLayout vs rotation3DEffect

`rotation3DLayout()` **modifies the view's frame in the layout system** (axis-aligned bounding box tightly fits rotated geometry). `rotation3DEffect()` is visual-only with no layout impact.

```swift
HStackLayout().depthAlignment(.front) {
    RocketDetailsCard()
    Model3D(named: "ToyRocket")
        .rotation3DLayout(.degrees(45), axis: .z)
}
```

### 17.6 Carousel Pattern (Radial Layout Rotated into Horizontal Plane)

```swift
struct RobotCarousel: View {
    let robots: [Robot]

    var body: some View {
        VStack {
            Spacer()
            MyRadialLayout {
                ForEach(robots) { robot in
                    ResizableRobotView(asset: robot.model3DAsset)
                        .rotation3DLayout(.degrees(-90), axis: .x)
                }
            }
            .rotation3DLayout(.degrees(90), axis: .x)
        }
    }
}
```

### 17.7 SpatialContainer

Place multiple views in the **same 3D space** (no stacking along any axis):

```swift
SpatialContainer(alignment: .topTrailingBack) {
    LargeBox()
    MediumBox()
    SmallBox()
}
```

### 17.8 spatialOverlay

Overlay a single view on another in the same 3D space:

```swift
LargeBox()
    .spatialOverlay(alignment: .bottomLeadingFront) {
        SmallBox()
    }
```

#### Selection Ring Pattern

```swift
struct RobotCarouselItem: View {
    let robot: Robot
    let isSelected: Bool

    var body: some View {
        ResizableRobotView(asset: robot.model3DAsset)
            .spatialOverlay(alignment: .bottom) {
                if isSelected {
                    ResizableSelectionRingModel()
                }
            }
    }
}
```

### 17.9 debugBorder3D (Composing 2D + 3D APIs)

```swift
extension View {
    func debugBorder3D(_ color: Color) -> some View {
        spatialOverlay {
            ZStack {
                Color.clear.border(color, width: 4)
                ZStack {
                    Color.clear.border(color, width: 4)
                    Spacer()
                    Color.clear.border(color, width: 4)
                }
                .rotation3DLayout(.degrees(90), axis: .y)
                Color.clear.border(color, width: 4)
            }
        }
    }
}
```

---

## 18. SwiftUI + RealityKit Integration (visionOS 26) -- WWDC25-274

Source: [Better together: SwiftUI and RealityKit](https://developer.apple.com/videos/play/wwdc2025/274/)

### 18.1 Model3DAsset with Animation Controls

`Model3DAsset` loads 3D models with bundled animations. `AnimationPlaybackController` is now Observable.

```swift
struct RobotView: View {
    @State private var asset: Model3DAsset?
    var body: some View {
        if asset == nil {
            ProgressView().task { asset = try? await Model3DAsset(named: "sparky") }
        } else if let asset {
            VStack {
                Model3D(asset: asset)
                if let animationController = asset.animationPlaybackController {
                    RobotAnimationControls(playbackController: animationController)
                }
            }
        }
    }
}

struct RobotAnimationControls: View {
    @Bindable var controller: AnimationPlaybackController

    var body: some View {
        HStack {
            Button(controller.isPlaying ? "Pause" : "Play") {
                if controller.isPlaying { controller.pause() }
                else { controller.resume() }
            }
            Slider(value: $controller.time, in: 0...controller.duration)
                .id(controller)
        }
    }
}
```

### 18.2 ConfigurationCatalog

`Entity.ConfigurationCatalog` stores alternative representations (mesh geometries, component values, material properties). Switch at runtime.

```swift
struct ConfigCatalogExample: View {
    @State private var configCatalog: Entity.ConfigurationCatalog?
    @State private var configurations = [String: String]()

    var body: some View {
        if let configCatalog {
            Model3D(from: configCatalog, configurations: configurations)
        } else {
            ProgressView().task { await loadConfigurationCatalog() }
        }
    }
}
```

### 18.3 RealityView Layout Behavior

```swift
// .flexible -- takes all available space, origin centered (default)
// .centered -- origin moves so contents are centered in view
// .fixedSize -- tightly wraps contents' bounds (like Model3D)
RealityView { content in
    if let sparky = try? await Entity(contentsOf: url) {
        content.add(sparky)
    }
}
.realityViewLayoutBehavior(.fixedSize)
```

| Mode | Origin | Best For |
|---|---|---|
| `.flexible` | Centered, fills space | Default, games |
| `.centered` | Moves to center contents | Displaying loaded content |
| `.fixedSize` | Tightly wraps bounds | Drop-in replacement for Model3D |

### 18.4 ViewAttachmentComponent (Inline)

Create SwiftUI attachments from anywhere in the app -- no upfront declaration needed.

```swift
RealityView { content in
    let bolts = await loadAndSetupBolts()
    let attachment = ViewAttachmentComponent(rootView: NameSign("Bolts"))
    let nameSign = Entity(components: attachment)
    place(nameSign, above: bolts)
    content.add(bolts)
    content.add(nameSign)
}
.realityViewLayoutBehavior(.centered)
```

### 18.5 Observable Entities

Entities are now observable. Access via `entity.observable`. Observable properties: position, scale, rotation, children collection, components.

```swift
struct MinimapView: View {
    var entity: Entity
    var body: some View {
        MiniMap(position: entity.observable.position)
    }
}
```

**Avoiding infinite loops -- key rules:**

| Location | Safe to modify observed entities? |
|---|---|
| `update` closure | NO (creates infinite loop) |
| `make` closure | YES (runs once) |
| Custom Systems | YES (outside view body scope) |
| Gesture closures | YES (outside view body scope) |

### 18.6 SwiftUI-Driven Animation for RealityKit

```swift
// Within RealityView -- uses animation from SwiftUI transaction
RealityView { content in
    // ...
    content.animate {
        entity.position = newPosition
    }
}

// Anywhere -- explicit animation
Entity.animate(animation: .bouncy) {
    sparky.position = newPosition
}
```

**Supported components:** `Transform` (position, rotation, scale), `Audio`, `Model` (color), `Light` (color).

#### Custom Release Behavior with Manipulation + Animation

```swift
// 1. Disable default release: releaseBehavior: .stay
// 2. Subscribe to ManipulationEvents.WillRelease
// 3. Snap back with animation:
Entity.animate(.bouncy) {
    sparky.transform = .identity
}
```

### 18.7 Unified CoordinateSpace3D

New protocol `CoordinateSpace3D` (Spatial framework). Conforming types: `Entity`, `Scene`, `GeometryProxy3D`.

Several gesture types can provide values relative to any `CoordinateSpace3D`, enabling seamless conversion between SwiftUI views and RealityKit entities.

### 18.8 When to Use Model3D vs RealityView

| Criteria | Model3D | RealityView |
|---|---|---|
| Self-contained assets | Best choice | Overkill |
| Fine-grained control | Limited | Full control |
| Components/Systems | No | Yes |
| Games | No | Yes |
| Layout participation | Native | Via `.realityViewLayoutBehavior` |

---

## 19. Look to Scroll (visionOS 26) -- WWDC25-317

Source: [What's new in visionOS 26](https://developer.apple.com/videos/play/wwdc2025/317/)

### 19.1 SwiftUI -- Enable Look to Scroll

Hands-free navigation using eye gaze. Users look at the edge of a scrollable area to scroll.

```swift
var body: some View {
    ScrollView {
        HikeDetails()
    }
    .scrollInputBehavior(.enabled, for: .look)
}
```

### 19.2 UIKit -- Look to Scroll Axes

```swift
let scrollView: UIScrollView = {
    let scroll = UIScrollView()
    scroll.lookToScrollAxes = .vertical
    return scroll
}()
```

**Built-in support:** Safari, TV, Music, App Store, Notes, Mail, Quick Look all support look to scroll automatically.

---
