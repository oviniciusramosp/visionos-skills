# API Reference

## 1. PhysicallyBasedMaterial

A material that simulates real-world object appearance using Physically Based
Rendering (PBR). Automatically used when importing USDZ entities.

### 1.1 Initializers

```swift
// Default PBR material
var material = PhysicallyBasedMaterial()

// With a custom shader program
var material = PhysicallyBasedMaterial(program: myProgram)
```

### 1.2 Core Surface Properties

| Property | Type | Description |
|---|---|---|
| `baseColor` | `PhysicallyBasedMaterial.BaseColor` | Color unmodified by lighting |
| `roughness` | `PhysicallyBasedMaterial.Roughness` | How much the surface scatters reflected light (0 = mirror, 1 = diffuse) |
| `metallic` | `PhysicallyBasedMaterial.Metallic` | Reflectiveness of the entity (0 = dielectric, 1 = metal) |
| `normal` | `PhysicallyBasedMaterial.Normal` | Normal map storing fine surface detail |
| `ambientOcclusion` | `PhysicallyBasedMaterial.AmbientOcclusion` | Ambient light occlusion values |
| `specular` | `PhysicallyBasedMaterial.Specular` | Specular highlight intensity |

### 1.3 Advanced Surface Properties

| Property | Type | Description |
|---|---|---|
| `clearcoat` | `PhysicallyBasedMaterial.Clearcoat` | Transparent highlights simulating a clear shiny coating |
| `clearcoatRoughness` | `PhysicallyBasedMaterial.ClearcoatRoughness` | How much the clearcoat scatters light |
| `clearcoatNormal` | `PhysicallyBasedMaterial.ClearcoatNormal` | Waviness/imperfections for the clearcoat layer |
| `anisotropyLevel` | `PhysicallyBasedMaterial.AnisotropyLevel` | Degree of stretched highlight reflections |
| `anisotropyAngle` | `PhysicallyBasedMaterial.AnisotropyAngle` | Orientation angle of anisotropic direction |
| `sheen` | `PhysicallyBasedMaterial.SheenColor?` | Intensity/color of fabric-like sheen |

### 1.4 Emission Properties

| Property | Type | Description |
|---|---|---|
| `emissiveColor` | `PhysicallyBasedMaterial.EmissiveColor` | Color of light the entity emits |
| `emissiveIntensity` | `Float` | Intensity multiplier for emitted light |

### 1.5 Transparency & Blending

| Property | Type | Description |
|---|---|---|
| `blending` | `PhysicallyBasedMaterial.Blending` | Transparency mode (`.opaque`, `.transparent(opacity:)`) |
| `opacityThreshold` | `Float?` | Threshold below which opacity is ignored (alpha cutout) |

### 1.6 Texture Coordinates

| Property | Type | Description |
|---|---|---|
| `textureCoordinateTransform` | `TextureCoordinateTransform` | 2D transform for primary UVs |
| `secondaryTextureCoordinateTransform` | `TextureCoordinateTransform` | 2D transform for secondary UVs |

### 1.7 Rendering Control

| Property | Type | Description |
|---|---|---|
| `faceCulling` | `FaceCulling` | Which polygon faces to cull (`.none`, `.front`, `.back`) |
| `triangleFillMode` | `TriangleFillMode` | How triangles are drawn (`.fill`, `.lines`) |
| `readsDepth` | `Bool` | Whether material reads the depth buffer |
| `writesDepth` | `Bool` | Whether material writes to the depth buffer |

### 1.8 Nested Types

**Structures** (each has `init(tint:texture:)` or `init(scale:texture:)`):
- `BaseColor` -- `init(tint: UIColor, texture: MaterialParameters.Texture?)`
- `Roughness` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `Metallic` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `Normal` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `AmbientOcclusion` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `Specular` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `Clearcoat` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `ClearcoatRoughness` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `ClearcoatNormal` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `EmissiveColor` -- `init(color: UIColor, texture: MaterialParameters.Texture?)`
- `AnisotropyLevel` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `AnisotropyAngle` -- `init(scale: Float, texture: MaterialParameters.Texture?)`
- `SheenColor` -- color of the sheen effect
- `Opacity` -- opacity definition

**Enumerations:**
- `Blending` -- `.opaque`, `.transparent(opacity:)`

**Classes:**
- `Program` -- backing shader compilation for the material

### 1.9 Code Examples

