# API Reference

## 1. WorldAnchor

A persistent anchor fixed to a real-world position. Survives app restarts and device reboots.

```swift
struct WorldAnchor: Sendable, Trackable  // NOT a class
```

### 1.1 Initializer

```swift
init(originFromAnchorTransform: simd_float4x4)
```

Creates a new world anchor at the given position/orientation relative to world origin.

### 1.2 Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | `UUID` | Unique identifier, persists across sessions |
| `originFromAnchorTransform` | `simd_float4x4` | Position/rotation in world space |
| `isTracked` | `Bool` | Whether system actively tracks this anchor |
| `description` | `String` | Text description |

### 1.3 Persistence Behavior

- Anchors are **automatically persisted by the system** once added via `WorldTrackingProvider`
- No manual serialization needed -- the system handles storage
- Anchors reappear in subsequent sessions at same physical location
- Use the anchor's `id` (UUID) as a key to associate your own data (model name, state, etc.)

---

## 2. WorldTrackingProvider

Manages world anchors and device tracking. The primary interface for persistence operations.

```swift
final class WorldTrackingProvider: Sendable, DataProvider
```

### 2.1 Initialization

```swift
init()
init(tracking: WorldTrackingProvider.WorldTracking)
```

### 2.2 Anchor Management

```swift
// Add an anchor to persistent storage
func addAnchor(_ anchor: WorldAnchor) async throws

// Remove a specific anchor
func removeAnchor(_ anchor: WorldAnchor) async throws

// Remove all anchors (visionOS 26.0+)
func removeAllAnchors() async throws

// Query all persisted anchors (visionOS 2.0+)
var allAnchors: WorldAnchorCollection { get async }
```

### 2.3 Anchor Updates (Async Sequence)

```swift
var anchorUpdates: AnchorUpdateSequence<WorldAnchor> { get }
```

Delivers real-time updates as anchors are added, updated, or removed.

### 2.4 Device Anchor

```swift
func queryDeviceAnchor(atTimestamp timestamp: TimeInterval) -> DeviceAnchor?
```

Returns the device's (headset) position at a given timestamp. Used for head-relative placement.

### 2.5 Static Properties

```swift
static var isSupported: Bool
static var requiredAuthorizations: [ARKitSession.AuthorizationType]  // [.worldSensing]
```

---

## 3. AnchorUpdate Events

```swift
struct AnchorUpdate<T: Anchor> {
    var anchor: T
    var event: AnchorUpdate.Event
    var timestamp: TimeInterval
}

enum AnchorUpdate.Event {
    case added      // Anchor was added or restored from persistence
    case updated    // Anchor's tracking state or transform changed
    case removed    // Anchor was deleted
}
```

---

## 4. AnchorEntity (RealityKit Bridge)

Bridges ARKit anchors to RealityKit scene graph. Automatically tracks anchor position.

### 4.1 AnchorEntity Targets

| Target | Description |
|--------|-------------|
| `.world(transform:)` | Fixed world position |
| `.hand(.left/.right, location:)` | Hand tracking |
| `.head` | Head-anchored |
| `.plane(.horizontal/.vertical, ...)` | Plane anchor |

---

## 5. SpatialTrackingSession (visionOS 2.0+)

Higher-level session for tracking configuration and diagnostics.

```swift
let spatialSession = SpatialTrackingSession()
```

Configuration options: `tracking` (e.g., `.world`), `sceneUnderstanding` (e.g., `.meshes`), `camera`.

---

## 6. WorldAnchorCollection (visionOS 2.0+)

AsyncSequence of all persisted anchors. Accessed via `worldTracking.allAnchors`.

---

## 7. SharePlay Anchor Sharing (visionOS 26.0+)

```swift
worldAnchor.isSharedWithNearbyParticipants  // Bool property
```

System handles sharing via GroupActivity session.

---

## 8. Scene/Content Persistence APIs (visionOS 26)

Source: WWDC25-317 "What's new in visionOS 26", WWDC25-290 "Set the scene with SwiftUI in visionOS"

Windows, scenes, and 2D/3D content in Quick Look now **persist and reappear in the same place** even after restart.

### 8.1 Key APIs

| API | Description |
|---|---|
| `.defaultLaunchBehavior(.suppressed)` | Suppress window creation on launch |
| `.restorationBehavior(.disabled)` | Disable persistence/restoration across sessions |
| `.destructionConditions(.all)` | Allow system to destroy scene when not visible |
| `Window` (vs `WindowGroup`) | Single-instance window (singleton pattern) |
| Surface snapping environment property | Dynamically change content based on surface type |

### 8.2 Launch Behavior Values

- `.presented` -- always launch this scene
- `.suppressed` -- don't launch on app start
- `.automatic` -- system decides (default)
