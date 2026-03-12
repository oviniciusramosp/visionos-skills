# API Reference

## 1. Reality Composer Pro Project Structure

### 1.1 File Layout

```
MyApp/
├── Packages/
│   └── RealityKitContent/           # Swift package
│       ├── Package.swift
│       └── Sources/
│           └── RealityKitContent/
│               ├── RealityKitContent.rkassets/   # Asset bundle
│               │   ├── Scene.usda                # Scene files
│               │   ├── Models/                   # .usdz models
│               │   ├── Materials/                # Shader graphs
│               │   ├── Textures/                 # Images
│               │   └── Audio/                    # Audio files
│               └── RealityKitContent.swift       # Bundle accessor
└── MyApp/
    └── ContentView.swift
```

### 1.2 Key Facts

- `.rkassets` bundle compiles to binary at build time for faster runtime loading
- The package provides `realityKitContentBundle` as the bundle accessor
- Assets are referenced by name (matching the entity name in the scene hierarchy)
- Custom components defined in the Swift package appear in RCP's inspector
- Multiple `.usda` scenes within one RCP project
- USD References and Payloads for cross-scene composition

### 1.3 Creating a New RCP Package

**Default package** — Xcode visionOS projects include `RealityKitContent` in `Packages/` automatically.

**Additional package** (for modular projects):
1. Open Reality Composer Pro (Xcode > Open Developer Tool > Reality Composer Pro)
2. Create a new project (File > New > Project)
3. Save to a location on disk
4. In Xcode, drag the RCP project's **parent folder** into the `Packages/` group
5. Navigate to app target > **Frameworks, Libraries and Embedded Content** > click **+** > add the package
6. `import YourPackageName` in Swift files to access the bundle

```swift
// Default package
import RealityKitContent
let entity = try await Entity(named: "Scene", in: realityKitContentBundle)

// Additional custom package
import MyCustomContent
let entity = try await Entity(named: "Scene", in: myCustomContentBundle)
```

### 1.4 Adding Assets to a Scene

**Supported asset formats:**

| Category | Formats |
|----------|---------|
| 3D Models | `.usdz`, `.usda`, `.usdc`, `.obj`, `.abc` (Alembic) |
| Textures | `.png`, `.jpg`, `.exr`, `.hdr`, `.avif` |
| Audio | `.wav`, `.mp3`, `.m4a`, `.aiff` |
| Materials | `.mtlx` (MaterialX) |

**Import methods:**
- **Drag and drop** — Drag files directly into the RCP Project Browser
- **File > Import** (⇧⌘I) — Import via file dialog
- **Copy to .rkassets** — Files placed in the `.rkassets/` folder are automatically recognized

**After importing:**
1. 3D models appear in the Project Browser and can be dragged into scenes
2. Textures are available in material editors (ShaderGraph, PBR inspector)
3. Audio files can be assigned to audio components
4. Imported USDZ models preserve materials, textures, and animations

**Organizing assets** — Create subfolders within `.rkassets/` (e.g., `Models/`, `Textures/`, `Audio/`) for organization. Reference paths are flattened at build time.

**Asset optimization:**
- Use AVIF textures for 50%+ smaller file sizes vs PNG
- Run `usdcrush` on USDZ files for compression
- Validate with `usdchecker --arkit` before shipping
- Use material references to avoid texture duplication across prims
- Keep textures power-of-2 dimensions for optimal GPU performance

### 1.5 Project Window Layout

```
┌──────────────────────────────────────────────────────────────┐
│  Toolbar (play/preview, add entity, scene selector)          │
├───────────┬──────────────────────────────┬───────────────────┤
│ Hierarchy │       3D Viewport            │    Inspector      │
│  Panel    │                              │     Panel         │
│           │   (Scene Editor)             │                   │
│ - Scene   │                              │ - Transform       │
│   └ Root  │   Navigate: WASD / arrows    │ - Components      │
│     └ ... │   Orbit: Option+drag         │ - Materials       │
│           │   Zoom: scroll / pinch       │ - Properties      │
│           │   Pan: middle-drag           │                   │
├───────────┴──────────────────────────────┴───────────────────┤
│  Project Browser  (assets in .rkassets/)                      │
└──────────────────────────────────────────────────────────────┘
```

