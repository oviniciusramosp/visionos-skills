# API Reference

## 1. Enterprise Entitlements

### 1.1 Enhanced Sensor Access

| Entitlement Key | Purpose |
|-----------------|---------|
| `com.apple.developer.arkit.main-camera-access.allow` | Access forward-facing main camera via `CameraFrameProvider` |
| `com.apple.developer.arkit.camera-region.allow` | Capture input from a specific spatial region in person's view |
| `com.apple.developer.arkit.barcode-detection.allow` | Detect, position, and decode barcodes/QR codes spatially |
| `com.apple.developer.arkit.shared-coordinate-space.allow` | Share coordinate space with other devices in same physical space |
| `com.apple.developer.screen-capture.include-passthrough` | Access composite feed (physical world + digital content) during screen capture |

### 1.2 Platform Control

| Entitlement Key | Purpose |
|-----------------|---------|
| `com.apple.developer.arkit.object-tracking-parameter-adjustment.allow` | Configure object detection/tracking rates and instance counts |
| `com.apple.developer.protected-content` | Prohibit screenshots, recordings, AirPlay, SharePlay of a view |
| `com.apple.developer.app-compute-category` | Request increased CPU/GPU performance headroom (value: `["high"]`) |
| `com.apple.developer.window-body-follow` | Allow windows to follow users to their next destination |
| `com.apple.developer.coreml.neural-engine.allow` | Access CoreML Neural Engine |
| `com.apple.developer.uvc-device-access.allow` | Access UVC (USB Video Class) devices |
| `com.apple.developer.spatial-persona.profile-switching` | Switch spatial persona profiles |

## 2. CameraFrameProvider

```swift
final class CameraFrameProvider  // Sendable, DataProvider
```

### 2.1 Initializer & Properties

```swift
init()

var state: DataProviderState
static var isSupported: Bool
static var requiredAuthorizations: [ARKitSession.AuthorizationType]

func cameraFrameUpdates(for format: CameraVideoFormat) -> CameraFrameUpdates?
```

### 2.2 CameraVideoFormat

```swift
struct CameraVideoFormat {
    var cameraType: CameraFrameProvider.CameraType
    var cameraPositions: [CameraFrameProvider.CameraPosition]
    var frameSize: CGSize
    var pixelFormat: OSType
    var minFrameDuration: Float
    var maxFrameDuration: Float
    var cameraRectification: CameraFrameProvider.CameraRectification

    static func supportedVideoFormats(
        for cameraType: CameraFrameProvider.CameraType,
        cameraPositions: [CameraFrameProvider.CameraPosition]
    ) -> [CameraVideoFormat]
}
```

### 2.3 Enums

```swift
enum CameraFrameProvider.CameraPosition { case .left, .right }
enum CameraFrameProvider.CameraType { case .main }
enum CameraFrameProvider.CameraRectification { case .mono, .stereoCorrected }
```

### 2.4 CameraFrame & Sample

```swift
struct CameraFrame {
    var primarySample: CameraFrame.Sample
    var samples: [CameraFrame.Sample]
    func sample(for position: CameraFrameProvider.CameraPosition) -> CameraFrame.Sample?
}

struct CameraFrame.Sample {
    var buffer: CVReadOnlyPixelBuffer       // Pixel data
    var parameters: CameraFrame.Sample.Parameters
    // var pixelBuffer: CVPixelBuffer        // DEPRECATED -- use buffer
}

struct CameraFrame.Sample.Parameters {
    var cameraPosition: CameraFrameProvider.CameraPosition
    var cameraType: CameraFrameProvider.CameraType
    var intrinsics: simd_float3x3           // Camera intrinsic matrix
    var extrinsics: simd_float4x4           // Camera pose in world space
    var captureTimestamp: TimeInterval
    var midExposureTimestamp: TimeInterval
    var exposureDuration: TimeInterval
    var colorTemperature: Int               // White balance in Kelvin
}
```

## 3. BarcodeDetectionProvider

```swift
final class BarcodeDetectionProvider  // Sendable, DataProvider
```

### 3.1 Initializer & Properties

```swift
init(symbologies: [BarcodeAnchor.Symbology])

var anchorUpdates: AnchorUpdateSequence<BarcodeAnchor>  // Async sequence
var state: DataProviderState
static var isSupported: Bool
static var requiredAuthorizations: [ARKitSession.AuthorizationType]
```

