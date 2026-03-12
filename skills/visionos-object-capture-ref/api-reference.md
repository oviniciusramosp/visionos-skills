# Object Capture API Reference

## PhotogrammetrySession

```swift
@available(macOS 12.0, iOS 17.0, *)
class PhotogrammetrySession
```

Manages the reconstruction of 3D models from a set of photographs using photogrammetry.

### Static Properties

```swift
static var isSupported: Bool { get }
```

### Initializers

```swift
init(input: URL, configuration: Configuration = Configuration()) throws
init<S: Sequence>(input: S, configuration: Configuration = Configuration()) throws
    where S.Element == PhotogrammetrySample
```

- `input: URL` -- Directory containing images (HEIC, JPEG, PNG) with optional depth/gravity data.
- `input: S` -- Sequence of `PhotogrammetrySample` objects created programmatically.
- `configuration` -- Optional `Configuration` to customize processing behavior.

### Instance Properties

```swift
var outputs: AsyncSequence<Output> { get }
var isProcessing: Bool { get }
```

### Instance Methods

```swift
func process(requests: [Request]) throws
func cancel()
```

---

### PhotogrammetrySession.Configuration

```swift
struct PhotogrammetrySession.Configuration
```

#### Properties

```swift
var checkpointDirectory: URL? { get set }
var featureSensitivity: FeatureSensitivity { get set }
var isObjectMaskingEnabled: Bool { get set }
var sampleOrdering: SampleOrdering { get set }
var ignoreBoundingBox: Bool { get set }
```

#### FeatureSensitivity

```swift
enum PhotogrammetrySession.Configuration.FeatureSensitivity
```

| Case | Description |
|------|-------------|
| `.normal` | Default sensitivity for landmark detection |
| `.high` | Slower but more sensitive; use for featureless or low-contrast objects |

#### SampleOrdering

```swift
enum PhotogrammetrySession.Configuration.SampleOrdering
```

| Case | Description |
|------|-------------|
| `.unordered` | Default. Images are in no particular order |
| `.sequential` | Images are in sequential order (e.g., turntable captures) |

---

### PhotogrammetrySession.Request

```swift
enum PhotogrammetrySession.Request
```

| Case | Signature | Description |
|------|-----------|-------------|
| `.modelFile` | `modelFile(url: URL, detail: Detail, geometry: Geometry? = nil)` | Reconstruct and save to USDZ (file URL) or OBJ (folder URL) |
| `.modelEntity` | `modelEntity(detail: Detail, geometry: Geometry? = nil)` | Reconstruct and return an in-memory `ModelEntity` |
| `.bounds` | `bounds` | Compute bounding box of the reconstructed model |
| `.poses` | `poses` | Estimate camera poses for all input images |
| `.pointCloud` | `pointCloud` | Generate a 3D point cloud from input images |

---

### PhotogrammetrySession.Request.Detail

```swift
enum PhotogrammetrySession.Request.Detail
```

| Case | Triangles | Texture | Platform |
|------|-----------|---------|----------|
| `.preview` | <25k | 1024x1024 | macOS |
| `.reduced` | <50k | 2048x2048 | iOS + macOS |
| `.medium` | <100k | 4096x4096 | macOS |
| `.full` | <250k | 8192x8192 | macOS |
| `.raw` | <30M | 8192x8192 (x16) | macOS |
| `.custom` | configurable | configurable | macOS |

#### Custom Detail

```swift
static func custom(
    meshDecimationTargetFaceCount: Int? = nil,
    textureResolution: TextureResolution? = nil
) -> Detail
```

#### TextureResolution

```swift
enum PhotogrammetrySession.Request.Detail.TextureResolution: Int
```

| Case | Value |
|------|-------|
| `.resolution1024` | 1024 |
| `.resolution2048` | 2048 |
| `.resolution4096` | 4096 |
| `.resolution8192` | 8192 |

---

### PhotogrammetrySession.Request.Geometry

```swift
enum PhotogrammetrySession.Request.Geometry
```

| Case | Description |
|------|-------------|
| `.meshWithTextures` | Default. Textured mesh output |
| `.mesh` | Mesh geometry without textures |

---

### PhotogrammetrySession.Output

```swift
enum PhotogrammetrySession.Output
```

