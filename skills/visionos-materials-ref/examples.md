# Examples & Patterns

## 2. ShaderGraphMaterial

A material from a shader graph authored in Reality Composer Pro or loaded from
a MaterialX file. The exclusive custom material system for visionOS.

### 2.1 Initializers

```swift
// From a Reality Composer Pro bundle
var material = try await ShaderGraphMaterial(
    named: "MyCustomShader",
    from: "MyScene.usda",
    in: realityKitContentBundle
)

// From a named material in a USD file
var material = try await ShaderGraphMaterial(
    named: "GlowMaterial",
    from: "Materials.usda",
    in: Bundle.main
)

// From MaterialX data
let mtlxData: Data = ...
var material = try await ShaderGraphMaterial(
    materialXLabel: "MyMaterialX",
    data: mtlxData
)
```

### 2.2 Instance Properties

| Property | Type | Description |
|---|---|---|
| `parameterNames` | `[String]` | Array of all exposed parameter names |
| `faceCulling` | `FaceCulling` | Polygon culling mode |
| `triangleFillMode` | `TriangleFillMode` | How triangles are drawn |
| `readsDepth` | `Bool` | Whether material reads depth buffer |
| `writesDepth` | `Bool` | Whether material writes to depth buffer |

### 2.3 Instance Methods

```swift
// Get a parameter value by name
func getParameter(name: String) -> MaterialParameters.Value?

// Get a parameter value by handle (faster for repeated access)
func getParameter(handle: MaterialParameters.Handle) -> MaterialParameters.Value?

// Set a parameter value by name
mutating func setParameter(name: String, value: MaterialParameters.Value) throws

// Set a parameter value by handle
mutating func setParameter(
    handle: MaterialParameters.Handle,
    value: MaterialParameters.Value
) throws
```

### 2.4 Type Methods

```swift
// Pre-compute a handle for faster parameter access
static func parameterHandle(name: String) -> MaterialParameters.Handle
```

### 2.5 MaterialParameters.Value Cases

The `MaterialParameters.Value` enum defines all value types passable to
ShaderGraphMaterial parameters:

| Case | Usage |
|---|---|
| `.float(Float)` | Scalar float value |
| `.color(UIColor)` | RGBA color value |
| `.texture(MaterialParameters.Texture)` | Texture resource |
| `.simdFloat2(SIMD2<Float>)` | 2-component vector |
| `.simdFloat3(SIMD3<Float>)` | 3-component vector |
| `.simdFloat4(SIMD4<Float>)` | 4-component vector |
| `.int(Int)` | Integer value |
| `.bool(Bool)` | Boolean value |

### 2.6 Error Types

- `ShaderGraphMaterial.Error` -- parameter operation errors
- `ShaderGraphMaterial.LoadError` -- material loading errors

### 2.7 Code Examples

```swift
// Load from Reality Composer Pro bundle
var material = try await ShaderGraphMaterial(
    named: "GlassMaterial",
    from: "ImmersiveScene.usda",
    in: realityKitContentBundle
)

// Modify parameters at runtime
try material.setParameter(
    name: "BaseColor_Tint",
    value: .color(.systemBlue)
)
try material.setParameter(
    name: "Opacity",
    value: .float(0.8)
)
try material.setParameter(
    name: "EmissionStrength",
    value: .float(2.5)
)

// Apply to existing entity
if var modelComponent = entity.components[ModelComponent.self] {
    modelComponent.materials = modelComponent.materials.map { mat in
        guard var sgMat = mat as? ShaderGraphMaterial else { return mat }
        if sgMat.parameterNames.contains("IsPowered") {
            try? sgMat.setParameter(
                name: "IsPowered",
                value: .float(isPowered ? 1.0 : 0.0)
            )
        }
        return sgMat
    }
    entity.components.set(modelComponent)
}

// Use handles for performance-critical updates
let handle = ShaderGraphMaterial.parameterHandle(name: "Time")
try material.setParameter(handle: handle, value: .float(currentTime))

// Animate a shader parameter over time
func updateMaterial(_ entity: Entity, time: Float) {
    guard var modelComponent = entity.components[ModelComponent.self] else { return }
    modelComponent.materials = modelComponent.materials.map { mat in
        guard var sgMat = mat as? ShaderGraphMaterial else { return mat }
        try? sgMat.setParameter(name: "AnimationPhase", value: .float(time))
        return sgMat
    }
    entity.components.set(modelComponent)
}
```

### 2.8 SwiftUI ↔ ShaderGraph Binding (Adjustable Material Pattern)

Drive ShaderGraphMaterial parameters from SwiftUI controls using `RealityView`'s `update:` closure. When `@State` changes, SwiftUI re-invokes `update:` and you apply new parameter values.

