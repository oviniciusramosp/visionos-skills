# Examples & Patterns

## 6. ShaderGraphMaterial API

### 6.1 Initialization

```swift
var material = try await ShaderGraphMaterial(
    named: "/Root/Material",
    from: "Scene.usda",
    in: realityKitContentBundle
)
```

### 6.2 Get/Set Parameters

```swift
try material.setParameter(name: "Roughness", value: .float(0.5))
let value = material.getParameter(name: "Roughness")

// Faster via cached handle
let handle = ShaderGraphMaterial.parameterHandle(name: "Roughness")
try material.setParameter(handle: handle, value: .float(0.5))
```

### 6.3 MaterialParameters.Value Cases

| Case | Type |
|------|------|
| `.bool(Bool)` | Boolean |
| `.int(Int32)` | Integer |
| `.float(Float)` | Float |
| `.simd2Float(SIMD2<Float>)` | 2D vector |
| `.simd3Float(SIMD3<Float>)` | 3D vector |
| `.simd4Float(SIMD4<Float>)` | 4D vector |
| `.color(CGColor)` | Color |
| `.texture(MaterialParameters.Texture)` | Texture |
| `.textureResource(TextureResource)` | Texture resource |
| `.float2x2` / `.float3x3` / `.float4x4` | Matrices |

### 6.4 Runtime Material Update Patterns

```swift
// Pattern 1: Direct replacement
if var material = entity.components[ModelComponent.self]?.materials.first
    as? ShaderGraphMaterial {
    try material.setParameter(name: "Color", value: .color(.init(red: 1, green: 0, blue: 0, alpha: 1)))
    entity.components[ModelComponent.self]?.materials[0] = material
}

// Pattern 2: Recursive extension
extension Entity {
    func updateMaterials(_ update: (inout ShaderGraphMaterial) throws -> Void) rethrows {
        if var model = components[ModelComponent.self] {
            for (i, mat) in model.materials.enumerated() {
                if var sg = mat as? ShaderGraphMaterial { try update(&sg); model.materials[i] = sg }
            }
            components[ModelComponent.self] = model
        }
        for child in children { try child.updateMaterials(update) }
    }
}
```

---

## 8. CustomMaterial (Metal Shaders -- iOS/macOS only, NOT visionOS)

### 8.1 Metal Shaders

```metal
#include <RealityKit/RealityKit.h>

[[visible]]
void mySurfaceShader(realitykit::surface_parameters params) {
    auto surface = params.surface();
    surface.set_base_color(half3(1.0, 0.0, 0.0));
    surface.set_roughness(0.5);
    surface.set_metallic(0.0);
}

[[visible]]
void myGeometryModifier(realitykit::geometry_parameters params) {
    float3 offset = float3(0, sin(params.uniforms().time()), 0);
    params.geometry().set_model_position_offset(offset);
}
```

### 8.2 Loading

```swift
let surfaceShader = CustomMaterial.SurfaceShader(named: "mySurfaceShader", in: metalLibrary)
let geometryModifier = CustomMaterial.GeometryModifier(named: "myGeometryModifier", in: metalLibrary)
var material = try CustomMaterial(surfaceShader: surfaceShader, geometryModifier: geometryModifier, lightingModel: .lit)
```

Lighting models: `.lit`, `.clearcoat`, `.unlit`

### 8.3 Mutable Uniforms

```swift
material.withMutableUniforms(ofType: MyUniforms.self) { uniforms, _ in
    uniforms.time = Float(currentTime)
    uniforms.color = newColor
}
entity.components[ModelComponent.self]?.materials = [material]
```

### 8.4 PBR Properties

`baseColor`, `normal`, `roughness`, `metallic`, `ambientOcclusion`, `emissiveColor`, `specular`, `clearcoat`, `clearcoatRoughness`, `clearcoatNormal`, `blending`, `opacityThreshold`, `readsDepth`, `writesDepth`, `faceCulling`, `triangleFillMode`

---

## 10. ParticleEmitterComponent

### 10.1 Core Properties

