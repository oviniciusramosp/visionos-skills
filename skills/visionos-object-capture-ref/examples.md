# Object Capture Code Examples

## 1. Check Hardware Support

```swift
guard PhotogrammetrySession.isSupported else {
    print("Object Capture is not supported on this device.")
    return
}
```

```swift
guard ObjectCaptureSession.isSupported else {
    print("Object capture scanning is not supported on this device.")
    return
}
```

## 2. PhotogrammetrySession -- Basic Setup and Processing

```swift
import RealityKit

let inputFolderUrl = URL(fileURLWithPath: "/tmp/MyInputImages/")
let outputUrl = URL(fileURLWithPath: "MyObject.usdz")
let request = PhotogrammetrySession.Request.modelFile(
    url: outputUrl,
    detail: .full
)

let session = try PhotogrammetrySession(input: inputFolderUrl)

// Listen for outputs asynchronously
Task {
    do {
        for try await output in session.outputs {
            switch output {
            case .processingComplete:
                print("Processing complete.")
            case .requestError(let request, let error):
                print("Request \(request) error: \(error)")
            case .requestComplete(let request, let result):
                print("Request \(request) complete: \(result)")
            case .requestProgress(let request, let fractionComplete):
                print("Progress: \(fractionComplete * 100)%")
            case .inputComplete:
                print("Input ingestion complete, processing started.")
            case .invalidSample(let id, let reason):
                print("Invalid sample \(id): \(reason)")
            case .skippedSample(let id):
                print("Skipped sample \(id)")
            case .automaticDownsampling:
                print("Images were downsampled due to resource constraints.")
            case .processingCancelled:
                print("Processing was cancelled.")
            case .stitchingIncomplete:
                print("Could not fully stitch all images.")
            case .requestProgressInfo(let request, let progressInfo):
                print("Progress info for \(request): \(progressInfo)")
            @unknown default:
                print("Unknown output received.")
            }
        }
    } catch {
        print("Output error: \(error)")
    }
}

// Start processing
try session.process(requests: [request])
```

## 3. PhotogrammetrySession -- Custom Configuration

```swift
import RealityKit

let inputFolderUrl = URL(fileURLWithPath: "/tmp/MyInputImages/")

var config = PhotogrammetrySession.Configuration()

// Use slower, more sensitive landmark detection (for low-contrast objects)
config.featureSensitivity = .high

// Images are sequentially ordered (e.g., turntable capture)
config.sampleOrdering = .sequential

// Enable object masking to isolate the object from background
config.isObjectMaskingEnabled = true

// Optional: set checkpoint directory for resumable processing
// config.checkpointDirectory = URL(fileURLWithPath: "/tmp/Checkpoints/")

// Optional: ignore bounding box to capture full scene geometry
// config.ignoreBoundingBox = true
// config.isObjectMaskingEnabled = false  // also disable masking for full scene

let session = try PhotogrammetrySession(
    input: inputFolderUrl,
    configuration: config
)
```

## 4. Multiple Requests (Preview + Full Quality)

```swift
import RealityKit

let inputFolder = URL(fileURLWithPath: "/tmp/MyInputImages/")
let session = try PhotogrammetrySession(input: inputFolder)

let previewRequest = PhotogrammetrySession.Request.modelFile(
    url: URL(fileURLWithPath: "/tmp/Output/preview.usdz"),
    detail: .preview
)

let fullRequest = PhotogrammetrySession.Request.modelFile(
    url: URL(fileURLWithPath: "/tmp/Output/full.usdz"),
    detail: .full
)

// Process multiple requests from the same image set
try session.process(requests: [previewRequest, fullRequest])
```

## 5. In-Memory Model Entity

```swift
import RealityKit

let inputFolder = URL(fileURLWithPath: "/tmp/MyInputImages/")
let session = try PhotogrammetrySession(input: inputFolder)

let request = PhotogrammetrySession.Request.modelEntity(detail: .medium)

Task {
    for try await output in session.outputs {
        if case .requestComplete(_, let result) = output {
            if case .modelEntity(let entity) = result {
                // Use the ModelEntity directly in a RealityKit scene
                // e.g., anchor.addChild(entity)
            }
        }
    }
}

try session.process(requests: [request])
```

## 6. Request Point Cloud and Poses

```swift
import RealityKit

let inputFolder = URL(fileURLWithPath: "/tmp/MyInputImages/")
let session = try PhotogrammetrySession(input: inputFolder)

let pointCloudRequest = PhotogrammetrySession.Request.pointCloud
let posesRequest = PhotogrammetrySession.Request.poses
let boundsRequest = PhotogrammetrySession.Request.bounds

Task {
    for try await output in session.outputs {
        switch output {
        case .requestComplete(let request, let result):
            switch result {
            case .pointCloud(let pointCloud):
                print("Point cloud with \(pointCloud.points.count) points")
            case .poses(let poses):
                print("Camera poses estimated")
            case .bounds(let bounds):
                print("Model bounds: \(bounds)")
            default:
                break
            }
        default:
            break
        }
    }
}

try session.process(requests: [pointCloudRequest, posesRequest, boundsRequest])
```

