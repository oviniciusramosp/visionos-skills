# Examples & Patterns

## 1. RealityKit Spatial Audio

RealityKit provides the primary spatial audio system for visionOS. Audio sources are attached to entities and automatically spatialized based on entity position relative to the listener.

### Entity Audio Playback

```swift
import RealityKit

// Load and play audio on an entity
let entity = ModelEntity(mesh: .generateSphere(radius: 0.1))

// Load audio resource
let resource = try await AudioFileResource(named: "notification.wav")

// Play audio - returns AudioPlaybackController
let controller = entity.playAudio(resource)

// Prepare audio for low-latency playback (preloads buffers)
let preparedController = entity.prepareAudio(resource)
// Play later when needed
preparedController.play()
```

### Positioning Sound in 3D Space

Audio attached to an entity is automatically spatialized at the entity's world position. Moving the entity moves the sound.

```swift
import RealityKit
import RealityKitContent

struct ImmersiveAudioView: View {
    var body: some View {
        RealityView { content in
            // Create an invisible anchor for the sound
            let audioSource = Entity()
            audioSource.position = SIMD3<Float>(0, 1.5, -2) // 2m in front, 1.5m high

            // Add spatial audio component
            audioSource.components.set(SpatialAudioComponent())

            // Load and play
            let resource = try await AudioFileResource(
                named: "ambient_hum",
                configuration: AudioFileResource.Configuration(
                    shouldLoop: true
                )
            )
            audioSource.playAudio(resource)
            content.add(audioSource)
        }
    }
}
```

### Multiple Audio Sources on One Entity

```swift
let entity = Entity()
entity.components.set(SpatialAudioComponent())

let music = try await AudioFileResource(named: "background_music.mp3",
    configuration: .init(shouldLoop: true))
let sfx = try await AudioFileResource(named: "click.wav")

let musicController = entity.playAudio(music)
musicController.gain = AudioPlaybackController.Decibel(-6.0)

// Play SFX on top of music
let sfxController = entity.playAudio(sfx)
```

---

## 2. Audio Resources

### AudioFileResource

Represents a loaded audio file ready for playback.

```swift
// Basic loading from bundle
let resource = try await AudioFileResource(named: "sound.wav")

// Loading from URL
let url = Bundle.main.url(forResource: "sound", withExtension: "wav")!
let resource = try await AudioFileResource(contentsOf: url)

// Loading from Reality Composer Pro project
let resource = try await AudioFileResource(
    named: "/Root/AudioSources/MySound",
    from: "MyScene.usda",
    in: realityKitContentBundle
)
```

#### AudioFileResource.Configuration

```swift
let config = AudioFileResource.Configuration(
    shouldLoop: true,                    // Loop playback (default: false)
    calibration: .absolute(dBSPL: 70),   // Calibrated loudness
    mixGroupName: "Effects",             // Assign to mix group (visionOS 2+)
    loadingStrategy: .preload            // .preload or .stream
)

let resource = try await AudioFileResource(
    named: "ambient.wav",
    configuration: config
)
```

**Configuration Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `shouldLoop` | `Bool` | Whether playback loops. Default `false`. |
| `calibration` | `AudioFileResource.Calibration` | Loudness calibration: `.absolute(dBSPL:)` or `.relative(dB:)`. |
| `mixGroupName` | `String?` | Name of the mix group to assign this resource to. visionOS 2+. |
| `loadingStrategy` | `AudioFileResource.LoadingStrategy` | `.preload` loads entire file into memory. `.stream` streams from disk. |

**Loading Strategy:**

| Strategy | Use Case |
|----------|----------|
| `.preload` | Short SFX, UI sounds. Low latency, higher memory. |
| `.stream` | Long music, ambience. Low memory, slightly higher latency. |

### AudioFileGroupResource

Groups multiple audio files for randomized or sequential playback. Useful for footstep variations, impact sounds, etc.

```swift
// Load a group of sounds (configured in Reality Composer Pro)
let group = try await AudioFileGroupResource(
    named: "/Root/FootstepGroup",
    from: "MyScene.usda",
    in: realityKitContentBundle
)

// Each playAudio call picks a random file from the group
entity.playAudio(group) // plays random variation
entity.playAudio(group) // plays another random variation
```

**Creating groups in Reality Composer Pro:**
1. Select multiple audio files in the project navigator
2. Right-click and choose "Create Audio File Group"
3. Reference the group name when loading

---

## 3. Audio Playback Control

### AudioPlaybackController

Returned by `Entity.playAudio()` and `Entity.prepareAudio()`. Controls active playback.

