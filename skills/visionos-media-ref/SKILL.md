---
name: visionos-media-ref
description: >
  API reference for Apple Spatial Media on visionOS -- spatial video/photo playback, MV-HEVC,
  Apple Immersive Video (AIVU, VenueDescriptor, PresentationDescriptor, ImmersiveCamera,
  AIVUValidator, ASAF Apple Spatial Audio Format, ImmersiveMediaRemotePreview),
  Apple Projected Media Profile (APMP, VEXU box, projection kinds, equirectangular,
  halfEquirectangular, parametricImmersive, ParametricImmersiveAssetInfo, avconvert,
  spherical metadata conversion, CMTaggedDynamicBuffer stereoscopic editing),
  ImmersiveMediaSupport framework, Apple Positional Audio Codec (APAC, ambisonics),
  ELPD lens calibration, AIV foveation, PPD acuity metrics, .ivue delivery format,
  production vs delivery pipelines,
  RealityKit VideoPlayerComponent (spatial mode, progressive immersion, high motion detection),
  AVKit/AVFoundation (AVExperienceController, AVAssetPlaybackAssistant),
  Quick Look for spatial content, Destination Video pattern,
  stereoscopic image display via CameraIndexSwitch ShaderGraphMaterial,
  spatial photo (ImagePresentationComponent, Spatial3DImage),
  per-frame dynamic mask, multi-view video, HLS streaming for immersive content,
  AVExperienceController (expanded/immersive transitions, automaticTransitionToImmersive),
  VideoPlayerComponent immersive viewing modes (portal/progressive/full),
  comfort mitigation (VideoComfortMitigationDidOccur, reduceImmersion),
  ModelSortGroupComponent planarUIPlacement, spatial video portal/immersive rendering,
  Quick Look PreviewApplication/QLPreviewController immersive support,
  AIV production guidelines (camera setup, framing, talent direction),
  post-production pipeline (z-space editorial, dip-to-black transitions, denoising, idealized reality color grading),
  DaVinci Resolve Fusion VFX tools (Immersive Patcher, Panomap, NuEye, Disparity Generator, Spherical Stabilizer),
  ASAF spatial audio pipeline (head-tracked vs head-locked, AI IntelliTrack, Fairlight workflow),
  AVPlayerViewController visionOS properties (AVExperienceController, trimming, groupExperienceCoordinator),
  DockingRegionComponent (video docking region, 2.4:1 aspect, immersive environments),
  video reflections (Reflection Specular/Diffuse ShaderGraph nodes, Destination Video pattern).
  Use when building spatial media features for Apple Vision Pro.
user-invocable: true
---

# visionOS Spatial Media API Reference

Comprehensive reference for spatial media playback, capture, and processing APIs on visionOS (visionOS 1.0 through visionOS 26).

---

## 2. Apple Immersive Video

### 2.1 Overview

Apple Immersive Video is Apple's highest-fidelity immersive format. Specifications:
- **Resolution:** 4320 x 4320 per eye (stereoscopic)
- **Frame rate:** 90 fps
- **Color space:** P3-D65-PQ (HDR)
- **Codec:** MV-HEVC
- **Delivery:** HLS (HTTP Live Streaming)
- **Projection:** 180-degree field captured by custom camera rigs

Apple Immersive Video is supported for expanded and immersive playback, but **not** for embedded inline playback.

### 2.2 Apple Projected Media Profile (APMP) -- visionOS 26

APMP is a new metadata profile introduced in visionOS 26 that enables signaling of non-rectilinear video projections. It is stored in the **Video Extended Usage (vexu)** box in QuickTime/MP4 files.

#### Supported Projection Types

| Projection | Use Case | Description |
|---|---|---|
| **Half-equirectangular** | 180-degree video | Standard VR180 mapping |
| **Equirectangular** | 360-degree video | Full sphere mapping (new in visionOS 26) |
| **Parametric Immersive** | Wide FOV video | Camera/lens-specific projection for fisheye and wide-angle lenses |

#### VEXU Box Structure

The `vexu` box in ISOBMFF/QuickTime contains:
- **Projection box** -- signals the projection type (equirectangular, half-equirectangular, or parametric)
- **Lens parameters** -- describes how the lens maps the real world onto image pixels
- **View packing** -- specifies how left/right views are arranged (side-by-side, top-bottom, etc.)

#### Converting Legacy Content with avconvert (macOS 26)

```bash
# Convert 180-degree side-by-side to APMP
avconvert --source input_180_sbs.mp4 \
          --output output_apmp.mov \
          --preset PresetAPMP180StereoSideBySide

# Convert 360-degree equirectangular to APMP
avconvert --source input_360.mp4 \
          --output output_apmp.mov \
          --preset PresetAPMP360Mono
```

