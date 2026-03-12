# Examples & Patterns

## 1. GroupActivity Protocol

The `GroupActivity` protocol defines a shareable activity. Every SharePlay experience starts here.

### Protocol Requirements

```swift
import GroupActivities

struct WatchTogetherActivity: GroupActivity {
    // Required: unique activity type identifier (reverse-DNS recommended)
    static let activityIdentifier = "com.example.watchtogether"

    // Required: metadata describing the activity
    var metadata: GroupActivityMetadata {
        var meta = GroupActivityMetadata()
        meta.title = "Watch Together"
        meta.subtitle = "Stream the latest episode"
        meta.type = .watchTogether          // .watchTogether | .generic | .listenTogether | .shareScreenContent
        meta.previewImage = UIImage(named: "preview")?.cgImage
        meta.fallbackURL = URL(string: "https://example.com/watch")
        meta.supportsContinuationOnTV = true
        meta.preferredBroadcastOptions = .screenBroadcast
        return meta
    }
}
```

### GroupActivityMetadata Properties

| Property | Type | Description |
|----------|------|-------------|
| `title` | `String?` | Display name shown in SharePlay UI |
| `subtitle` | `String?` | Secondary description |
| `type` | `GroupActivityMetadata.ActivityType` | `.generic`, `.watchTogether`, `.listenTogether`, `.shareScreenContent` |
| `previewImage` | `CGImage?` | Thumbnail for the activity |
| `fallbackURL` | `URL?` | Universal link for participants without the app |
| `supportsContinuationOnTV` | `Bool` | Allow handoff to Apple TV |
| `preferredBroadcastOptions` | `GroupActivityMetadata.BroadcastOptions` | `.screenBroadcast`, `.none` |
| `sceneAssociationBehavior` | `GroupActivityMetadata.SceneAssociationBehavior` | `.default`, `.content(id:)`, `.none` |

### Activation Flow

```swift
// Step 1: Prepare for activation (check eligibility)
let result = try await WatchTogetherActivity().prepareForActivation()

switch result {
case .activationDisabled:
    // SharePlay not available (no FaceTime call, etc.)
    print("SharePlay is not available")
case .activationPreferred:
    // System recommends activation, proceed
    let activity = WatchTogetherActivity()
    _ = try await activity.activate()
    print("Activity activated")
case .cancelled:
    // User cancelled the activation prompt
    print("User cancelled")
@unknown default:
    break
}
```

### Direct Activation (Already in FaceTime)

```swift
let activity = WatchTogetherActivity()
do {
    _ = try await activity.activate()
} catch {
    print("Activation failed: \(error)")
}
```

### Activity with Transferable Content

```swift
struct DrawingActivity: GroupActivity, Transferable {
    let canvasID: String

    static let activityIdentifier = "com.example.drawing"

    var metadata: GroupActivityMetadata {
        var meta = GroupActivityMetadata()
        meta.title = "Draw Together"
        meta.type = .generic
        return meta
    }

    static var transferRepresentation: some TransferRepresentation {
        CodableRepresentation(contentType: .groupActivity)
    }
}
```

---

## 2. GroupSession Lifecycle

### Observing Sessions

```swift
import GroupActivities

@Observable
class SharePlayManager {
    var session: GroupSession<WatchTogetherActivity>?
    var messenger: GroupSessionMessenger?

    private var tasks = Set<Task<Void, Never>>()

    func startObserving() {
        let task = Task {
            // sessions() is an AsyncSequence that yields new sessions
            for await session in WatchTogetherActivity.sessions() {
                self.configureSession(session)
            }
        }
        tasks.insert(task)
    }

    private func configureSession(_ session: GroupSession<WatchTogetherActivity>) {
        self.session = session
        self.messenger = GroupSessionMessenger(session: session)

        // Observe session state changes
        let stateTask = Task {
            for await state in session.$state.values {
                switch state {
                case .waiting:
                    print("Waiting for participants to join")
                case .joined:
                    print("Successfully joined the session")
                case .invalidated(let reason):
                    print("Session invalidated: \(reason)")
                    self.session = nil
                    self.messenger = nil
                @unknown default:
                    break
                }
            }
        }
        tasks.insert(stateTask)

        // Observe active participants
        let participantTask = Task {
            for await participants in session.$activeParticipants.values {
                print("Active participants: \(participants.count)")
                for participant in participants {
                    print("  - \(participant.id)")
                }
            }
        }
        tasks.insert(participantTask)

        // Join the session
        session.join()
    }
}
```

### Session State Enum

```swift
public enum GroupSession<Activity>.State {
    case waiting    // Session created but not yet joined
    case joined     // Successfully joined and active
    case invalidated(reason: GroupSession<Activity>.State.InvalidationReason)
}

public enum InvalidationReason {
    case sessionEnded           // Another participant called end()
    case removedByCoordinator   // System removed the participant
    case unknown
}
```

### Session Control Methods

```swift
// Join the session
session.join()

// Leave but keep session alive for others
session.leave()

// End session for all participants
session.end()
```

### Session Properties

| Property | Type | Description |
|----------|------|-------------|
| `$state` | `Published<State>` | Current session state |
| `$activeParticipants` | `Published<Set<Participant>>` | Currently active participants |
| `activity` | `Activity` | The associated GroupActivity |
| `localParticipant` | `Participant` | The local user's participant |

### Participant

```swift
public struct Participant: Identifiable, Hashable, Sendable {
    public let id: UUID
}
```

---

## 3. GroupSessionMessenger

### Creating a Messenger

```swift
// Reliable delivery (default) - guaranteed, ordered
let reliableMessenger = GroupSessionMessenger(session: session)

// Unreliable delivery - lower latency, no guarantees
let unreliableMessenger = GroupSessionMessenger(session: session, deliveryMode: .unreliable)
```

