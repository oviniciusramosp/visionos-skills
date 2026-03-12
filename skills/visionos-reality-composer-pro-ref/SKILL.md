---
name: visionos-reality-composer-pro-ref
description: >
  Comprehensive API reference for Reality Composer Pro, USD/USDZ workflows, and asset
  pipelines on visionOS. Covers RCP project structure, creating/adding RealityKitContent packages,
  importing assets (USDZ/OBJ/Alembic/textures/audio), loading entities, applying RealityKit
  materials to imported assets (Material Bindings, material slots, replacing materials),
  loading entities with ShaderGraph materials (ShaderGraphMaterial(named:from:in:), material
  path conventions, runtime material replacement, compatibility visionOS 1 vs 2),
  ShaderGraphMaterial (promoted inputs, runtime parameters), ShaderGraph node taxonomy
  (15 categories, 200+ nodes), Node Graph composition (reusable subgraphs, instances, Compose Node Graph),
  dynamic terrain/geometry modifiers (height map displacement, terrain morphing, Mix nodes),
  ShaderGraph recipes (topographical lines, Modulo, IfGreater, Remap, Diorama sample),
  CustomMaterial (Metal shaders, mutable uniforms), all material
  types, USD file formats (USDA/USDC/USDZ), composition arcs (LIVRPS), Timeline editor
  (creating/sequencing/nesting timelines, slicing animation clips, preview), BehaviorsComponent
  (tap/collision/notification triggers), Notification actions (timeline→code bridge),
  all 9 Entity Actions with full APIs, custom EntityAction protocol, Inverse Kinematics
  (IKRig, IKResource, IKComponent, constraints, per-frame updates), SkeletalPosesComponent
  (runtime joint rotation), BlendShapeWeightsComponent (morph target animation),
  AnimationLibraryComponent, AudioLibraryComponent, ParticleEmitterComponent (deep API),
  MaterialX interoperability, and advanced patterns from Apple sample projects (BOT-anist).
  Activate when working with Reality Composer Pro, ShaderGraph, USD assets, USDZ content,
  3D asset pipelines, importing 3D models/textures, RealityKitContent packages, timelines,
  behaviors, inverse kinematics, blend shapes, skeletal poses, applying
  materials to models, Material Bindings, loading ShaderGraphMaterial at runtime, RCP project
  window/viewport/hierarchy/inspector/project browser editors, immersive environment optimization
  (Houdini HDAs, adaptive polygon reduction, billboard technique, occlusion culling, UV projection,
  frustum culling via USD hierarchy), design-time vs runtime components, EntityQuery + dynamic
  attachments pattern, audio playback from RCP scenes on visionOS / Apple Vision Pro.
user-invocable: true
---

# Reality Composer Pro & USD/USDZ -- API Reference

Platform: visionOS 1.0+, iOS 18.0+ (ShaderGraphMaterial), macOS 15.0+

WWDC Sessions: 24-10102 "Compose interactive 3D content in RCP", 24-10186 "Optimize your 3D assets", 23-10083 "Meet Reality Composer Pro", 23-10202 "Explore materials in RCP", 23-10273 "Work with RCP content in Xcode", 25-305 "Optimize your custom environments for visionOS"

---

## 2. Loading Entities from RCP

### 2.1 Async (Preferred)

```swift
let entity = try await Entity(named: "MyScene", in: realityKitContentBundle)
let entity = try await Entity(named: "MyEntity")
let entity = try await Entity(contentsOf: url, withName: nil)
```

### 2.2 Synchronous

```swift
let entity = try Entity.load(named: "MyEntity", in: bundle)
let entity = try Entity.load(contentsOf: url)
```

### 2.3 Specialized Loading

```swift
let anchor = try Entity.loadAnchor(named: "MyAnchor", in: bundle)
let model = try Entity.loadModel(named: "MyModel", in: bundle)
let body = try Entity.loadBodyTracked(named: "MyBody", in: bundle)
```

### 2.4 Parallel Loading

```swift
try await withThrowingTaskGroup(of: Entity.self) { group in
    for name in ["Part1", "Part2", "Part3"] {
        group.addTask { try await Entity(named: name, in: realityKitContentBundle) }
    }
    for try await entity in group { content.add(entity) }
}
```