The `avconvert` command-line tool on macOS 26 was updated to convert legacy 180-degree and 360-degree content to the Apple Projected Media Profile format.

### 2.3 180-Degree Video Playback

Standard VR180 format. Uses half-equirectangular projection. Supported via APMP in visionOS 26 across all media frameworks.

### 2.4 360-Degree Video Playback (visionOS 26)

New in visionOS 26. Uses equirectangular projection. Full sphere video playback is now supported through APMP.

### 2.5 Wide FOV Video

Uses parametric immersive projection. APMP defines lens parameters that camera/lens manufacturers can tailor to describe a wide variety of wide-angle and fisheye lenses and how they map the real world onto pixels.

### 2.6 Playback Framework Support (visionOS 26)

All APMP content is supported across these frameworks:

| Framework | Support |
|---|---|
| **Quick Look** | Automatic support via PreviewApplication |
| **AVKit** | AVPlayerViewController with full controls |
| **RealityKit** | VideoPlayerComponent with immersive modes |
| **Safari / WebKit** | Web-based playback |

### 2.7 Progressive Immersive Mode (visionOS 26)

Progressive immersive mode allows users to control the immersion level using the Digital Crown, transitioning smoothly from a portal view to full immersion.

```swift
import SwiftUI
import RealityKit

@main
struct ImmersiveVideoApp: App {
    var body: some Scene {
        ImmersiveSpace {
            RealityView { content in
                let entity = Entity()
                let player = AVPlayer(url: immersiveVideoURL)

                var component = VideoPlayerComponent(avPlayer: player)
                component.desiredImmersiveViewingMode = .progressive
                entity.components.set(component)
                content.add(entity)

                player.play()
            }
        }
        .immersionStyle(selection: .constant(.progressive), in: .progressive)
    }
}
```

**Immersive viewing modes for APMP/Apple Immersive Video:**

| Mode | Description | Digital Crown |
|---|---|---|
| `.portal` | Windowed portal presentation | No |
| `.progressive` (new) | User-adjustable immersion level | Yes -- dials immersion |
| `.full` | Fully immersive, replaces surroundings | No |

At 100% immersion, progressive mode is equivalent to full immersive viewing mode.

### 2.8 AIV Production Format Details (Meet with Apple 222)

