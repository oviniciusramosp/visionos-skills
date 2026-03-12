# Examples & Patterns

## 1. ImmersiveSpace Scene Type

### Declaration

`ImmersiveSpace` is a SwiftUI scene type that presents content in an unbounded 3D space. Only ONE immersive space can be open at a time across the entire app.

```swift
@main
struct MyApp: App {
    var body: some Scene {
        // Window group (standard windowed content)
        WindowGroup {
            ContentView()
        }

        // Immersive space scene
        ImmersiveSpace(id: "solarSystem") {
            SolarSystemView()
        }
        .immersionStyle(selection: .constant(.mixed), in: .mixed)
    }
}
```

### Initializers

```swift
// Basic initializer with string ID
ImmersiveSpace(id: "mySpace") {
    MyRealityView()
}

// With a value type for data passing
ImmersiveSpace(for: SpaceConfiguration.self) { config in
    ImmersiveContentView(config: config.wrappedValue)
}

// With both id and value
ImmersiveSpace(id: "configurable", for: SpaceConfiguration.self) { config in
    ImmersiveContentView(config: config.wrappedValue)
}
```

### Single Space Constraint

Only one `ImmersiveSpace` can be open at any time. Attempting to open a second immersive space while one is already open will fail. You must dismiss the current space before opening another.

```swift
// Correct pattern: dismiss first, then open
await dismissImmersiveSpace()
let result = await openImmersiveSpace(id: "newSpace")
```

### Scene Modifiers

```swift
ImmersiveSpace(id: "mySpace") {
    MyRealityView()
}
.immersionStyle(selection: $style, in: .mixed, .full, .progressive)
.upperLimbVisibility(.visible)
.preferredSurroundingsEffect(.systemDark)
```

---

## 2. Opening and Dismissing Immersive Spaces

### openImmersiveSpace

Available as an `@Environment` action. Returns `ImmersiveSpaceOpenResult` asynchronously.

```swift
struct ContentView: View {
    @Environment(\.openImmersiveSpace) private var openImmersiveSpace
    @Environment(\.dismissImmersiveSpace) private var dismissImmersiveSpace

    var body: some View {
        Button("Enter Space") {
            Task {
                let result = await openImmersiveSpace(id: "mySpace")
                switch result {
                case .opened:
                    // Space opened successfully
                    isImmersive = true
                case .userCancelled:
                    // User declined the system permission dialog
                    break
                case .error(let error):
                    // Failed to open
                    print("Error opening immersive space: \(error)")
                @unknown default:
                    break
                }
            }
        }
    }
}
```

### ImmersiveSpaceOpenResult

| Case | Description |
|------|-------------|
| `.opened` | The immersive space opened successfully |
| `.userCancelled` | The user dismissed the system permission prompt |
| `.error(Error)` | An error occurred (e.g., another space is already open) |

### dismissImmersiveSpace

```swift
@Environment(\.dismissImmersiveSpace) private var dismissImmersiveSpace

Button("Exit") {
    Task {
        await dismissImmersiveSpace()
    }
}
```

### Opening with a Value

```swift
// Define a Codable + Hashable type
struct SpaceConfig: Codable, Hashable {
    var planetName: String
    var showOrbits: Bool
}

// Open with value
let result = await openImmersiveSpace(id: "configurable", value: SpaceConfig(
    planetName: "Mars",
    showOrbits: true
))
```

---

## 3. Immersion Styles

### .mixed

Content overlays the real world. Passthrough remains fully visible. Users see both virtual content and their physical surroundings.

```swift
ImmersiveSpace(id: "mixedSpace") {
    MixedRealityView()
}
.immersionStyle(selection: .constant(.mixed), in: .mixed)
```

### .full

Complete immersion. Passthrough is hidden entirely. The user sees only virtual content. The Digital Crown allows the user to adjust immersion level.

```swift
ImmersiveSpace(id: "fullSpace") {
    FullImmersionView()
}
.immersionStyle(selection: .constant(.full), in: .full)
```

### .progressive

Partial immersion with a configurable range. A portal-like opening shows virtual content while the periphery retains passthrough. Users can adjust the level of immersion with the Digital Crown.

```swift
// Progressive with default range (0.0 ... 1.0)
ImmersiveSpace(id: "progressiveSpace") {
    ProgressiveView()
}
.immersionStyle(selection: .constant(.progressive), in: .progressive)
```

**Custom range and initial amount:**

```swift
// Custom progressive range
@State private var style: ImmersionStyle = .progressive(
    0.2...0.8,
    initialAmount: 0.4
)

var body: some Scene {
    ImmersiveSpace(id: "customProgressive") {
        ProgressiveView()
    }
    .immersionStyle(selection: $style, in: .progressive)
}
```