### Delivery Modes

| Mode | Guarantee | Order | Use Case |
|------|-----------|-------|----------|
| `.reliable` | Guaranteed delivery | Ordered | State sync, commands, game moves |
| `.unreliable` | Best-effort | Unordered | Cursor positions, real-time transforms |

### Sending Messages

```swift
// Define a message type (must be Codable)
struct SyncMessage: Codable {
    let timestamp: TimeInterval
    let action: String
    let value: Double
}

struct CursorPosition: Codable {
    let x: Float
    let y: Float
    let z: Float
}

// Send to ALL participants
try await messenger.send(SyncMessage(
    timestamp: Date().timeIntervalSince1970,
    action: "seek",
    value: 42.0
))

// Send to SPECIFIC participants
let targetParticipants = session.activeParticipants.filter { $0.id != session.localParticipant.id }
try await messenger.send(
    SyncMessage(timestamp: Date().timeIntervalSince1970, action: "ping", value: 0),
    to: .only(targetParticipants)
)
```

### Receiving Messages

```swift
let receiveTask = Task {
    for await (message, context) in messenger.messages(of: SyncMessage.self) {
        // context.source is the Participant who sent the message
        print("Received from \(context.source.id): \(message.action)")

        await handleSync(message, from: context.source)
    }
}

// Receive multiple message types
let cursorTask = Task {
    for await (position, context) in unreliableMessenger.messages(of: CursorPosition.self) {
        await updateRemoteCursor(position, participant: context.source)
    }
}
```

### MessageContext

```swift
public struct GroupSessionMessenger.MessageContext {
    public let source: Participant   // Who sent the message
}
```

### Best Practices

```swift
// Pattern: Late-joiner catch-up
func configureSession(_ session: GroupSession<MyActivity>) {
    let messenger = GroupSessionMessenger(session: session)

    // Listen for state requests from new joiners
    Task {
        for await (_, context) in messenger.messages(of: StateRequest.self) {
            // Send current state only to the requester
            try await messenger.send(currentState, to: .only([context.source]))
        }
    }

    // When joining, request current state
    Task {
        for await state in session.$state.values {
            if state == .joined {
                try await messenger.send(StateRequest())
                break
            }
        }
    }
}

struct StateRequest: Codable {}
```

### 3.4 Game Messaging Pattern (Happy Beam)

Use dual messengers: reliable for game state, unreliable for real-time position:

```swift
// Reliable: score updates (guaranteed delivery, ordered)
let reliableMessenger = GroupSessionMessenger(session: session, deliveryMode: .reliable)

// Unreliable: beam/hand position (low-latency, best-effort)
let unreliableMessenger = GroupSessionMessenger(session: session, deliveryMode: .unreliable)

// Send position to all other participants
let others = session.activeParticipants.subtracting([session.localParticipant])
unreliableMessenger.send(BeamMessage(pose: pose), to: .only(others)) { error in
    if let error { print("Send error:", error) }
}

// Receive score updates
for await (message, sender) in reliableMessenger.messages(of: ScoreMessage.self) {
    gameModel.players.first { $0.id == sender.source.id }?.score += 1
}
```

| Delivery Mode | Use Case | Guarantees |
|---|---|---|
| `.reliable` | Scores, game events, state sync | Ordered, guaranteed |
| `.unreliable` | Position, rotation, beam tracking | Low-latency, may drop |

---

## 4. GroupStateObserver

Check if the device is eligible for group sessions (in a FaceTime call, etc.).

```swift
import GroupActivities

@Observable
class EligibilityChecker {
    var isEligible = false
    private var observer: GroupStateObserver?

    func startObserving() {
        let observer = GroupStateObserver()
        self.observer = observer

        Task {
            for await isEligible in observer.$isEligibleForGroupSession.values {
                await MainActor.run {
                    self.isEligible = isEligible
                }
            }
        }
    }
}

// Usage in SwiftUI
struct ContentView: View {
    @State private var checker = EligibilityChecker()

    var body: some View {
        VStack {
            if checker.isEligible {
                Button("Start SharePlay") {
                    // activate activity
                }
            } else {
                Text("Join a FaceTime call to use SharePlay")
            }
        }
        .onAppear { checker.startObserving() }
    }
}
```

---

## 5. GroupSessionJournal

Persistent shared state that survives participant disconnections and app restarts.

```swift
import GroupActivities

// Attachment must conform to Codable
struct SharedDrawing: Codable, Identifiable {
    let id: UUID
    let points: [CGPoint]
    let color: String
    let creatorID: UUID
}

@Observable
class JournalManager {
    var journal: GroupSessionJournal<SharedDrawing>?
    var drawings: [SharedDrawing] = []

    func configureJournal(for session: GroupSession<DrawingActivity>) {
        Task {
            do {
                let journal = try await GroupSessionJournal<SharedDrawing>(session: session)
                self.journal = journal

                // Observe all attachments
                for await attachments in journal.attachments {
                    self.drawings = attachments.map(\.value)
                }
            } catch {
                print("Journal error: \(error)")
            }
        }
    }

    func addDrawing(_ drawing: SharedDrawing) async throws {
        try await journal?.add(drawing)
    }

    func removeDrawing(_ drawing: SharedDrawing) async throws {
        try await journal?.remove(drawing)
    }
}
```

### Journal Properties and Methods

| Method/Property | Description |
|-----------------|-------------|
| `add(_:)` | Add a new attachment |
| `remove(_:)` | Remove an attachment |
| `attachments` | AsyncSequence of all current attachments |
| `attachment(for:)` | Get a specific attachment by ID |

