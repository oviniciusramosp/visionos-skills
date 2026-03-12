# Examples & Patterns

## 1. ARKitSession

The central object that manages data providers. You create one session and run one or more providers through it.

### Creating and Running

```swift
import ARKit

let session = ARKitSession()

// Run with one or more providers
let handTracking = HandTrackingProvider()
let worldTracking = WorldTrackingProvider()

try await session.run([handTracking, worldTracking])
```

### Stopping

```swift
// Stop all providers
session.stop()

// You can re-run with different providers after stopping
try await session.run([handTracking])
```

### Session Events

Monitor session-level events using the async sequence `session.events`:

```swift
for await event in session.events {
    switch event {
    case .authorizationChanged(type: let type, status: let status):
        // Authorization changed for a capability
        print("Auth for \(type): \(status)")

    case .dataProviderStateChanged(dataProviders: let providers, newState: let state, error: let error):
        // One or more providers changed state
        switch state {
        case .initialized:
            break
        case .running:
            print("Providers running")
        case .paused:
            print("Providers paused")
        case .stopped:
            if let error {
                print("Stopped with error: \(error)")
            }
        @unknown default:
            break
        }

    @unknown default:
        break
    }
}
```

### Provider States

| State | Description |
|-------|-------------|
| `.initialized` | Provider created but not yet run |
| `.running` | Actively delivering data |
| `.paused` | Temporarily paused (e.g., app backgrounded, Shared Space overlay) |
| `.stopped` | Permanently stopped; must create a new provider to restart |

### Querying Provider State

```swift
let state = handTracking.state  // DataProviderState
```

### Re-Running After Stop

When a provider enters `.stopped` state, you must create a **new** provider instance to restart:

```swift
if handTracking.state == .stopped {
    let newHandTracking = HandTrackingProvider()
    try await session.run([newHandTracking])
}
```

---

## 2. Authorization Model

ARKit on visionOS requires explicit authorization for sensing capabilities. The system prompts the user when you first request access.

### Authorization Types

| `ARKitSession.AuthorizationType` | Description | Providers That Need It |
|----------------------------------|-------------|----------------------|
| `.handTracking` | Access to hand joint positions | `HandTrackingProvider` |
| `.worldSensing` | Plane detection, scene reconstruction, image tracking, world anchors | `PlaneDetectionProvider`, `SceneReconstructionProvider`, `ImageTrackingProvider`, `WorldTrackingProvider` (for world anchors) |
| `.cameraAccess` | Access to camera frames (Enterprise API) | Enterprise camera APIs |

### Info.plist Keys

You **must** include the corresponding usage description in your Info.plist:

| Key | Authorization Type |
|-----|--------------------|
| `NSHandsTrackingUsageDescription` | `.handTracking` |
| `NSWorldSensingUsageDescription` | `.worldSensing` |
| `NSCameraUsageDescription` | `.cameraAccess` (Enterprise) |

Example Info.plist entry:
```xml
<key>NSHandsTrackingUsageDescription</key>
<string>This app uses hand tracking to let you interact with virtual objects.</string>
<key>NSWorldSensingUsageDescription</key>
<string>This app detects surfaces to place virtual content in your room.</string>
```

### Querying Authorization Status

```swift
let session = ARKitSession()

// Query current status without prompting
let status = session.queryAuthorization(for: [.handTracking, .worldSensing])

for (type, status) in status {
    switch status {
    case .allowed:
        print("\(type) is allowed")
    case .denied:
        print("\(type) is denied")
    case .notDetermined:
        print("\(type) not yet determined")
    @unknown default:
        break
    }
}
```

### Requesting Authorization

```swift
// Request authorization (prompts user if not determined)
let result = await session.requestAuthorization(for: [.handTracking, .worldSensing])

for (type, status) in result {
    switch status {
    case .allowed:
        print("\(type) allowed")
    case .denied:
        print("\(type) denied — show fallback UI")
    default:
        break
    }
}
```

### Authorization Status Enum

```swift
enum ARKitSession.AuthorizationStatus {
    case notDetermined
    case allowed
    case denied
}
```

### Monitoring Authorization Changes

Authorization can change at any time (user revokes in Settings). Monitor via session events:

```swift
for await event in session.events {
    if case .authorizationChanged(type: let type, status: let status) = event {
        if type == .handTracking && status == .denied {
            // Hand tracking revoked — disable hand UI
        }
    }
}
```

---

## 3. Hand Tracking

### HandTrackingProvider

Delivers real-time hand joint data for both hands.

**Authorization required**: `.handTracking`
**Info.plist key**: `NSHandsTrackingUsageDescription`

```swift
let handTracking = HandTrackingProvider()
try await session.run([handTracking])
```

### HandAnchor

Represents one tracked hand at a point in time.

| Property | Type | Description |
|----------|------|-------------|
| `id` | `UUID` | Unique identifier for this anchor |
| `isTracked` | `Bool` | Whether the hand is currently tracked |
| `originFromAnchorTransform` | `simd_float4x4` | Transform from anchor space to world space |
| `chirality` | `HandAnchor.Chirality` | `.left` or `.right` |
| `handSkeleton` | `HandSkeleton?` | Skeleton with all joint data (nil if not tracked) |
| `timestamp` | `TimeInterval` | Timestamp of the tracking data |

### Chirality

```swift
enum HandAnchor.Chirality {
    case left
    case right
}
```

### HandSkeleton

Contains all joints of the hand. Access individual joints by name:

```swift
let skeleton = handAnchor.handSkeleton!
let thumbTip = skeleton.joint(.thumbTip)
let indexTip = skeleton.joint(.indexFingerTip)
```

### Joint

Each joint provides:

| Property | Type | Description |
|----------|------|-------------|
| `name` | `HandSkeleton.JointName` | The joint identifier |
| `parentJoint` | `Joint?` | Parent joint in the hierarchy |
| `anchorFromJointTransform` | `simd_float4x4` | Transform relative to the hand anchor |
| `isTracked` | `Bool` | Whether this specific joint is currently tracked |

To get a joint's **world-space** position:

```swift
let jointWorldTransform = handAnchor.originFromAnchorTransform * joint.anchorFromJointTransform
let worldPosition = simd_float3(
    jointWorldTransform.columns.3.x,
    jointWorldTransform.columns.3.y,
    jointWorldTransform.columns.3.z
)
```

### All 27 Joint Names

`HandSkeleton.JointName` — Complete enumeration:

| # | Joint Name | Parent | Description |
|---|-----------|--------|-------------|
| 1 | `.wrist` | — | Wrist root joint |
| 2 | `.thumbKnuckle` | wrist | Thumb CMC / base |
| 3 | `.thumbIntermediateBase` | thumbKnuckle | Thumb MCP |
| 4 | `.thumbIntermediateTip` | thumbIntermediateBase | Thumb IP |
| 5 | `.thumbTip` | thumbIntermediateTip | Thumb tip |
| 6 | `.indexFingerMetacarpal` | wrist | Index metacarpal |
| 7 | `.indexFingerKnuckle` | indexFingerMetacarpal | Index MCP |
| 8 | `.indexFingerIntermediateBase` | indexFingerKnuckle | Index PIP |
| 9 | `.indexFingerIntermediateTip` | indexFingerIntermediateBase | Index DIP |
| 10 | `.indexFingerTip` | indexFingerIntermediateTip | Index fingertip |
| 11 | `.middleFingerMetacarpal` | wrist | Middle metacarpal |
| 12 | `.middleFingerKnuckle` | middleFingerMetacarpal | Middle MCP |
| 13 | `.middleFingerIntermediateBase` | middleFingerKnuckle | Middle PIP |
| 14 | `.middleFingerIntermediateTip` | middleFingerIntermediateBase | Middle DIP |
| 15 | `.middleFingerTip` | middleFingerIntermediateTip | Middle fingertip |
| 16 | `.ringFingerMetacarpal` | wrist | Ring metacarpal |
| 17 | `.ringFingerKnuckle` | ringFingerMetacarpal | Ring MCP |
| 18 | `.ringFingerIntermediateBase` | ringFingerKnuckle | Ring PIP |
| 19 | `.ringFingerIntermediateTip` | ringFingerIntermediateBase | Ring DIP |
| 20 | `.ringFingerTip` | ringFingerIntermediateTip | Ring fingertip |
| 21 | `.littleFingerMetacarpal` | wrist | Little metacarpal |
| 22 | `.littleFingerKnuckle` | littleFingerMetacarpal | Little MCP |
| 23 | `.littleFingerIntermediateBase` | littleFingerKnuckle | Little PIP |
| 24 | `.littleFingerIntermediateTip` | littleFingerIntermediateBase | Little DIP |
| 25 | `.littleFingerTip` | littleFingerIntermediateTip | Little fingertip |
| 26 | `.forearmWrist` | — | Forearm at wrist level |
| 27 | `.forearmArm` | forearmWrist | Forearm at elbow side |

