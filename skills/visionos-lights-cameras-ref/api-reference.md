# RealityKit Lights, Cameras & Shadows -- API Reference

## Point Lights

### PointLightComponent
> A component that defines a point light source.
> Omnidirectional light emitting from a point. Default values approximate high-power streetlights/outdoor floodlights.

**Platforms:** iOS 13.0+, macOS 10.15+, visionOS 2.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct PointLightComponent
```

**Initializers:**
```swift
init(color: PointLightComponent.Color, intensity: Float, attenuationRadius: Float)
init(color: PointLightComponent.Color, intensity: Float, attenuationRadius: Float, attenuationFalloffExponent: Float)
init(cgColor: CGColor, intensity: Float, attenuationRadius: Float)
```

**Properties:**
```swift
var color: PointLightComponent.Color       // Color of the point light
var intensity: Float                        // Intensity in lumens
var attenuationRadius: Float                // Distance (meters) where intensity reaches zero
var attenuationFalloffExponent: Float       // Exponent for falloff-transition curve
```

**Type Aliases:**
```swift
typealias Color  // Platform-specific color type
```

**Source:** [PointLightComponent](https://developer.apple.com/documentation/realitykit/pointlightcomponent)

---

### PointLight (Entity)
> An entity that produces an omnidirectional light for virtual objects.

```swift
class PointLight
```

### HasPointLight (Protocol)
> An interface that defines a point light source component.

```swift
protocol HasPointLight
```

---

## Directional Lights

### DirectionalLightComponent
> A component that defines a directional light source.
> Shines in the entity's forward direction `[0, 0, -1]`. Position does not affect lighting -- only orientation matters.

**Platforms:** iOS 13.0+, macOS 10.15+, visionOS 2.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct DirectionalLightComponent
```

**Initializers:**
```swift
init(color: DirectionalLightComponent.Color, intensity: Float)
init(color: DirectionalLightComponent.Color, intensity: Float, isRealWorldProxy: Bool)
```

**Properties:**
```swift
var color: DirectionalLightComponent.Color  // Color of the directional light
var intensity: Float                         // Intensity in lux (lumen/m^2). 10_000 ≈ ambient daylight
var isRealWorldProxy: Bool                   // Whether this light operates as a proxy for a real-world light
```

**Type Aliases:**
```swift
typealias Color  // Platform-specific color type
```