```swift
// Basic PBR material with color
var material = PhysicallyBasedMaterial()
material.baseColor = .init(tint: .blue)
material.roughness = .init(scale: 0.3)
material.metallic = .init(scale: 1.0)

// PBR with textures
let baseTexture = MaterialParameters.Texture(
    try! TextureResource.load(named: "wood_basecolor")
)
let normalTexture = MaterialParameters.Texture(
    try! TextureResource.load(named: "wood_normal")
)
var material = PhysicallyBasedMaterial()
material.baseColor = .init(tint: .white, texture: baseTexture)
material.normal = .init(scale: 1.0, texture: normalTexture)
material.roughness = .init(scale: 0.6)
material.metallic = .init(scale: 0.0)

// Emissive material (glowing)
var material = PhysicallyBasedMaterial()
material.baseColor = .init(tint: .black)
material.emissiveColor = .init(
    color: .orange,
    texture: MaterialParameters.Texture(
        try! TextureResource.load(named: "emission_map")
    )
)
material.emissiveIntensity = 2.0

// Clearcoat (car paint look)
var material = PhysicallyBasedMaterial()
material.baseColor = .init(tint: .red)
material.metallic = .init(scale: 0.8)
material.roughness = .init(scale: 0.3)
material.clearcoat = .init(scale: 1.0)
material.clearcoatRoughness = .init(scale: 0.1)

// Transparent material
var material = PhysicallyBasedMaterial()
material.baseColor = .init(tint: .init(white: 1.0, alpha: 0.5))
material.blending = .transparent(opacity: .init(scale: 0.5))
material.faceCulling = .none  // render both sides for glass

// Anisotropic (brushed metal)
var material = PhysicallyBasedMaterial()
material.baseColor = .init(tint: .gray)
material.metallic = .init(scale: 1.0)
material.roughness = .init(scale: 0.4)
material.anisotropyLevel = .init(scale: 0.8)
material.anisotropyAngle = .init(scale: 0.0)

// Apply to entity
let mesh = MeshResource.generateSphere(radius: 0.1)
let entity = ModelEntity(mesh: mesh, materials: [material])
```

---

## 7. ParticleEmitterComponent

A component that emits particles for visual effects like sparks, snow, rain,
fire, and impact effects.

### 7.1 Initializer

```swift
var particles = ParticleEmitterComponent()
```

### 7.2 Emitter Configuration Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `emitterShape` | `EmitterShape` | `.plane` | Shape of spawn region |
| `emitterShapeSize` | `SIMD3<Float>` | -- | Size of emitter shape in meters |
| `birthLocation` | `BirthLocation` | `.surface` | Where on shape particles spawn |
| `birthDirection` | `BirthDirection` | `.normal` | Initial particle direction |
| `emissionDirection` | `SIMD3<Float>` | `(0, 1, 0)` | Direction when using World/Local birth direction |
| `speed` | `Float` | `0.5` | Initial speed in m/s |
| `speedVariation` | `Float` | -- | Random offset range for speed |
| `isEmitting` | `Bool` | `true` | Enable/disable emission |
| `simulationState` | `SimulationState` | `.play` | Play, pause, or stop |
| `particlesInheritTransform` | `Bool` | -- | Whether entity transform affects particles |
| `fieldSimulationSpace` | `SimulationSpace` | -- | Local or global simulation space |
| `burstCount` | `Int` | `100` | Particles per burst |
| `burstCountVariation` | `Int` | -- | Random offset for burst count |
| `radialAmount` | `Float` | `2 * pi` | Radial sweep angle for curved shapes |
| `torusInnerRadius` | `Float` | `0.25` | Tube radius for torus shape |

### 7.3 EmitterShape Enum

| Case | Description |
|---|---|
| `.point` | Single point at origin |
| `.plane` | 2D plane aligned to X and Z axes |
| `.sphere` | Sphere centered on origin |
| `.cylinder` | Vertical cylinder along Y-axis |
| `.cone` | Cone with apex pointing up along Y-axis |
| `.box` | Axis-aligned box centered on origin |
| `.torus` | Torus oriented along Z-axis |

### 7.4 Spawn Emitter Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `spawnedEmitter` | `ParticleEmitter?` | `nil` | Secondary particles spawned from main |
| `spawnOccasion` | `SpawnOccasion` | `.onDeath` | When spawned particles are emitted |
| `spawnInheritsParentColor` | `Bool` | -- | Spawned particles inherit parent color |
| `spawnSpreadFactor` | `Float` | `0` | How much spawned particles spread |
| `spawnSpreadFactorVariation` | `Float` | -- | Random spread variation |
| `spawnVelocityFactor` | `Float` | `1` | Parent velocity inheritance factor |

### 7.5 ParticleEmitter Struct (mainEmitter / spawnedEmitter)

The `ParticleEmitter` struct controls individual particle behavior:

