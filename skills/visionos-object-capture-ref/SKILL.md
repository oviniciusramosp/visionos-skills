---
name: visionos-object-capture-ref
description: >
  Complete reference for RealityKit Object Capture and photogrammetry.
  Covers PhotogrammetrySession (creating 3D models from photos),
  ObjectCaptureSession (guided image capture on iOS),
  ObjectCaptureView (SwiftUI capture UI), ObjectCapturePointCloudView,
  photograph requirements, iOS scanning workflows, command-line processing,
  USDZ output, detail levels, mesh decimation.
  Activate when implementing 3D scanning, photogrammetry, object capture,
  or creating USDZ models from photographs.
user-invocable: true
---

# RealityKit Object Capture Reference

## Overview

Object Capture uses photogrammetry to create 3D models from a series of overlapping photographs. The system analyzes images taken from multiple angles, matches visual landmarks across them, and produces textured 3D meshes as USDZ or OBJ output.

**Availability:** iOS 17.0+, iPadOS 17.0+, macOS 12.0+, Mac Catalyst 15.0+

## Two-Phase Workflow

### Phase 1: Capture (iOS/iPadOS)
Use `ObjectCaptureSession` + `ObjectCaptureView` on devices with LiDAR + A14 Bionic or later.
The session guides the user around the object, auto-captures images with depth data, and saves them to a directory.

### Phase 2: Process (macOS or iOS)
Use `PhotogrammetrySession` to reconstruct a 3D model from the captured images.
- **macOS**: Supports all detail levels (preview, reduced, medium, full, raw, custom). Requires GPU with 4+ GB VRAM and ray tracing.
- **iOS**: Only `.reduced` detail level is supported for on-device reconstruction.

## Core Components

| Component | Type | Purpose |
|-----------|------|---------|
| `PhotogrammetrySession` | class | Processes images into 3D models |
| `ObjectCaptureSession` | class | Manages guided image capture on iOS |
| `ObjectCaptureView` | struct (SwiftUI) | UI that guides user through capture |
| `ObjectCapturePointCloudView` | struct (SwiftUI) | Renders point cloud for review |
| `PhotogrammetrySample` | struct | One image + metadata container |

## Capture Session Lifecycle

```
initializing -> ready -> detecting -> capturing -> finishing -> completed
                                                 \-> failed(Error)
```

### States
- **initializing**: Camera feed starting up
- **ready**: Ready to begin; call `startDetecting()`
- **detecting**: Bounding box detection/manipulation; call `startCapturing()` to proceed
- **capturing**: Auto-capture in progress; images are being taken
- **finishing**: Saving outstanding data
- **completed**: Safe to tear down session; images ready for reconstruction
- **failed(Error)**: Unrecoverable error

## Detail Levels

| Level | Triangles | File Size | Texture | Maps | Platform |
|-------|-----------|-----------|---------|------|----------|
| `.preview` | <25k | ~5 MB | 1024x1024 | diffuse, normal, AO | macOS |
| `.reduced` | <50k | ~10 MB | 2048x2048 | diffuse, normal, AO | iOS + macOS |
| `.medium` | <100k | ~30 MB | 4096x4096 | diffuse, normal, AO | macOS |
| `.full` | <250k | ~100 MB | 8192x8192 | diffuse, normal, AO, roughness, displacement | macOS |
| `.raw` | <30M | varies | 8192x8192 (x16) | diffuse only (not for AR) | macOS |
| `.custom` | configurable | varies | configurable | configurable | macOS |

## Critical Rules

1. **Always check `PhotogrammetrySession.isSupported`** before creating a session.
2. **Always check `ObjectCaptureSession.isSupported`** before starting capture on iOS.
3. **iOS on-device reconstruction only supports `.reduced`** detail level.
4. **Use `for try await` on `session.outputs`** to receive status updates (AsyncSequence).
5. **Call `session.process(requests:)`** after setting up the output listener.
6. **ObjectCaptureSession requires LiDAR** and A14 Bionic or later.
7. **Checkpoint directories** must be empty and writable.
8. **Handle all Output cases** including `.invalidSample`, `.skippedSample`, and `.automaticDownsampling`.
9. **For feature-poor objects**, set `config.featureSensitivity = .high`.
10. **For sequential photos** (e.g., turntable), set `config.sampleOrdering = .sequential`.

## Feedback Handling (ObjectCaptureSession)

Monitor `session.feedback` to guide users:
- `environmentLowLight` / `environmentTooDark` -- Increase lighting
- `movingTooFast` -- Slow down movement
- `objectTooClose` / `objectTooFar` -- Adjust distance
- `outOfFieldOfView` -- Point camera at object
- `overCapturing` -- Exceeded max images for on-device reconstruction
- `objectNotFlippable` -- Do multiple height passes instead of flipping
- `objectNotDetected` -- Manual bounding box selection needed

## Photograph Requirements

- Overlapping images from multiple angles (full coverage)
- Well-lit, consistent lighting (avoid harsh shadows)
- Sharp focus, no motion blur
- Textured surfaces work best (featureless surfaces are difficult)
- For turntable captures, use `sampleOrdering = .sequential`

## Output Formats

- **USDZ**: Default output for AR/RealityKit use via `.modelFile(url:detail:geometry:)`
- **OBJ**: Output to a folder URL instead of a file URL
- **ModelEntity**: In-memory via `.modelEntity(detail:geometry:)` for immediate display
- **PointCloud**: Raw point data via `.pointCloud` request
- **Bounds**: Bounding box via `.bounds` request
- **Poses**: Camera poses via `.poses` request

## Related Files

- [examples.md](./examples.md) -- All code examples
- [api-reference.md](./api-reference.md) -- Complete API signatures

## Source URLs

- https://developer.apple.com/documentation/realitykit/realitykit-object-capture
- https://developer.apple.com/documentation/realitykit/creating-3d-objects-from-photographs
- https://developer.apple.com/documentation/realitykit/scanning-objects-using-object-capture
- https://developer.apple.com/documentation/realitykit/photogrammetrysession
- https://developer.apple.com/documentation/realitykit/objectcapturesession
- https://developer.apple.com/documentation/realitykit/objectcaptureview
- https://developer.apple.com/documentation/realitykit/objectcapturepointcloudview
