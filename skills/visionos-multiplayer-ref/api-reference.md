# visionOS Multiplayer & Content Synchronization -- API Reference

---

## SynchronizationComponent

> A struct that synchronizes an entity between processes and networked applications.
> All entities have this component because `Entity` conforms to `HasSynchronization`.

**Declaration:**
```swift
struct SynchronizationComponent : Component, Equatable
```

**Platforms:** iOS 13.0+, iPadOS 13.0+, Mac Catalyst 13.0+, macOS 10.15+, tvOS 26.0+, visionOS 1.0+

### Initializers

```swift
init()
```
Creates a synchronization component.

### Properties

```swift
var identifier: UInt64
```
A unique identifier of an entity within a network session.

```swift
var isOwner: Bool
```
A Boolean that indicates whether the calling process owns the entity.

```swift
var ownershipTransferMode: SynchronizationComponent.OwnershipTransferMode
```
The entity's transfer ownership mode.

### Operators

```swift
static func == (SynchronizationComponent, SynchronizationComponent) -> Bool
```

### Nested Types

#### SynchronizationComponent.OwnershipTransferMode

```swift
enum OwnershipTransferMode : Equatable, Hashable
```

| Case | Description |
|------|-------------|
| `.autoAccept` | Grant ownership requests automatically. |
| `.manual` | Require explicit ownership request confirmation. |

#### SynchronizationComponent.OwnershipTransferCompletionResult

```swift
enum OwnershipTransferCompletionResult
```

The result of an ownership transfer request.

---

## SynchronizationService

> A protocol that enables entity synchronization among a group of local peers.

**Declaration:**
```swift
protocol SynchronizationService : AnyObject
```

**Platforms:** iOS 13.0+, iPadOS 13.0+, Mac Catalyst 13.0+, macOS 10.15+, tvOS 26.0+, visionOS 1.0+

### Associated Types

```swift
typealias Identifier
```
A type that represents a synchronization service identifier.

### Methods

```swift
func owner(of: Entity) -> (any SynchronizationPeerID)?
```
Gets the device that owns a given entity, if any.

```swift
func giveOwnership(of: Entity, toPeer: any SynchronizationPeerID) -> Bool
```
Transfers ownership of the given entity to the named network device.

```swift
func entity(for: Self.Identifier) -> Entity?
```
Gets the entity with the given identifier.

### Conforming Types

- `MultipeerConnectivityService`

---

## MultipeerConnectivityService

> A class that provides scene synchronization among all peers in a multipeer connectivity session.

**Declaration:**
```swift
class MultipeerConnectivityService : SynchronizationService
```

**Platforms:** iOS 13.0+, iPadOS 13.0+, Mac Catalyst 13.0+, macOS 10.15+

### Initializers

```swift
init(session: MCSession) throws
```
Creates a new connectivity service from an `MCSession`.

### Properties

```swift
let session: MCSession
```
The multipeer connectivity session used by the service.

### Methods

```swift
func owner(of: Entity) -> (any SynchronizationPeerID)?
```
Gets the device that owns a given entity.

```swift
func giveOwnership(of: Entity, toPeer: any SynchronizationPeerID) -> Bool
```
Transfers ownership of the given entity to the named network device.

```swift
func entity(for: MultipeerConnectivityService.Identifier) -> Entity?
```
Gets the entity with the given identifier.

```swift
func stopSync()
```
Stops multipeer synchronization.

```swift
func startSync()
```
Begins multipeer synchronization.

```swift
func setHandshake(count: UInt32, timeoutMs: UInt32)
```
Configures handshake and timeout settings.

---

## SynchronizationPeerID

> A protocol representing a peer among a group of networked devices.

**Declaration:**
```swift
protocol SynchronizationPeerID
```

**Platforms:** iOS 13.0+, iPadOS 13.0+, Mac Catalyst 13.0+, macOS 10.15+, tvOS 26.0+, visionOS 1.0+

---

## HasSynchronization