Parameters:
- `range`: `ClosedRange<Double>` -- the min/max immersion amount (0.0 = no immersion, 1.0 = full immersion)
- `initialAmount`: `Double` -- the starting immersion level within the range

### Runtime Style Switching

Allow switching between styles at runtime by listing all allowed styles and using a binding:

```swift
@State private var selectedStyle: ImmersionStyle = .mixed

var body: some Scene {
    ImmersiveSpace(id: "switchable") {
        AdaptiveView()
    }
    .immersionStyle(selection: $selectedStyle, in: .mixed, .full, .progressive)
}
```

Switch at runtime by changing the state:

```swift
// From a view or model
func enterFullImmersion() {
    selectedStyle = .full
}

func returnToMixed() {
    selectedStyle = .mixed
}
```

### .immersiveEnvironmentBehavior(.coexist) (visionOS 26)

In visionOS 26, system environments (e.g., Mount Hood, Moon) can coexist with your immersive content. By default, opening an immersive space dismisses the system environment. Use `.coexist` to keep the system environment visible alongside your content.

```swift
ImmersiveSpace(id: "coexistSpace") {
    MyContentView()
}
.immersionStyle(selection: .constant(.mixed), in: .mixed)
.immersiveEnvironmentBehavior(.coexist) // visionOS 26+
```

---

## 4. Custom Skyboxes

### Inverted Sphere Technique

Create a large sphere mesh, apply a texture, and invert it so the texture renders on the inside surface. This produces a surrounding environment visible from inside.

```swift
import RealityKit
import SwiftUI

struct SkyboxView: View {
    var body: some View {
        RealityView { content in
            // Create a large sphere
            let skyboxMesh = MeshResource.generateSphere(radius: 1000)

            // Load the skybox texture
            guard let texture = try? await TextureResource(named: "skybox_texture") else {
                return
            }

            // Create unlit material with the texture
            var material = UnlitMaterial()
            material.color = .init(texture: .init(texture))

            // Create the entity
            let skyboxEntity = ModelEntity(mesh: skyboxMesh, materials: [material])

            // Invert the sphere by scaling negatively on one axis
            skyboxEntity.scale = .init(x: -1, y: 1, z: 1)

            // Position at the origin
            skyboxEntity.position = .zero

            content.add(skyboxEntity)
        }
    }
}
```

### Alternative: faceCulling

Instead of negative scale, you can disable front-face culling so the inside of the sphere is rendered:

```swift
var material = UnlitMaterial()
material.color = .init(texture: .init(texture))
material.faceCulling = .front  // Render inside faces

let skyboxEntity = ModelEntity(
    mesh: MeshResource.generateSphere(radius: 1000),
    materials: [material]
)
```

### HDR Skybox with Environment Lighting

For realistic lighting that matches the skybox:

```swift
func createSkyboxWithLighting() async throws -> Entity {
    let root = Entity()

    // Skybox sphere
    let skyboxMesh = MeshResource.generateSphere(radius: 1000)
    guard let texture = try? await TextureResource(named: "studio_hdr") else {
        return root
    }

    var material = UnlitMaterial()
    material.color = .init(texture: .init(texture))

    let skybox = ModelEntity(mesh: skyboxMesh, materials: [material])
    skybox.scale = .init(x: -1, y: 1, z: 1)
    root.addChild(skybox)

    // Environment lighting from the same HDR
    let envResource = try await EnvironmentResource(named: "studio_hdr")
    let lightEntity = Entity()
    lightEntity.components.set(ImageBasedLightComponent(source: .single(envResource)))
    lightEntity.components.set(ImageBasedLightReceiverComponent(imageBasedLight: lightEntity))
    root.addChild(lightEntity)

    return root
}
```

---

## 5. Environment Lighting

### ImageBasedLightComponent

Applies image-based lighting (IBL) from an HDR environment map. Entities with this component emit light onto receivers.

```swift
import RealityKit

// Create the light source entity
let lightSource = Entity()

// Load environment resource
let envResource = try await EnvironmentResource(named: "warehouse_hdr")

// Set as IBL source
lightSource.components.set(
    ImageBasedLightComponent(source: .single(envResource))
)
```

### ImageBasedLightReceiverComponent

Marks an entity to receive IBL from a specific light source entity.

```swift
// Make an entity receive IBL from lightSource
myModelEntity.components.set(
    ImageBasedLightReceiverComponent(imageBasedLight: lightSource)
)
```

### EnvironmentResource