```swift
let controller = entity.playAudio(resource)

// Transport controls
controller.play()
controller.pause()
controller.stop()

// Gain (volume) in decibels
controller.gain = AudioPlaybackController.Decibel(-3.0)  // reduce by 3 dB
controller.gain = AudioPlaybackController.Decibel(0.0)   // unity gain
controller.gain = AudioPlaybackController.Decibel(-80.0)  // near-silent

// Fade with duration
controller.fade(to: .decibels(-40), duration: 2.0)  // fade out over 2 seconds
controller.fade(to: .decibels(0), duration: 1.0)    // fade back in over 1 second

// Speed/pitch
controller.speed = 1.5  // 1.5x playback speed (also raises pitch)

// Check state
controller.isPlaying  // Bool
controller.isPaused   // Bool

// Completion handler
controller.completionHandler = {
    print("Playback finished")
}
```

**AudioPlaybackController Properties:**

| Property/Method | Type | Description |
|----------------|------|-------------|
| `play()` | Method | Begin or resume playback. |
| `pause()` | Method | Pause playback at current position. |
| `stop()` | Method | Stop playback and reset to beginning. |
| `gain` | `Decibel` | Volume offset in decibels. 0 = unity. |
| `fade(to:duration:)` | Method | Animate gain change over time. |
| `speed` | `Double` | Playback rate multiplier. 1.0 = normal. |
| `isPlaying` | `Bool` | True if actively playing. |
| `isPaused` | `Bool` | True if paused. |
| `completionHandler` | `(() -> Void)?` | Called when playback completes (non-looping). |

### Fade Patterns

```swift
// Cross-fade between two sounds
let oldController = entity.playAudio(oldResource)
let newController = entity.playAudio(newResource)
newController.gain = .decibels(-80)

oldController.fade(to: .decibels(-80), duration: 2.0)
newController.fade(to: .decibels(0), duration: 2.0)

oldController.completionHandler = {
    oldController.stop()
}
```

---

## 5. Audio Mix Groups (visionOS 2+)

Audio mix groups let you control volume of categories of sounds together (e.g., mute all SFX, lower music volume).

### AudioMixGroup

Define mix groups as resources in your Reality Composer Pro project or in code.

```swift
import RealityKit

// Create mix groups
let musicGroup = AudioMixGroup(name: "Music")
let sfxGroup = AudioMixGroup(name: "SFX")
let dialogueGroup = AudioMixGroup(name: "Dialogue")
```

### AudioMixGroupsComponent

Attach to an entity to control mix group volumes for all audio playing on entities in that hierarchy.

```swift
// Define mix groups with initial levels
var mixGroups = AudioMixGroupsComponent()
mixGroups.set(
    AudioMixGroupsComponent.MixGroup(
        group: musicGroup,
        gain: .decibels(-6.0),
        isMuted: false
    )
)
mixGroups.set(
    AudioMixGroupsComponent.MixGroup(
        group: sfxGroup,
        gain: .decibels(0.0),
        isMuted: false
    )
)
mixGroups.set(
    AudioMixGroupsComponent.MixGroup(
        group: dialogueGroup,
        gain: .decibels(3.0),
        isMuted: false
    )
)

// Attach to root entity so it affects all children
rootEntity.components.set(mixGroups)
```

### Complete Mix Group Workflow

```swift
import RealityKit

// Step 1: Define mix groups
let musicGroup = AudioMixGroup(name: "Music")
let sfxGroup = AudioMixGroup(name: "SFX")

// Step 2: Configure audio resources with mix group assignment
let musicResource = try await AudioFileResource(
    named: "background_music.mp3",
    configuration: .init(
        shouldLoop: true,
        mixGroupName: "Music"
    )
)

let explosionResource = try await AudioFileResource(
    named: "explosion.wav",
    configuration: .init(
        mixGroupName: "SFX"
    )
)

// Step 3: Add AudioMixGroupsComponent to root
var mixComponent = AudioMixGroupsComponent()
mixComponent.set(.init(group: musicGroup, gain: .decibels(-6.0)))
mixComponent.set(.init(group: sfxGroup, gain: .decibels(0.0)))
rootEntity.components.set(mixComponent)

// Step 4: Play audio on child entities as normal
musicEntity.playAudio(musicResource)
explosionEntity.playAudio(explosionResource)

// Step 5: Adjust mix groups at runtime
func muteEffects() {
    var mix = rootEntity.components[AudioMixGroupsComponent.self]!
    mix.set(.init(group: sfxGroup, gain: .decibels(0.0), isMuted: true))
    rootEntity.components.set(mix)
}

func setMusicVolume(dB: Double) {
    var mix = rootEntity.components[AudioMixGroupsComponent.self]!
    mix.set(.init(group: musicGroup, gain: .decibels(dB)))
    rootEntity.components.set(mix)
}
```

---

## 6. ReverbComponent (visionOS 2+)

Adds environmental reverb to an immersive space. Reverb behavior varies by immersion level.

### Presets