Source: [Meet the Apple Immersive Video format](https://developer.apple.com/videos/play/meet-with-apple/222/)

#### Core Pillars
1. **Fidelity of Presence** — benchmarked against 20/20 human vision (60 PPD)
2. **Peripheral FOV** — 180-230 degrees for viewer comfort
3. **Dynamic Bespoke Projection** — each clip carries unique lens metadata (no lat-long conversion)
4. **World Scale** — preserves innate distance perception, no warping/stitching

#### Technical Specifications

| Aspect | Value |
|--------|-------|
| Capture Resolution | 7200 x 7200 per eye (minimum) |
| Delivery Resolution | 4320 x 4320 per eye |
| Frame Rate | 90 fps |
| Minimum Camera Acuity | 40 PPD |
| Pixel Increase vs 4K | 44x |
| Production Codec | ProRes (uncompressed or Raw) |
| Delivery Codec | MV-HEVC |
| Audio Codec | APAC (Apple Positional Audio Codec) |
| Container | QuickTime / MOV |

#### ELPD (Immersive Lens Processing Data)

JSON file (~50 kB) containing per-serial-number lens calibration data ("optical fingerprint"). Each AIV-enabled camera lens is individually profiled at the manufacturer's facility. For CG rendering, a specific ILP parametrically defines the AIV projection.

#### AIV Foveation

Per-clip calibrated imaging technique that preserves essential visual data while reducing image sizes for encoding. NOT one-size-fits-all — user/developer-tuned foveation patterns per clip balance acuity vs. pixel preservation.

#### File Structure

**Production (.mov):** ProRes tracks + individual video/audio tracks + per-frame metadata + USDZ assets, all in a single QuickTime file (no sidecars).

**Delivery (.ivue):**
1. MV video track (MV-HEVC, left/right views)
2. APAC audio tracks (spatial audio)
3. Presentation track (timed metadata: calibration, transitions, real-time effects)
4. Amy file (camera calibrations, edge blends, backgrounds, experience metadata)

#### Acuity as Resolution Metric

Traditional "K value" (4K, 8K) is not useful for AIV — it only describes pixels in a container. AIV uses **PPD (pixels per degree)** with 60 PPD = 20/20 vision. A 180° lens on 8K camera yields only ~24 PPD (~20/65 vision), which is why AIV cameras require minimum 40 PPD.

#### Best Practices
- Do NOT convert AIV into lat-long projection — destroys bespoke projection
- Do NOT downscale source media before final delivery encoding
- Avoid excessive ISO — use noise reduction for encoder efficiency
- Use AI-assisted edge detail enhancement for low-bitrate streaming

---

## 3. AIV Production & Post-Production Pipeline

### 3.1 Unscripted Production Guidelines (Meet with Apple 232)

Source: [The Power of Simplicity: Lessons from unscripted Apple Immersive titles](https://developer.apple.com/videos/play/meet-with-apple/232/)

**Camera Setup:**
- Comfortable distance: ~6 feet from subject; intimate: ~4 feet
- Tripod height: 50-60 inches (collarbone height); height is a creative tool
- Tripod legs must face battery pack to avoid appearing in stereo capture
- 180-degree FOV: 9-3 horizontal + above/below 12-6

**Framing & Depth:**
- Rule of thirds doesn't directly translate — depth (third dimension) changes everything
- Must manage foreground, mid-ground, and background
- Objects at frame edges risk breaking stereo and intruding into viewer's personal space

**Talent Direction:**
- Full-body framing (every detail visible)
- Longer shots than traditional 2D (no cutting between angles)
- Less direction needed; strong trust relationship essential

### 3.2 Post-Production Workflow (Meet with Apple 233)

Source: [Preserving Presence for Apple Immersive Video: Learnings from Post Production](https://developer.apple.com/videos/play/meet-with-apple/233/)

**Core Principle:** "The viewer feels like they're really there. In post, it's our job to protect that."

**Dailies Review:**
- Review in Vision Pro using DaVinci Resolve live preview (works with raw media)
- 180 degrees is a large canvas — small issues can hide; review both on monitor and in Vision Pro
- Lens flares: if present in both eyes, can feel "comfortable and real"

**Z-Space Editorial:**
- Hard cuts between shots at different depths can be disorienting or cause cross-eyed discomfort
- **Dip to black** transition: acts like a "blink" — resets depth cues, leads viewers back toward center

**Title Graphics:**
- Titles exist in 3D space — "no such thing as an overlay because everything occupies a place in the world"
- Must be placed in open spots (e.g., open area in a canyon) — cannot overlay on geometry
- 2D design tricks (bevels, drop shadows, fake depth) are noticeable in real 3D

**Denoising:**
- Noise is different in each eye, causing depth perception issues
- Denoising improves compression quality downstream
- Compression artifacts differ between eyes, causing discomfort

**Color Grading:**
- Philosophy: **"idealized reality"** — the best version of what it could have been
- Pushing beyond authentic colors breaks the illusion
- Must grade for the experience of being inside the image, not on a flat monitor
- DaVinci Resolve live preview to Vision Pro is essential

### 3.3 VFX Pipeline — DaVinci Resolve/Fusion (Meet with Apple 235)

Source: [Hands-on experience with visual effects for Apple Immersive Video](https://developer.apple.com/videos/play/meet-with-apple/235/)

**Why immersive VFX is harder:** Two lenses (stereoscopic), 90 fps, 8K per eye resolution.

**Key Fusion Tools (VR section):**

| Tool | Function |
|------|----------|
| **Immersive Patcher** | Undistort (lens→rectilinear) / Distort (rectilinear→lens); adjustable angle of view; ingests ILPD metadata |
| **Panomap** | Format converter between immersive, lat-long, VR180, equirectangular spaces |
| **Spherical Stabilizer** | Camera shake stabilization in lat-long space |
| **Combiner Node** | Merges L/R eye pipes (Horizontal or Layers mode) |
| **Disparity Generator** | Generates depth disparity between left/right eyes |
| **NuEye** | Stereoscopic remapping: remaps pixels between eyes using disparity data |
| **Clean Plate** | Fills gaps in disparity channel data |

**VFX Pull (Handoff to External VFX House):**
- Color Space Transform: Blackmagic Design Wide Gamut Gen 4-5 → ACES AP0, Linear gamma
- Edge Mask Removal: 3D > Edge Blend > None
- Export: EXR, RGB half, ZIP compression (lossless)
- ILPD metadata preserved through entire pipeline

**Stabilization Workflow:**
1. Resize to 1K for faster processing
2. Panomap: convert immersive → lat-long
3. Spherical Stabilizer (strength = 1.0)
4. Track forward
5. Remove resize for full-resolution output

### 3.4 Spatial Audio Production — ASAF Pipeline (Meet with Apple 236)

Source: [Hands-on experience with Spatial Audio for Apple Immersive Video](https://developer.apple.com/videos/play/meet-with-apple/236/)

**Head-Tracked vs Head-Locked Audio:**

| Type | Behavior | Use Case |
|------|----------|----------|
| **Head-tracked** | Sound fixed in space relative to environment | Default for ASAF objects; environmental sounds |
| **Head-locked** | Standard stereo, moves with viewer's head | Voiceover, narration, score/music |

**DaVinci Resolve Fairlight — ASAF Workflow:**
- ASAF Master Bus → targets 7.1.4 speaker system or binaural for Vision Pro
- Monitoring formats: Binaural, Stereo, Third-order ambisonics, Speaker-optimized
- Enable: Fairlight menu > Bus format > "Ambisonics for Apple Immersive (third order scenes)"
- Head-lock: Bus track to ASAF output → Inspector → ASAF Object Control → toggle Headlock

**AI IntelliTrack:** Automatic spatial panning that tracks moving objects (azimuth + elevation). Handles object occlusion.

**Up-rezzing Ambisonics:** First-order recordings placed on third-order ambisonic tracks gain more spatial precision.

**Delivery:**
- DaVinci Resolve Studio (paid) required
- Enable Apple Spatial Audio in Preferences > Video and Audio I/O
- Deliver Page: Vision Pro Review, Create Bundle, or Master Audio File (32-bit)

---

## 4. Video Playback & Docking in Immersive Environments

### 4.1 AVPlayerViewController on visionOS

Source: [AVPlayerViewController](https://developer.apple.com/documentation/AVKit/AVPlayerViewController)

`AVPlayerViewController` (AVKit) is the standard system player. On visionOS it adds:

| Property | Type | Description |
|----------|------|-------------|
| `experienceController` | `AVExperienceController` | Controls expanded/immersive transitions |
| `groupExperienceCoordinator` | `AVGroupExperienceCoordinator` | SharePlay group viewing coordination |
| `contextualActionsInfoView` | `UIView` | View adjacent to contextual actions |
| `contextualActionsPreviewImage` | `UIImage?` | Image alongside contextual actions |
| `requiresMonoscopicViewingMode` | `Bool` | Restrict to 2D video only |
| `canBeginTrimming` | `Bool` | Whether current media supports trimming |

**Trimming:**
```swift
if playerViewController.canBeginTrimming {
    playerViewController.beginTrimming { success in
        // Handle trim result
    }
}
```

**Important:** Subclassing `AVPlayerViewController` is not supported. It is `@MainActor`.

### 4.2 DockingRegionComponent (visionOS 2.0+)

Source: [DockingRegionComponent](https://developer.apple.com/documentation/RealityKit/DockingRegionComponent)

Establishes a fixed area in an immersive environment where the video player window docks. Prevents manual repositioning via pinch-and-drag.

```swift
let entity = Entity()
var dockingRegion = DockingRegionComponent()

// Position in meters within the immersive space
entity.position = [0, 10, -65]

// Fixed 2.4:1 cinematic aspect ratio (height = width / 2.4)
dockingRegion.width = 75
entity.components.set(dockingRegion)
```

**Key details:**
- Fixed **2.4:1** aspect ratio — only set `width`, height is derived
- Entity's `position` defines the docking location in meters
- Reality Composer Pro template: Insert > Environment > Video Dock

### 4.3 Video Reflections in Immersive Environments (visionOS 2.0+)

Source: [Enabling video reflections in an immersive environment](https://developer.apple.com/documentation/visionOS/enabling-video-reflections-in-an-immersive-environment)

Sample: Destination Video

Two types of video reflections on surrounding surfaces:

| Type | ShaderGraph Node | Use Case |
|------|-----------------|----------|
| **Specular** | Reflection Specular (RealityKit) | Glossy surfaces (metals, water, mirrors) |
| **Diffuse** | Reflection Diffuse (RealityKit) | Rough surfaces (concrete, wood floors) |

**Specular Reflection:** Direct mirror-like reflection. System calculates based on viewing angle relative to docking region. Node outputs RGB (reflected color) + Alpha (blend factor).

**Diffuse Reflection:** Softer falloff. Requires:
- **Emitter UV** — samples system-generated emitter texture (low-frequency light/color from video)
- **Attenuation UV** — samples a falloff mask texture (use `.exr` format to reduce banding)

**UV Computation:** Use the **ComputeDiffuseReflectionUVs** Python script (downloadable from Apple) to generate emitter and attenuation UVs for your surface meshes.

**Related WWDC:** 24-10115 "Enhance the immersion of media viewing in custom environments"

---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