---

## 6. SystemCoordinator (visionOS)

The `SystemCoordinator` manages visionOS-specific SharePlay configuration including immersive spaces and spatial templates.

### Getting the Coordinator

```swift
import GroupActivities

func configureSystemCoordinator(for session: GroupSession<MyActivity>) async {
    guard let systemCoordinator = await session.systemCoordinator else {
        print("System coordinator not available")
        return
    }

    // Configure immersive space support
    var configuration = SystemCoordinator.Configuration()
    configuration.supportsGroupImmersiveSpace = true
    configuration.spatialTemplatePreference = .sideBySide
    systemCoordinator.configuration = configuration

    // Observe local participant spatial state
    Task {
        for await localParticipantState in systemCoordinator.localParticipantStates {
            if localParticipantState.isSpatial {
                print("User is wearing Apple Vision Pro and spatial personas are active")
                // Enable spatial features
            } else {
                print("User is not in spatial mode (iPhone/iPad/Mac or personas off)")
            }
        }
    }
}
```

### SystemCoordinator.Configuration

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `supportsGroupImmersiveSpace` | `Bool` | `false` | Allow immersive space during SharePlay |
| `spatialTemplatePreference` | `SpatialTemplatePreference` | `.none` | Preferred spatial arrangement |

### LocalParticipantState

| Property | Type | Description |
|----------|------|-------------|
| `isSpatial` | `Bool` | Whether the participant is in spatial mode (Vision Pro with personas) |

### SpatialTemplatePreference Built-in Options

```swift
// No template - personas appear wherever they are
configuration.spatialTemplatePreference = .none

// Side by side - participants face the same direction
configuration.spatialTemplatePreference = .sideBySide

// Conversational - participants face each other (small group)
configuration.spatialTemplatePreference = .conversational

// Surround - participants arranged in a circle around content
configuration.spatialTemplatePreference = .surround

// Custom template (visionOS 2+)
configuration.spatialTemplatePreference = .custom(ChessTemplate())
```

---

## 7. Spatial Persona Templates

### Built-in Templates

#### .none
No spatial arrangement. Personas appear at their physical positions.

#### .sideBySide
```swift
// Participants arranged side by side, all facing the same direction
// Good for: watching content together, presentations
configuration.spatialTemplatePreference = .sideBySide
```

#### .conversational
```swift
// Participants face each other in a small group arrangement
// Good for: discussions, board games with 2-3 people
configuration.spatialTemplatePreference = .conversational
```

#### .surround
```swift
// Participants arranged in a circle around a central content area
// Good for: collaborative work, round-table discussions
configuration.spatialTemplatePreference = .surround
```

### Content Extent

```swift
// Specify the size of the shared content area (meters)
// The system arranges personas around this extent
let extent = SpatialTemplatePreference.ContentExtent(
    width: 1.5,   // meters wide
    height: 1.0,  // meters tall
    depth: 0.5    // meters deep
)

configuration.spatialTemplatePreference = .sideBySide(contentExtent: extent)
configuration.spatialTemplatePreference = .conversational(contentExtent: extent)
configuration.spatialTemplatePreference = .surround(contentExtent: extent)
```

### Complete Chess Template Example (Custom)

```swift
import GroupActivities

struct ChessTemplate: SpatialTemplate {
    // Define roles
    let white = SpatialTemplateRole("white")
    let black = SpatialTemplateRole("black")
    let spectator = SpatialTemplateRole("spectator")

    // Define spatial elements (seats)
    var elements: [any SpatialTemplateElement] {
        // White player sits at one side of the board
        SpatialTemplateSeat(
            position: .app.offsetBy(x: 0, z: 0.8),
            direction: .app,          // faces toward the app/board
            role: white
        )

        // Black player sits on the opposite side
        SpatialTemplateSeat(
            position: .app.offsetBy(x: 0, z: -0.8),
            direction: .app,
            role: black
        )

        // Spectators sit to the sides
        SpatialTemplateSeat(
            position: .app.offsetBy(x: -1.2, z: 0),
            direction: .app,
            role: spectator
        )
        SpatialTemplateSeat(
            position: .app.offsetBy(x: 1.2, z: 0),
            direction: .app,
            role: spectator
        )
        SpatialTemplateSeat(
            position: .app.offsetBy(x: -1.2, z: 0.6),
            direction: .app,
            role: spectator
        )
    }
}
```

Usage:
```swift
var configuration = SystemCoordinator.Configuration()
configuration.supportsGroupImmersiveSpace = true
configuration.spatialTemplatePreference = .custom(ChessTemplate())
systemCoordinator.configuration = configuration
```

---

## 8. Custom Spatial Templates (visionOS 2+)

### SpatialTemplate Protocol

```swift
public protocol SpatialTemplate {
    var elements: [any SpatialTemplateElement] { get }
}
```

### SpatialTemplateRole

```swift
// Roles categorize seats for assignment
let host = SpatialTemplateRole("host")
let player = SpatialTemplateRole("player")
let observer = SpatialTemplateRole("observer")
```

### SpatialTemplateSeat

```swift
// A seat defines where a participant's persona appears

SpatialTemplateSeat(
    position: .app.offsetBy(x: 0, z: 1.0),  // Position relative to app
    direction: .app,                          // Which way the persona faces
    role: player                              // Role assignment
)
```

### Position Reference Points

```swift
// .app - relative to the shared app window/volume
SpatialTemplateSeat(position: .app.offsetBy(x: 0, z: 0.8), direction: .app, role: myRole)

// Offset values are in meters
// x: left(-) / right(+) from center
// z: toward app(-) / away from app(+)
// y: down(-) / up(+) from center (rarely used)
```