## 7. ObjectCaptureSession -- iOS Guided Capture Setup

```swift
import SwiftUI
import RealityKit

struct CaptureView: View {
    @State private var session = ObjectCaptureSession()
    @State private var showPointCloud = false

    var body: some View {
        ZStack {
            if showPointCloud {
                ObjectCapturePointCloudView(session: session)
                    .showShotLocations(true)
            } else {
                ObjectCaptureView(session: session)
            }
        }
        .task {
            // Configure and start the session
            let imagesDir = getImagesDirectory()
            var config = ObjectCaptureSession.Configuration()
            config.checkpointDirectory = getCheckpointDirectory()
            config.isOverCaptureEnabled = true  // allow extra images for Mac reconstruction

            session.start(
                imagesDirectory: imagesDir,
                configuration: config
            )
        }
    }

    private func getImagesDirectory() -> URL {
        let documentsDir = FileManager.default.urls(
            for: .documentDirectory, in: .userDomainMask
        ).first!
        let imagesDir = documentsDir.appendingPathComponent("CaptureImages")
        try? FileManager.default.createDirectory(
            at: imagesDir,
            withIntermediateDirectories: true
        )
        return imagesDir
    }

    private func getCheckpointDirectory() -> URL {
        let documentsDir = FileManager.default.urls(
            for: .documentDirectory, in: .userDomainMask
        ).first!
        let checkpointDir = documentsDir.appendingPathComponent("Checkpoints")
        try? FileManager.default.createDirectory(
            at: checkpointDir,
            withIntermediateDirectories: true
        )
        return checkpointDir
    }
}
```

## 8. ObjectCaptureView with Overlay

```swift
import SwiftUI
import RealityKit

struct CaptureWithOverlay: View {
    @State private var session = ObjectCaptureSession()

    var body: some View {
        ObjectCaptureView(session: session) {
            // Custom camera feed overlay
            VStack {
                Spacer()
                HStack {
                    Text("Shots: \(session.numberOfShotsTaken)")
                        .foregroundColor(.white)
                        .padding()
                    Spacer()
                    if session.canRequestImageCapture {
                        Button("Capture") {
                            session.requestImageCapture()
                        }
                        .padding()
                    }
                }
            }
        }
        .hideObjectReticle(false)
    }
}
```

## 9. Monitoring ObjectCaptureSession State

```swift
import SwiftUI
import RealityKit

struct StatefulCaptureView: View {
    @State private var session = ObjectCaptureSession()

    var body: some View {
        VStack {
            stateView
        }
        .task { await monitorState() }
        .task { await monitorFeedback() }
    }

    @ViewBuilder
    private var stateView: some View {
        switch session.state {
        case .initializing:
            ProgressView("Initializing camera...")
        case .ready:
            VStack {
                Text("Point camera at object")
                Button("Start Detecting") {
                    session.startDetecting()
                }
            }
        case .detecting:
            VStack {
                ObjectCaptureView(session: session)
                Button("Start Capturing") {
                    session.startCapturing()
                }
            }
        case .capturing:
            VStack {
                ObjectCaptureView(session: session)
                Text("Shots: \(session.numberOfShotsTaken)")
                if session.userCompletedScanPass {
                    Button("Finish") {
                        session.finish()
                    }
                }
            }
        case .finishing:
            ProgressView("Saving data...")
        case .completed:
            Text("Capture complete! Ready for reconstruction.")
        case .failed(let error):
            Text("Error: \(error.localizedDescription)")
        @unknown default:
            Text("Unknown state")
        }
    }

    private func monitorState() async {
        for await state in session.stateUpdates {
            print("State changed: \(state)")
        }
    }

    private func monitorFeedback() async {
        for await feedback in session.feedbackUpdates {
            for item in feedback {
                switch item {
                case .environmentTooDark:
                    print("Warning: Too dark to capture")
                case .environmentLowLight:
                    print("Warning: Low light may reduce quality")
                case .movingTooFast:
                    print("Warning: Moving too fast")
                case .objectTooClose:
                    print("Warning: Object too close")
                case .objectTooFar:
                    print("Warning: Object too far")
                case .outOfFieldOfView:
                    print("Warning: Object not in view")
                case .overCapturing:
                    print("Warning: Exceeded max images for on-device reconstruction")
                case .objectNotFlippable:
                    print("Info: Object not suitable for flipping")
                case .objectNotDetected:
                    print("Info: Object not automatically detected")
                @unknown default:
                    break
                }
            }
        }
    }
}
```

## 10. Multi-Pass Capture (Flip Object)

```swift
import RealityKit

// After first scan pass completes
if session.userCompletedScanPass {
    // Show point cloud for review
    // ObjectCapturePointCloudView(session: session)

    // Option A: Start new pass at different height (same orientation)
    session.beginNewScanPass()

    // Option B: Start new pass after physically flipping the object
    // session.beginNewScanPassAfterFlip()
}
```