> A protocol that enables an entity to be synchronized between processes and networked applications.
> All entities automatically adopt this protocol.

**Declaration:**
```swift
@MainActor @preconcurrency
protocol HasSynchronization : Entity
```

**Platforms:** iOS 13.0+, iPadOS 13.0+, Mac Catalyst 13.0+, macOS 10.15+, tvOS 26.0+, visionOS 1.0+

### Properties

```swift
var synchronization: SynchronizationComponent?
```
The entity's synchronization component.

```swift
var isOwner: Bool
```
A Boolean that indicates whether the calling process owns the entity.

### Methods

```swift
func requestOwnership(
    timeout: TimeInterval,
    _ completionHandler: (SynchronizationComponent.OwnershipTransferCompletionResult) -> Void
)
```
Requests ownership of the entity. The completion handler receives the transfer result.

```swift
func withUnsynchronized(_ closure: () -> Void)
```
Calls the given closure in a way such that component changes made within the closure don't trigger synchronization.

### Conforming Types

`AnchorEntity`, `BodyTrackedEntity`, `DirectionalLight`, `Entity`, `ModelEntity`, `PerspectiveCamera`, `PointLight`, `SpotLight`, `TriggerVolume`, `ViewAttachmentEntity`

---

## SynchronizationEvents

> An enumeration for events associated with network synchronization of scene information.

**Declaration:**
```swift
enum SynchronizationEvents
```

**Platforms:** iOS 13.0+, iPadOS 13.0+, Mac Catalyst 13.0+, macOS 10.15+, tvOS 26.0+, visionOS 1.0+

### SynchronizationEvents.OwnershipChanged

> The event raised when ownership of an entity changes.

```swift
struct OwnershipChanged : Event, Sendable
```

**Properties:**

```swift
let entity: Entity
```
The entity for which ownership changed.

```swift
let newOwner: (any SynchronizationPeerID)?
```
The new owner of the entity. `nil` if ownership is being released.

### SynchronizationEvents.OwnershipRequest

> The event raised when a network peer wants to gain ownership of an entity.

```swift
struct OwnershipRequest : Event, Sendable
```

**Properties:**

```swift
let entity: Entity
```
The entity over which the network peer would like to gain ownership.

```swift
let requester: any SynchronizationPeerID
```
The network peer requesting ownership.

```swift
let accept: () -> Void
```
The callback function that the current owner calls to grant ownership to the requesting peer.

---

## NetworkCompatibilityToken

> An opaque token used to check networking compatibility between two peers.

**Declaration:**
```swift
final class NetworkCompatibilityToken : Encodable, Decodable
```

**Platforms:** iOS 13.4+, iPadOS 13.4+, Mac Catalyst 13.4+, macOS 10.15.4+, visionOS 1.0+

### Static Properties

```swift
static let local: NetworkCompatibilityToken
```
Returns a token containing the local peer's networking compatibility info.

### Methods

```swift
func compatibilityWith(_ token: NetworkCompatibilityToken) -> NetworkCompatibilityToken.Compatibility
```
Compares network compatibility tokens between the local device and another device.

```swift
init(from: any Decoder) throws
```

```swift
func encode(to: any Encoder) throws
```

### NetworkCompatibilityToken.Compatibility

```swift
enum Compatibility
```

| Case | Description |
|------|-------------|
| `.compatible` | The compared devices are running compatible versions of RealityKit. |

---

## TransientComponent

> A protocol for components that aren't saved to file or cloned.

**Declaration:**
```swift
protocol TransientComponent : Component
```

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 26.0+, visionOS 1.0+

**Key behavior:**
- Excluded when serializing an entity to file.
- NOT copied when cloning an entity.
- If also `Codable`, IS sent over the network to peers.
- If NOT `Codable`, excluded from network synchronization.

**Conforming Types:** `ARKitAnchorComponent`, `PresentationComponent`, `ViewAttachmentComponent`

---

## Network Framework Peer-to-Peer APIs (iPadOS <-> visionOS)

