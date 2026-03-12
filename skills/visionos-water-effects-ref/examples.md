# Water Effects -- Examples & Patterns

## 1. Water Surface Displacement (Geometry Modifier + Noise)

The core water effect: offset vertices of a high-density plane mesh using noise to simulate waves.

### 1.1 Basic Wave Displacement -- Node Graph

```
TextureCoordinates ──→ Multiply (× WaveScale float) ──→ Add ──→ Noise2D ──→ Combine3 (Y input) ──→ GeometryModifier (Model Position Offset)
                                                          ↑                                              ↑
                                                        Time ──────────────────────────────────────── (also connects to Outputs → Custom Geometry Modifier)
```

### 1.2 Step-by-Step Setup

1. **Create ShaderGraph Material**: Assets > Create > ShaderGraph Material (Physically Based or Unlit)
2. **Add TextureCoordinates node**: Provides UV coordinates for the mesh surface
3. **Add Multiply node**: Connect TextureCoordinates output → Multiply input A. Create a **Constant (Float)** for input B (e.g., `2.0`) to control wave scale. **Promote** this input as `WaveScale`
4. **Add Time node**: Outputs elapsed time as a float for animation
5. **Add Multiply node (for speed)**: Connect Time → Multiply input A. Create a **Constant (Float)** for input B (e.g., `0.5`) to control wave speed. **Promote** as `WaveSpeed`
6. **Add Add node**: Connect scaled TextureCoordinates → input A, scaled Time → input B. This makes UVs scroll over time
7. **Add Noise2D node** (or WorleyNoise2D / FractalNoise3D): Connect Add output → Texcoord input
8. **Add Multiply node (amplitude)**: Connect Noise output → input A. Create a **Constant (Float)** for input B (e.g., `0.05`) to control wave height. **Promote** as `WaveAmplitude`
9. **Add Combine3 node**: Connect amplitude-scaled noise → Y input. Leave X and Z at 0. This creates a vertical offset vector
10. **Connect to GeometryModifier**: Combine3 output → GeometryModifier → Model Position Offset
11. **Connect GeometryModifier** → Outputs node → Custom Geometry Modifier

### 1.3 Critical Requirements

- **High-poly mesh required**: The plane mesh MUST have high vertex density (e.g., 64x64 or 128x128 subdivisions). Vertex displacement only moves existing vertices -- low-poly planes produce blocky waves
- **Mesh creation**: Use a subdivided plane from Blender/Maya, or generate programmatically with `MeshResource.generate()`
- **Normal correction needed**: After displacing vertices, normals become incorrect. See Section 4 for correction techniques

### 1.4 Promoted Parameters for Runtime Control (Swift)

```swift
// Load the water material
var waterMaterial = try await ShaderGraphMaterial(
    named: "/Root/WaterMaterial",
    from: "WaterScene.usda",
    in: realityKitContentBundle
)

// Adjust wave parameters at runtime
try waterMaterial.setParameter(name: "WaveScale", value: .float(3.0))
try waterMaterial.setParameter(name: "WaveSpeed", value: .float(0.3))
try waterMaterial.setParameter(name: "WaveAmplitude", value: .float(0.08))

// Apply to entity
waterPlane.model?.materials = [waterMaterial]
```

---

## 2. Layered Waves (Multiple Noise Frequencies)

Single-noise water looks artificial. Layer multiple noise frequencies for realistic results.

### 2.1 Dual-Layer Wave -- Node Graph

```
Layer 1 (large waves):
TextureCoordinates → Multiply (× 1.0) → Add ← Time × 0.3 → FractalNoise3D → Multiply (× 0.06)  ─┐
                                                                                                      ├→ Add → Combine3 (Y) → GeometryModifier
Layer 2 (small ripples):                                                                              │
TextureCoordinates → Multiply (× 4.0) → Add ← Time × 0.8 → Noise2D → Multiply (× 0.01) ───────────┘
```

### 2.2 Setup Notes

- **Layer 1**: Low frequency (scale ~1.0), slow speed (~0.3), high amplitude (~0.06) -- large swells
- **Layer 2**: High frequency (scale ~4.0), fast speed (~0.8), low amplitude (~0.01) -- surface ripples
- **Layer 3 (optional)**: Medium frequency for mid-range detail
- Add the outputs of all layers before feeding into Combine3

