# RealityKit Lights, Cameras & Shadows -- Code Examples

## Point Light

```swift
// Basic point light
let lightEntity = Entity()
let redLightComponent = PointLightComponent(color: .red)
lightEntity.components.set(redLightComponent)

// Point light with full configuration
let pointLight = PointLightComponent(
    color: .white,
    intensity: 5000,        // lumens
    attenuationRadius: 10   // meters
)
lightEntity.components.set(pointLight)

// Point light with custom falloff
let customPointLight = PointLightComponent(
    color: .yellow,
    intensity: 2000,
    attenuationRadius: 15,
    attenuationFalloffExponent: 2.0
)
lightEntity.components.set(customPointLight)
```

## Directional Light

```swift
let lightEntity = Entity()

// Basic directional light approximating daylight
let sunLight = DirectionalLightComponent(
    color: .white,
    intensity: 10_000  // lux -- approximates ambient daylight
)
lightEntity.components.set(sunLight)

// Directional light as real-world proxy
let proxyLight = DirectionalLightComponent(
    color: .white,
    intensity: 8000,
    isRealWorldProxy: true
)
lightEntity.components.set(proxyLight)

// Aim the directional light (position doesn't matter, only orientation)
lightEntity.look(at: [0, -1, 0], from: [0, 5, 0], relativeTo: nil)
```

## Directional Light with Shadows

```swift
let lightEntity = Entity()

let redLightComponent = DirectionalLightComponent(
    color: .red, intensity: 10_000
)
let lightShadowComponent = DirectionalLightComponent.Shadow()
lightEntity.components.set([redLightComponent, lightShadowComponent])

// Shadow with custom configuration
let shadowWithConfig = DirectionalLightComponent.Shadow(
    shadowProjection: .perspective,
    depthBias: 0.01,
    cullMode: nil
)
lightEntity.components.set(shadowWithConfig)
```

## Spotlight

```swift
let spotEntity = Entity()

// Basic spotlight
let spotlight = SpotLightComponent(
    color: .white,
    intensity: 500,
    innerAngleInDegrees: 20,
    outerAngleInDegrees: 45,
    attenuationRadius: 10
)
spotEntity.components.set(spotlight)

// Spotlight with custom falloff
let theatricalSpot = SpotLightComponent(
    color: .white,
    intensity: 1000,
    innerAngleInDegrees: 15,
    outerAngleInDegrees: 35,
    attenuationRadius: 30,
    attenuationFalloffExponent: 2.0
)
spotEntity.components.set(theatricalSpot)

// Aim the spotlight
spotEntity.look(at: [0, 0, 0], from: [0, 5, 3], relativeTo: nil)
```

### Spotlight Real-World Reference Values

| Scenario                      | Lumens        | Attenuation Radius | Description                               |
|-------------------------------|---------------|--------------------|--------------------------------------------|
| Small Accent Spotlight        | 100-200       | 5-10 m             | Highlights small objects or artwork        |
| LED Flashlight                | 300-600       | 50-70 m            | Long distance illumination                 |
| Theatrical Spotlight          | 500-1,000     | 20-40 m            | Focused attention on performers            |
| Outdoor Security Spotlight    | 1,000-2,000   | 20-30 m            | Brightly illuminates outdoor areas         |
| Film/TV Production Spotlight  | 5,000-10,000  | 50-100 m           | High-intensity lighting for sets           |
| Large-Scale Event Spotlight   | 50,000-100,000| 200-500 m          | Large outdoor events or concerts           |

## Spotlight with Shadows

```swift
let spotEntity = Entity()

let spotComponent = SpotLightComponent(
    color: .white,
    intensity: 800,
    innerAngleInDegrees: 20,
    outerAngleInDegrees: 40,
    attenuationRadius: 20
)
spotEntity.components.set(spotComponent)

// Enable shadows
let spotShadow = SpotLightComponent.Shadow()
spotEntity.components.set(spotShadow)
```

## Grounding Shadow

```swift
// Add grounding shadow to a model entity
if let model = try? await ModelEntity(named: "tv_retro") {
    let shadowComponent = GroundingShadowComponent(castsShadow: true)
    model.components.set(shadowComponent)
}

// Grounding shadow with receive and fade behavior
let shadow = GroundingShadowComponent(
    castsShadow: true,
    receivesShadow: true,
    fadeBehaviorNearPhysicalObjects: .fadeOut
)
entity.components.set(shadow)
```

## Dynamic Light Shadow

```swift
// Disable dynamic light shadows on a specific entity
if let model = try? await ModelEntity(named: "tv_retro") {
    let shadowComponent = DynamicLightShadowComponent(castsShadow: false)
    model.components.set(shadowComponent)
}
```

## Perspective Camera

