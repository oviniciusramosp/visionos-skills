# API Reference

## 1. VolumeCamera Component

The `VolumeCamera` component determines how Unity apps interact with visionOS modes and volumes.

### 1.1 Component Properties

| Property | Description |
|----------|-------------|
| `CullingMask` | Layer-based filtering for visible objects |
| `Dimensions` | Unscaled bounding box size (multiplied by transform scale) |
| `ScaleContentWithWindow` | Whether content resizes with window adjustments |
| `OpenWindowOnLoad` | Auto-opens the volume on scene load |
| `TargetDisplay` | Which Game tab display renders the volume |

**Constraint:** Only one VolumeCamera per GameObject. Use separate GameObjects for multiple cameras.

### 1.2 Bounded vs Unbounded

| Mode | Behavior | Limit |
|------|----------|-------|
| **Bounded** | Content restricted to bounding box; mapped to visionOS Volume Window; GPU clipping at edges | Up to 255 per scene |
| **Unbounded** | Captures entire scene; exclusive/immersive mode; dimensions ignored | Maximum 1 per scene |

### 1.3 Volume Camera Window Configuration

Immutable assets stored in `Resources/` folder.

**Create:** Assets > Create > PolySpatial > Volume Camera Window Configuration

| Property | Description |
|----------|-------------|
| `Mode` | Bounded, Unbounded, or Metal |
| `WindowWorldAlignment` | `.adaptive` (tilts toward user) or `.gravityAligned` (stays horizontal) |
| `OutputDimensions` | Physical size in meters (e.g., 3x3x3) |
| `WindowResizingLimits` | Fixed Size, Limit Minimum, or Limit Minimum/Maximum |

### 1.4 Runtime Configuration Swapping

Configurations cannot be modified at runtime but can be swapped:

```csharp
// Swap configuration (triggers Close → Open → Resize events)
volumeCamera.WindowConfiguration = newBoundedConfig;
```

**Event sequence on swap:** `WindowEvent.Closed` → `WindowEvent.Opened` → `WindowEvent.Resized`

### 1.5 Coordinate Space & Scaling

- **Source OBB:** Centered at camera transform; size = Dimensions x GameObject scale
- **Target OBB:** visionOS window; size = Output Dimensions
- Adjusting source dimensions = zooming in/out
- Output dimensions only affect real-world display size

---

## 2. SpatialPointerDevice

Primary input device for visionOS, mirrors SwiftUI's `SpatialEventCollection`.

### 2.1 Properties

| Property | Type | Description |
|----------|------|-------------|
| `.interactionPosition` | `Vector3` | World-space interaction point (updates during input) |
| `.deltaInteractionPosition` | `Vector3` | Delta from prior to current position |
| `.startInteractionPosition` | `Vector3` | Initial interaction point (collider-based) |
| `.startInteractionRayOrigin` | `Vector3` | Eye gaze ray origin (unbounded mode only) |
| `.startInteractionRayDirection` | `Vector3` | Eye gaze ray direction (unbounded mode only) |
| `.inputDevicePosition` | `Vector3` | Pinch point between thumb and index finger |
| `.inputDeviceRotation` | `Quaternion` | Pinch rotation orientation |
| `.kind` | `SpatialPointerKind` | Interaction type |
| `.targetId` | `int` | Instance ID of target object |
| `.phase` | `TouchPhase` | Touch state (Began, Moved, Ended, etc.) |
| `.targetObject` | `GameObject` | Direct reference to target |

### 2.2 SpatialPointerKind Enum

| Value | Description |
|-------|-------------|
| `Touch` | Direct poke interaction |
| `IndirectPinch` | Eye gaze + pinch gesture |
| `DirectPinch` | Direct hand pinch on object |
| `Pointer` | Pointer-based interaction |
| `Stylus` | Stylus input |

### 2.3 EnhancedSpatialPointerSupport

Access PolySpatial-specific data from active touches:

```csharp
using UnityEngine.InputSystem.EnhancedTouch;
using Unity.PolySpatial.InputDevices;

// Enable enhanced touch
EnhancedTouchSupport.Enable();

// In Update:
foreach (var touch in Touch.activeTouches)
{
    SpatialPointerState pointerState =
        EnhancedSpatialPointerSupport.GetPointerState(touch);

    var kind = pointerState.Kind;             // SpatialPointerKind
    var target = pointerState.targetObject;   // GameObject
    var position = pointerState.interactionPosition;
}
```

### 2.4 Input Action Maps

`SpatialPointerDevice` listed under **Other** section in Input Action maps:
- Primary Spatial Pointer
- Spatial Pointer #0
- Spatial Pointer #1

Maximum **2 simultaneous inputs** supported.

### 2.5 Input Critical Rules

