# visionOS Multiplayer & Content Synchronization -- Code Examples

## 1. MultipeerConnectivityService Setup

```swift
import RealityKit
import MultipeerConnectivity

// Create peer identity and session
let peerID = MCPeerID(displayName: UIDevice.current.name)
let session = MCSession(peer: peerID, securityIdentity: nil, encryptionPreference: .required)

// Assign synchronization service to the scene
arView.scene.synchronizationService = try? MultipeerConnectivityService(session: session)
```

## 2. SynchronizationComponent Setup

```swift
import RealityKit

// Every entity already has a SynchronizationComponent via HasSynchronization.
// Access it directly:
let entity = ModelEntity(mesh: .generateBox(size: 0.1))

// Check ownership
if entity.isOwner {
    // Safe to modify synced state
    entity.position = [0, 1, 0]
}

// Access the synchronization component
if let syncComponent = entity.synchronization {
    print("Entity ID: \(syncComponent.identifier)")
    print("Is owner: \(syncComponent.isOwner)")
    print("Transfer mode: \(syncComponent.ownershipTransferMode)")
}

// Set ownership transfer mode
entity.synchronization?.ownershipTransferMode = .autoAccept
```

## 3. Ownership Transfer

### Requesting Ownership

```swift
import RealityKit

// Request ownership with a timeout
entity.requestOwnership(timeout: 5.0) { result in
    switch result {
    case .granted:
        // Now safe to modify entity
        entity.position = newPosition
    case .timedOut:
        print("Ownership request timed out")
    @unknown default:
        break
    }
}
```

### Transferring Ownership via SynchronizationService

```swift
// Transfer ownership to a specific peer
if let service = arView.scene.synchronizationService as? MultipeerConnectivityService {
    let success = service.giveOwnership(of: entity, toPeer: targetPeerID)
    if success {
        print("Ownership transferred")
    }
}
```

### Listening for Ownership Events

```swift
import RealityKit
import Combine

// Subscribe to ownership changes
let ownershipChangedSub = arView.scene.subscribe(
    to: SynchronizationEvents.OwnershipChanged.self,
    on: entity
) { event in
    let changedEntity = event.entity
    if let newOwner = event.newOwner {
        print("New owner: \(newOwner)")
    } else {
        print("Ownership released")
    }
}

// Subscribe to ownership requests (for manual transfer mode)
let ownershipRequestSub = arView.scene.subscribe(
    to: SynchronizationEvents.OwnershipRequest.self,
    on: entity
) { event in
    let requestingPeer = event.requester
    let requestedEntity = event.entity

    // Accept the request
    event.accept()
}
```

### Making Local-Only Changes (Not Synchronized)

```swift
// Changes inside this closure are NOT sent to peers
entity.withUnsynchronized {
    entity.position = localOnlyPosition
    entity.scale = localOnlyScale
}
```

## 4. TransientComponent Usage

```swift
import RealityKit

// A transient component is NOT saved to file or cloned.
// If it also conforms to Codable, it IS sent over the network.

// Network-synced transient component (Codable + TransientComponent)
struct RuntimeState: Component, TransientComponent, Codable {
    var hunger: Float = 1.0
    var energy: Float = 1.0
}

// Local-only transient component (TransientComponent only, no Codable)
struct LocalDebugInfo: Component, TransientComponent {
    var debugLabel: String = ""
    var lastFrameTime: TimeInterval = 0
}

// Ensure transient components persist after cloning by initializing in init()
class FishEntity: Entity {
    required init() {
        super.init()
        components[RuntimeState.self] = RuntimeState()
    }
}

// Or use a computed property with lazy initialization
class FishEntity2: Entity {
    var runtimeState: RuntimeState {
        if let component = components[RuntimeState.self] {
            return component
        }
        let newComponent = RuntimeState()
        components[RuntimeState.self] = newComponent
        return newComponent
    }

    required init() {
        super.init()
    }
}
```

## 5. NetworkCompatibilityToken

```swift
import RealityKit

// Get local token
let localToken = NetworkCompatibilityToken.local

// Serialize token for sending via discoveryInfo
let encoder = JSONEncoder()
let tokenData = try encoder.encode(localToken)
let tokenString = String(data: tokenData, encoding: .utf8)!

// Advertiser includes token in discoveryInfo
let advertiser = MCNearbyServiceAdvertiser(
    peer: peerID,
    discoveryInfo: ["token": tokenString],
    serviceType: "my-service"
)

// Host deserializes and checks compatibility
let decoder = JSONDecoder()
let clientToken = try decoder.decode(NetworkCompatibilityToken.self, from: clientTokenData)
let result = NetworkCompatibilityToken.local.compatibilityWith(clientToken)

if result == .compatible {
    // Safe to invite client to MCSession
    browser.invitePeer(clientPeerID, to: session, withContext: nil, timeout: 10)
} else {
    // Reject incompatible client
    print("Incompatible RealityKit versions")
}
```

