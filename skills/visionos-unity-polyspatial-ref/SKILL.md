---
name: visionos-unity-polyspatial-ref
description: >
  API reference for Unity PolySpatial visionOS development. Covers PolySpatial packages
  (com.unity.polyspatial, com.unity.xr.visionos, com.unity.polyspatial.visionos,
  com.unity.polyspatial.xr), VolumeCamera (Bounded/Unbounded modes, Volume Camera Window
  Configuration, scaling, clipping, runtime swapping), three app modes (Mixed Reality,
  Virtual Reality, Windowed), SpatialPointerDevice input (IndirectPinch, DirectPinch,
  Touch/Poke, interactionPosition, EnhancedSpatialPointerSupport, SpatialPointerKind),
  ShaderGraph→MaterialX conversion (supported/unsupported nodes, UV limits, fallback shaders),
  material support (URP Lit/Unlit, Built-in Standard, global properties), Play to Device,
  Xcode build export, Shared Space vs Full Space. PolySpatial translation system (what
  translates vs what doesn't, RenderTexture workaround for handwritten shaders, particle
  baking, Occlusion Shader for passthrough, Sprites→3D meshes), input by volume type
  (WorldTouch, Hands package, AR Foundation, head pose), UI systems (uGUI, UI Toolkit),
  volume edge clipping workaround, migration checklist for existing projects.
  Activate when working with Unity for visionOS, PolySpatial, Unity VolumeCamera,
  Unity spatial input, Unity ShaderGraph on visionOS, porting Unity apps to Apple Vision Pro,
  or migrating existing Unity projects to spatial computing.
user-invocable: true
---

# Unity PolySpatial for visionOS -- API Reference

Platform: visionOS 1.0+
Unity: 2022.3 LTS+ (Apple Silicon required)
License: Unity Pro, Industry, or Enterprise

---

## 1. Setup & Packages

### 1.1 Required Packages

| Package | Purpose |
|---------|---------|
| `com.unity.polyspatial` | Core PolySpatial runtime |
| `com.unity.xr.visionos` | visionOS XR plugin |
| `com.unity.polyspatial.visionos` | visionOS-specific PolySpatial features |
| `com.unity.polyspatial.xr` | XR integration layer |

### 1.2 Installation

1. Open **Edit > Project Settings > XR Plug-in Management**
2. Enable **Apple visionOS** plugin
3. Set **App Mode** to "Mixed Reality - Volume or Immersive Space"
4. PolySpatial packages install automatically

### 1.3 Hardware Requirements

- Apple Silicon Mac (M1/M2/M3/M4)
- Xcode with visionOS SDK
- visionOS Simulator or Apple Vision Pro device

---

## 2. Application Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| **Mixed Reality (MR)** | Overlays digital content on real world using sensors | Games, training, spatial apps |
| **Virtual Reality (VR)** | Full immersion, replaces real environment | Immersive experiences, virtual tours |
| **Windowed** | Floating 2D/3D UI in mixed reality space | Ported screen-based apps, video players |

---

## 3. Building Blocks

### 3.1 Windows

Browser-like containers supporting traditional UI with optional 3D depth.

### 3.2 Volumes

Containers for 3D content. Visible spatial environments defined by a bounding box.

### 3.3 Spaces

| Space Type | Description |
|------------|-------------|
| **Shared Space** | Multiple apps coexist; default launch mode |
| **Full Space** | Exclusive immersion; unlimited 3D generation; one app only |

---

## 4. VolumeCamera

The `VolumeCamera` component determines how Unity apps interact with visionOS modes and volumes.

Key concepts:
- **Bounded mode:** Content restricted to bounding box (up to 255 per scene)
- **Unbounded mode:** Captures entire scene, exclusive immersive mode (max 1 per scene)
- Only one VolumeCamera per GameObject
- Configurations are immutable at runtime -- swap them, don't modify
- Window Configuration assets must be in `Resources/` folder

See [api-reference.md](api-reference.md) Section 1 for full VolumeCamera properties, Window Configuration details, coordinate space, and scaling.

---

## 5. Input & Gestures

`SpatialPointerDevice` is the primary input device, mirroring SwiftUI's `SpatialEventCollection`. Use `EnhancedSpatialPointerSupport.GetPointerState(touch)` to access PolySpatial-specific data.