### Iterating All Joints

```swift
let allJoints = skeleton.allJoints  // [Joint]
for joint in allJoints {
    print("\(joint.name): tracked=\(joint.isTracked)")
}
```

### Polling (Latest Anchors)

Use `handTracking.latestAnchors` for on-demand access (e.g., in a RealityKit update handler):

```swift
// In a RealityKit system update or TimelineView
if let leftHand = handTracking.latestAnchors.leftHand,
   leftHand.isTracked {
    let wrist = leftHand.handSkeleton?.joint(.wrist)
    // use wrist transform
}

if let rightHand = handTracking.latestAnchors.rightHand,
   rightHand.isTracked {
    // use right hand
}
```

### Async Sequence (Anchor Updates)

Use `handTracking.anchorUpdates` to receive updates as they happen:

```swift
for await update in handTracking.anchorUpdates {
    let anchor = update.anchor  // HandAnchor
    let event = update.event    // AnchorUpdate.Event (.added, .updated, .removed)

    switch event {
    case .added:
        print("Hand appeared: \(anchor.chirality)")
    case .updated:
        // Hand moved — update your content
        if anchor.isTracked, let skeleton = anchor.handSkeleton {
            let indexTip = skeleton.joint(.indexFingerTip)
            // process joint
        }
    case .removed:
        print("Hand lost: \(anchor.chirality)")
    @unknown default:
        break
    }
}
```

### AnchorUpdate.Event

```swift
enum AnchorUpdate.Event {
    case added    // Anchor first detected
    case updated  // Anchor data changed
    case removed  // Anchor no longer tracked
}
```

### Complete Hand Tracking Example

```swift
import ARKit
import RealityKit
import SwiftUI

@Observable
class HandTrackingManager {
    let session = ARKitSession()
    let handTracking = HandTrackingProvider()

    var leftIndexTipPosition: simd_float3?
    var rightIndexTipPosition: simd_float3?
    var pinchDistance: Float?

    func start() async {
        do {
            try await session.run([handTracking])
        } catch {
            print("Failed to start hand tracking: \(error)")
            return
        }

        await processHandUpdates()
    }

    func processHandUpdates() async {
        for await update in handTracking.anchorUpdates {
            let anchor = update.anchor
            guard anchor.isTracked, let skeleton = anchor.handSkeleton else {
                switch anchor.chirality {
                case .left: leftIndexTipPosition = nil
                case .right: rightIndexTipPosition = nil
                }
                continue
            }

            let indexTip = skeleton.joint(.indexFingerTip)
            guard indexTip.isTracked else { continue }

            let worldTransform = anchor.originFromAnchorTransform * indexTip.anchorFromJointTransform
            let position = simd_float3(
                worldTransform.columns.3.x,
                worldTransform.columns.3.y,
                worldTransform.columns.3.z
            )

            switch anchor.chirality {
            case .left:
                leftIndexTipPosition = position
            case .right:
                rightIndexTipPosition = position
            }

            // Calculate pinch distance (thumb tip to index tip)
            let thumbTip = skeleton.joint(.thumbTip)
            if thumbTip.isTracked {
                let thumbWorld = anchor.originFromAnchorTransform * thumbTip.anchorFromJointTransform
                let thumbPos = simd_float3(thumbWorld.columns.3.x, thumbWorld.columns.3.y, thumbWorld.columns.3.z)
                pinchDistance = simd_distance(position, thumbPos)
            }
        }
    }

    func monitorSessionEvents() async {
        for await event in session.events {
            switch event {
            case .authorizationChanged(type: let type, status: let status):
                if type == .handTracking && status == .denied {
                    // Handle denied — show alternative UI
                }
            case .dataProviderStateChanged(_, newState: let state, _):
                if state == .stopped {
                    // Provider stopped — may need to restart
                }
            @unknown default:
                break
            }
        }
    }
}
```

### Custom Gestures via Joint Distances

```swift
/// Detect a pinch gesture (thumb tip close to index finger tip)
func isPinching(hand: HandAnchor, threshold: Float = 0.02) -> Bool {
    guard let skeleton = hand.handSkeleton else { return false }
    let thumbTip = skeleton.joint(.thumbTip)
    let indexTip = skeleton.joint(.indexFingerTip)
    guard thumbTip.isTracked && indexTip.isTracked else { return false }

    let thumbTransform = hand.originFromAnchorTransform * thumbTip.anchorFromJointTransform
    let indexTransform = hand.originFromAnchorTransform * indexTip.anchorFromJointTransform

    let thumbPos = simd_float3(thumbTransform.columns.3.x, thumbTransform.columns.3.y, thumbTransform.columns.3.z)
    let indexPos = simd_float3(indexTransform.columns.3.x, indexTransform.columns.3.y, indexTransform.columns.3.z)

    return simd_distance(thumbPos, indexPos) < threshold
}

/// Detect open hand (all fingertips far from thumb)
func isOpenHand(hand: HandAnchor, threshold: Float = 0.06) -> Bool {
    guard let skeleton = hand.handSkeleton else { return false }
    let thumbTip = skeleton.joint(.thumbTip)
    guard thumbTip.isTracked else { return false }

    let thumbWorld = hand.originFromAnchorTransform * thumbTip.anchorFromJointTransform
    let thumbPos = simd_float3(thumbWorld.columns.3.x, thumbWorld.columns.3.y, thumbWorld.columns.3.z)

    let fingerTips: [HandSkeleton.JointName] = [
        .indexFingerTip, .middleFingerTip, .ringFingerTip, .littleFingerTip
    ]

    for jointName in fingerTips {
        let joint = skeleton.joint(jointName)
        guard joint.isTracked else { return false }
        let jointWorld = hand.originFromAnchorTransform * joint.anchorFromJointTransform
        let jointPos = simd_float3(jointWorld.columns.3.x, jointWorld.columns.3.y, jointWorld.columns.3.z)
        if simd_distance(thumbPos, jointPos) < threshold {
            return false
        }
    }
    return true
}
```

### Joint Visualization (Sphere per Joint)

Creates a sphere entity for each joint and updates positions every frame. This is the core "tracking and visualizing hand movement" pattern.

```swift
import SwiftUI
import RealityKit
import ARKit

struct HandVisualizationView: View {
    let session = ARKitSession()
    let handTracking = HandTrackingProvider()
    let rootEntity = Entity()

    var body: some View {
        RealityView { content in
            // Create sphere entities for all joints on both hands
            for chirality in [HandAnchor.Chirality.left, .right] {
                for jointName in HandSkeleton.JointName.allCases {
                    let sphere = ModelEntity(
                        mesh: .generateSphere(radius: 0.006),
                        materials: [SimpleMaterial(color: chirality == .left ? .blue : .red,
                                                   isMetallic: false)]
                    )
                    sphere.name = "\(jointName)\(chirality)"
                    rootEntity.addChild(sphere)
                }
            }
            content.add(rootEntity)
        }
        .task { try? await session.run([handTracking]) }
        .task {
            for await update in handTracking.anchorUpdates {
                let hand = update.anchor
                guard hand.isTracked, let skeleton = hand.handSkeleton else { continue }

                for jointName in HandSkeleton.JointName.allCases {
                    guard let joint = skeleton.joint(jointName) as? HandSkeleton.Joint,
                          joint.isTracked,
                          let entity = rootEntity.findEntity(named: "\(jointName)\(hand.chirality)")
                    else { continue }

                    // World-space transform = hand anchor transform * joint-relative transform
                    entity.setTransformMatrix(
                        hand.originFromAnchorTransform * joint.anchorFromJointTransform,
                        relativeTo: nil
                    )
                }
            }
        }
    }
}
```