### 2.3 Gerstner Waves (Advanced)

For ocean-like waves with realistic peaks and troughs, use Gerstner wave math instead of noise:

```
// Gerstner wave formula (per wave component):
// x_offset = (Q * A) * direction.x * cos(dot(frequency * direction, position) + phase * time)
// y_offset = A * sin(dot(frequency * direction, position) + phase * time)

// In ShaderGraph, build with:
// DotProduct, Multiply, Add (with Time), Sin/Cos, Combine3
```

**Node chain for one Gerstner component:**
```
Position → Separate3 (get XZ) → Combine2 → DotProduct ← Direction (Constant Vector2)
                                                ↓
                                          Multiply (× Frequency)
                                                ↓
                                          Add ← Time × Phase
                                                ↓
                                    ┌──── Sin (→ Y offset × Amplitude)
                                    └──── Cos (→ X,Z offset × Q × Amplitude × Direction)
                                                ↓
                                          Combine3 → Add (accumulate waves) → GeometryModifier
```

Layer 3-5 Gerstner components with different directions, frequencies, and amplitudes for realistic ocean.

---

## 3. Water Caustics (WorleyNoise Animation)

Caustics are the light patterns seen on surfaces beneath water. WorleyNoise creates organic cellular patterns ideal for this.

### 3.1 Caustics -- Node Graph

```
TextureCoordinates → Add ← Time × 0.2 → WorleyNoise2D ──→ Multiply (× Intensity) ──→ Add ──→ Emissive Color (Outputs)
                                                                                        ↑
                                                              Base Water Color (Constant Color) ─┘
```

### 3.2 Step-by-Step Setup

1. **Add TextureCoordinates** node
2. **Add Time** node → **Multiply** by speed constant (e.g., `0.2`)
3. **Add Add** node: TextureCoordinates + scaled Time
4. **Add WorleyNoise2D** node: Connect scrolling UVs → Texcoord input
5. **Add Multiply** node: WorleyNoise output × intensity float (e.g., `0.5`). **Promote** as `CausticIntensity`
6. **Add Constant Color** node for base water color (e.g., teal `#00808080`). **Promote** as `WaterColor`
7. **Add Add** node: Base color + caustic pattern
8. Connect to **Outputs** node → Emissive Color (for glow) or Diffuse Color

### 3.3 Dual-Layer Caustics (More Realistic)

Layer two WorleyNoise patterns moving in different directions:

```
Layer A: TextureCoordinates → Add ← Time × (0.15, 0.1)  → WorleyNoise2D ─┐
                                                                            ├→ Multiply → Caustic pattern
Layer B: TextureCoordinates → Add ← Time × (-0.1, 0.15) → WorleyNoise2D ─┘
```

Use different scroll directions by replacing the scalar Time addition with a **Combine2** node that has different time multipliers for U and V.

---

## 4. Normal Correction After Wave Displacement

Displaced vertices need corrected normals for proper lighting. Two approaches:

### 4.1 Approach A: Derivative-Based (Procedural)

Sample the noise function at 3 nearby points to compute the surface gradient:

```
// Sample height at 3 points: center, +U offset, +V offset
NoiseAt(UV)          → height_center
NoiseAt(UV + (ε, 0)) → height_u
NoiseAt(UV + (0, ε)) → height_v

// Compute tangent vectors
tangent   = normalize(float3(ε, height_u - height_center, 0))
bitangent = normalize(float3(0, height_v - height_center, ε))

// Cross product for corrected normal
normal = normalize(cross(bitangent, tangent))
```

**Node graph:**
```
UV → Noise2D → height_center
UV + (0.01, 0) → Noise2D → height_u
UV + (0, 0.01) → Noise2D → height_v

Subtract(height_u, height_center) → tangent_y
Subtract(height_v, height_center) → bitangent_y

Combine3(ε, tangent_y, 0) → Normalize → tangent
Combine3(0, bitangent_y, ε) → Normalize → bitangent

CrossProduct(bitangent, tangent) → Normalize → GeometryModifier (Normal)
```

