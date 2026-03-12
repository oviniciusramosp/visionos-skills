---
name: visionos-volumes-ref
description: >
  Comprehensive reference for visionOS volumes, spatial layouts, and SwiftUI+RealityKit
  interoperability patterns. Covers volume creation and sizing, volumetric coordinate systems,
  content clipping and clipping margins, @PhysicalMetric unit conversion, surface snapping,
  Dynamic Bounds (content overflow beyond window/volume boundaries), position persistence across reboots,
  spatial layouts (depthAlignment, rotation3DLayout, RadialLayout, onGeometryChange3D),
  SwiftUI-RealityKit interop (ViewAttachmentComponent, PresentationComponent, observable
  entities, billboard positioning, scale management), volume lifecycle, and advanced
  volumetric UI patterns from Apple sample projects (Canyon Crosser, Diorama, Swift Splash).
  Activate when building volumetric apps, spatial layouts, SwiftUI+RealityKit interop,
  or volume-specific patterns on visionOS / Apple Vision Pro.
user-invocable: true
---

# visionOS Volumes & Spatial Interop -- API Reference

Platform: visionOS 1.0+ (volumes), visionOS 26+ (spatial layouts, observable entities)

WWDC Sessions: 25-274 "Better together: SwiftUI and RealityKit", 25-273 "Meet SwiftUI spatial layout", 25-290 "Set the scene with SwiftUI in visionOS", 22-10056 "Compose custom layouts with SwiftUI"

Sample Projects: Canyon Crosser, Diorama, Swift Splash

---

## 2. Key Concepts

- **Coordinate system**: origin at center, Y up, Z toward viewer. 1 unit = 1 point (SwiftUI) or 1 meter (RealityKit)
- **Content clipping**: volume boundaries clip content; use `preferredWindowClippingMargins` (visionOS 26+) for soft edges
- **Surface snapping** (visionOS 26+): volumes snap to tables/floors via `surfaceSnappingInfo` environment value
- **Dynamic Bounds** (visionOS 26+): content can visually overflow volume boundaries for immersive effects
- **Position persistence** (visionOS 26+): volumes remember positions across reboots
- **Viewpoint detection** (visionOS 2.0+): `.onVolumeViewpointChange` reacts to user viewing direction
- **@PhysicalMetric**: converts points to meters accounting for scale and accessibility zoom

See [api-reference.md](api-reference.md) for full API signatures, modifier tables, and environment values.

---

## 3. Critical Rules

1. **Volume content is clipped** at boundaries -- use `preferredWindowClippingMargins` for soft edges
2. **Volumes are immutable in visionOS 1.x** -- use frame constraints + `.windowResizability(.contentSize)` for visionOS 2.0+
3. **RealityKit uses meters, SwiftUI uses points** -- convert when mixing coordinate systems
4. **ViewAttachmentComponent needs inverse scale**; PresentationComponent does NOT
5. **Observable entity modifications** cause full component re-evaluation -- scope components tightly
6. **Never observe and modify same property in same view** -- causes infinite SwiftUI update loops
7. **Baseplate is at volume bottom** -- use `Spacer()` in VStack to push content down
8. **rotation3DLayout requires counter-rotation** on children to keep them upright
9. **Always add HoverEffectComponent** to interactive entities in volumes
10. **Test volumeWorldAlignment** with both `.automatic` and `.gravityAligned` -- behavior differs significantly when user lifts the volume


---

## Supporting Reference Files

- See [api-reference.md](api-reference.md) for full API signatures, modifier tables, environment values, and component details
- See [examples.md](examples.md) for complete code examples and patterns