Loaded from `.exr` or `.hdr` files in the asset catalog.

```swift
// From asset catalog
let resource = try await EnvironmentResource(named: "sunset_hdr")

// From URL
let resource = try await EnvironmentResource(from: url)
```

### Complete IBL Setup Example

```swift
struct ImmersiveLightingView: View {
    var body: some View {
        RealityView { content in
            // Create light source
            let lightEntity = Entity()
            let envResource = try await EnvironmentResource(named: "studio_hdr")
            lightEntity.components.set(
                ImageBasedLightComponent(source: .single(envResource))
            )
            content.add(lightEntity)

            // Load a 3D model
            let robot = try await ModelEntity(named: "Robot")

            // Make it receive the IBL
            robot.components.set(
                ImageBasedLightReceiverComponent(imageBasedLight: lightEntity)
            )

            content.add(robot)
        }
    }
}
```

### Intensity and Rotation

```swift
var iblComponent = ImageBasedLightComponent(source: .single(envResource))
iblComponent.intensityExponent = 2.0 // Brighter lighting

lightEntity.components.set(iblComponent)

// Rotate the lighting environment
lightEntity.orientation = simd_quatf(angle: .pi / 4, axis: [0, 1, 0])
```

---

## 9. Occlusion

### OcclusionMaterial

A material that makes an entity invisible but still writes to the depth buffer, occluding (hiding) content behind it. Used to make virtual objects appear to go behind real-world surfaces.

```swift
// Create an invisible occluder plane
let occluderMesh = MeshResource.generatePlane(width: 2, depth: 2)
let occluderEntity = ModelEntity(
    mesh: occluderMesh,
    materials: [OcclusionMaterial()]
)
occluderEntity.position = [0, 0, -1]
```

### SceneReconstructionProvider as Occluder

Use ARKit scene reconstruction to create occlusion geometry that matches real-world surfaces. This makes virtual objects appear to go behind walls, furniture, etc.

```swift
import ARKit
import RealityKit
import SwiftUI

struct OcclusionImmersiveView: View {
    let session = ARKitSession()
    let sceneReconstruction = SceneReconstructionProvider()

    var body: some View {
        RealityView { content in
            // Create a root entity for occlusion meshes
            let occlusionRoot = Entity()
            content.add(occlusionRoot)

            // Start ARKit session with scene reconstruction
            Task {
                do {
                    try await session.run([sceneReconstruction])
                } catch {
                    print("Failed to start ARKit session: \(error)")
                    return
                }

                // Process mesh updates
                for await update in sceneReconstruction.anchorUpdates {
                    let anchor = update.anchor

                    switch update.event {
                    case .added:
                        // Generate mesh from anchor geometry
                        let meshResource = try await MeshResource(from: anchor)
                        let occluderEntity = ModelEntity(
                            mesh: meshResource,
                            materials: [OcclusionMaterial()]
                        )
                        occluderEntity.name = anchor.id.uuidString
                        occluderEntity.transform = Transform(matrix: anchor.originFromAnchorTransform)
                        occlusionRoot.addChild(occluderEntity)

                    case .updated:
                        // Update existing mesh
                        if let existing = occlusionRoot.findEntity(named: anchor.id.uuidString) as? ModelEntity {
                            let meshResource = try await MeshResource(from: anchor)
                            existing.model?.mesh = meshResource
                            existing.transform = Transform(matrix: anchor.originFromAnchorTransform)
                        }

                    case .removed:
                        // Remove the mesh
                        if let existing = occlusionRoot.findEntity(named: anchor.id.uuidString) {
                            existing.removeFromParent()
                        }
                    }
                }
            }
        }
    }
}
```

### Required Capability

Scene reconstruction requires the `WorldSensingProvider` authorization. Add to `Info.plist`:

```xml
<key>NSWorldSensingUsageDescription</key>
<string>This app uses scene reconstruction for realistic occlusion.</string>
```

### EnvironmentBlendingComponent (visionOS 26)

New in visionOS 26. Provides automatic blending between virtual content and the real environment without manual scene reconstruction setup.

```swift
// visionOS 26+
let entity = ModelEntity(mesh: .generateBox(size: 0.5), materials: [SimpleMaterial()])
entity.components.set(EnvironmentBlendingComponent())
```

`EnvironmentBlendingComponent` automatically handles occlusion and blending with the physical environment, simplifying what previously required a full `SceneReconstructionProvider` setup for basic use cases.

### PlaneDetectionProvider as Occluder (Lightweight Alternative)

Plane detection is lighter than scene reconstruction. Use it when you only need occlusion from flat surfaces (walls, floors, tables).