### 4.2 Approach B: Precomputed Normal Map

Use a normal map texture that matches the noise pattern:
1. Bake the noise as a height map in external tool
2. Convert height map to normal map
3. Sample normal map with same scrolling UVs as displacement
4. Connect to Surface outputs → Normal

**Less flexible** (can't change noise params at runtime) but cheaper.

---

## 5. Flowing River / UV-Scrolling Water

For flat water surfaces (rivers, pools) that don't need vertex displacement.

### 5.1 Basic UV-Scroll -- Node Graph

```
TextureCoordinates → Add ← Combine2(Time × SpeedU, Time × SpeedV) → Image (water texture) → Diffuse Color
                                                                    → Image (water normal map) → Normal
```

### 5.2 Step-by-Step Setup

1. **Add TextureCoordinates** node
2. **Add Time** node
3. **Add two Multiply nodes**: Time × SpeedU, Time × SpeedV (promote both)
4. **Add Combine2** node: Combine the two speed-scaled times into a 2D offset
5. **Add Add** node: TextureCoordinates + Combine2 offset
6. **Add Image** node (Tiled Image): Load water diffuse texture. Connect scrolling UVs → UV input
7. **Add Image** node: Load water normal map texture. Connect same scrolling UVs → UV input
8. Connect diffuse → **Outputs** → Diffuse Color
9. Connect normal → **Outputs** → Normal

### 5.3 Dual-Direction Scroll (More Realistic)

Scroll two texture layers in different directions and blend:

```
Layer A: UV + Time × (0.1, 0.05)  → Image_A (water normal) ─┐
                                                               ├→ Mix (0.5) → Normal output
Layer B: UV + Time × (-0.07, 0.1) → Image_B (water normal) ──┘
```

This creates a more organic, non-directional ripple pattern.

---

## 6. Water Fog (Depth-Based)

Fog that intensifies with water depth for underwater scenes or looking into water.

### 6.1 Depth Fog -- Node Graph

```
Position (Object space, Y component) → Remap (water surface Y → bottom Y → 0..1) → Mix(ShallowColor, DeepColor) → Diffuse Color
                                                                                   → Mix(ShallowOpacity, DeepOpacity) → Opacity
```

### 6.2 Setup

1. **Add Position** node (Object space)
2. **Add Separate3** node: Extract Y component (depth)
3. **Add Remap** node: Map Y from surface level to bottom level into 0..1 range
4. **Add Mix** node: Blend ShallowColor ↔ DeepColor based on remapped depth. **Promote** both colors
5. **Add second Mix** node: Blend ShallowOpacity ↔ DeepOpacity. **Promote** both values
6. Connect color Mix → Diffuse Color, opacity Mix → Opacity
7. Set material **Surface** type to **Transparent** in Outputs node

---

## 7. Water Transparency & Refraction

### 7.1 Basic Transparent Water

In the Outputs node (PBR Surface):
- Set **Alpha Mode** to Transparent
- Set **Opacity** to a value < 1.0 (e.g., 0.7). Promote as `WaterOpacity`
- Set **Base Color** to water tint color
- Increase **Metallic** slightly (0.0-0.1) for reflections
- Set **Roughness** low (0.05-0.15) for glossy surface

### 7.2 Refraction Effect

Use the **Refract** node to bend view rays through the water surface:

```
ViewDirection → Refract ← Normal, IOR (1.33 for water) → sample environment/texture → Emissive Color
```

**Note:** Full refraction requires reading the scene behind the water. On visionOS, true screen-space refraction is limited. Approximate with:
- Distorted environment map sampling
- Blurred texture underneath with UV offset from normal map

### 7.3 Fresnel Edge Glow

Add transparency variation based on viewing angle (more opaque at grazing angles):

```
Normal → DotProduct ← ViewDirection → OneMinus → Power (× 2.0) → Mix(EdgeOpacity, CenterOpacity) → Opacity
```

---

## 8. Foam & Edge Detection

### 8.1 Shore Foam with Depth

```
// Object-space Y position near water surface creates foam band
Position (Y) → Subtract ← WaterSurfaceY → Abs → Remap (0..FoamWidth → 1..0) → Clamp → Mix(WaterColor, FoamColor) → Diffuse Color
```

### 8.2 Wave Crest Foam

Use the displacement height to add foam on wave peaks:

```
NoiseOutput (from wave displacement) → Remap (FoamThreshold..1 → 0..1) → Clamp → Mix(WaterColor, White) → Diffuse Color
```

**Promote** `FoamThreshold` for runtime control.

---

## 9. Complete Water Material Recipe

Combining displacement, caustics, transparency, and coloring into one material.

### 9.1 Full Node Graph Overview

```
┌─ GEOMETRY MODIFIER ──────────────────────────────────────────────────────────┐
│                                                                               │
│  TextureCoords → Scale → Add ← Time×Speed → FractalNoise3D → ×Amplitude     │
│                                             → Noise2D (ripple) → ×Amplitude  │
│                                                                               │
│  Sum of noise layers → Combine3(Y) → GeometryModifier → Model Position Offset│
│  Derivative normals → GeometryModifier → Normal                               │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘

┌─ SURFACE SHADER ─────────────────────────────────────────────────────────────┐
│                                                                               │
│  Wave height → Remap → Mix(ShallowColor, DeepColor) → Base Color             │
│  Fresnel → Opacity                                                            │
│  Low Roughness (0.05) → Roughness                                             │
│  WorleyNoise (scrolling) → ×CausticIntensity → Emissive Color               │
│  Wave height > FoamThreshold → Mix with White → added to Base Color           │
│                                                                               │
│  Alpha Mode: Transparent                                                      │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘
```

### 9.2 Promoted Parameters Summary

See [API Reference -- Promoted Parameters](api-reference.md#2-promoted-parameters-water-material) for the full table of 12 promotable parameters with types, defaults, and descriptions.

### 9.3 Swift Integration -- Complete Example

```swift
import RealityKit
import RealityKitContent

struct WaterView: View {
    @State private var waterEntity: Entity?

    var body: some View {
        RealityView { content in
            // Load water scene from Reality Composer Pro
            let scene = try await Entity(
                named: "WaterScene",
                in: realityKitContentBundle
            )
            content.add(scene)

            // Find and configure the water plane
            if let water = scene.findEntity(named: "WaterPlane") {
                waterEntity = water
                configureWater(water)
            }
        }
    }

    func configureWater(_ entity: Entity) {
        guard var material = entity.components[ModelComponent.self]?
            .materials.first as? ShaderGraphMaterial else { return }

        // Runtime parameter adjustment
        try? material.setParameter(name: "WaveSpeed", value: .float(0.4))
        try? material.setParameter(name: "WaveAmplitude", value: .float(0.06))
        try? material.setParameter(name: "ShallowColor", value: .color(
            .init(red: 0.0, green: 0.6, blue: 0.7, alpha: 1.0)
        ))
        try? material.setParameter(name: "DeepColor", value: .color(
            .init(red: 0.0, green: 0.1, blue: 0.3, alpha: 1.0)
        ))
        try? material.setParameter(name: "WaterOpacity", value: .float(0.8))

        entity.components[ModelComponent.self]?.materials = [material]
    }
}
```

### 9.4 Animating Parameters Over Time

```swift
// Use TimelineView for per-frame parameter animation
TimelineView(.animation) { timeline in
    RealityView { content in
        // setup...
    } update: { content in
        let time = timeline.date.timeIntervalSinceReferenceDate

        guard let water = content.entities.first?.findEntity(named: "WaterPlane"),
              var material = water.components[ModelComponent.self]?
                  .materials.first as? ShaderGraphMaterial else { return }

        // Animate caustic intensity with time
        let causticPulse = Float(0.2 + 0.1 * sin(time * 0.5))
        try? material.setParameter(name: "CausticIntensity", value: .float(causticPulse))

        water.components[ModelComponent.self]?.materials = [material]
    }
}
```

---

## 10. Additional Reference

For noise node tables, ShaderGraph core node signatures, PBR surface settings, Gerstner wave formulas, common issues & solutions, and external resources, see [API Reference](api-reference.md).