```swift
struct AdjustableMaterialView: View {
    @State var color: Color = .white
    @State var opacity: Float = 1.0
    @State var roughness: Float = 0.5
    @State var targetEntity = Entity()

    var body: some View {
        VStack {
            RealityView { content in
                let scene = try await Entity(named: "Scene", in: realityKitContentBundle)
                if let entity = scene.findEntity(named: "Sphere") {
                    targetEntity = entity
                }
                content.add(scene)
            } update: { content in
                // Called whenever @State changes
                guard var model = targetEntity.components[ModelComponent.self],
                      var material = model.materials.first as? ShaderGraphMaterial
                else { return }

                try? material.setParameter(name: "BaseColor_Tint",
                                           value: .color(UIColor(color)))
                try? material.setParameter(name: "Opacity",
                                           value: .float(opacity))
                try? material.setParameter(name: "Roughness",
                                           value: .float(roughness))

                model.materials[0] = material
                targetEntity.components.set(model)
            }

            // SwiftUI controls drive material parameters
            Form {
                ColorPicker("Color", selection: $color)
                HStack {
                    Text("Opacity")
                    Slider(value: $opacity, in: 0...1)
                }
                HStack {
                    Text("Roughness")
                    Slider(value: $roughness, in: 0...1)
                }
            }
            .frame(width: 360)
        }
    }
}
```

**Key Points:**
- Parameter names (e.g. `"BaseColor_Tint"`) must match the Shader Graph Input node names in Reality Composer Pro.
- The `update:` closure fires every time a `@State` or `@Binding` value referenced in the body changes.
- Always write back `model.materials[0] = material` then `entity.components.set(model)` — `setParameter` is a mutating operation on a value type.
- For per-frame animation, use a `TimelineView(.animation)` or a RealityKit `System` instead of `@State`.

### 2.9 ShaderGraph Node Categories (Reality Composer Pro)

The ShaderGraph editor in Reality Composer Pro provides these node categories:

| Category | Description |
|---|---|
| **2D-Procedural** | Generate 2D gradients, noise, and patterns |
| **2D-Texture** | Load and configure 2D texture files |
| **3D-Procedural** | Generate 3D noise patterns (Perlin, Worley, Cellular, Fractal) |
| **3D-Texture** | Project 2D images onto surfaces for 3D textures (Triplanar) |
| **Adjustment** | Modify/convert values and ranges (Contrast, HSV Adjust, Luminance, Range) |
| **Application** | System values (current time, up vector) |
| **Compositing** | Combine multiple data values into one output |
| **Data** | Convert data formats, manipulate elements within structures |
| **Geometric** | Access scene geometry at runtime (Position, Normal, Tangent, UV) |
| **Logic** | Boolean operations and logical comparisons |
| **Material** | Encapsulate shader graph nodes into a single module |
| **Math** | Mathematical and transformative operations |
| **Organization** | Modify visual flow without changing values |
| **Procedural** | Add constant values (number, vector, matrix, color, string) |
| **RealityKit** | RealityKit-specific surfaces, textures, and geometry manipulation |
| **Surface** | Generate MaterialX preview surfaces |

### 2.9 RealityKit ShaderGraph Output Nodes

| Node | Description |
|---|---|
| **PBR Surface (RealityKit)** | Physically based rendering surface shader |
| **Custom Surface (RealityKit)** | Custom surface shader with full control |
| **Geometry Modifier (RealityKit)** | Manipulate vertex positions/data per vertex |
| **Occlusion Surface (RealityKit)** | Occlusion material (no dynamic lighting) |
| **Shadow Receiving Occlusion Surface (RealityKit)** | Occlusion material with dynamic lighting |

---

## 2.10 ShaderGraph Recipes

### 2.10.1 Fresnel Outline Effect

Creates a glowing edge/rim effect based on the angle between the surface normal and view direction.

**Formula:** `Out = pow(1.0 - saturate(dot(normalize(Normal), normalize(ViewDir))), Power)`

**Node graph:**

```
Normal (World) ──┐
                  ├─→ Dot Product ──→ One Minus ──→ Power ──→ Emissive Color (PBR Surface)
View Direction ──┘                                   ↑
                                                  Exponent
                                                (Float: 2.0-5.0)
```

**Step-by-step in RCP Shader Graph editor:**

1. Add **Normal** node (Space: World)
2. Add **View Direction** node (RealityKit)
3. Add **Dot Product** node — connect Normal → `In1`, View Direction → `In2`
4. Add **One Minus** node — connect Dot Product result → `In`
5. Add **Power** node — connect One Minus → `Base`, set Exponent (2.0 = soft glow, 5.0 = tight outline)
6. Connect Power → **Emissive Color** on PBR Surface node
7. Set **Base Color** to the object's solid color (or transparent for outline-only)

**Promoted inputs for runtime control:**

| Parameter | Type | Purpose |
|-----------|------|---------|
| `FresnelPower` | Float | Controls outline thickness (higher = thinner) |
| `OutlineColor` | Color | Emissive edge color |
| `OutlineIntensity` | Float | Multiply with Power output for brightness control |

```swift
// Runtime control
try material.setParameter(name: "FresnelPower", value: .float(3.0))
try material.setParameter(name: "OutlineColor", value: .color(.init(red: 0, green: 1, blue: 1, alpha: 1)))
```

### 2.10.2 Vertex Displacement with Geometry Modifier

Displaces mesh vertices using a height map texture, creating terrain or wave effects.

**Node graph:**

```
Texture Coordinates ──→ Image (height map) ──→ Separate3 ──→ Multiply ──→ Model Position Offset
                                                  (R)          ↑           (Geometry Modifier)
                                                          Displacement
                                                          Amount (Float)

Normal (Object) ──→ Multiply ──→ (combined with height) ──→ Model Position Offset
```