### Direction Options

```swift
// .app - face toward the app/content
direction: .app

// Custom direction using angle (not commonly needed)
```

### Multi-Role Template Example

```swift
struct PresentationTemplate: SpatialTemplate {
    let presenter = SpatialTemplateRole("presenter")
    let audience = SpatialTemplateRole("audience")

    var elements: [any SpatialTemplateElement] {
        // Presenter stands at the front
        SpatialTemplateSeat(
            position: .app.offsetBy(x: 0, z: -1.0),
            direction: .app,
            role: presenter
        )

        // Audience arranged in an arc
        SpatialTemplateSeat(
            position: .app.offsetBy(x: -1.0, z: 1.0),
            direction: .app,
            role: audience
        )
        SpatialTemplateSeat(
            position: .app.offsetBy(x: -0.5, z: 1.2),
            direction: .app,
            role: audience
        )
        SpatialTemplateSeat(
            position: .app.offsetBy(x: 0.5, z: 1.2),
            direction: .app,
            role: audience
        )
        SpatialTemplateSeat(
            position: .app.offsetBy(x: 1.0, z: 1.0),
            direction: .app,
            role: audience
        )
    }
}
```

---

## 9. Spatial Personas

### Overview

- Spatial Personas are volumetric representations of FaceTime participants in visionOS
- Up to **5 participants** can share a spatial experience simultaneously
- Personas appear as photorealistic representations (visionOS 26 introduces photorealistic rendering)
- Hands are rendered for spatial interaction
- Personas are managed by the system; apps configure templates but do not control rendering

### Checking Spatial State

```swift
func observeSpatialState(systemCoordinator: SystemCoordinator) {
    Task {
        for await state in systemCoordinator.localParticipantStates {
            if state.isSpatial {
                // Participant is on Vision Pro with spatial personas active
                // - Personas are visible
                // - Hand tracking is shared
                // - Spatial audio is active
                enableSpatialFeatures()
            } else {
                // Participant is on another device or personas are off
                disableSpatialFeatures()
            }
        }
    }
}
```

### Spatial Persona Capabilities

| Feature | Description | Availability |
|---------|-------------|--------------|
| Persona rendering | Volumetric representation of participants | visionOS 1.0+ |
| Hand rendering | Shared hand tracking between participants | visionOS 1.0+ |
| Spatial audio | Directional audio from persona positions | visionOS 1.0+ |
| Photorealistic personas | High-fidelity persona rendering | visionOS 26+ |
| Up to 5 participants | Maximum simultaneous spatial participants | visionOS 1.0+ |

### Participant Limit Handling

```swift
// The system handles the 5-participant limit automatically.
// Additional participants beyond 5 join the FaceTime call
// but do not appear as spatial personas.
// Use $activeParticipants to track who is present.

Task {
    for await participants in session.$activeParticipants.values {
        let count = participants.count
        if count > 5 {
            // Some participants will not have spatial presence
            print("\(count) participants, but only 5 will appear spatially")
        }
        updateParticipantUI(participants)
    }
}
```

---

## 10. Nearby Sharing (visionOS 26)

visionOS 26 introduces nearby sharing, allowing SharePlay-like experiences **without requiring a FaceTime call**. Participants in the same physical space can share activities directly.

### Window Sharing

```swift
import GroupActivities

// Share a specific window with nearby participants
struct NearbyCollaborationActivity: GroupActivity {
    static let activityIdentifier = "com.example.nearby-collab"

    var metadata: GroupActivityMetadata {
        var meta = GroupActivityMetadata()
        meta.title = "Collaborate Nearby"
        meta.type = .generic
        return meta
    }
}
```

### Programmatic Activation for Nearby Sharing

```swift
// Activate for nearby sharing without FaceTime
func startNearbySharing() async {
    let activity = NearbyCollaborationActivity()
    do {
        _ = try await activity.activate()
    } catch {
        print("Nearby sharing activation failed: \(error)")
    }
}
```

### Detecting Nearby Participants

```swift
// The system handles discovery of nearby Apple Vision Pro users
// Sessions arrive through the same sessions() AsyncSequence
func observeNearbySessions() {
    Task {
        for await session in NearbyCollaborationActivity.sessions() {
            // This fires for both FaceTime-based and nearby sessions
            configureSession(session)
        }
    }
}
```

### Key Differences from FaceTime SharePlay

| Aspect | FaceTime SharePlay | Nearby Sharing (visionOS 26) |
|--------|-------------------|------------------------------|
| Requires FaceTime | Yes | No |
| Discovery | FaceTime call participants | Nearby Vision Pro users |
| Distance | Any (over network) | Physical proximity |
| Spatial personas | Yes | Yes |
| Session API | `GroupSession` | `GroupSession` (same API) |
| Activation | In FaceTime call | Programmatic or UI-initiated |

---

## 11. Shared Coordinate Spaces

### SharedCoordinateSpaceProvider (Enterprise API)

For enterprise apps that need a unified coordinate space across multiple Vision Pro devices.

```swift
import GroupActivities
import RealityKit

// Enterprise API: Requires entitlement
// com.apple.developer.group-session.shared-coordinate-space

@Observable
class SharedSpaceManager {
    var sharedOrigin: AnchorEntity?

    func setupSharedSpace(session: GroupSession<MyActivity>) async {
        // Request shared coordinate space provider
        guard let provider = await session.sharedCoordinateSpaceProvider else {
            print("Shared coordinate space not available")
            return
        }

        // Observe shared anchors
        Task {
            for await anchor in provider.anchors {
                // Place content at shared anchor positions
                let entity = ModelEntity(mesh: .generateSphere(radius: 0.1))
                entity.transform = Transform(matrix: anchor.transform)
                // Add to scene
            }
        }
    }
}
```