```swift
var isEmitting: Bool
var simulationState: SimulationState          // .play, .pause, .stop
var emitterShape: EmitterShape                // .plane, .sphere, .cylinder, .cone, .torus
var emitterShapeSize: SIMD3<Float>
var birthLocation: BirthLocation              // .surface, .volume
var birthDirection: BirthDirection             // .normal, .world, .local
var emissionDirection: SIMD3<Float>            // Default: (0,1,0)
var speed: Float                              // 0.5 m/s default
var speedVariation: Float
var burstCount: Int                           // 100 default
var burstCountVariation: Int
var particlesInheritTransform: Bool
var fieldSimulationSpace: SimulationSpace     // .local, .global
var torusInnerRadius: Float                   // 0.25 default
var radialAmount: Float                       // 2*pi default
```

### 10.2 Methods

```swift
func burst()     // Emit burstCount particles on next update
func restart()   // Restart emission
```

### 10.3 MainEmitter (ParticleEmitter)

```swift
var mainEmitter: ParticleEmitterComponent.ParticleEmitter

// Emission
var birthRate: Float           // 100 default
var lifeSpan: Float            // 1.0s
var lifeSpanVariation: Float   // 0.2

// Size
var size: Float                            // 0.02
var sizeVariation: Float
var sizeMultiplierAtEndOfLifespan: Float   // 0.1
var sizeMultiplierAtEndOfLifespanPower: Float

// Physics
var acceleration: SIMD3<Float>
var mass: Float                            // 1g
var dampingFactor: Float                   // 0

// Forces
var attractionCenter: SIMD3<Float>         // (1,1,0)
var attractionStrength: Float              // 0
var vortexDirection: SIMD3<Float>          // (0,1,0)
var vortexStrength: Float                  // 0

// Rotation
var angle: Float                           // 0
var angleVariation: Float
var angularSpeed: Float                    // 0
var angularSpeedVariation: Float
var stretchFactor: Float
var spreadingAngle: Float                  // 0 radians

// Noise
var noiseStrength: Float                   // 0
var noiseScale: Float                      // 1
var noiseAnimationSpeed: Float             // 0

// Appearance
var color: ParticleColor
var colorEvolutionPower: Float
var opacityCurve: OpacityCurve             // .quickFadeInOut
var billboardMode: BillboardMode           // .billboardYAligned
var blendMode: BlendMode                   // .alpha
var sortOrder: SortOrder                   // .increasingDepth
var isLightingEnabled: Bool
var image: TextureResource?
```

### 10.4 Color

```swift
mainEmitter.color = .constant(.single(.white))
mainEmitter.color = .evolving(birth: .single(.red), death: .single(.clear))
mainEmitter.color = .constant(.random(a: .red, b: .blue))
```

### 10.5 Spawned Emitters

```swift
var spawnedEmitter: ParticleEmitter?
var spawnOccasion: SpawnOccasion              // .onBirth, .onDeath
var spawnVelocityFactor: Float                // 1.0
var spawnInheritsParentColor: Bool
var spawnSpreadFactor: Float                  // 0.0
var spawnSpreadFactorVariation: Float
```

### 10.6 Presets

| Preset | Description |
|--------|-------------|
| `.fireworks` | Bursts with secondary particles |
| `.impact` | Radial dust pattern |
| `.magic` | Twinkling with spawn particles |
| `.rain` | Fast semi-opaque streaks |
| `.snow` | Soft falling with noise |
| `.sparks` | Short-lived additive welding sparks |

---

## 12. Entity Discovery Patterns

```swift
// Find by name
let entity = scene.findEntity(named: "MyEntity")

// Component events
content.subscribe(to: ComponentEvents.DidAdd.self, componentType: MyComponent.self) { event in
    let entity = event.entity
}

// Entity queries (in Systems)
let query = EntityQuery(where: .has(MyComponent.self))
for entity in context.entities(matching: query, updatingSystemWhen: .rendering) { }
```

---

## 13. Advanced Patterns

### 13.1 ModelSortGroupComponent (Transparency)

```swift
entity.components.set(ModelSortGroupComponent(order: 1))
// Higher order = renders later (on top)
```

### 13.2 Custom Components in RCP

```swift
public struct GamePieceComponent: Component, Codable {
    public var points: Int = 10
    public var type: String = "default"
    public init() {}
}
// Must be Codable to appear in RCP inspector
```

### 13.3 HoverEffectComponent

