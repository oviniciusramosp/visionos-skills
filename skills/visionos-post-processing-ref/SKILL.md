---
name: visionos-post-processing-ref
description: >
  Complete API reference for RealityKit post-processing effects on visionOS.
  Covers PostProcessEffect protocol, PostProcessEffectContext,
  RealityViewPostProcessEffect, RealityViewRenderingEffects,
  Core Image filter integration, Metal Performance Shaders integration,
  Metal compute function integration, passing structured data to compute shaders,
  pixel format checking, output texture handling.
  Activate when implementing custom post-processing, image effects,
  blur, color grading, or any GPU-based visual effects pipeline in RealityKit.
user-invocable: true
---

# RealityKit Post-Processing Effects Reference

Complete reference for implementing post-processing effects in RealityKit, covering both the legacy ARView callback API (iOS 15+/macOS 12+) and the modern PostProcessEffect protocol API (iOS 26+/macOS 26+).

## Architecture Overview

Post-processing effects modify the rendered frame after RealityKit renders it, but before it is displayed. The pipeline flow is:

```
RealityKit renders scene -> sourceColorTexture -> Your postprocess code -> targetColorTexture -> Display
```

Only GPU-based APIs are fast enough for per-frame processing:
- **Core Image** -- Widest filter selection; requires CIImage conversion
- **Metal Performance Shaders** -- Direct MTLTexture operation; less code, more efficient
- **Metal compute functions** -- Full flexibility; write custom shaders
- **SpriteKit** -- Overlay rendering on top of framebuffer

## Two API Surfaces

### 1. Legacy API: ARView Render Callbacks (iOS 15+ / macOS 12+)

Register callbacks on `arView.renderCallbacks`:

```swift
// Setup (called once before first render)
arView.renderCallbacks.prepareWithDevice = { (device: MTLDevice) in
    // One-time setup: create CIContext, load pipeline states, etc.
}

// Post-process (called every frame)
arView.renderCallbacks.postProcess = { (context: ARView.PostProcessContext) in
    // Modify context.sourceColorTexture -> write to context.targetColorTexture
}

// Disable
arView.renderCallbacks.postProcess = nil
```

Context type: `ARView.PostProcessContext`

### 2. Modern API: PostProcessEffect Protocol (iOS 26+ / macOS 26+)

Conform a class to `PostProcessEffect` and assign via `RealityViewRenderingEffects`:

```swift
class MyEffect: PostProcessEffect {
    func prepare(for device: any MTLDevice) {
        // One-time setup (default implementation provided)
    }

    func postProcess(context: borrowing PostProcessEffectContext<any MTLCommandBuffer>) {
        // Modify context.sourceColorTexture -> write to context.targetColorTexture
    }
}

// Apply to RealityView content:
content.renderingEffects.customPostProcessing = .effect(MyEffect())

// Disable:
content.renderingEffects.customPostProcessing = .none
```

Context type: `PostProcessEffectContext<CommandBuffer>`

## Pixel Format Compatibility

Some GPUs require `bgra8Unorm` format for the output texture. Always use a `compatibleTargetTexture` pattern:

```swift
// For ARView.PostProcessContext:
extension RealityKit.ARView.PostProcessContext {
    var compatibleTargetTexture: MTLTexture! {
        if self.device.supportsFamily(.apple2) {
            return targetColorTexture
        } else {
            return targetColorTexture.makeTextureView(pixelFormat: .bgra8Unorm)!
        }
    }
}
```

Use `context.compatibleTargetTexture` instead of `context.targetColorTexture` everywhere.

## Conditional / Toggle Pattern

When toggling effects on/off, keep the callback registered and blit the unmodified buffer when disabled:

```swift
func postProcess(context: borrowing PostProcessEffectContext<MTLCommandBuffer>) {
    if isEnabled.wrappedValue {
        // Apply your effect
    } else {
        let blitEncoder = context.commandBuffer.makeBlitCommandEncoder()
        blitEncoder?.copy(from: context.sourceColorTexture, to: context.targetColorTexture)
        blitEncoder?.endEncoding()
    }
}
```

**Critical rule:** The postprocess method MUST encode to the output texture, or the frame is never displayed.

## See Also

- [examples.md](./examples.md) -- All code examples (Core Image, MPS, Metal compute, structured data)
- [api-reference.md](./api-reference.md) -- Complete API signatures for all types

## Source URLs

- https://developer.apple.com/documentation/realitykit/postprocessing-effects
- https://developer.apple.com/documentation/realitykit/applying-core-image-filters-as-a-postprocess-effect
- https://developer.apple.com/documentation/realitykit/using-metal-performance-shaders-to-create-custom-postprocess-effects
- https://developer.apple.com/documentation/realitykit/implementing-postprocess-effects-using-metal-compute-functions
- https://developer.apple.com/documentation/realitykit/checking-the-pixel-format-of-a-postprocess-effect-s-output-texture
- https://developer.apple.com/documentation/realitykit/passing-structured-data-to-a-metal-compute-function
- https://developer.apple.com/documentation/realitykit/postprocesseffect
- https://developer.apple.com/documentation/realitykit/postprocesseffectcontext
- https://developer.apple.com/documentation/realitykit/realityviewpostprocesseffect
- https://developer.apple.com/documentation/realitykit/realityviewrenderingeffects