### Shared World Anchors (visionOS 26)

visionOS 26 extends world anchors to be sharable across participants in a SharePlay session.

```swift
import RealityKit
import GroupActivities
import ARKit

// Share a world anchor with all participants
func shareWorldAnchor(session: GroupSession<MyActivity>) async throws {
    let worldTrackingProvider = WorldTrackingProvider()
    let arkitSession = ARKitSession()
    try await arkitSession.run([worldTrackingProvider])

    // Create and add a world anchor
    let anchor = WorldAnchor(originFromAnchorTransform: matrix_identity_float4x4)
    try await worldTrackingProvider.addAnchor(anchor)

    // Share the anchor ID with other participants via messenger
    let messenger = GroupSessionMessenger(session: session)
    try await messenger.send(SharedAnchorMessage(anchorID: anchor.id))
}

struct SharedAnchorMessage: Codable {
    let anchorID: UUID
}

// On receiving side: resolve the shared anchor
func resolveSharedAnchor(anchorID: UUID) async throws {
    let worldTrackingProvider = WorldTrackingProvider()
    let arkitSession = ARKitSession()
    try await arkitSession.run([worldTrackingProvider])

    // Query for the anchor by ID
    for await update in worldTrackingProvider.anchorUpdates {
        if update.anchor.id == anchorID {
            let transform = update.anchor.originFromAnchorTransform
            // Place shared content at this transform
            break
        }
    }
}
```

---

## 12. Activity Sharing UI

### ShareLink for GroupActivities

```swift
import SwiftUI
import GroupActivities

struct ActivityShareView: View {
    var body: some View {
        VStack {
            // ShareLink specifically for GroupActivity
            ShareLink(
                item: WatchTogetherActivity(),
                preview: SharePreview(
                    "Watch Together",
                    image: Image("preview")
                )
            )

            // Custom styled button
            ShareLink(item: WatchTogetherActivity()) {
                Label("Share Activity", systemImage: "shareplay")
                    .padding()
                    .background(.blue)
                    .foregroundColor(.white)
                    .cornerRadius(10)
            }
        }
    }
}
```

### GroupActivitySharingController (UIKit)

```swift
import GroupActivities
import UIKit

class ShareViewController: UIViewController {
    func presentShareSheet() async {
        let activity = WatchTogetherActivity()

        do {
            let controller = try await GroupActivitySharingController(activity)
            self.present(controller, animated: true)
        } catch {
            print("Failed to create sharing controller: \(error)")
        }
    }
}
```

### Conditional SharePlay Button

```swift
struct ConditionalShareButton: View {
    @State private var observer = GroupStateObserver()

    var body: some View {
        if observer.isEligibleForGroupSession {
            Button("Start SharePlay") {
                Task {
                    let activity = WatchTogetherActivity()
                    _ = try? await activity.activate()
                }
            }
        } else {
            ShareLink(
                item: WatchTogetherActivity(),
                preview: SharePreview("Watch Together")
            ) {
                Label("SharePlay", systemImage: "shareplay")
            }
        }
    }
}
```

---

## 13. Immersive Space SharePlay Configuration

### Complete Setup Example

```swift
import SwiftUI
import RealityKit
import GroupActivities

// 1. Define the Activity
struct ImmersiveShareActivity: GroupActivity {
    static let activityIdentifier = "com.example.immersive-share"

    var metadata: GroupActivityMetadata {
        var meta = GroupActivityMetadata()
        meta.title = "Immersive Experience"
        meta.type = .generic
        return meta
    }
}

// 2. SharePlay Manager
@Observable
class ImmersiveSharePlayManager {
    var session: GroupSession<ImmersiveShareActivity>?
    var messenger: GroupSessionMessenger?
    var systemCoordinator: SystemCoordinator?
    var isSpatial = false

    private var tasks: [Task<Void, Never>] = []

    func start() {
        let task = Task {
            for await session in ImmersiveShareActivity.sessions() {
                await configureSession(session)
            }
        }
        tasks.append(task)
    }

    private func configureSession(_ session: GroupSession<ImmersiveShareActivity>) async {
        self.session = session
        self.messenger = GroupSessionMessenger(session: session)

        // Configure system coordinator for immersive space
        if let coordinator = await session.systemCoordinator {
            self.systemCoordinator = coordinator

            var config = SystemCoordinator.Configuration()
            config.supportsGroupImmersiveSpace = true
            config.spatialTemplatePreference = .surround
            coordinator.configuration = config

            // Observe spatial state
            let spatialTask = Task {
                for await state in coordinator.localParticipantStates {
                    await MainActor.run {
                        self.isSpatial = state.isSpatial
                    }
                }
            }
            tasks.append(spatialTask)
        }

        // Observe state
        let stateTask = Task {
            for await state in session.$state.values {
                if case .invalidated = state {
                    await MainActor.run {
                        self.session = nil
                        self.messenger = nil
                    }
                }
            }
        }
        tasks.append(stateTask)

        session.join()
    }

    func end() {
        session?.end()
        tasks.forEach { $0.cancel() }
        tasks.removeAll()
    }
}

// 3. App Entry Point
@main
struct ImmersiveShareApp: App {
    @State private var manager = ImmersiveSharePlayManager()
    @State private var immersiveSpaceIsShown = false

    @Environment(\.openImmersiveSpace) private var openImmersiveSpace
    @Environment(\.dismissImmersiveSpace) private var dismissImmersiveSpace

    var body: some Scene {
        WindowGroup {
            ContentView(manager: manager)
                .onAppear {
                    manager.start()
                }
                .onChange(of: manager.isSpatial) { _, isSpatial in
                    Task {
                        if isSpatial && !immersiveSpaceIsShown {
                            let result = await openImmersiveSpace(id: "shared-immersive")
                            immersiveSpaceIsShown = (result == .opened)
                        } else if !isSpatial && immersiveSpaceIsShown {
                            await dismissImmersiveSpace()
                            immersiveSpaceIsShown = false
                        }
                    }
                }
        }

        ImmersiveSpace(id: "shared-immersive") {
            SharedImmersiveView(manager: manager)
        }
        .immersionStyle(selection: .constant(.mixed), in: .mixed)
    }
}

// 4. Content View
struct ContentView: View {
    let manager: ImmersiveSharePlayManager
    @State private var observer = GroupStateObserver()

    var body: some View {
        VStack(spacing: 20) {
            Text("Immersive SharePlay")
                .font(.title)

            if let session = manager.session {
                Text("In session with \(session.activeParticipants.count) participants")
                Button("Leave") {
                    manager.end()
                }
            } else if observer.isEligibleForGroupSession {
                Button("Start SharePlay") {
                    Task {
                        _ = try? await ImmersiveShareActivity().activate()
                    }
                }
            } else {
                ShareLink(
                    item: ImmersiveShareActivity(),
                    preview: SharePreview("Immersive Experience")
                )
            }
        }
        .padding()
    }
}
```

