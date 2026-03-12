---
name: visionos-multiplayer-ref
description: >
  Complete reference for RealityKit content synchronization and visionOS multiplayer
  networking. Covers SynchronizationComponent, SynchronizationService protocol,
  MultipeerConnectivityService, ownership transfer, TransientComponent,
  SynchronizationEvents, NetworkCompatibilityToken, remote asset loading,
  Network framework peer-to-peer (QUIC transport, Bonjour discovery, TLS),
  iPadOS-visionOS local network connectivity.
  Activate when implementing multiplayer, content sync, peer-to-peer networking,
  or cross-device communication on visionOS.
user-invocable: true
---

# visionOS Multiplayer & Content Synchronization Reference

## Architecture Overview

RealityKit provides two distinct synchronization approaches:

1. **MultipeerConnectivity-based sync** -- Automatic entity synchronization using `MultipeerConnectivityService` over `MCSession`. Best for shared AR experiences where entities need to be mirrored across devices.

2. **Network framework peer-to-peer** -- Custom message-based networking using QUIC transport, Bonjour discovery, and TLS. Best for companion apps and custom control scenarios (e.g., iPadOS controlling visionOS).

---

## Part 1: RealityKit Content Synchronization

### Core Concepts

- **Every entity has a `SynchronizationComponent`** because `Entity` conforms to `HasSynchronization`.
- Synchronization is driven by a `SynchronizationService` assigned to the scene.
- Only the **owner** of an entity can modify its synchronized state.
- Ownership can be transferred via `autoAccept` or `manual` modes.
- `TransientComponent` marks components that are NOT saved to file or cloned, but CAN be sent over the network if they also conform to `Codable`.

### Synchronization Flow

1. Create an `MCSession` with a `MCPeerID`.
2. Initialize `MultipeerConnectivityService(session:)`.
3. Assign it to `arView.scene.synchronizationService`.
4. Entities with `SynchronizationComponent` auto-sync across peers.
5. Use `NetworkCompatibilityToken` to verify peer compatibility before connecting.

### Ownership Rules

- Check ownership: `entity.isOwner` or `entity.synchronization?.isOwner`
- Request ownership: `entity.requestOwnership(timeout:_:)`
- Transfer ownership: `service.giveOwnership(of:toPeer:)`
- Transfer modes: `.autoAccept` (automatic) or `.manual` (requires explicit accept)
- Listen for ownership events via `SynchronizationEvents.OwnershipChanged` and `SynchronizationEvents.OwnershipRequest`

### Critical Rules

- **Only the owner can modify synced entity state.** Always check `isOwner` before modifying.
- **Use `withUnsynchronized(_:)` for local-only changes** that should not propagate to peers.
- **Check `NetworkCompatibilityToken` compatibility before inviting peers** to avoid sync failures between incompatible RealityKit versions.
- **TransientComponents that also conform to `Codable` ARE sent over the network.** Non-Codable transient components are excluded.
- **Remote assets must be loaded on ALL peers before use.** See the remote assets article.

---

## Part 2: Network Framework Peer-to-Peer (iPadOS <-> visionOS)

### Architecture

Uses the Network framework with QUIC (RFC 9000) as transport, Bonjour for discovery, and self-signed TLS certificates for security.

**Components:**
- **Server** (iPadOS): `NWListener` advertises via Bonjour, accepts connections
- **Client** (visionOS): `NWBrowser` discovers services, initiates connections
- **PeerMessagingController**: Observable bridge between actor-isolated networking and `@MainActor` UI
- **CertificateTrustManager**: Trust-on-first-use certificate validation
- **TLSIdentity**: Self-signed certificate creation and keychain storage

### Configuration Requirements

1. Add **Local Network** capability in Xcode.
2. Add `NSBonjourServices` to Info.plist with your service type (e.g., `_example._udp`).
3. Service type format: `_<ALPN>._<transport>` (e.g., `_example._udp`).

### Connection Flow

1. Server starts `NWListener` with Bonjour advertisement and TXT record containing device ID.
2. Client starts `NWBrowser` for the service type.
3. Client filters discovered endpoints by TXT record device ID.
4. Client creates `NWConnection` to the matching endpoint.
5. Both sides validate TLS certificates (trust on first use).
6. Open bidirectional QUIC stream with `Coder` for message framing.
7. Exchange `Codable` messages.

### Critical Rules

- **Only send messages for direct user interaction.** Sending messages in response to received messages creates infinite loops.
- **Self-signed certificates are for development only.** Production apps must use certificates from trusted CAs.
- **Trust-on-first-use has limitations.** Production should use proper certificate validation and store trusted certs in CloudKit or similar.
- **Cancel the `Task` to stop listening/browsing.** Set it to `nil` after cancellation.
- **Use `peerToPeerIncluded(true)`** on NWParameters for local peer-to-peer.
- **Disable multipath**: `.multipathServiceType(.disabled)`.

### Message Protocol Pattern

Define messages as enums conforming to a `PeerToPeerMessage` protocol (which extends `Codable`). Nest related events as associated values.

---

## Source URLs

- [Content Synchronization](https://developer.apple.com/documentation/realitykit/scene-content-content-synchronization)
- [Connecting iPadOS and visionOS Apps Over the Local Network](https://developer.apple.com/documentation/visionOS/connecting-ipados-and-visionos-apps-over-the-local-network)
- [SynchronizationComponent](https://developer.apple.com/documentation/realitykit/synchronizationcomponent)
- [SynchronizationService](https://developer.apple.com/documentation/realitykit/synchronizationservice)
- [MultipeerConnectivityService](https://developer.apple.com/documentation/realitykit/multipeerconnectivityservice)
- [SynchronizationEvents](https://developer.apple.com/documentation/realitykit/synchronizationevents)
- [NetworkCompatibilityToken](https://developer.apple.com/documentation/realitykit/networkcompatibilitytoken)
- [HasSynchronization](https://developer.apple.com/documentation/realitykit/hassynchronization)
- [TransientComponent](https://developer.apple.com/documentation/realitykit/transientcomponent)
- [SynchronizationPeerID](https://developer.apple.com/documentation/realitykit/synchronizationpeerid)
