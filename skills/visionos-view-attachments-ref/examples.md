# View Attachments and Presentation -- Swift Code Examples

All examples sourced from Apple's official documentation and sample code projects.

---

## Table of Contents

1. [Creating and Positioning Attachments in RealityView](#1-creating-and-positioning-attachments-in-realityview)
2. [Loading Entities from Reality Composer Pro](#2-loading-entities-from-reality-composer-pro)
3. [Building Attachment Views with @ViewBuilder](#3-building-attachment-views-with-viewbuilder)
4. [Retrieving and Positioning Attachment Entities](#4-retrieving-and-positioning-attachment-entities)
5. [Scaling and Positioning Attachments Relative to 3D Content](#5-scaling-and-positioning-attachments-relative-to-3d-content)
6. [Configuring Entities for Tap Gestures](#6-configuring-entities-for-tap-gestures)
7. [Handling Spatial Tap Gestures and Creating Attachments at Tap Locations](#7-handling-spatial-tap-gestures-and-creating-attachments-at-tap-locations)
8. [Adding Tap-Created Attachments to the Scene](#8-adding-tap-created-attachments-to-the-scene)
9. [PresentationComponent -- Popover from Entity](#9-presentationcomponent----popover-from-entity)
10. [PresentationComponent -- Breakthrough Effect](#10-presentationcomponent----breakthrough-effect)
11. [Model3D -- Basic Usage](#11-model3d----basic-usage)
12. [Model3D -- Phase-Based Loading](#12-model3d----phase-based-loading)
13. [RealityViewLayoutOption -- Fixed Size Layout](#13-realityviewlayoutoption----fixed-size-layout)

---

## 1. Creating and Positioning Attachments in RealityView

The `attachments` closure defines SwiftUI views; the `update` closure retrieves and positions them.

```swift
// Iterate over the attachments array and create the various arches.
ForEach(rainbowModel.archAttachments) { entity in
    // Create an attachment with an ID that the `update` closure references.
    Attachment(id: "\(entity.title.rawValue)ArchAttachmentEntity") {
        createArchAttachment(for: entity.title)
    }
}
```

Source: [Combining 2D and 3D Views in an Immersive App](https://developer.apple.com/documentation/realitykit/combining-2d-and-3d-views-in-an-immersive-app)

---

## 2. Loading Entities from Reality Composer Pro

Load USDZ models and configure their materials programmatically.

```swift
/// Creates an entity from the data model for each Reality Composer Pro asset.
func createEntity(for item: EntityData) async -> Entity {

    // Load the entity from Reality Composer Pro.
    let realityComposerEntity = try! await Entity(named: item.title, in: realityKitContentBundle)

    // Find the model component entity and model component.
    guard
        let modelEntity = realityComposerEntity.findEntity(named: item.title),
        var modelComponent = modelEntity.components[ModelComponent.self]
    else {
        return Entity()
    }

    // Set the material if it has a simple material.
    if let material = item.simpleMaterial {
        modelComponent.materials = [material]
    }

    // Set the model component.
    modelEntity.components.set(modelComponent)

    return modelEntity
}
```

Source: [Combining 2D and 3D Views in an Immersive App](https://developer.apple.com/documentation/realitykit/combining-2d-and-3d-views-in-an-immersive-app)

---

## 3. Building Attachment Views with @ViewBuilder

Use `@ViewBuilder` to conditionally return different view types for attachments.

```swift
/// Creates the arch view for each attachment based on the color.
@ViewBuilder func createArchAttachment(for arch: ArchAttachmentColor) -> some View {
    switch arch {
    case .blue:
        SwiftUIArcView(color: .blue)
    case .orange:
        UIViewArcViewRep(color: .orange)
    case .pink:
        SwiftUIArcView(color: .pink)
    case .red:
        CALayerArcViewRep(color: .red)
    }
}
```

Attachments can contain:
- Pure SwiftUI views
- `UIViewRepresentable` wrappers for UIKit views
- `UIViewRepresentable` wrappers for CALayer-based content

Source: [Combining 2D and 3D Views in an Immersive App](https://developer.apple.com/documentation/realitykit/combining-2d-and-3d-views-in-an-immersive-app)

---

## 4. Retrieving and Positioning Attachment Entities

Retrieve attachments by ID in the `update` closure and add them to the entity hierarchy.

```swift
// Add and configure attachments.
for viewAttachmentEntity in rainbowModel.archAttachments {

    // Check whether there's an attachment.
    if let attachment = attachments.entity(for: "\(viewAttachmentEntity.title)ArchAttachmentEntity") {

        attachment.name = viewAttachmentEntity.title.rawValue

        // Add it as a subentity of the plane.
        plane?.addChild(attachment)

        // Set the scale and position.
        attachment.scale = viewAttachmentEntity.scale
        attachment.setPosition(viewAttachmentEntity.position, relativeTo: yellowArch)
    }
}
```

Key pattern:
1. `attachments.entity(for: id)` returns `ViewAttachmentEntity?`
2. `addChild(_:)` parents it under another entity
3. `setPosition(_:relativeTo:)` positions relative to a reference entity

Source: [Combining 2D and 3D Views in an Immersive App](https://developer.apple.com/documentation/realitykit/combining-2d-and-3d-views-in-an-immersive-app)

---

## 5. Scaling and Positioning Attachments Relative to 3D Content

Use bounding boxes to calculate appropriate scale and position values.

```swift
/// Updates the array containing the scale and position for each attachment entity.
func scaleAndPositionArches(yellowArchSize: BoundingBox) {
    // MARK: - Scaling properties

    // Set the x scale to be the same as the yellow arch.
    // Set the y scale to be double the yellow arch to account for the larger frame due to the SwiftUI view.
    var archScale = SIMD3(x: yellowArchSize.extents.x, y: yellowArchSize.max.y * 2, z: 1)

    // MARK: - Positioning properties

    // Set the y position to be the same as the yellow arch.
    let yPosition = yellowArchSize.min.y

    // Set the z position to be 0.1 meters back.
    var zPosition: Float = -0.1
    var position = SIMD3(x: 0, y: yPosition, z: zPosition)

    for (index, attachment) in rainbowModel.archAttachments.enumerated() {

        // Push the arch back by 0.1 meters.
        zPosition -= 0.1
        position.z = zPosition

        // Update the attachments in the view attachment array to include position and scale.
        rainbowModel.archAttachments[index] = ArchAttachment(title: attachment.title, position: position, scale: archScale)

        // Scale the next attachment to be 75% of the size of the previous arch.
        archScale *= 3 / 4
    }
}
```

Techniques:
- Use `BoundingBox.extents` and `.min`/`.max` to derive sizes
- Create depth layering by incrementing z-position (e.g., -0.1m per layer)
- Scale progressively (e.g., 75% of previous) for visual hierarchy

Source: [Combining 2D and 3D Views in an Immersive App](https://developer.apple.com/documentation/realitykit/combining-2d-and-3d-views-in-an-immersive-app)

---

## 6. Configuring Entities for Tap Gestures

Three components are needed: `InputTargetComponent`, `CollisionComponent`, and optionally `HoverEffectComponent`.

```swift
/// Sets the components necessary for hover and tap gestures.
func configureForTapGesture(entity: Entity) async {
    // Set the hover effect component.
    entity.components.set(HoverEffectComponent())

    // Find the `ModelComponent` to get the mesh and create a static mesh in the shape of the entity.
    guard let modelComponent = entity.components[ModelComponent.self] else { return }
    let entityMesh = modelComponent.mesh
    let shapeResource = try! await ShapeResource.generateStaticMesh(from: entityMesh)
    entity.components.set(CollisionComponent(shapes: [shapeResource]))

    // Set the input target component.
    entity.components.set(InputTargetComponent())
}
```

Required components for gesture recognition:
- `InputTargetComponent` -- enables the entity to receive system input
- `CollisionComponent` -- defines the shape used for hit testing
- `HoverEffectComponent` -- (optional) provides visual feedback on hover/gaze

Source: [Combining 2D and 3D Views in an Immersive App](https://developer.apple.com/documentation/realitykit/combining-2d-and-3d-views-in-an-immersive-app)

---

## 7. Handling Spatial Tap Gestures and Creating Attachments at Tap Locations

Convert tap coordinates from local entity space to scene space.

```swift
.simultaneousGesture(
    SpatialTapGesture()
        .targetedToAnyEntity()
        .onEnded { value in
            // Convert the tap location to the scene's coordinate space.
            var location3D = value.convert(value.location3D, from: .local, to: .scene)
            // Move the z index forward to ensure it doesn't overlap with the entity.
            location3D.z += 0.02

            // You don't need to set the position of attachments on entities relative
            // to the root entity, so pass `nil` here.
            // The system handles this with the location conversion.
            rainbowModel.tapAttachments.append(CloudTapAttachment(position: location3D, parent: nil))
        }
)
```

Key points:
- `SpatialTapGesture()` detects taps in 3D space
- `.targetedToAnyEntity()` allows tapping any entity with `InputTargetComponent`
- `value.convert(_:from:to:)` converts `Point3D` between coordinate spaces
- Offset z slightly (+0.02m) to prevent z-fighting with the tapped surface

Source: [Combining 2D and 3D Views in an Immersive App](https://developer.apple.com/documentation/realitykit/combining-2d-and-3d-views-in-an-immersive-app)

---

## 8. Adding Tap-Created Attachments to the Scene

Define lightweight attachment content and add it to the scene root.

**Defining the attachments:**

```swift
// Iterate over the tap attachments and provide content for each.
ForEach(rainbowModel.tapAttachments) { cloud in
    Attachment(id: cloud.position) {
        Image(systemName: "cloud.fill")
    }
}
```

**Adding to the scene in the update closure:**

```swift
for cloud in rainbowModel.tapAttachments {
    if let cloudEntity = attachments.entity(for: cloud.position) {
        // Scale the attachment larger and add it.
        cloudEntity.scale = [5, 5, 5]
        cloudEntity.name = "\(cloud.position)tapEntity"
        root.addChild(cloudEntity)

        // Set the position of the attachment.
        cloudEntity.setPosition(cloud.position, relativeTo: cloud.parent)
    }
}
```

Notes:
- Tap position can serve as both the unique attachment ID and the placement position
- When `relativeTo` is `nil`, the position is in absolute scene coordinates
- Scale the attachment entity to make small SwiftUI content visible in 3D space

Source: [Combining 2D and 3D Views in an Immersive App](https://developer.apple.com/documentation/realitykit/combining-2d-and-3d-views-in-an-immersive-app)

---

## 9. PresentationComponent -- Popover from Entity

Present a SwiftUI popover anchored to a RealityKit entity.

```swift
var presentationComponent = PresentationComponent(
    configuration: .popover(arrowEdge: .bottom),
    content: PresentedView()
        .glassBackgroundEffect()
        .presentationBreakthroughEffect(.prominent)
)

// Add to an entity
entity.components.set(presentationComponent)

// For continuous camera-facing behavior, also add:
entity.components.set(BillboardComponent())
```

- Popovers initially rotate to face the active camera
- Use `.glassBackgroundEffect()` for visionOS glass material
- Use `.presentationBreakthroughEffect(.prominent)` for the breakthrough visual
- Add `BillboardComponent` to make the popover continuously face the camera
- Requires visionOS 26.0+

Source: [PresentationComponent](https://developer.apple.com/documentation/realitykit/presentationcomponent)

---

## 10. PresentationComponent -- Breakthrough Effect

Configure breakthrough effects on presentation content.

```swift
HStack {
    Text(title)
        .breakthroughEffect(.subtle)

    Button(action: action, label: label)
        .breakthroughEffect(.subtle)
}
.glassBackgroundEffect()
.presentationBreakthroughEffect(.none)
```

Source: [PresentationComponent](https://developer.apple.com/documentation/realitykit/presentationcomponent)

---

## 11. Model3D -- Basic Usage

Asynchronously load and display a 3D model with a placeholder.

```swift
// Basic with placeholder
Model3D(named: "Robot-Drummer") { model in
    model
        .resizable()
        .aspectRatio(contentMode: .fit)
} placeholder: {
    ProgressView()
}

// From a remote URL
Model3D(url: URL(string: "https://example.com/robot.usdz")!)
    .frame(width: 300, height: 600)

// Remote URL with content modification
let url = URL(string: "https://example.com/robot.usdz")!
Model3D(url: url) { model in
    model.resizable()
} placeholder: {
    ProgressView()
}
.frame(width: 50, height: 50)
```

Important: `.resizable()` and similar modifiers must be applied to `ResolvedModel3D` inside the `content` closure, not to `Model3D` directly.

Source: [Model3D](https://developer.apple.com/documentation/realitykit/model3d)

---

## 12. Model3D -- Phase-Based Loading

Handle loading states explicitly using `Model3DPhase`.

```swift
let url = URL(string: "https://example.com/robot.usdz")!
Model3D(url: url) { phase in
    if let model = phase.model {
        model // Displays the loaded model
    } else if phase.error != nil {
        Color.red // Indicates an error
    } else {
        Color.blue // Acts as a placeholder
    }
}
```

Source: [Model3D](https://developer.apple.com/documentation/realitykit/model3d)

---

## 13. RealityViewLayoutOption -- Fixed Size Layout

Make a RealityView's frame match its content size.

```swift
struct ModelWrapperView: View {
    let modelName: String
    var body: some View {
        RealityView { content in
            let model = try? await Entity(named: modelName)
            if let model {
                content.add(model)
            }
        }
        .realityViewLayoutBehavior(.fixedSize)
    }
}
```

Layout options:
- `.flexible` -- default; takes up as much space as SwiftUI layout provides
- `.centered` -- centers visual content within a flexible frame
- `.fixedSize` -- fixes the frame size to equal the visual content size

Source: [RealityViewLayoutOption](https://developer.apple.com/documentation/realitykit/realityviewlayoutoption)
