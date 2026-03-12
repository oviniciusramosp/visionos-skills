# Examples & Patterns

## 1. VolumeCamera Setup

### 1.1 Basic Bounded Volume

```csharp
using Unity.PolySpatial;
using UnityEngine;

public class VolumeSetup : MonoBehaviour
{
    [SerializeField] private VolumeCameraWindowConfiguration boundedConfig;
    [SerializeField] private VolumeCameraWindowConfiguration unboundedConfig;

    private VolumeCamera volumeCamera;

    void Start()
    {
        volumeCamera = GetComponent<VolumeCamera>();
        // Bounded mode starts automatically if OpenWindowOnLoad is true
    }

    public void SwitchToImmersive()
    {
        // Swap to unbounded (triggers Close → Open → Resize events)
        volumeCamera.WindowConfiguration = unboundedConfig;
    }

    public void SwitchToBounded()
    {
        volumeCamera.WindowConfiguration = boundedConfig;
    }
}
```

### 1.2 Volume Camera Window Configuration

Create via: **Assets > Create > PolySpatial > Volume Camera Window Configuration**

Must be placed in a `Resources/` folder.

| Configuration | Mode | OutputDimensions | WindowWorldAlignment |
|---------------|------|------------------|----------------------|
| BoundedDefault | Bounded | (1, 1, 1) meters | Gravity Aligned |
| ImmersiveConfig | Unbounded | ignored | Adaptive |
| LargeVolume | Bounded | (3, 3, 3) meters | Gravity Aligned |

---

## 2. Input Handling

### 2.1 Enhanced Touch Input (Recommended)

```csharp
using UnityEngine;
using UnityEngine.InputSystem.EnhancedTouch;
using Unity.PolySpatial.InputDevices;
using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;

public class SpatialInputHandler : MonoBehaviour
{
    void OnEnable()
    {
        EnhancedTouchSupport.Enable();
    }

    void OnDisable()
    {
        EnhancedTouchSupport.Disable();
    }

    void Update()
    {
        foreach (var touch in Touch.activeTouches)
        {
            SpatialPointerState pointerState =
                EnhancedSpatialPointerSupport.GetPointerState(touch);

            switch (touch.phase)
            {
                case UnityEngine.InputSystem.TouchPhase.Began:
                    HandleTouchBegan(pointerState);
                    break;
                case UnityEngine.InputSystem.TouchPhase.Moved:
                    HandleTouchMoved(pointerState);
                    break;
                case UnityEngine.InputSystem.TouchPhase.Ended:
                    HandleTouchEnded(pointerState);
                    break;
            }
        }
    }

    void HandleTouchBegan(SpatialPointerState state)
    {
        if (state.targetObject != null)
        {
            Debug.Log($"Tapped: {state.targetObject.name}");
            Debug.Log($"Position: {state.interactionPosition}");
            Debug.Log($"Kind: {state.Kind}");
        }
    }

    void HandleTouchMoved(SpatialPointerState state)
    {
        // Use deltaInteractionPosition for drag
        Vector3 delta = state.deltaInteractionPosition;
        if (state.targetObject != null)
        {
            state.targetObject.transform.position += delta;
        }
    }

    void HandleTouchEnded(SpatialPointerState state)
    {
        // Cleanup
    }
}
```

### 2.2 Input Action Map (Alternative)

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class ActionMapInput : MonoBehaviour
{
    [SerializeField] private InputActionReference pointerAction;

    void OnEnable()
    {
        pointerAction.action.Enable();
        pointerAction.action.performed += OnPointerPerformed;
    }

    void OnDisable()
    {
        pointerAction.action.performed -= OnPointerPerformed;
        pointerAction.action.Disable();
    }

    void OnPointerPerformed(InputAction.CallbackContext ctx)
    {
        var device = ctx.control.device as SpatialPointerDevice;
        if (device != null)
        {
            var position = device.interactionPosition.ReadValue();
            var kind = device.kind.ReadValue();
        }
    }
}
```

### 2.3 Detecting Interaction Kind

```csharp
void HandleInput(SpatialPointerState state)
{
    switch (state.Kind)
    {
        case SpatialPointerKind.IndirectPinch:
            // User is looking at object and pinching (most common)
            break;
        case SpatialPointerKind.DirectPinch:
            // User is directly pinching the object with hand
            // NOTE: Don't check this on Began phase — Touch fires first
            break;
        case SpatialPointerKind.Touch:
            // User is poking/touching the object directly
            break;
    }
}
```

---

## 3. Material Setup

### 3.1 Normal Map Configuration

For non-ShaderGraph materials, normal maps require special import:
1. Set Texture Type to **Default** (not Normal Map)
2. Uncheck **sRGB (Color Texture)**

### 3.2 ShaderGraph for visionOS

Use only Lit or Unlit master nodes. Unsupported nodes show `#` in editor.