```swift
let cameraEntity = Entity()

// Place the camera 2 meters along the z-axis, looking at origin
let cameraPosition: SIMD3<Float> = [0, 0, 2]
cameraEntity.look(at: .zero, from: cameraPosition, relativeTo: nil)

cameraEntity.components.set(PerspectiveCameraComponent())

// Custom perspective camera
let customCamera = PerspectiveCameraComponent(
    near: 0.01,
    far: 1000,
    fieldOfViewInDegrees: 60
)
cameraEntity.components.set(customCamera)

// With field of view orientation
let wideCamera = PerspectiveCameraComponent(
    near: 0.1,
    far: 500,
    fieldOfViewInDegrees: 90,
    fieldOfViewOrientation: .horizontal
)
cameraEntity.components.set(wideCamera)
```

## Orthographic Camera

```swift
// Create an entity to hold the camera component
let cameraEntity = Entity()

// Create an orthographic camera component and add it to the entity
cameraEntity.components.set(OrthographicCameraComponent())

// Set the entity's position and orientation to look at the subject
let cameraPosition: SIMD3<Float> = [0, 1, 3]
let target: SIMD3<Float> = .zero
cameraEntity.look(at: target, from: cameraPosition, relativeTo: nil)

// Add the camera entity to your scene
content.add(cameraEntity)
```

## Projective Transform Camera

```swift
// Create a projective transform camera with a custom matrix
let projectiveTransform = ProjectiveTransform3DFloat(
    fovY: Angle2DFloat(degrees: 90.0),
    aspectRatio: 0.6,
    nearZ: 0.01,
    farZ: 1000.0,
    reverseZ: true
)
var projectiveCameraComponent = ProjectiveTransformCameraComponent(
    projectionMatrix: projectiveTransform.matrix
)

let cameraEntity = Entity(components: projectiveCameraComponent)

let cameraPosition: SIMD3<Float> = [0, 1, 3]
let target: SIMD3<Float> = .zero
cameraEntity.look(at: target, from: cameraPosition, relativeTo: nil)

content.add(cameraEntity)
```

## Image-Based Lighting (IBL)

```swift
// Create IBL entity
let iblEntity = Entity()

// Load environment resource
let resource = try await EnvironmentResource(named: "studio_lighting")

// Set up IBL component
let iblComponent = ImageBasedLightComponent(
    source: .single(resource),
    intensityExponent: 0  // 0 = use as-is, otherwise multiplied by 2^exponent
)
iblEntity.components.set(iblComponent)

// Make another entity receive this IBL
let modelEntity = try await Entity(named: "spaceship")
modelEntity.components.set(
    ImageBasedLightReceiverComponent(imageBasedLight: iblEntity)
)

// Blend between two IBL environments
let dayResource = try await EnvironmentResource(named: "day_env")
let nightResource = try await EnvironmentResource(named: "night_env")
let blendedIBL = ImageBasedLightComponent(
    source: .blend(dayResource, nightResource, 0.5),  // 0=first, 1=second
    intensityExponent: 1.0
)
iblEntity.components.set(blendedIBL)
```

## Virtual Environment Probe

```swift
let environment = try await Entity(named: "environment")
let resource = try await EnvironmentResource(named: "MyEnvironment", in: bundle)
let probe = VirtualEnvironmentProbeComponent.Probe(environment: resource)
let probeComponent = VirtualEnvironmentProbeComponent(source: .single(probe))
environment.components.set(probeComponent)
```

## Environment Lighting Configuration

```swift
// Remove all environment lighting from an entity
let spaceship = try await Entity(named: "spaceship")
spaceship.components.set(
    EnvironmentLightingConfigurationComponent(environmentLightingWeight: 0.0)
)

// Reduce environment lighting to 50%
entity.components.set(
    EnvironmentLightingConfigurationComponent(environmentLightingWeight: 0.5)
)
```

## Environment Resource (Skybox)

```swift
// Load from bundle (requires .skybox folder in Xcode project)
let envResource = try await EnvironmentResource(named: "MyScene")

// Load synchronously
let envResource = try EnvironmentResource.load(named: "MyScene")

// Generate from equirectangular image
let cgImage: CGImage = // ... your HDR image
let envResource = try await EnvironmentResource(
    equirectangular: cgImage,
    withName: "GeneratedEnv"
)

// Create from cube texture
let cubeTexture: TextureResource = // ... your cube texture
let envResource = try await EnvironmentResource(
    cube: cubeTexture,
    options: EnvironmentResource.CreateOptions()
)

// Access skybox texture
let skyboxTexture = envResource.skybox
```

## Opacity

```swift
// Load a USDZ model and make it semi-transparent
let robot = try await Entity(named: "vintage_robot")
let opacityComponent = OpacityComponent(opacity: 0.5)
robot.components.set(opacityComponent)
```

## Model Sort Group (Render Order)

```swift
let redCuboid = Entity()
let blueCuboid = Entity()

// Create a group for both cuboids
let group = ModelSortGroup(depthPass: nil)

// Red draws first (behind), blue draws second (in front)
redCuboid.components.set(ModelSortGroupComponent(group: group, order: 1))
blueCuboid.components.set(ModelSortGroupComponent(group: group, order: 2))

// Depth pass options
let prePassGroup = ModelSortGroup(depthPass: .prePass)   // depth first, color second
let postPassGroup = ModelSortGroup(depthPass: .postPass)  // color first, depth second
```