**Step-by-step:**

1. Add **Texture Coordinates** node (UV0)
2. Add **Image** node — assign your height/displacement texture (grayscale)
3. Add **Separate3** node — connect Image RGB → In, use `R` channel as height
4. Add **Normal** node (Space: Object)
5. Add **Multiply** node — connect R channel × Normal (displaces along surface normal)
6. Add second **Multiply** node — connect result × Displacement Amount (Float constant or promoted)
7. Connect final result → **Model Position Offset** on Geometry Modifier output node

**Outputs node setup:**
- Connect your **PBR Surface** to `Custom Surface`
- Connect your **Geometry Modifier** to `Custom Geometry Modifier`

**Promoted inputs:**

| Parameter | Type | Purpose |
|-----------|------|---------|
| `DisplacementAmount` | Float | Scale of vertex offset |
| `DisplacementTexture` | Texture | Height map image |

```swift
try material.setParameter(name: "DisplacementAmount", value: .float(0.1))
```

### 2.10.3 Correcting Normals After Vertex Displacement

When vertices are displaced, the original normals no longer match the new surface shape. Lighting appears flat or incorrect. Two approaches:

**Approach A — Precomputed Normal Map:**

If you have a normal map that corresponds to your displacement texture:

```
Image (normal map) ──→ Normal Map Decode ──→ Normal (PBR Surface)
```

**Approach B — Approximate from Height Map (derivative-based):**

Compute normals from the height map by sampling neighboring texels:

```
                    ┌─→ Image (UV + dU) ──→ height_right
Texture Coords ─────┼─→ Image (UV)      ──→ height_center
                    ├─→ Image (UV + dV) ──→ height_up
                    │
                    └─→ Construct tangent/bitangent from deltas
                          ↓
                    Cross Product ──→ Normalize ──→ Normal (PBR Surface)
```

1. Sample height at current UV, UV + small offset in U, UV + small offset in V
2. Compute tangent vector: `T = (dU, height_right - height_center, 0)`
3. Compute bitangent vector: `B = (0, height_up - height_center, dV)`
4. **Cross Product** of T × B gives the approximated normal
5. **Normalize** the result
6. Connect to **Normal** input on PBR Surface

**Key rule:** Always correct normals when using vertex displacement, otherwise lighting will look flat on the displaced surface.

### 2.10.4 3D Stroke / Outline Effect (Geometry Modifier)

Expand vertices along normals to create an outline shell:

```
Normal (Object) ──→ Multiply ──→ Model Position Offset (Geometry Modifier)
                      ↑
                  Thickness (Float: 0.005)
```

**Technique:**
1. Duplicate the material — one for the base model, one for the outline
2. Outline material: set **Face Culling = Front** (renders back faces only)
3. Use Geometry Modifier to push vertices outward along normals
4. Set Unlit Surface with solid outline color

**Animated outline:**

```
Time ──→ Sin ──→ Remap (-1,1 → 0,1) ──→ Multiply (with Normal) ──→ Model Position Offset
```

> **Cross-reference:** See `visionos-reality-composer-pro-ref` SKILL.md § 5 for full ShaderGraph node taxonomy.

---

## 3. CustomMaterial (iOS/macOS Only -- NOT Available on visionOS)

A material that uses custom Metal shader functions for physically based or
unlit rendering. On visionOS, use ShaderGraphMaterial instead.

### 3.1 Initializers

```swift
// From scratch with lighting model
let surfaceShader = CustomMaterial.SurfaceShader(
    named: "mySurfaceShader",
    in: metalLibrary
)
let geometryModifier = CustomMaterial.GeometryModifier(
    named: "myGeometryModifier",
    in: metalLibrary
)

var material = try CustomMaterial(
    surfaceShader: surfaceShader,
    geometryModifier: geometryModifier,
    lightingModel: .lit
)

// From an existing material (inherit PBR properties)
let baseMaterial = SimpleMaterial(color: .red, isMetallic: false)
var material = try CustomMaterial(
    from: baseMaterial,
    surfaceShader: surfaceShader,
    geometryModifier: geometryModifier
)

// Geometry modifier only (keep existing surface shader)
var material = try CustomMaterial(
    from: baseMaterial,
    geometryModifier: geometryModifier
)
```

### 3.2 Properties

CustomMaterial exposes the same core PBR properties as PhysicallyBasedMaterial:

| Property | Type |
|---|---|
| `baseColor` | `CustomMaterial.BaseColor` |
| `roughness` | `CustomMaterial.Roughness` |
| `metallic` | `CustomMaterial.Metallic` |
| `normal` | `CustomMaterial.Normal` |
| `emissiveColor` | `CustomMaterial.EmissiveColor` |
| `ambientOcclusion` | `CustomMaterial.AmbientOcclusion` |
| `specular` | `CustomMaterial.Specular` |
| `clearcoat` | `CustomMaterial.Clearcoat` |
| `clearcoatRoughness` | `CustomMaterial.ClearcoatRoughness` |
| `clearcoatNormal` | `CustomMaterial.ClearcoatNormal` |
| `blending` | `CustomMaterial.Blending` |
| `opacityThreshold` | `Float?` |
| `custom` | `CustomMaterial.Custom` |
| `lightingModel` | `CustomMaterial.LightingModel` |
| `faceCulling` | `FaceCulling` |
| `triangleFillMode` | `TriangleFillMode` |
| `readsDepth` | `Bool` |
| `writesDepth` | `Bool` |

