---
name: visionos-spatial-audio-ref
description: "Reference -- Complete visionOS Spatial Audio API reference including RealityKit audio (SpatialAudioComponent, AmbientAudioComponent, ChannelAudioComponent), AudioFileResource/AudioFileGroupResource, AudioPlaybackController (play/pause/stop/fade), directivity (.beam focus), distance attenuation (.rolloff factor), AudioMixGroupsComponent (visionOS 2+), ReverbComponent presets, real-time AudioGeneratorController, PHASE framework (PHASEEngine, PHASESource, PHASEListener, PHASEOccluder, mixer definitions, control nodes), AVFoundation spatial audio (AVAudioEnvironmentNode), synchronized audio via SharePlay (visionOS 26), SpatialAudioExperience API (visionOS 26, per-window/volume spatialization, move sounds between scenes), ASAF production pipeline (Apple Spatial Audio Format, head-tracked vs head-locked audio, equirectangular sound placement, DaVinci Resolve Fairlight workflow, AI IntelliTrack automatic panning, up-rezzing ambisonics), immersive sound design patterns (full-frame coverage, absence detection, naturalistic randomization, layered sources). Use when implementing spatial audio, 3D sound positioning, audio mix groups, reverb, or PHASE-based audio on visionOS."
---

# visionOS Spatial Audio API Reference

Complete reference for spatial audio on visionOS covering RealityKit audio, PHASE framework, AVFoundation, and platform-specific APIs.

---

## 10. Reality Composer Pro Audio

### Three Audio Source Types

Configure audio sources visually in Reality Composer Pro.

| Source Type | Component Added | Description |
|------------|-----------------|-------------|
| Spatial | `SpatialAudioComponent` | 3D positioned sound. Volume/direction changes based on listener position. |
| Ambient | `AmbientAudioComponent` | Surrounds the listener. No directionality. |
| Channel | `ChannelAudioComponent` | Direct output to specific channels. No spatialization. |

### Setting Up Audio in Reality Composer Pro

1. **Add Audio File**: Drag audio files (.wav, .mp3, .m4a, .aiff) into the project navigator.
2. **Create Audio Source Entity**: Add an empty entity, then add an audio component (Spatial, Ambient, or Channel) via the inspector.
3. **Assign Audio File**: In the audio component inspector, select the audio file resource.
4. **Configure Properties**: Set gain, directivity (spatial only), distance attenuation, reverb level, and looping behavior.
5. **Position Entity**: Place the entity in the scene (spatial sources only).

### Audio File Groups in Reality Composer Pro

1. Select multiple audio files in the project navigator.
2. Right-click and choose "Create Audio File Group".
3. Assign the group to an audio source entity.
4. At runtime, `playAudio` picks a random file from the group on each call.

### Preview Audio in Reality Composer Pro

- Press the Play button in the viewport to preview audio spatialization.
- Move the preview camera to test distance attenuation and directivity.
- Audio file groups play random variations on each preview cycle.

---

## 14. Design Guidelines

### Spatial Audio Best Practices

| Guideline | Recommendation |
|-----------|----------------|
| **Source placement** | Position audio sources at the entity they represent. Sound should come from where the user expects. |
| **Distance attenuation** | Use `.rolloff(factor: 1.0)` for realistic environments. Increase factor for small-scale scenes, decrease for large open areas. |
| **Directivity** | Use `.beam(focus:)` for sounds that should be directional (speakers, voice from a character). Use `.omnidirectional` for environmental sounds. |
| **Ambient vs. Spatial** | Use `AmbientAudioComponent` for background atmosphere. Use `SpatialAudioComponent` for discrete sound sources. |
| **Reverb** | Match `ReverbComponent` preset to the virtual environment. A cave scene should use `.largeHall` or `.cathedral`, not `.smallRoom`. |
| **Loudness calibration** | Use `.absolute(dBSPL:)` calibration for sounds with real-world reference loudness (conversation ~60 dB SPL, traffic ~80 dB SPL). |
| **Mix groups** | Group sounds by category (Music, SFX, Dialogue, Ambience) and expose volume controls to the user. |
| **Looping** | Set `shouldLoop: true` for continuous sounds (engines, wind, music). Use one-shot for events (impacts, notifications). |
| **File format** | Use uncompressed WAV/AIFF for short SFX (low latency). Use compressed MP3/AAC with `.stream` loading for long music. |
| **Channel count** | Use mono audio files for spatial sources (system handles spatialization). Use stereo for channel/ambient sources. |
| **Performance** | Limit simultaneous spatial sources. Use `AudioMixGroup` to mute categories not needed. Prefer `.preload` only for frequently-used short clips. |
| **Occlusion** | Use PHASE framework if you need geometry-aware sound occlusion. RealityKit spatial audio does not model physical occlusion. |