### 3.2 BarcodeAnchor

```swift
struct BarcodeAnchor {
    var id: UUID
    var symbology: BarcodeAnchor.Symbology
    var payloadString: String?                    // Decoded text
    var payloadData: Data                         // Raw payload bytes
    var extent: SIMD3<Float>                      // 3D bounds
    var originFromAnchorTransform: simd_float4x4  // Position in 3D space
}
```

### 3.3 Supported Symbologies (25 total)

**1D Barcodes:**
`codabar`, `code39`, `code39Checksum`, `code39FullAscii`, `code39FullAsciiChecksum`, `code93`, `code93i`, `code128`, `ean8`, `ean13`, `upce`, `itf`, `itf14`, `itfChecksum`, `msiPlessey`

**2D Barcodes:**
`qr`, `microQR`, `dataMatrix`, `pdf417`, `microPDF417`, `aztec`

**GS1 Barcodes:**
`gs1DataBar`, `gs1DataBarLimited`, `gs1DataBarExpanded`

## 4. ObjectTrackingProvider (Enterprise Parameters)

```swift
final class ObjectTrackingProvider: DataProvider, Sendable
```

### 4.1 Initializer & Properties

```swift
init(referenceObjects: [ReferenceObject], trackingConfiguration: TrackingConfiguration?)

var state: DataProviderState
var allAnchors: [ObjectAnchor]
var anchorUpdates: AnchorUpdateSequence<ObjectAnchor>
var trackingConfiguration: TrackingConfiguration?
static var isSupported: Bool
static var requiredAuthorizations: [ARKitSession.AuthorizationType]
```

### 4.2 TrackingConfiguration

Without the entitlement, changes to these properties have no effect.

```swift
struct TrackingConfiguration {
    var detectionRate: Float                      // Detection frequency in Hz
    var movingObjectTrackingRate: Float           // Tracking rate for moving objects in Hz
    var stationaryObjectTrackingRate: Float       // Tracking rate for stationary objects in Hz
    var maximumTrackableInstances: Int            // Total simultaneous instances
    var maximumInstancesPerReferenceObject: Int   // Max per reference object type
}
```

### 4.3 ObjectAnchor

```swift
struct ObjectAnchor: Anchor, TrackableAnchor, Identifiable, Sendable {
    var id: UUID
    var isTracked: Bool                           // Binary -- tracked or not
    var originFromAnchorTransform: simd_float4x4
    var referenceObject: ReferenceObject
    var boundingBox: ObjectAnchor.AxisAlignedBoundingBox
}

struct ObjectAnchor.AxisAlignedBoundingBox: Equatable, Sendable {
    var center: SIMD3<Float>
    var extent: SIMD3<Float>                      // Width, height, depth
    var min: SIMD3<Float>
    var max: SIMD3<Float>
}
```

### 4.4 ReferenceObject

```swift
struct ReferenceObject: Identifiable, Sendable {
    var id: UUID
    var name: String
    var usdzFile: URL?                            // Trained USDZ file

    init(from url: URL) async throws             // Load from file URL
    init(named: String, from: Bundle?) async throws  // Load from bundle
}
```

## 5. Required Info.plist Keys

| Key | When Required |
|-----|--------------|
| `NSCameraUsageDescription` | CameraFrameProvider |
| `NSWorldSensingUsageDescription` | World/plane/scene/object tracking |
| `NSHandsTrackingUsageDescription` | Hand tracking |

## 6. MDM Capabilities for visionOS

| Feature | Support |
|---------|---------|
| Device enrollment | Automated (DEP) or manual |
| Supervised mode | Yes |
| Single App Mode / Guided Access | Yes |
| Remote lock/wipe | Yes |
| VPN configuration | Yes |
| Certificate management | Yes |
| App management (install/remove) | Yes |
| Restrictions (disable features) | Yes |
| Software update management | Yes |
| Kiosk mode | Yes |

## 7. Camera Region Enhancement Options

| Mode | Behavior | Frame Rate |
|---|---|---|
| **Stabilization** | Content anchored, stable during head movement | Higher |
| **Contrast & Vibrancy Enhancement** | Includes stabilization + brightness/color optimization | Lower |