```swift
import ARKit
import RealityKit

func setupPlaneOcclusion(session: ARKitSession, root: Entity) async {
    let planeDetection = PlaneDetectionProvider(alignments: [.horizontal, .vertical])
    guard PlaneDetectionProvider.isSupported else { return }

    try? await session.run([planeDetection])

    var planeEntities: [UUID: Entity] = [:]

    for await update in planeDetection.anchorUpdates {
        switch update.event {
        case .added, .updated:
            let anchor = update.anchor
            let extent = anchor.geometry.extent

            // Generate a plane matching the detected surface
            let mesh = MeshResource.generatePlane(width: extent.width, height: extent.height)
            let entity: ModelEntity

            if let existing = planeEntities[anchor.id] as? ModelEntity {
                entity = existing
                entity.model?.mesh = mesh
            } else {
                entity = ModelEntity(mesh: mesh, materials: [OcclusionMaterial()])
                planeEntities[anchor.id] = entity
                root.addChild(entity)
            }

            // Compound transform: anchor world position × extent offset within anchor
            entity.transform = Transform(matrix: matrix_multiply(
                anchor.originFromAnchorTransform,
                extent.anchorFromExtentTransform
            ))

            // Add static collision + physics for invisible walls/floors
            entity.generateCollisionShapes(recursive: true, static: true)
            entity.components.set(PhysicsBodyComponent(
                massProperties: .default,
                material: .generate(friction: 0.5, restitution: 0.3),
                mode: .static
            ))

        case .removed:
            planeEntities[update.anchor.id]?.removeFromParent()
            planeEntities.removeValue(forKey: update.anchor.id)
        }
    }
}
```

### Occlusion Strategy: Plane Detection vs Scene Reconstruction

| | Plane Detection | Scene Reconstruction |
|--|----------------|---------------------|
| **Fidelity** | Low — flat rectangles only | High — detailed 3D mesh of surroundings |
| **Performance** | Lightweight | Heavier CPU/GPU usage |
| **Use case** | Simple wall/floor occlusion, physics boundaries | Realistic occlusion behind furniture, irregular shapes |
| **Classification** | Per-plane (`.wall`, `.floor`, `.table`, etc.) | Per-face on mesh |
| **Combined** | Use planes for physics + reconstruction for occlusion | Best quality but most expensive |

**Best Practice:** For most apps, start with plane detection occlusion. Add scene reconstruction only if you need occlusion behind curved/irregular surfaces.

---

## 10. Portals

### PortalComponent

Marks an entity as a portal -- a window into another world. The portal entity defines the shape of the opening (typically a plane). Content inside the portal's target world is visible only through the portal opening.

```swift
import RealityKit

// Create portal surface (the "window")
let portalMesh = MeshResource.generatePlane(width: 1.5, height: 2.0)
let portalEntity = ModelEntity(mesh: portalMesh)
```

### WorldComponent

Marks an entity as a portal world -- a separate coordinate space whose contents are only visible through an associated portal.

```swift
// Create the world that will be visible through the portal
let worldEntity = Entity()
worldEntity.components.set(WorldComponent())

// Add content to the portal world
let sphere = ModelEntity(
    mesh: .generateSphere(radius: 0.3),
    materials: [SimpleMaterial(color: .blue, isMetallic: true)]
)
sphere.position = [0, 0, -1] // Behind the portal surface
worldEntity.addChild(sphere)
```

### Connecting Portal to World

```swift
// Link the portal to its world
portalEntity.components.set(PortalComponent(target: worldEntity))
```

### Complete Portal Example

```swift
struct PortalView: View {
    var body: some View {
        RealityView { content in
            // 1. Create the portal world
            let worldEntity = Entity()
            worldEntity.components.set(WorldComponent())

            // Add a skybox inside the portal world
            let skyboxMesh = MeshResource.generateSphere(radius: 100)
            guard let texture = try? await TextureResource(named: "alien_sky") else { return }
            var skyMaterial = UnlitMaterial()
            skyMaterial.color = .init(texture: .init(texture))
            let skybox = ModelEntity(mesh: skyboxMesh, materials: [skyMaterial])
            skybox.scale = .init(x: -1, y: 1, z: 1)
            worldEntity.addChild(skybox)

            // Add objects inside the portal world
            let alien = try? await ModelEntity(named: "AlienPlant")
            alien?.position = [0, -0.5, -2]
            if let alien { worldEntity.addChild(alien) }

            // 2. Create the portal surface
            let portalMesh = MeshResource.generatePlane(width: 1.5, height: 2.0, cornerRadius: 0.1)
            let portalEntity = ModelEntity(mesh: portalMesh)
            portalEntity.components.set(PortalComponent(target: worldEntity))
            portalEntity.position = [0, 1.5, -2] // Floating in front of user

            // 3. Add both to the scene
            content.add(worldEntity)
            content.add(portalEntity)
        }
    }
}
```