**Source:** [DirectionalLightComponent](https://developer.apple.com/documentation/realitykit/directionallightcomponent)

---

### DirectionalLightComponent.Shadow
> A directional light component that adds shadows to entities that it illuminates.

**Conforms to:** `Component`, `Equatable`

```swift
struct DirectionalLightComponent.Shadow
```

**Initializers:**
```swift
init()
init(shadowProjection: DirectionalLightComponent.Shadow.ShadowProjectionType,
     depthBias: Float,
     cullMode: DirectionalLightComponent.Shadow.ShadowMapCullMode?)
init(maximumDistance: Float, depthBias: Float)  // DEPRECATED
```

**Properties:**
```swift
var depthBias: Float                                                           // Bias applied to shadow calculations
var shadowProjection: DirectionalLightComponent.Shadow.ShadowProjectionType    // Shadow projection type
var cullModeOverride: DirectionalLightComponent.Shadow.ShadowMapCullMode?      // Culling mode for shadow map rendering
var maximumDistance: Float                                                      // DEPRECATED
```

**Nested Types:**
```swift
enum ShadowProjectionType        // Configures shadow projection for shadow map rendering
typealias ShadowMapCullMode      // Light's culling mode for shadow map rendering
```

**Source:** [DirectionalLightComponent.Shadow](https://developer.apple.com/documentation/realitykit/directionallightcomponent/shadow)

---

### DirectionalLight (Entity)
> An entity that casts a virtual light in a particular direction.

```swift
class DirectionalLight
```

### HasDirectionalLight (Protocol)
> An interface that defines a directional light source component.

```swift
protocol HasDirectionalLight
```

---

## Spotlights

### SpotLightComponent
> A component that defines a spotlight source.
> Illuminates a cone-shaped volume along entity's negative z-axis `[0, 0, -1]`.
> Full intensity between 0 and `innerAngleInDegrees`. Attenuated between inner and outer angles. Zero beyond outer angle.

**Platforms:** iOS 13.0+, macOS 10.15+, visionOS 2.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct SpotLightComponent
```

**Initializers:**
```swift
init(color: SpotLightComponent.Color, intensity: Float,
     innerAngleInDegrees: Float, outerAngleInDegrees: Float,
     attenuationRadius: Float)
init(color: SpotLightComponent.Color, intensity: Float,
     innerAngleInDegrees: Float, outerAngleInDegrees: Float,
     attenuationRadius: Float, attenuationFalloffExponent: Float)
```

**Properties:**
```swift
var color: SpotLightComponent.Color         // Color of the spotlight
var intensity: Float                         // Intensity in lumens
var innerAngleInDegrees: Float               // Inner cone angle (full intensity zone)
var outerAngleInDegrees: Float               // Outer cone angle (attenuation zone boundary)
var attenuationRadius: Float                 // Distance (meters) where intensity reaches zero
var attenuationFalloffExponent: Float        // Exponent for falloff-transition curve
```

**Type Aliases:**
```swift
typealias Color  // Platform-specific color type
```

**Source:** [SpotLightComponent](https://developer.apple.com/documentation/realitykit/spotlightcomponent)

---

### SpotLightComponent.Shadow
> A spotlight component that adds shadows to entities that it illuminates.

**Platforms:** iOS 13.0+, macOS 10.15+, visionOS 2.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct SpotLightComponent.Shadow
```

**Initializers:**
```swift
init()
```

**Properties:**
```swift
var depthBias: Float                                                      // Bias for shadow calculations
var zNear: SpotLightComponent.Shadow.ShadowClippingPlane                  // Near-plane of shadow frustum
var zFar: SpotLightComponent.Shadow.ShadowClippingPlane                   // Far-plane of shadow frustum
var cullModeOverride: SpotLightComponent.Shadow.ShadowMapCullMode?        // Culling mode for shadow map
```

**Nested Types:**
```swift
enum ShadowClippingPlane        // Mode of a shadow clipping plane
typealias ShadowMapCullMode     // Culling mode for shadow map rendering
```

**Source:** [SpotLightComponent.Shadow](https://developer.apple.com/documentation/realitykit/spotlightcomponent/shadow)

---

### SpotLight (Entity)
> An entity that illuminates virtual content in a cone-shaped volume.

```swift
class SpotLight
```

### HasSpotLight (Protocol)
> An interface that defines a spot light source component.

```swift
protocol HasSpotLight
```

---

## Cameras

### PerspectiveCameraComponent
> A component that defines a virtual camera and its controls.
> Simulates real cameras/human vision -- farther objects render smaller. Camera looks along entity's negative z-axis.

**Platforms:** iOS 13.0+, macOS 10.15+, visionOS 1.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct PerspectiveCameraComponent
```

**Initializers:**
```swift
init(near: Float, far: Float, fieldOfViewInDegrees: Float)
init(near: Float, far: Float, fieldOfViewInDegrees: Float,
     fieldOfViewOrientation: CameraFieldOfViewOrientation)
```

**Properties:**
```swift
var near: Float                                              // Min visible distance (meters)
var far: Float                                               // Max visible distance (meters)
var fieldOfViewInDegrees: Float                              // Total field of view in degrees
var fieldOfViewOrientation: CameraFieldOfViewOrientation     // FOV orientation direction
```

**Source:** [PerspectiveCameraComponent](https://developer.apple.com/documentation/realitykit/perspectivecameracomponent)

---

### OrthographicCameraComponent
> A component that defines an orthographic virtual camera and its settings.
> No perspective depth -- faraway objects do not appear smaller.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 2.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct OrthographicCameraComponent
```

**Initializers:**
```swift
init()
```

**Properties:**
```swift
var near: Float                                          // Min visible distance (meters)
var far: Float                                           // Max visible distance (meters)
var scale: Float                                         // Scale factor for entities
var scaleDirection: CameraFieldOfViewOrientation         // Direction for scaling
```

**Source:** [OrthographicCameraComponent](https://developer.apple.com/documentation/realitykit/orthographiccameracomponent)

---

### ProjectiveTransformCameraComponent
> A component that defines a virtual camera with a custom projection matrix.
> Supports symmetric perspective, orthographic, and reverse depth matrices.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 2.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct ProjectiveTransformCameraComponent
```

**Initializers:**
```swift
init(projectionMatrix: float4x4)
```

**Properties:**
```swift
var transform: float4x4    // Custom projection matrix
```

**Source:** [ProjectiveTransformCameraComponent](https://developer.apple.com/documentation/realitykit/projectivetransformcameracomponent)

---

### CameraFieldOfViewOrientation
> The orientations that a camera's field-of-view degrees can apply.

```swift
enum CameraFieldOfViewOrientation
```

**Source:** [CameraFieldOfViewOrientation](https://developer.apple.com/documentation/realitykit/camerafieldofvieworientation)

---

### PerspectiveCamera (Entity)
> A virtual camera that establishes the rendering perspective.

```swift
class PerspectiveCamera
```

### HasPerspectiveCamera (Protocol)
> An interface for configuring a virtual camera for rendering perspective in non-AR sessions.

```swift
protocol HasPerspectiveCamera
```

---

## Shadows

### GroundingShadowComponent
> A component that controls an entity's grounding shadow.
> Simulates a light directly above the entity. Independent of actual light sources.
> Must be added per-entity (not hierarchical). Requires `ModelComponent`.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 1.0+
**Conforms to:** `Component`

```swift
struct GroundingShadowComponent
```

**Initializers:**
```swift
init(castsShadow: Bool)
init(castsShadow: Bool, receivesShadow: Bool)
init(castsShadow: Bool, receivesShadow: Bool,
     fadeBehaviorNearPhysicalObjects: GroundingShadowComponent.FadeBehaviorNearPhysicalObjects)
```

**Properties:**
```swift
var castsShadow: Bool                                  // Whether entity casts grounding shadow
var receivesShadow: Bool                               // Whether entity receives grounding shadows from others
var fadeBehaviorNearPhysicalObjects: GroundingShadowComponent.FadeBehaviorNearPhysicalObjects
```

**Nested Types:**
```swift
enum FadeBehaviorNearPhysicalObjects   // Shadow fade behavior near physical objects
```

**Source:** [GroundingShadowComponent](https://developer.apple.com/documentation/realitykit/groundingshadowcomponent)

---

### DynamicLightShadowComponent
> A component that controls an entity's shadow from dynamic (virtual) lights.
> Shadows cast on virtual objects only, not physical objects.
> Must be added per-entity. Requires `ModelComponent`.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 2.0+
**Conforms to:** `Component`

```swift
struct DynamicLightShadowComponent
```

**Initializers:**
```swift
init(castsShadow: Bool)
```

**Properties:**
```swift
var castsShadow: Bool   // Whether entity casts shadows from dynamic lights
```

**Source:** [DynamicLightShadowComponent](https://developer.apple.com/documentation/realitykit/dynamiclightshadowcomponent)

---

## Image-Based Lighting

### ImageBasedLightComponent
> Applies image-based lighting to entities using environment resources.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 1.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct ImageBasedLightComponent
```

**Initializers:**
```swift
init(source: ImageBasedLightComponent.Source, intensityExponent: Float)
```

**Properties:**
```swift
var source: ImageBasedLightComponent.Source     // Image(s) of the lighting environment
var intensityExponent: Float                    // 0 = use as-is, otherwise multiply by 2^exponent
var inheritsRotation: Bool                      // Whether IBL inherits entity rotation
```

**Source:** [ImageBasedLightComponent](https://developer.apple.com/documentation/realitykit/imagebasedlightcomponent)

---

### ImageBasedLightComponent.Source
> Defines the image source(s) for the lighting environment.

```swift
enum ImageBasedLightComponent.Source
```

**Cases:**
```swift
case none                                                          // No IBL source
case single(EnvironmentResource)                                   // Single IBL source
case blend(EnvironmentResource, EnvironmentResource, Float)        // Blend two IBLs (0=first, 1=second)
```

**Source:** [ImageBasedLightComponent.Source](https://developer.apple.com/documentation/realitykit/imagebasedlightcomponent/source-swift.enum)

---

### ImageBasedLightReceiverComponent
> Allows entities to receive lighting from image-based light sources.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 1.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct ImageBasedLightReceiverComponent
```

**Initializers:**
```swift
init(imageBasedLight: Entity)   // Entity must have ImageBasedLightComponent
```

**Properties:**
```swift
var imageBasedLight: Entity     // The entity providing image-based lighting
```

**Source:** [ImageBasedLightReceiverComponent](https://developer.apple.com/documentation/realitykit/imagebasedlightreceivercomponent)

---

## Environment

### EnvironmentResource
> Contains background and lighting information for a scene. Supports image-based lighting for realistic reflections.

**Platforms:** iOS 13.0+, macOS 10.15+, visionOS 1.0+
**Conforms to:** `Resource`, `Sendable`

```swift
@MainActor @preconcurrency class EnvironmentResource
```

**Initializers:**
```swift
convenience init(named: String, in: Bundle?) async throws
convenience init(equirectangular: CGImage, withName: String?) async throws
convenience init(cube: TextureResource, options: EnvironmentResource.CreateOptions) async throws
```

**Type Methods:**
```swift
static func load(named: String, in: Bundle?) throws -> EnvironmentResource
static func generate(fromEquirectangular: CGImage, withName: String?) async throws -> EnvironmentResource  // DEPRECATED
static func loadAsync(named: String, in: Bundle?) -> LoadRequest<EnvironmentResource>                       // DEPRECATED
```

**Properties:**
```swift
var skybox: TextureResource    // Cube color texture with environment details
```

**Nested Types:**
```swift
struct CreateOptions       // Controls compression, sampling quality, cubemap dimensions
typealias Compression      // Compression to apply when creating
```

**Skybox Setup:** Create a folder ending in `.skybox`, place an equirectangular image inside (.png, .jpg, .exr, .hdr), drag into Xcode as folder reference.

**Source:** [EnvironmentResource](https://developer.apple.com/documentation/realitykit/environmentresource)

---

### EnvironmentLightingConfigurationComponent
> Scales the amount of light an entity receives from its environment.
> Weight also affects descendants.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 1.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct EnvironmentLightingConfigurationComponent
```

**Initializers:**
```swift
init(environmentLightingWeight: Float)
```

**Properties:**
```swift
var environmentLightingWeight: Float    // 0.0 = no environment light, 1.0 = full
```

**Source:** [EnvironmentLightingConfigurationComponent](https://developer.apple.com/documentation/realitykit/environmentlightingconfigurationcomponent)

---

### VirtualEnvironmentProbeComponent
> Provides environment lighting for entities in a virtual world.
> In visionOS shared space, ARKit automatically provides environment lighting.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 2.0+
**Conforms to:** `Component`

```swift
struct VirtualEnvironmentProbeComponent
```

**Initializers:**
```swift
init(source: VirtualEnvironmentProbeComponent.Source)
```

**Properties:**
```swift
var source: VirtualEnvironmentProbeComponent.Source    // Source of diffuse/specular lighting
```

**Source:** [VirtualEnvironmentProbeComponent](https://developer.apple.com/documentation/realitykit/virtualenvironmentprobecomponent)

---

### VirtualEnvironmentProbeComponent.Probe
> A sample of the environment around a point used for environment-based lighting.

```swift
struct VirtualEnvironmentProbeComponent.Probe
```

**Usage:**
```swift
let probe = VirtualEnvironmentProbeComponent.Probe(environment: resource)
```

---

### VirtualEnvironmentProbeComponent.Source
> Options for diffuse and specular lighting sources.

```swift
enum VirtualEnvironmentProbeComponent.Source
```

---

## Rendering Utilities

### OpacityComponent
> Controls entity and descendant opacity. Multiplicative with nested opacity components.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 1.0+
**Conforms to:** `Component`, `Equatable`

```swift
struct OpacityComponent
```

**Initializers:**
```swift
init(opacity: Float)
```

**Properties:**
```swift
var opacity: Float    // Applied to entity and descendants
```

**Source:** [OpacityComponent](https://developer.apple.com/documentation/realitykit/opacitycomponent)

---

### ModelSortGroupComponent
> Configures rendering order for an entity's model within a sort group.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 1.0+
**Conforms to:** `Component`

```swift
struct ModelSortGroupComponent
```

**Initializers:**
```swift
init(group: ModelSortGroup, order: Int32)
```

**Properties:**
```swift
var group: ModelSortGroup    // Sort group the entity belongs to
var order: Int32             // Lower values render first (appear behind)
```

**Related:**
```swift
class ModelSortGroup {
    init(depthPass: DepthPass?)   // nil, .prePass, or .postPass
}
```

**Source:** [ModelSortGroupComponent](https://developer.apple.com/documentation/realitykit/modelsortgroupcomponent)

---

### AdaptiveResolutionComponent
> Provides suggested pixels per meter for rendering optimization.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 1.0+
**Conforms to:** `Component`

```swift
struct AdaptiveResolutionComponent
```

**Initializers:**
```swift
init()
```

**Properties:**
```swift
var pixelsPerMeter: Float { get }   // Read-only, binned for privacy
```

**Source:** [AdaptiveResolutionComponent](https://developer.apple.com/documentation/realitykit/adaptiveresolutioncomponent)

---

### ModelDebugOptionsComponent
> Changes how RealityKit renders an entity for debugging.
> Isolates individual rendering stages (normals, roughness, etc.) as surface color.

**Platforms:** iOS 14.0+, macOS 11.0+, visionOS 1.0+
**Conforms to:** `Component`

```swift
struct ModelDebugOptionsComponent
```

**Initializers:**
```swift
init(visualizationMode: ModelDebugOptionsComponent.VisualizationMode)
```

**Properties:**
```swift
var visualizationMode: ModelDebugOptionsComponent.VisualizationMode
```

**Nested Types:**
```swift
enum VisualizationMode    // Which rendering stage to isolate (.normal, .lightingDiffuse, etc.)
```

**Source:** [ModelDebugOptionsComponent](https://developer.apple.com/documentation/realitykit/modeldebugoptionscomponent)

---

### BillboardComponent
> Orients entity so its z-axis continuously points toward the active camera.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 2.0+
**Conforms to:** `Component`

```swift
struct BillboardComponent
```

**Initializers:**
```swift
init()
```

**Properties:**
```swift
var blendFactor: Float    // Degree of rotation toward camera
```

**Note:** Entity's orientation through transform returns unaltered orientation, not billboard-modified.

**Source:** [BillboardComponent](https://developer.apple.com/documentation/realitykit/billboardcomponent)

---

## RealityRenderer

### RealityRenderer
> Displays a RealityKit scene in an existing Metal workflow.
> All RealityKit APIs for loading resources, creating entities and adding components work with RealityRenderer.

**Platforms:** iOS 18.0+, macOS 15.0+, visionOS 1.0+

```swift
class RealityRenderer
```

**Initializers:**
```swift
init() throws
```

**Properties:**
```swift
var activeCamera: Entity?                                  // Camera entity for rendering
var cameraSettings: RealityRenderer.CameraSettings         // Rendering settings for activeCamera
var entities: RealityRenderer.EntityCollection             // Entities in the scene
var lighting: RealityRenderer.ImageBasedLight              // Environment lighting
var extendedDynamicRangeOutput: Bool                       // Whether Metal layer is configured for EDR
var extendedDynamicRangeHeadroom: Float                    // EDR headroom amount
```

**Methods:**
```swift
func update(_ deltaTime: TimeInterval) throws

func updateAndRender(
    deltaTime: TimeInterval,
    cameraOutput: RealityRenderer.CameraOutput,
    whenScheduled: ((RealityRenderer) -> Void)?,
    onComplete: ((RealityRenderer) -> Void)?,
    actionsBeforeRender: [RealityRenderer.MetalEventAction],
    actionsAfterRender: [RealityRenderer.MetalEventAction]
) throws

func subscribe<E>(
    to: E.Type,
    on: (any EventSource)?,
    componentType: (any Component.Type)?,
    _ handler: (E) -> Void
) -> EventSubscription
```

**Nested Types:**
```swift
struct CameraSettings        // Settings for rendering with a camera
struct CameraOutput          // Output produced by rendering with a camera
struct ImageBasedLight       // Lighting properties for the scene
struct MetalEventAction      // Event and value for signaling/waiting
struct EntityCollection      // Collection of entities in renderer
```

**Source:** [RealityRenderer](https://developer.apple.com/documentation/realitykit/realityrenderer)

---

## Entity Compliance Protocols

| Protocol | Description |
|----------|-------------|
| `HasPerspectiveCamera` | Configure a virtual camera for rendering perspective |
| `HasPointLight` | Define a point light source component |
| `HasDirectionalLight` | Define a directional light source component |
| `HasSpotLight` | Define a spot light source component |

---

## Source Documentation
- [Lights and cameras overview](https://developer.apple.com/documentation/realitykit/scene-content-lights-and-cameras)
- [Improving RealityKit performance](https://developer.apple.com/documentation/realitykit/improving-the-performance-of-a-realitykit-app)
