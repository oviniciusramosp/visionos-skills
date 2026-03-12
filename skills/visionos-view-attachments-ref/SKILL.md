---
name: visionos-view-attachments-ref
description: >
  Reference for RealityKit View Attachments and Presentation APIs on visionOS.
  Covers ViewAttachmentEntity, ViewAttachmentComponent, Attachment, RealityViewAttachments,
  AttachmentContentBuilder, PresentationComponent, TextComponent, Model3D,
  RealityViewCameraContent, RealityViewLayoutOption, RealityCoordinateSpaceConverting,
  SceneRealityCoordinateSpace, CameraRealityCoordinateSpace, and coordinate space conversions.
  Use this skill when building visionOS apps that combine 2D SwiftUI views with 3D RealityKit
  content, including placing SwiftUI views as attachments in immersive spaces, presenting
  modal content from entities, rendering text in 3D scenes, and converting between coordinate spaces.
user-invocable: true
---

# visionOS View Attachments and Presentation Reference

## Overview

View attachments allow you to embed SwiftUI views directly into a RealityKit 3D scene. Each attachment is a SwiftUI view that RealityKit renders as an entity, enabling you to place 2D UI elements (buttons, labels, images) at specific positions in 3D space relative to other entities.

The overall pattern is:

1. **Define attachments** in the `attachments` closure of a `RealityView` using the `Attachment(id:)` builder.
2. **Retrieve attachment entities** in the `update` closure via `attachments.entity(for: id)`, which returns a `ViewAttachmentEntity`.
3. **Position and parent** the attachment entity in the scene hierarchy like any other `Entity`.

## Key Concepts

- **RealityView** is the SwiftUI container for all RealityKit content. It provides `make`, `update`, and `attachments` closures.
- **Attachment** wraps a SwiftUI view with a hashable ID so it can be retrieved as a `ViewAttachmentEntity`.
- **ViewAttachmentEntity** is an `Entity` subclass that renders a SwiftUI view in 3D space. It has a `.attachment` property of type `ViewAttachmentComponent`.
- **ViewAttachmentComponent** holds the bounding box and ID of the attached view. It can also be created directly with `init(rootView:)`.
- **PresentationComponent** presents SwiftUI modal content (popovers) from an entity. Popovers initially face the camera; add `BillboardComponent` for continuous facing.
- **TextComponent** renders attributed strings on a rounded-rectangle mesh at an entity's location, useful for lightweight text without full SwiftUI attachments.
- **Model3D** is a SwiftUI view for asynchronously loading and displaying 3D models (USD/Reality files) without needing a full `RealityView`.

## Critical Rules

1. **Always set both `InputTargetComponent` and `CollisionComponent`** on entities that should respond to gestures (taps, drags).
2. **Convert coordinates** from local to scene space when positioning attachments at gesture locations: `value.convert(value.location3D, from: .local, to: .scene)`.
3. **Attachment IDs must be unique** -- each `Attachment(id:)` needs a distinct `AnyHashable` identifier.
4. **Attachments must be retrieved in the `update` closure**, not the `make` closure, because they are created after the initial content setup.
5. **Use `setPosition(_:relativeTo:)`** for positioning attachments relative to other entities, or pass `nil` for absolute scene positioning.
6. **PresentationComponent** requires visionOS 26.0+. Use `.glassBackgroundEffect()` and `.presentationBreakthroughEffect()` for proper visual integration.
7. **TextComponent** uses CoreGraphics coordinate space (origin upper-left). Canvas world-size may differ from specified size due to parent transform inheritance.

## Coordinate Spaces

- **SceneRealityCoordinateSpace** (`.scene`) -- The origin of the RealityKit scene. On visionOS in an immersive space, this is the ARKit world origin.
- **CameraRealityCoordinateSpace** (`.camera`) -- The active camera's coordinate space.
- **RealityCoordinateSpaceConverting** protocol -- Enables conversion between SwiftUI `CoordinateSpace` and RealityKit entity coordinate spaces. Conforming types: `EntityTargetValue`, `RealityViewContent`.

## File References

- **[examples.md](./examples.md)** -- All Swift code examples organized by topic
- **[api-reference.md](./api-reference.md)** -- Complete API signatures for all covered types

## Source Documentation

- [Views and Attachments (API Collection)](https://developer.apple.com/documentation/realitykit/presentation-views-and-attachments)
- [Combining 2D and 3D Views in an Immersive App (Sample Code)](https://developer.apple.com/documentation/realitykit/combining-2d-and-3d-views-in-an-immersive-app)
