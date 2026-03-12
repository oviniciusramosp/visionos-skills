---
name: visionos-hover-effects-ref
description: "Reference -- Complete visionOS Hover Effects API reference including SwiftUI .hoverEffect() modifier (.automatic, .highlight, .lift), CustomHoverEffect protocol (visionOS 2+), block-based hover effects with isActive/proxy, supported 2D modifiers (scaleEffect, rotationEffect, offset, opacity, clipShape), HoverEffectGroup with namespace, RealityKit HoverEffectComponent (.spotlight, .highlight, .shader styles), ShaderGraph HoverState node (Intensity, Time Since Hover Start), Compositor Services tracking areas hover (visionOS 26), privacy-preserving precomputed architecture. Use when implementing hover feedback, custom hover animations, entity hover effects, or shader-based hover on visionOS."
---

# visionOS Hover Effects API Reference

Hover effects provide visual feedback when users look at interactive elements on visionOS. The system uses a privacy-preserving, precomputed architecture -- effects are defined declaratively and the system applies them without exposing gaze data to app code.

---

## 3. Supported Modifiers in CustomHoverEffect

Only a specific subset of SwiftUI modifiers can be used inside a `CustomHoverEffect` body. These are 2D modifiers that the system can precompute and interpolate.

### Supported (YES)

| Modifier | Example |
|----------|---------|
| `scaleEffect` | `.scaleEffect(isActive ? 1.1 : 1.0)` |
| `rotationEffect` | `.rotationEffect(.degrees(isActive ? 10 : 0))` |
| `offset` | `.offset(x: isActive ? 5 : 0, y: isActive ? -5 : 0)` |
| `opacity` | `.opacity(isActive ? 1.0 : 0.7)` |
| `clipShape` | `.clipShape(isActive ? .rect(cornerRadius: 20) : .rect(cornerRadius: 8))` |

### NOT Supported (NO)

| Modifier | Reason |
|----------|--------|
| `offset(z:)` | 3D offset not interpolatable in precomputed system |
| `rotation3DEffect` | Full 3D rotations not supported |
| `shadow` | Shadow rendering cannot be precomputed |
| `blur` | Not part of the precomputed subset |
| `foregroundStyle` | Color/material changes not supported |
| `background` | Background changes not supported |
| `overlay` | Overlay changes not supported |
| `frame` | Layout changes not supported |

Using unsupported modifiers will compile but the effect will not apply or may be ignored at runtime.

---

## 4. Animation Support

### Standard Animations

Custom hover effects support SwiftUI animation modifiers:

```swift
.hoverEffect { content, isActive, proxy in
    content
        .scaleEffect(isActive ? 1.1 : 1.0)
        .animation(.easeInOut(duration: 0.3), value: isActive)
}
```

### Delayed Effects

For staggered or delayed hover animations, use `delay`:

```swift
.hoverEffect { content, isActive, proxy in
    content
        .scaleEffect(isActive ? 1.05 : 1.0)
        .opacity(isActive ? 1.0 : 0.8)
        .animation(.easeInOut(duration: 0.2), value: isActive)
}
```

**Recommended values:**
- Duration: `0.2` to `0.4` seconds for responsive feel
- Spring: `.spring(response: 0.3, dampingFraction: 0.7)` for natural motion
- Delay: `0.0` to `0.1` seconds max; longer delays feel unresponsive

```swift
// Spring animation (recommended)
.hoverEffect { content, isActive, proxy in
    content
        .scaleEffect(isActive ? 1.08 : 1.0)
        .animation(.spring(response: 0.3, dampingFraction: 0.7), value: isActive)
}
```

---

## 9. Privacy Model

### Precomputed Architecture

visionOS hover effects are designed around a **privacy-preserving precomputed model**:

1. **No gaze data exposed** -- Apps never receive raw eye-tracking coordinates.
2. **Precomputed snapshots** -- The system captures idle and hovered states at build time, then interpolates at runtime.
3. **System-driven transitions** -- The OS handles the interpolation between states using the eye-tracking hardware. App code does not run per frame.

### No onHover Callback for Gaze

Unlike iPadOS/macOS where `.onHover { isHovered in }` fires for pointer hover, on visionOS:

- `.onHover` does **not** fire for eye gaze. It only fires for indirect input (trackpad pointer).
- There is no API to detect "the user is looking at this view" for privacy reasons.
- Hover effects are purely visual and declarative.

```swift
// This does NOT fire from eye gaze on visionOS
.onHover { isHovered in
    // Only triggers for trackpad/pointer input, NOT gaze
    print("Hovered: \(isHovered)")
}
```

### No Runtime Callbacks

- Custom hover effects cannot trigger state changes
- No delegate or callback pattern for hover begin/end from gaze
- Effects are sandboxed visual transformations only

---

## 11. Platform Availability Summary

| API | Minimum visionOS | Notes |
|-----|-------------------|-------|
| `.hoverEffect()` | visionOS 1.0 | Built-in effects: `.automatic`, `.highlight`, `.lift` |
| `.hoverEffect(.automatic)` | visionOS 1.0 | Default system behavior |
| `.hoverEffect(.highlight)` | visionOS 1.0 | Spotlight-style highlight |
| `.hoverEffect(.lift)` | visionOS 1.0 | Lift + specular |
| `.contentShape(.hoverEffect, _)` | visionOS 1.0 | Custom hover hit-testing shape |
| `.hoverEffectDisabled()` | visionOS 1.0 | Disable hover in subtree |
| `CustomHoverEffect` protocol | visionOS 2.0 | Custom precomputed effects |
| Block-based `.hoverEffect { }` | visionOS 2.0 | Inline custom effects |
| `HoverEffectGroup` / `@Namespace` | visionOS 2.0 | Grouped hover activation |
| `HoverEffect(.empty)` | visionOS 2.0 | Type-erased empty effect |
| `HoverEffectComponent` | visionOS 1.0 | RealityKit entity hover |
| `SpotlightHoverEffectStyle` | visionOS 1.0 | RealityKit spotlight |
| `HighlightHoverEffectStyle` | visionOS 1.0 | RealityKit highlight |
| `ShaderHoverEffectStyle` | visionOS 1.0 | ShaderGraph-driven hover |
| ShaderGraph `HoverState` node | visionOS 1.0 | Intensity + Time outputs |
| `HoverEffectComponent.GroupID` | visionOS 26 | RealityKit entity grouping |
| `ManipulationComponent` auto-hover | visionOS 26 | Automatic hover for manipulable entities |
| Compositor Services tracking areas | visionOS 26 | Metal app hover via textures |

---

## Quick Decision Guide

- **Standard button/control** -- Use `.hoverEffect()` (automatic) or `.hoverEffect(.highlight)`
- **Card or tile UI** -- Use `.hoverEffect(.lift)` or custom scale + opacity effect
- **Custom 2D animation** -- Use `CustomHoverEffect` with supported modifiers
- **3D entity in RealityKit** -- Use `HoverEffectComponent` with spotlight/highlight/shader
- **Custom GPU effect on entity** -- Use `ShaderHoverEffectStyle` + ShaderGraph HoverState node
- **Metal rendering pipeline** -- Use Compositor Services tracking areas (visionOS 26+)
- **Grouped elements** -- Use `HoverEffectGroup` with `@Namespace` or `.hoverEffectGroup()`
- **Accessibility** -- Conditionally swap effects based on `accessibilityReduceMotion`


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
