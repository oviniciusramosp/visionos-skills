# Post-Processing Effects -- Code Examples

All code examples extracted from Apple Developer Documentation.

---

## 1. Core Image Filter Setup and Usage

### 1a. Create CIContext in prepareWithDevice callback

```swift
func setupCoreImage(device: MTLDevice) {
    // Create a CIContext and store it in a property.
    ciContext = CIContext(mtlDevice: device)

    // Do other expensive tasks, like loading images, here.
}
```

Register during app startup:

```swift
arView.renderCallbacks.prepareWithDevice = setupCoreImage
```

### 1b. Apply Core Image filter as postprocess callback

```swift
func postProcessWithCoreImage(context: ARView.PostProcessContext) {

    // Create and configure the Core Image filter.
    let filter = CIFilter.falseColor()
    filter.color0 = CIColor.blue
    filter.color1 = CIColor.yellow

    // Convert the frame buffer from a Metal texture to a CIImage, and
    // set the CIImage as the filter's input image.
    guard let input = CIImage(mtlTexture: context.sourceColorTexture) else {
        fatalError("Unable to create a CIImage from sourceColorTexture.")
    }
    filter.setValue(input, forKey: kCIInputImageKey)

    // Get a reference to the filter's output image.
    guard let output = filter.outputImage else {
        fatalError("Error applying filter.")
    }

    // Create a render destination and render the filter to the context's command buffer.
    let destination = CIRenderDestination(mtlTexture: context.compatibleTargetTexture,
                                          commandBuffer: context.commandBuffer)
    destination.isFlipped = false
    _ = try? self.ciContext.startTask(toRender: output, to: destination)
}
```

Register:

```swift
arView.renderCallbacks.postProcess = postProcessWithCoreImage
```

Source: https://developer.apple.com/documentation/realitykit/applying-core-image-filters-as-a-postprocess-effect

---

## 2. Metal Performance Shaders (MPS) Effects

### 2a. Gaussian Blur with MPS (ARView API)

```swift
func postEffectMPSGaussianBlur(context: ARView.PostProcessContext) {
    let gaussianBlur = MPSImageGaussianBlur(device: context.device, sigma: 4)
    gaussianBlur.encode(commandBuffer: context.commandBuffer,
                        sourceTexture: context.sourceColorTexture,
                        destinationTexture: context.compatibleTargetTexture)
}
```

Register:

```swift
arView.renderCallbacks.postProcess = postEffectMPSGaussianBlur
```

Source: https://developer.apple.com/documentation/realitykit/using-metal-performance-shaders-to-create-custom-postprocess-effects

### 2b. Laplacian Edge Detection with MPS (Modern PostProcessEffect API)

```swift
class LaplacianPostProcess: PostProcessEffect {
    func postProcess(context: borrowing PostProcessEffectContext<MTLCommandBuffer>) {
        let filter = MPSImageLaplacian()
        filter.encode(commandBuffer: context.commandBuffer,
                    sourceTexture: context.sourceColorTexture,
                    destinationTexture: context.compatibleTargetTexture)
    }
}
```

Apply to RealityView:

```swift
content.renderingEffects.customPostProcessing = .effect(LaplacianPostProcess())
```

Disable:

```swift
content.renderingEffects.customPostProcessing = .none
```

### 2c. Conditional MPS with Toggle (Modern API)

```swift
class ToggleableEffect: PostProcessEffect {
    var isEnabled: Binding<Bool>

    init(isEnabled: Binding<Bool>) {
        self.isEnabled = isEnabled
    }

    func postProcess(context: borrowing PostProcessEffectContext<MTLCommandBuffer>) {
        if isEnabled.wrappedValue {
            let filter = MPSImageLaplacian()
            filter.encode(commandBuffer: context.commandBuffer,
                        sourceTexture: context.sourceColorTexture,
                        destinationTexture: context.compatibleTargetTexture)
        } else {
            // Remove processing effects -- just copy source to target.
            let blitEncoder = context.commandBuffer.makeBlitCommandEncoder()
            blitEncoder?.copy(from: context.sourceColorTexture, to: context.targetColorTexture)
            blitEncoder?.endEncoding()
        }
    }
}
```

Source: https://developer.apple.com/documentation/realitykit/postprocesseffectcontext

---

## 3. Metal Compute Function Integration

### 3a. Metal compute shader -- Invert effect