| Case | Signature | Description |
|------|-----------|-------------|
| `.inputComplete` | `inputComplete` | All input images have been ingested |
| `.requestProgress` | `requestProgress(Request, fractionComplete: Double)` | Progress update (0.0 to 1.0) |
| `.requestProgressInfo` | `requestProgressInfo(Request, ProgressInfo)` | Detailed progress information |
| `.requestComplete` | `requestComplete(Request, Result)` | Request finished successfully |
| `.requestError` | `requestError(Request, Error)` | Request failed |
| `.processingComplete` | `processingComplete` | All requests finished |
| `.processingCancelled` | `processingCancelled` | Session was cancelled |
| `.invalidSample` | `invalidSample(id: Int, reason: String)` | An image was rejected |
| `.skippedSample` | `skippedSample(id: Int)` | An image was skipped |
| `.automaticDownsampling` | `automaticDownsampling` | Images were downsampled due to resource constraints |
| `.stitchingIncomplete` | `stitchingIncomplete` | Not all images could be matched/stitched |

---

### PhotogrammetrySession.Result

```swift
enum PhotogrammetrySession.Result
```

| Case | Signature | Description |
|------|-----------|-------------|
| `.modelFile(url:)` | `modelFile(url: URL)` | Path to the generated USDZ/OBJ file |
| `.modelEntity(let entity)` | `modelEntity(ModelEntity)` | In-memory RealityKit entity |
| `.bounds(let bounds)` | `bounds(BoundingBox)` | Axis-aligned bounding box |
| `.poses(let poses)` | `poses(Poses)` | Camera pose estimates |
| `.pointCloud(let cloud)` | `pointCloud(PointCloud)` | 3D point cloud data |

---

## PhotogrammetrySample

```swift
@available(macOS 12.0, iOS 17.0, *)
struct PhotogrammetrySample
```

A single image and associated metadata used as input to photogrammetry.

### Initializers

```swift
init(contentsOf url: URL) async throws
init(id: Int, image: CVPixelBuffer)
init(id: Int, image: CVPixelBuffer, depthData: CVPixelBuffer?, gravity: CMAcceleration?)
```

### Properties

```swift
var id: Int { get }
var image: CVPixelBuffer { get }
var depthData: CVPixelBuffer? { get }
var gravity: CMAcceleration? { get }
```

---

## ObjectCaptureSession

```swift
@available(iOS 17.0, *)
class ObjectCaptureSession : ObservableObject
```

Manages a guided image capture session on iOS devices with LiDAR. Guides the user around an object and auto-captures images from multiple angles.

**Requirements:** LiDAR scanner + A14 Bionic or later.

### Static Properties

```swift
static var isSupported: Bool { get }
```

### Initializers

```swift
init()
```

### Instance Properties

```swift
var state: CaptureState { get }
var stateUpdates: AsyncStream<CaptureState> { get }
var feedback: Set<Feedback> { get }
var feedbackUpdates: AsyncStream<Set<Feedback>> { get }
var isPaused: Bool { get }
var canRequestImageCapture: Bool { get }
var numberOfShotsTaken: Int { get }
var maximumNumberOfInputImages: Int { get }
var userCompletedScanPass: Bool { get }
var isOverCaptureEnabled: Bool { get }
```

### Instance Methods

```swift
func start(imagesDirectory: URL, configuration: Configuration = Configuration())
func startDetecting()
func startCapturing()
func requestImageCapture()
func beginNewScanPass()
func beginNewScanPassAfterFlip()
func finish()
func cancel()
func pause()
func resume()
func resetDetection()
```

### Method Lifecycle

1. `start(imagesDirectory:configuration:)` -- Initialize with output directory
2. `startDetecting()` -- Begin bounding box detection (from `.ready` state)
3. `startCapturing()` -- Begin auto-capture (from `.detecting` state)
4. `beginNewScanPass()` / `beginNewScanPassAfterFlip()` -- Additional passes (from `.capturing` when `userCompletedScanPass` is true)
5. `finish()` -- End capture and save data (from `.capturing`)

---

### ObjectCaptureSession.CaptureState

```swift
enum ObjectCaptureSession.CaptureState
```

| Case | Description |
|------|-------------|
| `.initializing` | Camera feed starting |
| `.ready` | Ready to begin; call `startDetecting()` |
| `.detecting` | Bounding box detection/manipulation; call `startCapturing()` |
| `.capturing` | Auto-capture in progress |
| `.finishing` | Saving outstanding data to disk |
| `.completed` | Capture finished; images ready for reconstruction |
| `.failed(Error)` | Unrecoverable error |

State transitions:
```
initializing -> ready -> detecting -> capturing -> finishing -> completed
                                                 \-> failed(Error)
```

---

### ObjectCaptureSession.Feedback

```swift
enum ObjectCaptureSession.Feedback
```

| Case | Description |
|------|-------------|
| `.environmentLowLight` | Lighting is suboptimal |
| `.environmentTooDark` | Too dark to capture |
| `.movingTooFast` | Device moving too quickly for sharp images |
| `.objectTooClose` | Object is too close to camera |
| `.objectTooFar` | Object is too far from camera |
| `.outOfFieldOfView` | Object not visible in camera feed |
| `.overCapturing` | Exceeded max images for on-device reconstruction |
| `.objectNotFlippable` | Object not suitable for flipping; use multiple height passes |
| `.objectNotDetected` | Automatic object detection failed; manual bounding box needed |