**Opening RCP:** Xcode > Open Developer Tool > Reality Composer Pro, or double-click `Package.realitycomposerpro` in the Packages folder.

### 1.6 Editors

| Editor | Purpose | How to Open |
|--------|---------|-------------|
| Project Browser | Browse/organize assets in `.rkassets/` | Bottom panel (always visible) |
| Scene Editor | 3D viewport for scene hierarchy | Main area (default) |
| Shader Graph | Node-based material editor | Double-click a ShaderGraphMaterial |
| Timeline Editor | Animation sequencing | Window > Timeline |
| Audio Mixer | Audio configuration | Select audio component |
| Statistics Panel | Performance metrics (poly count, draw calls) | Window > Statistics |
| Inspector | Components, transforms, properties | Right panel (always visible) |

### 1.7 Project Browser

The Project Browser shows all files in the `.rkassets/` bundle:
- **Browse** assets by folder (Models, Textures, Audio, Materials)
- **Drag** assets from Project Browser into the 3D viewport or Hierarchy to add to scene
- **Search** for assets by name
- **Preview** models by selecting them
- **Create** new scenes, materials, or folders via right-click context menu

### 1.8 Hierarchy Panel

- Shows the scene graph as a tree (parent-child relationships)
- **Add entities:** Click **+** at bottom, or right-click > Add Entity
- **Add components:** Select entity, click **Add Component** in Inspector
- **Rename:** Double-click entity name
- **Reorder:** Drag to reparent entities
- **Visibility:** Toggle eye icon to hide/show entities in viewport

### 1.9 Inspector Panel

When an entity is selected, shows:
- **Transform** — Position, Rotation, Scale (in meters)
- **Components** — All attached components with editable properties
- **Add Component** button — Adds built-in or custom (Codable) components
- **Material parameters** — Edit PBR properties or ShaderGraph promoted inputs
- **Accessibility** — Enable accessibility, set label/description

### 1.10 Viewport Navigation

| Action | Control |
|--------|---------|
| Move forward/back/left/right | W / A / S / D or arrow keys |
| Move up/down | E / Q |
| Orbit around selection | Option + drag |
| Pan | Middle-click + drag |
| Zoom | Scroll wheel or pinch |
| Focus on selection | F |
| Play/preview | Space bar or Play button |

### 1.11 Shader Graph Editor

Open by double-clicking any `ShaderGraphMaterial` in Project Browser or Inspector.

**Layout:** Canvas with nodes connected by wires. Two default nodes:
- **Surface node** (purple) — PBR Surface, Unlit Surface, Occlusion Surface, or Geometry Modifier
- **Outputs node** (blue) — Final output; connect surface to `Custom Surface` input

**Working with nodes:**
- **Add node:** Double-click empty canvas area to open Node Library search
- **Search:** Type node name (e.g., "texture", "noise", "mix")
- **Connect:** Drag from output port to input port (matching types)
- **Disconnect:** Right-click wire or drag away from port
- **Promote input:** Right-click any input > **Promote to Input** — exposes parameter to Swift code
- **Node Inspector:** Select node to see properties in right panel
- **Preview:** Real-time material preview in viewport as you edit

> **Cross-reference:** See section 5 (ShaderGraph) in SKILL.md for node taxonomy (15 categories, 200+ nodes) and section 5.3 for promoted inputs workflow.

---

## 2. Applying Materials to Imported Assets

### 2.1 Creating Materials in RCP

Click **+** at the bottom of the Hierarchy panel > **Materials**:

| Material Type | Description |
|---------------|-------------|
| **Physically Based** | PBR material with constant property values (baseColor, roughness, metallic, etc.) |
| **Custom** | ShaderGraphMaterial — opens Shader Graph editor for node-based control |