## Adaptive Resolution

```swift
// Read pixels-per-meter to adjust detail level
let entity = Entity()
entity.components.set(AdaptiveResolutionComponent())

// Later, in an update loop:
if let adaptive = entity.components[AdaptiveResolutionComponent.self] {
    let ppm = adaptive.pixelsPerMeter  // read-only, binned for privacy
    if ppm < 100 {
        // Entity is far away -- use low-detail model
    }
}
```

## Model Debug Options

```swift
// Visualize normals for debugging
if let robot = anchor.findEntity(named: "Robot") as? ModelEntity {
    let component = ModelDebugOptionsComponent(visualizationMode: .normal)
    robot.modelDebugOptions = component
}

// Recursively apply debug visualization
func attachDebug(entity: Entity, debug: ModelDebugOptionsComponent) {
    entity.components.set(debug)
    for child in entity.children {
        attachDebug(entity: child, debug: debug)
    }
}

func debugLightingDiffuseButtonCallback() {
    let debugComponent = ModelDebugOptionsComponent(
        visualizationMode: .lightingDiffuse
    )
    attachDebug(entity: model, debug: debugComponent)
}
```

## Billboard

```swift
// Entity always faces the camera
entity.components.set(BillboardComponent())

// Note: entity.orientation returns unaltered orientation,
// not the billboard-modified orientation
```

## RealityRenderer (Metal Pipeline Integration)

```swift
// Create renderer
let renderer = try RealityRenderer()

// Set up camera
let cameraEntity = Entity()
cameraEntity.components.set(PerspectiveCameraComponent())
cameraEntity.look(at: .zero, from: [0, 0, 5], relativeTo: nil)
renderer.entities.add(cameraEntity)
renderer.activeCamera = cameraEntity

// Configure camera settings
renderer.cameraSettings = RealityRenderer.CameraSettings()

// Set up lighting
// renderer.lighting = RealityRenderer.ImageBasedLight(...)

// Configure EDR
renderer.extendedDynamicRangeOutput = true
renderer.extendedDynamicRangeHeadroom = 2.0

// Render loop
try renderer.updateAndRender(
    deltaTime: 1.0 / 60.0,
    cameraOutput: cameraOutput,
    whenScheduled: { renderer in
        // Called when render is scheduled
    },
    onComplete: { renderer in
        // Called when render is complete
    },
    actionsBeforeRender: [],
    actionsAfterRender: []
)
```

## Source URLs
- [Lights and cameras](https://developer.apple.com/documentation/realitykit/scene-content-lights-and-cameras)
- [PointLightComponent](https://developer.apple.com/documentation/realitykit/pointlightcomponent)
- [DirectionalLightComponent](https://developer.apple.com/documentation/realitykit/directionallightcomponent)
- [SpotLightComponent](https://developer.apple.com/documentation/realitykit/spotlightcomponent)
- [PerspectiveCameraComponent](https://developer.apple.com/documentation/realitykit/perspectivecameracomponent)
- [OrthographicCameraComponent](https://developer.apple.com/documentation/realitykit/orthographiccameracomponent)
- [ProjectiveTransformCameraComponent](https://developer.apple.com/documentation/realitykit/projectivetransformcameracomponent)
- [GroundingShadowComponent](https://developer.apple.com/documentation/realitykit/groundingshadowcomponent)
- [DynamicLightShadowComponent](https://developer.apple.com/documentation/realitykit/dynamiclightshadowcomponent)
- [ImageBasedLightComponent](https://developer.apple.com/documentation/realitykit/imagebasedlightcomponent)
- [ImageBasedLightReceiverComponent](https://developer.apple.com/documentation/realitykit/imagebasedlightreceivercomponent)
- [EnvironmentResource](https://developer.apple.com/documentation/realitykit/environmentresource)
- [VirtualEnvironmentProbeComponent](https://developer.apple.com/documentation/realitykit/virtualenvironmentprobecomponent)
- [EnvironmentLightingConfigurationComponent](https://developer.apple.com/documentation/realitykit/environmentlightingconfigurationcomponent)
- [RealityRenderer](https://developer.apple.com/documentation/realitykit/realityrenderer)
- [OpacityComponent](https://developer.apple.com/documentation/realitykit/opacitycomponent)
- [ModelSortGroupComponent](https://developer.apple.com/documentation/realitykit/modelsortgroupcomponent)
- [AdaptiveResolutionComponent](https://developer.apple.com/documentation/realitykit/adaptiveresolutioncomponent)
- [ModelDebugOptionsComponent](https://developer.apple.com/documentation/realitykit/modeldebugoptionscomponent)
- [BillboardComponent](https://developer.apple.com/documentation/realitykit/billboardcomponent)
