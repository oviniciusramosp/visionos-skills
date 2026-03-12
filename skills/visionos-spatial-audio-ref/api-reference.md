# API Reference

## 4. Audio Components

### SpatialAudioComponent

Configures how an entity emits spatialized audio. Sound is perceived as coming from the entity's position in 3D space.

```swift
var spatial = SpatialAudioComponent()

// Gain
spatial.gain = -6.0  // dB, overall volume offset

// Directivity - controls how sound radiates from the source
spatial.directivity = .beam(focus: 0.5)
// focus: 0.0 = omnidirectional, 1.0 = tight beam forward
// .beam focuses sound along entity's forward (-Z) axis

spatial.directivity = .omnidirectional
// Radiates equally in all directions (default)

// Distance Attenuation - how sound fades with distance
spatial.distanceAttenuation = .rolloff(factor: 1.0)
// factor: 0.0 = no attenuation (constant volume regardless of distance)
//         1.0 = natural inverse distance (realistic, default)
//         2.0 = faster falloff (sounds fade quickly)

spatial.distanceAttenuation = .none
// No distance-based volume change

// Reverb contribution
spatial.reverbLevel = -3.0  // dB, how much this source feeds reverb
// Higher = more reverberant, lower = drier

// Direct path level
spatial.directLevel = 0.0  // dB, direct (non-reverb) signal level

entity.components.set(spatial)
```

**SpatialAudioComponent Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `gain` | `Double` | `0.0` | Volume offset in dB. |
| `directivity` | `Directivity` | `.omnidirectional` | Radiation pattern. `.beam(focus:)` or `.omnidirectional`. |
| `distanceAttenuation` | `DistanceAttenuation` | `.rolloff(factor: 1.0)` | How volume decreases with distance. |
| `reverbLevel` | `Double` | `0.0` | Reverb send level in dB. |
| `directLevel` | `Double` | `0.0` | Direct signal level in dB. |

**Directivity .beam Focus Values:**

| Focus | Behavior |
|-------|----------|
| `0.0` | Omnidirectional (sound equal in all directions) |
| `0.25` | Wide beam, subtle directionality |
| `0.5` | Moderate beam, noticeable forward focus |
| `0.75` | Narrow beam, significantly louder in front |
| `1.0` | Tight beam, sound concentrated along forward axis |

**Distance Attenuation .rolloff Factor Values:**

| Factor | Behavior |
|--------|----------|
| `0.0` | No distance attenuation (constant volume) |
| `0.5` | Gentle rolloff (large environments) |
| `1.0` | Natural inverse distance (realistic, default) |
| `2.0` | Aggressive rolloff (sounds localize tightly) |
| `3.0+` | Very fast falloff (intimate/close-range sounds) |

### AmbientAudioComponent

Audio that surrounds the listener uniformly. Not spatialized to a point -- perceived as coming from everywhere. Ideal for background music, environmental ambience.

```swift
var ambient = AmbientAudioComponent()
ambient.gain = -12.0  // dB

entity.components.set(ambient)

let music = try await AudioFileResource(
    named: "forest_ambience.wav",
    configuration: .init(shouldLoop: true)
)
entity.playAudio(music)
```

**AmbientAudioComponent Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `gain` | `Double` | `0.0` | Volume offset in dB. |

### ChannelAudioComponent

Plays audio through specific output channels without 3D spatialization. Useful for stereo music, narrator voice-over, or UI sounds that should not be positional.

```swift
var channel = ChannelAudioComponent()
channel.gain = -3.0

entity.components.set(channel)

let narration = try await AudioFileResource(named: "narrator.wav")
entity.playAudio(narration)
```

**ChannelAudioComponent Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `gain` | `Double` | `0.0` | Volume offset in dB. |

### Choosing the Right Component

| Component | Spatialized | Use Case |
|-----------|-------------|----------|
| `SpatialAudioComponent` | Yes | Sound from a specific 3D point (footsteps, object sounds, environmental sources) |
| `AmbientAudioComponent` | No (surrounds) | Background atmosphere, ambient environments, non-directional pads |
| `ChannelAudioComponent` | No (direct) | Stereo music, narration, UI feedback, head-locked audio |

---

## 15. Framework Dependencies

| Feature | Framework | Minimum OS | Import |
|---------|-----------|------------|--------|
| Entity audio playback | RealityKit | visionOS 1.0 | `import RealityKit` |
| SpatialAudioComponent | RealityKit | visionOS 1.0 | `import RealityKit` |
| AmbientAudioComponent | RealityKit | visionOS 1.0 | `import RealityKit` |
| ChannelAudioComponent | RealityKit | visionOS 1.0 | `import RealityKit` |
| AudioFileResource | RealityKit | visionOS 1.0 | `import RealityKit` |
| AudioFileGroupResource | RealityKit | visionOS 1.0 | `import RealityKit` |
| AudioPlaybackController | RealityKit | visionOS 1.0 | `import RealityKit` |
| AudioMixGroup | RealityKit | visionOS 2.0 | `import RealityKit` |
| AudioMixGroupsComponent | RealityKit | visionOS 2.0 | `import RealityKit` |
| ReverbComponent | RealityKit | visionOS 2.0 | `import RealityKit` |
| AudioGeneratorController | RealityKit | visionOS 2.0 | `import RealityKit` |
| AudioGeneratorConfiguration | RealityKit | visionOS 2.0 | `import RealityKit` |
| PHASEEngine | PHASE | visionOS 1.0 | `import PHASE` |
| PHASEListener | PHASE | visionOS 1.0 | `import PHASE` |
| PHASESource | PHASE | visionOS 1.0 | `import PHASE` |
| PHASEOccluder | PHASE | visionOS 1.0 | `import PHASE` |
| PHASESoundEvent | PHASE | visionOS 1.0 | `import PHASE` |
| PHASESpatialMixerDefinition | PHASE | visionOS 1.0 | `import PHASE` |
| PHASEAmbientMixerDefinition | PHASE | visionOS 1.0 | `import PHASE` |
| PHASEChannelMixerDefinition | PHASE | visionOS 1.0 | `import PHASE` |
| PHASERandomNodeDefinition | PHASE | visionOS 1.0 | `import PHASE` |
| PHASESwitchNodeDefinition | PHASE | visionOS 1.0 | `import PHASE` |
| PHASEBlendNodeDefinition | PHASE | visionOS 1.0 | `import PHASE` |
| PHASEContainerNodeDefinition | PHASE | visionOS 1.0 | `import PHASE` |
| PHASEMaterial | PHASE | visionOS 1.0 | `import PHASE` |
| PHASEShape | PHASE | visionOS 1.0 | `import PHASE` |
| AVAudioEngine | AVFoundation | visionOS 1.0 | `import AVFoundation` |
| AVAudioEnvironmentNode | AVFoundation | visionOS 1.0 | `import AVFoundation` |
| AVPlayer (spatial) | AVFoundation | visionOS 1.0 | `import AVFoundation` |
| AVPlaybackCoordinator (SharePlay) | AVFoundation + GroupActivities | visionOS 26 | `import AVFoundation; import GroupActivities` |
| SpatialAudioExperience | SwiftUI | visionOS 26 | `import SwiftUI` |
| MDLMesh (PHASE shapes) | ModelIO | visionOS 1.0 | `import ModelIO` |