### 2.2 Assigning Materials via Material Bindings

1. Select the **mesh entity** in the Hierarchy (may be a child of the imported model root)
2. In the **Inspector** panel, locate the **Material Bindings** section
3. Click the **Binding** dropdown and choose the desired material

> **Important:** Imported models may have multi-level hierarchies. The material binding is on the geometry child, not the parent transform entity. Expand the model in the Hierarchy to find the mesh node.

### 2.3 Replacing Existing Materials

Imported USDZ/OBJ models retain their original materials. To replace:
1. Create a new material in RCP (PBR or Custom)
2. Select the mesh entity
3. In Material Bindings, change the Binding dropdown from the original material to the new one
4. The original material remains in the project but is no longer assigned

### 2.4 Material Slots

Models with multiple submeshes have multiple material binding slots:

| Slot | Description |
|------|-------------|
| Slot 0 | First submesh material |
| Slot 1 | Second submesh material |
| Slot N | Nth submesh material |

Each slot can be independently assigned to different materials.

### 2.5 Material References (USD Best Practice)

Use **material references** to share one material across multiple entities:
- Create the material once in RCP
- Assign it to multiple entities via Material Bindings
- Changes to the material automatically apply to all bound entities
- Reduces USDZ file size by avoiding texture duplication

---

## 3. Loading Entities with ShaderGraph Materials

### 3.1 Load Entity (Material Included)

When a scene entity has a ShaderGraphMaterial assigned in RCP, it loads automatically:

```swift
let entity = try await Entity(named: "Scene", in: realityKitContentBundle)
// Entity already has the ShaderGraphMaterial from RCP
```

### 3.2 Load Material Separately

```swift
// Load by material path (matches RCP hierarchy: /Root/MaterialName)
var material = try await ShaderGraphMaterial(
    named: "/Root/MyMaterial",
    from: "Scene.usda",
    in: realityKitContentBundle
)
```

**Path naming convention:** The `named` parameter uses the USD prim path — typically `/Root/<MaterialName>` matching the Hierarchy in RCP.

### 3.3 Apply Loaded Material to a New Entity

```swift
let material = try await ShaderGraphMaterial(
    named: "/Root/TealMaterial",
    from: "MaterialsInScene.usda",
    in: realityKitContentBundle
)

let mesh = MeshResource.generateSphere(radius: 0.1)
let entity = ModelEntity(mesh: mesh, materials: [material])
```

### 3.4 Replace Material on an Existing Entity

```swift
let entity = try await Entity(named: "Scene", in: realityKitContentBundle)
let newMaterial = try await ShaderGraphMaterial(
    named: "/Root/GlowMaterial",
    from: "Materials.usda",
    in: realityKitContentBundle
)

// Replace first material
if let target = entity.findEntity(named: "MyMesh") {
    target.components[ModelComponent.self]?.materials[0] = newMaterial
}
```

### 3.5 Load Material from Entity (Alternative Pattern)

Extract material from a placeholder entity in the scene:

```swift
let scene = try Entity.load(named: "Scene", in: realityKitContentBundle)
if let materialEntity = scene.findEntity(named: "MaterialHolder"),
   let model = materialEntity.components[ModelComponent.self],
   let material = model.materials.first {
    // Apply to another entity
    targetEntity.components[ModelComponent.self]?.materials[0] = material
}
```

> **Tip:** Set the placeholder entity's opacity to 0% in RCP so it's invisible but its material is still loadable.

### 3.6 Modify Parameters After Loading

```swift
var material = try await ShaderGraphMaterial(
    named: "/Root/MyMaterial", from: "Scene.usda", in: realityKitContentBundle
)

// By name (convenient)
try material.setParameter(name: "BaseColor", value: .color(.init(red: 1, green: 0, blue: 0, alpha: 1)))

// By cached handle (faster for frequent updates)
let handle = ShaderGraphMaterial.parameterHandle(name: "BaseColor")
try material.setParameter(handle: handle, value: .color(.init(red: 0, green: 1, blue: 0, alpha: 1)))

// Apply to entity
entity.components[ModelComponent.self]?.materials[0] = material
```

