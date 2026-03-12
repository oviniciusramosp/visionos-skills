---
name: visionos-enterprise-ref
description: >
  Comprehensive API reference for visionOS Enterprise APIs. Covers enterprise entitlements,
  CameraFrameProvider (main camera access, stereo left+right cameras), BarcodeDetectionProvider
  (spatial barcode scanning), ObjectTrackingProvider parameter adjustment (command-line training),
  VisionEntitlementServices (license validation, EnterpriseLicenseDetails),
  SharedCoordinateSpaceProvider (custom shared coordinate spaces, multi-device alignment),
  contentCaptureProtected (screen capture protection for sensitive data),
  Window Follow Mode (window-body-follow), CameraRegionView/CameraRegionProvider
  (magnified passthrough regions, contrast enhancement, stabilization),
  ARKitSession enterprise patterns, MDM deployment, Apple Business Manager, in-house distribution.
  Activate when working with visionOS enterprise features, camera access, barcode detection,
  enterprise entitlements, shared coordinate spaces, protected content, camera regions,
  window follow mode, or business deployment on Apple Vision Pro.
user-invocable: true
---

# visionOS Enterprise APIs -- Overview

Platform: visionOS 2.0+

WWDC Sessions: WWDC24-10139 "Introducing enterprise APIs for visionOS", WWDC25-223 "Enterprise APIs for visionOS"

See api-reference.md for full API details (entitlement keys, type signatures, structs, enums, property tables).
See examples.md for code examples covering all providers and patterns.

---

## Enterprise Entitlements

Enterprise entitlements unlock capabilities restricted from consumer apps. Requires Apple Developer Program or Enterprise Program **Account Holder** to submit request. Apple provides a **`.license` file** upon approval -- add to Xcode project and target. License files **expire** and must be renewed.

Two categories: **Enhanced Sensor Access** (camera, barcode, shared coordinate space, screen capture passthrough) and **Platform Control** (object tracking parameters, protected content, high performance, window follow, neural engine, UVC, persona switching). See api-reference.md for the complete entitlement key table.

### How to Request

1. Account Holder submits request to Apple
2. App must be **for business use only**
3. Apple provides `.license` file upon approval
4. Add `.license` file to Xcode project **and** target
5. License files expire -- must be renewed periodically

---

## CameraFrameProvider (visionOS 2.0+)

Access the forward-facing main camera for computer vision, QR scanning, custom ML, etc.

**Required entitlement:** `com.apple.developer.arkit.main-camera-access.allow`
**Required context:** Must run inside an ImmersiveSpace

Key types: `CameraFrameProvider`, `CameraVideoFormat`, `CameraFrame`, `CameraFrame.Sample`, `CameraFrame.Sample.Parameters`. See api-reference.md for full type definitions and examples.md for complete usage pattern.

---

## BarcodeDetectionProvider (visionOS 2.0+)

Spatially detect and decode barcodes/QR codes with 3D position information. Supports 25 symbologies (1D, 2D, GS1).

**Required entitlement:** `com.apple.developer.arkit.barcode-detection.allow`
**Required context:** Must run inside an ImmersiveSpace

Key types: `BarcodeDetectionProvider`, `BarcodeAnchor`. See api-reference.md for symbology list and examples.md for usage.

---

## ObjectTrackingProvider -- Enterprise Parameters (visionOS 2.0+)

Base object tracking needs no enterprise entitlement. Parameter adjustment (detection rate, tracking rate, instance counts) requires enterprise entitlement.

**Entitlement:** `com.apple.developer.arkit.object-tracking-parameter-adjustment.allow`

Key types: `ObjectTrackingProvider`, `TrackingConfiguration`, `ObjectAnchor`, `ReferenceObject`. See api-reference.md for type definitions and examples.md for configuration pattern.

---

## ARKitSession Pattern

Standard pattern: check `isSupported` -> request authorization -> run providers -> process async updates -> monitor session events. See examples.md for the full pattern. Info.plist usage descriptions are mandatory (see api-reference.md for required keys).

---

## Enterprise Deployment

### Custom Apps via Apple Business Manager

1. Build app in App Store Connect, set distribution to **"Private"**
2. Specify **Organization IDs** of target organizations
3. Organizations purchase/assign via Apple Business Manager (business.apple.com)
4. MDM distributes to managed devices
5. Must configure distribution **before** app approval

### In-House Distribution (Enterprise Program)

- Build with enterprise certificate
- Distribute via MDM -- no App Store Review
- App signed with enterprise provisioning profile
- Must be for internal employee use only