```swift
import RealityKit

// Add reverb to the immersive space root
var reverb = ReverbComponent()

// Available presets
reverb.reverb = .preset(.smallRoom)
reverb.reverb = .preset(.mediumRoom)
reverb.reverb = .preset(.largeRoom)
reverb.reverb = .preset(.largeHall)
reverb.reverb = .preset(.cathedral)
reverb.reverb = .preset(.none)  // disable reverb

rootEntity.components.set(reverb)
```

### Reverb Behavior by Immersion Level

| Immersion Style | Reverb Behavior |
|----------------|-----------------|
| `.mixed` (Passthrough) | System uses real-world acoustics. `ReverbComponent` preset is **blended** with detected room characteristics. |
| `.progressive` | As immersion increases, `ReverbComponent` preset gradually replaces real-world acoustics. |
| `.full` | `ReverbComponent` preset is used exclusively. No real-world acoustic influence. |

### Usage Example

```swift
struct ImmersiveView: View {
    var body: some View {
        RealityView { content in
            let root = Entity()

            // Set reverb for the space
            var reverb = ReverbComponent()
            reverb.reverb = .preset(.largeHall)
            root.components.set(reverb)

            // Spatial audio source
            let source = Entity()
            source.position = [0, 1.5, -3]
            var spatial = SpatialAudioComponent()
            spatial.reverbLevel = 0.0  // 0 dB, full reverb send
            source.components.set(spatial)

            let resource = try await AudioFileResource(
                named: "piano.wav",
                configuration: .init(shouldLoop: true)
            )
            source.playAudio(resource)

            root.addChild(source)
            content.add(root)
        }
    }
}
```

---

## 7. Real-Time Audio Generation

### AudioGeneratorController

For procedural or real-time audio synthesis. Provides a callback where you fill audio buffers sample-by-sample.

### AudioGeneratorConfiguration

```swift
import RealityKit

// Configure the generator
let config = AudioGeneratorConfiguration(
    sampleRate: 48000.0,
    channelCount: 1,         // mono for spatial audio
    bufferSize: 512
)
```

### Complete Generator Example

```swift
import RealityKit

class ToneGenerator {
    var phase: Float = 0.0
    let frequency: Float = 440.0 // A4

    func setup(entity: Entity) async throws {
        let config = AudioGeneratorConfiguration(
            sampleRate: 48000.0,
            channelCount: 1,
            bufferSize: 512
        )

        // Create generator with render callback
        let generator = try await entity.prepareAudioGenerator(config) {
            [weak self] buffer, frameCount, sampleRate in
            guard let self = self else { return }

            let phaseIncrement = self.frequency / Float(sampleRate)
            for frame in 0..<Int(frameCount) {
                let sample = sin(self.phase * 2.0 * .pi)
                buffer[frame] = sample * 0.3 // amplitude
                self.phase += phaseIncrement
                if self.phase >= 1.0 { self.phase -= 1.0 }
            }
        }

        generator.play()
    }
}
```

### Interactive Audio Generator

```swift
class InteractiveSynth {
    var frequency: Float = 440.0
    var amplitude: Float = 0.3
    var isPlaying = false
    private var generator: AudioGeneratorController?
    private var phase: Float = 0.0

    func start(on entity: Entity) async throws {
        let config = AudioGeneratorConfiguration(
            sampleRate: 48000.0,
            channelCount: 1,
            bufferSize: 256
        )

        generator = try await entity.prepareAudioGenerator(config) {
            [weak self] buffer, frameCount, sampleRate in
            guard let self = self, self.isPlaying else {
                // Fill with silence
                for i in 0..<Int(frameCount) { buffer[i] = 0.0 }
                return
            }
            let inc = self.frequency / Float(sampleRate)
            for i in 0..<Int(frameCount) {
                buffer[i] = sin(self.phase * .pi * 2.0) * self.amplitude
                self.phase += inc
                if self.phase >= 1.0 { self.phase -= 1.0 }
            }
        }

        isPlaying = true
        generator?.play()
    }

    func stop() {
        isPlaying = false
        generator?.stop()
    }

    func setFrequency(_ freq: Float) {
        frequency = freq
    }
}
```

---

## 8. PHASE Framework

PHASE (Physical Audio Spatialization Engine) provides advanced spatial audio with geometry-aware propagation, occlusion, and complex sound hierarchies. Used for high-fidelity audio scenes.

### PHASEEngine

The central object that manages all PHASE audio.

```swift
import PHASE

// Create engine
let engine = PHASEEngine(updateMode: .automatic)

// Start the engine
try engine.start()

// Stop when done
engine.stop()
```

**Update Modes:**

| Mode | Description |
|------|-------------|
| `.automatic` | Engine updates internally on its own thread. Recommended for most cases. |
| `.manual` | You call `engine.update()` each frame. Use for precise synchronization with render loop. |

### PHASEListener