---

## 3. RealityView Integration

```swift
// With attachments (SwiftUI views in 3D space)
RealityView { content, attachments in
    let scene = try await Entity(named: "Scene", in: realityKitContentBundle)
    content.add(scene)
    if let label = attachments.entity(for: "infoLabel") {
        scene.findEntity(named: "LabelAnchor")?.addChild(label)
    }
} update: { content, attachments in
    // Update on SwiftUI state changes
} placeholder: {
    ProgressView()
} attachments: {
    Attachment(id: "infoLabel") {
        Text("Hello").padding().glassBackgroundEffect()
    }
}

// Frame updates
content.subscribe(to: SceneEvents.Update.self) { event in
    let deltaTime = event.deltaTime
}
```

---

## 4. USD/USDZ File Formats

### 4.1 Format Comparison

| Format | Extension | Type | Description |
|--------|-----------|------|-------------|
| USDA | `.usda` | Text | Human-readable, editable, used in RCP |
| USDC | `.usdc` | Binary | Compiled, faster loading |
| USDZ | `.usdz` | Archive | ZIP of USD + textures, single-file distribution |

### 4.2 Core Concepts

| Concept | Description |
|---------|-------------|
| **Stage** | Root container, entry point to scene |
| **Layer** | Single file contributing to composition |
| **Prim** | Scene node (mesh, transform, material, etc.) |
| **Property** | Attribute (value) or Relationship (reference) |
| **Schema** | Typed definition (Mesh, Xform, Material, etc.) |

### 4.3 Composition Arcs (LIVRPS -- order of strength)

| Arc | Description | RCP Pattern |
|-----|-------------|-------------|
| **L**ocal | Direct opinions in the layer | Direct attribute values |
| **I**nherits | Class-based inheritance (`inherits = </Class>`) | Share properties across entity classes |
| **V**ariants | Named variant selections | Switch materials/LODs in inspector |
| **R**eferences | Reference to another prim/file (`references = @./model.usda@`) | Load entities from other scenes |
| **P**ayloads | Deferred loading reference (`payload = @./heavy.usda@`) | Lazy loading of heavy geometry |
| **S**pecializes | Base class defaults (weaker than inherits) | Default property values |

### 4.4 RealityKit USD Schemas

- `RealityKitComponent` -- custom component data in USD
- `MaterialBindingAPI` -- material assignment
- `SkelBindingAPI` -- skeleton binding for animation
- `RealityKitCustomComponent` -- user-defined components visible in RCP

### 4.5 Best Practices

- Use metallic PBR workflow (not specular)
- Use AVIF textures for smaller file sizes
- Run `usdcrush` for compression
- Validate with `usdchecker --arkit`
- Use material references to avoid duplication across prims

---

## 5. ShaderGraph

### 5.1 Surface Output Types

| Output Node | Description |
|-------------|-------------|
| **PBR Surface** | Physically based: baseColor, roughness, metallic, normal, emissive, opacity, clearcoat, AO, specular |
| **Unlit Surface** | No lighting: color, opacity, point size |
| **Occlusion Surface** | Non-shadow-receiving occlusion |
| **Shadow Receiving Occlusion** | Occlusion with dynamic lighting |
| **Geometry Modifier** | Vertex manipulation: model position offset, color, normal, UV0, UV1 |

### 5.2 Node Categories (16 categories, 222+ nodes)