### NWListener

> An object you use to listen for incoming network connections.

**Declaration:**
```swift
final class NWListener
```

**Platforms:** iOS 12.0+, iPadOS 12.0+, Mac Catalyst 13.0+, macOS 10.14+, tvOS 12.0+, visionOS 1.0+, watchOS 6.0+

**Initializers:**

```swift
convenience init(using: NWParameters, on: NWEndpoint.Port) throws
```
Creates a listener with the given parameters on the specified port.

```swift
convenience init(using: NWParameters) throws
```
Creates a listener with the given parameters on a random port.

**Properties:**

| Property | Type | Description |
|---|---|---|
| `port` | `NWEndpoint.Port?` | The port on which the listener is accepting connections. |
| `service` | `NWListener.Service?` | The Bonjour service registered by the listener. |
| `newConnectionHandler` | `((NWConnection) -> Void)?` | Handler called when a new connection is received. |
| `stateUpdateHandler` | `((NWListener.State) -> Void)?` | Handler called when the listener state changes. |
| `parameters` | `NWParameters` | The parameters used to create the listener. |

**Methods:**

```swift
func start(queue: DispatchQueue)
```
Starts listening for incoming connections on the specified queue.

```swift
func cancel()
```
Stops listening and cancels all connections received.

**NWListener.State:**

| Case | Description |
|---|---|
| `.setup` | The listener has been initialized but not yet started. |
| `.waiting(NWError)` | Waiting for network availability. |
| `.ready` | Listening and able to accept connections. |
| `.failed(NWError)` | Encountered a fatal error. |
| `.cancelled` | The listener has been cancelled. |

**NWListener.Service:**

```swift
struct NWListener.Service
```

```swift
init(name: String? = nil, type: String, domain: String? = nil, txtRecord: NWTXTRecord? = nil)
```
Creates a Bonjour service description for advertisement.

| Parameter | Type | Description |
|---|---|---|
| `name` | `String?` | Service name (nil for default device name). |
| `type` | `String` | Bonjour service type, e.g. `"_example._udp"`. |
| `domain` | `String?` | Domain (nil for default `.local`). |
| `txtRecord` | `NWTXTRecord?` | Metadata dictionary advertised with the service. |

---

### NWBrowser

> An object you use to browse for available network services.

**Declaration:**
```swift
final class NWBrowser
```

**Platforms:** iOS 13.0+, iPadOS 13.0+, Mac Catalyst 13.0+, macOS 10.15+, tvOS 13.0+, visionOS 1.0+, watchOS 6.0+

**Initializer:**

```swift
init(for: NWBrowser.Descriptor, using: NWParameters)
```
Creates a browser for the specified service descriptor.

**Properties:**

| Property | Type | Description |
|---|---|---|
| `browseResultsChangedHandler` | `((Set<NWBrowser.Result>, Set<NWBrowser.Result.Change>) -> Void)?` | Handler called when browse results change. |
| `stateUpdateHandler` | `((NWBrowser.State) -> Void)?` | Handler called when the browser state changes. |

**Methods:**

```swift
func start(queue: DispatchQueue)
```
Starts browsing for services on the specified queue.

```swift
func cancel()
```
Stops browsing.

**NWBrowser.State:**

| Case | Description |
|---|---|
| `.setup` | Initialized but not yet started. |
| `.ready` | Actively browsing. |
| `.waiting(NWError)` | Waiting for network availability. |
| `.failed(NWError)` | Encountered a fatal error. |
| `.cancelled` | The browser has been cancelled. |

**NWBrowser.Descriptor:**

```swift
enum NWBrowser.Descriptor
```

| Case | Description |
|---|---|
| `.bonjour(type: String, domain: String?)` | Browse for Bonjour services of the given type. |
| `.bonjourWithTXTRecord(type: String, domain: String?)` | Browse for Bonjour services and include TXT record data. |

**NWBrowser.Result:**