Represents the user/camera position and orientation in the PHASE scene. Typically one listener per engine.

```swift
let listener = PHASEListener(engine: engine)

// Position and orient the listener
listener.transform = matrix_identity_float4x4

// Attach to engine's root object
try engine.rootObject.addChild(listener)
```

### PHASESource

A point in space from which sound emanates.

```swift
// Create a volumetric shape for the source (optional, for occlusion)
let mesh = MDLMesh.newBox(
    withDimensions: SIMD3<Float>(0.5, 0.5, 0.5),
    segments: SIMD3<UInt32>(1, 1, 1),
    geometryType: .triangles,
    inwardNormals: false,
    allocator: nil
)
let shape = PHASEShape(engine: engine, mesh: mesh)

let source = PHASESource(engine: engine, shapes: [shape])
source.transform = matrix_identity_float4x4
source.transform.columns.3 = SIMD4<Float>(0, 1.5, -2, 1) // position

try engine.rootObject.addChild(source)
```

### PHASEOccluder

Geometry that blocks or attenuates sound passing through it. Enables realistic sound occlusion behind walls, objects, etc.

```swift
// Create wall geometry
let wallMesh = MDLMesh.newBox(
    withDimensions: SIMD3<Float>(5.0, 3.0, 0.2),
    segments: SIMD3<UInt32>(1, 1, 1),
    geometryType: .triangles,
    inwardNormals: false,
    allocator: nil
)
let wallShape = PHASEShape(engine: engine, mesh: wallMesh)

// Assign material for acoustic properties
let material = PHASEMaterial(engine: engine, preset: .concrete)
wallShape.elements.first?.material = material

let occluder = PHASEOccluder(engine: engine, shapes: [wallShape])
occluder.transform = matrix_identity_float4x4
occluder.transform.columns.3 = SIMD4<Float>(0, 1.5, -1, 1)

try engine.rootObject.addChild(occluder)
```

**PHASEMaterial Presets:**

| Preset | Description |
|--------|-------------|
| `.cardboard` | Light, thin material. Minimal occlusion. |
| `.glass` | Transparent, moderate attenuation of low frequencies. |
| `.brick` | Dense material. Significant mid/high attenuation. |
| `.concrete` | Heavy material. Strong broadband attenuation. |
| `.drywall` | Standard interior wall material. |
| `.wood` | Natural material. Moderate attenuation. |

### Sound Asset Registration

Register audio files with the PHASE engine before playback.

```swift
let url = Bundle.main.url(forResource: "footstep", withExtension: "wav")!

try engine.assetRegistry.registerSoundAsset(
    url: url,
    identifier: "footstep_asset",
    assetType: .resident,      // .resident = preloaded, .streamed = from disk
    channelLayout: nil,
    normalizationMode: .dynamic
)
```

**Asset Types:**

| Type | Description |
|------|-------------|
| `.resident` | Loaded entirely into memory. Low latency. Use for short SFX. |
| `.streamed` | Streamed from storage. Lower memory. Use for long audio. |

### Sampler Nodes

Sampler nodes reference registered sound assets and define playback parameters.

```swift
let sampler = PHASESamplerNodeDefinition(
    soundAssetIdentifier: "footstep_asset",
    mixerDefinition: spatialMixerDef  // see Mixer Definitions below
)
sampler.playbackMode = .oneShot     // .oneShot or .looping
sampler.setCalibrationMode(
    .absoluteSpl,
    level: 70  // dB SPL
)
sampler.rate = 1.0  // playback rate
```

### Mixer Definitions

Mixers define how sound is rendered spatially.

#### Spatial Mixer

```swift
// Distance model for attenuation
let distanceModel = PHASEGeometricSpreadingDistanceModelParameters()
distanceModel.fadeOutParameters = PHASEDistanceModelFadeOutParameters(
    cullDistance: 50.0  // sound inaudible beyond this distance
)
distanceModel.rolloffFactor = 1.0

// Spatial pipeline - determines rendering quality
let spatialPipeline = PHASESpatialPipeline(flags: [
    .directPathTransmission,   // direct sound path
    .lateReverb,               // environmental reverb
    .earlyReflections          // early reflection modeling
])!
spatialPipeline.entries[PHASESpatialCategory.lateReverb]!.sendLevel = 0.5

let spatialMixerDef = PHASESpatialMixerDefinition(
    spatialPipeline: spatialPipeline
)
spatialMixerDef.distanceModelParameters = distanceModel
```

#### Ambient Mixer

```swift
let ambientMixerDef = PHASEAmbientMixerDefinition(
    channelLayout: .init(layoutTag: kAudioChannelLayoutTag_Stereo)!,
    orientation: .init(angle: 0, axis: SIMD3<Float>(0, 1, 0))
)
```

#### Channel Mixer