**Lifetime & Birth:**

| Property | Type | Default | Description |
|---|---|---|---|
| `birthRate` | `Float` | `100` | Particles emitted over emission duration |
| `birthRateVariation` | `Float` | -- | Random offset for birth rate |
| `lifeSpan` | `Double` | `1.0` | Duration (seconds) each particle lives |
| `lifeSpanVariation` | `Double` | `0.2` | Random offset for lifespan |
| `mass` | `Float` | `1.0` | Mass in grams |
| `massVariation` | `Float` | -- | Random offset for mass |

**Size & Appearance:**

| Property | Type | Default | Description |
|---|---|---|---|
| `size` | `Float` | `0.02` | Rendered size (half-extent of quad) |
| `sizeVariation` | `Float` | -- | Random offset for size |
| `sizeMultiplierAtEndOfLifespan` | `Float` | `0.1` | End-of-life size multiplier |
| `sizeMultiplierAtEndOfLifespanPower` | `Float` | -- | Size change curve (1 = linear) |
| `image` | `TextureResource?` | White circle | Custom particle texture |
| `imageSequence` | `ImageSequence?` | -- | Sprite sheet for particle animation |
| `billboardMode` | `BillboardMode` | `.billboardYAligned` | Camera-facing orientation mode |
| `stretchFactor` | `Float` | -- | Velocity-direction stretch |
| `isLightingEnabled` | `Bool` | -- | Whether particles respond to scene lighting |

**Color:**

| Property | Type | Description |
|---|---|---|
| `color` | `ParticleColor` | Particle color (constant, random, or evolving) |
| `colorEvolutionPower` | `Float` | Speed of color transition (1 = linear, <1 faster, >1 slower) |
| `opacityCurve` | `OpacityCurve` | Opacity change over lifetime (default: `.quickFadeInOut`) |

**Rotation:**

| Property | Type | Default | Description |
|---|---|---|---|
| `angle` | `Float` | `0` | Initial rotation (radians) |
| `angleVariation` | `Float` | -- | Random rotation offset |
| `angularSpeed` | `Float` | `0` | Spin rate (radians/sec) |
| `angularSpeedVariation` | `Float` | -- | Random spin offset |
| `spreadingAngle` | `Float` | `0` | Spreading cone size (radians) |

**Physics & Forces:**

| Property | Type | Default | Description |
|---|---|---|---|
| `acceleration` | `SIMD3<Float>` | -- | Constant acceleration (m/s^2), use for gravity |
| `dampingFactor` | `Float` | `0` | Velocity damping (slows particles) |
| `noiseStrength` | `Float` | `0` | Turbulence field strength |
| `noiseScale` | `Float` | `1` | Turbulence pattern scale |
| `noiseAnimationSpeed` | `Float` | `0` | How fast noise field changes |
| `attractionCenter` | `SIMD3<Float>` | `(1,1,0)` | Point particles are attracted to |
| `attractionStrength` | `Float` | `0` | Attraction force magnitude |
| `vortexDirection` | `SIMD3<Float>` | `(0,1,0)` | Vortex axis direction |
| `vortexStrength` | `Float` | `0` | Vortex force magnitude |

**Compositing:**

| Property | Type | Default | Description |
|---|---|---|---|
| `blendMode` | `BlendMode` | `.alpha` | How particles composite (`.alpha`, `.additive`) |
| `sortOrder` | `SortOrder` | `.increasingDepth` | Rendering sort order |

### 7.6 Instance Methods

```swift
// Emit a burst of particles
particles.burst()

// Restart emission
particles.restart()
// Note: must re-assign component to entity after restart()
entity.components.set(particles)
```

### 7.7 Timing

```swift
// Continuous emission
particles.timing = .repeating(warmUp: 0, emit: .init(duration: 3.0))

// Single burst
particles.timing = .once(warmUp: 0, emit: .init(duration: 0.1))
```

### 7.8 Presets

| Preset | Description |
|---|---|
| `.fireworks` | Bursts with secondary spawned particles |
| `.impact` | Radial dust from ground impact |
| `.magic` | Twinkling particles with spawn effects |
| `.rain` | Fast, semi-opaque streaks |
| `.snow` | Softly falling with noise-driven motion |
| `.sparks` | Quick, short-lived additive welding sparks |

```swift
// Use a preset as starting point
var particles = ParticleEmitterComponent.Presets.snow

// Then customize
particles.mainEmitter.birthRate = 200
particles.mainEmitter.lifeSpan = 3.0
particles.mainEmitter.size = 0.005
particles.speed = 0.3
particles.mainEmitter.color = .constant(.single(.white))
particles.emitterShapeSize = SIMD3(2.0, 0.0, 2.0)

entity.components.set(particles)
```

