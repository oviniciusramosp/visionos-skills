# Water Effects -- API Reference

## 1. ShaderGraphMaterial (Water Usage)

Load and configure water materials built in Reality Composer Pro.

### 1.1 Loading

```swift
var waterMaterial = try await ShaderGraphMaterial(
    named: "/Root/WaterMaterial",
    from: "WaterScene.usda",
    in: realityKitContentBundle
)
```

### 1.2 Setting Parameters at Runtime

```swift
try material.setParameter(name: String, value: MaterialParameters.Value)
```

**Value constructors:**

| Value Type | Constructor | Example |
|---|---|---|
| Float | `.float(Float)` | `.float(0.3)` |
| Color | `.color(CGColor)` | `.color(.init(red: 0.0, green: 0.6, blue: 0.7, alpha: 1.0))` |

### 1.3 Applying to Entity

```swift
entity.components[ModelComponent.self]?.materials = [material]
```

---

## 2. Promoted Parameters (Water Material)

Parameters promoted in the ShaderGraph become controllable from Swift via `setParameter(name:value:)`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `WaveScale` | Float | 2.0 | Noise UV frequency multiplier |
| `WaveSpeed` | Float | 0.3 | Time multiplier for wave animation |
| `WaveAmplitude` | Float | 0.05 | Vertical displacement strength |
| `RippleScale` | Float | 5.0 | Secondary ripple frequency |
| `RippleSpeed` | Float | 0.8 | Secondary ripple animation speed |
| `RippleAmplitude` | Float | 0.008 | Secondary ripple height |
| `ShallowColor` | Color | Light teal | Water color at surface |
| `DeepColor` | Color | Dark blue | Water color at depth |
| `WaterOpacity` | Float | 0.75 | Base transparency |
| `Roughness` | Float | 0.05 | Surface glossiness |
| `CausticIntensity` | Float | 0.3 | Brightness of caustic pattern |
| `FoamThreshold` | Float | 0.7 | Height threshold for foam |

---

## 3. ShaderGraph Noise Nodes (Water-Relevant)

| Node | Dimensions | Best For | Key Inputs |
|---|---|---|---|
| **Noise2D** | 2D | Basic wave patterns | Texcoord (Vector2) |
| **WorleyNoise2D** | 2D | Caustics, cellular patterns | Texcoord (Vector2) |
| **CellularNoise2D** | 2D | Voronoi-like caustics | Texcoord (Vector2) |
| **FractalNoise3D** | 3D | Organic wave displacement | Position (Vector3) |
| **PerlinNoise3D** | 3D | Smooth wave displacement | Position (Vector3) |
| **Noise3D** | 3D | General 3D noise | Position (Vector3) |

### 3.1 Usage Notes

- **FractalNoise3D** has built-in octave layering -- use its `Octaves` parameter instead of manually layering Noise2D
- **WorleyNoise2D** produces values that are high in cell centers and low at edges -- invert for caustics that glow at cell boundaries
- For 3D noise nodes, use **Position (Object space)** instead of TextureCoordinates for seamless 3D animation
- Multiply noise texcoord by different values in X vs Y (via Separate2 -> Multiply -> Combine2) to stretch waves in one direction

---

## 4. ShaderGraph Core Nodes (Water Patterns)

### 4.1 Geometry & Coordinate Nodes

| Node | Output | Usage in Water |
|---|---|---|
| **TextureCoordinates** | Vector2 (UV) | Base input for noise and texture sampling |
| **Position** | Vector3 (object/world space) | Depth-based fog, 3D noise input |
| **Time** | Float (elapsed seconds) | Drives all animation (waves, caustics, scrolling) |
| **GeometryModifier** | -- | Receives Model Position Offset and Normal for vertex displacement |

### 4.2 Math & Vector Nodes

| Node | Signature | Usage in Water |
|---|---|---|
| **Combine2** | (Float, Float) -> Vector2 | Build 2D scroll direction from separate U/V speeds |
| **Combine3** | (Float, Float, Float) -> Vector3 | Build displacement vector (0, Y_offset, 0) |
| **Separate2** | Vector2 -> (Float, Float) | Extract U/V components for independent scaling |
| **Separate3** | Vector3 -> (Float, Float, Float) | Extract Y for depth, XZ for direction |
| **DotProduct** | (VectorN, VectorN) -> Float | Gerstner wave direction projection |
| **CrossProduct** | (Vector3, Vector3) -> Vector3 | Normal correction from tangent/bitangent |
| **Normalize** | VectorN -> VectorN | Normalize corrected normals and tangents |
| **Remap** | Float -> Float (remapped range) | Map depth/height to color/opacity blend factor |
| **Clamp** | Float -> Float (clamped) | Constrain blend factors to 0..1 |
| **Mix** | (A, B, Factor) -> blended | Blend colors (shallow/deep), opacity, foam |
| **Add** | (A, B) -> A+B | Offset UVs by time, layer noise outputs |
| **Multiply** | (A, B) -> A*B | Scale time (speed), scale noise (amplitude) |
| **Subtract** | (A, B) -> A-B | Derivative normal computation |
| **Sin / Cos** | Float -> Float | Gerstner wave components |
| **Power** | (Base, Exp) -> Float | Fresnel falloff shaping |
| **OneMinus** | Float -> 1-Float | Invert dot product for Fresnel |
| **Abs** | Float -> |Float| | Distance from water surface for foam |