---

## 14. Complete Integration Example

This example brings together all components into a collaborative spatial drawing app.

```swift
import SwiftUI
import RealityKit
import GroupActivities

// MARK: - Activity Definition

struct SpatialDrawActivity: GroupActivity {
    static let activityIdentifier = "com.example.spatial-draw"

    var metadata: GroupActivityMetadata {
        var meta = GroupActivityMetadata()
        meta.title = "Spatial Draw"
        meta.subtitle = "Draw together in space"
        meta.type = .generic
        return meta
    }
}

// MARK: - Spatial Template

struct DrawingTemplate: SpatialTemplate {
    let artist = SpatialTemplateRole("artist")

    var elements: [any SpatialTemplateElement] {
        // Four artists around a central canvas
        SpatialTemplateSeat(
            position: .app.offsetBy(x: 0, z: 1.0),
            direction: .app,
            role: artist
        )
        SpatialTemplateSeat(
            position: .app.offsetBy(x: 1.0, z: 0),
            direction: .app,
            role: artist
        )
        SpatialTemplateSeat(
            position: .app.offsetBy(x: 0, z: -1.0),
            direction: .app,
            role: artist
        )
        SpatialTemplateSeat(
            position: .app.offsetBy(x: -1.0, z: 0),
            direction: .app,
            role: artist
        )
    }
}

// MARK: - Message Types

struct StrokeMessage: Codable {
    let id: UUID
    let points: [SIMD3<Float>]
    let color: CodableColor
    let width: Float
}

struct ClearCanvasMessage: Codable {
    let timestamp: TimeInterval
}

struct StateRequestMessage: Codable {}

struct FullStateMessage: Codable {
    let strokes: [StrokeMessage]
}

struct CodableColor: Codable {
    let r: Float, g: Float, b: Float, a: Float
}

// MARK: - SharePlay Manager

@Observable
@MainActor
class SpatialDrawManager {
    var session: GroupSession<SpatialDrawActivity>?
    var messenger: GroupSessionMessenger?
    var unreliableMessenger: GroupSessionMessenger?
    var systemCoordinator: SystemCoordinator?

    var strokes: [StrokeMessage] = []
    var activeParticipants: Set<Participant> = []
    var isSpatial = false
    var isInSession = false

    private var tasks: [Task<Void, Never>] = []

    // Start observing for sessions
    func startObserving() {
        let task = Task {
            for await session in SpatialDrawActivity.sessions() {
                await self.configureSession(session)
            }
        }
        tasks.append(task)
    }

    // Configure a new session
    private func configureSession(_ session: GroupSession<SpatialDrawActivity>) async {
        // Clean up previous session
        cleanUp()

        self.session = session
        self.messenger = GroupSessionMessenger(session: session)
        self.unreliableMessenger = GroupSessionMessenger(session: session, deliveryMode: .unreliable)

        // Configure system coordinator (visionOS)
        if let coordinator = await session.systemCoordinator {
            self.systemCoordinator = coordinator

            var config = SystemCoordinator.Configuration()
            config.supportsGroupImmersiveSpace = true
            config.spatialTemplatePreference = .custom(DrawingTemplate())
            coordinator.configuration = config

            let spatialTask = Task { [weak self] in
                for await state in coordinator.localParticipantStates {
                    await MainActor.run {
                        self?.isSpatial = state.isSpatial
                    }
                }
            }
            tasks.append(spatialTask)
        }

        // Observe session state
        let stateTask = Task { [weak self] in
            for await state in session.$state.values {
                await MainActor.run {
                    switch state {
                    case .joined:
                        self?.isInSession = true
                        // Request state from existing participants
                        Task {
                            try? await self?.messenger?.send(StateRequestMessage())
                        }
                    case .invalidated:
                        self?.isInSession = false
                        self?.cleanUp()
                    default:
                        break
                    }
                }
            }
        }
        tasks.append(stateTask)

        // Observe participants
        let participantTask = Task { [weak self] in
            for await participants in session.$activeParticipants.values {
                await MainActor.run {
                    self?.activeParticipants = participants
                }
            }
        }
        tasks.append(participantTask)

        // Receive strokes
        let strokeTask = Task { [weak self] in
            guard let messenger = self?.messenger else { return }
            for await (stroke, _) in messenger.messages(of: StrokeMessage.self) {
                await MainActor.run {
                    self?.strokes.append(stroke)
                }
            }
        }
        tasks.append(strokeTask)

        // Receive clear commands
        let clearTask = Task { [weak self] in
            guard let messenger = self?.messenger else { return }
            for await (_, _) in messenger.messages(of: ClearCanvasMessage.self) {
                await MainActor.run {
                    self?.strokes.removeAll()
                }
            }
        }
        tasks.append(clearTask)

        // Receive state requests (late joiner support)
        let stateRequestTask = Task { [weak self] in
            guard let messenger = self?.messenger else { return }
            for await (_, context) in messenger.messages(of: StateRequestMessage.self) {
                guard let self = self else { return }
                let fullState = FullStateMessage(strokes: self.strokes)
                try? await messenger.send(fullState, to: .only([context.source]))
            }
        }
        tasks.append(stateRequestTask)

        // Receive full state (late joiner response)
        let fullStateTask = Task { [weak self] in
            guard let messenger = self?.messenger else { return }
            for await (state, _) in messenger.messages(of: FullStateMessage.self) {
                await MainActor.run {
                    if self?.strokes.isEmpty == true {
                        self?.strokes = state.strokes
                    }
                }
            }
        }
        tasks.append(fullStateTask)

        // Join the session
        session.join()
    }

    // Send a stroke to all participants
    func sendStroke(_ stroke: StrokeMessage) async {
        strokes.append(stroke)
        try? await messenger?.send(stroke)
    }

    // Clear canvas for everyone
    func clearCanvas() async {
        strokes.removeAll()
        try? await messenger?.send(ClearCanvasMessage(timestamp: Date().timeIntervalSince1970))
    }

    // Leave the session
    func leave() {
        session?.leave()
        cleanUp()
    }

    // End the session for everyone
    func endSession() {
        session?.end()
        cleanUp()
    }

    private func cleanUp() {
        tasks.forEach { $0.cancel() }
        tasks.removeAll()
        session = nil
        messenger = nil
        unreliableMessenger = nil
        isInSession = false
    }
}

// MARK: - SwiftUI Views

struct SpatialDrawView: View {
    @State private var manager = SpatialDrawManager()
    @State private var observer = GroupStateObserver()

    var body: some View {
        VStack(spacing: 16) {
            // Header
            HStack {
                Text("Spatial Draw")
                    .font(.largeTitle)
                Spacer()
                if manager.isInSession {
                    Text("\(manager.activeParticipants.count) participants")
                        .foregroundStyle(.secondary)
                }
            }

            // Canvas area
            if manager.isInSession {
                DrawingCanvasView(manager: manager)
                    .frame(maxWidth: .infinity, maxHeight: .infinity)

                // Controls
                HStack {
                    Button("Clear All") {
                        Task { await manager.clearCanvas() }
                    }
                    Spacer()
                    Button("Leave") {
                        manager.leave()
                    }
                    .tint(.red)
                }
            } else {
                // Not in session
                VStack(spacing: 12) {
                    if observer.isEligibleForGroupSession {
                        Button {
                            Task {
                                _ = try? await SpatialDrawActivity().activate()
                            }
                        } label: {
                            Label("Start SharePlay", systemImage: "shareplay")
                                .font(.title2)
                        }
                        .buttonStyle(.borderedProminent)
                    } else {
                        ShareLink(
                            item: SpatialDrawActivity(),
                            preview: SharePreview("Spatial Draw")
                        ) {
                            Label("Invite to Draw", systemImage: "shareplay")
                                .font(.title2)
                        }
                        .buttonStyle(.borderedProminent)

                        Text("Start a FaceTime call to use SharePlay")
                            .foregroundStyle(.secondary)
                    }
                }
                .frame(maxWidth: .infinity, maxHeight: .infinity)
            }
        }
        .padding()
        .onAppear {
            manager.startObserving()
        }
    }
}

struct DrawingCanvasView: View {
    let manager: SpatialDrawManager

    var body: some View {
        // Placeholder for actual drawing canvas
        ZStack {
            RoundedRectangle(cornerRadius: 12)
                .fill(.ultraThinMaterial)

            ForEach(manager.strokes, id: \.id) { stroke in
                // Render strokes here
                Text("Stroke \(stroke.id.uuidString.prefix(8))")
                    .font(.caption2)
            }
        }
    }
}

// MARK: - RealityKit Immersive View

struct SharedImmersiveView: View {
    let manager: SpatialDrawManager

    var body: some View {
        RealityView { content in
            // Set up the 3D drawing canvas
            let anchor = AnchorEntity(.head)
            anchor.position = [0, 0, -1.5] // 1.5m in front

            // Add a shared canvas plane
            let canvasMesh = MeshResource.generatePlane(width: 1.0, height: 1.0)
            let canvasMaterial = SimpleMaterial(color: .white.withAlphaComponent(0.1), isMetallic: false)
            let canvas = ModelEntity(mesh: canvasMesh, materials: [canvasMaterial])
            anchor.addChild(canvas)

            content.add(anchor)
        } update: { content in
            // Update stroke entities based on manager.strokes
        }
    }
}
```