Key rules:
- **Colliders required** on target objects for input
- Max **2 simultaneous inputs**
- `SpatialPointerKind`: Touch, IndirectPinch, DirectPinch, Pointer, Stylus
- Don't check `DirectPinch` on `Began` phase -- a `Touch` fires first
- Ray origin/direction only in **Unbounded** mode

See [api-reference.md](api-reference.md) Section 2 for full SpatialPointerDevice properties, enum values, and EnhancedSpatialPointerSupport usage.

---

## 6. Materials & Shaders

Key points:
- **Supported:** URP Lit/Simple Lit/Unlit, Built-in Standard, ShaderGraph (converted to MaterialX)
- **NOT supported:** ShaderLab, Metal, HLSL, custom code shaders
- ShaderGraph nodes converted to MaterialX; unsupported nodes marked with `#`
- Only first **2 UV channels** usable (RealityKit limitation)
- Unsupported shaders fall back to Lit/Unlit (or render magenta if fallback disabled)

See [api-reference.md](api-reference.md) Section 3 for full material support tables, fallback behavior, limitations, and custom shader workarounds.

---

## 7. Build & Deploy

### 7.1 Build Settings

1. Add scenes to build (remove default SampleScene)
2. Set target platform: **visionOS**
3. Target SDK: **Simulator SDK** (for testing) or **Device SDK**
4. Click **Build** → save Xcode project location

### 7.2 Xcode

1. Open generated `.xcodeproj`
2. Set device target to **Apple Vision Pro** (simulator or device)
3. Build and run

### 7.3 Play to Device

Real-time testing without full rebuild:
- Use **Device Simulator** window in Unity
- Significantly reduces iteration time
- Mirrors changes live to simulator/device

---

## 8. PolySpatial Translation System (WWDC23-10088)

Source: [Create immersive Unity apps](https://developer.apple.com/videos/play/wwdc2023/10088/)

PolySpatial translates Unity rendering to RealityKit at runtime. Physics, Animation, Timeline, NavMesh, MonoBehaviours, and ScriptableObjects run unchanged in Unity -- only rendering is translated.

Key points:
- URP/Built-in shaders become `PhysicallyBasedMaterial`; ShaderGraph becomes MaterialX
- Handwritten shaders, post-processing, custom pipeline stages do NOT translate
- **RenderTexture workaround:** render unsupported shaders to texture, feed into ShaderGraph
- Hand tracking and AR data require **unbounded volume**
- UI: uGUI (Canvas) and UI Toolkit both supported
- Edge clipping workaround: duplicate mesh with back-facing material at boundaries

### 8.1 Migration Checklist (Existing Projects)

1. Upgrade to **Unity 2022+**
2. Convert handwritten shaders to **ShaderGraph**
3. Adopt **Universal Render Pipeline** (recommended over Built-in)
4. Start using **Input System** package (platform events only delivered through it)
5. Decide: **Shared Space** (bounded, more flexible) vs **Full Space** (unbounded, more power)

See [api-reference.md](api-reference.md) Section 4 for full translation tables, input methods by volume type, UI system support, and Play to Device details.

---

## 9. Critical Rules

1. **Apple Silicon required** — Intel Macs cannot build for visionOS
2. **Unity Pro license minimum** — Personal/Plus not supported
3. **No code shaders** — ShaderLab, Metal, HLSL not available; must use ShaderGraph
4. **Colliders required for input** — Objects without colliders are invisible to gestures
5. **One Unbounded VolumeCamera max** — Only one per scene
6. **Volume configurations are immutable** — Swap configurations, don't modify them
7. **2 UV channels max** — RealityKit MaterialX limitation
8. **Max 2 simultaneous inputs** — visionOS system limitation
9. **Resources folder mandatory** — Volume Camera Window Configurations must be in Resources/
10. **MaterialX conversion** — Preview in Unity may differ from device rendering

---

## Supporting Reference Files

- See [api-reference.md](api-reference.md) for full API details (VolumeCamera, SpatialPointerDevice, Materials, Translation System)
- See [examples.md](examples.md) for complete code examples and patterns