### Portal Lighting

Content inside a portal world does not receive lighting from outside the portal. Set up IBL inside the portal world:

```swift
let worldEntity = Entity()
worldEntity.components.set(WorldComponent())

// Add IBL inside the portal world
let lightEntity = Entity()
let envResource = try await EnvironmentResource(named: "portal_hdr")
lightEntity.components.set(ImageBasedLightComponent(source: .single(envResource)))
lightEntity.components.set(ImageBasedLightReceiverComponent(imageBasedLight: lightEntity))
worldEntity.addChild(lightEntity)
```

### PortalMaterial

Applied to the portal surface to create the see-through effect. In most cases, `PortalComponent` handles this automatically. `PortalMaterial` is used when you need manual control.

```swift
let portalEntity = ModelEntity(
    mesh: MeshResource.generatePlane(width: 1.0, height: 1.0),
    materials: [PortalMaterial()]
)
portalEntity.components.set(PortalComponent(target: worldEntity))
```

### Portal Entity Hierarchy

The required entity hierarchy for portals:

```
rootEntity (scene root — outside portal)
├── worldEntity (WorldComponent) ← portal world, only visible through portal
│   ├── skybox (inverted sphere with texture)
│   ├── IBL lighting entity (ImageBasedLightComponent)
│   └── scene content (models, particles, etc.)
└── portalEntity (PortalMaterial + PortalComponent → targets worldEntity)
```

Both `worldEntity` and `portalEntity` must be siblings (or at least both reachable from the scene root). The portal surface defines the "window" shape.

### Portal in a Window (Volumetric)

Portals work in both immersive spaces and regular windows/volumes:

```swift
struct PortalInWindowView: View {
    var body: some View {
        RealityView { content in
            let root = Entity()
            content.add(root)

            // 1. Portal world
            let portalWorld = Entity()
            portalWorld.components.set(WorldComponent())
            root.addChild(portalWorld)

            // Load scene content into the portal world
            if let scene = try? await Entity(
                named: "PortalScene",
                in: realityKitContentBundle
            ) {
                portalWorld.addChild(scene)
                scene.position.y = -1.4  // Offset to align with portal view
            }

            // 2. Portal surface
            let portalEntity = ModelEntity(
                mesh: .generatePlane(
                    width: 0.4, height: 0.2, cornerRadius: 0.03
                ),
                materials: [PortalMaterial()]
            )
            portalEntity.position.z = -0.175
            portalEntity.components.set(
                PortalComponent(target: portalWorld)
            )
            root.addChild(portalEntity)
        }
    }
}
```

### PortalCrossingComponent (visionOS 2+)

Enables the user to physically walk through a portal and enter the portal world. Available in visionOS 2 and later.

```swift
// Enable portal crossing on the portal entity
portalEntity.components.set(PortalCrossingComponent())

// ALSO apply to entities inside the portal world that should
// extend outside (e.g., a character reaching through)
insideEntity.components[PortalCrossingComponent.self] = .init()
```

### ClippingMode (visionOS 2+)

Controls how content is clipped at the portal boundary. Accepts **directional planes** to clip along specific axes.

```swift
var portalComponent = PortalComponent(target: worldEntity)

// Default: clip at portal surface
portalComponent.clippingMode = .plane(.positiveZ)

// No clipping — content bleeds through freely
portalComponent.clippingMode = .disabled

portalEntity.components.set(portalComponent)
```

| Mode | Description |
|------|-------------|
| `.plane(.positiveZ)` | Clip geometry facing +Z direction (default portal plane) |
| `.plane(.negativeZ)` | Clip geometry facing -Z direction |
| `.plane(.positiveX)` | Clip along +X axis |
| `.plane(.negativeX)` | Clip along -X axis |
| `.plane(.positiveY)` | Clip along +Y axis |
| `.plane(.negativeY)` | Clip along -Y axis |
| `.disabled` | No clipping; portal world content is visible beyond the portal boundary |

### CrossingMode (visionOS 2+)

Controls which geometry extends outside the portal when entities have `PortalCrossingComponent`. Also accepts directional planes.

```swift
var portalComp = PortalComponent(target: worldEntity)
portalComp.clippingMode = .plane(.positiveZ)
portalComp.crossingMode = .plane(.positiveZ)
portalEntity.components.set(portalComp)
```

