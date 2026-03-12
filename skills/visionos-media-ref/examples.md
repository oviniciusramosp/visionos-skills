# Examples & Patterns

## 1. Spatial Video Playback

### 1.1 AVKit VideoPlayer for visionOS

AVKit is the primary framework for video playback on visionOS. `AVPlayerViewController` provides the system player interface with automatic support for stereoscopic 3D, spatial audio, docking, and immersive environments.

#### Basic SwiftUI Integration

```swift
import SwiftUI
import AVKit

struct PlayerView: View {
    let player: AVPlayer

    var body: some View {
        VideoPlayer(player: player)
    }
}
```

#### AVPlayerViewController (UIKit-based, wrapped for SwiftUI)

```swift
import SwiftUI
import AVKit

struct SystemPlayerView: UIViewControllerRepresentable {
    let player: AVPlayer

    func makeUIViewController(context: Context) -> AVPlayerViewController {
        let controller = AVPlayerViewController()
        controller.player = player
        return controller
    }

    func updateUIViewController(_ uiViewController: AVPlayerViewController, context: Context) {}
}
```

### 1.2 Stereoscopic 3D Video (MV-HEVC)

Spatial video on visionOS uses **Multiview HEVC (MV-HEVC)** -- an extension of HEVC defined in Annex G of the spec. MV-HEVC carries left-eye and right-eye views in a single video track using video layer IDs.

**Key identifiers:**
- Layer ID `0` = left eye
- Layer ID `1` = right eye
- Codec: HEVC with multiview extension
- Container: QuickTime `.mov` or `.mp4`

#### Reading MV-HEVC with AVAssetReader

```swift
import AVFoundation

let asset = AVAsset(url: spatialVideoURL)
let assetReader = try AVAssetReader(asset: asset)

let output = try await AVAssetReaderTrackOutput(
    track: asset.loadTracks(withMediaType: .video).first!,
    outputSettings: [
        AVVideoDecompressionPropertiesKey: [
            kVTDecompressionPropertyKey_RequestedMVHEVCVideoLayerIDs: [0, 1] as CFArray,
        ],
    ]
)
assetReader.add(output)
assetReader.startReading()

while let nextSampleBuffer = output.copyNextSampleBuffer() {
    guard let taggedBuffers = nextSampleBuffer.taggedBuffers else { continue }

    let leftEyeBuffer = taggedBuffers.first(where: {
        $0.tags.first(matchingCategory: .stereoView) == .stereoView(.leftEye)
    })?.buffer

    let rightEyeBuffer = taggedBuffers.first(where: {
        $0.tags.first(matchingCategory: .stereoView) == .stereoView(.rightEye)
    })?.buffer
}
```

#### Reading MV-HEVC with AVPlayer + AVPlayerVideoOutput

```swift
import AVFoundation

let asset = AVAsset(url: spatialVideoURL)
let player = AVPlayer(playerItem: AVPlayerItem(asset: asset))

let outputSpecification = AVVideoOutputSpecification(
    tagCollections: [.stereoscopicForVideoOutput()]
)
let videoOutput = AVPlayerVideoOutput(specification: outputSpecification)
player.videoOutput = videoOutput

player.addPeriodicTimeObserver(
    forInterval: CMTime(value: 1, timescale: 30),
    queue: .main
) { _ in
    guard let taggedBuffers = videoOutput.taggedBuffers(
        forHostTime: CMClockGetTime(.hostTimeClock)
    )?.taggedBufferGroup else { return }

    let leftEyeBuffer = taggedBuffers.first(where: {
        $0.tags.first(matchingCategory: .stereoView) == .stereoView(.leftEye)
    })?.buffer
    let rightEyeBuffer = taggedBuffers.first(where: {
        $0.tags.first(matchingCategory: .stereoView) == .stereoView(.rightEye)
    })?.buffer
}

player.play()
```

#### Writing MV-HEVC with AVAssetWriter

```swift
import AVFoundation

let assetWriter = try AVAssetWriter(
    outputURL: outputURL,
    fileType: .mov
)

let input = AVAssetWriterInput(
    mediaType: .video,
    outputSettings: [
        AVVideoWidthKey: 1920,
        AVVideoHeightKey: 1080,
        AVVideoCodecKey: AVVideoCodecType.hevc,
        AVVideoCompressionPropertiesKey: [
            kVTCompressionPropertyKey_MVHEVCVideoLayerIDs: [0, 1] as CFArray,
            kCMFormatDescriptionExtension_HorizontalFieldOfView: 90_000,
            kVTCompressionPropertyKey_HorizontalDisparityAdjustment: 200,
        ],
    ]
)
assetWriter.add(input)

let adaptor = AVAssetWriterInputTaggedPixelBufferGroupAdaptor(
    assetWriterInput: input
)

assetWriter.startWriting()
assetWriter.startSession(atSourceTime: .zero)

// For each frame, create tagged buffers for left and right eyes
let left = CMTaggedBuffer(
    tags: [.stereoView(.leftEye), .videoLayerID(0)],
    pixelBuffer: leftPixelBuffer
)
let right = CMTaggedBuffer(
    tags: [.stereoView(.rightEye), .videoLayerID(1)],
    pixelBuffer: rightPixelBuffer
)
adaptor.appendTaggedBuffers(
    [left, right],
    withPresentationTime: presentationTimestamp
)

input.markAsFinished()
assetWriter.endSession(atSourceTime: endTime)
await assetWriter.finishWriting()
```

**Compression properties reference:**

| Property | Purpose |
|---|---|
| `kVTCompressionPropertyKey_MVHEVCVideoLayerIDs` | Array of layer IDs `[0, 1]` for stereo |
| `kCMFormatDescriptionExtension_HorizontalFieldOfView` | FOV in units of 1/1000 degree (e.g. `90_000` = 90 deg) |
| `kVTCompressionPropertyKey_HorizontalDisparityAdjustment` | Disparity offset for stereo alignment |

### 1.3 RealityKit VideoPlayerComponent -- Spatial Video Mode (visionOS 26)

In visionOS 26, `VideoPlayerComponent` supports native spatial video rendering with spatial styling matching the Photos app.

#### desiredSpatialVideoMode Property

Controls how spatial video is rendered:

| Value | Behavior |
|---|---|
| `.screen` (default) | Renders spatial video in traditional stereo on a flat screen mesh |
| `.spatial` | Enables spatial styling with depth, matching the Photos app experience |

#### desiredImmersiveViewingMode Property (for spatial mode)

When `desiredSpatialVideoMode` is `.spatial`:

| Value | Behavior |
|---|---|
| `.portal` | Video renders as a portal window with spatial depth |
| `.full` | Full immersive spatial video, fixed size based on content FOV |

#### Spatial Video in Portal Mode

```swift
import RealityKit
import AVFoundation

// Create entity with spatial video
let entity = Entity()
let player = AVPlayer(url: spatialVideoURL)

var videoComponent = VideoPlayerComponent(avPlayer: player)
videoComponent.desiredSpatialVideoMode = .spatial
videoComponent.desiredImmersiveViewingMode = .portal
entity.components.set(videoComponent)

player.play()
```

#### Observing Spatial Video Mode Changes

```swift
// Subscribe to mode change events
let subscription = content.subscribe(
    to: VideoPlayerEvents.SpatialVideoModeDidChange.self,
    on: entity
) { event in
    let currentMode = event.spatialVideoMode
    // React to mode change
}

// Or observe directly
let currentMode = entity.components[VideoPlayerComponent.self]?.spatialVideoMode
```