```swift
struct NWBrowser.Result : Hashable
```

| Property | Type | Description |
|---|---|---|
| `endpoint` | `NWEndpoint` | The discovered endpoint. |
| `metadata` | `NWBrowser.Result.Metadata` | Service metadata including TXT record. |
| `interfaces` | `[NWInterface]` | Network interfaces on which the service was found. |

---

### NWConnection

> A bidirectional data connection between a local endpoint and a remote endpoint.

**Declaration:**
```swift
final class NWConnection
```

**Platforms:** iOS 12.0+, iPadOS 12.0+, Mac Catalyst 13.0+, macOS 10.14+, tvOS 12.0+, visionOS 1.0+, watchOS 6.0+

**Initializers:**

```swift
convenience init(to: NWEndpoint, using: NWParameters)
```
Creates a connection to the specified endpoint.

```swift
convenience init(host: NWEndpoint.Host, port: NWEndpoint.Port, using: NWParameters)
```
Creates a connection to a specific host and port.

**Properties:**

| Property | Type | Description |
|---|---|---|
| `endpoint` | `NWEndpoint` | The remote endpoint for this connection. |
| `currentPath` | `NWPath?` | The current network path used by the connection. |
| `stateUpdateHandler` | `((NWConnection.State) -> Void)?` | Handler called when the connection state changes. |
| `pathUpdateHandler` | `((NWPath) -> Void)?` | Handler called when the connection path changes. |

**Methods:**

```swift
func start(queue: DispatchQueue)
```
Starts the connection establishment.

```swift
func cancel()
```
Cancels the connection.

```swift
func send(content: Data?, contentContext: NWConnection.ContentContext, isComplete: Bool, completion: NWConnection.SendCompletion)
```
Sends data on the connection.

```swift
func receive(minimumIncompleteLength: Int, maximumLength: Int, completion: @escaping (Data?, NWConnection.ContentContext?, Bool, NWError?) -> Void)
```
Receives data from the connection.

```swift
func receiveMessage(completion: @escaping (Data?, NWConnection.ContentContext?, Bool, NWError?) -> Void)
```
Receives a complete message.

```swift
func batch(_ block: () -> Void)
```
Groups multiple send operations into a single I/O transaction.

**NWConnection.State:**

| Case | Description |
|---|---|
| `.setup` | Initialized but not yet started. |
| `.waiting(NWError)` | Waiting for network availability. |
| `.preparing` | Establishing the connection. |
| `.ready` | Connected and able to send/receive data. |
| `.failed(NWError)` | Encountered a fatal error. |
| `.cancelled` | The connection has been cancelled. |

---

### NWProtocolQUIC.Options

> Configuration options for the QUIC transport protocol.

**Declaration:**
```swift
class NWProtocolQUIC.Options : NWProtocolOptions
```

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 26.0+, visionOS 1.0+, watchOS 10.0+

**Initializer:**

```swift
init(alpn: [String])
```
Creates QUIC options with the specified Application-Layer Protocol Negotiation identifiers.

**Properties:**

| Property | Type | Description |
|---|---|---|
| `alpn` | `[String]` | ALPN identifiers, e.g. `["example"]`. |
| `idleTimeout` | `Int` | Milliseconds before an idle connection is closed. |
| `isDatagram` | `Bool` | Whether to enable QUIC datagram frames. |
| `maxDatagramFrameSize` | `UInt16` | Maximum datagram frame size. |
| `initialMaxData` | `UInt64` | Initial max data for the connection. |
| `initialMaxStreamDataBidirectionalLocal` | `UInt64` | Initial max data for local bidirectional streams. |
| `initialMaxStreamDataBidirectionalRemote` | `UInt64` | Initial max data for remote bidirectional streams. |
| `initialMaxStreamsBidirectional` | `UInt64` | Maximum concurrent bidirectional streams. |

**Key Methods:**

```swift
func addTLS(_ options: NWProtocolTLS.Options)
```
Adds TLS configuration to the QUIC protocol.