```swift
let channelMixerDef = PHASEChannelMixerDefinition(
    channelLayout: .init(layoutTag: kAudioChannelLayoutTag_Stereo)!
)
```

### Distance Attenuation in PHASE

```swift
// Geometric spreading (inverse distance)
let geometric = PHASEGeometricSpreadingDistanceModelParameters()
geometric.rolloffFactor = 1.0 // 1.0 = natural, >1 = faster falloff

// Envelope-based custom curve
let envelope = PHASEEnvelopeDistanceModelParameters()
envelope.fadeOutParameters = PHASEDistanceModelFadeOutParameters(
    cullDistance: 30.0
)
// Define custom distance curve points
let distanceCurve = PHASEEnvelope(
    startPoint: SIMD2<Double>(0.0, 1.0),   // at distance 0, gain = 1.0
    segments: [
        PHASEEnvelopeSegment(
            endPoint: SIMD2<Double>(5.0, 0.5),  // at 5m, gain = 0.5
            curveType: .linear
        ),
        PHASEEnvelopeSegment(
            endPoint: SIMD2<Double>(20.0, 0.1), // at 20m, gain = 0.1
            curveType: .squared
        ),
        PHASEEnvelopeSegment(
            endPoint: SIMD2<Double>(50.0, 0.0), // at 50m, gain = 0.0
            curveType: .inverseCubed
        )
    ]
)
```

### Control Nodes

Control nodes create dynamic sound trees that select or blend between multiple sampler nodes at runtime.

#### Random Node

Randomly selects one child node each time the event plays.

```swift
let randomNode = PHASERandomNodeDefinition()
randomNode.addSubtree(footstepSampler1)
randomNode.addSubtree(footstepSampler2)
randomNode.addSubtree(footstepSampler3)

// Register the tree
try engine.assetRegistry.registerSoundEventAsset(
    rootNode: randomNode,
    identifier: "footstep_random"
)
```

#### Switch Node

Selects a child based on a string parameter value.

```swift
let switchParam = PHASEStringMetaParameter(
    engine: engine,
    identifier: "surface_type"
)
switchParam.value = "wood"

let switchNode = PHASESwitchNodeDefinition(
    switchMetaParameterDefinition: PHASEStringMetaParameterDefinition(
        engine: engine,
        identifier: "surface_type"
    )
)
switchNode.addSubtree(woodSampler, switchValue: "wood")
switchNode.addSubtree(metalSampler, switchValue: "metal")
switchNode.addSubtree(concreteSampler, switchValue: "concrete")
```

#### Blend Node

Crossfades between children based on a numeric parameter.

```swift
let speedParam = PHASENumberMetaParameterDefinition(
    engine: engine,
    identifier: "speed",
    range: 0.0...1.0
)

let blendNode = PHASEBlendNodeDefinition(
    blendMetaParameterDefinition: speedParam,
    identifier: "speed_blend"
)
blendNode.addRangeForInputValues(
    lowerBound: 0.0,
    fullGainAtLow: 0.0,
    fullGainAtHigh: 0.3,
    upperBound: 0.5,
    subtree: walkSampler
)
blendNode.addRangeForInputValues(
    lowerBound: 0.3,
    fullGainAtLow: 0.5,
    fullGainAtHigh: 0.7,
    upperBound: 1.0,
    subtree: runSampler
)
```

#### Container Node

Plays all children simultaneously.

```swift
let containerNode = PHASEContainerNodeDefinition()
containerNode.addSubtree(bassSampler)
containerNode.addSubtree(melodySampler)
containerNode.addSubtree(padSampler)
```

### PHASESoundEvent

Triggers playback of a registered sound tree.

```swift
// Register the sound asset tree
try engine.assetRegistry.registerSoundEventAsset(
    rootNode: randomNode,
    identifier: "my_sound_event"
)

// Create and start the event
let mixerParams = PHASEMixerParameters()
mixerParams.addSpatialMixerParameters(
    identifier: spatialMixerDef.identifier,
    source: source,
    listener: listener
)

let event = try PHASESoundEvent(
    engine: engine,
    assetIdentifier: "my_sound_event",
    mixerParameters: mixerParams
)

// Start playback
try event.start()

// Later, update parameters
if let speedMeta = event.metaParameters["speed"] as? PHASENumberMetaParameter {
    speedMeta.value = 0.8  // update speed blend
}

// Stop
event.stopAndInvalidate()
```

### Complete PHASE Workflow