**Priority rule:** `crossingMode` has **higher priority** than `clippingMode`. Entities with `PortalCrossingComponent` ignore clipping and retain geometry specified by the crossing plane.

### Combined Clipping + Crossing Example

```swift
// Portal that clips content at the +Z plane, but allows
// specific entities to extend outside the portal
var portalComp = PortalComponent(target: worldEntity)
portalComp.clippingMode = .plane(.positiveZ)
portalComp.crossingMode = .plane(.positiveZ)
portalEntity.components.set(portalComp)

// Entity inside portal world that can extend outside
let character = try await Entity(named: "Robot", in: realityKitContentBundle)
character.components[PortalCrossingComponent.self] = .init()
worldEntity.addChild(character)
// The robot's arm reaching through the portal is visible outside
```

### Portal Best Practices

- Position the portal world entity at the same location as the portal surface, or offset content within the world so it appears naturally "behind" the portal.
- Ensure the portal world has its own lighting (IBL) since the main scene lighting does not penetrate.
- Use `PortalCrossingComponent` only when the portal is large enough (roughly door-sized) for comfortable passage.
- Test portal crossing with device passthrough to ensure no disorientation.
- **Portals work in windows/volumes** — not just immersive spaces. Use a plane mesh sized to fit within the volume.
- **Entity hierarchy matters** — worldEntity and portalEntity must both be in the scene graph. The worldEntity content is invisible except through the portal.
- **Directional clipping** allows partial reveal effects (e.g., content visible only below a certain Y plane).

---

## 11. GroundingShadowComponent

Adds a soft shadow beneath an entity that grounds it visually against the real-world floor or surfaces. Essential for making virtual objects feel anchored in mixed reality.

### Usage

```swift
let model = try await ModelEntity(named: "Furniture")
model.components.set(GroundingShadowComponent(castsShadow: true))
```

### Requirements

- The entity must be positioned near a surface (floor, table) for the shadow to be visible.
- Works best in `.mixed` immersion where passthrough surfaces are visible.
- The shadow is automatically cast downward onto the nearest detected surface.
- Does not require `SceneReconstructionProvider` -- the system handles surface detection.

### Example with Placement

```swift
struct GroundedObjectView: View {
    var body: some View {
        RealityView { content in
            guard let model = try? await ModelEntity(named: "VirtualLamp") else { return }

            // Place on the floor
            model.position = [0, 0, -2]

            // Add grounding shadow for realism
            model.components.set(GroundingShadowComponent(castsShadow: true))

            content.add(model)
        }
    }
}
```

---

## 13. Scene Lifecycle

### scenePhase Handling

Monitor the immersive space lifecycle with `scenePhase`:

```swift
struct ImmersiveContentView: View {
    @Environment(\.scenePhase) private var scenePhase

    var body: some View {
        RealityView { content in
            // Setup
        }
        .onChange(of: scenePhase) { oldPhase, newPhase in
            switch newPhase {
            case .active:
                // Immersive space is in the foreground
                resumeExperience()
            case .inactive:
                // Immersive space is transitioning
                pauseExperience()
            case .background:
                // Immersive space is in the background
                suspendExperience()
            @unknown default:
                break
            }
        }
    }
}
```

### State Management

Track whether an immersive space is open using an observable model:

```swift
@Observable
class ImmersionManager {
    var isImmersive = false
    var currentStyle: ImmersionStyle = .mixed
    var spaceID: String?

    func didOpenSpace(id: String, style: ImmersionStyle) {
        isImmersive = true
        currentStyle = style
        spaceID = id
    }

    func didCloseSpace() {
        isImmersive = false
        spaceID = nil
    }
}
```

### ImmersionManager Pattern

Use a shared manager to coordinate immersive state across the app:

```swift
@main
struct MyApp: App {
    @State private var immersionManager = ImmersionManager()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(immersionManager)
        }

        ImmersiveSpace(id: "mainExperience") {
            ImmersiveExperienceView()
                .environment(immersionManager)
                .onAppear {
                    immersionManager.didOpenSpace(
                        id: "mainExperience",
                        style: immersionManager.currentStyle
                    )
                }
                .onDisappear {
                    immersionManager.didCloseSpace()
                }
        }
        .immersionStyle(
            selection: Binding(
                get: { immersionManager.currentStyle },
                set: { immersionManager.currentStyle = $0 }
            ),
            in: .mixed, .full, .progressive
        )
    }
}
```

### onDisappear Cleanup

Always clean up resources when the immersive space is dismissed:

```swift
struct ImmersiveExperienceView: View {
    @State private var arkitSession = ARKitSession()
    @State private var audioController: AudioPlaybackController?

    var body: some View {
        RealityView { content in
            // Setup ARKit, audio, etc.
        }
        .onDisappear {
            // Stop ARKit session
            arkitSession.stop()

            // Stop audio
            audioController?.stop()

            // Release any held resources
            cleanupResources()
        }
    }

    private func cleanupResources() {
        // Cancel ongoing tasks
        // Remove subscriptions
        // Release large textures/meshes from memory
    }
}
```

---

## 14. Complete App Architecture Example

```swift
import SwiftUI
import RealityKit
import ARKit

// MARK: - App Entry Point

@main
struct ImmersiveApp: App {
    @State private var immersionManager = ImmersionManager()
    @State private var selectedStyle: ImmersionStyle = .mixed

    var body: some Scene {
        // Main window
        WindowGroup {
            MainView()
                .environment(immersionManager)
        }

        // Immersive experience
        ImmersiveSpace(id: "experience") {
            ImmersiveExperienceView()
                .environment(immersionManager)
        }
        .immersionStyle(selection: $selectedStyle, in: .mixed, .full, .progressive)
        .upperLimbVisibility(.visible)
        .preferredSurroundingsEffect(.systemDark)
    }
}

// MARK: - Immersion Manager

@Observable
class ImmersionManager {
    var isImmersive = false
    var currentStyle: ImmersionStyle = .mixed
    var error: Error?

    func didOpen() { isImmersive = true }
    func didClose() { isImmersive = false }
}

// MARK: - Main Window View

struct MainView: View {
    @Environment(\.openImmersiveSpace) private var openImmersiveSpace
    @Environment(\.dismissImmersiveSpace) private var dismissImmersiveSpace
    @Environment(ImmersionManager.self) private var immersionManager

    var body: some View {
        VStack(spacing: 20) {
            Text("Immersive Experience")
                .font(.largeTitle)

            if immersionManager.isImmersive {
                Button("Exit Immersive Space") {
                    Task {
                        await dismissImmersiveSpace()
                    }
                }
                .buttonStyle(.borderedProminent)
                .tint(.red)
            } else {
                Button("Enter Immersive Space") {
                    Task {
                        let result = await openImmersiveSpace(id: "experience")
                        switch result {
                        case .opened:
                            immersionManager.didOpen()
                        case .userCancelled:
                            break
                        case .error(let error):
                            immersionManager.error = error
                        @unknown default:
                            break
                        }
                    }
                }
                .buttonStyle(.borderedProminent)
            }

            if let error = immersionManager.error {
                Text("Error: \(error.localizedDescription)")
                    .foregroundStyle(.red)
            }
        }
        .padding()
    }
}

// MARK: - Immersive Experience View

struct ImmersiveExperienceView: View {
    @Environment(ImmersionManager.self) private var immersionManager
    @Environment(\.scenePhase) private var scenePhase

    let arkitSession = ARKitSession()
    let sceneReconstruction = SceneReconstructionProvider()

    var body: some View {
        RealityView { content in
            // 1. Create skybox
            let skybox = await createSkybox()
            content.add(skybox)

            // 2. Set up environment lighting
            let lighting = await setupLighting()
            content.add(lighting)

            // 3. Add main content
            let mainContent = await createMainContent(lightSource: lighting)
            content.add(mainContent)

            // 4. Set up occlusion
            let occlusionRoot = Entity()
            occlusionRoot.name = "occlusionRoot"
            content.add(occlusionRoot)
            await startSceneReconstruction(occlusionRoot: occlusionRoot)

            // 5. Create a portal
            let (portalWorld, portal) = await createPortal()
            content.add(portalWorld)
            content.add(portal)
        }
        .onChange(of: scenePhase) { _, newPhase in
            if newPhase == .background {
                arkitSession.stop()
            }
        }
        .onDisappear {
            arkitSession.stop()
            immersionManager.didClose()
        }
    }

    // MARK: - Skybox

    private func createSkybox() async -> Entity {
        let mesh = MeshResource.generateSphere(radius: 1000)
        guard let texture = try? await TextureResource(named: "space_skybox") else {
            return Entity()
        }
        var material = UnlitMaterial()
        material.color = .init(texture: .init(texture))
        let entity = ModelEntity(mesh: mesh, materials: [material])
        entity.scale = .init(x: -1, y: 1, z: 1)
        return entity
    }

    // MARK: - Lighting

    private func setupLighting() async -> Entity {
        let lightEntity = Entity()
        guard let envResource = try? await EnvironmentResource(named: "space_hdr") else {
            return lightEntity
        }
        lightEntity.components.set(
            ImageBasedLightComponent(source: .single(envResource))
        )
        return lightEntity
    }

    // MARK: - Main Content

    private func createMainContent(lightSource: Entity) async -> Entity {
        let root = Entity()

        // Example: a floating sphere
        let sphere = ModelEntity(
            mesh: .generateSphere(radius: 0.3),
            materials: [SimpleMaterial(color: .cyan, isMetallic: true)]
        )
        sphere.position = [0, 1.5, -2]
        sphere.components.set(
            ImageBasedLightReceiverComponent(imageBasedLight: lightSource)
        )
        sphere.components.set(GroundingShadowComponent(castsShadow: true))
        root.addChild(sphere)

        return root
    }

    // MARK: - Scene Reconstruction (Occlusion)

    private func startSceneReconstruction(occlusionRoot: Entity) async {
        do {
            try await arkitSession.run([sceneReconstruction])
        } catch {
            print("Scene reconstruction failed: \(error)")
            return
        }

        Task {
            for await update in sceneReconstruction.anchorUpdates {
                let anchor = update.anchor
                switch update.event {
                case .added:
                    if let mesh = try? await MeshResource(from: anchor) {
                        let entity = ModelEntity(mesh: mesh, materials: [OcclusionMaterial()])
                        entity.name = anchor.id.uuidString
                        entity.transform = Transform(matrix: anchor.originFromAnchorTransform)
                        occlusionRoot.addChild(entity)
                    }
                case .updated:
                    if let existing = occlusionRoot.findEntity(named: anchor.id.uuidString) as? ModelEntity,
                       let mesh = try? await MeshResource(from: anchor) {
                        existing.model?.mesh = mesh
                        existing.transform = Transform(matrix: anchor.originFromAnchorTransform)
                    }
                case .removed:
                    occlusionRoot.findEntity(named: anchor.id.uuidString)?.removeFromParent()
                }
            }
        }
    }

    // MARK: - Portal

    private func createPortal() async -> (Entity, Entity) {
        // Portal world
        let worldEntity = Entity()
        worldEntity.components.set(WorldComponent())

        // Content inside portal
        let portalSkybox = MeshResource.generateSphere(radius: 50)
        guard let portalTexture = try? await TextureResource(named: "alien_world") else {
            return (worldEntity, Entity())
        }
        var portalSkyMat = UnlitMaterial()
        portalSkyMat.color = .init(texture: .init(portalTexture))
        let portalSky = ModelEntity(mesh: portalSkybox, materials: [portalSkyMat])
        portalSky.scale = .init(x: -1, y: 1, z: 1)
        worldEntity.addChild(portalSky)

        // Lighting inside portal
        if let portalEnv = try? await EnvironmentResource(named: "alien_hdr") {
            let portalLight = Entity()
            portalLight.components.set(ImageBasedLightComponent(source: .single(portalEnv)))
            portalLight.components.set(ImageBasedLightReceiverComponent(imageBasedLight: portalLight))
            worldEntity.addChild(portalLight)
        }

        // Portal surface
        let portalMesh = MeshResource.generatePlane(width: 1.5, height: 2.2, cornerRadius: 0.1)
        let portalEntity = ModelEntity(mesh: portalMesh)
        portalEntity.components.set(PortalComponent(target: worldEntity))
        portalEntity.components.set(PortalCrossingComponent()) // visionOS 2+
        portalEntity.position = [2, 1.2, -3]

        return (worldEntity, portalEntity)
    }
}
```

---

## Quick Reference: Common Patterns

### Minimal Immersive Space

```swift
ImmersiveSpace(id: "simple") {
    RealityView { content in
        let box = ModelEntity(mesh: .generateBox(size: 0.5), materials: [SimpleMaterial()])
        box.position = [0, 1.5, -2]
        content.add(box)
    }
}
.immersionStyle(selection: .constant(.mixed), in: .mixed)
```

### Full Immersion with Skybox

```swift
ImmersiveSpace(id: "fullSkybox") {
    SkyboxAndContentView()
}
.immersionStyle(selection: .constant(.full), in: .full)
.upperLimbVisibility(.visible)
```

### Mixed with Dimming

```swift
ImmersiveSpace(id: "dimmed") {
    FocusedContentView()
}
.immersionStyle(selection: .constant(.mixed), in: .mixed)
.preferredSurroundingsEffect(.systemDark)
```

### Switchable Styles

```swift
@State private var style: ImmersionStyle = .progressive
ImmersiveSpace(id: "adaptive") {
    AdaptiveView()
}
.immersionStyle(selection: $style, in: .mixed, .progressive, .full)
```