### 3.7 Compatibility Notes

| Scenario | Behavior |
|----------|----------|
| visionOS 1 loading visionOS 1 material | Works |
| visionOS 2 loading visionOS 1 material | Works |
| visionOS 1 loading visionOS 2 material | **Fails** if material uses visionOS 2-only nodes |
| Material path mismatch | Runtime error — verify path matches RCP hierarchy |

> **Cross-reference:** See examples.md § 6 for ShaderGraphMaterial parameter types and recursive update patterns.

---

## 7. All Material Types

| Material | Platform | Description |
|----------|----------|-------------|
| `SimpleMaterial` | All | Basic color + roughness + metallic |
| `UnlitMaterial` | All | No lighting, flat color/texture |
| `PhysicallyBasedMaterial` | All | Full PBR (baseColor, roughness, metallic, normal, clearcoat, emissive, etc.) |
| `ShaderGraphMaterial` | iOS 18+ / visionOS 1+ | Node-based from Reality Composer Pro |
| `CustomMaterial` | iOS 15+ / macOS 12+ | Metal shader-based (**NOT** on visionOS) |
| `VideoMaterial` | All | Video texture playback |
| `PortalMaterial` | visionOS 1+ | Portal rendering |
| `OcclusionMaterial` | All | Invisible but occludes content |

---

## 9. Timeline Animations & Entity Actions (visionOS 2.0+)

### 9.1 AnimationLibraryComponent

```swift
var library = AnimationLibraryComponent()
library.animations["walk"] = walkAnim
library.animations["idle"] = idleAnim
entity.components.set(library)

let walk = entity.components[AnimationLibraryComponent.self]?.animations["walk"]
entity.playAnimation(walk!)
```

Properties: `animations` (AnimationCollection), `defaultAnimation` (AnimationResource?), `defaultKey` (String?)

### 9.2 Animation Composition

```swift
// Sequence (one after another)
let sequence = try AnimationResource.sequence(with: [anim1, anim2, anim3])

// Group (parallel)
let group = try AnimationResource.group(with: [anim1, anim2])

// From action
let animation = try AnimationResource.makeActionAnimation(
    for: action, duration: 2.0, delay: 0.0, bindTarget: .transform
)
entity.playAnimation(animation)
```

### 9.3 AnimationTimingFunction

`.default`, `.linear`, `.easeIn`, `.easeOut`, `.easeInOut`, `.cubicBezier(controlPoint1:controlPoint2:)`

### 9.4 All 9 Entity Actions

#### FromToByAction\<Value: AnimatableData\>

Animate any property between values.

```swift
let action = FromToByAction<Transform>(
    to: Transform(translation: [0, 1, 0]),
    duration: 2.0, timing: .easeInOut
)
// Properties: from, to, by (Value?), timingFunction, isAdditive, isReversible
// mode: .local / .parent (TransformMode)
// Bind targets: .transform, .opacity
```

#### SpinAction

```swift
let spin = SpinAction(revolutions: 2.0, localAxis: [0, 1, 0], timingFunction: .linear)
// Bind target: .transform
```

#### OrbitEntityAction

```swift
let orbit = OrbitEntityAction(
    pivotEntity: .entityNamed("Sun"),
    revolutions: 1.0, orbitalAxis: [0, 1, 0], isOrientedToPath: true
)
// Constraint: offset must NOT be parallel to orbit axis
```

#### EmphasizeAction

```swift
let emphasize = EmphasizeAction(motionType: .bounce, style: .playful)
// motionType: .blink, .bounce, .flip, .float, .jiggle, .pop, .pulse, .spin
// style: .basic, .playful, .wild
```

#### PlayAnimationAction

```swift
let play = PlayAnimationAction(animationName: "Walk", targetEntity: .sourceEntity)
// Properties: transitionDuration, blendLayer, handoffType
```