**Note:** `spatialVideoMode` will not update unless the current video is a valid spatial video.

### 1.4 Inline vs. Immersive Playback

| Mode | Description | Container |
|---|---|---|
| **Inline** | Video plays within a window, alongside other app content | `WindowGroup` |
| **Expanded** | Video fills the screen, system chrome for controls | Fullscreen `AVPlayerViewController` |
| **Immersive** | Video docks into an immersive space, passthrough dimmed | `ImmersiveSpace` |

---

## 3. ImmersiveMediaSupport Framework (visionOS 26 / macOS 26)

### 3.1 Overview

`ImmersiveMediaSupport` is a new framework for macOS and visionOS 26, designed for professional developers building custom tools for Apple Immersive Video workflows (non-linear editors, encoding pipelines, custom preview tools).

### 3.2 Capabilities

- **Read** Apple Immersive Video metadata from media files
- **Write** Apple Immersive Video metadata to media files
- **Stream** Apple Immersive content via HLS
- **Preview** content during editorial workflows

### 3.3 Use Cases

- Non-linear video editors (NLE) supporting Apple Immersive Video
- Custom video compression and encoding tools
- Production pipeline tools for immersive content
- Quality control and preview applications

### 3.4 Sample Code

Apple provides the sample project "Authoring Apple Immersive Video" to get started with ImmersiveMediaSupport.

```swift
import ImmersiveMediaSupport

// Framework provides APIs to:
// - Read/write immersive media metadata
// - Configure projection parameters
// - Set up HLS streaming for immersive content
// - Preview immersive content in editorial tools
```

### 3.5 RealityKit Native Immersive Video Playback (visionOS 26)

RealityKit `VideoPlayerComponent` now natively supports immersive video playback in visionOS 26, including:

- 180-degree video (half-equirectangular)
- 360-degree video (equirectangular)
- Wide FOV video (parametric immersive)
- Apple Immersive Video
- Spatial video with full spatial styling

```swift
import RealityKit
import AVFoundation

struct ImmersiveVideoView: View {
    var body: some View {
        RealityView { content in
            let entity = Entity()
            let player = AVPlayer(url: immersiveContentURL)

            var component = VideoPlayerComponent(avPlayer: player)
            // For immersive content, set the immersive viewing mode
            component.desiredImmersiveViewingMode = .progressive

            // Do NOT set desiredViewingMode manually --
            // it auto-detects mono vs stereo from the content
            entity.components.set(component)
            content.add(entity)

            player.play()
        }
    }
}
```

### 3.6 Comfort Mitigations

visionOS 26 introduces comfort mitigations for high-motion immersive content.

```swift
// Subscribe to comfort mitigation events
let subscription = content.subscribe(
    to: VideoPlayerEvents.VideoComfortMitigationDidOccur.self,
    on: entity
) { event in
    // System applied a comfort adjustment due to high motion
    // Optionally inform the user or adjust content
}
```

The `VideoComfortMitigationDidOccur` event fires when the system applies adjustments in response to high motion in immersive video content.

---

## 4. Spatial Photos

### 4.1 Spatial Photo Format

Spatial photos are stereo HEIC files containing left-eye and right-eye images with spatial metadata.

**Structure of a spatial photo file:**
- **Image at index 0:** Higher-quality monoscopic image (for non-stereo-aware platforms)
- **Image at index 1:** Second eye view
- **Metadata:** Stereo pair grouping, camera intrinsics, baseline

**Note:** The left-eye and right-eye images may not always be at predictable indexes. Use the `kCGImagePropertyGroupImageIndexLeft` and `kCGImagePropertyGroupImageIndexRight` metadata to determine which is which.

**Default stereo baseline:** 64mm (standard human IPD approximation).

### 4.2 Writing Spatial Photos with ImageIO

```swift
import ImageIO
import UniformTypeIdentifiers

// Create destination for 2 images
let destination = CGImageDestinationCreateWithURL(
    outputURL as CFURL,
    UTType.heic.identifier as CFString,
    2,    // image count
    nil
)!

// Define stereo pair metadata with camera intrinsics
let properties: [CFString: Any] = [
    kCGImagePropertyGroups: [
        kCGImagePropertyGroupIndex: 0,
        kCGImagePropertyGroupType: kCGImagePropertyGroupTypeStereoPair,
        kCGImagePropertyGroupImageIndexLeft: 0,
        kCGImagePropertyGroupImageIndexRight: 1,
    ],
    kCGImagePropertyHEIFDictionary: [
        kIIOMetadata_CameraModelKey: [
            kIIOCameraModel_Intrinsics: [
                // 3x3 camera intrinsic matrix (row-major)
                // fx,  0, cx,
                //  0, fy, cy,
                //  0,  0,  1
                1676.249856948853, 0, 1536,
                0, 1676.249856948853, 1536,
                0, 0, 1
            ] as CFArray
        ]
    ]
]

// Add left and right images with metadata
CGImageDestinationAddImage(destination, leftCGImage, properties as CFDictionary)
CGImageDestinationAddImage(destination, rightCGImage, properties as CFDictionary)

// Finalize the file
CGImageDestinationFinalize(destination)
```

### 4.3 Reading Spatial Photos

```swift
import ImageIO

let source = CGImageSourceCreateWithURL(photoURL as CFURL, nil)!
let leftImage = CGImageSourceCreateImageAtIndex(source, 0, nil)!
let rightImage = CGImageSourceCreateImageAtIndex(source, 1, nil)!

// Read metadata to determine left/right assignment
let properties = CGImageSourceCopyPropertiesAtIndex(source, 0, nil) as? [CFString: Any]
```

### 4.4 Converting 2D to Spatial (visionOS 2)

In visionOS 2, the Photos app gained a "Create Spatial Photo" feature that uses machine learning to convert a 2D photo into a spatial photo with estimated depth.

**Important:** There is **no public developer API** for this ML-based 2D-to-spatial conversion. Apple recommends filing a Feedback Assistant request if this capability is needed in third-party apps. The feature is only available through the system Photos app.

### 4.5 Displaying Spatial Photos

Spatial photos are displayed with spatial styling in:
- **Photos app** -- native spatial presentation
- **Quick Look** -- via `PreviewApplication` API (visionOS 2+)
- **Custom apps** -- via Quick Look `PreviewApplication` or `QLPreviewController` (visionOS 26)

### 4.6 Displaying Stereoscopic Images with ShaderGraphMaterial

For custom stereoscopic rendering (not via Quick Look), use a **CameraIndexSwitch** node in a Shader Graph material to feed different textures to each eye.

#### Shader Graph Setup (Reality Composer Pro)

1. Create a new **Unlit Surface** material
2. Add two **Image** nodes — name their inputs `"LeftEye"` and `"RightEye"`
3. Add a **CameraIndexSwitch** node:
   - Connect left image → `Left` input
   - Connect right image → `Right` input
   - Connect right image → `Mono` input (fallback for non-stereo contexts)
4. Connect CameraIndexSwitch output → Unlit Surface **Color** input
5. **Disable** "Apply Post Process Tone Map" for accurate color reproduction

```
[LeftEye Image] ──→ CameraIndexSwitch.Left  ──→ Unlit Surface Color
[RightEye Image] ──→ CameraIndexSwitch.Right
                 └──→ CameraIndexSwitch.Mono
```

#### Swift: Loading and Displaying a Stereoscopic Image