```swift
entity.components.set(InputTargetComponent(allowedInputTypes: .indirect))
entity.components.set(CollisionComponent(shapes: [.generateSphere(radius: 0.1)]))
entity.components.set(HoverEffectComponent())

// Styles
HoverEffectComponent(.spotlight(color: .white, strength: 1.0))
HoverEffectComponent(.highlight(color: .blue, strength: 0.5))
HoverEffectComponent(.shader(fadeInDuration: 0.15, fadeOutDuration: 0.15))
```

---

## 14. Timelines (visionOS 2.0+ / RCP 2.0+)

Timeline editor allows sequencing actions on a timeline and triggering them from user input or code.

### 14.1 Timeline UI

| Panel | Purpose |
|-------|---------|
| Left | List of all timelines in the project |
| Center | Main Timeline Editor — drag, sequence, and configure actions |
| Right | Pre-built actions library (drag onto timeline) |

### 14.2 Creating a Timeline

1. Open the **Timelines** tab in the bottom panel
2. Click **Create Timeline**
3. Rename by double-clicking the timeline name
4. Drag pre-built actions from the right panel onto the timeline editor

### 14.3 Configuring Actions on Timeline

- **Target entity:** Select "Choose" in inspector, pick entity from hierarchy/viewport, tap "Done"
- **Duration:** Drag the trailing edge of the action bar, or set in inspector
- **Sequencing:** Drag actions left/right to control timing; drag to new tracks for simultaneous execution
- **Preview:** Click the Play button at the top of the timeline editor

### 14.4 Pre-built Actions Available in Timeline

| Action | Description |
|--------|-------------|
| Spin | Rotate entity by revolutions amount |
| Transform To | Move entity to a destination (visual manipulator to set target) |
| Animation | Play a clip from AnimationLibraryComponent |
| Audio | Play audio from AudioLibraryComponent |
| Notification | Fire a named notification to Swift code |
| Emphasize | Built-in motion presets (bounce, jiggle, etc.) |

### 14.5 Nesting Timelines

Right-click a timeline in the left panel → **Insert into Timeline**. The nested timeline appears as a single block that can be dragged and sequenced.

### 14.6 Slicing Animation Clips

1. Select entity with AnimationLibraryComponent
2. In inspector, select the animation
3. Use the **playhead** to scrub to a cut point
4. Click the **scissors icon** to slice into clips
5. Rename clips (e.g., "startWalk", "endWalk")

### 14.7 AnimationLibraryComponent (in RCP)

Stores animation resources on an entity for use in timelines or code:
- RCP auto-adds it for entities with USD animations
- Add manually via **Add Component** in inspector
- Click **+** to add additional animation files from the project

### 14.8 AudioLibraryComponent (in RCP)

Stores audio resources on an entity:
- Add via **Add Component** > Audio Library Component
- Click **+** to add audio files from the project
- Used by Audio actions in timelines

### 14.9 Triggering Timelines

**Option A — BehaviorsComponent (no code):**

1. Select the entity that triggers the timeline (e.g., a plant to tap on)
2. **Add Component** > **Behaviors**
3. Click **+** and select a trigger type:

| Trigger | Description |
|---------|-------------|
| Tap | User taps the entity |
| Collision | Entity collides with another |
| Scene Added | Entity is added to the scene |
| Notification | Custom notification posted from code |

4. Select which timeline to play when triggered

**Option B — Code (playAnimation):**

```swift
// Play timeline animation resource
entity.playAnimation(timelineAnimationResource)
```

### 14.10 Responding to Tap Triggers in SwiftUI

```swift
RealityView { content in
    let scene = try await Entity(named: "Scene", in: realityKitContentBundle)
    content.add(scene)
}
.gesture(
    TapGesture()
        .targetedToAnyEntity()
        .onEnded { value in
            let entity = value.entity
            _ = entity.applyTapForBehaviors()
        }
)
```

### 14.11 Notification Actions (Timeline → Code Bridge)

1. In RCP, drag a **Notification** action onto the timeline
2. Set **Target Entity** and **Identifier** string (e.g., "ReachToPoppy")
3. In Swift, subscribe to the notification:

```swift
// Define notification name
static let reachNotification = Notification.Name("ReachToPoppy")

// Subscribe in RealityView
RealityView { content in /* ... */ }
.onReceive(NotificationCenter.default.publisher(for: Self.reachNotification)) { notification in
    guard let entity = notification.userInfo?["RealityKit.NotificationTrigger.SourceEntity"] as? Entity else { return }
    // Handle the notification — e.g., start IK reach animation
}
```