```swift
import PHASE
import ModelIO

class PHASEAudioManager {
    let engine = PHASEEngine(updateMode: .automatic)
    var listener: PHASEListener!
    var source: PHASESource!

    func setup() throws {
        // 1. Create listener
        listener = PHASEListener(engine: engine)
        try engine.rootObject.addChild(listener)

        // 2. Create source
        let mesh = MDLMesh.newBox(
            withDimensions: [0.3, 0.3, 0.3],
            segments: [1, 1, 1],
            geometryType: .triangles,
            inwardNormals: false,
            allocator: nil
        )
        let shape = PHASEShape(engine: engine, mesh: mesh)
        source = PHASESource(engine: engine, shapes: [shape])
        source.transform.columns.3 = [0, 1.5, -2, 1]
        try engine.rootObject.addChild(source)

        // 3. Add occluder (wall)
        let wallMesh = MDLMesh.newBox(
            withDimensions: [4, 3, 0.15],
            segments: [1, 1, 1],
            geometryType: .triangles,
            inwardNormals: false,
            allocator: nil
        )
        let wallShape = PHASEShape(engine: engine, mesh: wallMesh)
        wallShape.elements.first?.material = PHASEMaterial(
            engine: engine, preset: .concrete
        )
        let occluder = PHASEOccluder(engine: engine, shapes: [wallShape])
        occluder.transform.columns.3 = [0, 1.5, -1, 1]
        try engine.rootObject.addChild(occluder)

        // 4. Register sound asset
        let url = Bundle.main.url(forResource: "alarm", withExtension: "wav")!
        try engine.assetRegistry.registerSoundAsset(
            url: url,
            identifier: "alarm_sound",
            assetType: .resident,
            channelLayout: nil,
            normalizationMode: .dynamic
        )

        // 5. Create spatial mixer
        let pipeline = PHASESpatialPipeline(flags: [
            .directPathTransmission, .lateReverb
        ])!
        pipeline.entries[PHASESpatialCategory.lateReverb]!.sendLevel = 0.3

        let spatialMixer = PHASESpatialMixerDefinition(
            spatialPipeline: pipeline
        )
        let distModel = PHASEGeometricSpreadingDistanceModelParameters()
        distModel.rolloffFactor = 1.0
        distModel.fadeOutParameters = PHASEDistanceModelFadeOutParameters(
            cullDistance: 40.0
        )
        spatialMixer.distanceModelParameters = distModel

        // 6. Create sampler
        let sampler = PHASESamplerNodeDefinition(
            soundAssetIdentifier: "alarm_sound",
            mixerDefinition: spatialMixer
        )
        sampler.playbackMode = .looping
        sampler.setCalibrationMode(.absoluteSpl, level: 75)

        // 7. Register sound event
        try engine.assetRegistry.registerSoundEventAsset(
            rootNode: sampler,
            identifier: "alarm_event"
        )

        // 8. Start engine
        try engine.start()

        // 9. Play event
        let mixerParams = PHASEMixerParameters()
        mixerParams.addSpatialMixerParameters(
            identifier: spatialMixer.identifier,
            source: source,
            listener: listener
        )
        let event = try PHASESoundEvent(
            engine: engine,
            assetIdentifier: "alarm_event",
            mixerParameters: mixerParams
        )
        try event.start()
    }

    func updateListenerPosition(_ transform: simd_float4x4) {
        listener.transform = transform
    }

    func cleanup() {
        engine.stop()
    }
}
```

---

## 9. AVFoundation Spatial Audio

### AVAudioEngine with AVAudioEnvironmentNode

For spatial audio outside RealityKit (e.g., custom audio engines, music apps).

```swift
import AVFoundation

class AVSpatialAudioManager {
    let audioEngine = AVAudioEngine()
    let environmentNode = AVAudioEnvironmentNode()
    var playerNode: AVAudioPlayerNode!
    var audioFile: AVAudioFile!

    func setup() throws {
        // Attach environment node
        audioEngine.attach(environmentNode)

        // Connect environment to main mixer
        audioEngine.connect(
            environmentNode,
            to: audioEngine.mainMixerNode,
            format: nil
        )

        // Create player
        playerNode = AVAudioPlayerNode()
        audioEngine.attach(playerNode)

        // Load audio file
        let url = Bundle.main.url(forResource: "sound", withExtension: "wav")!
        audioFile = try AVAudioFile(forReading: url)

        // Connect player to environment
        audioEngine.connect(
            playerNode,
            to: environmentNode,
            format: audioFile.processingFormat
        )

        // Configure listener
        environmentNode.listenerPosition = AVAudio3DPoint(x: 0, y: 0, z: 0)
        environmentNode.listenerAngularOrientation = AVAudio3DAngularOrientation(
            yaw: 0, pitch: 0, roll: 0
        )

        // Configure source position
        playerNode.position = AVAudio3DPoint(x: 2, y: 0, z: -3)
        playerNode.renderingAlgorithm = .HRTF // head-related transfer function

        // Reverb
        environmentNode.reverbParameters.enable = true
        environmentNode.reverbParameters.loadFactoryReverbPreset(.cathedral)
        environmentNode.reverbParameters.level = 30 // 0-100

        // Distance attenuation
        environmentNode.distanceAttenuationParameters.distanceAttenuationModel = .inverse
        environmentNode.distanceAttenuationParameters.referenceDistance = 1.0
        environmentNode.distanceAttenuationParameters.maximumDistance = 50.0
        environmentNode.distanceAttenuationParameters.rolloffFactor = 1.0

        // Start
        try audioEngine.start()

        // Play
        playerNode.scheduleFile(audioFile, at: nil, completionHandler: nil)
        playerNode.play()
    }

    func updateSourcePosition(x: Float, y: Float, z: Float) {
        playerNode.position = AVAudio3DPoint(x: x, y: y, z: z)
    }

    func updateListenerOrientation(yaw: Float, pitch: Float, roll: Float) {
        environmentNode.listenerAngularOrientation = AVAudio3DAngularOrientation(
            yaw: yaw, pitch: pitch, roll: roll
        )
    }
}
```