---

## Quick Reference: Common Patterns

### Minimal SharePlay Setup

```swift
// 1. Define activity
struct MyActivity: GroupActivity {
    static let activityIdentifier = "com.example.myactivity"
    var metadata: GroupActivityMetadata {
        var m = GroupActivityMetadata()
        m.title = "My Activity"
        m.type = .generic
        return m
    }
}

// 2. Observe and join
Task {
    for await session in MyActivity.sessions() {
        session.join()
        let messenger = GroupSessionMessenger(session: session)
        // Send/receive messages
    }
}

// 3. Activate
_ = try await MyActivity().activate()
```

### Required Info.plist Entry

```xml
<key>NSSupportsGroupActivities</key>
<true/>
```

### Required Entitlements (visionOS Spatial)

```xml
<!-- For shared coordinate spaces (enterprise) -->
<key>com.apple.developer.group-session.shared-coordinate-space</key>
<true/>

<!-- Standard SharePlay - no special entitlement needed beyond Info.plist -->
```

### Import Summary

```swift
import GroupActivities    // Core SharePlay framework
import RealityKit         // 3D content and immersive spaces
import SwiftUI            // UI integration
import ARKit              // World anchors (visionOS 26+)
```

---

## 15. Nearby Sharing Patterns (WWDC25-318)