## 6. MultipeerConnectivityService -- Start/Stop Sync

```swift
import RealityKit

if let service = arView.scene.synchronizationService as? MultipeerConnectivityService {
    // Pause synchronization
    service.stopSync()

    // Resume synchronization
    service.startSync()

    // Configure handshake
    service.setHandshake(count: 3, timeoutMs: 5000)

    // Get entity by identifier
    if let entity = service.entity(for: someIdentifier) {
        print("Found entity: \(entity)")
    }

    // Check who owns an entity
    if let owner = service.owner(of: entity) {
        print("Owner: \(owner)")
    }
}
```

---

## 7. Network Framework Peer-to-Peer: Bonjour Discovery

### Service Constants

```swift
public static let serviceType = "_example._udp"
public static let alpn = "example"
```

### Info.plist Configuration

Add `NSBonjourServices` key with the service type array:
```xml
<key>NSBonjourServices</key>
<array>
    <string>_example._udp</string>
</array>
```

### Client -- NWBrowser (visionOS side)

```swift
// Create browser to discover services
fetchLocalIdentity(for: id)

try await NetworkBrowser(
    for: .bonjour(NetworkServiceConstants.serviceType,
        includeTxtRecord: true),
    using: .quic(alpn: [NetworkServiceConstants.alpn])
).onStateUpdate { _, state in
    self.handleBrowserStateUpdates(state)
}
.run { endpoints in
    for endpoint in endpoints {
        let textRecord = endpoint.txtRecord
        if textRecord[NetworkServiceConstants.deviceIdentifier] == id {
            return .finish(endpoint)
        } else {
            self.logger.log("Found endpoint: \(endpoint), but it did not have the correct identifier.")
        }
    }
    return .continue
}
```

## 8. Network Framework Peer-to-Peer: QUIC Transport Setup

### Server -- NWListener (iPadOS side)

```swift
fetchLocalIdentity(for: id)

try await NetworkListener(
    for: .bonjour(name: NetworkServiceConstants.listenerName,
        type: NetworkServiceConstants.serviceType,
        txtRecord: createTXTRecord(with: id)),
    using: .parameters {
        QUIC(alpn: [NetworkServiceConstants.alpn])
            .idleTimeout(NetworkServiceConstants.idleTimeoutInterval)
            .tls.localIdentity(localIdentity)
            .tls.peerAuthentication(.required)
            .tls.certificateValidator { metadata, trustResult in
                let isVerified = CertificateTrustManager.verifyCertificate(
                    metadata: metadata, trustResult: trustResult)
                if !isVerified {
                    self.networkUpdateContinuation.yield(
                        .tlsFailed(TLSError.certificateVerificationFailed))
                }
                return isVerified
            }
    }
    .peerToPeerIncluded(true)
    .multipathServiceType(.disabled)
).onStateUpdate { _, state in
    self.handleListenerStateUpdates(state)
}
.run { connection in
    if self.currentConnectionInfo == nil {
        connection.onStateUpdate { connection, state in
            switch state {
            case .cancelled:
                self.networkUpdateContinuation.yield(.connection(.stopped(nil)))
            case .failed(let error):
                self.networkUpdateContinuation.yield(.connection(.stopped(error)))
            default: break
            }
        }
        await self.getInboundStreams(on: connection)
    }
}
```

### Client -- NWConnection (visionOS side)

```swift
let connection = NetworkConnection(
    to: endpoint,
    using: .parameters {
        QUIC(alpn: [NetworkServiceConstants.alpn])
            .idleTimeout(NetworkServiceConstants.idleTimeoutInterval)
            .tls.localIdentity(localIdentity)
            .tls.peerAuthentication(.required)
            .tls.certificateValidator { metadata, trustResult in
                let isVerified = CertificateTrustManager.verifyCertificate(
                    metadata: metadata, trustResult: trustResult)
                if !isVerified {
                    self.networkUpdateContinuation.yield(
                        .tlsFailed(TLSError.certificateVerificationFailed))
                }
                return isVerified
            }
    }
    .peerToPeerIncluded(true)
    .multipathServiceType(.disabled)
).start()
```

### Opening a Bidirectional QUIC Stream

```swift
let stream = try await connection.openStream { stack in
    Coder(NetworkCommand.self, using: .json) {
        stack
    }
}
```

### Receiving Inbound Streams (Server)