**Peer-to-peer usage (via builder pattern in sample code):**

```swift
QUIC(alpn: [NetworkServiceConstants.alpn])
    .idleTimeout(NetworkServiceConstants.idleTimeoutInterval)
    .tls.localIdentity(localIdentity)
    .tls.peerAuthentication(.required)
    .tls.certificateValidator { metadata, trustResult -> Bool in ... }
```

---

### NWProtocolTLS.Options

> Configuration options for the TLS security protocol.

**Declaration:**
```swift
class NWProtocolTLS.Options : NWProtocolOptions
```

**Platforms:** iOS 12.0+, iPadOS 12.0+, Mac Catalyst 13.0+, macOS 10.14+, tvOS 12.0+, visionOS 1.0+, watchOS 6.0+

**Initializer:**

```swift
init()
```

**Key Property:**

```swift
var securityProtocolOptions: sec_protocol_options_t
```
The underlying Security framework options object for configuring TLS.

**Configuration Functions (Security framework):**

```swift
sec_protocol_options_set_local_identity(
    _ options: sec_protocol_options_t,
    _ identity: sec_identity_t
)
```
Sets the local TLS identity (certificate + private key).

```swift
sec_protocol_options_set_peer_authentication_required(
    _ options: sec_protocol_options_t,
    _ required: Bool
)
```
Requires the remote peer to present a certificate.

```swift
sec_protocol_options_set_verify_block(
    _ options: sec_protocol_options_t,
    _ block: @escaping sec_protocol_verify_t,
    _ queue: DispatchQueue
)
```
Sets a custom verification block for certificate validation (trust-on-first-use pattern).

**Peer-to-peer usage (via builder pattern in sample code):**

```swift
.tls.localIdentity(localIdentity)          // SecIdentity
.tls.peerAuthentication(.required)
.tls.certificateValidator { metadata, trustResult -> Bool in
    CertificateTrustManager.verifyCertificate(
        metadata: metadata, trustResult: trustResult)
}
```

---

### NWParameters

> An object that stores the protocols to use for connections, options for sending data, and network path constraints.

**Declaration:**
```swift
final class NWParameters
```

**Platforms:** iOS 12.0+, iPadOS 12.0+, Mac Catalyst 13.0+, macOS 10.14+, tvOS 12.0+, visionOS 1.0+, watchOS 6.0+

**Key Factory Methods:**

```swift
class var tcp: NWParameters { get }
class var udp: NWParameters { get }
class var tls: NWParameters { get }
class var dtls: NWParameters { get }
class var quic: NWParameters { get }

convenience init(quic: NWProtocolQUIC.Options, tls: NWProtocolTLS.Options)
```

**Key Properties:**

| Property | Type | Description |
|---|---|---|
| `includePeerToPeer` | `Bool` | Enables local peer-to-peer transport. **Must be `true`** for P2P. |
| `multipathServiceType` | `NWParameters.MultipathServiceType` | Multipath TCP service type. **Must be `.disabled`** for P2P. |
| `defaultProtocolStack` | `NWParameters.ProtocolStack` | The protocol stack for the connection. |
| `requiredInterfaceType` | `NWInterface.InterfaceType` | Restricts to a specific interface type. |

**Peer-to-peer Configuration:**

```swift
let parameters = NWParameters(quic: quicOptions, tls: tlsOptions)
parameters.includePeerToPeer = true
parameters.multipathServiceType = .disabled
```

**NWParameters.MultipathServiceType:**

| Case | Description |
|---|---|
| `.disabled` | Multipath disabled (required for P2P). |
| `.handover` | Handover between interfaces. |
| `.interactive` | Low-latency interactive. |
| `.aggregate` | Aggregate bandwidth. |

---

### Bonjour Discovery Types

#### NWEndpoint

> An object representing a remote endpoint for a connection.

```swift
enum NWEndpoint : Hashable, CustomDebugStringConvertible
```

