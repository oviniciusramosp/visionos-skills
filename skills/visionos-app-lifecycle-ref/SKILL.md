---
name: visionos-app-lifecycle-ref
description: >
  Complete reference for visionOS app lifecycle, scene management, and window control.
  Covers presenting/dismissing windows and immersive spaces (openWindow, dismissWindow,
  openImmersiveSpace, dismissImmersiveSpace), window positioning (defaultPosition,
  defaultWindowPlacement, WindowPlacement.Position), window sizing (defaultSize,
  windowResizability, volumetric sizing in meters), scene restoration
  (.restorationBehavior, .defaultLaunchBehavior), surface snapping
  (surfaceSnappingInfo, ARKitSurfaceClassification), Info.plist keys
  (UIApplicationSupportsMultipleScenes, UIApplicationPreferredDefaultSceneSessionRole),
  scene type transitions, adding 3D content patterns.
  Activate when managing visionOS windows, immersive spaces, scene lifecycle,
  window positioning/sizing, or scene restoration.
user-invocable: true
---

# visionOS App Lifecycle, Scene Management & Window Control

Complete reference extracted from Apple Developer Documentation.

## Key Concepts

### Scene Types
- **WindowGroup**: Displays 2D content in a standard window. Can also use `.volumetric` style for 3D.
- **Window**: A single-instance window scene (no multiple instances).
- **ImmersiveSpace**: Unbounded 3D content in the user's surroundings. Only one can be open at a time.
- **DocumentGroup**: Document-based window scenes.

### App Launch Behavior
- visionOS opens the **first** `WindowGroup`, `Window`, or `DocumentGroup` declared in the app body.
- To launch directly into an immersive space, set `UIApplicationPreferredDefaultSceneSessionRole` to `UISceneSessionRoleImmersiveSpaceApplication` in Info.plist.

### Multiple Scenes
- On visionOS, multiple scenes require `UIApplicationSupportsMultipleScenes = true` in `UIApplicationSceneManifest` in Info.plist.
- Check `@Environment(\.supportsMultipleWindows)` at runtime.

---

## Critical Rules

1. **Cannot dismiss the last open scene** — On visionOS, the system ignores `dismissWindow` / `dismissImmersiveSpace` if it would close the app's only open scene.

2. **Only one ImmersiveSpace at a time** — Opening a second space logs a runtime error. Dismiss the current space before opening another.

3. **Sequencing transitions** — When transitioning from window to space (or vice versa), open the new scene BEFORE dismissing the old one. The `dismissWindow` call must be INSIDE the `Task` block after `await openImmersiveSpace`.

4. **No direct manipulation after appearance** — You cannot programmatically move or resize a window after it appears. Users have full control.

5. **State restoration** — Windows restore to their previous position/size by default. Use `.restorationBehavior(.disabled)` for transient UI.

6. **Immersive spaces hide other apps** — When your app opens an immersive space, the system hides all other apps' windows. They reappear when you dismiss the space.

7. **Volumetric windows use physical units** — Use meters (not points) for `defaultSize(width:height:depth:in:)` on `.volumetric` windows.

---

## Window Positioning

### macOS
- `defaultPosition(.bottomTrailing)` — Aligns UnitPoint in window with same UnitPoint on screen.
- `defaultWindowPlacement { content, context in ... }` — Full control via `WindowPlacement(position:size:)`.

### visionOS
- System auto-places windows where user is looking (on launch) or in front of existing windows (subsequent).
- `defaultWindowPlacement { content, context in ... }` — Use `WindowPlacement(.trailing(otherWindow))` with semantic positions.
- Access other windows via `context.windows`.

---

## Window Sizing

- `defaultSize(CGSize(width: 600, height: 400))` — 2D windows in points.
- `defaultSize(width: 1, height: 1, depth: 1, in: .meters)` — Volumetric windows in physical units.
- `windowResizability(.contentSize)` — Min/max match content frame constraints.
- `windowResizability(.contentMinSize)` — Minimum from content, no maximum.
- `windowResizability(.automatic)` — Default behavior.

---

## Scene Restoration

- `.restorationBehavior(.disabled)` — Prevents restoration for transient windows (onboarding, alerts).
- `.restorationBehavior(.automatic)` — Default; restores content (including position).
- `.defaultLaunchBehavior(.presented)` — Forces a specific window to appear on relaunch.
- `.defaultLaunchBehavior(.suppressed)` — Prevents a window from appearing on relaunch.
- `.defaultLaunchBehavior(.automatic)` — Default behavior.

---

## Surface Snapping

- `@Environment(\.surfaceSnappingInfo)` — Observe scene snapping state.
- `snappingInfo.isSnapped` — Boolean, whether scene is snapped to a surface.
- `snappingInfo.classification` — Returns `ARKitSurfaceClassification` (`.wall`, `.floor`, `.table`).
- `SurfaceSnappingInfo.authorizationStatus` — `.authorized`, `.denied`, `.notDetermined`, `.restricted`.
- Requires `UIWantsDetailedSurfaceInfo = YES` in Info.plist.
- Only works in shared/mixed immersive spaces (not full/progressive).

---

## 3D Content Patterns

### Depth in 2D Windows
- `shadow()`, `visualEffect()`, `hoverEffect()`, `ZStack`, `transform3DEffect()`, `rotation3DEffect()`
- `Model3D("asset")` — Static 3D model from USDZ.

### RealityView
- Create entities in the `make` closure (runs once).
- Update entities in the `update` closure (runs on state changes).
- Interactions require `InputTargetComponent` + `CollisionComponent` on entities.
- Use `.gesture(TapGesture().targetedToAnyEntity().onEnded { ... })`.

### Immersive Spaces
- Default style is `.mixed` (shows passthrough).
- Use `immersionStyle(selection:in:)` to support multiple styles.
- Origin is at the person's feet initially.
- Position SwiftUI views with modifiers; RealityKit entities with transform components.

---

## Info.plist Keys

| Key | Value | Purpose |
|-----|-------|---------|
| `UIApplicationSupportsMultipleScenes` | `true` | Enable multiple windows on visionOS/iPadOS |
| `UIApplicationPreferredDefaultSceneSessionRole` | `UISceneSessionRoleImmersiveSpaceApplication` | Launch into immersive space |
| `UIWantsDetailedSurfaceInfo` | `YES` | Enable surface classification for snapping |

---

## Companion Files

- `examples.md` — All code examples organized by topic.
- `api-reference.md` — Complete API signatures and Info.plist keys.

## Sources

- https://developer.apple.com/documentation/visionOS/presenting-windows-and-spaces
- https://developer.apple.com/documentation/visionOS/positioning-and-sizing-windows
- https://developer.apple.com/documentation/visionOS/adopting-best-practices-for-scene-restoration
- https://developer.apple.com/documentation/visionOS/adding-3d-content-to-your-app
