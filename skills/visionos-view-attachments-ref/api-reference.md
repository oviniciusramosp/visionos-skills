# View Attachments and Presentation -- API Reference

Complete API signatures for all types covered by this skill.

---

## Table of Contents

1. [ViewAttachmentEntity](#viewattachmententity)
2. [ViewAttachmentComponent](#viewattachmentcomponent)
3. [Attachment](#attachment)
4. [RealityViewAttachments](#realityviewattachments)
5. [AttachmentContentBuilder](#attachmentcontentbuilder)
6. [PresentationComponent](#presentationcomponent)
7. [TextComponent](#textcomponent)
8. [Model3D](#model3d)
9. [RealityViewCameraContent](#realityviewcameracontent)
10. [RealityViewLayoutOption](#realityviewlayoutoption)
11. [RealityCoordinateSpaceConverting](#realitycoordinatespaceconverting)
12. [SceneRealityCoordinateSpace](#scenerealitycoordinatespace)
13. [CameraRealityCoordinateSpace](#camerarealitycoordinatespace)

---

## ViewAttachmentEntity

An `Entity` subclass that renders a SwiftUI view in a RealityKit scene. Retrieved from `RealityViewAttachments.entity(for:)` in the `update` closure of a `RealityView`.

**Declaration:**

```swift
@MainActor
class ViewAttachmentEntity : Entity
```

**Platforms:** visionOS 1.0+

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `attachment` | `ViewAttachmentComponent` | The attachment component describing the rendered SwiftUI view. |

### Inherited from Entity

| Method / Property | Signature | Description |
|-------------------|-----------|-------------|
| `setPosition(_:relativeTo:)` | `func setPosition(_ position: SIMD3<Float>, relativeTo referenceEntity: Entity?)` | Sets the entity's position relative to another entity, or scene origin if `nil`. |
| `addChild(_:)` | `func addChild(_ child: Entity)` | Adds a child entity to this entity's hierarchy. |
| `scale` | `var scale: SIMD3<Float>` | The scale of the entity relative to its parent. |
| `position` | `var position: SIMD3<Float>` | The position of the entity relative to its parent. |
| `name` | `var name: String` | A name for identifying the entity. |
| `components` | `var components: Entity.ComponentSet` | The set of components attached to this entity. |

---

## ViewAttachmentComponent

A component that holds metadata about an attached SwiftUI view, including its bounding extent and identifier. Can also be created directly to attach a SwiftUI view to any entity without using the `RealityView` attachments closure.

**Declaration:**

```swift
struct ViewAttachmentComponent : Component
```

**Platforms:** visionOS 1.0+

### Initializers

| Initializer | Signature | Description |
|-------------|-----------|-------------|
| `init()` | `init()` | Creates a default attachment component. |
| `init(rootView:)` | `init<V: View>(rootView: V)` | Creates an attachment component that renders the given SwiftUI view. visionOS 26.0+. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `boundingBoxExtent` | `SIMD3<Float>` | The 3D size of the rendered attachment content in meters. Read-only. |
| `attachmentID` | `AnyHashable?` | The identifier associated with this attachment, matching the `Attachment(id:)` used to create it. |

### Static Properties

| Property | Type | Description |
|----------|------|-------------|
| `Component.componentType` | `ViewAttachmentComponent.Type` | The component type for use with `Entity.ComponentSet`. |

---

## Attachment

A SwiftUI view wrapper that associates a hashable identifier with a view, enabling it to be retrieved as a `ViewAttachmentEntity` in a `RealityView` update closure.

**Declaration:**

```swift
struct Attachment<ID: Hashable, Content: View> : View
```

**Platforms:** visionOS 1.0+

### Initializers

| Initializer | Signature | Description |
|-------------|-----------|-------------|
| `init(id:content:)` | `init(id: ID, @ViewBuilder content: () -> Content)` | Creates an attachment with the given identifier and SwiftUI view content. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | `ID` | The hashable identifier used to retrieve this attachment via `attachments.entity(for:)`. |

### Usage Pattern

```swift
Attachment(id: "myLabel") {
    Text("Hello")
        .padding()
        .glassBackgroundEffect()
}
```

---

## RealityViewAttachments

A collection of attachment entities created from the `attachments` closure of a `RealityView`. Provided as a parameter to the `update` closure.

**Declaration:**

```swift
@MainActor
struct RealityViewAttachments
```

**Platforms:** visionOS 1.0+

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `entity(for:)` | `func entity(for id: some Hashable) -> ViewAttachmentEntity?` | Returns the `ViewAttachmentEntity` associated with the given attachment ID, or `nil` if not found. |

### Usage Context

`RealityViewAttachments` appears as the `attachments` parameter in the `RealityView` update closure:

```swift
RealityView { content in
    // make closure -- no attachments parameter here
} update: { content, attachments in
    // attachments: RealityViewAttachments
    if let entity = attachments.entity(for: "myLabel") {
        content.add(entity)
    }
} attachments: {
    Attachment(id: "myLabel") { Text("Hello") }
}
```

---

## AttachmentContentBuilder

A result builder that constructs the list of `Attachment` views inside the `attachments` closure of a `RealityView`.

**Declaration:**

```swift
@resultBuilder
struct AttachmentContentBuilder
```

**Platforms:** visionOS 1.0+

### Builder Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `buildBlock` | `static func buildBlock<C: View>(_ content: C) -> C` | Builds a single attachment expression. |
| `buildOptional` | `static func buildOptional<C: View>(_ content: C?) -> C?` | Supports `if` statements without `else`. |
| `buildEither(first:)` | `static func buildEither<T: View, F: View>(first: T) -> _ConditionalContent<T, F>` | Supports `if`/`else` branches (true branch). |
| `buildEither(second:)` | `static func buildEither<T: View, F: View>(second: F) -> _ConditionalContent<T, F>` | Supports `if`/`else` branches (false branch). |
| `buildArray` | `static func buildArray<C: View>(_ components: [C]) -> some View` | Supports `for`/`in` loops over collections. |

### Usage

The `attachments` closure on `RealityView` is annotated with `@AttachmentContentBuilder`, so standard SwiftUI control flow (`if`, `ForEach`, `switch`) works inside it:

```swift
} attachments: {
    ForEach(items) { item in
        Attachment(id: item.id) {
            ItemView(item: item)
        }
    }
}
```

---

## PresentationComponent

A RealityKit component that presents SwiftUI modal content (popovers) anchored to an entity. The popover initially rotates to face the active camera.

**Declaration:**

```swift
struct PresentationComponent : Component
```

**Platforms:** visionOS 26.0+

### Initializers

| Initializer | Signature | Description |
|-------------|-----------|-------------|
| `init(configuration:content:)` | `init<Content: View>(configuration: PresentationComponent.Configuration, content: Content)` | Creates a presentation component with the given configuration and SwiftUI content. |
| `init(configuration:content:)` | `init<Content: View>(configuration: PresentationComponent.Configuration, @ViewBuilder content: () -> Content)` | ViewBuilder variant. |

### Configuration

| Case | Signature | Description |
|------|-----------|-------------|
| `.popover(arrowEdge:)` | `static func popover(arrowEdge: Edge) -> Configuration` | A popover presentation with an arrow pointing toward the specified edge. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `configuration` | `PresentationComponent.Configuration` | The presentation style (currently `.popover`). |
| `isPresented` | `Bool` | Whether the presentation is currently visible. Default `true` when added. |

### Related View Modifiers

| Modifier | Signature | Description |
|----------|-----------|-------------|
| `.glassBackgroundEffect()` | `func glassBackgroundEffect() -> some View` | Applies the visionOS glass material to the presented content. |
| `.presentationBreakthroughEffect(_:)` | `func presentationBreakthroughEffect(_ style: BreakthroughEffectStyle) -> some View` | Controls how the presentation breaks through surrounding content. Styles: `.none`, `.subtle`, `.prominent`. |
| `.breakthroughEffect(_:)` | `func breakthroughEffect(_ style: BreakthroughEffectStyle) -> some View` | Applies a breakthrough effect to individual views within the presentation. |

### Usage

```swift
var presentationComponent = PresentationComponent(
    configuration: .popover(arrowEdge: .bottom),
    content: PresentedView()
        .glassBackgroundEffect()
        .presentationBreakthroughEffect(.prominent)
)
entity.components.set(presentationComponent)
entity.components.set(BillboardComponent()) // continuous camera-facing
```

---

## TextComponent

A RealityKit component that renders an attributed string on a rounded-rectangle mesh at an entity's location. Useful for lightweight text labels without full SwiftUI attachments.

**Declaration:**

```swift
struct TextComponent : Component
```

**Platforms:** visionOS 26.0+

### Initializers

| Initializer | Signature | Description |
|-------------|-----------|-------------|
| `init()` | `init()` | Creates a default empty text component. |
| `init(attributedString:size:cornerRadius:)` | `init(attributedString: NSAttributedString, size: CGSize, cornerRadius: Float)` | Creates a text component with the specified text, canvas size, and corner radius. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `attributedString` | `NSAttributedString` | The attributed string to render. Supports `NSAttributedString` attributes (font, color, paragraph style, etc.). |
| `size` | `CGSize` | The canvas size in CoreGraphics points. Origin is upper-left. |
| `cornerRadius` | `Float` | The corner radius of the background rounded rectangle in meters. |
| `backgroundColor` | `CGColor?` | The background fill color of the rounded rectangle. |

### Notes

- Uses CoreGraphics coordinate space (origin upper-left).
- Canvas world-size may differ from specified `size` due to parent transform scale inheritance.
- For rich interactive content, prefer `ViewAttachmentComponent` or `Attachment` instead.

---

## Model3D

A SwiftUI view that asynchronously loads and displays a 3D model from a USD or Reality file. Does not require a full `RealityView`.

**Declaration:**

```swift
struct Model3D<Content> : View
```

**Platforms:** visionOS 1.0+, macOS 14.0+, iOS 17.0+

### Initializers

| Initializer | Signature | Description |
|-------------|-----------|-------------|
| `init(named:bundle:)` | `init(named name: String, bundle: Bundle? = nil)` | Loads a model by name from the given bundle (or main bundle). |
| `init(named:bundle:content:placeholder:)` | `init(named name: String, bundle: Bundle? = nil, @ViewBuilder content: @escaping (ResolvedModel3D) -> Content, @ViewBuilder placeholder: () -> some View)` | Loads by name with custom content and placeholder views. |
| `init(url:)` | `init(url: URL)` | Loads a model from a remote or local URL. |
| `init(url:content:placeholder:)` | `init(url: URL, @ViewBuilder content: @escaping (ResolvedModel3D) -> Content, @ViewBuilder placeholder: () -> some View)` | Loads from URL with custom content and placeholder views. |
| `init(url:content:)` | `init(url: URL, @ViewBuilder content: @escaping (Model3DPhase) -> Content)` | Phase-based loading with explicit state handling. |
| `init(named:bundle:content:)` | `init(named name: String, bundle: Bundle? = nil, @ViewBuilder content: @escaping (Model3DPhase) -> Content)` | Phase-based loading by name. |

### ResolvedModel3D Modifiers

These modifiers apply to `ResolvedModel3D` inside the `content` closure, **not** to `Model3D` directly:

| Modifier | Signature | Description |
|----------|-----------|-------------|
| `.resizable()` | `func resizable() -> some View` | Makes the model resizable within its frame. |
| `.aspectRatio(contentMode:)` | `func aspectRatio(contentMode: ContentMode) -> some View` | Constrains the model's aspect ratio. |

### Model3DPhase

| Case | Description |
|------|-------------|
| `.empty` | No model loaded yet (loading in progress). |
| `.success(ResolvedModel3D)` | Model loaded successfully. |
| `.failure(Error)` | Loading failed with an error. |

| Property | Type | Description |
|----------|------|-------------|
| `model` | `ResolvedModel3D?` | The loaded model if in `.success` phase, otherwise `nil`. |
| `error` | `Error?` | The error if in `.failure` phase, otherwise `nil`. |

---

## RealityViewCameraContent

Provides access to the active camera in a `RealityView`, enabling camera-relative positioning and coordinate space conversions.

**Declaration:**

```swift
@MainActor
struct RealityViewCameraContent
```

**Platforms:** visionOS 2.0+

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `transform` | `Transform` | The camera's current transform (position and orientation) in scene space. |

### Accessing Camera Content

Camera content is accessed through `RealityViewContent`:

```swift
RealityView { content in
    if let camera = content.camera {
        let cameraPosition = camera.transform.translation
    }
}
```

---

## RealityViewLayoutOption

Controls how a `RealityView` sizes itself within a SwiftUI layout.

**Declaration:**

```swift
enum RealityViewLayoutOption
```

**Platforms:** visionOS 2.0+, macOS 15.0+, iOS 18.0+

### Cases

| Case | Description |
|------|-------------|
| `.flexible` | Default. The view takes up as much space as SwiftUI layout provides. |
| `.centered` | Centers visual content within a flexible frame. |
| `.fixedSize` | Fixes the frame size to equal the visual content size. |

### View Modifier

| Modifier | Signature | Description |
|----------|-----------|-------------|
| `.realityViewLayoutBehavior(_:)` | `func realityViewLayoutBehavior(_ option: RealityViewLayoutOption) -> some View` | Sets the layout behavior on a `RealityView`. |

### Usage

```swift
RealityView { content in
    let model = try? await Entity(named: "Robot")
    if let model { content.add(model) }
}
.realityViewLayoutBehavior(.fixedSize)
```

---

## RealityCoordinateSpaceConverting

A protocol that enables conversion between SwiftUI coordinate spaces and RealityKit entity coordinate spaces.

**Declaration:**

```swift
protocol RealityCoordinateSpaceConverting
```

**Platforms:** visionOS 1.0+

### Conforming Types

- `EntityTargetValue` -- gesture values targeted to entities
- `RealityViewContent` -- the content parameter in `RealityView` closures

### Required Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `convert(_:from:to:)` | `func convert(_ point: Point3D, from source: some CoordinateSpaceProtocol, to target: some CoordinateSpaceProtocol) -> Point3D` | Converts a 3D point between coordinate spaces. |
| `convert(_:from:to:)` | `func convert(_ point: Point3D, from source: Entity, to target: Entity) -> Point3D` | Converts a 3D point between two entity-local coordinate spaces. |
| `convert(_:from:to:)` | `func convert(_ point: Point3D, from source: some CoordinateSpaceProtocol, to target: Entity) -> Point3D` | Converts from a SwiftUI coordinate space to an entity-local space. |
| `convert(_:from:to:)` | `func convert(_ point: Point3D, from source: Entity, to target: some CoordinateSpaceProtocol) -> Point3D` | Converts from an entity-local space to a SwiftUI coordinate space. |

### Common Coordinate Spaces

| Space | Access | Description |
|-------|--------|-------------|
| `.local` | Built-in SwiftUI | The local coordinate space of the gesture target entity. |
| `.scene` | `SceneRealityCoordinateSpace` | The RealityKit scene origin. |
| `.camera` | `CameraRealityCoordinateSpace` | The active camera coordinate space. |

### Usage

```swift
SpatialTapGesture()
    .targetedToAnyEntity()
    .onEnded { value in
        let scenePos = value.convert(value.location3D, from: .local, to: .scene)
    }
```

---

## SceneRealityCoordinateSpace

A coordinate space representing the origin of the RealityKit scene. On visionOS in an immersive space, this corresponds to the ARKit world origin.

**Declaration:**

```swift
struct SceneRealityCoordinateSpace : CoordinateSpaceProtocol
```

**Platforms:** visionOS 1.0+

### Access

| Property | Type | Description |
|----------|------|-------------|
| `.scene` | `SceneRealityCoordinateSpace` | Static shorthand for the scene coordinate space. Available as an extension on `CoordinateSpaceProtocol`. |

### Usage

```swift
// Convert from entity-local to scene space
let scenePosition = value.convert(value.location3D, from: .local, to: .scene)

// Convert from scene to entity-local space
let localPosition = value.convert(scenePosition, from: .scene, to: .local)
```

---

## CameraRealityCoordinateSpace

A coordinate space representing the active camera's position and orientation.

**Declaration:**

```swift
struct CameraRealityCoordinateSpace : CoordinateSpaceProtocol
```

**Platforms:** visionOS 2.0+

### Access

| Property | Type | Description |
|----------|------|-------------|
| `.camera` | `CameraRealityCoordinateSpace` | Static shorthand for the camera coordinate space. Available as an extension on `CoordinateSpaceProtocol`. |

### Usage

```swift
// Convert a point from scene space to camera-relative space
let cameraRelative = value.convert(scenePoint, from: .scene, to: .camera)

// Position content relative to the camera
let inFrontOfCamera = value.convert(
    Point3D(x: 0, y: 0, z: -1), // 1 meter in front
    from: .camera,
    to: .scene
)
```