```swift
import SwiftUI
import RealityKit

struct StereoImageView: View {
    let leftImage: CGImage
    let rightImage: CGImage

    var body: some View {
        RealityView { content in
            // 1. Load the shader graph material from Reality Composer Pro
            var material = try! await ShaderGraphMaterial(
                named: "/Root/StereoMaterial",
                from: "Scene.usda",
                in: realityKitContentBundle
            )

            // 2. Create TextureResources — MUST set semantic to .color
            //    (without .color, images appear washed out / pale)
            let leftTexture = try! await TextureResource(
                image: leftImage,
                options: .init(semantic: .color)
            )
            let rightTexture = try! await TextureResource(
                image: rightImage,
                options: .init(semantic: .color)
            )

            // 3. Bind textures to shader graph parameters
            try! material.setParameter(
                name: "LeftEye",
                value: .textureResource(leftTexture)
            )
            try! material.setParameter(
                name: "RightEye",
                value: .textureResource(rightTexture)
            )

            // 4. Create a plane entity sized to image aspect ratio
            let width: Float = 0.4  // meters
            let aspect = Float(leftImage.height) / Float(leftImage.width)
            let mesh = MeshResource.generatePlane(
                width: width, height: width * aspect
            )

            let entity = ModelEntity(mesh: mesh, materials: [material])
            content.add(entity)
        }
    }
}
```

#### Key Constraints

| Constraint | Detail |
|---|---|
| **Max texture size** | 8192 × 8192 pixels |
| **Grayscale images** | `TextureResource` fails on pure grayscale — convert to RGB color space first |
| **Semantic** | Always use `.color` semantic for photo content; `.raw` for data textures |
| **Memory** | Early visionOS had leaks with CameraIndexSwitch (FB 13817928) — track entity identity to avoid re-creation |
| **Tone mapping** | Disable "Apply Post Process Tone Map" in Unlit Surface for exact colors |

#### Loading from a Spatial Photo (HEIC stereo pair)

```swift
import ImageIO

func loadStereoImages(from url: URL) -> (left: CGImage, right: CGImage)? {
    guard let source = CGImageSourceCreateWithURL(url as CFURL, nil) else { return nil }

    // Use metadata to determine left/right indices
    guard let props = CGImageSourceCopyPropertiesAtIndex(source, 0, nil) as? [CFString: Any],
          let groups = props[kCGImagePropertyGroups] as? [CFString: Any],
          let leftIdx = groups[kCGImagePropertyGroupImageIndexLeft] as? Int,
          let rightIdx = groups[kCGImagePropertyGroupImageIndexRight] as? Int
    else {
        // Fallback: assume index 0 = left, index 1 = right
        let left = CGImageSourceCreateImageAtIndex(source, 0, nil)!
        let right = CGImageSourceCreateImageAtIndex(source, 1, nil)!
        return (left, right)
    }

    let left = CGImageSourceCreateImageAtIndex(source, leftIdx, nil)!
    let right = CGImageSourceCreateImageAtIndex(source, rightIdx, nil)!
    return (left, right)
}
```

#### Side-by-Side Image Splitting

For side-by-side stereoscopic images (single image with left/right halves):

```swift
func splitSideBySide(_ image: CGImage) -> (left: CGImage, right: CGImage) {
    let halfWidth = image.width / 2
    let leftRect = CGRect(x: 0, y: 0, width: halfWidth, height: image.height)
    let rightRect = CGRect(x: halfWidth, y: 0, width: halfWidth, height: image.height)
    return (image.cropping(to: leftRect)!, image.cropping(to: rightRect)!)
}

// For over-under layout:
func splitOverUnder(_ image: CGImage) -> (left: CGImage, right: CGImage) {
    let halfHeight = image.height / 2
    let topRect = CGRect(x: 0, y: 0, width: image.width, height: halfHeight)
    let bottomRect = CGRect(x: 0, y: halfHeight, width: image.width, height: halfHeight)
    return (image.cropping(to: topRect)!, image.cropping(to: bottomRect)!)
}
```

> **Cross-reference:** See [visionos-materials-ref](../visionos-materials-ref/examples.md) for ShaderGraphMaterial parameter binding patterns and dynamic texture updates.

### 4.7 Capture on Supported Devices

- **Apple Vision Pro:** Built-in stereo cameras capture spatial photos/videos
- **iPhone 15 Pro / 16 series:** Use `AVCaptureDevice` and `AVCaptureMovieFileOutput` APIs to capture spatial video from iOS apps

---

## 5. Quick Look for 3D and Spatial Content

### 5.1 Overview

Quick Look on visionOS supports USDZ 3D models, spatial photos, spatial videos, and (in visionOS 26) immersive video formats.

### 5.2 Two Quick Look APIs

| API | Scope | Best For |
|---|---|---|
| `PreviewApplication` | Out-of-process | Spawning a full Quick Look scene from your app |
| `QLPreviewController` | In-process | Embedding previews within your app |

### 5.3 PreviewApplication (visionOS 2+)

```swift
import QuickLook

struct GalleryView: View {
    let mediaURLs: [URL]
    @State private var selectedURL: URL?

    var body: some View {
        LazyVGrid(columns: [GridItem(.adaptive(minimum: 200))]) {
            ForEach(mediaURLs, id: \.self) { url in
                ThumbnailView(url: url)
                    .onTapGesture {
                        // Open Quick Look with spatial presentation
                        let items = mediaURLs.map { PreviewItem(url: $0) }
                        PreviewApplication.open(items: items, selectedItem: PreviewItem(url: url))
                    }
            }
        }
    }
}
```

`PreviewApplication.open` accepts an array of URLs and focuses on a specific item, allowing collection browsing.

**visionOS 26 additions:** `PreviewApplication` now supports Apple Immersive Video and Apple Projected Media Profile (180, 360, and wide FOV video).

### 5.4 QLPreviewController (In-App Previews)

```swift
import QuickLook
import SwiftUI

struct QuickLookView: UIViewControllerRepresentable {
    let url: URL

    func makeUIViewController(context: Context) -> QLPreviewController {
        let controller = QLPreviewController()
        controller.dataSource = context.coordinator
        return controller
    }

    func updateUIViewController(_ uiViewController: QLPreviewController, context: Context) {}

    func makeCoordinator() -> Coordinator {
        Coordinator(url: url)
    }

    class Coordinator: NSObject, QLPreviewControllerDataSource {
        let url: URL
        init(url: URL) { self.url = url }

        func numberOfPreviewItems(in controller: QLPreviewController) -> Int { 1 }

        func previewController(_ controller: QLPreviewController, previewItemAt index: Int) -> QLPreviewItem {
            url as QLPreviewItem
        }
    }
}
```

**visionOS 26:** `QLPreviewController` now supports spatial photos and videos with spatial styling.

### 5.5 SwiftUI quickLookPreview

```swift
import SwiftUI
import QuickLook

struct ContentView: View {
    @State private var selectedURL: URL?
    let files: [URL]

    var body: some View {
        List(files, id: \.self) { file in
            Text(file.lastPathComponent)
                .onTapGesture { selectedURL = file }
        }
        .quickLookPreview($selectedURL, in: files)
    }
}
```

### 5.6 USDZ Preview

Quick Look natively supports USDZ and Reality files for 3D model previewing on visionOS. Supported configurations include different material variants within a single file.

### 5.7 Automatic Immersive Media Support (visionOS 26)

