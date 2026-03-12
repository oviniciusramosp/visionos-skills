---
name: visionos-game-patterns-ref
description: >
  Game development patterns for visionOS volumetric apps. Covers game loop architecture,
  character movement systems, dual-input gesture classification (SpatialEventGesture with
  chirality routing), PhysicsSimulationComponent as world root/camera, world rotation with
  damped interpolation, runtime collision shape generation from meshes, collision classification
  and event handling, drop shadow systems (raycasting + Metal compute), audio event-driven
  patterns (collision impulse triggers), asset pipeline for games in Reality Composer Pro,
  and math utilities (damped lerp, signed angles). Game types by immersion level (2D window,
  2.5D, Volume, Full Space, Fully Immersive), system rendering effects (depth mitigation,
  near-field vignetting, breakthrough, grounding shadows, dynamic foveation), rendering mode
  differences (shared vs immersive), input design guidelines (comfort, hand tracking limits),
  framework selection guide (RealityKit vs Metal vs Unity vs SpriteKit),
  PS VR2 Sense controller support (visionOS 26), isIOSAppOnVision detection for iOS apps
  running on visionOS, Unity integration modes (Metal/CompositorServices, PolySpatial/RealityKit,
  Hybrid).
  Based on Apple's Petite Asteroids sample, WWDC23-10096, and Meet with Apple 245.
  Activate when building visionOS games, character controllers, physics-based gameplay,
  game-specific input/audio/rendering patterns, or choosing game architecture/framework.
user-invocable: true
---

# visionOS Game Patterns -- API Reference

Platform: visionOS 2.0+
Sample Project: Petite Asteroids (Building a volumetric visionOS game)
Sessions: WWDC23-10096, Meet with Apple 245 "Transform your game with Apple Vision Pro"

---

## 9. Asset Pipeline for Games (Reality Composer Pro)

### 9.1 Modular Project Structure

```
RealityComposerProProject/
├── Materials/
│   ├── CustomNodeGraphs/    // Reusable shader graphs (e.g., DropShadow.usda)
│   └── MainMaterials.usda   // References to node graph instances
├── Models/
│   └── SourceModels/        // Raw models (no materials, no game config)
├── GameAssets/               // Configured: materials + custom components
│   ├── butte_configured.usda
│   └── platform_types/
└── Levels/
    └── MainLevel.usda        // Final assembled scene
```

### 9.2 Design Principles

- **USD references** allow isolated work by team members
- **Source models** stay clean -- no materials or game logic
- **GameAssets** add materials, collision markers, input targets
- **Custom components** applied in RCP, systems react via `ComponentEvents.DidAdd`
- **Baked lightmaps** from external DCC tools (no real-time shadows on static geo)
- **Unlit materials** for performance (baked lighting already applied)

---

## 10. Game Types & Immersion Spectrum (WWDC23-10096)