Source: [Share visionOS experiences with nearby people](https://developer.apple.com/videos/play/wwdc2025/318/)

### 15.1 Expose Activity with ShareLink

Every window gets a share button in the window bar in visionOS 26. Use `ShareLink` with `.hidden()` to enable sharing without visible UI.

```swift
import SwiftUI
import GroupActivities

struct BoardGameActivity: GroupActivity, Transferable {
    var metadata: GroupActivityMetadata = {
        var metadata = GroupActivityMetadata()
        metadata.title = "Play Together"
        return metadata
    }()
}

struct BoardGameApp: App {
    var body: some Scene {
        WindowGroup {
            BoardGameView()
            ShareLink(item: BoardGameActivity(), preview: SharePreview("Play Together"))
                .hidden()
        }
        .windowStyle(.volumetric)
    }
}
```

### 15.2 Configure Immersive Space Sharing

```swift
func observeSessions() async {
    for await session in BoardGameActivity.sessions() {
        guard let systemCoordinator = await session.systemCoordinator else { continue }
        systemCoordinator.configuration.supportsGroupImmersiveSpace = true
        session.join()
    }
}
```

### 15.3 Detect Nearby Participants

`isNearbyWithLocalParticipant` (new in visionOS 26) detects co-located Vision Pro users.

```swift
func observeParticipants(session: GroupSession<BoardGameActivity>) async {
    for await activeParticipants in session.$activeParticipants.values {
        let nearbyParticipants = activeParticipants.filter {
            $0.isNearbyWithLocalParticipant && $0 != session.localParticipant
        }
    }
}
```

### 15.4 Observe Local Participant Pose

`ParticipantState.pose` (new in visionOS 26) provides spatial location relative to the ImmersiveSpace scene. Updates after key events (sharing starts, digital crown recenter), not real-time.

```swift
func observeLocalParticipantState(session: GroupSession<BoardGameActivity>) async {
    guard let systemCoordinator = await session.systemCoordinator else { return }
    for await localParticipantState in systemCoordinator.localParticipantStates {
        let localParticipantPose = localParticipantState.pose
        // Place presented content relative to the local participant pose
    }
}
```

**Pose vs SeatPose:**

| Property | Description | Use Case |
|---|---|---|
| `pose` (new) | Actual location, updates on key events | Dynamic positioning based on where user sits |
| `seatPose` | Fixed position relative to app | Predefined seating arrangements |

### 15.5 Associate Window with GroupActivity

`.groupActivityAssociation(_:)` (new in visionOS 26) designates which window is the primary shared window.

```swift
struct BoardGameApp: App {
    var body: some Scene {
        WindowGroup {
            BoardGameView()
            ShareLink(item: BoardGameActivity(), preview: SharePreview("Play Together"))
                .hidden()
        }
        .windowStyle(.volumetric)

        WindowGroup(id: "InstructionalVideo") {
            InstructionalVideoView()
                .groupActivityAssociation(.primary("InstructionalVideo"))
        }
    }
}
```

### 15.6 Shared World Anchors (ARKit + SharePlay)

Only created during active SharePlay. Not persisted after sharing ends. Automatically shared only with nearby (not remote) participants. Same identifier across all devices.

#### Check Sharing Availability

```swift
func observeSharingAvailability(provider: WorldTrackingProvider) async {
    for await sharingAvailability in provider.worldAnchorSharingAvailability {
        if sharingAvailability == .available {
            // Store availability to check when creating a new shared world anchor
        }
    }
}
```

#### Create Shared World Anchor

```swift
import ARKit

class SharedAnchorController {
    func setUp(session: ARKitSession, provider: WorldTrackingProvider) async throws {
        try await session.run([provider])
    }

    func createAnchor(at transform: simd_float4x4, provider: WorldTrackingProvider) async throws {
        let anchor = WorldAnchor(
            originFromAnchorTransform: transform,
            sharedWithNearbyParticipants: true
        )
        try await provider.addAnchor(anchor)
    }

    func observeWorldTracking(provider: WorldTrackingProvider) async {
        for await update in provider.anchorUpdates {
            switch update.event {
            case .added, .updated, .removed:
                let anchorIdentifier = update.anchor.id
            }
        }
    }
}
```

### 15.7 AVPlaybackCoordinator for Nearby Sync

New in visionOS 26: `AVPlaybackCoordinator` precisely syncs audio and video playback for nearby participants, eliminating echo and delay.

### 15.8 Nearby Sharing Key Concepts

| Concept | Detail |
|---|---|
| **Zero-code sharing** | Every window gets a share button; default is view-only |
| **Interactive sharing** | Requires SharePlay adoption with GroupActivity |
| **Immersive space sharing** | Provide in-app share button that calls `activate()` |
| **FaceTime integration** | Nearby sharing integrates with FaceTime; remote participants appear as spatial Personas |
| **Window bar** | Turns green when shared |

---