### 3.3 Shader Types

**SurfaceShader** -- fragment shader responsible for setting all rendering
attributes (base color, roughness, metallic, etc.):
```swift
let shader = CustomMaterial.SurfaceShader(
    named: "functionName",
    in: metalLibrary
)
```

**GeometryModifier** -- vertex shader that manipulates vertex data (position,
color, UV coordinates):
```swift
let modifier = CustomMaterial.GeometryModifier(
    named: "functionName",
    in: metalLibrary
)
```

**LightingModel** enumeration:
- `.lit` -- physically based lighting
- `.unlit` -- no lighting response
- `.clearcoat` -- PBR with clearcoat layer

### 3.4 Custom Uniforms

```swift
// Pass custom data to shaders
struct MyUniforms {
    var time: Float
    var intensity: Float
}

material.withMutableUniforms(ofType: MyUniforms.self) { uniforms in
    uniforms.time = currentTime
    uniforms.intensity = 0.8
}
```

### 3.5 Migration Path: CustomMaterial to ShaderGraphMaterial

CustomMaterial is NOT available on visionOS. To migrate:

1. **Recreate shaders** in Reality Composer Pro's ShaderGraph editor using
   MaterialX-based nodes instead of Metal shader code
2. **Replace Metal surface shaders** with PBR Surface or Custom Surface nodes
3. **Replace Metal geometry modifiers** with Geometry Modifier nodes
4. **Replace custom uniforms** with ShaderGraph input parameters, settable via
   `setParameter(name:value:)` at runtime
5. **Replace texture bindings** with texture input nodes in ShaderGraph

**Before (CustomMaterial + Metal):**
```swift
let device = MTLCreateSystemDefaultDevice()!
let library = device.makeDefaultLibrary()!
let shader = CustomMaterial.SurfaceShader(named: "glowShader", in: library)
var material = try CustomMaterial(
    surfaceShader: shader,
    geometryModifier: nil,
    lightingModel: .lit
)
material.emissiveColor = .init(color: .orange)
```

**After (ShaderGraphMaterial):**
```swift
var material = try await ShaderGraphMaterial(
    named: "GlowShader",
    from: "Scene.usda",
    in: realityKitContentBundle
)
try material.setParameter(name: "GlowColor", value: .color(.orange))
try material.setParameter(name: "GlowIntensity", value: .float(2.0))
```

---

## 4. UnlitMaterial

A material that does not respond to scene lighting. Useful for UI overlays,
flat-shaded content, billboards, and information displays.

### 4.1 Initializers

```swift
// Default
var material = UnlitMaterial()

// With color
var material = UnlitMaterial(color: .red)

// With texture
let texture = MaterialParameters.Texture(
    try! TextureResource.load(named: "sign_texture")
)
var material = UnlitMaterial(texture: texture)

// With tone mapping control
var material = UnlitMaterial(
    color: .white,
    applyPostProcessToneMap: false
)

// With custom program
var material = UnlitMaterial(program: myProgram)
```

### 4.2 Properties

| Property | Type | Description |
|---|---|---|
| `color` | `UnlitMaterial.BaseColor` | The material's base color (replaces deprecated `baseColor`) |
| `blending` | `UnlitMaterial.Blending` | Transparency mode (defaults to `.opaque`) |
| `opacityThreshold` | `Float?` | Threshold below which opacity is ignored |
| `faceCulling` | `FaceCulling` | Polygon culling mode |
| `triangleFillMode` | `TriangleFillMode` | Triangle drawing mode |
| `readsDepth` | `Bool` | Whether material reads depth buffer |
| `writesDepth` | `Bool` | Whether material writes to depth buffer |
| `textureCoordinateTransform` | `TextureCoordinateTransform` | Primary UV transform |
| `secondaryTextureCoordinateTransform` | `TextureCoordinateTransform` | Secondary UV transform |

**Deprecated properties:** `baseColor` (use `color`), `tintColor` (use `color`)

### 4.3 Code Examples

```swift
// Flat UI overlay
var material = UnlitMaterial(color: .white)

// Transparent billboard
var material = UnlitMaterial()
material.color = .init(tint: .white.withAlphaComponent(0.8))
material.blending = .transparent(
    opacity: .init(scale: 0.8)
)

// Textured sign (no lighting)
let texture = MaterialParameters.Texture(
    try! TextureResource.load(named: "info_sign")
)
var material = UnlitMaterial(texture: texture)
material.faceCulling = .none  // visible from both sides

// Alpha-tested foliage (unlit)
var material = UnlitMaterial()
material.color = .init(
    tint: .white,
    texture: MaterialParameters.Texture(
        try! TextureResource.load(named: "leaf_atlas")
    )
)
material.opacityThreshold = 0.5  // alpha cutout

let entity = ModelEntity(
    mesh: .generatePlane(width: 0.3, height: 0.3),
    materials: [material]
)
```

---

## 5. SimpleMaterial

A basic material that responds to scene lighting. Best for quick prototyping.