Source: [ShaderGraph](https://developer.apple.com/documentation/shadergraph)

| Category | Count | Key Nodes |
|----------|-------|-----------|
| **RealityKit** | 66 | PBR/Unlit/Occlusion Surfaces, Camera Index Switch, Hover State, Environment Radiance, Blurred Background, View Direction, Reflection Specular, Reflection Diffuse, all texture samplers (2D/3D/Cube/Array with LOD/Gradient/Pixel/Read variants), Screen Space Derivatives |
| **Math** | 66 | Arithmetic, trig (+Pi variants), hyperbolic, exp/log, sqrt, vector ops (dot/cross/normalize/magnitude), matrix ops (transpose/determinant/invert), Rotate 2D/3D, Normal Map Decode, Distance, Fused Multiply-Add |
| **Procedural** | 20 | Float/Half/Int constants, Vector2-4, Color3/4, Matrix2-4, Boolean, String, Image File |
| **Compositing** | 18 | Premultiply/Unpremultiply, Additive/Subtractive Mix, Burn, Dodge, Screen, Overlay, Over/In/Out/Mask/Matte, Inside/Outside, Mix, Disjoint Over |
| **Logic** | 11 | If Greater/Equal, Switch, And, Or, XOR, Not, Select, Multiply 24, Multiply Add 24 |
| **Data** | 10 | Convert, Swizzle, Combine 2/3/4, Extract, Separate 2/3/4, Primvar Reader |
| **Adjustment** | 10 | Remap, Smooth Step, Luminance, RGB↔HSV, Contrast, Range, HSV Adjust, Saturate, Step |
| **Geometric** | 9 | Position, Normal, Tangent, Bitangent, Texture Coordinates, Geometry Color, Geometric Property, Reflect, Refract |
| **2D-Procedural** | 8 | Ramp H/V, Ramp 4 Corners, Split H/V, Noise 2D, Cellular Noise 2D, Worley Noise 2D |
| **2D-Texture** | 4 | Image, Tiled Image, UV Texture, Transform 2D |
| **3D-Procedural** | 4 | Noise 3D, Fractal Noise 3D, Cellular Noise 3D, Worley Noise 3D |
| **Application** | 2 | Time (float), Up Direction |
| **3D-Texture** | 1 | Triplanar Projection |
| **Material** | 1 | Node Graph (reusable subgraph module) |
| **Organization** | 1 | Dot (pass-through routing) |
| **Surface** | 1 | Preview Surface (MaterialX USD Preview) |

### 5.3 Promoted Inputs

1. Right-click any input node in ShaderGraph
2. Select "Promote to Input"
3. Name the parameter (case-sensitive!)
4. Access at runtime via `ShaderGraphMaterial` API

### 5.4 MaterialX Interoperability

ShaderGraph conforms to **MaterialX 1.38** specification. Downloadable definitions at `developer.apple.com/augmented-reality/realitykit/files/MaterialX-definitions.zip`. Platform: iOS 17+, macOS 15+, visionOS 1+.

### 5.5 Video Dock Template (visionOS 2.0+)

Reality Composer Pro provides a built-in template for video docking with reflections:

**Insert > Environment > Video Dock**

This template creates:
- A `DockingRegionComponent` entity for player window placement
- Pre-configured Reflection Specular material for glossy surfaces
- Pre-configured Reflection Diffuse material with default attenuation texture
- Default emitter UV and attenuation UV mappings

See [Enabling video reflections](https://developer.apple.com/documentation/visionOS/enabling-video-reflections-in-an-immersive-environment) for customization.

---

## 12. Timeline Editor (WWDC24-10102)

Source: [Compose interactive 3D content in Reality Composer Pro](https://developer.apple.com/videos/play/wwdc2024/10102/)

### 12.1 Timeline Concepts

Timelines sequence actions on entities over time. Created in RCP's Timeline editor.

Available Timeline Actions:
| Action | Description |
|--------|-------------|
| **SpinAction** | Rotate entity continuously around an axis |
| **TransformToAction** | Animate to target transform |
| **PlayAnimationAction** | Play a pre-built animation from AnimationLibraryComponent |
| **PlayAudioAction** | Play audio from AudioLibraryComponent |
| **NotificationAction** | Fire a notification to bridge timeline→code |
| **SetEntityEnabledAction** | Show/hide entities |
| **EmphasizeAction** | Highlight entity with bounce/jiggle |
| **ImpulseAction** | Apply physics impulse |
| **PlayTimelineAction** | Nest timelines (play another timeline from within) |

### 12.2 AnimationLibraryComponent & AudioLibraryComponent

Store pre-built animations and audio clips as named resources on entities:

```swift
// Access animation from library
if let animLibrary = entity.components[AnimationLibraryComponent.self] {
    if let spinAnim = animLibrary.animations["Spin"] {
        entity.playAnimation(spinAnim)
    }
}

// Access audio from library
if let audioLibrary = entity.components[AudioLibraryComponent.self] {
    if let clip = audioLibrary.resources["Ding"] {
        entity.playAudio(clip)
    }
}
```

### 12.3 Behaviors (Triggers)

Behaviors connect triggers to timeline playback:

| Trigger | Description |
|---------|-------------|
| **Tap** | User taps the entity |
| **Collision** | Entity collides with another |
| **Scene Added** | Entity added to scene |
| **Notification** | Custom notification received |

```swift
// Listen for notification triggers from timelines
content.subscribe(to: ComponentEvents.DidAdd.self, componentType: NotificationTriggerComponent.self) { event in
    // React to timeline notification
}
```

## 13. Animation Actions API (WWDC24-10102)

### 13.1 Custom EntityAction Protocol

```swift
struct MyCustomAction: EntityAction {
    var animatedValueType: (any AnimatableData.Type)? { nil }

    func handleAction(for entity: Entity, phase: EntityActionPhase) {
        switch phase {
        case .started:
            // Action began
        case .ended:
            // Action completed
        case .cancelled:
            // Action was cancelled
        }
    }
}
```

### 13.2 Sequencing Animations Programmatically

```swift
let spin = SpinAction(revolutions: 2, axis: [0, 1, 0], duration: 1.0)
let move = TransformToAction(target: targetTransform, duration: 0.5)

// Sequence: spin then move
let sequence = AnimationResource.sequence([spin.asAnimation(), move.asAnimation()])
entity.playAnimation(sequence)
```

## 14. Inverse Kinematics (WWDC24-10102)

### 14.1 IK Setup

```swift
// Create IK rig with constraints
let rig = IKRig(for: skeleton)

// Parent constraint: pin entity to follow another
rig.constraints.append(.parent(
    named: "FollowHand",
    on: jointPath,
    positionWeight: SIMD3(repeating: 1.0),
    orientationWeight: SIMD3(repeating: 1.0)
))

// Point constraint: aim at target
rig.constraints.append(.point(
    named: "LookAtTarget",
    on: jointPath,
    positionWeight: SIMD3(repeating: 1.0)
))

// Build resource and apply
let ikResource = try IKResource(rig: rig)
entity.components.set(IKComponent(resource: ikResource))
```

### 14.2 Per-Frame IK Updates

```swift
// In a RealityKit System
func update(context: SceneUpdateContext) {
    for entity in context.entities(matching: .has(IKComponent.self)) {
        var ik = entity.components[IKComponent.self]!
        ik.target(named: "FollowHand")?.position = handPosition
        entity.components[IKComponent.self] = ik
    }
}
```

### 14.3 Blend Shape Animation

```swift
// BlendShapeWeightsComponent for morph targets
var blendShapes = entity.components[BlendShapeWeightsComponent.self]!

// Map named blend shapes to indices
let mapping = BlendShapeWeightsMapping(meshResource: mesh)
let smileIndex = mapping.index(forName: "Smile")!

// Animate blend shape weights
blendShapes.weightVector[smileIndex] = 1.0
entity.components[BlendShapeWeightsComponent.self] = blendShapes
```

### 14.4 SkeletalPosesComponent

```swift
// Runtime joint rotation
var poses = entity.components[SkeletalPosesComponent.self]!
poses["idle"]?.jointTransforms[jointIndex].rotation = newRotation
entity.components[SkeletalPosesComponent.self] = poses
```

## 15. Critical Rules

1. **Entity names are case-sensitive** when using `findEntity(named:)` or loading by name
2. **ShaderGraph parameter names are case-sensitive** -- must match exactly
3. **CustomMaterial is NOT available on visionOS** -- use ShaderGraphMaterial instead
4. **Register custom components** before use: `MyComponent.registerComponent()`
5. **Codable components** appear in RCP inspector; non-Codable ones don't
6. **Material references in USD** avoid texture duplication -- reuse materials across prims
7. **USDZ is read-only** at runtime -- use USDA/USDC for authoring
8. **Promoted inputs** are the bridge between ShaderGraph and Swift code
9. **Cache `parameterHandle`** for frequent material updates (faster than string lookup)
10. **ParticleEmitterComponent presets** are starting points -- customize all properties after applying
11. **ImpulseAction and SetEntityEnabledAction are instantaneous** -- use duration of 1/30.0
12. **ShaderGraph conforms to MaterialX 1.38** -- enables cross-tool material interoperability


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