### 4.3 Surface Output Properties

| Output Slot | Type | Water Usage |
|---|---|---|
| **Base Color** (Diffuse Color) | Color | Depth-blended water color + foam |
| **Emissive Color** | Color | Caustic glow pattern |
| **Normal** | Vector3 | Corrected normals, animated normal maps |
| **Opacity** | Float | Fresnel-based transparency |
| **Roughness** | Float | Low values (0.05-0.15) for glossy water |
| **Metallic** | Float | Slight (0.0-0.1) for reflections |
| **Alpha Mode** | Enum | Must be set to **Transparent** |
| **Custom Geometry Modifier** | -- | Receives GeometryModifier output for wave displacement |

---

## 5. PBR Surface Settings for Water

| Property | Recommended Value | Notes |
|---|---|---|
| Alpha Mode | Transparent | Required for see-through water |
| Opacity | 0.7 - 0.85 | Promote as `WaterOpacity` |
| Roughness | 0.05 - 0.15 | Low = glossy reflective surface |
| Metallic | 0.0 - 0.1 | Slight metallic adds reflections |
| IOR (Refract node) | 1.33 | Physical index of refraction for water |

---

## 6. Gerstner Wave Formulas

Per-wave component displacement:

```
x_offset = (Q * A) * direction.x * cos(dot(frequency * direction, position) + phase * time)
y_offset = A * sin(dot(frequency * direction, position) + phase * time)
```

Where:
- **Q**: Steepness parameter (0 = sinusoidal, 1 = sharp crests)
- **A**: Amplitude
- **direction**: Normalized 2D wave travel direction
- **frequency**: Wave frequency
- **phase**: Phase speed

Layer 3-5 components with different directions, frequencies, and amplitudes for realistic ocean.

---

## 7. Common Issues & Solutions

| Issue | Cause | Solution |
|---|---|---|
| Blocky/faceted waves | Low vertex count on plane | Use 64x64+ subdivided plane mesh |
| Lighting looks flat after displacement | Normals not corrected | Apply derivative-based normal correction (see examples.md Section 4) |
| Water appears opaque | Alpha Mode not set | Set Outputs -> Alpha Mode to Transparent |
| Caustics too bright/dark | Intensity not tuned | Promote CausticIntensity, adjust 0.1-0.5 range |
| Waves too fast/slow | Time multiplier wrong | Promote WaveSpeed, typical range 0.1-1.0 |
| Seams visible on tiled water | UV discontinuities | Use 3D noise (FractalNoise3D) instead of 2D |
| Material not updating from Swift | Wrong parameter name | Check exact promoted parameter name in RCP inspector |
| GeometryModifier has no effect | Not connected to Outputs | Connect GeometryModifier -> Outputs -> Custom Geometry Modifier |

---

## 8. Reference Projects & Resources

| Resource | Description | URL |
|---|---|---|
| SGMExamples (ynagatomo) | 25+ ShaderGraph examples including wave caustics (#11), water fog (#12), flowing river (#19) | [GitHub](https://github.com/ynagatomo/SGMExamples) |
| RCP Guide | Complete node reference for Reality Composer Pro ShaderGraph | [rcpguide.com](https://rcpguide.com/) |
| WWDC23-10202 | "Explore materials in Reality Composer Pro" -- water ripple animation demo | [Apple](https://developer.apple.com/videos/play/wwdc2023/10202/) |
| ShaderGraphCoder | Write RealityKit shader graphs in Swift (alternative to RCP) | [GitHub](https://github.com/praeclarum/ShaderGraphCoder) |
| Apple Forums: Sea Water | Community discussion on water displacement setup | [Forums](https://developer.apple.com/forums/thread/763740) |
| Apple Forums: Vertex Noise | Discussion on per-vertex noise animation | [Forums](https://developer.apple.com/forums/thread/747793) |