**Key Points:**
- `HandSkeleton.JointName.allCases` iterates all 27 joints.
- `entity.setTransformMatrix(_:relativeTo: nil)` sets world-space position.
- Name entities with `"\(jointName)\(chirality)"` for O(1) lookup via `findEntity(named:)`.
- Use `.upperLimbVisibility(.hidden)` on the ImmersiveSpace to hide real hands when showing custom visuals.

### Gesture State Machine (Tap vs Drag Detection)

Distinguishes tap (brief contact) from drag (sustained contact with movement) using a System + state tracking.

```swift
struct ThumbContactState {
    var currentT: Float = 0.0       // Position along finger line (0=tip, 1=knuckle)
    var previousT: Float = 0.0
    var totalTChange: Float = 0.0
    var contactTime: Float = -1.0   // Negative = not in contact
    var justReleased: Bool = false

    var isDrag: Bool { totalTChange > 0.01 }
    var isTap: Bool { !isDrag && contactTime > 0.05 && contactTime < 0.5 }

    mutating func reset() {
        currentT = 0; previousT = 0; totalTChange = 0
        contactTime = -1; justReleased = false
    }
}

class GestureDetectionSystem: System {
    static let contactThreshold: Float = 0.025 // 2.5 cm
    private var handState: [HandAnchor.Chirality: ThumbContactState] = [
        .left: ThumbContactState(), .right: ThumbContactState()
    ]

    required init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        let dt = Float(context.deltaTime)
        // Process each hand using latestAnchors (polled in System)
        // Compute thumb-to-finger distance, update state, detect tap/drag
    }

    /// Project thumb onto finger line to get parametric t value
    func thumbProjection(thumb: SIMD3<Float>, fingerTip: SIMD3<Float>,
                         knuckle: SIMD3<Float>) -> (distance: Float, t: Float) {
        let line = knuckle - fingerTip
        let point = thumb - fingerTip
        let t = simd_clamp(dot(line, point) / dot(line, line), 0, 1)
        let projected = t * line
        return (simd_length(projected - point), t)
    }
}
```

**Pattern Notes:**
- Tracks contact **duration** to distinguish intentional taps from accidental touches.
- Tracks cumulative **t change** (finger sliding) to distinguish tap from drag.
- `justReleased` flag ensures tap/drag events fire only once on release.
- Combine with `latestAnchors` polling in a System for lowest-latency gesture detection.

---

## 4. World Tracking

### WorldTrackingProvider

Provides device pose and world anchor management.

**Authorization**: `.worldSensing` (for world anchors). Device anchor tracking works without authorization in Full Space.

```swift
let worldTracking = WorldTrackingProvider()
try await session.run([worldTracking])
```

### DeviceAnchor

Represents the Apple Vision Pro's position and orientation in world space.

```swift
// Query device anchor at a specific time
if let deviceAnchor = worldTracking.queryDeviceAnchor(atTimestamp: CACurrentMediaTime()) {
    let transform = deviceAnchor.originFromAnchorTransform
    // transform.columns.3 = device position (x, y, z, w)
    // transform upper-left 3x3 = device orientation
}
```

| Property | Type | Description |
|----------|------|-------------|
| `originFromAnchorTransform` | `simd_float4x4` | Device pose in world coordinates |
| `isTracked` | `Bool` | Whether the device is currently tracked |
| `id` | `UUID` | Anchor identifier |

**Important**: `queryDeviceAnchor(atTimestamp:)` is only available when your app has an open **Immersive Space** (Full Space). It returns `nil` in Shared Space.

