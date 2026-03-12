---
name: visionos-shareplay-ref
description: "Reference -- Complete visionOS SharePlay and GroupActivities API reference including GroupActivity protocol, GroupSession lifecycle (waiting/joined/invalidated), GroupSessionMessenger (reliable/unreliable delivery), GroupStateObserver, GroupSessionJournal, SystemCoordinator (supportsGroupImmersiveSpace, spatialTemplatePreference), spatial persona templates (.none, .sideBySide, .conversational, .surround), custom SpatialTemplate with roles and seats, spatial personas (up to 5 participants, photorealistic visionOS 26), nearby sharing without FaceTime (visionOS 26), SharedCoordinateSpaceProvider, shared world anchors,
  activity sharing UI, ParticipantState.isNearbyWithLocalParticipant, ParticipantState.pose (visionOS 26),
  ParticipantState.seatPose, groupActivityAssociation view modifier, WorldAnchor sharedWithNearbyParticipants,
  worldAnchorSharingAvailability, AVPlaybackCoordinator nearby sync, ShareLink hidden pattern, Nearby Window Sharing (visionOS 26 same-room share button, cross-device), spatial personas out of beta (improved hair/complexion/expressions visionOS 26).
  Use when implementing SharePlay, multiplayer, spatial personas, group activities, or collaborative spatial experiences on visionOS."
---

# visionOS SharePlay & GroupActivities API Reference

> Frameworks: `GroupActivities`, `RealityKit`, `SwiftUI`
> Minimum: visionOS 1.0+ (spatial features visionOS 2.0+, nearby sharing visionOS 26+)

---


---

## 2. Nearby Window Sharing (visionOS 26) — Meet with Apple 217

Source: [What's new in interactive media for visionOS](https://developer.apple.com/videos/play/meet-with-apple/217/)

### 2.1 Overview

FaceTime feature for people in the same physical space. Every window gets a **share button** next to the window bar. Tapping it shows nearby people for easy sharing.

### 2.2 Key Features

- Works for people in the same room wearing Vision Pro
- Remote participants can also join via FaceTime
- Cross-device: Vision Pro, iPhone, iPad, and Mac
- No complex setup required — system-level feature

### 2.3 Spatial Personas (visionOS 26)

Spatial personas are **out of beta** in visionOS 26 with improvements to:
- Hair rendering
- Complexion accuracy
- Facial expressions
- Overall representation quality

Spatial personas show facial expressions and hand movements in real-time for up to 5 participants.

### 2.4 Cross-Device SharePlay

SharePlay supports cooperative experiences across devices. Example: a dungeon crawler where one player uses Vision Pro while others join from iPad and Mac via FaceTime. Designed to make collaborative experiences easy across Apple devices.

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
