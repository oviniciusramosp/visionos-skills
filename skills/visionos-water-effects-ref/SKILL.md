---
name: visionos-water-effects-ref
description: >
  Reference for creating water materials and effects in Reality Composer Pro ShaderGraph
  for visionOS. Covers water surface displacement with Geometry Modifier (noise-driven
  vertex offset, Gerstner waves, wave layering), water caustics with WorleyNoise,
  UV-scrolling river/flow animation, water fog depth-based effects, normal correction
  after displacement, water transparency/refraction, animated normal maps for ripples,
  procedural noise nodes (Noise2D, WorleyNoise2D, FractalNoise3D, CellularNoise2D,
  PerlinNoise3D), Time-based animation, TextureCoordinates scrolling, Combine3 vector
  construction, water coloring with depth gradient, foam/edge detection, promoted
  parameters for runtime Swift control of wave speed/amplitude/color.
  Activate when creating water, ocean, sea, river, lake, pond, pool, wave, ripple,
  caustic, flow, or aquatic materials/effects in Reality Composer Pro or RealityKit
  ShaderGraph on visionOS / Apple Vision Pro.
user-invocable: true
---

# Water Effects in Reality Composer Pro -- Reference

Platform: visionOS 1.0+
Tool: Reality Composer Pro (Xcode bundled)
Material System: ShaderGraphMaterial (MaterialX-based)

---

## Supporting Reference Files

- See [API Reference](api-reference.md) for node tables, promoted parameters, PBR settings, Gerstner formulas, and troubleshooting
- See [Examples](examples.md) for complete node graphs, step-by-step recipes, and Swift integration code