```metal
[[kernel]]
void postProcessInvert(uint2 gid [[thread_position_in_grid]],
                       texture2d<half, access::read> inColor [[texture(0)]],
                       texture2d<half, access::write> outColor [[texture(1)]])
{
    // Bounds check for non-uniform threadgroups.
    if (gid.x >= inColor.get_width() || gid.y >= inColor.get_height()) {
        return;
    }

    // Invert the pixel's color by subtracting it from 1.0.
    outColor.write(1.0 - inColor.read(gid), gid);
}
```

### 3b. Load compute pipeline state in prepareWithDevice

```swift
func loadPostprocessingShader(device: MTLDevice) {
    guard let library = device.makeDefaultLibrary() else {
        fatalError()
    }

    if let invertKernel = library.makeFunction(name: "postProcessInvert") {
        // Create a pipeline state object and store it in a property.
        invertPipeline = try? device.makeComputePipelineState(function: invertKernel)
    }
}
```

Register the setup callback:

```swift
arView.renderCallbacks.prepareWithDevice = loadPostprocessingShader
```

### 3c. Dispatch compute function in postprocess callback

```swift
func postProcess(context: ARView.PostProcessContext) {
    guard let encoder = context.commandBuffer.makeComputeCommandEncoder() else {
        return
    }

    encoder.setComputePipelineState(pipeline)
    encoder.setTexture(context.sourceColorTexture, index: 0)
    encoder.setTexture(context.compatibleTargetTexture, index: 1)

    let threadsPerGrid = MTLSize(width: context.sourceColorTexture.width,
                                 height: context.sourceColorTexture.height,
                                 depth: 1)

    let w = pipeline.threadExecutionWidth
    let h = pipeline.maxTotalThreadsPerThreadgroup / w
    let threadsPerThreadgroup = MTLSizeMake(w, h, 1)

    encoder.dispatchThreads(threadsPerGrid,
                            threadsPerThreadgroup: threadsPerThreadgroup)
    encoder.endEncoding()
}
```

Register:

```swift
arView.renderCallbacks.postProcess = postProcess
```

Source: https://developer.apple.com/documentation/realitykit/implementing-postprocess-effects-using-metal-compute-functions

---

## 4. Passing Structured Data to Metal Compute Shaders

### 4a. Define C struct in a shared header file (MyArguments.h)

```c
#include <simd/simd.h>

#ifndef MyArguments_h
#define MyArguments_h
struct MyArguments
{
    float widgetTolerance;
    uint32_t widgetHeight;
};
#endif /* MyArguments_h */
```

### 4b. Import in bridging header (MyProject-Bridging-Header.h)

```c
#import "MyArguments.h"
```

Configure Xcode build setting `Objective-C Bridging Header`:

```
$(PROJECT_DIR)/$(PROJECT_NAME)/MyProject-Bridging-Header.h
```

### 4c. Pass struct from Swift to compute encoder

```swift
var args = MyArguments(widgetTolerance: 0.3493, widgetHeight: 5)
encoder.setBytes(&args, length: MemoryLayout<MyArguments>.stride, index: 0)
```

### 4d. Receive struct in Metal compute function

```metal
#include <metal_stdlib>
#include "MyArguments.h"

using namespace metal;

[[kernel]]
void myPostProcess(uint2 gid [[thread_position_in_grid]],
                   texture2d<half, access::read> inColor [[texture(0)]],
                   texture2d<half, access::write> outColor [[texture(1)]],
                   constant MyArguments *args [[buffer(0)]])
{
    auto widgetHeight = args->widgetHeight;
    auto widgetTolerance = args->widgetTolerance;

    // Your compute function logic goes here.
}
```

**Important notes on struct data types:**
- Only use simple datatypes with consistent sizes across all platforms
- Use `int32_t`, `uint16_t`, `float` -- NOT `int` (variable size across devices)
- Do NOT pass textures, samplers, or complex objects via the struct
- The `index` in `setBytes(..., index: 0)` must match `[[buffer(0)]]` in Metal
- The `index` in `setTexture(..., index: 0)` must match `[[texture(0)]]` in Metal

Source: https://developer.apple.com/documentation/realitykit/passing-structured-data-to-a-metal-compute-function

---

## 5. Pixel Format Compatibility Extension

```swift
extension RealityKit.ARView.PostProcessContext {
    /// Returns the output texture, ensuring that the pixel format is
    /// appropriate for the current device's GPU.
    var compatibleTargetTexture: MTLTexture! {
        if self.device.supportsFamily(.apple2) {
            return targetColorTexture
        } else {
            return targetColorTexture.makeTextureView(pixelFormat: .bgra8Unorm)!
        }
    }
}
```

Source: https://developer.apple.com/documentation/realitykit/checking-the-pixel-format-of-a-postprocess-effect-s-output-texture
