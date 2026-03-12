# visionOS App Lifecycle — API Reference

All API signatures and Info.plist keys extracted from Apple Developer Documentation.

---

## Environment Actions

### openWindow
**Type**: `OpenWindowAction`
**Access**: `@Environment(\.openWindow) private var openWindow`
**Usage**: `openWindow(id: "window-id")` or `openWindow(id: "window-id", value: someValue)`
**Behavior**: Opens a new window matching the identifier. Logs runtime error if `supportsMultipleWindows` is `false`.

### dismissWindow
**Type**: `DismissWindowAction`
**Access**: `@Environment(\.dismissWindow) private var dismissWindow`
**Usage**: `dismissWindow(id: "window-id")`
**Behavior**: Closes the specified window. System ignores if it's the app's only open scene (visionOS/iPadOS).

### openImmersiveSpace
**Type**: `OpenImmersiveSpaceAction`
**Access**: `@Environment(\.openImmersiveSpace) private var openImmersiveSpace`
**Usage**: `await openImmersiveSpace(id: "space-id")`
**Returns**: `OpenImmersiveSpaceAction.Result` — check for `.error` case.
**Behavior**: Async. Opens an immersive space. Only one can be open at a time. Hides other apps' windows.

### dismissImmersiveSpace
**Type**: `DismissImmersiveSpaceAction`
**Access**: `@Environment(\.dismissImmersiveSpace) private var dismissImmersiveSpace`
**Usage**: `await dismissImmersiveSpace()`
**Behavior**: Async. No identifier needed (only one space at a time). Cannot dismiss if it's the only open scene.

### supportsMultipleWindows
**Type**: `Bool`
**Access**: `@Environment(\.supportsMultipleWindows) private var supportsMultipleWindows`
**Returns**:
- macOS: `true` (always, with SwiftUI lifecycle)
- iPadOS/visionOS: `true` if `UIApplicationSupportsMultipleScenes` is `true` in Info.plist
- Other platforms: `false`

### surfaceSnappingInfo
**Type**: `SurfaceSnappingInfo`
**Access**: `@Environment(\.surfaceSnappingInfo) private var snappingInfo`
**Properties**:
- `isSnapped: Bool` — whether scene is snapped to a physical surface
- `classification: ARKitSurfaceClassification?` — `.wall`, `.floor`, `.table`, etc.
- `authorizationStatus: ARKitAuthorizationStatus` (static) — `.authorized`, `.denied`, `.notDetermined`, `.restricted`

---

## Scene Modifiers — Positioning

### defaultPosition(_:)
**Signature**: `func defaultPosition(_ position: UnitPoint) -> some Scene`
**Platform**: macOS
**Example**: `.defaultPosition(.bottomTrailing)`
**Behavior**: Aligns the specified UnitPoint in the window with the same UnitPoint on the screen.

### defaultWindowPlacement(_:)
**Signature**: `func defaultWindowPlacement(_ handler: @escaping (WindowPlacementContent, WindowPlacementContext) -> WindowPlacement) -> some Scene`
**Platforms**: macOS, visionOS
**Closure Parameters**:
- `content: WindowPlacementContent` — provides `sizeThatFits(_:)` for measuring content
- `context: WindowPlacementContext` — provides `defaultDisplay` (macOS) and `windows` (visionOS)
**Returns**: `WindowPlacement`

### WindowPlacement
**Initializers**:
- `WindowPlacement(position: CGPoint, size: CGSize)` — absolute positioning (macOS)
- `WindowPlacement(_ position: WindowPlacement.Position)` — semantic positioning (visionOS)
- `WindowPlacement(nil)` — use system default

### WindowPlacement.Position (visionOS)
**Semantic positions relative to another window**:
- `.leading(window)`
- `.trailing(window)`
- `.above(window)`
- `.below(window)`

---

## Scene Modifiers — Sizing

### defaultSize(width:height:)
**Signature**: `func defaultSize(width: CGFloat, height: CGFloat) -> some Scene`
**Also**: `func defaultSize(_ size: CGSize) -> some Scene`
**Platform**: macOS, visionOS
**Units**: Points

### defaultSize(width:height:depth:in:)
**Signature**: `func defaultSize(width: CGFloat, height: CGFloat, depth: CGFloat, in unit: UnitLength) -> some Scene`
**Platform**: visionOS (volumetric windows)
**Units**: Physical units (e.g., `.meters`)
**Example**: `.defaultSize(width: 1, height: 1, depth: 1, in: .meters)`

### windowResizability(_:)
**Signature**: `func windowResizability(_ resizability: WindowResizability) -> some Scene`
**Options**:
- `.automatic` — default behavior (Settings → contentSize, others → contentMinSize)
- `.contentSize` — min and max match content's frame constraints
- `.contentMinSize` — minimum from content, no maximum limit

---

## Scene Modifiers — Style