```
// Supported targets:
// - Universal Render Pipeline (URP)
// - Built-In Render Pipeline

// Supported surface types:
// - Opaque
// - Transparent

// UV channels: UV0 and UV1 only (UV2+ not supported)
```

### 3.3 PolySpatial Lighting Node

For custom illumination in ShaderGraph:
1. Add **PolySpatial Lighting** node
2. Applies Unity's internal lighting calculations per-material
3. Use when default lighting conversion doesn't match expectations

---

## 4. Scene Structure Pattern

```
Scene Root
├── VolumeCamera (GameObject)
│   ├── VolumeCamera component
│   │   ├── WindowConfiguration → BoundedConfig (in Resources/)
│   │   ├── Dimensions: (1, 1, 1)
│   │   └── OpenWindowOnLoad: true
│   └── Camera component (optional, for Game view preview)
├── Content Root
│   ├── 3D Models (with Colliders for input!)
│   ├── UI Canvas
│   └── Lights
└── Managers
    ├── InputHandler
    └── SceneController
```

---

## 5. Build Checklist

1. Remove default SampleScene from Build Settings
2. Add your scenes (launcher scene first)
3. Target platform: visionOS
4. Target SDK: Simulator SDK (dev) or Device SDK (production)
5. Verify all Volume Camera Window Configurations are in `Resources/`
6. Verify all interactive objects have Colliders
7. Check ShaderGraph for `#` unsupported node markers
8. Test with Play to Device before full build

---

## 6. Unity VR Fully Immersive Space (WWDC23-10093)

Source: [Bring your Unity VR app to a fully immersive space](https://developer.apple.com/videos/play/wwdc2023/10093/)

### 6.1 Key Technologies

| Technology | Purpose |
|---|---|
| **Immersive Space (Full Immersive style)** | Replaces real surroundings |
| **Compositor Services** | Metal rendering pipeline for fully immersive content |
| **ARKit** | Body position, skeletal hand tracking |
| **Universal Render Pipeline (URP)** | Ideal choice for visionOS rendering |

### 6.2 Graphics Preparation

| Feature | Description |
|---|---|
| **Static Foveated Rendering** | Concentrates pixel density at lens center; works with all URP features; new Unity 2022 APIs |
| **Single-Pass Instanced Rendering** | Metal API support; one draw call for both eyes; reduces CPU culling/shadow overhead |
| **Depth Buffer** | System compositor uses for reprojection; missing depth shows error color; skybox must write depth |

### 6.3 Input Options

| Approach | Use Case |
|---|---|
| **XR Interaction Toolkit (XRI)** | High-level interactions: grab, teleport, socket, poke, gaze |
| **Unity Input System** | System gestures (pinch with position/rotation, gaze direction) |
| **Unity Hands Package** | Raw joint data for custom gesture detection |

### 6.4 XRI Interactable / Interactor Types

| Interactable | Description |
|---|---|
| `Simple` | Basic interaction, `SelectEntered`/`SelectExited` events |
| `Grab` | Follows interactor, inherits velocity on release |
| `TeleportArea` / `TeleportAnchor` | Teleportation targets |

| Interactor | Description |
|---|---|
| `Direct Interactor` | Touch-based, proximity detection |
| `Ray Interactor` | Far-field, configurable curves/lines, DOF limiting |
| `Socket Interactor` | Contextual placement areas (e.g., battery in socket) |
| `Poke Interactor` | Direction-filtered touch (pressing buttons) |
| `Gaze Interactor` | Eye gaze (extends Ray), auto-enlarges colliders |

### 6.5 Detecting Extended Index Finger (Raw Joints)

```csharp
static bool IsIndexExtended(XRHand hand)
{
    if (!(hand.GetJoint(XRHandJointID.Wrist).TryGetPose(out var wristPose) &&
          hand.GetJoint(XRHandJointID.IndexTip).TryGetPose(out var tipPose) &&
          hand.GetJoint(XRHandJointID.IndexIntermediate).TryGetPose(out var intermediatePose)))
    {
        return false;
    }

    var wristToTip = tipPose.position - wristPose.position;
    var wristToIntermediate = intermediatePose.position - wristPose.position;
    return wristToTip.sqrMagnitude > wristToIntermediate.sqrMagnitude;
}
```

**API:** `XRHand.GetJoint(XRHandJointID)` → `.TryGetPose(out Pose)` → `.position`, `.rotation`.

### 6.6 Recommendations

1. Use **Unity 2022+** for new projects
2. Adopt **Universal Render Pipeline** (all future improvements target URP)
3. Adapt controller-based interactions to **hand-based input**
4. Use **XR Interaction Toolkit** and **Unity Hands Package**
5. Ensure correct **depth buffer writing** for all custom effects (skybox, water, transparency)

---