### 5.1 Initializers

```swift
// Default
var material = SimpleMaterial()

// With color and metallic flag
var material = SimpleMaterial(
    color: .red,
    roughness: .float(0.5),
    isMetallic: true
)

// Non-metallic
var material = SimpleMaterial(
    color: .blue,
    isMetallic: false
)
```

### 5.2 Properties

| Property | Type | Description |
|---|---|---|
| `color` | `SimpleMaterial.BaseColor` | Base color (replaces deprecated `baseColor`) |
| `metallic` | `MaterialScalarParameter` | Metallic look (`.float(0.0)` to `.float(1.0)`) |
| `roughness` | `MaterialScalarParameter` | Surface roughness |
| `faceCulling` | `FaceCulling` | Polygon culling |
| `triangleFillMode` | `TriangleFillMode` | Triangle drawing mode |
| `readsDepth` | `Bool` | Whether material reads depth buffer |
| `writesDepth` | `Bool` | Whether material writes to depth buffer |

**Deprecated properties:** `baseColor`, `tintColor` (use `color`)

### 5.3 Code Examples

```swift
// Quick colored box
let material = SimpleMaterial(
    color: .systemBlue,
    roughness: .float(0.3),
    isMetallic: false
)
let box = ModelEntity(
    mesh: .generateBox(size: 0.1),
    materials: [material]
)

// Metallic sphere
let metalMaterial = SimpleMaterial(
    color: .gray,
    roughness: .float(0.15),
    isMetallic: true
)
let sphere = ModelEntity(
    mesh: .generateSphere(radius: 0.05),
    materials: [metalMaterial]
)

// With texture
var material = SimpleMaterial()
material.color = .init(
    tint: .white,
    texture: MaterialParameters.Texture(
        try! TextureResource.load(named: "prototype_grid")
    )
)
```

---

## 6. VideoMaterial

A material that displays video content on entity surfaces using AVPlayer.

### 6.1 Initializers

```swift
// From AVPlayer
let player = AVPlayer(url: videoURL)
let material = VideoMaterial(avPlayer: player)

// From AVSampleBufferVideoRenderer (custom rendering pipeline)
let renderer = AVSampleBufferVideoRenderer()
let material = VideoMaterial(videoRenderer: renderer)
```

### 6.2 Properties

| Property | Type | Description |
|---|---|---|
| `avPlayer` | `AVPlayer?` | Video playback controller |
| `controller` | `VideoPlaybackController` | Framework-specific video options |
| `videoRenderer` | `AVSampleBufferVideoRenderer?` | Custom video renderer |
| `faceCulling` | `FaceCulling` | Polygon culling |
| `triangleFillMode` | `TriangleFillMode` | Triangle drawing |
| `readsDepth` | `Bool` | Depth buffer read |
| `writesDepth` | `Bool` | Depth buffer write |

### 6.3 Code Examples

```swift
// Basic video on a plane
guard let url = Bundle.main.url(
    forResource: "demo_video",
    withExtension: "mp4"
) else { return }

let player = AVPlayer(url: url)
let material = VideoMaterial(avPlayer: player)

let videoEntity = ModelEntity(
    mesh: .generatePlane(width: 1.6, height: 0.9),
    materials: [material]
)

player.play()

// Spatial audio configuration (visionOS)
material.controller.audioInputMode = .spatial

// Looping video
let playerItem = AVPlayerItem(url: url)
let queuePlayer = AVQueuePlayer(playerItem: playerItem)
let looper = AVPlayerLooper(player: queuePlayer, templateItem: playerItem)
let material = VideoMaterial(avPlayer: queuePlayer)

// Keep a strong reference to looper!
self.playerLooper = looper
queuePlayer.play()

// 360-degree video on a sphere (visionOS immersive)
let sphere = MeshResource.generateSphere(radius: 1000)
let player = AVPlayer(url: video360URL)
let material = VideoMaterial(avPlayer: player)
let videoEntity = ModelEntity(mesh: sphere, materials: [material])
// Flip normals inward for inside-sphere viewing
videoEntity.scale = .init(x: -1, y: 1, z: 1)
player.play()

// Configure audio session for visionOS
let audioSession = AVAudioSession.sharedInstance()
try audioSession.setCategory(
    .playback,
    mode: .moviePlayback,
    options: [.mixWithOthers]
)
try audioSession.setActive(true)
```

Note: For visionOS, also consider `VideoPlayerComponent` which provides a
system video player UI with transport controls.

---

## 8. Image-Based Lighting (IBL)

IBL uses environment maps to produce realistic reflections and ambient lighting.

### 8.1 EnvironmentResource

A resource containing background and lighting environment information.

**Loading:**
```swift
// Async load from bundle
let resource = try await EnvironmentResource(
    named: "studio_lighting",
    in: Bundle.main
)

// Sync load (deprecated pattern)
let resource = try EnvironmentResource.load(named: "studio_lighting")

// From equirectangular image
let cgImage: CGImage = ...
let resource = try await EnvironmentResource(
    equirectangular: cgImage,
    withName: "custom_env"
)

// From cube texture
let cubeTexture: TextureResource = ...
let resource = try await EnvironmentResource(
    cube: cubeTexture,
    options: EnvironmentResource.CreateOptions()
)
```