```swift
try await connection.inboundStreams { stack in
    Coder(Message.self, using: .json) {
        stack
    }
} _: { stream in
    self.currentConnectionInfo = (connection, stream)
    self.networkUpdateContinuation.yield(.connection(.ready))
    self.messageReceiveTask = self.receiveMessages(on: stream)
}
```

### Sending and Receiving Messages

```swift
// Send
try await currentConnectionInfo?.stream.send(message)

// Receive
for try await (message, metadata) in stream.messages {
    self.receivedMessageContinuation.yield(message)
}
```

## 9. Custom Message Protocol

```swift
public enum NetworkCommand: PeerToPeerMessage {
    case handshake
    case robotEvent(RobotEvent)

    public enum RobotEvent: PeerToPeerMessage {
        case colorChange(colorIndex: Int)
        case gain(level: Audio.Decibel)
        case volumeVisibility(Bool)
    }
}
```

## 10. SwiftUI Integration -- Connection UI

### Client View (visionOS)

```swift
struct ClientContentView: View {
    @Environment(PeerMessagingController<Client<NetworkCommand>>.self) var clientController
    @State private var networkTask: Task<Void, Error>?
    @State private var clientID: Int = Int.random(in: 0...9000)

    var body: some View {
        Button("Start browsing for devices with ID: \(clientID.description)") {
            guard clientController.connectionState != .connecting else { return }
            networkTask = clientController.start(with: clientID.description)
        }
    }
}
```

### Connection State Monitoring

```swift
struct ClientContentView: View {
    @Environment(PeerMessagingController<Client<NetworkCommand>>.self) var clientController

    var body: some View {
        switch clientController.connectionState {
        case .connected:
            RobotWindowView()
        // handle other states...
        }
    }
}
```

### Sending Messages on User Interaction

```swift
@MainActor @Observable
final class RobotViewModel {
    private let sendMessage: (NetworkCommand) async throws -> Void
    let colors: [Color] = [.white, .pink, .orange, .yellow, .green, .teal, .blue, .purple, .black]
    private(set) var selectedColorIndex: Int = 0 {
        didSet {
            updateRobotAppearance(with: selectedColorIndex)
        }
    }

    func syncNewSelectedColor(of index: Int) {
        Task {
            await sendMessage(.robotEvent(.colorChange(colorIndex: index)))
            self.selectedColorIndex = index
        }
    }
}
```

### Receiving Messages

```swift
struct RobotWindowView: View {
    @Environment(PeerMessagingController<Client<NetworkCommand>>.self) var clientController
    @Environment(RobotViewModel.self) var robotViewModel

    var body: some View {
        // ...
        .task(receiveRobotMessages)
    }

    private func receiveRobotMessages() async {
        for await case .robotEvent(let event) in clientController.incomingMessages {
            robotViewModel.handleRobotEvent(event)
        }
    }
}

@MainActor @Observable
final class RobotViewModel {
    func handleRobotEvent(_ event: NetworkCommand.RobotEvent) {
        switch event {
        case .colorChange(colorIndex: let colorIndex):
            self.selectedColorIndex = colorIndex
        case .gain(level: let level):
            self.receivedGain = level
        case .volumeVisibility(let isVisible):
            self.isOpenInVolume = isVisible
        }
    }
}
```

## 11. PeerMessagingController -- Observable Networking Bridge

```swift
@MainActor @Observable
final public class PeerMessagingController<Manager: PeerMessagingManager> {
    let peerMessagingManager: Manager

    public private(set) var connectionState: NetworkState = .cancelled

    public var incomingMessages: AsyncStream<Manager.Message> {
        AsyncStream { continuation in
            let id = UUID()
            self.incomingMessageContinuations[id] = continuation
            continuation.onTermination = { @Sendable [weak self] _ in
                Task { @MainActor [weak self] in
                    self?.incomingMessageContinuations.removeValue(forKey: id)
                }
            }
        }
    }

    private func monitorStateEvents() async {
        for await event in await peerMessagingManager.networkUpdateEvents {
            await handleStateEvent(event)
        }
    }

    private func broadcastMessages() async {
        for await command in await peerMessagingManager.receivedMessages {
            for continuation in incomingMessageContinuations.values {
                continuation.yield(command)
            }
        }
    }
}
```

---

## Source URLs

- [Content Synchronization](https://developer.apple.com/documentation/realitykit/scene-content-content-synchronization)
- [Connecting iPadOS and visionOS Apps Over the Local Network](https://developer.apple.com/documentation/visionOS/connecting-ipados-and-visionos-apps-over-the-local-network)
- [Sample Code Download](https://docs-assets.developer.apple.com/published/31f58137b320/ConnectingIPadOSAndVisionOSAppsOverTheLocalNetwork.zip)
