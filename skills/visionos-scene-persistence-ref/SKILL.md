---
name: visionos-scene-persistence-ref
description: >
  Comprehensive API reference for visionOS scene persistence and world anchors. Covers
  WorldAnchor, WorldTrackingProvider, ARKitSession lifecycle, AnchorUpdate events,
  AnchorEntity bridging, persistence workflow (save/restore/delete), SpatialTrackingSession,
  and SharePlay anchor sharing. visionOS 26: scene/window persistence across restarts
  (.defaultLaunchBehavior, .restorationBehavior), destruction conditions, singleton Window pattern,
  surface snapping, Quick Look 3D persistence.
  Activate when working with persistent 3D content, world anchors, spatial persistence,
  save/restore of virtual objects, or world tracking on visionOS / Apple Vision Pro.
user-invocable: true
---

# visionOS Scene Persistence -- Overview

Platform: visionOS 1.0+

WWDC Sessions: 23-10082 "Evolve your ARKit app for spatial experiences", 24-10100 "Build a spatial drawing app", WWDC25 "What's new in ARKit", 25-290 "Set the scene with SwiftUI in visionOS"

Apple Sample: "Saving and loading world data" (developer.apple.com/documentation/visionos/saving-and-loading-world-data)

---

## Key Concepts

### WorldAnchor Persistence

- `WorldAnchor` is a struct (not class) conforming to `Sendable, Trackable`
- Anchors are **automatically persisted by the system** once added via `WorldTrackingProvider`
- No manual serialization needed -- the system handles storage
- Use the anchor's `id` (UUID) as a key to associate your own app data (model name, state, etc.)

### Core Workflow

1. **Setup**: Create `ARKitSession` + `WorldTrackingProvider`, request `.worldSensing` authorization
2. **Place**: Create `WorldAnchor` at transform, call `worldTracking.addAnchor()`, save your app-specific mapping
3. **Restore**: Listen to `worldTracking.anchorUpdates` -- `.added` fires for both new and restored anchors
4. **Delete**: Call `worldTracking.removeAnchor()`, clean up your app data and scene entities

### ARKitSession Requirements

- Requires `NSWorldSensingUsageDescription` in Info.plist
- WorldTrackingProvider requires ImmersiveSpace -- cannot persist in windows/volumes
- Always check authorization status before running providers

### AnchorEntity (RealityKit Bridge)

- Bridges ARKit anchors to RealityKit scene graph
- Automatically tracks anchor position -- no manual transform updates needed
- Targets: `.world(transform:)`, `.hand()`, `.head`, `.plane()`

### Scene/Content Persistence (visionOS 26)

Windows, scenes, and Quick Look 3D content persist and reappear in the same place after restart.

Key modifiers:
- `.defaultLaunchBehavior(.suppressed)` -- suppress window creation on launch
- `.restorationBehavior(.disabled)` -- disable persistence/restoration across sessions
- `.destructionConditions(.all)` -- allow system to destroy scene when not visible
- Use `Window` (not `WindowGroup`) for singleton windows

---

## Critical Rules

1. **WorldAnchor persistence is automatic** -- the system stores anchors; you only store your mapping (anchor ID -> app data)
2. **Always handle `.added` in anchorUpdates** -- this fires both for new anchors AND restored anchors from previous sessions
3. **Check `isTracked`** before using `originFromAnchorTransform` -- untracked anchors may have stale transforms
4. **Use anchor `id` as your persistence key** -- UUID is stable across sessions
5. **`NSWorldSensingUsageDescription`** is mandatory in Info.plist
6. **WorldTrackingProvider requires ImmersiveSpace** -- cannot persist in windows/volumes
7. **`allAnchors` is visionOS 2.0+** -- on visionOS 1.x, track anchors via anchorUpdates `.added` events
8. **AnchorEntity automatically tracks position** -- no need to manually update transforms
9. **Save app data separately** -- system persists anchor transforms; you persist what model/state goes at each anchor
10. **Test anchor restoration** by force-quitting and relaunching -- anchors should reappear at same positions

---

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