Source: [Build great games for spatial computing](https://developer.apple.com/videos/play/wwdc2023/10096/)

### 10.1 Game Types by Immersion Level

| Type | Space | Description | Input Options |
|------|-------|-------------|---------------|
| **2D Window** | Shared | Traditional game in virtual window, player controls size | Look & Tap, controller, keyboard |
| **2.5D Window** | Shared | 2D game with depth layers (parallax) and 3D elements (smoke, sparks) | Look & Tap, controller |
| **Volume** | Shared | 3D content in fixed-size box, coexists with other apps | System gestures, controller |
| **Full Space** | Full | Only your app visible, passthrough still active | Gestures, hand tracking, controller, scene understanding |
| **Fully Immersive** | Full | Custom environment replaces real world | Hand tracking, controller, ARKit |

### 10.2 System Rendering Effects (Automatic)

| Effect | Behavior | Impact on Games |
|--------|----------|-----------------|
| **Depth Mitigation** | Content becomes slightly transparent when behind real-world objects | Prevents "floating object" appearance |
| **Near-field Vignetting** | Content fades when player gets too close | Prevents near-plane clipping artifacts |
| **Breakthrough** | Approaching people break through rendered view | Safety feature, cannot disable |
| **Grounding Shadows** | Auto-added when objects near real-world surfaces | Improves spatial presence |
| **Dynamic Foveation** | Higher resolution where eyes look, automatic | Free quality boost, no code needed |

### 10.3 Rendering Mode Differences

| Feature | Shared Space | Full Space (Immersive) |
|---------|-------------|----------------------|
| Lighting | Sampled from real room | Custom IBL allowed |
| Shaders | MaterialX only | MaterialX or Metal (CompositorServices) |
| Other apps | Visible | Hidden |
| Passthrough | Always on | Optional (can be fully replaced) |
| Post-processing | Not available | Full Metal pipeline |

### 10.4 Input Design Guidelines

- **Comfort**: Holding arms up + gestures is tiring. For long sessions, prefer **indirect gestures** (Look & Tap with hands on lap)
- **Hand tracking**: Requires ARKit permission. Fast movements hard to track. Hands must be visible to cameras
- **Scene understanding**: Provides room mesh, plane detection, surface materials (carpet/wood). Requires permission
- **Game controller**: Best for traditional games or games needing many simultaneous inputs
- **Combine inputs**: Can mix system gestures + controller + hand tracking in same game

### 10.5 Framework Selection Guide

| Game Type | Recommended Frameworks |
|-----------|----------------------|
| 2D games | SwiftUI, SpriteKit |
| Volumetric 3D | RealityKit + SwiftUI |
| Mixed reality | RealityKit + ARKit |
| Fully immersive | RealityKit or Metal (CompositorServices) |
| Ported Unity games | Unity PolySpatial |
| Existing iOS games | Run automatically in virtual window (2D, Look & Tap) |

---

## 11. visionOS 26 Game Enhancements (Meet with Apple 245)

Source: [Transform your game with Apple Vision Pro](https://developer.apple.com/videos/play/meet-with-apple/245/)

### 11.1 PS VR2 Sense Controller Support (visionOS 26)

visionOS 26 adds support for the PlayStation VR2 Sense controller, providing:
- Adaptive triggers with haptic feedback
- 6DoF tracking
- Joystick, buttons, and touchpad input
- Works alongside existing game controller APIs (GCController)

### 11.2 iOS Apps on visionOS Detection

```swift
// Check if your iOS app is running on visionOS (iOS 26+)
if ProcessInfo.processInfo.isIOSAppOnVision {
    // Adapt UI for spatial computing
    // e.g., increase touch target sizes, adjust layouts
}
```

`isIOSAppOnVision` flag allows iOS apps running in compatibility mode on visionOS to detect this and adapt their UI.

### 11.3 Increased Memory Limits (visionOS 26)

iPad games running on visionOS 26 get access to increased memory limits, making it easier to port graphically demanding iPad games without significant asset reduction.

### 11.4 Unity Integration Modes

| Mode | Rendering | Best For |
|------|-----------|----------|
| **Metal / Compositor Services** | Direct Metal rendering | High-performance, fully immersive games |
| **PolySpatial / RealityKit** | Unity renders via RealityKit | Shared space games, system integration |
| **Hybrid** | Mix of both | Games needing both shared space UI + immersive rendering |

### 11.5 Sample Projects Referenced

| Sample | Focus |
|--------|-------|
| **Petite Asteroids** | Volumetric game, physics, dual-input |
| **Creating Tabletop Games** | TabletopKit, board game patterns |

---

## 14. Critical Rules

1. **PhysicsSimulationComponent entity = world root** -- transforming it moves the entire physics world (camera effect)
2. **Jump buffering** -- store jump intent for a short window (`jumpBufferTimer`) so input feels responsive even if slightly early
3. **Drag radius clamping** -- normalize drag input to a max radius so movement speed is consistent
4. **Dual-input classification** -- use `SpatialEventGesture` with chirality to allow simultaneous move + jump
5. **Collision normals determine surface type** -- dot product with up vector classifies floor/wall/ceiling
6. **Impulse threshold for audio** -- only trigger collision sounds above a minimum force to avoid spam
7. **generateStaticMesh for static geometry, generateConvex for dynamic** -- static is more accurate but immovable
8. **Raycast with collision mask** for targeted queries (e.g., shadow only on shadow receivers)
9. **Baked lighting + unlit materials** for best performance in volumetric games
10. **Modular RCP structure** -- separate source models, configured assets, and levels to avoid merge conflicts


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