**Rendering Algorithms:**

| Algorithm | Description |
|-----------|-------------|
| `.HRTF` | Head-Related Transfer Function. Most realistic spatialization. |
| `.equalPowerPanning` | Simple stereo panning. Lightweight. |
| `.sphericalHead` | Simplified HRTF model. Moderate quality. |
| `.soundField` | Ambisonics-based rendering. Good for surround environments. |
| `.stereoPassThrough` | No spatialization. Pass through as stereo. |
| `.auto` | System selects best algorithm based on output device. |

### Spatial Audio for Video

```swift
import AVFoundation

// Enable spatial audio on AVPlayer
let player = AVPlayer(url: videoURL)

// Spatial audio is automatic for multichannel content on visionOS
// For custom configuration:
let audioMix = AVMutableAudioMix()
let params = AVMutableAudioMixInputParameters()
params.audioTimePitchAlgorithm = .spectral
audioMix.inputParameters = [params]
player.currentItem?.audioMix = audioMix
```

### Notifications for Spatial Audio State

```swift
import AVFoundation

// Listen for spatial audio availability changes
NotificationCenter.default.addObserver(
    forName: AVAudioSession.spatialPlaybackCapabilitiesChangedNotification,
    object: nil,
    queue: .main
) { notification in
    let session = AVAudioSession.sharedInstance()
    let isSpatialEnabled = session.currentRoute.outputs.first?
        .isSpatialAudioEnabled ?? false
    print("Spatial audio enabled: \(isSpatialEnabled)")
}
```

### Multichannel and Ambisonics

```swift
// Load ambisonics audio file
let url = Bundle.main.url(forResource: "ambisonic_field", withExtension: "wav")!
let file = try AVAudioFile(forReading: url)

// Check channel layout
if let layout = file.processingFormat.channelLayout {
    print("Layout tag: \(layout.layoutTag)")
    // Ambisonics: kAudioChannelLayoutTag_Ambisonic_B_Format
}

// AVAudioEnvironmentNode renders ambisonics automatically
// when connected with proper format
```

---

## 11. Synchronized Audio (visionOS 26)

SharePlay-synchronized audio for shared experiences. Multiple participants hear audio in sync.

### AVPlaybackCoordinator

```swift
import AVFoundation
import GroupActivities

class SynchronizedAudioManager {
    var player: AVPlayer?
    var coordinator: AVPlaybackCoordinator?

    func setupSynchronizedPlayback(activity: GroupActivity) async {
        // Create player
        let url = Bundle.main.url(forResource: "shared_music", withExtension: "mp3")!
        player = AVPlayer(url: url)

        // Join the group session
        for await session in MyGroupActivity.sessions() {
            // Create coordinator
            let coordinator = AVDelegatingPlaybackCoordinator(
                playbackControlDelegate: self
            )
            self.coordinator = coordinator

            // Associate with group session
            coordinator.coordinateWithSession(session)

            // Play - coordinated across participants
            player?.play()
        }
    }
}
```

### Window Association (visionOS 26)

Associate audio playback with a specific window so sound appears to come from that window.

```swift
import SwiftUI
import AVFoundation

struct AudioWindowView: View {
    @State private var player = AVPlayer()

    var body: some View {
        VideoPlayer(player: player)
            .onAppear {
                let url = Bundle.main.url(
                    forResource: "content",
                    withExtension: "mp4"
                )!
                player.replaceCurrentItem(
                    with: AVPlayerItem(url: url)
                )
                player.play()
            }
    }
}
```

---

## 12. SpatialAudioExperience (visionOS 26)

Controls per-window spatialization behavior. Determines how audio from a window is perceived in the spatial environment.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        TabView {
            MusicPlayerView()
            SettingsView()
        }
        .spatialAudioExperience(.fixed)
    }
}