---

### ObjectCaptureSession.Configuration

```swift
struct ObjectCaptureSession.Configuration
```

#### Properties

```swift
var checkpointDirectory: URL? { get set }
var isOverCaptureEnabled: Bool { get set }
```

- `checkpointDirectory` -- Directory for saving/resuming capture state. Must be empty and writable.
- `isOverCaptureEnabled` -- When `true`, captures additional images beyond what on-device reconstruction needs, for higher-quality Mac reconstruction.

---

## ObjectCaptureView

```swift
@available(iOS 17.0, *)
struct ObjectCaptureView<Overlay: View> : View
```

A SwiftUI view that provides a guided camera UI for object capture. Displays the camera feed, bounding box, scanning guidance, and progress indicators.

### Initializers

```swift
init(session: ObjectCaptureSession)
init(session: ObjectCaptureSession, @ViewBuilder cameraFeedOverlay: () -> Overlay)
```

### View Modifiers

```swift
func hideObjectReticle(_ hidden: Bool) -> some View
```

- `hideObjectReticle(_:)` -- Controls visibility of the on-screen object reticle/crosshair.

---

## ObjectCapturePointCloudView

```swift
@available(iOS 17.0, *)
struct ObjectCapturePointCloudView : View
```

A SwiftUI view that renders a 3D point cloud visualization of the captured object. Useful for reviewing capture coverage between scan passes.

### Initializers

```swift
init(session: ObjectCaptureSession)
```

### View Modifiers

```swift
func showShotLocations(_ show: Bool) -> some View
```

- `showShotLocations(_:)` -- When `true`, overlays markers showing where images were captured.

---

## Geometry Types

### BoundingBox

```swift
struct BoundingBox
```

Axis-aligned bounding box returned by `.bounds` request.

```swift
var min: SIMD3<Float> { get }
var max: SIMD3<Float> { get }
var center: SIMD3<Float> { get }
var extents: SIMD3<Float> { get }
```

### PointCloud

```swift
struct PointCloud
```

Collection of 3D points returned by `.pointCloud` request.

```swift
var points: [SIMD3<Float>] { get }
var normals: [SIMD3<Float>]? { get }
var colors: [SIMD3<UInt8>]? { get }
```

### Poses

Camera pose data returned by `.poses` request. Contains estimated camera positions and orientations for each input image.

---

## Error Types

### PhotogrammetrySession Errors

Errors encountered during photogrammetry processing, delivered via `.requestError(Request, Error)`:

| Error | Description |
|-------|-------------|
| Insufficient images | Not enough overlapping images for reconstruction |
| Insufficient features | Images lack sufficient visual landmarks |
| Unsupported detail level | Requested detail not available on current platform (e.g., `.full` on iOS) |
| Checkpoint error | Checkpoint directory not empty or not writable |
| Cancelled | Session was cancelled via `cancel()` |

### ObjectCaptureSession Errors

Errors delivered via `.failed(Error)` state:

| Error | Description |
|-------|-------------|
| Sensor unavailable | LiDAR or camera hardware not accessible |
| Unsupported device | Device does not meet hardware requirements |
| Storage error | Cannot write to images or checkpoint directory |
| Thermal pressure | Device temperature too high; capture suspended |
| Interrupted | Session interrupted (e.g., app backgrounded) |

---

## Output Formats Summary

| Request | Output Type | File Format |
|---------|-------------|-------------|
| `.modelFile(url:)` with file URL | USDZ | `.usdz` |
| `.modelFile(url:)` with folder URL | OBJ + MTL + textures | `.obj` |
| `.modelEntity()` | In-memory `ModelEntity` | N/A |
| `.bounds` | `BoundingBox` | N/A |
| `.poses` | `Poses` | N/A |
| `.pointCloud` | `PointCloud` | N/A |

## Source URLs

- https://developer.apple.com/documentation/realitykit/photogrammetrysession
- https://developer.apple.com/documentation/realitykit/photogrammetrysession/configuration
- https://developer.apple.com/documentation/realitykit/photogrammetrysession/request
- https://developer.apple.com/documentation/realitykit/photogrammetrysession/output
- https://developer.apple.com/documentation/realitykit/photogrammetrysession/result
- https://developer.apple.com/documentation/realitykit/photogrammetrysample
- https://developer.apple.com/documentation/realitykit/objectcapturesession
- https://developer.apple.com/documentation/realitykit/objectcaptureview
- https://developer.apple.com/documentation/realitykit/objectcapturepointcloudview