**Properties:**
- `skybox: TextureResource` -- the environment cube map texture

**File format:** Create a `.skybox` folder containing a single equirectangular
image (`.png`, `.jpg`, `.exr`, or `.hdr`). Use `.exr` or `.hdr` for rich HDR
lighting.

### 8.2 ImageBasedLightComponent

Provides image-based lighting to the scene.

```swift
let iblComponent = ImageBasedLightComponent(
    source: .single(environmentResource),
    intensityExponent: 0.25
)
```

**Properties:**

| Property | Type | Description |
|---|---|---|
| `source` | `ImageBasedLightComponent.Source` | Environment image(s) for lighting |
| `intensityExponent` | `Float` | Intensity = base * 2^exponent. 0 = use as-is |
| `inheritsRotation` | `Bool` | Whether IBL rotates with entity |

**Source enum cases:**

| Case | Description |
|---|---|
| `.none` | No IBL source |
| `.single(EnvironmentResource)` | Single environment resource |
| `.blend(EnvironmentResource, EnvironmentResource, Float)` | Blend between two IBLs. Float in [0,1]: 0 = first, 1 = second |

### 8.3 ImageBasedLightReceiverComponent

Marks an entity to receive image-based lighting from a specific IBL entity.

```swift
let receiverComponent = ImageBasedLightReceiverComponent(
    imageBasedLight: iblEntity
)
```

**Properties:**
- `imageBasedLight: Entity` -- the entity providing the IBL

### 8.4 Complete IBL Setup

```swift
// 1. Load environment resource
let envResource = try await EnvironmentResource(
    named: "warehouse_hdr",
    in: Bundle.main
)

// 2. Create IBL entity
let iblEntity = Entity()
iblEntity.components.set(
    ImageBasedLightComponent(
        source: .single(envResource),
        intensityExponent: 0.0
    )
)

// 3. Add IBL entity to scene
rootEntity.addChild(iblEntity)

// 4. Mark entities to receive IBL
let modelEntity = try await ModelEntity(named: "chrome_sphere")
modelEntity.components.set(
    ImageBasedLightReceiverComponent(imageBasedLight: iblEntity)
)
rootEntity.addChild(modelEntity)

// Blend between two environments (e.g., day/night transition)
let dayEnv = try await EnvironmentResource(named: "day_sky")
let nightEnv = try await EnvironmentResource(named: "night_sky")

iblEntity.components.set(
    ImageBasedLightComponent(
        source: .blend(dayEnv, nightEnv, transitionProgress),
        intensityExponent: 0.0
    )
)
```

Note: On visionOS in shared space, the system provides default IBL from the
real-world environment. Custom IBL replaces the system IBL for affected
entities. In full immersion, custom IBL is essential for proper lighting.

---

## Common Patterns

### Applying Materials to Entities

```swift
// New entity
let entity = ModelEntity(
    mesh: .generateBox(size: 0.1),
    materials: [material]
)

// Update existing entity
if var modelComponent = entity.components[ModelComponent.self] {
    modelComponent.materials = [newMaterial]
    entity.components.set(modelComponent)
}

// Multiple materials (one per mesh section)
let entity = ModelEntity(
    mesh: meshResource,
    materials: [material1, material2, material3]
)
```

### Loading Textures

```swift
// From bundle
let texture = MaterialParameters.Texture(
    try! TextureResource.load(named: "my_texture")
)

// Async loading
let textureResource = try await TextureResource(named: "my_texture")
let texture = MaterialParameters.Texture(textureResource)

// From CGImage
let cgImage: CGImage = ...
let textureResource = try await TextureResource(
    image: cgImage,
    options: .init(semantic: .color)
)
```

### Runtime Material Modification

```swift
// Modify PBR material
func updateMaterialColor(_ entity: Entity, color: UIColor) {
    guard var model = entity.components[ModelComponent.self] else { return }
    guard var pbr = model.materials.first as? PhysicallyBasedMaterial else { return }
    pbr.baseColor.tint = color
    model.materials = [pbr]
    entity.components.set(model)
}

// Modify ShaderGraph material
func updateShaderParam(_ entity: Entity, name: String, value: Float) {
    guard var model = entity.components[ModelComponent.self] else { return }
    model.materials = model.materials.map { mat in
        guard var sg = mat as? ShaderGraphMaterial else { return mat }
        try? sg.setParameter(name: name, value: .float(value))
        return sg
    }
    entity.components.set(model)
}
```

---

## Procedural / Dynamic Textures

### TextureResource.DrawableQueue (visionOS 1.0+)

Allows per-frame texture updates by writing to Metal textures that feed into RealityKit materials.

```swift
import RealityKit
import Metal

// 1. Create a DrawableQueue descriptor
let descriptor = TextureResource.DrawableQueue.Descriptor(
    pixelFormat: .rgba8Unorm,
    width: 512,
    height: 512,
    usage: [.shaderRead, .shaderWrite, .renderTarget],
    mipmapsMode: .none
)

// 2. Create the queue
let drawableQueue = try TextureResource.DrawableQueue(descriptor)
drawableQueue.allowsNextDrawableTimeout = true

// 3. Create a TextureResource and replace with the drawable queue
let textureResource = try await TextureResource(dimensions: .dimensions(width: 512, height: 512),
                                                 format: .raw(pixelFormat: .rgba8Unorm),
                                                 contents: .init(mipmapLevels: [.mipmap(data: Data(count: 512*512*4))]))
textureResource.replace(withDrawables: drawableQueue)

// 4. Assign to a material
var material = UnlitMaterial()
material.color = .init(tint: .white, texture: .init(textureResource))
entity.model?.materials = [material]

// Or assign to ShaderGraphMaterial
try shaderMaterial.setParameter(
    name: "DynamicTexture",
    value: .textureResource(textureResource)
)
```