| Case | Description |
|---|---|
| `.hostPort(host: NWEndpoint.Host, port: NWEndpoint.Port)` | A host and port pair. |
| `.service(name: String, type: String, domain: String, interface: NWInterface?)` | A Bonjour service endpoint. |
| `.unix(path: String)` | A Unix domain socket path. |
| `.url(URL)` | A URL endpoint. |

#### NWEndpoint.Port

```swift
struct NWEndpoint.Port : RawRepresentable, Hashable, ExpressibleByIntegerLiteral
```

| Static Property | Description |
|---|---|
| `.any` | Let the system choose an available port. |
| `.http` | Port 80. |
| `.https` | Port 443. |

#### NWEndpoint.Host

```swift
enum NWEndpoint.Host : Hashable, ExpressibleByStringLiteral
```

| Case | Description |
|---|---|
| `.name(String, NWInterface?)` | A hostname. |
| `.ipv4(IPv4Address)` | An IPv4 address. |
| `.ipv6(IPv6Address)` | An IPv6 address. |

#### NWTXTRecord

> A dictionary of key-value pairs advertised alongside a Bonjour service.

```swift
struct NWTXTRecord : Equatable
```

**Initializers:**

```swift
init()
init(_ rawValue: [String: String])
```

**Subscript:**

```swift
subscript(key: String) -> String? { get set }
```
Get or set a TXT record entry by key.

**Usage:** Included in `NWListener.Service` for advertising metadata (e.g., device ID). Read from `NWBrowser.Result.metadata` on discovered endpoints.

#### NWInterface

> An object representing a network interface.

```swift
struct NWInterface : Hashable, CustomDebugStringConvertible
```

**NWInterface.InterfaceType:**

| Case | Description |
|---|---|
| `.wifi` | Wi-Fi interface. |
| `.cellular` | Cellular interface. |
| `.wiredEthernet` | Wired Ethernet. |
| `.loopback` | Loopback interface. |
| `.other` | Other interface type. |

#### Service Type Format

```
_<ALPN>._<transport>
```

Examples: `_example._udp`, `_myapp._udp`.

**Info.plist Requirement:**

```xml
<key>NSBonjourServices</key>
<array>
    <string>_example._udp</string>
</array>
```

The app must also have the **Local Network** capability enabled in Xcode.

---

### Application-Level Types (from Apple sample code)

#### PeerMessagingManager

> Protocol defining network connection and message passing requirements.

Implemented by `Server` and `Client` actors.

#### PeerToPeerMessage

> Protocol for custom message types with encoding/decoding. Extends `Codable`.

#### PeerMessagingController

> Observable controller bridging actor-isolated networking and MainActor UI.

```swift
@MainActor @Observable
final public class PeerMessagingController<Manager: PeerMessagingManager>
```

**Properties:**

```swift
public private(set) var connectionState: NetworkState
```

```swift
public var incomingMessages: AsyncStream<Manager.Message>
```

#### Server Actor

> Starts `NWListener`, advertises via Bonjour, accepts connections.

Key configuration:
- `NWListener` with `NWListener.Service` Bonjour advertisement
- QUIC transport with ALPN
- TLS with local identity and peer authentication
- `includePeerToPeer = true`
- `multipathServiceType = .disabled`

#### Client Actor

> Starts `NWBrowser`, discovers services, initiates connections.

Key configuration:
- `NWBrowser` with `.bonjourWithTXTRecord(type:domain:)`
- Filters endpoints by TXT record device identifier
- `NWConnection` to discovered endpoint
- Same QUIC/TLS configuration as Server

#### CertificateTrustManager

> Validates peer certificates using trust-on-first-use pattern.

Validation flow:
1. Retrieve peer certificate from `sec_protocol_metadata_t`
2. Calculate SHA-256 fingerprint
3. Check keychain for stored fingerprint
4. Accept if match or first encounter; reject if mismatch

#### TLSIdentity

> Creates and stores self-signed certificates for local identities.