Apps already implementing Quick Look APIs will **automatically** support immersive media profiles in visionOS 26 without code changes. This includes APMP 180/360/wide FOV content and Apple Immersive Video through `PreviewApplication`.

---

## 6. AVFoundation and AVKit for visionOS

### 6.1 AVExperienceController

`AVExperienceController` defines the set of playback experiences that `AVPlayerViewController` can switch between.

#### Experiences

| Experience | Description |
|---|---|
| **Embedded** | Video appears inline alongside other app content |
| **Expanded** | Video fills the screen alone with system controls |
| **Immersive** | Video docks in an immersive space |

#### Configuration

```swift
import AVKit

let playerVC = AVPlayerViewController()
playerVC.player = player

// Access the experience controller
let experienceController = playerVC.experienceController

// Configure allowed experiences
experienceController.allowedExperiences = .recommended(
    including: [.expandedAndImmersive]
)

// Programmatic transition to immersive
await experienceController.transition(to: .immersive)
```

#### Controlling Automatic Transitions

```swift
// Disable automatic transition to immersive mode
let expandedConfig = AVExperienceController.Experience.Expanded()
expandedConfig.automaticTransitionToImmersive = .none
// .default lets the system decide when to auto-transition
```

#### Delegate

```swift
class MyExperienceDelegate: AVExperienceController.Delegate {
    func experienceController(
        _ controller: AVExperienceController,
        didTransitionTo experience: AVExperienceController.Experience
    ) {
        // Handle transition
    }
}

// Important: once using AVExperienceController, use its delegate
// instead of AVPlayerViewControllerDelegate for transition events
experienceController.delegate = myDelegate
```

### 6.2 Docking Behavior for Video Windows

When `AVPlayerViewController` enters fullscreen in an immersive space, the video **docks** to a fixed position for optimal viewing. Playback controls detach and move closer to the user.

#### Default Docking

The system determines the docking location automatically.

#### Custom Docking Region

Custom docking regions are positioned using **Reality Composer Pro** within your immersive environment. The `DockingRegion` component defines:
- **Position** -- where the video screen docks
- **Width** -- maximum bounding width (video uses 2.4:1 aspect ratio maximum)

Videos larger than the docking region's maximum width are scaled to fit within the bounding region.

### 6.3 Immersive Environment Picker

```swift
import SwiftUI
import AVKit

struct PlayerContainerView: View {
    let playerVC: AVPlayerViewController

    var body: some View {
        SystemPlayerView(playerVC: playerVC)
            .immersiveEnvironmentPicker {
                // Custom environment options
                ForEach(environments) { env in
                    Button(env.name) {
                        // Switch to environment
                    }
                }
            }
    }
}
```

### 6.4 Personalized Spatial Audio for Media

visionOS supports personalized spatial audio for media playback. Users create an audio profile (via iPhone ear scanning) that syncs via iCloud. AVKit and AVFoundation automatically apply personalized spatial audio during playback -- no additional developer configuration is needed.

---

## 7. Destination Video Pattern

### 7.1 Overview

**Destination Video** is Apple's official sample project demonstrating a multiplatform video streaming app running on visionOS, iOS, and tvOS. It is the canonical reference for building spatial video experiences.