### Per-Frame Texture Updates via DrawableQueue

```swift
// In a RealityKit System update or SceneEvents.Update handler
func updateTexture(drawableQueue: TextureResource.DrawableQueue, device: MTLDevice) {
    guard let commandQueue = device.makeCommandQueue(),
          let commandBuffer = commandQueue.makeCommandBuffer(),
          let drawable = try? drawableQueue.nextDrawable() else { return }

    let texture = drawable.texture  // MTLTexture to write to

    // Option A: Use Metal compute/render to write pixels
    // ... encode compute or render pass targeting `texture` ...

    // Option B: Use MPS (Metal Performance Shaders)
    // let blur = MPSImageGaussianBlur(device: device, sigma: 5.0)
    // blur.encode(commandBuffer: commandBuffer, sourceTexture: sourceTexture, destinationTexture: texture)

    commandBuffer.commit()

    // Present on next scene update (syncs with RealityKit render loop)
    drawable.presentOnSceneUpdate()
}
```

### LowLevelTexture (visionOS 2.0+)

Simpler API replacing DrawableQueue for Metal-based dynamic textures:

```swift
import RealityKit
import Metal

// 1. Create a LowLevelTexture
let descriptor = LowLevelTexture.Descriptor(
    textureType: .type2D,
    pixelFormat: .rgba8Unorm,
    width: 512,
    height: 512,
    depth: 1,
    mipmapLevelCount: 1,
    arrayLength: 1,
    textureUsage: [.shaderRead, .shaderWrite, .renderTarget]
)
let lowLevelTexture = try LowLevelTexture(descriptor: descriptor)

// 2. Create a TextureResource from it
let textureResource = try await TextureResource(from: lowLevelTexture)

// 3. Write with Metal command buffer
func updateTexture(lowLevelTexture: LowLevelTexture, commandBuffer: MTLCommandBuffer) {
    // Get a writable MTLTexture for this frame
    let writeTexture = lowLevelTexture.replace(using: commandBuffer)

    // Encode Metal operations targeting writeTexture
    // e.g., MPS filters, compute shaders, render passes
}
```

### Key Differences: DrawableQueue vs LowLevelTexture

| | DrawableQueue (visionOS 1.0+) | LowLevelTexture (visionOS 2.0+) |
|--|-------------------------------|----------------------------------|
| **API style** | Queue-based (next drawable) | Direct replacement |
| **Metal integration** | Get `MTLTexture` from drawable | `replace(using: commandBuffer)` |
| **Presentation** | `drawable.presentOnSceneUpdate()` | Automatic on command buffer commit |
| **Timeout handling** | `allowsNextDrawableTimeout` | Not needed |
| **Simplicity** | More boilerplate | Cleaner API |

### Binding Dynamic Textures to ShaderGraphMaterial

```swift
// Create a ShaderGraph material with a texture input node in Reality Composer Pro
// The input parameter name must match what you defined in the Shader Graph
var material = try await ShaderGraphMaterial(
    named: "/Root/ProceduralMaterial",
    from: "Scene.usda",
    in: realityKitContentBundle
)

// Bind the dynamic texture resource
try material.setParameter(
    name: "ProceduralTextureInput",  // Must match Shader Graph input name
    value: .textureResource(textureResource)
)
entity.model?.materials = [material]
```

**Workflow:**
1. Create a Shader Graph in Reality Composer Pro with a texture input parameter
2. At runtime, create a `DrawableQueue` or `LowLevelTexture`
3. Create a `TextureResource` and connect it to the queue/texture
4. Bind the resource to the material via `setParameter(name:value:)`
5. Write to the texture each frame using Metal

### CameraIndexSwitch — Stereoscopic Image Rendering

The **CameraIndexSwitch** Shader Graph node routes different textures to each eye for stereoscopic rendering. It has three inputs: `Left`, `Right`, and `Mono` (fallback for non-stereo contexts).

```swift
// Load stereo shader material and bind left/right textures
var material = try await ShaderGraphMaterial(
    named: "/Root/StereoMaterial",
    from: "Scene.usda",
    in: realityKitContentBundle
)

// CRITICAL: use .color semantic — without it images appear washed out
let leftTex = try await TextureResource(
    image: leftCGImage,
    options: .init(semantic: .color)
)
let rightTex = try await TextureResource(
    image: rightCGImage,
    options: .init(semantic: .color)
)

try material.setParameter(name: "LeftEye", value: .textureResource(leftTex))
try material.setParameter(name: "RightEye", value: .textureResource(rightTex))

// Disable "Apply Post Process Tone Map" in Shader Graph for accurate colors
let entity = ModelEntity(
    mesh: .generatePlane(width: 0.4, height: 0.3),
    materials: [material]
)
```

