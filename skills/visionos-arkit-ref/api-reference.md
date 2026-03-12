# API Reference

## 11. Shared Anchors (visionOS 26+)

### Overview

visionOS 26 introduces the ability to share world anchors with nearby users via SharePlay. This enables collaborative AR experiences where multiple users see virtual content in the same physical location.

**Availability**: visionOS 26+
**Framework**: Uses `GroupActivities` + ARKit

### SharedCoordinateSpaceProvider

Establishes a shared coordinate system between nearby devices.

```swift
import ARKit
import GroupActivities

let sharedSpace = SharedCoordinateSpaceProvider()
try await session.run([sharedSpace, worldTracking])
```

### Workflow

1. **Start a SharePlay session** using GroupActivities.
2. **Run SharedCoordinateSpaceProvider** on all participating devices.
3. **Create a WorldAnchor** on one device and share the anchor ID.
4. **Other devices receive** the shared anchor through their WorldTrackingProvider updates.

### Sharing a World Anchor via SharePlay

```swift
// Device A: Create and share an anchor
let worldAnchor = WorldAnchor(originFromAnchorTransform: transform)
try await worldTracking.addAnchor(worldAnchor)

// Share the anchor ID over the GroupActivities session
// (Use your GroupSessionMessenger to send the UUID)
let message = SharedAnchorMessage(anchorID: worldAnchor.id)
try await messenger.send(message)
```

```swift
// Device B: Receive the shared anchor
// The shared anchor appears via worldTracking.anchorUpdates
for await update in worldTracking.anchorUpdates {
    if update.anchor.id == receivedAnchorID {
        // Shared anchor relocalized on this device
        let sharedTransform = update.anchor.originFromAnchorTransform
        // Place collaborative content here
    }
}
```

### Key Considerations

- All devices must be in the **same physical space** for shared coordinate alignment.
- The `SharedCoordinateSpaceProvider` handles the spatial alignment between devices automatically.
- Shared anchors rely on the world tracking system; ensure `.worldSensing` authorization is granted.
- SharePlay session management is handled through the standard `GroupActivities` framework.

---

## 11.1. Device Anchor Querying

Source: [Placing entities using head and device transform](https://developer.apple.com/documentation/visionos/placing-entities-using-head-and-device-transform)

| Method | What it returns | Requires Immersive Space | Authorization |
|--------|----------------|:---:|:---:|
| `queryDeviceAnchor(atTimestamp:)` | Device transform (NOT head center) | **Yes** | None |
| `AnchorEntity(.head)` | Head center anchor (cannot read transform — returns identity) | **Yes** | None |

- Use `CACurrentMediaTime()` for the timestamp parameter
- For low-latency device pose with Compositor Services, use `queryDeviceAnchor(atTimestamp:)`

## 11.2. Plane Detection Approaches

Source: [Placing content on detected planes](https://developer.apple.com/documentation/visionos/placing-content-on-detected-planes)
Sample: ObjectPlacementExample (visionOS 26.0+)

| Approach | API | Authorization | Use Case |
|----------|-----|:---:|-----------|
| Simple | `AnchorEntity(.plane(...))` | None | Basic plane anchoring, no plane selection |
| Advanced | `PlaneDetectionProvider` | `.worldSensing` | Specific plane selection, real-time tracking, filtering by classification |

## 11.3. World Anchor Tracking

Source: [Tracking points in world space](https://developer.apple.com/documentation/visionos/tracking-points-in-world-space)

**Key behaviors:**
- ARKit only persists UUID and pose — app must persist semantic meaning
- `anchorUpdates` only delivers **nearby** anchors, not all ever created
- Digital Crown space repositioning updates all anchor positions relative to new world origin

## 11.4. Room Tracking API

Source: [Building local experiences with room tracking](https://developer.apple.com/documentation/visionos/building-local-experiences-with-room-tracking)
Sample: BuildingLocalExperiencesWithRoomTracking (visionOS 2.0+)

| API | Description |
|-----|-------------|
| `RoomAnchor.isCurrentRoom` | Person is in this room |
| `RoomAnchor.geometry` | Room mesh geometry |
| `RoomAnchor.contains(_:)` | Point inside room check |
| `RoomAnchor.geometries(of: .wall)` | Wall-specific geometry |

**Requirements:** `.worldSensing` authorization, `NSWorldSensingUsageDescription` in Info.plist

**Limitations:** Not supported outdoors or in Travel Mode. Degraded by clutter, large furniture, very large spaces, low light.

---

## 12. Anchor Persistence Summary

| Anchor Type | Persistent Across Sessions | How to Persist |
|-------------|---------------------------|---------------|
| `HandAnchor` | No | Real-time only |
| `DeviceAnchor` | No | Real-time only |
| `WorldAnchor` | **Yes** (automatic) | System persists automatically; save `id` in your app |
| `PlaneAnchor` | No | Re-detected each session |
| `MeshAnchor` | No | Re-generated each session |
| `ImageAnchor` | No | Re-detected each session |
| `ObjectAnchor` | No | Re-detected each session |
| `BarcodeAnchor` | No | Re-detected each session |
| `RoomAnchor` | No | Re-detected each session |

---

## Quick Reference: Common Imports

```swift
import ARKit          // All ARKit types and providers
import RealityKit     // Entity, ModelComponent, MeshResource, etc.
import SwiftUI        // Views and scene types
import Spatial         // Pose3D, AffineTransform3D (visionOS geometry)
```
