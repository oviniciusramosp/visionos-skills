# API Reference

## 8. Key API Quick Reference

### 8.1 Frameworks

| Framework | Purpose | Availability |
|---|---|---|
| `AVKit` | System video player UI | visionOS 1.0+ |
| `AVFoundation` | Media reading, writing, playback engine | visionOS 1.0+ |
| `RealityKit` | 3D scene rendering, `VideoPlayerComponent` | visionOS 1.0+ |
| `QuickLook` | File previewing (USDZ, spatial photos/videos) | visionOS 1.0+ |
| `ImageIO` | Spatial photo reading/writing | visionOS 1.0+ |
| `ImmersiveMediaSupport` | Professional immersive video tools | visionOS 26 / macOS 26 |

### 8.2 Key Types

| Type | Framework | Purpose |
|---|---|---|
| `AVPlayerViewController` | AVKit | System video player with spatial support |
| `AVExperienceController` | AVKit | Manages embedded/expanded/immersive transitions |
| `VideoPlayerComponent` | RealityKit | Video in RealityKit 3D scenes |
| `AVAssetWriter` | AVFoundation | Writing MV-HEVC spatial video |
| `AVAssetReader` | AVFoundation | Reading MV-HEVC spatial video |
| `AVPlayerVideoOutput` | AVFoundation | Real-time stereo frame access |
| `AVAssetWriterInputTaggedPixelBufferGroupAdaptor` | AVFoundation | Writing tagged stereo buffers |
| `AVVideoComposition` | AVFoundation | Stereoscopic video editing with tagged buffers |
| `AVAssetPlaybackAssistant` | AVFoundation | Classify APMP / Apple Immersive Video assets |
| `CMTaggedBuffer` | CoreMedia | Tagged left/right eye pixel buffers |
| `CMTaggedDynamicBuffer` | CoreMedia | Dynamic tagged buffers for editing workflows |
| `ParametricImmersiveAssetInfo` | ImmersiveMediaSupport | Convert wide FOV camera content to APMP |
| `VenueDescriptor` | ImmersiveMediaSupport | Camera combination for Apple Immersive Video |
| `PresentationDescriptor` | ImmersiveMediaSupport | Per-frame timed metadata commands |
| `AIVUValidator` | ImmersiveMediaSupport | Validate AIVU files |
| `ImmersiveMediaRemotePreviewSender` | ImmersiveMediaSupport | Send AIV preview frames to Vision Pro |
| `ImmersiveMediaRemotePreviewReceiver` | ImmersiveMediaSupport | Receive AIV preview on visionOS |
| `ImagePresentationComponent` | RealityKit | Display spatial photos (visionOS 26) |
| `Spatial3DImage` | RealityKit | Convert 2D to spatial 3D scene (visionOS 26) |
| `PreviewApplication` | QuickLook | Out-of-process spatial preview |
| `QLPreviewController` | QuickLook | In-app spatial preview |
| `CGImageDestination` | ImageIO | Writing spatial photos |
| `CGImageSource` | ImageIO | Reading spatial photos |

### 8.3 Key Events (RealityKit, visionOS 26)

| Event | Purpose |
|---|---|
| `VideoPlayerEvents.SpatialVideoModeDidChange` | Spatial video mode changed |
| `VideoPlayerEvents.VideoComfortMitigationDidOccur` | System applied comfort mitigation for high motion |

### 8.4 Key Properties (VideoPlayerComponent)

| Property | Type | Purpose |
|---|---|---|
| `desiredSpatialVideoMode` | `SpatialVideoMode` | `.screen` or `.spatial` |
| `spatialVideoMode` | `SpatialVideoMode` | Current (read-only) mode |
| `desiredImmersiveViewingMode` | `ImmersiveViewingMode` | `.portal`, `.progressive`, or `.full` |
| `desiredViewingMode` | `ViewingMode` | Usually auto-detected (mono/stereo) |

### 8.5 Key Metadata Identifiers (AVFoundation)

| Identifier | Purpose |
|---|---|
| `.quickTimeMetadataAIMEData` | Apple Immersive Media Embedded data (VenueDescriptor) |
| `.quickTimeMetadataPresentationImmersiveMedia` | Per-frame PresentationDescriptor commands |
| `.convertedFromExternalSphericalTags` | Format desc extension indicating spherical→APMP conversion |
| `.projectionKind` | Format desc extension for projection type |
| `.viewPackingKind` | Format desc extension for eye packing (side-by-side, over-under) |

### 8.6 Projection Kinds

| Kind | Use Case |
|---|---|
| `.equirectangular` | 360° video |
| `.halfEquirectangular` | 180° video |
| `.parametricImmersive` | Wide FOV video (action cameras) |
| `.appleImmersiveVideo` | Apple Immersive Video (calibrated cameras) |

### 8.7 WWDC Session References

| Session | Year | Topic |
|---|---|---|
| Create a great spatial playback experience | WWDC23 | AVKit video playback for visionOS |
| Deliver video content for spatial experiences | WWDC23 | MV-HEVC and spatial video format |
| Discover Quick Look for spatial computing | WWDC23 | Quick Look on visionOS |
| Build compelling spatial photo and video experiences | WWDC24 | Spatial photo/video APIs |
| What's new in Quick Look for visionOS | WWDC24 | PreviewApplication, QLPreviewController updates |
| Enhance the immersion of media viewing in custom environments | WWDC24 | Docking regions, custom environments |
| Explore multiview video playback in visionOS | WWDC24 | Multiview MV-HEVC details |
| Support immersive video playback in visionOS apps | WWDC25-296 | AVExperienceController transitions, VideoPlayerComponent immersive modes (.portal/.progressive/.full), comfort mitigation, ModelSortGroupComponent planarUIPlacement |
| Learn about the Apple Projected Media Profile | WWDC25-297 | APMP format, VEXU box, APAC audio, reading/writing/editing |
| Explore video experiences for visionOS | WWDC25-304 | Video profiles comparison, dynamic masks, high motion detection |
| Learn about Apple Immersive Video technologies | WWDC25-403 | AIVU, VenueDescriptor, ASAF, APAC, ImmersiveMediaSupport |

### 8.6 Sample Code Projects

| Project | Purpose |
|---|---|
| **Destination Video** | Multiplatform video player with immersive spaces |
| **Converting side-by-side 3D video to multiview HEVC** | MV-HEVC encoding pipeline |
| **Writing spatial photos** | ImageIO spatial photo creation |
| **Building an immersive media viewing experience** | Immersive video playback |
| **Authoring Apple Immersive Video** | ImmersiveMediaSupport framework usage |