### windowStyle(_:)
**Signature**: `func windowStyle(_ style: some WindowStyle) -> some Scene`
**Options**:
- `.automatic` — default window style
- `.volumetric` — 3D volumetric window

### immersionStyle(selection:in:)
**Signature**: `func immersionStyle(selection: Binding<ImmersionStyle>, in styles: ImmersionStyle...) -> some Scene`
**Options**:
- `.mixed` — content shown with passthrough (default for ImmersiveSpace)
- `.full` — fully immersive, hides passthrough
- `.progressive` — gradually hides passthrough

---

## Scene Modifiers — Restoration & Launch

### restorationBehavior(_:)
**Signature**: `func restorationBehavior(_ behavior: SceneRestorationBehavior) -> some Scene`
**Options**:
- `.automatic` — default; restores window position, size, and content
- `.disabled` — prevents restoration of this scene

### defaultLaunchBehavior(_:)
**Signature**: `func defaultLaunchBehavior(_ behavior: SceneLaunchBehavior) -> some Scene`
**Options**:
- `.automatic` — default launch behavior
- `.presented` — forces this window to appear on relaunch (overrides normal ordering)
- `.suppressed` — prevents this window from appearing on relaunch

---

## Scene Types

### WindowGroup
**Signature**: `WindowGroup(id: String) { content }` or `WindowGroup(_ title: String, id: String) { content }`
**Behavior**: Can create multiple instances. Supports `.volumetric` style.

### Window
**Signature**: `Window(_ title: String, id: String) { content }`
**Behavior**: Single instance only.

### ImmersiveSpace
**Signature**: `ImmersiveSpace(id: String) { content }`
**Behavior**: Unbounded 3D content. Only one at a time. Default style is `.mixed`.

### DocumentGroup
**Signature**: `DocumentGroup(newDocument: ...) { content }`
**Behavior**: Document-based scenes.

---

## RealityKit Types

### RealityView
**Signature**: `RealityView { content in ... }` or `RealityView { content in ... } update: { content in ... }`
**Parameters**:
- `make` closure: Creates entities (runs once)
- `update` closure: Updates entities on state changes

### ModelEntity
**Signature**: `ModelEntity(mesh: MeshResource, materials: [Material])`
**Common meshes**: `.generateSphere(radius:)`, `.generateBox(size:)`

### Model3D
**Signature**: `Model3D(_ name: String)` or `Model3D(named: String, bundle: Bundle)`
**Behavior**: Loads and displays a static 3D model (USDZ) at intrinsic size.

### InputTargetComponent
**Signature**: `InputTargetComponent()`
**Purpose**: Enables interaction detection on an entity. Required for gestures.

### CollisionComponent
**Signature**: `CollisionComponent(shapes: [ShapeResource])`
**Purpose**: Defines collision shapes for interaction. Required for gestures.

### Gesture Modifier
**Signature**: `.gesture(SomeGesture().targetedToAnyEntity().onEnded { value in ... })`
**Purpose**: Bridges SwiftUI gestures to RealityKit entities.

---

## View Modifiers for 3D Depth

| Modifier | Purpose |
|----------|---------|
| `shadow(color:radius:x:y:)` | Adds shadow for depth perception |
| `visualEffect(_:)` | Applies visual effects |
| `hoverEffect(_:in:isEnabled:)` | Lifts/highlights view on gaze |
| `transform3DEffect(_:)` | Applies 3D transform animation |
| `rotation3DEffect(_:axis:anchor:anchorZ:perspective:)` | Rotates view in 3D |

---

## Info.plist Keys

### UIApplicationSupportsMultipleScenes
**Location**: `UIApplicationSceneManifest` dictionary
**Type**: Boolean
**Default**: `false`
**Purpose**: Enables multiple simultaneous scenes (windows + immersive spaces) on visionOS and iPadOS.
**Required for**: `openWindow`, `openImmersiveSpace` to work on visionOS/iPadOS.

### UIApplicationPreferredDefaultSceneSessionRole
**Location**: Root of Info.plist
**Type**: String
**Value**: `UISceneSessionRoleImmersiveSpaceApplication`
**Purpose**: Makes the app launch directly into the first declared `ImmersiveSpace` instead of the first window.

### UIWantsDetailedSurfaceInfo
**Location**: Root of Info.plist
**Type**: Boolean
**Value**: `YES`
**Purpose**: Enables detailed surface classification data for surface snapping. Required for `surfaceSnappingInfo.classification`.

---

## Sources

- https://developer.apple.com/documentation/visionOS/presenting-windows-and-spaces
- https://developer.apple.com/documentation/visionOS/positioning-and-sizing-windows
- https://developer.apple.com/documentation/visionOS/adopting-best-practices-for-scene-restoration
- https://developer.apple.com/documentation/visionOS/adding-3d-content-to-your-app