See api-reference.md for full MDM capabilities table.

---

## VisionEntitlementServices Framework (WWDC25-223)

Source: [Enterprise APIs for visionOS](https://developer.apple.com/videos/play/wwdc2025/223/)

Simplifies license management. License files now accessible in Apple Developer account, renewals auto-pushed OTA. Use `EnterpriseLicenseDetails.shared` to check license status and entitlement approval at runtime. See examples.md for usage.

---

## SharedCoordinateSpaceProvider (WWDC25-223)

Custom shared coordinate spaces via ARKit for enterprise apps. Alternative to SharePlay-based sharing when you need custom networking.

**Required entitlement:** `com.apple.developer.arkit.shared-coordinate-space.allow`

**Key concepts:**
- Pull-based: call `nextCoordinateSpaceData()` to get local data for broadcast
- Push-based: call `push(data:)` when receiving from other participant
- Each incoming data tagged with sender's `participantID`
- `eventUpdates` async sequence for lifecycle events
- Works with any networking layer (your choice)

See examples.md for complete implementation.

---

## Content Capture Protection (WWDC25-223)

Prevent sensitive content from appearing in screen captures, recordings, mirroring, or SharePlay.

**Required entitlement:** `com.apple.developer.protected-content`

- Apply `.contentCaptureProtected()` modifier to any SwiftUI view
- Works on both 2D SwiftUI views and 3D RealityKit scenes
- Content remains visible to the wearer
- System automatically obscures in any capture/share attempt
- Can integrate with Optic ID or corporate SSO authentication flows

See examples.md for usage.

---

## Window Follow Mode (WWDC25-223)

Windows follow the user as they move through physical space.

**Required entitlement:** `com.apple.developer.window-body-follow`

- Once granted, behavior enabled for **any window** on the device in all apps
- User activates per-window: click and hold window close control -> "Start Follow Mode"
- Useful for dashboards, instructions, or reference material during mobile tasks

---

## Camera Region APIs (WWDC25-223)

Select a specific area in the real-world view and provide a dedicated, magnified video feed. Two approaches:

- **CameraRegionView** (VisionKit, SwiftUI): High-level view using window position for region. Must live in its own WindowGroup.
- **CameraRegionProvider** (ARKit, low-level): Fine-grained control with anchors for 3D object association.

Enhancement options: Stabilization (higher frame rate) or Contrast & Vibrancy Enhancement (lower frame rate, includes stabilization + brightness/color optimization). See api-reference.md for enhancement table and examples.md for both approaches.

**Guidelines:**
- CameraRegionView can be zoomed/panned with standard SwiftUI techniques
- Larger regions = more memory/processing impact
- Aim for <= 1/6 of overall visible area for CameraRegionAnchors
- Virtual camera doesn't need to be in a visionOS window

---

## Expanded Camera Access (WWDC25-223)

CameraFrameProvider now supports:
- Individual **left or right** camera access
- **Both cameras** for stereo processing and analysis
- Works in **both Immersive Space and Shared Space** (previously Immersive only)

---

## Wider API Access (WWDC25-223)

These APIs **no longer require enterprise entitlements** in latest visionOS:
- **UVC Device Access** (USB Video Class via Developer Strap) -- now available to all developers
- **Neural Engine** (CoreML) -- now available to all developers

---

## Command-Line Object Tracking Training (WWDC25-223)

Train object tracking models from terminal. See examples.md for the CLI command. Same controls as CreateML app. Enables CI/CD integration for object tracking assets.

---

## High Performance Mode

Requires: `com.apple.developer.app-compute-category = ["high"]`. Grants increased CPU/GPU headroom for compute-intensive tasks. Use VisionEntitlementServices to verify before intensive tasks.

---

## Critical Rules

1. **Enterprise entitlements require .license file** -- add to both project AND target in Xcode
2. **License files expire** -- plan for renewal process
3. **CameraFrameProvider and BarcodeDetectionProvider require ImmersiveSpace** -- cannot run in windows/volumes
4. **Always check `isSupported`** before creating providers
5. **Always request authorization** before running providers
6. **`pixelBuffer` is deprecated** on CameraFrame.Sample -- use `buffer` (CVReadOnlyPixelBuffer)
7. **TrackingConfiguration has no effect** without the parameter adjustment entitlement
8. **Enterprise apps must be for business use** -- Apple rejects consumer app requests
9. **Info.plist usage descriptions are mandatory** for camera/world/hand access
10. **Test on physical device** -- enterprise features are not available in Simulator