**Constraints:** Max 8192×8192 texture, no pure grayscale images (convert to RGB), early visionOS had CameraIndexSwitch memory leaks (FB 13817928).

> **Full pattern with image loading, side-by-side splitting, and HEIC stereo pairs:** See [visionos-media-ref](../visionos-media-ref/examples.md) § 4.6.

---

## 14. New RealityKit Components (visionOS 26) -- WWDC25-317

Source: [What's new in visionOS 26](https://developer.apple.com/videos/play/wwdc2025/317/)

### 14.1 EnvironmentBlendingComponent

Enables virtual objects to be occluded by static, real-world objects (Environment Occlusion). Automatically applied to pinned Widgets and Quick Look 3D models. For custom immersive apps, add the component to any entity.

```swift
// Enable environment occlusion on an entity
let entity = try await Entity(named: "MyModel", in: realityKitContentBundle)
entity.components.set(EnvironmentBlendingComponent())
```

**Note:** This is automatically enabled for pinned widgets and Quick Look 3D content. Only needed for custom RealityKit immersive apps.

### 14.2 MeshInstancesComponent

Efficiently draw many unique variations of an asset. Render and animate 1,000+ distinct objects from just a few unique assets with excellent performance.

```swift
// Efficiently render many variations of the same mesh
let entity = Entity()
entity.components.set(MeshInstancesComponent(instances: instanceData))
```

**Performance tip:** Combine with AV1 Image File Format (AVIF) texture support (new in visionOS 26) for better quality and smaller file sizes.

---

## 15. Rendering for Spatial Computing (WWDC23-10095)

Source: [Explore rendering for spatial computing](https://developer.apple.com/videos/play/wwdc2023/10095/)

### 15.1 Image-Based Lighting (IBL)

visionOS combines **two IBL textures**: an ARKit environment probe (user's physical space) and a system IBL texture (highlight detail). Override with custom lighting:

```swift
RealityView { content in
    async let satellite = Entity(named: "Satellite", in: worldAssetsBundle)
    async let environment = EnvironmentResource(named: "Sunlight")

    if let satellite = try? await satellite,
       let environment = try? await environment {
        content.add(satellite)
        satellite.components.set(ImageBasedLightComponent(
            source: .single(environment)
        ))
        satellite.components.set(ImageBasedLightReceiverComponent(
            imageBasedLight: satellite
        ))
    }
}
```

### 15.2 Grounding Shadows

Clarifies spatial positioning. Shadows appear on 3D models and physical objects.

```swift
RealityView { content in
    if let vase = try? await Entity(named: "flower_tulip") {
        content.add(vase)
        vase.components.set(GroundingShadowComponent(castsShadow: true))
    }
}
```

### 15.3 Material Types Summary

| Material | Reacts to Lighting | Use Case |
|---|---|---|
| `PhysicallyBasedMaterial` | Yes | Real-world materials |
| `SimpleMaterial` | Yes | Quick experiments |
| `UnlitMaterial` | No | Constant appearance |
| `VideoMaterial` | No | Movie on surfaces |
| `ShaderGraphMaterial` | Configurable | RCP-authored or MaterialX |

### 15.4 Tone Mapping Control

Default transformation remaps values >1.0 for HDR. Disable per-material to color-match SwiftUI 2D UI with 3D content:

```swift
let material = UnlitMaterial(
    color: .init(color),
    applyPostProcessToneMap: false
)
```

Also exposed in Reality Composer Pro material editor as "Apply Post Process Tone Map" checkbox.

### 15.5 Rasterization Rate Maps

System detects eye gaze and performs fewer calculations in peripheral vision. **Problem**: small triangles flicker in periphery. **Solution**: use larger triangles + opacity textures with mipmaps for peripheral regions.

### 15.6 Dynamic Content Scaling (CALayer)

Variable detail levels based on gaze. Automatic for UIKit/SwiftUI. For Core Animation, opt in:

```swift
layer.wantsDynamicContentScaling = true
```

Not recommended for bitmap-based content.

---

## 16. Performance Optimization Patterns (WWDC23-10100)

Source: [Optimize app power and performance for spatial computing](https://developer.apple.com/videos/play/wwdc2023/10100/)

### 16.1 Key Performance Rules

- Input deadline: **<8 ms** on main thread at 90 Hz
- Avoid translucent overlap (causes overdraw)
- Pre-create entities, toggle with `isEnabled`
- Flatten mesh hierarchies
- Use async loading, share assets, use .rkassets
- **PBR material** for minimal transparency; **Custom Unlit** for large/translucent content with baked lighting

### 16.2 Thermal Adaptation

```swift
NotificationCenter.default.addObserver(
    forName: ProcessInfo.thermalStateDidChangeNotification,
    object: nil, queue: .main
) { _ in
    let state = ProcessInfo.processInfo.thermalState
    // Reduce content quality, disable non-essential features
}
```

### 16.3 Profiling Tools

| Tool | Purpose |
|---|---|
| **RealityKit Trace** | Instruments template for rendering + power |
| **Metal System Trace** | GPU profiling |
| **Xcode thermal inducers** | Simulate thermal pressure |
| **MetricKit** | Field diagnostics |

---
