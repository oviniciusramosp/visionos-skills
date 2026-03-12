---
name: visionos-lights-cameras-ref
description: >
  Complete API reference for RealityKit lights, cameras, and shadows on visionOS.
  Covers PointLightComponent, DirectionalLightComponent, SpotLightComponent,
  PerspectiveCameraComponent, OrthographicCameraComponent,
  GroundingShadowComponent, DynamicLightShadowComponent,
  VirtualEnvironmentProbeComponent, EnvironmentLightingConfigurationComponent,
  ImageBasedLightComponent, ImageBasedLightReceiverComponent, EnvironmentResource,
  RealityRenderer for Metal pipeline integration.
  Activate when working with lighting, shadows, cameras, IBL, environment probes,
  or custom rendering pipelines in RealityKit on visionOS.
user-invocable: true
---

# RealityKit Lights, Cameras & Shadows -- visionOS Reference

## Lighting System Overview

RealityKit provides four categories of lighting:

### 1. Direct Lights (Dynamic)
- **PointLightComponent** -- Omnidirectional light emitting from a point. Intensity in lumens. Strength depends on `intensity` + `attenuationRadius`. Default values approximate high-power streetlights/outdoor floodlights.
- **DirectionalLightComponent** -- Infinite parallel rays in entity's forward direction `[0, 0, -1]`. Position does not matter, only orientation. Intensity in lux (lumen/m^2). Value of `10_000` approximates ambient daylight.
- **SpotLightComponent** -- Cone-shaped illumination along entity's negative z-axis `[0, 0, -1]`. Full intensity between 0 and `innerAngleInDegrees`, attenuated between inner and outer angles, zero beyond outer angle. Intensity in lumens.

### 2. Image-Based Lighting (IBL)
- **ImageBasedLightComponent** -- Applies environment lighting from an `EnvironmentResource`. Supports single source, blending between two sources, or none.
- **ImageBasedLightReceiverComponent** -- Designates an entity to receive IBL from a specific IBL entity.

### 3. Environment Lighting
- **VirtualEnvironmentProbeComponent** -- Provides precalculated indirect lighting from `EnvironmentResource` in fully virtual environments. On visionOS, ARKit automatically provides environment lighting in shared space.
- **EnvironmentLightingConfigurationComponent** -- Scales the environment lighting contribution. Weight of `0.0` = no environment light. Affects entity and all descendants.
- **EnvironmentResource** -- Contains background (skybox) and lighting data. Loaded from `.skybox` folders containing equirectangular images (.png, .jpg, .exr, .hdr).

### 4. Shadows
- **GroundingShadowComponent** -- Simulates a light directly above an entity. Independent of actual light sources. Must be added per-entity (not hierarchical). Requires `ModelComponent`. Available visionOS 1.0+.
- **DynamicLightShadowComponent** -- Controls whether entity casts shadows from dynamic (virtual) lights. Shadows cast on virtual objects only, not physical. Must be added per-entity. Available visionOS 2.0+.
- **DirectionalLightComponent.Shadow** -- Shadow configuration for directional lights. Configurable projection type, depth bias, cull mode.
- **SpotLightComponent.Shadow** -- Shadow configuration for spotlights. Configurable clipping planes, depth bias, cull mode.

## Camera System

Cameras define the rendering point of view. In AR mode, RealityKit manages the camera automatically based on device position/orientation. In non-AR mode, you control the camera by adding an entity with a camera component and adjusting its `Transform`.

### Camera Types
- **PerspectiveCameraComponent** -- Simulates real camera/human vision with perspective depth (far objects appear smaller). Configure near/far planes and field of view. Camera looks along entity's negative z-axis. Available iOS 13.0+, visionOS 1.0+.
- **OrthographicCameraComponent** -- No perspective depth (far objects same size as near). Configure near/far planes and scale. Available iOS 18.0+, visionOS 2.0+.
- **ProjectiveTransformCameraComponent** -- Custom projection matrix (`float4x4`). Supports symmetric perspective, orthographic, and reverse depth matrices. Available iOS 18.0+, visionOS 2.0+.

### Camera Orientation
All camera types point along the entity's negative z-axis. Use `entity.look(at:from:relativeTo:)` or set `entity.orientation` to aim the camera.

## Rendering Utilities

- **OpacityComponent** -- Controls entity and descendant opacity (multiplicative). Nested opacity components multiply. Available visionOS 1.0+.
- **ModelSortGroupComponent** -- Controls rendering draw order within a group. Lower `order` values draw first. Available visionOS 1.0+.
- **AdaptiveResolutionComponent** -- Read-only `pixelsPerMeter` to optimize content based on viewing distance. Binned for privacy. Available visionOS 1.0+.
- **ModelDebugOptionsComponent** -- Isolates rendering stages (normals, roughness, lighting diffuse, etc.) for debugging. Available visionOS 1.0+.
- **BillboardComponent** -- Auto-orients entity's z-axis toward active camera. `blendFactor` controls rotation degree. Available visionOS 2.0+.
- **RealityRenderer** -- Integrates RealityKit rendering into existing Metal pipelines. Provides `activeCamera`, `cameraSettings`, `lighting`, and EDR support.

## Performance Guidelines

- Shadows are GPU-expensive; disable or scale back when GPU-limited
- Environmental texturing is disableable for performance
- Each frame has a 16.6ms budget (60fps target) for main thread + render thread + GPU
- Use `AdaptiveResolutionComponent.pixelsPerMeter` to reduce complexity for distant objects
- Use `ModelDebugOptionsComponent` to isolate rendering bottlenecks
- Test on all target devices; detect GPU hardware at runtime for code path selection

## Key Patterns

1. **Light direction**: Change using `entity.orientation` or `entity.look(at:from:upVector:relativeTo:)`
2. **Enable shadows**: Add the corresponding `.Shadow` component alongside the light component
3. **IBL setup**: Create `ImageBasedLightComponent` on one entity, then add `ImageBasedLightReceiverComponent(imageBasedLight: iblEntity)` on receiving entities
4. **Environment probes**: Load `EnvironmentResource`, create `VirtualEnvironmentProbeComponent.Probe`, set as `.single(probe)` source
5. **Camera setup**: Create entity, add camera component, position with `look(at:from:relativeTo:)`, add to scene

## Source Documentation
- [Lights and cameras](https://developer.apple.com/documentation/realitykit/scene-content-lights-and-cameras)
- [Improving RealityKit performance](https://developer.apple.com/documentation/realitykit/improving-the-performance-of-a-realitykit-app)