// Available experiences:
// .automatic - system determines best spatialization (default)
// .fixed     - audio stays fixed relative to the window
// .headTracked - audio position tracks the listener's head
```

### Per-Scene Configuration

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .defaultSpatialAudioExperience(.fixed)

        ImmersiveSpace(id: "immersive") {
            ImmersiveView()
        }
        .defaultSpatialAudioExperience(.headTracked)
    }
}
```

---

## 13. AVAudioSessionSpatialExperience (Destination Video Pattern)

Configure the spatial audio sound stage for video playback:

```swift
import AVFAudio

// Small sound stage for inline/browsing mode
let inline: AVAudioSessionSpatialExperience = .headTracked(
    soundStageSize: .small, anchoringStrategy: .automatic)

// Large sound stage for full-window immersive playback
let fullWindow: AVAudioSessionSpatialExperience = .headTracked(
    soundStageSize: .large, anchoringStrategy: .automatic)

try AVAudioSession.sharedInstance().setIntendedSpatialExperience(experience)
```

| Sound Stage Size | Use Case |
|---|---|
| `.small` | Inline video, trailers, browsing |
| `.medium` | Standard playback |
| `.large` | Full-window, cinematic experience |

**Anchoring strategies:** `.automatic` (system chooses), `.front` (anchored to front).

See `visionos-media-ref` section 7.6 for the complete Destination Video pattern.

---

## 14. Collision Audio Pattern (incl. Petite Asteroids)

Play audio when entities collide. Combine RealityKit collision detection with spatial audio.

```swift
import RealityKit

class CollisionAudioSystem: System {
    private static let query = EntityQuery(
        where: .has(CollisionComponent.self) && .has(SpatialAudioComponent.self)
    )

    required init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        // Handle collision events
        for event in context.scene.subscribe(to: CollisionEvents.Began.self) {
            handleCollision(event: event, scene: context.scene)
        }
    }

    private func handleCollision(
        event: CollisionEvents.Began,
        scene: Scene
    ) {
        let entity = event.entityA

        // Calculate impact intensity from collision impulse
        let impulse = length(event.impulse)
        let normalizedIntensity = min(impulse / 10.0, 1.0)

        Task {
            // Load impact sound
            let resource = try await AudioFileResource(named: "impact.wav")

            // Play with gain proportional to impact intensity
            let controller = entity.playAudio(resource)
            let gainDB = -40.0 + (normalizedIntensity * 40.0)
            controller.gain = AudioPlaybackController.Decibel(gainDB)
        }
    }
}

// Register the system
struct ImmersiveView: View {
    var body: some View {
        RealityView { content in
            CollisionAudioSystem.registerSystem()

            let sphere = ModelEntity(
                mesh: .generateSphere(radius: 0.1),
                materials: [SimpleMaterial()]
            )
            sphere.components.set(SpatialAudioComponent())
            sphere.components.set(
                CollisionComponent(shapes: [.generateSphere(radius: 0.1)])
            )
            sphere.components.set(PhysicsBodyComponent(
                massProperties: .default,
                mode: .dynamic
            ))
            content.add(sphere)
        }
    }
}
```

### AudioEventComponent Pattern (Petite Asteroids)

Trigger one-shot sounds via component assignment (system-driven):

```swift
// Custom component for event-driven audio
struct AudioEventComponent: Component {
    var resourceName: String
}

// In collision handler:
if event.impulse > GameSettings.collisionImpulseThreshold {
    let audioEvent = AudioEventComponent(resourceName: "CollisionSound")
    event.entityA.components.set(audioEvent)
}

// System picks up the component, plays audio, then removes it
```

See `visionos-game-patterns-ref` for complete game audio patterns.

### Velocity-Based Sound Selection

```swift
func playCollisionSound(
    on entity: Entity,
    velocity: SIMD3<Float>
) async throws {
    let speed = length(velocity)

    let soundName: String
    switch speed {
    case 0..<0.5:
        soundName = "tap_soft"
    case 0.5..<2.0:
        soundName = "impact_medium"
    default:
        soundName = "impact_hard"
    }

    let resource = try await AudioFileResource(named: soundName + ".wav")
    entity.playAudio(resource)
}
```

---

## 13. Spatial Audio Experience API (visionOS 26) -- WWDC25-317

Source: [What's new in visionOS 26](https://developer.apple.com/videos/play/wwdc2025/317/)

### 13.1 Per-Window/Volume Sound Spatialization

Previously, all sounds played via AudioToolbox or AVFoundation spatialized from the app's first window. The new Spatial Audio Experience API lets you:
- Spatialize each sound from its **own window or volume**
- **Move sounds seamlessly** from one scene to another

```swift
// Configure spatial audio experience for a specific scene
// Sounds originating from this window/volume are spatialized
// from that scene's position in space, not the first window
```

**Key benefit:** Multi-window/volume apps can now have audio that correctly originates from the visual source of the sound, improving spatial immersion.

---