#### PlayAudioAction

```swift
let audio = PlayAudioAction(audioResourceName: "Impact", gain: -6.0)
// Properties: targetEntity, useControlledPlayback
```

#### ImpulseAction

```swift
let impulse = ImpulseAction(linearImpulse: [0, 5, 0])
// Requires: CollisionComponent + PhysicsBodyComponent (.dynamic)
// Instantaneous -- use small duration (1/30.0)
```

#### BillboardAction

```swift
let billboard = BillboardAction(
    transitionIn: .init(duration: 0.5, timingFunction: .easeIn),
    transitionOut: .init(duration: 0.3, timingFunction: .easeOut)
)
// Bind target: .billboardBlendFactor
```

#### SetEntityEnabledAction

```swift
let disable = SetEntityEnabledAction(targetEntity: .entityNamed("Hint"), isEnabled: false)
// Instantaneous -- use small duration
```

### 9.5 ActionEntityResolution (Target)

- `.entityNamed(String)` -- by name in scene
- `.entityPath(BindTarget.EntityPath)` -- by relative path
- `.sourceEntity` -- the entity playing the action

---

## 11. Audio Components

### 11.1 Component Types

| Component | Description |
|-----------|-------------|
| `SpatialAudioComponent` | 3D positioned, mono source. `gain`, `directivity` (.beam(focus:)), `distanceAttenuation` (.rolloff(factor:)), `reverbLevel`, `directLevel`. Z-axis projection. |
| `AmbientAudioComponent` | Orientation-aware, no distance falloff. `gain`. Front=-Z, rear=+Z, left=-X, right=+X. Best for environmental/field recordings. |
| `ChannelAudioComponent` | Direct output, no spatialization. `gain`. Best for UI sounds. |

### 11.2 AudioLibraryComponent

```swift
var library = AudioLibraryComponent()
library.resources["Walk"] = try AudioFileResource.load(named: "Walk")
entity.components.set(library)
entity.playAudio(library.resources["Walk"]!)
```

Supports: `AudioFileResource`, `AudioFileGroupResource`, `AudioBufferResource`

### 11.3 Loading and Playback

```swift
let resource = try AudioFileResource(named: "sound.wav", in: realityKitContentBundle)
let resource = try AudioFileResource(named: "effect", from: "Scene.usda", in: realityKitContentBundle)

let controller = entity.playAudio(resource)
controller.pause()
controller.stop()
controller.gain = -6.0          // dB
controller.speed = 1.5
controller.fade(to: -20.0, duration: 2.0)
controller.completionHandler = { print("Done") }
```

---

## 12. WWDC Sessions Reference

| Session | Year | Topic | Key APIs |
|---|---|---|---|
| Meet Reality Composer Pro | WWDC23-10083 | RCP UI, composing scenes, particles, audio, statistics, on-device preview | ParticleEmitterComponent, Audio sources (Spatial/Ambient/Channel), Statistics panel |
| Work with Reality Composer Pro content in Xcode | WWDC23-10273 | Loading RCP content, ECS, attachments, ShaderGraph params, audio playback | Entity(named:in:), EntityQuery, RealityView attachments, ShaderGraphMaterial.setParameter, AudioFileResource |
| Explore materials in Reality Composer Pro | WWDC23-10202 | ShaderGraph, terrain transitions, node graph composition | ShaderGraphMaterial, promoted inputs, Node Graph |
| Compose interactive 3D content in RCP | WWDC24-10102 | Timelines, entity actions, behaviors | TimelineComponent, BehaviorsComponent, EntityAction |
| Optimize your 3D assets for spatial computing | WWDC24-10186 | Asset optimization, LOD, mesh simplification | Reality Composer Pro Statistics |
| Optimize your custom environments for visionOS | WWDC25-305 | Houdini HDAs, immersive environment optimization pipeline | USD hierarchy for frustum culling, billboard technique, occlusion culling |

---