### Volume Reference Levels (dB SPL)

| Sound Type | Calibration Level |
|-----------|-------------------|
| Whisper | ~30 dB SPL |
| Normal conversation | ~60 dB SPL |
| Busy traffic | ~80 dB SPL |
| Concert | ~100 dB SPL |
| UI feedback | ~50 dB SPL |
| Ambient nature | ~40-50 dB SPL |

---


---

## 15. ASAF Production Pipeline for Apple Immersive Video (Meet with Apple 236)

Source: [Hands-on experience with Spatial Audio for Apple Immersive Video](https://developer.apple.com/videos/play/meet-with-apple/236/)

### 15.1 ASAF Audio Concepts

**Apple Spatial Audio Format (ASAF)** is the audio delivery format for Apple Immersive Video.

| Audio Type | Behavior | Use Case |
|------------|----------|----------|
| **Head-tracked** | Sound fixed in space relative to environment | Default for ASAF objects; environmental sounds, dialogue |
| **Head-locked** | Standard stereo, moves with viewer's head | Voiceover, narration, score/music (unless from scene element) |

### 15.2 Equirectangular Sound Placement

- Lens-space video unwrapped to equirectangular in 2:1 container
- 90-degree grid sections: center to first grid = front half; edges (including black regions) = back half
- Sounds can be placed **behind the viewer** in the black side regions
- Ambisonics heat maps provide visual confirmation of sound direction

### 15.3 DaVinci Resolve Fairlight Workflow

**Setup:**
1. DaVinci Resolve **Studio** (paid) required
2. Preferences > Video and Audio I/O > Enable **Apple Spatial Audio**
3. Fairlight menu > Bus format > "Ambisonics for Apple Immersive (third order scenes)"

**ASAF Master Bus:**
- Targets 7.1.4 speaker system or binaural for Vision Pro
- Monitoring formats (switchable dynamically): Binaural, Stereo, Third-order ambisonics, Speaker-optimized

**Head-Locking Setup:**
1. Bus track to ASAF output (makes it an object)
2. Select track → Inspector → ASAF Object Control
3. Toggle **Headlock** on
4. Must be in binaural mode for head tracking to work

**AI IntelliTrack:** Automatic spatial panning for moving objects. Tracks azimuth + elevation. Handles object occlusion (e.g., car going behind a wall). Same technology as VFX/color tracking.

**Up-rezzing Ambisonics:** First-order ambisonic recordings placed on third-order ambisonic tracks gain more spatial precision.

**Delivery:**
- Vision Pro Review — direct playback
- Create Bundle — master file
- Master Audio File — 32-bit (sent to Apple)

## 16. Immersive Sound Design Patterns (Meet with Apple 219)

Source: [Design immersive and interactive experiences](https://developer.apple.com/videos/play/meet-with-apple/219/)

### 16.1 Design Principles

- **Cover the full visual frame**: Viewers see only a portion at any time — sound must fill all pockets of interest
- **Absence breaks immersion**: If viewer looks at something visually interesting and hears nothing, the experience fails
- **Randomize for naturalism**: Vary sound location and timing to avoid repetitive patterns
- **Layer sources**: Combine spatial audio sources (positioned sounds) with ambient surround mix (looped continuously)

### 16.2 Sound Layering Pattern (Mount Hood Environment)

| Layer | Type | Positioning |
|-------|------|-------------|
| Ambient surround | Looped mix | Continuous 360° background |
| Spatial sources | Individual sounds | Placed at specific coordinates (e.g., birds in canopy) |
| Volume adjustments | Distance simulation | Decibel changes for perceived distance |
| Randomization | Naturalism | Varied location/timing per playback |

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