### 7.9 Complete Particle Example

```swift
// Custom fire particle effect
var particles = ParticleEmitterComponent()

// Emitter shape
particles.emitterShape = .sphere
particles.emitterShapeSize = SIMD3(0.05, 0.05, 0.05)
particles.birthLocation = .volume
particles.birthDirection = .normal

// Speed and direction
particles.speed = 0.2
particles.speedVariation = 0.1
particles.emissionDirection = SIMD3(0, 1, 0)

// Main emitter configuration
particles.mainEmitter.birthRate = 300
particles.mainEmitter.lifeSpan = 1.5
particles.mainEmitter.lifeSpanVariation = 0.3

// Size
particles.mainEmitter.size = 0.03
particles.mainEmitter.sizeVariation = 0.01
particles.mainEmitter.sizeMultiplierAtEndOfLifespan = 0.0

// Color evolution (orange to red to dark)
particles.mainEmitter.color = .evolving(
    start: .single(.orange),
    end: .single(.init(red: 0.2, green: 0.0, blue: 0.0, alpha: 0.0))
)
particles.mainEmitter.colorEvolutionPower = 1.5

// Forces
particles.mainEmitter.acceleration = SIMD3(0, 0.5, 0)  // upward drift
particles.mainEmitter.noiseStrength = 0.3
particles.mainEmitter.noiseScale = 2.0
particles.mainEmitter.dampingFactor = 0.1

// Rendering
particles.mainEmitter.blendMode = .additive
particles.mainEmitter.opacityCurve = .quickFadeInOut
particles.mainEmitter.isLightingEnabled = false

entity.components.set(particles)
```

---

## 9. MaterialX Support

RealityKit has adopted MaterialX, an open standard for specifying surface and
geometry shaders used across film, VFX, entertainment, and gaming.

### 9.1 Overview

- MaterialX is the shader format underlying ShaderGraph in Reality Composer Pro
- MaterialX shaders work across visionOS, iOS, iPadOS, and macOS (RealityKit 4+)
- ShaderGraphMaterial can load MaterialX data directly

### 9.2 Loading MaterialX

```swift
// From raw MaterialX data
let mtlxData: Data = try Data(contentsOf: mtlxFileURL)
var material = try await ShaderGraphMaterial(
    materialXLabel: "MyMtlxMaterial",
    data: mtlxData
)
```

### 9.3 DCC Tool Interoperability

| Tool | MaterialX Support |
|---|---|
| **Reality Composer Pro** | Native ShaderGraph editor, full MaterialX support |
| **Houdini 19.5+** | Can author MaterialX graphs inside USD files |
| **Maya 2024+** | Can author MaterialX graphs inside USD files |
| **Blender** | Limited MaterialX/USD material export (under development) |

**Workflow:**
1. Author MaterialX shaders in a DCC tool or Reality Composer Pro
2. Embed MaterialX graphs inside USD files (`.usda`, `.usdc`, `.usdz`)
3. Import USD files into Reality Composer Pro or load directly in RealityKit
4. Modify parameters at runtime via `ShaderGraphMaterial.setParameter()`

### 9.4 Supported MaterialX Features

- Standard Surface shader model
- Procedural textures (noise, patterns)
- Math and color operations
- Texture sampling
- Normal mapping
- Custom geometry modifiers
- PBR and unlit surface outputs

### 9.5 File Format Notes

- Reality Composer Pro supports MaterialX graphs embedded in USD files
- Standalone `.mtlx` files are NOT directly supported by Reality Composer Pro
- Use USD as the container format for MaterialX interop
- Apple publishes custom ShaderGraph nodes online for DCC tool integration

---

## Quick Reference: Choosing a Material Type

| Material | Lighting | Custom Shaders | visionOS | Use Case |
|---|---|---|---|---|
| `PhysicallyBasedMaterial` | PBR | No | Yes | Realistic surfaces, imported USDZ |
| `ShaderGraphMaterial` | Custom | MaterialX/ShaderGraph | Yes | Custom effects, animated materials |
| `CustomMaterial` | PBR/Unlit | Metal shaders | **No** | iOS/macOS custom rendering |
| `UnlitMaterial` | None | No | Yes | UI overlays, flat content |
| `SimpleMaterial` | Basic PBR | No | Yes | Quick prototyping |
| `VideoMaterial` | None | No | Yes | Video on surfaces |
| `OcclusionMaterial` | -- | No | Yes | Hide real-world behind virtual |

---