---

## 15. Inverse Kinematics (visionOS 2.0+)

Full Body IK system — solves over the entire skeleton simultaneously.

### 15.1 IK API Components

| Component | Purpose |
|-----------|---------|
| `IKRig` | Defines how the IK solver works (skeleton, iterations, weights, constraints) |
| `IKResource` | Runtime data created from the rig |
| `IKComponent` | Component added to the entity |

### 15.2 Setup

```swift
var rig = try IKRig(for: modelSkeleton)
rig.maxIterations = 30
rig.globalFkWeight = 0.02    // Blend between FK animation and IK

// Define joint paths
let hipsJoint = "root/hips"
let chestJoint = "root/hips/spine1/spine2/chest"
let leftHandJoint = "root/hips/spine1/spine2/chest/.../L_wrist"

// Add constraints
rig.constraints = [
    .parent(named: "hips_constraint",
            on: hipsJoint,
            positionWeight: SIMD3(repeating: 90.0),
            orientationWeight: SIMD3(repeating: 90.0)),
    .parent(named: "chest_constraint",
            on: chestJoint,
            positionWeight: SIMD3(repeating: 120.0),
            orientationWeight: SIMD3(repeating: 120.0)),
    .point(named: "left_hand_constraint",
           on: leftHandJoint,
           positionWeight: SIMD3(repeating: 10.0))
]

let resource = try IKResource(rig: rig)
entity.components.set(IKComponent(resource: resource))
```

### 15.3 Constraint Types

| Type | Purpose |
|------|---------|
| `.parent(named:on:positionWeight:orientationWeight:)` | Constrains joint position AND orientation |
| `.point(named:on:positionWeight:)` | Constrains joint position only |

### 15.4 Updating IK Target Per Frame

```swift
// In a RealityKit System update:
guard let reachTarget = scene.findEntity(named: "reachTarget") else { return }
var reachPosition = reachTarget.position(relativeTo: entity)

guard var ikComponent = entity.components[IKComponent.self] else { return }

// Update hand constraint target
var constraint = ikComponent.solvers.first?.constraints["left_hand_constraint"]
constraint?.target.translation = reachPosition

// Blend weight: 0 = no IK influence, 1 = full IK
let blendValue: Float = isEnabled ? min(time / totalBlendTime, 1.0) : max(1.0 - time / totalBlendTime, 0.0)
constraint?.animationOverrideWeight.position = blendValue

entity.components.set(ikComponent)
```

---

## 16. Custom EntityAction (visionOS 2.0+)

Create custom actions that synchronize on animation timelines.

### 16.1 Define Custom Action

```swift
struct RobotMoveToHomeComplete: EntityAction {
    var animatedValueType: (any AnimatableData.Type)? { nil }
}
```

### 16.2 Create and Play

```swift
let action = RobotMoveToHomeComplete()
let actionResource = try AnimationResource.makeActionAnimation(for: action, duration: 0.1)

// Sequence with other animations
let sequence = try AnimationResource.sequence(with: [
    rotateResource,
    walkAndMoveGroup,
    alignResource,
    actionResource
])
entity.playAnimation(sequence)
```

### 16.3 Subscribe to Events

```swift
RobotMoveToHomeComplete.subscribe(to: .started) { event in
    event.playbackController.stop()
}

RobotMoveToHomeComplete.subscribe(to: .ended) { event in
    if let entity = event.playbackController.entity {
        // Transition state
    }
}
```

---

## 17. SkeletalPosesComponent (visionOS 2.0+)

Programmatically rotate individual joints at runtime.

```swift
// Already present on any imported skinned mesh — no init needed
guard var component = entity.components[SkeletalPosesComponent.self] else { return }

let neckRotation = calculateRotation()  // simd_quatf

// Update joint rotation (local space)
component.poses.default?.jointTransforms[neckJointIndex].rotation = neckRotation

// Commit
entity.components.set(component)
```

Update in a RealityKit System for per-frame rotation (e.g., head tracking a target).

---

## 18. BlendShapeWeightsComponent — Runtime Updates

### 18.1 Setup

```swift
guard let modelComponent = entity.components[ModelComponent.self] else { return }
let mapping = BlendShapeWeightsMapping(meshResource: modelComponent.mesh)
entity.components.set(BlendShapeWeightsComponent(weightsMapping: mapping))
```