Steps:
1. Generate P-256 private key
2. Store in keychain with device ID label
3. Convert to CryptoKit `P256.Signing.PrivateKey`
4. Create self-signed X.509 certificate via `Certificate` (swift-certificates)
5. Store certificate in keychain
6. Create `SecIdentity` from certificate + key

#### Network Constants

```swift
public static let serviceType = "_example._udp"
public static let alpn = "example"
```

#### Message Framing

Uses `Coder` protocol to frame and encode/decode `Codable` types over QUIC streams:

```swift
Coder(Message.self, using: .json) { stack }
```

#### Stream Operations

```swift
// Send message
try await stream.send(message)

// Receive messages
for try await (message, metadata) in stream.messages { ... }

// Open bidirectional stream
let stream = try await connection.openStream { stack in
    Coder(NetworkCommand.self, using: .json) { stack }
}

// Accept inbound streams
try await connection.inboundStreams { stack in
    Coder(Message.self, using: .json) { stack }
} _: { stream in ... }
```

---

## Platform Requirements Summary

| API | iOS | macOS | visionOS |
|-----|-----|-------|----------|
| SynchronizationComponent | 13.0+ | 10.15+ | 1.0+ |
| SynchronizationService | 13.0+ | 10.15+ | 1.0+ |
| MultipeerConnectivityService | 13.0+ | 10.15+ | -- |
| NetworkCompatibilityToken | 13.4+ | 10.15.4+ | 1.0+ |
| TransientComponent | 15.0+ | 12.0+ | 1.0+ |
| HasSynchronization | 13.0+ | 10.15+ | 1.0+ |
| SynchronizationEvents | 13.0+ | 10.15+ | 1.0+ |
| NWListener | 12.0+ | 10.14+ | 1.0+ |
| NWBrowser | 13.0+ | 10.15+ | 1.0+ |
| NWConnection | 12.0+ | 10.14+ | 1.0+ |
| NWProtocolQUIC.Options | 15.0+ | 12.0+ | 1.0+ |
| NWProtocolTLS.Options | 12.0+ | 10.14+ | 1.0+ |
| NWParameters | 12.0+ | 10.14+ | 1.0+ |
| Network framework P2P sample | iPadOS 26.0+ | -- | visionOS 2.0+ |

---

## Source URLs

- [SynchronizationComponent](https://developer.apple.com/documentation/realitykit/synchronizationcomponent)
- [SynchronizationService](https://developer.apple.com/documentation/realitykit/synchronizationservice)
- [MultipeerConnectivityService](https://developer.apple.com/documentation/realitykit/multipeerconnectivityservice)
- [SynchronizationEvents](https://developer.apple.com/documentation/realitykit/synchronizationevents)
- [NetworkCompatibilityToken](https://developer.apple.com/documentation/realitykit/networkcompatibilitytoken)
- [HasSynchronization](https://developer.apple.com/documentation/realitykit/hassynchronization)
- [TransientComponent](https://developer.apple.com/documentation/realitykit/transientcomponent)
- [SynchronizationPeerID](https://developer.apple.com/documentation/realitykit/synchronizationpeerid)
- [NWListener](https://developer.apple.com/documentation/network/nwlistener)
- [NWBrowser](https://developer.apple.com/documentation/network/nwbrowser)
- [NWConnection](https://developer.apple.com/documentation/network/nwconnection)
- [NWProtocolQUIC](https://developer.apple.com/documentation/network/nwprotocolquic)
- [NWProtocolTLS](https://developer.apple.com/documentation/network/nwprotocoltls)
- [NWParameters](https://developer.apple.com/documentation/network/nwparameters)
- [NWEndpoint](https://developer.apple.com/documentation/network/nwendpoint)
- [NWTXTRecord](https://developer.apple.com/documentation/network/nwtxtrecord)
- [Connecting iPadOS and visionOS Apps Over the Local Network](https://developer.apple.com/documentation/visionOS/connecting-ipados-and-visionos-apps-over-the-local-network)