Source: [Placing entities using head and device transform](https://developer.apple.com/documentation/visionos/placing-entities-using-head-and-device-transform)

**Device anchor vs head anchor:**
- `queryDeviceAnchor(atTimestamp:)` — returns the **device transform** (NOT head center), immersive space only, no authorization needed
- `AnchorEntity(.head)` — anchors to head center, immersive space only, but you **cannot read** its transform (returns identity)
- Always use `CACurrentMediaTime()` for the timestamp parameter

### Follow-Head / HUD Pattern (Entity That Follows the User's View)

A RealityKit System that positions entities relative to the user's head each frame. Use this for HUD elements, follow-along tooltips, or content that stays in the user's field of view.

```swift
/// Component marking an entity to follow the user's head
struct FollowHeadComponent: Component, Codable {
    /// Offset from the head position (applied in head-local space)
    /// e.g., (0, 0, -1.5) = 1.5m in front of the user
    var offset: SIMD3<Float>
    /// Whether the entity should rotate to face the camera
    var lookAtCamera: Bool

    init(offset: SIMD3<Float> = SIMD3<Float>(0, 0, -1.5), lookAtCamera: Bool = true) {
        self.offset = offset
        self.lookAtCamera = lookAtCamera
    }
}

class FollowHeadSystem: System {
    static let query = EntityQuery(where: .has(FollowHeadComponent.self))

    private let arkitSession = ARKitSession()
    private let worldTracking = WorldTrackingProvider()

    required init(scene: RealityKit.Scene) {
        Task { try? await arkitSession.run([worldTracking]) }
    }

    func update(context: SceneUpdateContext) {
        guard let deviceAnchor = worldTracking.queryDeviceAnchor(
            atTimestamp: CACurrentMediaTime()
        ) else { return }

        let cameraTransform = Transform(matrix: deviceAnchor.originFromAnchorTransform)

        for entity in context.entities(matching: Self.query, updatingSystemWhen: .rendering) {
            guard let hud = entity.components[FollowHeadComponent.self] else { continue }

            // Position: rotate offset by head orientation, then add head position
            entity.position = simd_act(cameraTransform.rotation, hud.offset)
                            + cameraTransform.translation

            // Orientation: face the camera
            if hud.lookAtCamera {
                entity.look(at: cameraTransform.translation,
                           from: entity.position(relativeTo: nil),
                           relativeTo: nil,
                           forward: .positiveZ)
            }
        }
    }
}
```

**Usage:**

```swift
// Registration
FollowHeadComponent.registerComponent()
FollowHeadSystem.registerSystem()

// Attach to any entity
let hudEntity = ModelEntity(mesh: .generateSphere(radius: 0.05),
                            materials: [SimpleMaterial(color: .white, isMetallic: false)])
hudEntity.components.set(FollowHeadComponent(
    offset: SIMD3<Float>(0, -0.1, -1.0),  // Slightly below eye level, 1m ahead
    lookAtCamera: true
))
```

**Key Concepts:**

| Function | Purpose |
|----------|---------|
| `simd_act(quaternion, vector)` | Rotates a vector by a quaternion — converts head-local offset to world-space |
| `Transform(matrix:)` | Creates a `Transform` from `simd_float4x4`, giving `.translation` and `.rotation` |
| `entity.look(at:from:relativeTo:forward:)` | Orients entity to face a target point |
| `CACurrentMediaTime()` | Provides timestamp for `queryDeviceAnchor` |

**Comfort Guidelines:**
- Avoid locking content rigidly to head movement — add smoothing/damping for comfort.
- For persistent HUD elements, consider using `lerp` to interpolate toward the target position over multiple frames.
- Place content at 1-3m distance; closer than 0.5m causes eye strain.
- Prefer anchoring to a point slightly below the user's forward gaze (~15 degrees).

### WorldAnchor

A persistent point in the real world. Use world anchors to remember positions across sessions.

```swift
// Create and add a world anchor
let worldAnchor = WorldAnchor(originFromAnchorTransform: someTransform)
try await worldTracking.addAnchor(worldAnchor)
print("Anchor ID: \(worldAnchor.id)")  // Save this UUID for persistence
```

#### Adding / Removing World Anchors

```swift
// Add
try await worldTracking.addAnchor(worldAnchor)

// Remove
try await worldTracking.removeAnchor(worldAnchor)

// Remove by ID
try await worldTracking.removeAnchor(forID: savedAnchorID)
```

### World Anchor Persistence

World anchors are **automatically persisted** by the system. When you add a world anchor, ARKit saves it and will relocalize it in future sessions.

Workflow:
1. Add a world anchor at a position.
2. Save the `worldAnchor.id` (UUID) in your app's storage (UserDefaults, Core Data, etc.).
3. In the next session, run `WorldTrackingProvider` and listen for anchor updates.
4. The system will deliver `.added` events for previously persisted anchors once they are relocalized.

```swift
// Session 1: Save anchor
let anchor = WorldAnchor(originFromAnchorTransform: transform)
try await worldTracking.addAnchor(anchor)
UserDefaults.standard.set(anchor.id.uuidString, forKey: "savedAnchorID")

// Session 2: Recover anchor
for await update in worldTracking.anchorUpdates {
    if update.event == .added {
        let anchorID = update.anchor.id
        if anchorID.uuidString == UserDefaults.standard.string(forKey: "savedAnchorID") {
            // Recovered! Place content at update.anchor.originFromAnchorTransform
        }
    }
}
```

### Monitoring World Anchor Updates

```swift
for await update in worldTracking.anchorUpdates {
    switch update.event {
    case .added:
        // New anchor detected or previously persisted anchor relocalized
        let anchor = update.anchor
        print("Anchor added: \(anchor.id), tracked: \(anchor.isTracked)")

    case .updated:
        // Anchor's transform refined
        let anchor = update.anchor
        // Update your virtual content position

    case .removed:
        // Anchor removed
        let anchor = update.anchor
        // Remove associated virtual content

    @unknown default:
        break
    }
}
```

### World Anchor Tracking Patterns

Source: [Tracking points in world space](https://developer.apple.com/documentation/visionos/tracking-points-in-world-space)

```swift
// Start world tracking and receive anchor updates
let session = ARKitSession()
let worldInfo = WorldTrackingProvider()
Task {
    try await session.run([worldInfo])
    for await update in worldInfo.anchorUpdates {
        switch update.event {
        case .added, .updated:
            print("Anchor position updated.")
        case .removed:
            print("Anchor position now unknown.")
        }
    }
}
```

```swift
// Create and add world anchors relative to a detected plane
let anchor = WorldAnchor(originFromAnchorTransform: deskPlane.originFromAnchorTransform + offset)
try await worldInfo.addAnchor(anchor)
```

**Key rules:**
- ARKit only persists the UUID and pose — your app must persist any semantic meaning (what object goes at that anchor)
- `anchorUpdates` only delivers **nearby** anchors, not all anchors ever created
- Digital Crown space repositioning updates all anchor positions relative to the new world origin
- Use `queryDeviceAnchor(atTimestamp:)` for low-latency device pose (especially with Compositor Services)

---

## 5. Plane Detection

### PlaneDetectionProvider

Detects real-world surfaces (floors, walls, tables, etc.).

**Authorization required**: `.worldSensing`

```swift
// Detect both horizontal and vertical planes
let planeDetection = PlaneDetectionProvider(alignments: [.horizontal, .vertical])
try await session.run([planeDetection])
```

### Alignment Options

```swift
// Horizontal only (floors, tables, ceilings)
PlaneDetectionProvider(alignments: [.horizontal])

// Vertical only (walls)
PlaneDetectionProvider(alignments: [.vertical])

// Both
PlaneDetectionProvider(alignments: [.horizontal, .vertical])
```

### PlaneAnchor

| Property | Type | Description |
|----------|------|-------------|
| `id` | `UUID` | Unique identifier |
| `originFromAnchorTransform` | `simd_float4x4` | Plane's transform in world space |
| `geometry` | `PlaneAnchor.Geometry` | Plane boundary geometry |
| `classification` | `PlaneAnchor.Classification` | Semantic classification |
| `alignment` | `PlaneAnchor.Alignment` | `.horizontal` or `.vertical` |
| `isTracked` | `Bool` | Whether currently tracked |

### PlaneAnchor.Classification

| Classification | Description |
|---------------|-------------|
| `.wall` | Vertical wall surface |
| `.floor` | Floor surface |
| `.ceiling` | Ceiling surface |
| `.table` | Table or desk surface |
| `.seat` | Chair or seat surface |
| `.door` | Door surface |
| `.window` | Window surface |
| `.notAvailable` | Classification not yet determined |
| `.undetermined` | System cannot classify this plane |
| `.unknown(_)` | Unknown future classification |

### PlaneAnchor.Geometry

| Property | Type | Description |
|----------|------|-------------|
| `extent` | `PlaneAnchor.Geometry.Extent` | The plane's rectangular extent |
| `meshVertices` | `GeometrySource` | Vertex positions of the boundary polygon |
| `meshFaces` | `GeometryElement` | Triangle indices for the boundary mesh |

### PlaneAnchor.Geometry.Extent

| Property | Type | Description |
|----------|------|-------------|
| `width` | `Float` | Width of the plane extent (meters) |
| `height` | `Float` | Height of the plane extent (meters) |
| `anchorFromExtentTransform` | `simd_float4x4` | Transform from extent center to anchor space |

**World-space transform of a plane extent:**

```swift
// Compound transform: anchor-to-world × extent-to-anchor
let worldTransform = matrix_multiply(
    anchor.originFromAnchorTransform,
    anchor.geometry.extent.anchorFromExtentTransform
)
entity.transform = Transform(matrix: worldTransform)
```

### Creating an Occluder from a Detected Plane

```swift
func createPlaneOccluder(for anchor: PlaneAnchor) -> ModelEntity {
    let extent = anchor.geometry.extent
    let mesh = MeshResource.generatePlane(width: extent.width, height: extent.height)
    let entity = ModelEntity(mesh: mesh, materials: [OcclusionMaterial()])

    entity.transform = Transform(matrix: matrix_multiply(
        anchor.originFromAnchorTransform,
        extent.anchorFromExtentTransform
    ))

    // Static physics for invisible collision surfaces
    entity.generateCollisionShapes(recursive: true, static: true)
    entity.components.set(PhysicsBodyComponent(
        massProperties: .default,
        material: .generate(friction: 0.5, restitution: 0.3),
        mode: .static
    ))
    return entity
}
```

See [Immersion examples](../visionos-immersion-ref/examples.md) for the complete occlusion strategy comparison (Plane Detection vs Scene Reconstruction).

### Monitoring Plane Updates

```swift
for await update in planeDetection.anchorUpdates {
    let plane = update.anchor

    switch update.event {
    case .added:
        print("New plane: \(plane.classification), alignment: \(plane.alignment)")
        print("Size: \(plane.geometry.width) x \(plane.geometry.height) m")

    case .updated:
        // Plane boundary or classification refined
        if plane.classification == .table {
            // Update table surface visualization
        }

    case .removed:
        // Plane no longer detected
        break

    @unknown default:
        break
    }
}
```

### Finding Specific Surfaces

```swift
func findFloor(planeDetection: PlaneDetectionProvider) async -> PlaneAnchor? {
    for await update in planeDetection.anchorUpdates {
        if update.event == .added || update.event == .updated {
            if update.anchor.classification == .floor && update.anchor.isTracked {
                return update.anchor
            }
        }
    }
    return nil
}
```

### Two-Tier Plane Detection Approach

Source: [Placing content on detected planes](https://developer.apple.com/documentation/visionos/placing-content-on-detected-planes)
Sample: ObjectPlacementExample (visionOS 26.0+)

**Simple approach** — `AnchorEntity` with plane target. No authorization needed:

```swift
// AnchorEntity for simple plane anchoring (no authorization needed)
AnchorEntity(.plane(.horizontal, classification: .table, minimumBounds: [0.5, 0.5]))
```

**Advanced approach** — `ARKitSession` + `PlaneDetectionProvider` for specific plane selection, real-time tracking. Requires `.worldSensing` authorization:

```swift
// PlaneDetectionProvider with filtering
let session = ARKitSession()
let planeData = PlaneDetectionProvider(alignments: [.horizontal, .vertical])
Task {
    try await session.run([planeData])
    for await update in planeData.anchorUpdates {
        if update.anchor.classification == .window { continue }
        switch update.event {
        case .added, .updated:
            await updatePlane(update.anchor)
        case .removed:
            await removePlane(update.anchor)
        }
    }
}
```

### Entity Management for Detected Planes

```swift
@MainActor var planeAnchors: [UUID: PlaneAnchor] = [:]
@MainActor var entityMap: [UUID: Entity] = [:]

@MainActor
func updatePlane(_ anchor: PlaneAnchor) {
    if planeAnchors[anchor.id] == nil {
        let entity = ModelEntity(mesh: .generateText(anchor.classification.description))
        entityMap[anchor.id] = entity
        rootEntity.addChild(entity)
    }
    entityMap[anchor.id]?.transform = Transform(matrix: anchor.originFromAnchorTransform)
}

@MainActor
func removePlane(_ anchor: PlaneAnchor) {
    entityMap[anchor.id]?.removeFromParent()
    entityMap.removeValue(forKey: anchor.id)
    planeAnchors.removeValue(forKey: anchor.id)
}
```

---

## 6. Scene Reconstruction

### SceneReconstructionProvider

Generates a 3D mesh of the user's environment. Used for occlusion, physics, and spatial understanding.

**Authorization required**: `.worldSensing`

```swift
let sceneReconstruction = SceneReconstructionProvider()
try await session.run([sceneReconstruction])
```

### MeshAnchor

| Property | Type | Description |
|----------|------|-------------|
| `id` | `UUID` | Unique identifier for this mesh chunk |
| `originFromAnchorTransform` | `simd_float4x4` | Mesh transform in world space |
| `geometry` | `MeshAnchor.Geometry` | The mesh geometry data |
| `isTracked` | `Bool` | Whether currently tracked |

### MeshAnchor.Geometry

| Property | Type | Description |
|----------|------|-------------|
| `vertices` | `GeometrySource` | Vertex positions |
| `normals` | `GeometrySource` | Vertex normals |
| `faces` | `GeometryElement` | Triangle indices |
| `classifications` | `GeometrySource?` | Per-face semantic classification |

### GeometrySource

```swift
let vertices = meshAnchor.geometry.vertices
vertices.count       // Number of vertices
vertices.format      // MTLVertexFormat (e.g., .float3)
vertices.buffer      // Raw data buffer
vertices.stride      // Bytes between vertices
vertices.offset      // Byte offset to first vertex
```

### GeometryElement (Faces)

```swift
let faces = meshAnchor.geometry.faces
faces.count              // Number of triangles
faces.primitive          // .triangle
faces.bytesPerIndex      // 2 (UInt16) or 4 (UInt32)
faces.buffer             // Raw index buffer
```

### Accessing Vertex Data

```swift
extension GeometrySource {
    func asFloat3Array() -> [simd_float3] {
        let pointer = buffer.contents().advanced(by: offset)
        var result: [simd_float3] = []
        for i in 0..<count {
            let vertex = pointer.advanced(by: stride * i)
                .assumingMemoryBound(to: simd_float3.self)
                .pointee
            result.append(vertex)
        }
        return result
    }
}
```

### Converting to MeshResource (RealityKit)

```swift
extension MeshAnchor {
    func toMeshResource() throws -> MeshResource {
        var descriptor = MeshDescriptor(name: "sceneMesh")

        // Vertices
        let vertices = geometry.vertices.asFloat3Array()
        descriptor.positions = MeshBuffers.Positions(vertices)

        // Normals
        if let normals = geometry.normals {
            let normalArray = normals.asFloat3Array()
            descriptor.normals = MeshBuffers.Normals(normalArray)
        }

        // Faces (triangle indices)
        let faceData = geometry.faces
        let indexCount = faceData.count * 3
        let pointer = faceData.buffer.contents()
        var indices: [UInt32] = []

        if faceData.bytesPerIndex == 2 {
            let typedPointer = pointer.bindMemory(to: UInt16.self, capacity: indexCount)
            for i in 0..<indexCount {
                indices.append(UInt32(typedPointer[i]))
            }
        } else {
            let typedPointer = pointer.bindMemory(to: UInt32.self, capacity: indexCount)
            for i in 0..<indexCount {
                indices.append(typedPointer[i])
            }
        }

        descriptor.primitives = .triangles(indices)

        return try MeshResource.generate(from: [descriptor])
    }
}
```

### Complete Scene Reconstruction Manager

```swift
import ARKit
import RealityKit

@Observable
class SceneReconstructionManager {
    let session = ARKitSession()
    let sceneReconstruction = SceneReconstructionProvider()

    var meshEntities: [UUID: ModelEntity] = [:]
    let contentEntity = Entity()

    func start() async {
        do {
            try await session.run([sceneReconstruction])
        } catch {
            print("Failed to start scene reconstruction: \(error)")
            return
        }

        await processSceneUpdates()
    }

    func processSceneUpdates() async {
        for await update in sceneReconstruction.anchorUpdates {
            let meshAnchor = update.anchor

            switch update.event {
            case .added, .updated:
                do {
                    let meshResource = try meshAnchor.toMeshResource()

                    // Create occluding material (invisible but occludes virtual content)
                    let material = OcclusionMaterial()
                    let entity: ModelEntity

                    if let existing = meshEntities[meshAnchor.id] {
                        entity = existing
                        entity.model = ModelComponent(mesh: meshResource, materials: [material])
                    } else {
                        entity = ModelEntity(mesh: meshResource, materials: [material])
                        meshEntities[meshAnchor.id] = entity
                        contentEntity.addChild(entity)
                    }

                    entity.transform = Transform(matrix: meshAnchor.originFromAnchorTransform)

                    // Add collision for physics (optional)
                    let shape = try await ShapeResource.generateStaticMesh(from: meshResource)
                    entity.components.set(CollisionComponent(shapes: [shape]))

                } catch {
                    print("Mesh conversion error: \(error)")
                }

            case .removed:
                if let entity = meshEntities.removeValue(forKey: meshAnchor.id) {
                    entity.removeFromParent()
                }

            @unknown default:
                break
            }
        }
    }
}
```

### Per-Face Classification

Scene reconstruction meshes can include per-face semantic labels:

```swift
if let classifications = meshAnchor.geometry.classifications {
    let pointer = classifications.buffer.contents()
        .advanced(by: classifications.offset)

    for i in 0..<classifications.count {
        let rawValue = pointer.advanced(by: classifications.stride * i)
            .assumingMemoryBound(to: UInt8.self)
            .pointee
        let classification = MeshAnchor.MeshClassification(rawValue: rawValue)
        // classification: .floor, .wall, .ceiling, .table, .seat, .door, .window, etc.
    }
}
```

### MeshAnchor.MeshClassification

| Value | Description |
|-------|-------------|
| `.none` | Not classified |
| `.wall` | Wall |
| `.floor` | Floor |
| `.ceiling` | Ceiling |
| `.table` | Table |
| `.seat` | Seat |
| `.door` | Door |
| `.window` | Window |

### Generic GeometrySource Extension

Cleaner vertex/normal extraction using generics:

```swift
extension GeometrySource {
    func asArray<T>(ofType: T.Type) -> [T] {
        assert(MemoryLayout<T>.stride == stride,
               "Invalid stride \(MemoryLayout<T>.stride); expected \(stride)")
        return (0..<count).map {
            buffer.contents()
                .advanced(by: offset + stride * Int($0))
                .assumingMemoryBound(to: T.self).pointee
        }
    }

    func asSIMD3<T>(ofType: T.Type) -> [SIMD3<T>] {
        asArray(ofType: (T, T, T).self).map { .init($0.0, $0.1, $0.2) }
    }
}
```

### Scene Mesh with Physics and Interaction

Full pattern: occlusion + collision + physics + interaction on mesh entities:

```swift
func createMeshEntity(from anchor: MeshAnchor) throws -> ModelEntity {
    let meshResource = try anchor.toMeshResource()
    let material = OcclusionMaterial()
    let entity = ModelEntity(mesh: meshResource, materials: [material])

    // Static collision shape from mesh
    Task {
        let shape = try await ShapeResource.generateStaticMesh(from: anchor)
        entity.collision = CollisionComponent(shapes: [shape], isStatic: true)
        entity.physicsBody = PhysicsBodyComponent(mode: .static)

        // Optional: make mesh tappable/interactive
        entity.components.set(InputTargetComponent())
    }

    entity.transform = Transform(matrix: anchor.originFromAnchorTransform)
    return entity
}
```

### Classification-Colored Mesh (Debug Visualization)

Apply different colors based on per-face classification for debugging:

```swift
func colorForClassification(_ classification: MeshAnchor.MeshClassification) -> UIColor {
    switch classification {
    case .wall:    return .blue.withAlphaComponent(0.3)
    case .floor:   return .green.withAlphaComponent(0.3)
    case .ceiling: return .yellow.withAlphaComponent(0.3)
    case .table:   return .orange.withAlphaComponent(0.3)
    case .seat:    return .purple.withAlphaComponent(0.3)
    case .door:    return .cyan.withAlphaComponent(0.3)
    case .window:  return .white.withAlphaComponent(0.3)
    default:       return .gray.withAlphaComponent(0.1)
    }
}
```

**Note:** Per-face coloring requires splitting the mesh by classification and creating separate `MeshResource.Part` instances with different material indices, since RealityKit does not support per-face materials on a single Part.

### Key Patterns Summary

| Use Case | Material | Collision | Physics |
|----------|----------|-----------|---------|
| Occlusion only | `OcclusionMaterial()` | Optional | No |
| Occlusion + physics | `OcclusionMaterial()` | `ShapeResource.generateStaticMesh(from:)` | `.static` |
| Debug wireframe | `SimpleMaterial(color: .green, isMetallic: false)` | Optional | No |
| Interactive mesh | Any material | Required | Optional |

**Important Checks:**
- `SceneReconstructionProvider.isSupported` — verify device capability before setup
- Scene reconstruction requires `.worldSensing` authorization and Full Immersive Space
- Mesh chunks arrive incrementally via `anchorUpdates` — handle `.added`, `.updated`, `.removed`
- Each `MeshAnchor` covers a volume; many anchors together form the full room mesh

---

## 7. Image Tracking

### ImageTrackingProvider

Detects and tracks known 2D images in the environment.

**Authorization required**: `.worldSensing`

### Creating Reference Images

```swift
// From a CGImage
let cgImage: CGImage = ...
let referenceImage = ReferenceImage(
    cgImage: cgImage,
    physicalSize: CGSize(width: 0.1, height: 0.1)  // Real-world size in meters
)
referenceImage.name = "myPoster"

// From a named image in asset catalog
// Add images to an AR Resource Group in your asset catalog
```

### Running Image Tracking

```swift
let imageTracking = ImageTrackingProvider(
    referenceImages: [referenceImage1, referenceImage2]
)
try await session.run([imageTracking])
```

### ImageAnchor

| Property | Type | Description |
|----------|------|-------------|
| `id` | `UUID` | Unique identifier |
| `originFromAnchorTransform` | `simd_float4x4` | Image pose in world space |
| `referenceImage` | `ReferenceImage` | The matched reference image |
| `isTracked` | `Bool` | Whether image is currently visible |
| `estimatedScaleFactor` | `Float` | Estimated scale relative to reference |

### Monitoring Image Detection

```swift
for await update in imageTracking.anchorUpdates {
    let imageAnchor = update.anchor

    switch update.event {
    case .added:
        print("Detected image: \(imageAnchor.referenceImage.name ?? "unknown")")
        // Place content at imageAnchor.originFromAnchorTransform

    case .updated:
        // Image pose updated — update content position
        if imageAnchor.isTracked {
            // Update virtual content transform
        }

    case .removed:
        // Image no longer visible
        break

    @unknown default:
        break
    }
}
```

### Complete Image Tracking Example

```swift
import ARKit
import RealityKit

@Observable
class ImageTrackingManager {
    let session = ARKitSession()
    var imageTracking: ImageTrackingProvider?

    func start() async {
        guard let image = UIImage(named: "targetPoster")?.cgImage else { return }

        let reference = ReferenceImage(
            cgImage: image,
            physicalSize: CGSize(width: 0.3, height: 0.3) // 30cm x 30cm
        )
        reference.name = "poster"

        let provider = ImageTrackingProvider(referenceImages: [reference])
        imageTracking = provider

        do {
            try await session.run([provider])
        } catch {
            print("Image tracking failed: \(error)")
            return
        }

        for await update in provider.anchorUpdates {
            let anchor = update.anchor
            switch update.event {
            case .added:
                // Place 3D content on top of the detected image
                let transform = anchor.originFromAnchorTransform
                // Create and position your RealityKit entity at this transform

            case .updated:
                if anchor.isTracked {
                    // Image still visible — update content pose
                }

            case .removed:
                // Remove associated content
                break

            @unknown default:
                break
            }
        }
    }
}
```

---

## 8. Object Tracking (visionOS 2.0+)

### Overview

Object tracking detects and tracks real-world 3D objects that you have pre-scanned. This requires a trained reference object from Create ML.

**Availability**: visionOS 2.0+
**Authorization required**: `.worldSensing`

### Create ML Workflow

1. **Scan the object** using the Object Capture workflow or a scanning app.
2. **Open Create ML** and create a new **Spatial Object Tracking** project.
3. **Train** the model with your 3D scan data.
4. **Export** the `.referenceobject` file.
5. **Add** the `.referenceobject` to your Xcode project.

### Loading Reference Objects

```swift
// Load from bundle
let referenceObject = try await ReferenceObject(named: "myObject", in: Bundle.main)

// Load from URL
let url = Bundle.main.url(forResource: "myObject", withExtension: "referenceobject")!
let referenceObject = try await ReferenceObject(from: url)
```

### ObjectTrackingProvider

```swift
let objectTracking = ObjectTrackingProvider(
    referenceObjects: [referenceObject]
)
try await session.run([objectTracking])
```

### ObjectAnchor

| Property | Type | Description |
|----------|------|-------------|
| `id` | `UUID` | Unique identifier |
| `originFromAnchorTransform` | `simd_float4x4` | Object's current world-space transform |
| `referenceObject` | `ReferenceObject` | The matched reference object |
| `isTracked` | `Bool` | Whether object is currently tracked |
| `boundingBox` | `BoundingBox` | 3D bounding box of the detected object |

### BoundingBox

```swift
let box = objectAnchor.boundingBox
box.center  // simd_float3 — center in anchor space
box.extent  // simd_float3 — width, height, depth in meters
```

### Monitoring Object Updates

```swift
for await update in objectTracking.anchorUpdates {
    let anchor = update.anchor

    switch update.event {
    case .added:
        print("Object detected: \(anchor.referenceObject.name)")
        let transform = anchor.originFromAnchorTransform
        let size = anchor.boundingBox.extent
        // Attach virtual content aligned to the real object

    case .updated:
        if anchor.isTracked {
            // Object moved — update virtual overlay
        }

    case .removed:
        // Object lost
        break

    @unknown default:
        break
    }
}
```

---

## 9. Barcode Detection (visionOS 2.0+, Enterprise)

### Overview

Detects barcodes and QR codes in the environment. This is an **Enterprise API** requiring an enterprise entitlement.

**Availability**: visionOS 2.0+
**Requires**: Enterprise API entitlement
**Authorization required**: `.worldSensing`

### BarcodeDetectionProvider

```swift
// Detect specific symbologies
let barcodeDetection = BarcodeDetectionProvider(
    symbologies: [.qr, .ean13, .code128]
)
try await session.run([barcodeDetection])
```

### Supported Symbologies

| Symbology | Description |
|-----------|-------------|
| `.qr` | QR Code |
| `.ean8` | EAN-8 |
| `.ean13` | EAN-13 |
| `.upce` | UPC-E |
| `.code39` | Code 39 |
| `.code93` | Code 93 |
| `.code128` | Code 128 |
| `.dataMatrix` | Data Matrix |
| `.pdf417` | PDF417 |
| `.aztec` | Aztec |
| `.itf14` | ITF-14 |

### BarcodeAnchor

| Property | Type | Description |
|----------|------|-------------|
| `id` | `UUID` | Unique identifier |
| `originFromAnchorTransform` | `simd_float4x4` | Barcode's world-space pose |
| `payloadString` | `String?` | Decoded barcode content |
| `symbology` | `BarcodeDetectionProvider.Symbology` | Detected barcode type |
| `isTracked` | `Bool` | Whether barcode is currently visible |
| `extent` | `simd_float2` | Physical size of barcode in meters |

### Monitoring Barcode Detection

```swift
for await update in barcodeDetection.anchorUpdates {
    let barcode = update.anchor

    switch update.event {
    case .added:
        if let payload = barcode.payloadString {
            print("Barcode [\(barcode.symbology)]: \(payload)")
            // Position a label or action button at barcode.originFromAnchorTransform
        }

    case .updated:
        // Barcode pose refined
        break

    case .removed:
        // Barcode no longer visible
        break

    @unknown default:
        break
    }
}
```

---

## 10. Room Tracking (visionOS 2.0+)

### Overview

Provides room-level spatial understanding including room boundaries and a room mesh.

Source: [Building local experiences with room tracking](https://developer.apple.com/documentation/visionos/building-local-experiences-with-room-tracking)
Sample: BuildingLocalExperiencesWithRoomTracking (visionOS 2.0+)

**Availability**: visionOS 2.0+
**Authorization required**: `.worldSensing`
**Info.plist**: `NSWorldSensingUsageDescription` required

### Authorization Check

```swift
func areAllDataProvidersAuthorized() async -> Bool {
    let authorization = await ARKitSession().queryAuthorization(for: [.worldSensing])
    return authorization[.worldSensing] != .denied
}
```

### RoomTrackingProvider Setup

```swift
private let session = ARKitSession()
private let worldTracking = WorldTrackingProvider()
private let roomTracking = RoomTrackingProvider()
```

### RoomAnchor

| Property | Type | Description |
|----------|------|-------------|
| `id` | `UUID` | Unique room identifier |
| `originFromAnchorTransform` | `simd_float4x4` | Room's coordinate origin |
| `geometry` | `MeshAnchor.Geometry` | Room boundary mesh |
| `isCurrentRoom` | `Bool` | Person is in this room |
| `isTracked` | `Bool` | Whether room is currently tracked |

**Key RoomAnchor API:**
- `RoomAnchor.isCurrentRoom` — person is in this room
- `RoomAnchor.geometry` — room mesh geometry
- `RoomAnchor.contains(_:)` — point inside room check
- `RoomAnchor.geometries(of: .wall)` — wall-specific geometry

### Room Containment Check

```swift
// Check if a point is inside the detected room
let roomAnchor: RoomAnchor = ...
let worldPoint = simd_float3(x: 1.0, y: 0.5, z: -2.0)

if roomAnchor.contains(worldPoint) {
    print("Point is inside this room")
} else {
    print("Point is outside this room")
}
```

### Processing Room Tracking Updates with Mesh Visualization

```swift
func processRoomTrackingUpdates() async {
    for await update in roomTracking.anchorUpdates {
        let roomAnchor = update.anchor
        switch update.event {
        case .removed:
            roomAnchors.removeValue(forKey: roomAnchor.id)
            roomEntities[roomAnchor.id]?.removeFromParent()
            roomEntities.removeValue(forKey: roomAnchor.id)
        case .added, .updated:
            roomAnchors[roomAnchor.id] = roomAnchor
            guard let roomMeshResource = roomAnchor.geometry.asMeshResource() else { continue }
            if update.event == .added {
                let roomEntity = ModelEntity(mesh: roomMeshResource, materials: [occlusionMaterial])
                roomEntity.transform = Transform(matrix: roomAnchor.originFromAnchorTransform)
                roomEntities[roomAnchor.id] = roomEntity
                roomEntity.isEnabled = roomAnchor.isCurrentRoom
                roomRoot.addChild(roomEntity)
            } else {
                guard let roomEntity = roomEntities[roomAnchor.id] else { continue }
                roomEntity.model?.mesh = roomMeshResource
                roomEntity.transform = Transform(matrix: roomAnchor.originFromAnchorTransform)
                roomEntity.isEnabled = roomAnchor.isCurrentRoom
            }
        }
    }
}
```

### Wall Raycasting from Device Pose

```swift
func updateFacingWall() {
    let distance: Float = 10
    let deviceAnchor = worldTracking.queryDeviceAnchor(atTimestamp: CACurrentMediaTime())
    guard let deviceAnchor, deviceAnchor.isTracked == true else { return }
    let deviceInOriginCoordinates = deviceAnchor.originFromAnchorTransform
    let lookAtPointInDeviceCoordinate = SIMD4<Float>(0, 0, -distance, 1)
    let lookAtPointInOriginCoordinates = deviceInOriginCoordinates * lookAtPointInDeviceCoordinate
    guard let scene = colliderWallsRoot.scene else { return }
    let hitWall = scene.raycast(from: deviceInOriginCoordinates.columns.3.xyz,
                                 to: lookAtPointInOriginCoordinates.xyz,
                                 query: .nearest)
    guard !hitWall.isEmpty else { return }
    renderWallRoot.children.removeAll()
    let hitEntity = hitWall[0].entity
    currentRenderedWall = hitEntity
    renderWallRoot.addChild(hitEntity)
}
```

### Accessing Room Mesh

```swift
let room: RoomAnchor = ...
let geometry = room.geometry

// Same structure as MeshAnchor.Geometry
let vertexCount = geometry.vertices.count
let faceCount = geometry.faces.count

// Convert to MeshResource for visualization
// Use the same approach as SceneReconstructionProvider mesh conversion
```

### Room Tracking Limitations

- **Not supported**: outdoors, Travel Mode
- **Degraded by**: clutter, large furniture, very large spaces, low light

---

## 13. Multi-Provider Pattern

You can run multiple providers simultaneously through a single ARKitSession. This is the recommended pattern for apps needing multiple sensing capabilities.

```swift
import ARKit

@Observable
class SpatialTrackingManager {
    let session = ARKitSession()

    let handTracking = HandTrackingProvider()
    let worldTracking = WorldTrackingProvider()
    let planeDetection = PlaneDetectionProvider(alignments: [.horizontal, .vertical])
    let sceneReconstruction = SceneReconstructionProvider()

    func start() async {
        // Check authorization first
        let authResult = await session.requestAuthorization(for: [.handTracking, .worldSensing])

        var providers: [any DataProvider] = []

        if authResult[.handTracking] == .allowed {
            providers.append(handTracking)
        }
        if authResult[.worldSensing] == .allowed {
            providers.append(worldTracking)
            providers.append(planeDetection)
            providers.append(sceneReconstruction)
        }

        guard !providers.isEmpty else {
            print("No providers authorized")
            return
        }

        do {
            try await session.run(providers)
        } catch {
            print("Failed to start providers: \(error)")
            return
        }

        // Process all providers concurrently
        await withTaskGroup(of: Void.self) { group in
            group.addTask { await self.processHandUpdates() }
            group.addTask { await self.processWorldUpdates() }
            group.addTask { await self.processPlaneUpdates() }
            group.addTask { await self.processSceneUpdates() }
            group.addTask { await self.monitorSessionEvents() }
        }
    }

    func processHandUpdates() async {
        for await update in handTracking.anchorUpdates {
            // Handle hand tracking updates
        }
    }

    func processWorldUpdates() async {
        for await update in worldTracking.anchorUpdates {
            // Handle world anchor updates
        }
    }

    func processPlaneUpdates() async {
        for await update in planeDetection.anchorUpdates {
            // Handle plane detection updates
        }
    }

    func processSceneUpdates() async {
        for await update in sceneReconstruction.anchorUpdates {
            // Handle mesh updates
        }
    }

    func monitorSessionEvents() async {
        for await event in session.events {
            switch event {
            case .authorizationChanged(type: let type, status: let status):
                print("Authorization changed: \(type) -> \(status)")
            case .dataProviderStateChanged(_, newState: let state, error: let error):
                print("Provider state: \(state), error: \(String(describing: error))")
            @unknown default:
                break
            }
        }
    }
}
```

---

## Animating Hand Models (Glove Pattern)

Replace the wearer's hands with custom 3D models (gloves, robot hands, etc.) driven by ARKit hand skeleton data.

### Requirements
- **Immersive Space** with `.full` immersion style
- **USD model** with 27 joints matching ARKit `HandSkeleton` joint order
- **Rest pose**: fingers forward (-Z), palm down (-Y), wrist as origin
- **Hands Tracking** capability + `NSHandsTrackingUsageDescription`

### Hide Wearer's Hands

```swift
ImmersiveSpace(id: appModel.immersiveSpaceID) {
    ImmersiveView()
}
.immersionStyle(selection: .constant(.full), in: .full)
.upperLimbVisibility(.hidden)
```

### Load Glove Models and Track Hands

```swift
@State private var arkitSession = ARKitSession()
@State private var handTrackingProvider = HandTrackingProvider()
@State private var leftGlove: ModelEntity?
@State private var rightGlove: ModelEntity?

var body: some View {
    RealityView { content in
        let root = Entity()

        if let glove = await loadGloveModel(named: "LeftGlove") {
            leftGlove = glove
            root.addChild(glove)
        }
        if let glove = await loadGloveModel(named: "RightGlove") {
            rightGlove = glove
            root.addChild(glove)
        }
        content.add(root)
    }
    .task {
        do {
            try await arkitSession.run([handTrackingProvider])
        } catch {
            print("Failed to start hand tracking: \(error)")
        }
        await updateGlovesFromHandAnchors()
    }
}
```

### Update Glove Position and Joint Rotations

```swift
private func updateGlovesFromHandAnchors() async {
    for await anchorUpdate in handTrackingProvider.anchorUpdates {
        let handAnchor = anchorUpdate.anchor

        guard let glove = handAnchor.chirality == .left ? leftGlove : rightGlove,
              let handSkeleton = handAnchor.handSkeleton else { continue }

        // Hide glove when tracking is lost
        glove.isEnabled = handAnchor.isTracked
        guard handAnchor.isTracked else { continue }

        // Position glove at wrist
        glove.transform = Transform(matrix: handAnchor.originFromAnchorTransform)

        // Apply joint rotations from skeleton to model
        updateJointRotations(for: glove, using: handSkeleton)
    }
}

private func updateJointRotations(for glove: ModelEntity, using handSkeleton: HandSkeleton) {
    let joints = handSkeleton.allJoints

    // Joint order in USD must match ARKit HandSkeleton joint order
    for (index, joint) in joints.enumerated() {
        let jointTransform = handSkeleton.joint(joint.name).parentFromJointTransform
        let rotation = simd_quatf(jointTransform)
        glove.jointTransforms[index].rotation = rotation
    }
}
```

### Key Concepts

| Concept | Detail |
|---------|--------|
| `originFromAnchorTransform` | World-space position/rotation of the wrist |
| `parentFromJointTransform` | Joint rotation relative to parent joint (kinematic chain) |
| `ModelEntity.jointTransforms` | Array of transforms for skeletal mesh animation |
| `HandSkeleton.allJoints` | All 27 joints in consistent order |
| `upperLimbVisibility(.hidden)` | Hides user's real hands (full immersion only) |

### Performance Notes
- Glove models take time to load (especially debug builds) — **preload** for better UX
- Dereference glove models when dismissing immersive space to free memory
- Joint rotation updates happen every frame via `anchorUpdates` async stream

---

## Quick Reference: Error Handling Pattern

```swift
do {
    try await session.run([provider])
} catch let error as ARKitSession.Error {
    switch error {
    case .notAvailable:
        print("ARKit not available on this device")
    case .sensorFailed:
        print("Sensor hardware failure")
    case .worldTrackingFailed:
        print("World tracking failed")
    default:
        print("ARKit error: \(error)")
    }
} catch {
    print("Unexpected error: \(error)")
}
```

---

## Native ARKit in RealityKit: AnchorStateEvents (WWDC25-287)

Source: [What's new in RealityKit](https://developer.apple.com/videos/play/wwdc2025/287/)

### SpatialTrackingSession with Scene Understanding

```swift
@State var spatialTrackingSession = SpatialTrackingSession()

RealityView { content in
    let configuration = SpatialTrackingSession.Configuration(
        tracking: [.plane],
        sceneUnderstanding: [.collision, .physics]
    )
    if let unavailableCapabilities = await spatialTrackingSession.run(configuration) {
        // Handle missing capabilities
    }
}
```

Scene understanding flags: `.collision` (objects collide with room mesh), `.physics` (room mesh participates in physics simulation).

### AnchorEntity with Classification

```swift
let planeAnchor = AnchorEntity(.plane(.horizontal,
                                      classification: .table,
                                      minimumBounds: [0.15, 0.15]))
content.add(planeAnchor)
```

### AnchorStateEvents

Subscribe to anchor lifecycle events via RealityKit (no ARKit session management needed):

```swift
// DidAnchor — fires when entity successfully anchors to environment
content.subscribe(to: AnchorStateEvents.DidAnchor.self) { event in
    guard let anchorComponent = event.entity.components[ARKitAnchorComponent.self] else { return }
    guard let planeAnchor = anchorComponent.anchor as? PlaneAnchor else { return }

    let worldSpaceFromExtent =
        planeAnchor.originFromAnchorTransform *
        planeAnchor.geometry.extent.anchorFromExtentTransform

    gameRoot.transform = Transform(matrix: worldSpaceFromExtent)
}
```

| Event | Description |
|---|---|
| `AnchorStateEvents.DidAnchor` | Entity successfully anchored to environment |
| `AnchorStateEvents.WillUnanchor` | Entity is about to lose its anchor |
| `AnchorStateEvents.FailedToAnchor` | Anchoring failed |

### ARKitAnchorComponent

Holds raw ARKit data on anchored entities:

```swift
guard let anchorComponent = entity.components[ARKitAnchorComponent.self] else { return }
// Cast to specific ARKit anchor type
if let planeAnchor = anchorComponent.anchor as? PlaneAnchor {
    let transform = planeAnchor.originFromAnchorTransform
    let extents = planeAnchor.geometry.extent.anchorFromExtentTransform
}
```

### macOS ARKit via Remote Device (WWDC25-294)

ARKit and WorldTrackingProvider are now available on macOS for Mac → Vision Pro streaming:

```swift
struct MyCompositorContent: CompositorContent {
    @Environment(\.remoteDeviceIdentifier) private var remoteDeviceIdentifier

    var body: some CompositorContent {
        CompositorLayer(configuration: MyConfiguration()) { @MainActor layerRenderer in
            guard let remoteDeviceIdentifier else { return }
            let arSession = ARKitSession(device: remoteDeviceIdentifier)
            Renderer.startRenderLoop(layerRenderer, arSession)
        }
    }
}
```

## Spatial Accessory Tracking via ARKit (WWDC25-289)

Source: [Explore spatial accessory input on visionOS](https://developer.apple.com/videos/play/wwdc2025/289/)

### AccessoryTrackingProvider (Direct ARKit)

For custom rendering or direct ARKit usage without RealityKit:

```swift
import ARKit
import GameController

// Create Accessory from GCDevice
let stylus: GCStylus = ...
let accessory = Accessory(device: stylus)

// Track via AccessoryTrackingProvider
let provider = AccessoryTrackingProvider(accessories: [accessory])
let session = ARKitSession()
try await session.run([provider])

// Handle updates — similar pattern to HandTrackingProvider
for await update in provider.anchorUpdates {
    switch update.event {
    case .added, .updated:
        let anchor = update.anchor // AccessoryAnchor
        // Use anchor.transform, anchor.heldChirality, etc.
    case .removed:
        break
    }
}
```

### AccessoryAnchor Properties

| Property | Type | Description |
|----------|------|-------------|
| `heldChirality` | `Chirality?` | `.left`, `.right`, or `nil` if not held |
| `relativeMotion` | `SIMD3<Float>` | Relative movement in space |
| `relativeRotation` | `simd_quatf` | Relative rotational movement |
| `trackingState` | `TrackingState` | Quality of tracking (cameras + sensors) |

### Prediction vs Continuous Updates

```swift
// Stream-based accurate updates (like handTracking.anchorUpdates)
for await update in provider.anchorUpdates { ... }

// On-demand prediction for interactive feedback (like handTracking.latestAnchors)
let predicted = provider.latestAnchors
```

### Re-running Session on Connect/Disconnect

When accessories connect or disconnect, re-run the ARKit session with updated configuration:

```swift
// On new accessory connection
let newAccessory = Accessory(device: newDevice)
let updatedProvider = AccessoryTrackingProvider(accessories: currentAccessories + [newAccessory])
try await session.run([updatedProvider])
```

**Note**: Accessory tracking works in both Shared Space and Full Space. Only the focused, authorized app receives tracking data.

---