**Download:** [developer.apple.com/documentation/visionos/destination-video](https://developer.apple.com/documentation/visionos/destination-video)

### 7.2 Architecture

```
DestinationVideo/
  Shared/              -- Cross-platform code
    Models/            -- Video data models
    PlayerModel.swift  -- Observable player state management
    VideoLibrary.swift -- Content catalog
  visionOS/            -- visionOS-specific views
    ImmersiveEnvironment/ -- Reality Composer Pro scene
    SystemPlayerView.swift
  iOS/                 -- iOS-specific views
  tvOS/                -- tvOS-specific views
```

#### Key Components

| Component | Role |
|---|---|
| `PlayerModel` | `@Observable` class managing `AVPlayer`, playback state, and content loading |
| `SystemPlayerView` | Wraps `AVPlayerViewController` for each platform |
| `ImmersiveSpace` | visionOS-specific immersive environment for docked playback |
| `DockingRegion` | Reality Composer Pro component positioning the video screen |

### 7.3 PlayerModel Pattern

```swift
import AVKit
import Observation

@Observable
class PlayerModel {
    private(set) var player = AVPlayer()
    private(set) var isPlaying = false
    private(set) var currentItem: Video?

    func loadVideo(_ video: Video) {
        currentItem = video
        let playerItem = AVPlayerItem(url: video.url)
        player.replaceCurrentItem(with: playerItem)
    }

    func play() {
        player.play()
        isPlaying = true
    }

    func pause() {
        player.pause()
        isPlaying = false
    }

    func reset() {
        player.replaceCurrentItem(with: nil)
        currentItem = nil
        isPlaying = false
    }
}
```

### 7.4 visionOS-Specific Adaptations

```swift
import SwiftUI

@main
struct DestinationVideoApp: App {
    @State private var playerModel = PlayerModel()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(playerModel)
        }

        #if os(visionOS)
        ImmersiveSpace(id: "ImmersiveVideoSpace") {
            ImmersiveEnvironmentView()
                .environment(playerModel)
        }
        .immersionStyle(
            selection: .constant(.progressive),
            in: .progressive
        )
        #endif
    }
}
```

#### Opening an Immersive Space for Video

```swift
struct VideoDetailView: View {
    @Environment(PlayerModel.self) var playerModel
    @Environment(\.openImmersiveSpace) var openImmersiveSpace
    @Environment(\.dismissImmersiveSpace) var dismissImmersiveSpace

    let video: Video

    var body: some View {
        Button("Play in Immersive Mode") {
            Task {
                playerModel.loadVideo(video)
                await openImmersiveSpace(id: "ImmersiveVideoSpace")
                playerModel.play()
            }
        }
    }
}
```

### 7.5 Full-Window Presentation Pattern

Switch between inline browsing and full-window video based on presentation state:

```swift
enum Presentation { case inline, fullWindow }

// In PlayerModel:
func loadVideo(_ video: Video, presentation: Presentation) {
    self.presentation = presentation
    configureAudioExperience(for: presentation)
    // ... load AVPlayerItem
}

// In ContentView (visionOS):
Group {
    switch player.presentation {
    case .fullWindow:
        PlayerView()
            .immersiveEnvironmentPicker {
                ImmersiveEnvironmentPickerView()
            }
            .onAppear { player.play() }
    default:
        DestinationTabs()
    }
}
```

### 7.6 Spatial Audio Experience Configuration

Configure sound stage size based on presentation mode:

```swift
private func configureAudioExperience(for presentation: Presentation) {
    #if os(visionOS)
    do {
        let experience: AVAudioSessionSpatialExperience
        switch presentation {
        case .inline:
            // Small, focused sound for browsing
            experience = .headTracked(soundStageSize: .small, anchoringStrategy: .automatic)
        case .fullWindow:
            // Large, immersive sound for watching
            experience = .headTracked(soundStageSize: .large, anchoringStrategy: .automatic)
        }
        try AVAudioSession.sharedInstance().setIntendedSpatialExperience(experience)
    } catch {
        logger.error("Unable to set spatial experience: \(error.localizedDescription)")
    }
    #endif
}
```

### 7.7 DockingRegionComponent & Immersive Environment

Position the video player within an immersive RealityKit environment:

```swift
// DockingRegionComponent - RealityKit component placed in Reality Composer Pro
// Defines where the system video player docks in the immersive scene

// Immersive environment with brightness control:
ImmersiveSpace(id: ImmersiveEnvironmentView.id) {
    ImmersiveEnvironmentView()
        .onAppear {
            contentBrightness = immersiveEnvironment.contentBrightness
            surroundingsEffect = immersiveEnvironment.surroundingsEffect
        }
        .preferredSurroundingsEffect(surroundingsEffect)
}
.immersiveContentBrightness(contentBrightness)  // Controls content brightness in immersion
.immersionStyle(selection: .constant(.progressive), in: .progressive)
```

### 7.8 SharePlay Video Coordination

```swift
// Actor for thread-safe SharePlay management
actor WatchingCoordinator {
    private typealias WatchingSession = GroupSession<WatchingActivity>
    private weak var coordinator: AVPlayerPlaybackCoordinator?

    private var liveSession: WatchingSession? {
        didSet {
            guard let liveSession else { return }
            coordinator?.coordinateWithSession(liveSession)
        }
    }
}
```

### 7.9 Multiplatform Considerations

| Feature | visionOS | iOS | tvOS |
|---|---|---|---|
| Stereoscopic 3D | Yes (MV-HEVC) | No (plays mono) | No |
| Immersive spaces | Yes | No | No |
| Docking | Yes | No | No |
| Spatial audio | Personalized | Standard | Standard |
| `AVPlayerViewController` | Yes | Yes | Yes |

---

## 8. Apple Projected Media Profile (APMP) -- Code Patterns (WWDC25-297)

Source: [Learn about the Apple Projected Media Profile](https://developer.apple.com/videos/play/wwdc2025/297/)

### 8.1 Recognize Spherical V1/V2 Content as APMP

Assets using legacy Spherical Metadata V1/V2 signaling can be recognized as APMP-compatible using `AVURLAssetShouldParseExternalSphericalTagsKey`:

```swift
import AVFoundation

func wasConvertedFromSpherical(url: URL) async throws -> Bool {
    let assetOptions = [AVURLAssetShouldParseExternalSphericalTagsKey: true]
    let urlAsset = AVURLAsset(url: url, options: assetOptions)

    let track = try await urlAsset.loadTracks(withMediaType: .video).first!
    let formatDescription = try await track.load(.formatDescriptions).first
    let wasConvertedFromSpherical = formatDescription?.extensions[.convertedFromExternalSphericalTags]

    return wasConvertedFromSpherical != nil
}
```

### 8.2 Convert Wide FOV Content with ParametricImmersiveAssetInfo

Use `ImmersiveMediaSupport` framework to detect and convert compatible action camera content:

```swift
import ImmersiveMediaSupport

func upliftIntoParametricImmersiveIfPossible(url: URL) async throws -> AVMutableMovie {
    let movie = try AVMutableMovie(url: url)
    let assetInfo = try await ParametricImmersiveAssetInfo(asset: movie)
    if assetInfo.isConvertible {
        guard let newDescription = assetInfo.requiredFormatDescription else {
            fatalError("no format description for convertible asset")
        }
        let videoTracks = try await movie.loadTracks(withMediaType: .video)
        guard let videoTrack = videoTracks.first,
              let currentDescription = try await videoTrack.load(.formatDescriptions).first
        else {
            fatalError("missing format description for video track")
        }
        videoTrack.replaceFormatDescription(currentDescription, with: newDescription)
    }
    return movie
}
```

### 8.3 Classify Projected & Immersive Video

Use `AVAssetPlaybackAssistant` to identify APMP or Apple Immersive Video:

```swift
import AVFoundation

func classifyProjectedMedia(movieURL: URL) async -> (containsNonRectilinearVideo: Bool, containsAppleImmersiveVideo: Bool) {
    let asset = AVMovie(url: movieURL)
    let assistant = AVAssetPlaybackAssistant(asset: asset)
    let options = await assistant.playbackConfigurationOptions
    return (options.contains(.nonRectilinearProjection), options.contains(.appleImmersiveVideo))
}
```

### 8.4 Inspect Projection Kind and View Packing

```swift
import AVFoundation
import CoreMedia

func handleProjectionAndViewPackingKind(_ movieURL: URL) async throws {
    let movie = AVMovie(url: movieURL)
    let track = try await movie.loadTracks(withMediaType: .video).first!
    let mediaCharacteristics = try await track.load(.mediaCharacteristics)

    if mediaCharacteristics.contains(.indicatesNonRectilinearProjection) {
        let formatDescriptions = try await track.load(.formatDescriptions)
        for formatDesc in formatDescriptions {
            if let projectionKind = formatDesc.extensions[.projectionKind] {
                if projectionKind == .projectionKind(.equirectangular) {
                    // handle equirectangular (360) video
                } else if projectionKind == .projectionKind(.halfEquirectangular) {
                    // handle 180 video
                } else if projectionKind == .projectionKind(.parametricImmersive) {
                    // handle parametric wide FOV video
                } else if projectionKind == .projectionKind(.appleImmersiveVideo) {
                    // handle Apple Immersive Video
                }
            }
            if let viewPackingKind = formatDesc.extensions[.viewPackingKind] {
                if viewPackingKind == .viewPackingKind(.sideBySide) {
                    // handle side by side
                } else if viewPackingKind == .viewPackingKind(.overUnder) {
                    // handle over under
                }
            }
        }
    }
}
```

### 8.5 Edit Stereoscopic Video with AVVideoComposition + CMTaggedBuffers

```swift
// Specify outputBufferDescription for a stereoscopic pair
var config = try await AVVideoComposition.Configuration(for: asset)
config.outputBufferDescription = [[.stereoView(.leftEye)], [.stereoView(.rightEye)]]
let videoComposition = AVVideoComposition(configuration: config)

// Finish an asyncVideoCompositionRequest with tagged buffers
func startRequest(_ asyncVideoCompositionRequest: AVAsynchronousVideoCompositionRequest) {
    var taggedBuffers: [CMTaggedDynamicBuffer] = []
    let MVHEVCLayerIDs = [0, 1]
    let eyes: [CMStereoViewComponents] = [.leftEye, .rightEye]

    for (layerID, eye) in zip(MVHEVCLayerIDs, eyes) {
        let pixelBuffer = asyncVideoCompositionRequest.sourceReadOnlyPixelBuffer(byTrackID: 0)
        let tags: [CMTag] = [.videoLayerID(Int64(layerID)), .stereoView(eye)]
        let buffer = CMTaggedDynamicBuffer(tags: tags, content: .pixelBuffer(pixelBuffer!))
        taggedBuffers.append(buffer)
    }
    asyncVideoCompositionRequest.finish(withComposedTaggedBuffers: taggedBuffers)
}
```

### 8.6 Write APMP Video with AVAssetWriter

```swift
// Writing monoscopic 360 video with equirectangular projection
let outputSettings: [String: Any] = [
    AVVideoCodecKey: AVVideoCodecType.hevc,
    AVVideoWidthKey: 7680,
    AVVideoHeightKey: 3840,
    AVVideoCompressionPropertiesKey: [
        AVVideoCompressionPropertyKey.projectionKind: CMProjectionKind.equirectangular
    ]
]
let writerInput = AVAssetWriterInput(mediaType: .video, outputSettings: outputSettings)
```

### 8.7 avconvert Command-Line Conversion (macOS 26)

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

Also available as a Finder action: Ctrl-click video files → Convert to APMP.

### 8.8 APMP Publishing Recommendations

| Parameter | Recommendation |
|---|---|
| **Codec** | HEVC Main or Main 10, 4:2:0 chroma |
| **Color** | Rec 709 or P3-D65 |
| **Mono resolution** | Up to 7680 × 3840 (10-bit) |
| **Stereo resolution** | 4320 × 4320 per eye |
| **Frame rate** | 30 fps for 10-bit 8K mono / 4K stereo |
| **Peak bitrate** | ≤ 150 Mbps |

#### HLS Manifest for Stereoscopic 180

```
#EXTM3U
#EXT-X-VERSION:7
#EXT-X-STREAM-INF:BANDWIDTH=...,REQ-VIDEO-LAYOUT="CH-STEREO",VIDEO-PROJECTION="HALF-EQUIRECTANGULAR"
stream.m3u8
```

### 8.9 Apple Positional Audio Codec (APAC) for APMP

APAC encodes ambisonic audio for immersive spatial audio with APMP video.

```swift
// Minimal outputSettings for 1st order ambisonics (4 channels)
let audioSettings: [String: Any] = [
    AVFormatIDKey: kAudioFormatAPAC,
    AVNumberOfChannelsKey: 4,
    AVSampleRateKey: 48000,
    AVEncoderBitRateKey: 384_000  // 384 kbps for 1st order
]
// 2nd order: 9 channels, 512 kbps recommended
// 3rd order: 16 channels, 768 kbps recommended
```

**APAC supported on:** All Apple platforms except watchOS.

### 8.10 APMP VEXU Box Structure

The `vexu` (Video Extended Usage) box in QuickTime/ISOBMFF signals projection metadata:

| Box | Purpose |
|---|---|
| **Projection box** | Signals projection type (equirectangular, half-equirectangular, parametricImmersive) |
| **Lens collection box** | Intrinsics, extrinsics, lens distortion for ParametricImmersive |
| **View packing box** | Eye arrangement (side-by-side, over-under) |
| **Stereo view box** | Mono vs stereo signaling |

Minimal monoscopic 360: Projection box with `ProjectionKind.equirectangular`.
Stereoscopic 180: Stereo view box + Projection box with `ProjectionKind.halfEquirectangular`.

### 8.11 Automatic APMP Conversion (visionOS 26)

These formats are auto-converted to APMP when opened on Vision Pro:

| Source | Conversion |
|---|---|
| Canon EOS VR (via EOS VR Utility) | → 180° APMP |
| GoPro MAX, Insta360 X5 | → 360° APMP |
| Google Spherical Video V1/V2 | → 180°/360° APMP |
| GoPro HERO13, Insta360 Ace Pro 2 | → Wide FOV APMP |

---

## 9. Apple Immersive Video Authoring (WWDC25-403)

Source: [Learn about Apple Immersive Video technologies](https://developer.apple.com/videos/play/wwdc2025/403/)

### 9.1 AIVU File Format

Apple Immersive Video Universal (AIVU) is a container for Apple Immersive Video:
- Contains output video with `PresentationDescriptor` muxed in
- Includes `VenueDescriptor` as metadata
- Playable from Files app via Quick Look on visionOS
- Best way to ingest/share Apple Immersive content

### 9.2 VenueDescriptor & ImmersiveCamera

The `VenueDescriptor` type in `ImmersiveMediaSupport` describes the combination of cameras used in a venue:

- Holds references to cameras and camera view model
- Ability to add/remove cameras
- Reference to AIMEData (Apple Immersive Media Embedded)
- Save to URL capability

Each `ImmersiveCamera` calibration includes:
- **Edge blend mask** -- alpha mask for content edges
- **Camera origin position** information
- **Custom backdrop environments**
- Unique factory calibration per lens

### 9.3 Read VenueDescriptor from AIVU File

```swift
import AVFoundation
import ImmersiveMediaSupport

func readAIMEData(from aivuFile: URL) async throws -> VenueDescriptor? {
    let avAsset = AVURLAsset(url: aivuFile)
    let metadata = try await avAsset.load(.metadata)
    let aimeData = metadata.filter({ $0.identifier == .quickTimeMetadataAIMEData }).first
    if let dataValue = try await aimeData?.load(.value) as? NSData {
        return try await VenueDescriptor(aimeData: dataValue as Data)
    }
    return nil
}
```

### 9.4 Read PresentationDescriptor (Timed Metadata)

```swift
import AVFoundation
import ImmersiveMediaSupport

func presentation(timedMetadata: [AVTimedMetadataGroup]) async throws -> [PresentationDescriptor] {
    var presentations: [PresentationDescriptor] = []
    for group in timedMetadata {
        for metadata in group.items {
            if metadata.identifier == .quickTimeMetadataPresentationImmersiveMedia {
                if let data = try await metadata.load(.dataValue) {
                    presentations.append(
                        try JSONDecoder().decode(PresentationDescriptor.self, from: data)
                    )
                }
            }
        }
    }
    return presentations
}
```

Use `AVPlayerItemMetadataOutput` to get the timed metadata groups during playback.

### 9.5 Write Apple Immersive Video (Create AIVU)

**Projection kind must be `.appleImmersiveVideo`** (parametric kind specific to AIV).

#### Write VenueDescriptor as AVMetadataItem

```swift
func getMetadataItem(from metadata: VenueDescriptor) async throws -> AVMetadataItem {
    let aimeData = try await metadata.aimeData
    let aimeMetadataItem = AVMutableMetadataItem()
    aimeMetadataItem.identifier = .quickTimeMetadataAIMEData
    aimeMetadataItem.dataType = String(kCMMetadataBaseDataType_RawData)
    aimeMetadataItem.value = aimeData as NSData
    return aimeMetadataItem
}
```

#### Write PresentationCommands as Timed Metadata

```swift
func getMetadataItem(reader: PresentationDescriptorReader,
                     time: CMTime, frameDuration: CMTime) -> AVMetadataItem? {
    let commands = reader.outputPresentationCommands(for: time) ?? []
    if commands.isEmpty { return nil }

    let descriptor = PresentationDescriptor(commands: commands)
    let encodedData = try JSONEncoder().encode(descriptor)
    let presentationMetadata = AVMutableMetadataItem()
    presentationMetadata.identifier = .quickTimeMetadataPresentationImmersiveMedia
    presentationMetadata.dataType = String(kCMMetadataBaseDataType_RawData)
    presentationMetadata.value = encodedData as NSData
    presentationMetadata.time = time
    presentationMetadata.duration = frameDuration
    return presentationMetadata
}
```

### 9.6 Validate AIVU Files

```swift
import ImmersiveMediaSupport

func validAIVU(file aivuFile: URL) async throws -> Bool {
    return try await AIVUValidator.validate(url: aivuFile)
}
```

### 9.7 Save AIME File for HLS Distribution

```swift
let aimeFile = FileManager.default.temporaryDirectory.appendingPathComponent("primary.aime")
try await venueDescriptor.save(to: aimeFile)
// Copy .aime file alongside HLS playlist
```

### 9.8 PresentationCommands

Dynamic metadata commands muxed per video frame:

| Command | Purpose |
|---|---|
| **Camera calibration** | Which calibration to use for a given frame |
| **Shot flop** | Flop image + swap eyes over Y-axis (handled automatically by visionOS) |
| **Fades** | Dynamically rendered, not baked into video frame |

### 9.9 Apple Immersive Video Publishing Specs

| Parameter | Recommendation |
|---|---|
| **Resolution** | 4320 × 4320 per eye |
| **Frame rate** | 90 fps |
| **Color space** | P3-D65-PQ |
| **Audio** | Apple Spatial Audio (APAC) |
| **Avg bandwidth** | 25 – 100 Mbps |
| **Peak bandwidth** | 50 – 150 Mbps |

#### HLS Multivariant Playlist Requirements

- HLS version 12 or higher
- `EXT-X-VENUE-DESCRIPTION-DATA-ID` pointing to `.aime` file
- Content type: fully immersive
- `REQ-VIDEO-LAYOUT`: stereo video + Apple Immersive Video projection
- APAC audio codec

### 9.10 Apple Spatial Audio Format (ASAF)

ASAF is a new production audio format for Apple Immersive Video:

- Carried inside broadcast Wave files with linear PCM + metadata
- Completely adaptive rendering (object position, orientation, listener position)
- Not baked -- sounds from all directions, any position, any distance
- Supports: point sources, higher-order ambisonics, channels, objects, dialogue, binaural, interactive elements

**Production → Delivery pipeline:** ASAF (broadcast WAV) → encode to APAC (MP4) → stream via HLS.

ASAF content created with: Apple Pro Tools plugins (per-user license) or Blackmagic DaVinci Resolve Studio.

### 9.11 ImmersiveMediaRemotePreviewSender/Receiver

For editorial workflows -- preview Apple Immersive Video from Mac on Apple Vision Pro:

- `ImmersiveMediaRemotePreviewSender` sends frames from Mac
- `ImmersiveMediaRemotePreviewReceiver` receives on visionOS
- Lower bitrate performance -- for quick editorial previews
- Supports sending to multiple receivers
- Uses custom compositor for live previewing

### 9.12 Apple Immersive Video Content Pipeline

1. **Capture** → Blackmagic URSA Cine Immersive (8160 × 7200 per eye, 90 fps, 210° H × 180° V)
2. **Edit** → DaVinci Resolve Studio
3. **Preview/Validate** → Apple Immersive Video Utility (macOS + visionOS)
4. **Segment/Distribute** → Compressor → HLS

---

## 10. Video Profiles Overview (WWDC25-304)

Source: [Explore video experiences for visionOS](https://developer.apple.com/videos/play/wwdc2025/304/)

### 10.1 Video Profiles Comparison

| Profile | Projection | Capture | Stereo | H-FOV | Presentation |
|---|---|---|---|---|---|
| **2D** | Rectilinear | Any camera | No | Flat screen | Inline, Expanded, Docked |
| **3D** | Rectilinear | Pro stereo rigs | Yes | Flat screen | Expanded, Docked |
| **Spatial Video** | Rectilinear + metadata | iPhone 15 Pro+, Vision Pro, Canon R7/R50 | Yes | Flat screen | Portal (windowed), Immersive (true scale) |
| **180°** | Half-equirectangular | Canon EOS VR, etc. | Typically yes | 180° | Expanded, Immersive |
| **360°** | Equirectangular | GoPro MAX, Insta360 X5 | Typically mono | 360° | Expanded, Immersive |
| **Wide FOV** | Parametric Immersive | GoPro HERO13, Insta360 Ace Pro 2 | Typically mono | 120°–180° | Expanded, Immersive |
| **Apple Immersive** | Parametric (calibrated) | URSA Cine Immersive | Yes | Up to 210° | Expanded, Immersive |

### 10.2 Per-Frame Dynamic Mask (visionOS 26)

New in visionOS 26 for 2D/3D videos -- animate frame size and aspect ratio per-frame:

- Accentuate story points by changing framing
- Combine archival and modern footage without letterboxing/pillarboxing
- Only possible on spatial computing (no fixed screen bounds)

See: "Rectangular Mask Payload Metadata" document on developer.apple.com.

### 10.3 Spatial Video Framework Support (visionOS 26)

| Framework | Spatial Video Support | Notes |
|---|---|---|
| **QuickLook PreviewApplication** | visionOS 2+ | Spatial styling |
| **QLPreviewController** | visionOS 26 | New support |
| **AVKit** | visionOS 26 | New spatial styling |
| **RealityKit VideoPlayerComponent** | visionOS 26 | `.spatial` mode |
| **Safari / WebKit** | visionOS 26 | New support |
| **HLS** | visionOS 26 | Streaming spatial video |

### 10.4 High Motion Detection (visionOS 26)

Automatic in QuickLook, AVKit, and RealityKit for all APMP profiles:
- System reduces immersion when high camera motion detected
- More comfortable for viewers during action scenes
- User can customize sensitivity in Settings app

### 10.5 Spatial Photos in RealityKit (visionOS 26)

New APIs for displaying spatial photos and generating 3D scenes from 2D:

- `ImagePresentationComponent` -- display spatial photos in RealityKit
- `Spatial3DImage` -- convert 2D photos to spatial 3D scenes

### 10.6 Multi-View Video (visionOS 2+)

Multiple camera angles of a single event displayed simultaneously:
- Each view is a separate video track
- User can switch or view multiple angles at once

### 10.7 MV-HEVC Efficiency

MV-HEVC encodes each eye into its own pixel buffer in a single video track:
- Compresses one eye relative to the other (encoding only differences)
- Smaller encoded size per frame vs side-by-side frame packing
- Particularly important for streaming stereo video

---

## 11. Immersive Video Playback Patterns (WWDC25-296)

Source: [Support immersive video playback in visionOS apps](https://developer.apple.com/videos/play/wwdc2025/296/)

### 11.1 AVKit: Disable Automatic Transition to Immersive

Use `AVExperienceController` to keep expanded (portal) view without auto-transitioning:

```swift
import AVKit

let controller = AVPlayerViewController()
let experienceController = controller.experienceController
experienceController.allowedExperiences = .recommended(including: [.expanded, .immersive])
experienceController.configuration.expanded.automaticTransitionToImmersive = .none
await experienceController.transition(to: .expanded)
```

### 11.2 AVKit: Explicit Transition to Immersive

```swift
import AVKit

let controller = AVPlayerViewController()
let experienceController = controller.experienceController
experienceController.allowedExperiences = .recommended(including: [.immersive])

let myScene = getMyPreferredWindowUIScene()
experienceController.configuration.placement = .over(scene: myScene)
await experienceController.transition(to: .immersive)
```

### 11.3 AVExperienceController.Delegate

```swift
// Delegate protocol with 3 methods:
func didChangeAvailableExperiences()     // e.g., immersive unavailable for 2D content
func prepareForTransitionUsing()         // async preparation before transition
func didChangeTransitionContext()        // transition finalized
```

### 11.4 RealityKit: Portal Video (Windowed Immersive)

Portal mode displays immersive video in a windowed view. Default mesh height is 1 meter. Scale uniformly on X/Y. Use in `WindowGroup` (shared space) or `ImmersiveSpace` with `.mixed` style.

```swift
import AVFoundation
import RealityKit
import SwiftUI

struct PortalVideoView: View {
    var body: some View {
        RealityView { content in
            guard let url = URL(string: "https://cdn.example.com/My180.m3u8") else { return }
            let player = AVPlayer(playerItem: AVPlayerItem(url: url))
            let videoEntity = Entity()
            var videoPlayerComponent = VideoPlayerComponent(avPlayer: player)
            videoPlayerComponent.desiredImmersiveViewingMode = .portal
            videoEntity.components.set(videoPlayerComponent)
            videoEntity.scale *= 0.4
            content.add(videoEntity)
        }
    }
}
```

### 11.5 RealityKit: Progressive Immersion

Progressive mode lets users control immersion with the Digital Crown. Preferred over `.full` for APMP and Apple Immersive Video.

```swift
import AVFoundation
import RealityKit
import SwiftUI

struct ProgressiveVideoView: View {
    var body: some View {
        RealityView { content in
            guard let url = URL(string: "https://cdn.example.com/My180.m3u8") else { return }
            let player = AVPlayer(playerItem: AVPlayerItem(url: url))
            let videoEntity = Entity()
            var videoPlayerComponent = VideoPlayerComponent(avPlayer: player)
            videoPlayerComponent.desiredImmersiveViewingMode = .progressive
            videoEntity.components.set(videoPlayerComponent)
            content.add(videoEntity)
        }
    }
}

@main
struct ImmersiveVideoApp: App {
    var body: some Scene {
        ImmersiveSpace {
            ProgressiveVideoView()
        }
        .immersionStyle(
            selection: .constant(.progressive(0.1...1, initialAmount: 1.0)),
            in: .progressive
        )
    }
}
```

### 11.6 RealityKit: Spatial Video Portal

Opt into spatial styling with `.spatial` mode for depth effect. Combines spatial video metadata with portal presentation.

```swift
struct PortalSpatialVideoView: View {
    var body: some View {
        RealityView { content in
            let url = Bundle.main.url(forResource: "MySpatialVideo", withExtension: "mov")!
            let player = AVPlayer(url: url)
            let videoEntity = Entity()
            var videoPlayerComponent = VideoPlayerComponent(avPlayer: player)
            videoPlayerComponent.desiredViewingMode = .stereo
            videoPlayerComponent.desiredSpatialVideoMode = .spatial
            videoPlayerComponent.desiredImmersiveViewingMode = .portal
            videoEntity.components.set(videoPlayerComponent)
            videoEntity.scale *= 0.4
            content.add(videoEntity)
        }
    }
}
```

### 11.7 RealityKit: Spatial Video Full Immersion

Immersive spatial video renders at fixed size based on content FOV. Not head-locked -- requires explicit entity positioning.

```swift
struct ImmersiveSpatialVideoView: View {
    var body: some View {
        RealityView { content in
            let url = Bundle.main.url(forResource: "MySpatialVideo", withExtension: "mov")!
            let player = AVPlayer(url: url)
            let videoEntity = Entity()
            var videoPlayerComponent = VideoPlayerComponent(avPlayer: player)
            videoPlayerComponent.desiredViewingMode = .stereo
            videoPlayerComponent.desiredSpatialVideoMode = .spatial
            videoPlayerComponent.desiredImmersiveViewingMode = .full
            videoEntity.position = [0, 1.5, -1]
            videoEntity.components.set(videoPlayerComponent)
            content.add(videoEntity)
        }
    }
}

@main
struct SpatialVideoApp: App {
    var body: some Scene {
        ImmersiveSpace {
            ImmersiveSpatialVideoView()
        }
        .immersionStyle(selection: .constant(.mixed), in: .mixed)
        .immersiveEnvironmentBehavior(.coexist)
    }
}
```

### 11.8 Comfort Mitigation Events

Automatic motion detection for APMP content. `.reduceImmersion` only available during progressive mode.

```swift
// Subscribe to VideoComfortMitigationDidOccur event
switch event.comfortMitigation {
case .reduceImmersion:
    // Default behavior -- only during progressive rendering
    break
case .play:
    // No action needed
    break
case .pause:
    // Show custom pause dialog
    break
}
```

### 11.9 VideoPlayerComponent Events (visionOS 26)

| Event | Purpose |
|---|---|
| `ImmersiveViewingModeDidChange` | Immersive mode changed |
| `ImmersiveViewingModeWillTransition` / `DidTransition` | Toggle UI visibility during transitions |
| `SpatialVideoModeDidChange` | Spatial mode changed |
| `VideoComfortMitigationDidOccur` | Comfort mitigation triggered |
| `ContentTypeDidChange` | Video profile type changed (detects APMP) |

### 11.10 ModelSortGroupComponent for Co-Planar UI

Resolve undefined sorting when custom UI overlaps video mesh:

```swift
// Add to entities that need correct sort ordering with video
entity.components.set(ModelSortGroupComponent(group: .init(), order: 1))
// Use planarUIPlacement category for UI on top of video
```

### 11.11 Immersive Viewing Mode Decision Guide

| Mode | ImmersionStyle | Use Case | Comfort Mitigation |
|---|---|---|---|
| `.portal` | `.mixed` or WindowGroup | Preview, gallery, embedded | Not needed |
| `.progressive` | `.progressive` | Preferred for APMP/AIV | `.reduceImmersion` available |
| `.full` | `.full` or `.mixed` | Legacy; spatial video only | Not available |

---

## 12. ImagePresentationComponent (WWDC25-287)

Source: [What's new in RealityKit](https://developer.apple.com/videos/play/wwdc2025/287/)

### 12.1 Present a 2D Photo

```swift
guard let url = Bundle.main.url(forResource: "my2DPhoto", withExtension: "heic") else { return }
let component = try await ImagePresentationComponent(contentsOf: url)
let entity = Entity()
entity.components.set(component)
```

### 12.2 Spatial Photo (Windowed)

```swift
guard let url = Bundle.main.url(forResource: "mySpatialPhoto", withExtension: "heic") else { return }
var component = try await ImagePresentationComponent(contentsOf: url)
if component.availableViewingModes.contains(.spatialStereo) {
    component.desiredViewingMode = .spatialStereo
}
entity.components.set(component)
```

### 12.3 Spatial Photo (Immersive)

```swift
var component = try await ImagePresentationComponent(contentsOf: url)
if component.availableViewingModes.contains(.spatialStereoImmersive) {
    component.desiredViewingMode = .spatialStereoImmersive
}
entity.components.set(component)
```

### 12.4 Spatial Scene (Generate 3D from 2D)

```swift
let spatial3DImage = try await ImagePresentationComponent.Spatial3DImage(contentsOf: url)
var component = ImagePresentationComponent(spatial3DImage: spatial3DImage)

// Generate the spatial scene (takes a few seconds)
try await spatial3DImage.generate()

if component.availableViewingModes.contains(.spatial3D) {
    component.desiredViewingMode = .spatial3D
}
entity.components.set(component)
```

### 12.5 Spatial Scene with Progress Animation

Set `desiredViewingMode` before calling `generate()` to show a loading animation:

```swift
let spatial3DImage = try await ImagePresentationComponent.Spatial3DImage(contentsOf: url)
var component = ImagePresentationComponent(spatial3DImage: spatial3DImage)
component.desiredViewingMode = .spatial3D  // Shows progress animation during generation
entity.components.set(component)
try await spatial3DImage.generate()
```

### 12.6 Viewing Modes Summary

| Mode | Source | Description |
|---|---|---|
| (default) | Any image | 2D / monoscopic presentation |
| `.spatialStereo` | Spatial photo | Windowed stereoscopic |
| `.spatialStereoImmersive` | Spatial photo | Immersive stereoscopic |
| `.spatial3D` | Any 2D image | Windowed spatial scene (generated 3D) |
| `.spatial3DImmersive` | Any 2D image | Immersive spatial scene |

**Sample Code:** "Presenting images in RealityKit" on developer.apple.com

---
