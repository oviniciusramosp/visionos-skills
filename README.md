# visionOS Claude Code Skills

A comprehensive collection of **31 Claude Code skills** for visionOS and RealityKit development. Each skill provides structured reference material, Swift code examples, and API documentation that Claude Code can automatically activate during relevant conversations.

## Stats

- **31** specialized skills
- **93** markdown files (SKILL.md + examples.md + api-reference.md)
- **~1,285 KB** of reference content
- **~1,486** Swift code examples

## Installation

Clone this repo into your Claude Code skills directory:

```bash
# Global installation (all projects)
git clone https://github.com/oviniciusramosp/visionos-skills.git /tmp/visionos-skills
cp -r /tmp/visionos-skills/skills/* ~/.claude/skills/

# Per-project installation
git clone https://github.com/oviniciusramosp/visionos-skills.git /tmp/visionos-skills
cp -r /tmp/visionos-skills/skills/* .claude/skills/
```

Claude Code will automatically detect and activate relevant skills based on conversation context.

## Skills Catalog

### Core Frameworks

| Skill | Description |
|-------|-------------|
| `visionos-spatial` | Spatial computing fundamentals — windows, volumes, immersive spaces |
| `visionos-swiftui-ref` | SwiftUI adaptations for visionOS — Model3D, RealityView, ornaments |
| `visionos-ecs-systems-ref` | Entity-Component-System architecture, transforms, coordinate spaces |
| `visionos-realitykit-animation-physics-ref` | Animation timeline, physics simulation, collision proxy patterns |
| `visionos-materials-ref` | ShaderGraph, PhysicallyBasedMaterial, custom materials |

### Interaction & Input

| Skill | Description |
|-------|-------------|
| `visionos-gestures-input-ref` | Spatial gestures — tap, drag, rotate, magnify, custom gestures |
| `visionos-hover-effects-ref` | Hover effects and visual feedback for gaze interaction |
| `visionos-accessibility-ref` | Accessibility patterns — VoiceOver, Switch Control, Pointer |

### Spatial Features

| Skill | Description |
|-------|-------------|
| `visionos-arkit-ref` | ARKit — hand tracking, plane detection, world/room tracking |
| `visionos-immersion-ref` | Immersion styles — mixed, progressive, full, passthrough |
| `visionos-volumes-ref` | Volumetric windows — sizing, positioning, content layout |
| `visionos-compositor-ref` | Compositor services — metal rendering, passthrough, foveation |

### Visual & Audio

| Skill | Description |
|-------|-------------|
| `visionos-lights-cameras-ref` | Lights (point/spot/directional), cameras, shadows, IBL |
| `visionos-mesh-textures-ref` | LowLevelMesh, LowLevelTexture, procedural geometry |
| `visionos-post-processing-ref` | Post-processing effects — Core Image, MPS, Metal compute |
| `visionos-spatial-audio-ref` | Spatial audio — PHASE, ambient audio, reverb zones |
| `visionos-water-effects-ref` | Water surface simulation and material effects |
| `visionos-view-attachments-ref` | ViewAttachmentEntity — SwiftUI views in 3D space |

### Media & Content

| Skill | Description |
|-------|-------------|
| `visionos-media-ref` | Spatial video/photo, stereoscopic content, media playback |
| `visionos-object-capture-ref` | Photogrammetry — PhotogrammetrySession, ObjectCaptureSession |
| `visionos-reality-composer-pro-ref` | Reality Composer Pro workflows, USDZ, scene composition |

### Multiplayer & Sharing

| Skill | Description |
|-------|-------------|
| `visionos-shareplay-ref` | SharePlay — GroupActivity, spatial persona, shared context |
| `visionos-multiplayer-ref` | Multiplayer sync — SynchronizationComponent, networking |

### App Architecture

| Skill | Description |
|-------|-------------|
| `visionos-app-lifecycle-ref` | App lifecycle — windows, spaces, scene restoration |
| `visionos-scene-persistence-ref` | Scene persistence and world anchor saving |
| `visionos-performance-ref` | Performance optimization — 90Hz, draw calls, profiling |

### Specialized

| Skill | Description |
|-------|-------------|
| `visionos-tabletopkit-ref` | TabletopKit — board games, spatial card games |
| `visionos-game-patterns-ref` | Game development patterns for visionOS |
| `visionos-enterprise-ref` | Enterprise APIs — barcode scanning, object tracking |
| `visionos-unity-polyspatial-ref` | Unity PolySpatial integration for visionOS |
| `visionos-widgets-ref` | Spatial widgets and Live Activities |

## Skill Structure

Each skill follows a consistent 3-file pattern:

```
skills/<skill-name>/
  SKILL.md           # Overview, key concepts, critical rules, decision trees
  examples.md        # Complete Swift code examples with context
  api-reference.md   # API signatures, property tables, enum values
```

## Sources

All content is derived from official Apple documentation:
- [Apple Developer Documentation — RealityKit](https://developer.apple.com/documentation/realitykit)
- [Apple Developer Documentation — visionOS](https://developer.apple.com/documentation/visionos)
- WWDC sessions and sample code

## License

MIT