## 11. Full End-to-End: Capture on iOS, Reconstruct

```swift
import RealityKit

// After ObjectCaptureSession completes (.completed state),
// the images directory contains all captured photos with metadata.

// For on-device reconstruction (iOS, .reduced only):
func reconstructOnDevice(imagesDirectory: URL) async throws {
    guard PhotogrammetrySession.isSupported else { return }

    let outputUrl = imagesDirectory
        .deletingLastPathComponent()
        .appendingPathComponent("model.usdz")

    var config = PhotogrammetrySession.Configuration()
    // Use checkpoint from capture session if available
    // config.checkpointDirectory = captureCheckpointDir

    let session = try PhotogrammetrySession(
        input: imagesDirectory,
        configuration: config
    )

    let request = PhotogrammetrySession.Request.modelFile(
        url: outputUrl,
        detail: .reduced  // Only supported detail level on iOS
    )

    try session.process(requests: [request])

    for try await output in session.outputs {
        switch output {
        case .requestComplete(_, _):
            print("Model saved to \(outputUrl)")
        case .requestProgress(_, let progress):
            print("Reconstruction: \(Int(progress * 100))%")
        case .requestError(_, let error):
            print("Reconstruction failed: \(error)")
        default:
            break
        }
    }
}
```

## 12. PhotogrammetrySample -- Creating Samples Programmatically

```swift
import RealityKit
import CoreVideo

// From a URL (loads EXIF, depth, mask if available in HEIC)
let sample = try await PhotogrammetrySample(
    contentsOf: URL(fileURLWithPath: "/path/to/image.heic")
)

// From a pixel buffer with explicit ID
let pixelBuffer: CVPixelBuffer = // ... obtain from camera
let manualSample = PhotogrammetrySample(id: 0, image: pixelBuffer)

// Create session from a sequence of samples
let samples: [PhotogrammetrySample] = [sample, manualSample]
let session = try PhotogrammetrySession(
    input: samples,
    configuration: PhotogrammetrySession.Configuration()
)
```

## 13. Command-Line Photogrammetry Tool (macOS)

```swift
import Foundation
import RealityKit

@main
struct PhotogrammetryCLI {
    static func main() async throws {
        guard PhotogrammetrySession.isSupported else {
            fatalError("Object Capture is not available on this device.")
        }

        let inputFolder = URL(fileURLWithPath: CommandLine.arguments[1])
        let outputFile = URL(fileURLWithPath: CommandLine.arguments[2])

        var config = PhotogrammetrySession.Configuration()
        config.featureSensitivity = .high
        config.sampleOrdering = .sequential
        config.isObjectMaskingEnabled = true

        let session = try PhotogrammetrySession(
            input: inputFolder,
            configuration: config
        )

        let request = PhotogrammetrySession.Request.modelFile(
            url: outputFile,
            detail: .full
        )

        try session.process(requests: [request])

        for try await output in session.outputs {
            switch output {
            case .requestProgress(_, let fraction):
                print("Progress: \(Int(fraction * 100))%")
            case .requestComplete(_, _):
                print("Model saved to: \(outputFile.path)")
            case .requestError(_, let error):
                print("Error: \(error)")
                Foundation.exit(1)
            case .processingComplete:
                Foundation.exit(0)
            case .inputComplete:
                print("All images ingested, processing...")
            case .invalidSample(let id, let reason):
                print("Warning: Sample \(id) invalid - \(reason)")
            case .skippedSample(let id):
                print("Warning: Skipped sample \(id)")
            case .automaticDownsampling:
                print("Warning: Images were downsampled")
            case .stitchingIncomplete:
                print("Warning: Not all images could be stitched")
            default:
                break
            }
        }
    }
}
```

## 14. Cancelling a Session

```swift
// Cancel PhotogrammetrySession
session.cancel()
// The output stream will emit .processingCancelled

// Cancel ObjectCaptureSession
captureSession.cancel()
// The session moves to a terminal state
```

## 15. Pause and Resume ObjectCaptureSession

```swift
// Pause (stops auto-capture and resource-intensive algorithms)
session.pause()

// Resume after pause
session.resume()

// Check pause state
if session.isPaused {
    // Show paused UI
}
```

## Source URLs

- https://developer.apple.com/documentation/realitykit/creating-3d-objects-from-photographs
- https://developer.apple.com/documentation/realitykit/scanning-objects-using-object-capture
- https://developer.apple.com/documentation/realitykit/creating-a-photogrammetry-command-line-app
- https://developer.apple.com/documentation/realitykit/photogrammetrysession
- https://developer.apple.com/documentation/realitykit/objectcapturesession
- https://developer.apple.com/documentation/realitykit/objectcaptureview
- https://developer.apple.com/documentation/realitykit/objectcapturepointcloudview
