---
name: visionos-materials-ref
description: >
  Comprehensive API reference for RealityKit materials, shaders, particles, and
  lighting on visionOS. Covers PhysicallyBasedMaterial, ShaderGraphMaterial,
  CustomMaterial, UnlitMaterial, SimpleMaterial, VideoMaterial, OcclusionMaterial,
  ParticleEmitterComponent, Image-Based Lighting (IBL), MaterialX support,
  procedural/dynamic textures (TextureResource.DrawableQueue, LowLevelTexture,
  Metal per-frame texture updates, drawable.presentOnSceneUpdate), ShaderGraph recipes
  (Fresnel outline effect, vertex displacement with Geometry Modifier, normal correction
  after displacement, 3D stroke/outline effect, animated outlines).
  Image-Based Lighting (ImageBasedLightComponent, ImageBasedLightReceiverComponent, EnvironmentResource),
  GroundingShadowComponent, tone mapping control (applyPostProcessToneMap), rasterization rate maps,
  dynamic content scaling (CALayer.wantsDynamicContentScaling), performance optimization patterns
  (thermal adaptation, RealityKit Trace, asset pre-creation with isEnabled).
  visionOS 26: EnvironmentBlendingComponent (environment occlusion), MeshInstancesComponent
  (efficient instanced rendering), AVIF texture format support.
  ShaderGraph complete node taxonomy (16 categories, 222+ nodes), video reflection nodes
  (Reflection Specular, Reflection Diffuse, emitter UV, attenuation UV, ComputeDiffuseReflectionUVs).
  Activate when working with RealityKit rendering, materials, textures, shaders,
  particles, lighting, procedural textures, dynamic texture updates, fresnel effects,
  vertex displacement, geometry modifiers, or outline effects on visionOS / Apple Vision Pro.
user-invocable: true
---

# RealityKit Materials, Shaders, Particles & Lighting -- API Reference

Platform availability summary:
- **PhysicallyBasedMaterial**: iOS 15.0+, macOS 12.0+, visionOS 1.0+
- **ShaderGraphMaterial**: iOS 18.0+, macOS 15.0+, visionOS 1.0+
- **CustomMaterial**: iOS 15.0+, macOS 12.0+ (NOT available on visionOS)
- **UnlitMaterial**: iOS 13.0+, macOS 10.15+, visionOS 1.0+
- **SimpleMaterial**: iOS 13.0+, macOS 10.15+, visionOS 1.0+
- **VideoMaterial**: iOS 15.0+, macOS 12.0+, visionOS 1.0+
- **ParticleEmitterComponent**: iOS 18.0+, macOS 15.0+, visionOS 1.0+
- **ImageBasedLightComponent**: iOS 18.0+, macOS 15.0+, visionOS 1.0+

All material types conform to the `Material` protocol.

---


---

## 2. ShaderGraph Complete Node Taxonomy

Source: [ShaderGraph](https://developer.apple.com/documentation/shadergraph)

Platform: iOS 17.0+, macOS 15.0+, visionOS 1.0+, tvOS 26.0+

ShaderGraph is a node-based material editor in Reality Composer Pro. Conforms to **MaterialX 1.38**.

### 2.1 Surface Output Types

| Output Node | Description |
|-------------|-------------|
| **PBR Surface** | Physically based: baseColor, roughness, metallic, normal, emissive, opacity, clearcoat, AO, specular |
| **Unlit Surface** | No lighting: color, opacity, point size |
| **Occlusion Surface** | Non-shadow-receiving occlusion |
| **Shadow Receiving Occlusion** | Occlusion with dynamic lighting |
| **Geometry Modifier** | Vertex manipulation: model position offset, color, normal, UV0, UV1 |

### 2.2 All 16 Node Categories (222+ nodes)

| Category | Count | Key Nodes |
|----------|-------|-----------|
| **RealityKit** | 66 | PBR/Unlit/Occlusion Surfaces, Camera Index Switch, Hover State, Environment Radiance, Blurred Background, View Direction, all texture samplers (2D/3D/Cube/Array with LOD/Gradient/Pixel/Read variants), Reflection Specular, Reflection Diffuse, Screen Space Derivatives |
| **Math** | 66 | Arithmetic, trig (+Pi variants), hyperbolic, exp/log, sqrt, vector ops (dot/cross/normalize/magnitude), matrix ops (transpose/determinant/invert), Rotate 2D/3D, Normal Map Decode, Distance, Fused Multiply-Add |
| **Procedural** | 20 | Float/Half/Int constants, Vector2-4, Color3/4, Matrix2-4, Boolean, String, Image File |
| **Compositing** | 18 | Premultiply/Unpremultiply, Additive/Subtractive Mix, Burn, Dodge, Screen, Overlay, Over/In/Out/Mask/Matte, Inside/Outside, Mix, Disjoint Over, Difference |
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

## 3. Video Reflection Nodes (visionOS 2.0+)

Source: [Enabling video reflections in an immersive environment](https://developer.apple.com/documentation/visionOS/enabling-video-reflections-in-an-immersive-environment)

### 3.1 Reflection Specular (RealityKit)

External ID: `Shader_ND_realitykit_light_spill_specular`

Direct mirror-like reflection of video content onto glossy surfaces (metals, water).

| Input | Type |
|-------|------|
| Reflection Origin | Vector3f |
| Unreflected Direction | Vector3f |
| Normal | Vector3f |
| Antialiasing Strength | Vector2f |

**Output:** `Color4` (RGB = reflected color, Alpha = blend factor)

### 3.2 Reflection Diffuse (RealityKit)

External ID: `Shader_ND_realitykit_light_spill_diffuse`

Soft scattered reflection for rough surfaces (concrete, wood floors).

| Input | Type |
|-------|------|
| Emitter UV | Vector2f |
| Attenuation UV | Vector2f |
| Attenuation Map | AssetPath |

**Output:** `Color4`

**Emitter UV computation:** Sample random points on the docking region, weight by distance and angle to each mesh vertex, average weighted UV values. Use Apple's **ComputeDiffuseReflectionUVs** Python script.

**Attenuation UV computation:** Top-down projection of attenuation texture onto geometry, defined by uStart/uEnd/vStart/vEnd values.

**Best practice:** Use `.exr` format for attenuation textures to reduce banding artifacts.

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