### 18.2 Animate Weights Over Time

```swift
guard var component = entity.components[BlendShapeWeightsComponent.self] else { return }

var weightSet = component.weightSet
// Set all weights to 0 (healthy state) or 1 (wilted state)
for i in 0..<weightSet[0].weights.count {
    weightSet[0].weights[i] = targetWeight  // Gradually increment/decrement with easing
}
component.weightSet[0].weights = weightSet[0].weights

entity.components.set(component)
```

**Weight values:** 0 = base pose, 0.5 = midway, 1.0 = full blend target

---

## 19. ShaderGraph Recipes (WWDC23-10202)

Source: [Explore materials in Reality Composer Pro](https://developer.apple.com/videos/play/wwdc2023/10202/)

### 19.1 ShaderGraphMaterial Types

| Type | Use Case | Surface Node |
|------|----------|--------------|
| **Physically Based** | Simple PBR properties (color, metalness, roughness) | PBR Surface |
| **Custom** | Complex node-based effects, animation, geometry modifiers | Custom Surface |

Create: Plus button → Materials → **Custom** (or Physically Based)

### 19.2 Topographical Lines Material

Draws elevation contour lines on terrain based on Y position.

**Node Graph:**
```
Position → Separate3 (extract Y) → Modulo (÷ 0.1) → IfGreater (> 0.002) → Surface (Diffuse Color)
```

**Step-by-step:**
1. **Position** node → outputs 3D rendering position
2. **Separate3** node → extract Y component (height)
3. **Modulo** node → divide height by spacing (0.1 = line spacing in meters). Creates repeating bands
4. **IfGreater** node → compare against threshold (0.002 = line width)
   - Change output type to **RGB** in inspector
   - True Result: White (terrain between lines)
   - False Result: Black (line color)
5. Connect IfGreater → Surface → **Diffuse Color**

**Assign material:** Select model → Inspector → Material Bindings → choose material from Binding menu

### 19.3 Node Graph Composition (Reusable Subgraphs)

Turn a group of nodes into a reusable custom node:

1. **Select nodes** → drag to select group
2. **Right-click** → **Compose Node Graph** → creates a single reusable node
3. **Name it** in the hierarchy (e.g., "Lines")
4. **Add inputs/outputs** in inspector when editing the node graph:
   - Input: `Spacing` (Float) — connect to Modulo divisor
   - Input: `Color` (Color3) — connect to IfGreater False Result
5. **Create Instance** → right-click node graph in hierarchy → **Create Instance**
   - Instance is a live copy that inherits changes from original
   - Configure each instance's inputs independently

**Combining instances:**
```
Lines (Spacing: 0.1, Color: Black) ──→ Multiply → Surface (Diffuse Color)
SecondaryLines (Spacing: 0.02, Color: Gray) ──┘
```

### 19.4 Geometry Modifier -- Dynamic Terrain from Height Map

Transform a flat disk into 3D terrain using height data:

**Node Graph:**
```
Color Image ──────────────────────────────────→ Surface (Diffuse Color)

Height Image (EXR) → Combine3 (Y only) ──────→ GeometryModifier (Model Position Offset)

Normals Image → Remap (0-1 → -1 to 1) ───────→ Surface (Normal)
```

**Key setup:**
- **Outputs node** has **Custom Geometry Modifier** input — drag from it to create GeometryModifier surface
- **Height data**: Use EXR image format for precision. Feed into Combine3 Y input only (X, Z = 0)
- **Normal correction**: Precomputed normals image. **Must Remap** from image range (0-1) to normal range (-1 to 1)

### 19.5 Terrain Morphing Animation (Promote to Input)

Blend between two terrains at runtime:

**Node Graph:**
```
Yosemite Color ──┐                            Yosemite Height ──┐                          Yosemite Normals ──┐
                  ├─ Mix → Diffuse Color                         ├─ Mix → Combine3(Y) → GeomMod                ├─ Mix → Remap → Normal
Catalina Color ──┘  ↑                         Catalina Height ──┘  ↑                        Catalina Normals ──┘  ↑
                    Progress (0-1)                                  Progress (0-1)                                 Progress (0-1)
```

**Promoting the Progress value:**
1. Select the constant value node (0-1 float)
2. Right-click → **Promote** → names it as material input
3. Now accessible from Swift:

```swift
var material = try await ShaderGraphMaterial(
    named: "/Root/DynamicTerrainMaterial",
    from: "Scene.usda",
    in: realityKitContentBundle
)

// Animate terrain transition
try material.setParameter(name: "Progress", value: .float(0.5))
entity.model?.materials = [material]
```

**Sample project:** [Diorama](https://developer.apple.com/documentation/visionos/diorama)

---

## 20. Apple Sample Projects

| Sample | Key Patterns |
|--------|-------------|
| **Diorama** | ShaderGraph, promoted inputs, custom components, terrain transitions, node graph composition |
| **Swift Splash** | Modular assembly, material refs, parallel loading, transparency sorting |
| **Happy Beam** | Particles, spatial interactions, accessibility |
| **Composing Interactive 3D Content** | Timelines, entity actions |
| **Petite Asteroids** | Game patterns, collision groups, runtime collision shapes |
| **BOT-anist** | Blend shapes, joint pinning, multiplatform volumes |

---

## 21. Reality Composer Pro Workflow (WWDC23-10083)

Source: [Meet Reality Composer Pro](https://developer.apple.com/videos/play/wwdc2023/10083/)

### 21.1 Project Setup

Two ways to create an RCP project:
- **Standalone**: Xcode > Open Developer Tool > Reality Composer Pro
- **Integrated**: Create Xcode project with visionOS app template (auto-generates RealityKitContent Swift package)

### 21.2 Particle Emitter Workflow

```
1. Add Particle Emitter Component (Hierarchy + button or Inspector > Add Component)
2. Start from a preset (e.g., Impact for clouds)
3. Configure Emitter tab:
   - Idle duration: 0 (constant)
   - Shape: Sphere
   - Birth location: Volume
   - isLocalSpace: checked
4. Configure Particles tab:
   - Birth rate, life span, color, texture
5. Multi-scene composition:
   - Create Cloud_Chunk scene with single emitter
   - Create Cloud_A/B/C scenes referencing Cloud_Chunk 3x each
   - Main scene groups all cloud references
```

### 21.3 Audio Source Types

| Type | Positioned | Directional | Use Case |
|---|---|---|---|
| **Spatial** | Yes | Yes | Sound from a specific 3D location (radio, bird) |
| **Ambient** | No | Yes | Environmental (wind direction, no distance falloff) |
| **Channel** | No | No | Background music |

### 21.4 Audio File Groups

Multiple audio files grouped together. Each `playAudio()` call randomly selects one file from the group -- great for variation (bird calls, footsteps).

### 21.5 Statistics Panel

Categories: General, Physics, Animation, Particle Emitters, Audio, Materials, Geometry, Textures. Use to identify optimization targets (e.g., reducing 464K to 210K triangles by simplifying a base mesh).

### 21.6 On-Device Preview

Connect headset > select in dropdown > toggle preview button. Pinch+drag to rotate, zoom to scale.

---

## 22. Working with RCP Content in Xcode (WWDC23-10273)

Source: [Work with Reality Composer Pro content in Xcode](https://developer.apple.com/videos/play/wwdc2023/10273/)

### 22.1 Loading RCP Entities

```swift
RealityView { content in
    let entity = try await Entity(named: "DioramaAssembled", in: realityKitContentBundle)
    content.add(entity)
}
```

### 22.2 Design-Time vs Runtime Components

```swift
// Design-time: Codable → visible in RCP Inspector
public struct PointOfInterestComponent: Component, Codable {
    public var region: Region = .yosemite
    public var name: String = "Ribbon Beach"
    public var description: String?
}

// Runtime: NOT Codable → invisible in RCP, code-only
public struct PointOfInterestRuntimeComponent: Component {
    public let attachmentTag: ObjectIdentifier
}
```

### 22.3 EntityQuery + Dynamic Attachments Pattern

```swift
static let markersQuery = EntityQuery(where: .has(PointOfInterestComponent.self))
@State var attachmentsProvider = AttachmentsProvider()

// In make closure: query design-time components, create runtime components + SwiftUI views
rootEntity.scene?.performQuery(Self.markersQuery).forEach { entity in
    guard let poi = entity.components[PointOfInterestComponent.self] else { return }
    let tag: ObjectIdentifier = entity.id
    attachmentsProvider.attachments[tag] = AnyView(
        LearnMoreView(name: poi.name, description: poi.description).tag(tag)
    )
    entity.components.set(PointOfInterestRuntimeComponent(attachmentTag: tag))
}

// In update closure: position attachment entities
static let runtimeQuery = EntityQuery(where: .has(PointOfInterestRuntimeComponent.self))

rootEntity.scene?.performQuery(Self.runtimeQuery).forEach { entity in
    guard let comp = entity.components[PointOfInterestRuntimeComponent.self],
          let attachment = attachments.entity(for: comp.attachmentTag) else { return }
    content.add(attachment)
    attachment.setPosition([0, 0.5, 0], relativeTo: entity)
}
```

### 22.4 Audio Playback from RCP Scene

```swift
guard let emitter = entity.findEntity(named: "OceanEmitter"),
      let resource = try? AudioFileResource(
          named: "/Root/Resources/Ocean_Sounds_wav",
          from: "DioramaAssembled.usda",
          in: RealityContent.realityContentBundle
      ) else { return }
let controller = emitter.prepareAudio(resource)
controller.play()
```

### 22.5 Driving ShaderGraph Parameters from SwiftUI

```swift
@State private var sliderValue: Float = 0.0

Slider(value: $sliderValue, in: 0.0...1.0)
    .onChange(of: sliderValue) { _, _ in
        guard let terrain = rootEntity.findEntity(named: "DioramaTerrain"),
              var model = terrain.components[ModelComponent.self],
              var material = model.materials.first as? ShaderGraphMaterial
        else { return }
        try? material.setParameter(name: "Progress", value: .float(sliderValue))
        model.materials = [material]
        terrain.components.set(model)
    }
```

### 22.6 Audio Crossfade with Region Slider

```swift
static let audioQuery = EntityQuery(
    where: .has(RegionSpecificComponent.self) && .has(AmbientAudioComponent.self)
)

rootEntity?.scene?.performQuery(Self.audioQuery).forEach { audioEmitter in
    guard var audio = audioEmitter.components[AmbientAudioComponent.self],
          let region = audioEmitter.components[RegionSpecificComponent.self]
    else { return }
    audio.gain = region.region.gain(forSliderValue: sliderValue)
    audioEmitter.components.set(audio)
}
```

---

## 23. Immersive Environment Optimization (WWDC25-305)

Source: [Optimize your custom environments for visionOS](https://developer.apple.com/videos/play/wwdc2025/305/)

### 23.1 Optimization Pipeline Overview

From **100M polygons → <200K triangles** (<100K visible at any time) using Houdini HDAs:

| Stage | Technique | Result |
|---|---|---|
| 1. Geometry | Adaptive polygon reduction (viewpoint-based) | Density scales by distance |
| 2. Geometry | Vista Billboard (distant → flat) | 1km+ geometry → few thousand polys |
| 3. Geometry | Backface removal + Occlusion culling | ~50% additional triangle removal |
| 4. UVs | Area-based (near) + Spherical projection (far) | 2 textures for entire environment |
| 5. Textures | Spherical render + Source projection baking | Dozens of GB → <250 MB |
| 6. USD | Frustum partition hierarchy | Automatic culling by bounding box |

### 23.2 Key Concepts

- **Immersive Boundary**: ~3-meter traversable space. Optimize for views from within this boundary only.
- **Billboard distance**: At 1-3 km depth cues flatten; replace 3D with flat geometry.
- **Frustum culling via USD hierarchy**: Partition scene so renderer culls off-screen geometry automatically.
- **Two partition types**: Boundary (inside, dense underfoot) and Frustum (outside, progressive tile sizes).

### 23.3 Houdini Digital Assets (HDAs)

| HDA | Purpose |
|---|---|
| Boundary Camera | Visualize framing |
| Adaptive Reduce | Viewpoint-based poly reduction |
| Boundary Samples | Generate sample points |
| Vista Billboard | Distant → flat geometry |
| Backface Removal | Remove always-away faces |
| Occlusion Culling | Ray-cast visibility |
| Mesh Partition | Minimal UV islands |
| Multi-Partition | Process partitions together |
| Multi-Projection | Optimal UV per partition |
| Boundary Partition | Inside-boundary frustum culling |
| Frustum Partition | Outside-boundary tile culling |

**Download**: [Immersive Optimization Toolkit](https://developer.apple.com/download/files/Immersive-Optimization-Toolkit.zip)

---