- **Colliders required:** Target objects MUST have a collider to receive input
- **IndirectPinch timing:** Don't check `Kind.DirectPinch` on `Began` phase — a `Kind.Touch` fires first; DirectPinch is set in a later phase
- Ray origin/direction only available in **Unbounded** mode

---

## 3. Materials & Shaders

### 3.1 Supported Materials

| Material | Support |
|----------|---------|
| URP Lit | Yes |
| URP Simple Lit | Yes |
| URP Unlit | Yes |
| Built-in Standard (Metallic) | Yes |
| Built-in Standard (Specular) | Yes |
| ShaderGraph (Lit/Unlit) | Yes (converted to MaterialX) |
| ShaderLab / Metal / Custom code | **NOT supported** |

### 3.2 ShaderGraph to MaterialX Conversion

Unity ShaderGraphs are converted to MaterialX for RealityKit rendering:

- Unsupported nodes marked with `#` symbol in editor
- **Only first 2 UV channels** usable (RealityKit MaterialX limitation)
- Global properties applied separately to all material instances (no native global support)

### 3.3 Fallback Behavior

| Setting | Behavior |
|---------|----------|
| `Enable Fallback Shader Conversion` = ON | Unsupported shaders fall back to basic Lit/Unlit |
| `Enable Fallback Shader Conversion` = OFF | Unsupported shaders render as **magenta** |

### 3.4 Material Limitations

| Feature | Status |
|---------|--------|
| Smoothness from texture channels | Not supported |
| Normal scale | Not supported |
| Occlusion intensity | Not supported |
| Smoothness source parameter | Not supported |

### 3.5 Custom Shader Workarounds

- Copy shader graphs from `Packages/PolySpatial/Resources/Shaders/` and modify
- Use **PolySpatial Lighting Node** for Unity's internal illumination on per-material basis
- Normal maps: use `Default` texture type with `sRGB` unchecked

---

## 4. PolySpatial Translation System (WWDC23-10088)

Source: [Create immersive Unity apps](https://developer.apple.com/videos/play/wwdc2023/10088/)

### 4.1 What PolySpatial Translates to RealityKit

| Unity Feature | RealityKit Translation |
|---------------|----------------------|
| URP Lit/Simple Lit/Complex Lit | `PhysicallyBasedMaterial` |
| Built-in Standard Shader | `PhysicallyBasedMaterial` |
| ShaderGraph (custom) | MaterialX → `ShaderGraphMaterial` |
| Unlit Shader | Unlit material (solid color/texture, no lighting) |
| Occlusion Shader | Lets passthrough show through object (AR integration) |
| MeshRenderer | RealityKit mesh entity |
| SkinnedMeshRenderer | Rigged character entity |
| Particle System (Shuriken) | RealityKit particles (compatible) or baked meshes (incompatible) |
| Sprites | 3D meshes |

### 4.2 What Does NOT Translate

| Unity Feature | Status |
|---------------|--------|
| Handwritten shaders (ShaderLab/HLSL/Metal) | NOT supported for RealityKit rendering |
| Post-processing effects | NOT available |
| Custom pipeline stages | NOT available |
| Incompatible particle effects | Baked to meshes (lower quality) |

**Workaround for handwritten shaders:** Render to `RenderTexture` in Unity, then use that texture as input to a ShaderGraph for display through RealityKit.

### 4.3 Simulation Features (Work Unchanged)

Physics, Animation, Timeline, NavMesh, MonoBehaviours, ScriptableObjects -- all run in Unity as normal. Only rendering is translated to RealityKit.

### 4.4 Input Methods by Volume Type

| Input Method | Bounded Volume | Unbounded Volume | API |
|-------------|---------------|-----------------|-----|
| Tap (Look & Tap / Direct Touch) | Yes | Yes | `WorldTouch` events |
| Hand Tracking | No | Yes | Unity `Hands` package |
| Head Pose | No | Yes | Input System |
| AR Data (planes, world mesh, image markers) | No | Yes | ARKit / AR Foundation |
| Bluetooth (controllers, keyboard) | Yes | Yes | Input System |

**Key:** Hand tracking and AR data require **unbounded volume** + explicit permission request.

### 4.5 UI System Support

| UI System | Support |
|-----------|---------|
| **uGUI (Canvas)** | Supported |
| **UI Toolkit** | Supported |
| **Custom UI** | Works if using MeshRenderers or drawing to RenderTexture on mesh |

### 4.6 Volume Camera Edge Clipping

Content intersecting bounded volume edges gets clipped. **Workaround:** Place same mesh twice with a back-facing material to visually fill clipped sections at boundaries.

### 4.7 Play to Device Features

- Instant preview without full build
- Live changes to scene hierarchy, materials, textures, ShaderGraphs
- Events sent back to editor for interaction testing
- Simulation runs in editor with debugger attached
- **Limitation:** Only available for shared space content (not fully immersive)
