---
name: visionos-arkit-ref
description: "Reference -- Complete ARKit for visionOS API reference including ARKitSession, HandTrackingProvider (27 joints, chirality, skeleton), WorldTrackingProvider (DeviceAnchor, WorldAnchor persistence, device anchor querying with queryDeviceAnchor), PlaneDetectionProvider (classifications, AnchorEntity planes for simple anchoring, PlaneDetectionProvider filtering for advanced plane selection), SceneReconstructionProvider (mesh geometry), ImageTrackingProvider, ObjectTrackingProvider (Create ML), BarcodeDetectionProvider (enterprise), RoomTrackingProvider (RoomAnchor.isCurrentRoom, RoomAnchor.contains, RoomAnchor.geometries, wall raycasting, room mesh visualization), authorization model (.handTracking, .worldSensing, .cameraAccess), shared world anchors (visionOS 26), scene reconstruction patterns (ShapeResource.generateStaticMesh from MeshAnchor, physics collision with real-world mesh, low-priority mesh generation, SceneReconstructionExample sample), plane detection patterns (two-tier: AnchorEntity planes without permission vs PlaneDetectionProvider with worldSensing, entity management for detected planes), world anchor tracking/persistence patterns (anchorUpdates delivers only nearby anchors, Digital Crown repositioning), room tracking patterns (RoomTrackingProvider setup, room mesh as occlusion, wall raycasting from device pose), device anchor querying (queryDeviceAnchor for device transform, AnchorEntity(.head) for head center). Use when implementing ARKit hand tracking, world tracking, plane detection, scene reconstruction, image/object tracking, room tracking, device anchor querying, or any spatial sensing on visionOS."
---

# ARKit for visionOS — Complete API Reference

> **Platform**: visionOS 1.0+ (specific features noted per section)
> **Framework**: `import ARKit`
> **Key Concept**: ARKit on visionOS is a **Swift-only, async/await-based** API. It does NOT use `ARSession` or `ARFrame` from iOS. Instead it uses `ARKitSession` with typed data providers.

---

## 14. Version Availability Summary

| Provider | visionOS 1.0 | visionOS 2.0+ | Notes |
|----------|:---:|:---:|-------|
| `ARKitSession` | Yes | Yes | Core session management |
| `HandTrackingProvider` | Yes | Yes | 27 joints, both hands |
| `WorldTrackingProvider` | Yes | Yes | Device anchor, world anchors |
| `PlaneDetectionProvider` | Yes | Yes | 7 classification types |
| `SceneReconstructionProvider` | Yes | Yes | Environment mesh |
| `ImageTrackingProvider` | Yes | Yes | 2D image detection |
| `ObjectTrackingProvider` | — | Yes | 3D object tracking via Create ML |
| `BarcodeDetectionProvider` | — | Yes | Enterprise API only |
| `RoomTrackingProvider` | — | Yes | Room-level spatial understanding |
| `SharedCoordinateSpaceProvider` | — | — | visionOS 26+ (SharePlay integration) |

### Full Space Requirement

| Provider | Requires Immersive Space |
|----------|:---:|
| `HandTrackingProvider` (`.anchorUpdates`) | No (works in Shared Space) |
| `HandTrackingProvider` (`.latestAnchors`) | No |
| `WorldTrackingProvider` (`.queryDeviceAnchor`) | **Yes** (Full Space only) |
| `WorldTrackingProvider` (world anchors) | **Yes** |
| `PlaneDetectionProvider` | **Yes** |
| `SceneReconstructionProvider` | **Yes** |
| `ImageTrackingProvider` | No |
| `ObjectTrackingProvider` | No |
| `BarcodeDetectionProvider` | **Yes** |
| `RoomTrackingProvider` | **Yes** |

---


---

## 15. Scene Reconstruction Patterns

Source: [Incorporating real-world surroundings in an immersive experience](https://developer.apple.com/documentation/visionos/incorporating-real-world-surroundings-in-an-immersive-experience)

Sample: SceneReconstructionExample

### 15.1 Session Setup

Requires `ARKitSession.AuthorizationType.worldSensing` and Info.plist usage description.

```swift
RealityView { content in
    content.add(model.setupContentEntity())
}
.task {
    if model.dataProvidersAreSupported && model.isReadyToRun {
        try await model.session.run([model.sceneReconstruction, model.handTracking])
    }
}
.task(priority: .low) {
    await model.processReconstructionUpdates()
}
```

### 15.2 Processing Mesh Updates with Physics

```swift
func processReconstructionUpdates() async {
    for await update in sceneReconstruction.anchorUpdates {
        let meshAnchor = update.anchor
        guard let shape = try? await ShapeResource.generateStaticMesh(from: meshAnchor) else { continue }

        switch update.event {
        case .added:
            let entity = ModelEntity()
            entity.transform = Transform(matrix: meshAnchor.originFromAnchorTransform)
            entity.collision = CollisionComponent(shapes: [shape], isStatic: true)
            entity.physicsBody = PhysicsBodyComponent(mode: .static)
            entity.components.set(InputTargetComponent())
            meshEntities[meshAnchor.id] = entity
            contentEntity.addChild(entity)
        case .updated:
            guard let entity = meshEntities[meshAnchor.id] else { continue }
            entity.transform = Transform(matrix: meshAnchor.originFromAnchorTransform)
            entity.collision?.shapes = [shape]
        case .removed:
            meshEntities[meshAnchor.id]?.removeFromParent()
            meshEntities.removeValue(forKey: meshAnchor.id)
        }
    }
}
```

### 15.3 Key Rules

- Scene reconstruction meshes **only support `PhysicsBodyMode.static`**
- Each mesh section updates `originFromAnchorTransform` independently
- Use **low-priority tasks** for `generateStaticMesh` (computationally expensive)
- Only available in **immersive spaces** (not shared space)
- Best suited for `.mixed` immersion style (`.full` doesn't need real-world mesh)
- Debug visualization: Xcode > Enable Visualizations > Collision Shapes

### 15.4 Safety Warning

Be mindful of content volume in `.mixed` spaces — content that fills significant screen area can prevent the user from seeing real-world hazards. Use `.full` style for heavily immersive content.

---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
