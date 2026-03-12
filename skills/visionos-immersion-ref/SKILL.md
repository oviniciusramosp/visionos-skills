---
name: visionos-immersion-ref
description: "Reference -- Complete visionOS Immersion and Environment API reference including ImmersiveSpace scene type, immersion styles (.mixed, .full, .progressive), openImmersiveSpace/dismissImmersiveSpace actions, custom skybox creation (inverted sphere), ImageBasedLightComponent, OcclusionMaterial, PortalComponent/WorldComponent (portal crossing visionOS 2+), GroundingShadowComponent, upperLimbVisibility, preferredSurroundingsEffect, EnvironmentBlendingComponent (visionOS 26), progressive immersion aspectRatio, mixed coexistence (.immersiveEnvironmentBehavior), world recenter handler, presentation breakthrough effect, comfort guidelines, immersion design patterns (focus/transportation/narrative), interaction categories (passive/limited/hidden/active), system environment blending (visionOS 26 Amalthea). Use when implementing immersive spaces, VR/AR modes, portals, skyboxes, environment lighting, or occlusion on visionOS."
---

# visionOS Immersion & Environment API Reference

Complete reference for immersive spaces, environment control, portals, skyboxes, occlusion, and comfort guidelines on visionOS.

---

## 6. Passthrough Management

### Behavior Per Immersion Style

| Style | Passthrough Behavior |
|-------|---------------------|
| `.mixed` | Fully visible. Virtual content overlays the real world. |
| `.progressive` | Partially visible. Amount controlled by Digital Crown and the configured range. |
| `.full` | Hidden by default. Digital Crown can blend it back in. |

### Key Notes

- In `.mixed` mode, passthrough is always on. You cannot programmatically hide it.
- In `.full` mode, passthrough is off by default but the user retains Digital Crown control.
- In `.progressive` mode, the `initialAmount` and `range` parameters determine how much passthrough is visible at launch.
- There is no API to programmatically lock passthrough off -- the user always has Digital Crown control.

---

## 7. upperLimbVisibility

Controls the visibility of the user's hands (and optionally arms) in immersive spaces.

### Values

| Value | Description |
|-------|-------------|
| `.automatic` | System decides based on context (default). Hands typically visible in `.mixed`, hidden in `.full`. |
| `.visible` | Hands are always rendered on top of virtual content. |
| `.hidden` | Hands are not rendered. Useful for fully virtual hand models. |

### Usage

Applied as a scene modifier on the `ImmersiveSpace`:

```swift
ImmersiveSpace(id: "game") {
    GameView()
}
.immersionStyle(selection: .constant(.full), in: .full)
.upperLimbVisibility(.visible) // Always show user's hands
```

### Behavior Notes

- `.visible` ensures hands render even in `.full` immersion where they would normally be hidden.
- `.hidden` does NOT disable hand tracking -- only the visual rendering of the user's real hands. ARKit hand tracking data remains available.
- When using custom virtual hand models, set `.hidden` to avoid double-rendering. See [ARKit examples](../visionos-arkit-ref/examples.md) for the complete "Glove Pattern" (animating custom hand models with `HandSkeleton` joint rotations).
- This modifier affects upper limbs (hands and forearms). It does not affect the rest of the body.

---

## 8. preferredSurroundingsEffect

Applies visual effects to the passthrough feed around the immersive content.

### .systemDark

Dims the passthrough surroundings, creating a darkened environment that helps virtual content stand out.

```swift
ImmersiveSpace(id: "theater") {
    TheaterView()
}
.immersionStyle(selection: .constant(.mixed), in: .mixed)
.preferredSurroundingsEffect(.systemDark)
```

### Usage Notes

- Only effective in `.mixed` and `.progressive` styles (where passthrough is visible).
- Has no visible effect in `.full` immersion (passthrough is already hidden).
- The dimming level is system-controlled; you cannot set a custom dim amount.
- Useful for media viewing, presentations, or any scenario where you want to focus attention on virtual content.

```swift
// Combine with progressive for a theater-like effect
ImmersiveSpace(id: "cinema") {
    CinemaView()
}
.immersionStyle(selection: .constant(.progressive), in: .progressive)
.preferredSurroundingsEffect(.systemDark)
```

---

### immersiveContentBrightness (Destination Video Pattern)

Control brightness of content in progressive immersion:

```swift
ImmersiveSpace(id: "videoSpace") {
    ImmersiveEnvironmentView()
        .preferredSurroundingsEffect(surroundingsEffect)
}
.immersiveContentBrightness(contentBrightness)  // .automatic, .bright, .dim
.immersionStyle(selection: .constant(.progressive), in: .progressive)
```

Use `.immersiveContentBrightness()` as a **scene modifier** to adjust how bright virtual content appears relative to the passthrough environment. Combine with `.preferredSurroundingsEffect` for theater-like video experiences.

---

## 12. Comfort Guidelines

### Content Placement

- Place primary content at a comfortable distance: **1 to 3 meters** from the user.
- Avoid placing content closer than **0.5 meters** -- it causes eye strain and discomfort.
- Content directly behind the user should be avoided or announced audibly.
- Anchor primary content at or slightly below eye level (natural gaze is ~15 degrees below horizontal).

### Grounding Shadows

- Always use `GroundingShadowComponent` for objects near surfaces in `.mixed` mode.
- Grounding shadows help users perceive the spatial position of virtual objects.
- Without shadows, objects appear to float unnaturally.

### Motion Comfort

- Avoid moving the entire virtual world around the user. Move objects within the world instead.
- If camera motion is necessary, keep it slow and predictable.
- Provide a stable horizon or reference frame to reduce motion sickness.
- Never rotate the user's viewpoint programmatically without their input.
- Use teleportation or fade transitions instead of smooth locomotion for travel.

### Recentering

- Provide a recenter button or gesture that realigns content to the user's current position and facing direction.
- Use `GeometryReader3D` or head tracking to detect the user's position and adjust content placement.

```swift
// Simple recenter by updating root entity position
func recenter(rootEntity: Entity, headTransform: simd_float4x4) {
    let headPosition = SIMD3<Float>(
        headTransform.columns.3.x,
        headTransform.columns.3.y,
        headTransform.columns.3.z
    )
    let headForward = -SIMD3<Float>(
        headTransform.columns.2.x,
        headTransform.columns.2.y,
        headTransform.columns.2.z
    )
    rootEntity.position = headPosition + headForward * 2.0
    rootEntity.position.y = headPosition.y // Keep at eye level
}
```

### Depth Cues

- Use lighting and shadows to communicate depth.
- Overlapping objects and relative size help with spatial perception.
- Avoid flat, unlit surfaces in immersive spaces -- they lose depth perception.
- In `.full` immersion, provide a ground plane or environment to give users a sense of scale and orientation.

### Additional Guidelines

- Respect the user's physical space. Do not place interactive content where they would need to reach uncomfortably.
- Provide visual and/or audio feedback for interactions -- spatial UI needs strong feedback signals.
- Avoid rapid flashing or strobing effects.
- Offer comfort settings (reduced motion, simplified backgrounds) for sensitive users.

---

## 13. visionOS 26 Immersion Enhancements (WWDC25-290)

Source: [Set the scene with SwiftUI in visionOS](https://developer.apple.com/videos/play/wwdc2025/290/)

### 13.1 Progressive Immersion with Aspect Ratio

```swift
ImmersiveSpace(id: "theater") {
    TheaterView()
}
.immersionStyle(selection: .constant(.progressive(aspectRatio: .portrait)), in: .progressive)
```

The `aspectRatio` parameter (`.portrait`, `.landscape`) controls the shape of the progressive immersion viewport.

### 13.2 Mixed Immersion Coexistence

```swift
ImmersiveSpace(id: "shared") {
    SharedView()
}
.immersionStyle(selection: .constant(.mixed), in: .mixed)
.immersiveEnvironmentBehavior(.coexist)
```

`.immersiveEnvironmentBehavior(.coexist)` allows the immersive space to coexist with other environments rather than replacing them.

### 13.3 World Recenter Handler

```swift
RealityView { content in
    // ...
}
.onWorldRecenter {
    // Called when user recenters their world
    // Reset content position relative to new world origin
    resetContentPosition()
}
```

### 13.4 Presentations from Volumes (Breakthrough Effect)

Present content that breaks through the volume boundary:

```swift
Model3D(named: "trophy")
    .presentationBreakthroughEffect(.subtle) // .subtle | .prominent | .none

// On entities directly:
entity.components[BreakthroughEffect.self] = .prominent
```

The breakthrough effect allows content to visually extend beyond its container volume, with `.subtle` for minor overflow and `.prominent` for dramatic effects.

---

## 14. Immersion Design Patterns (Meet with Apple 219)

Source: [Design immersive and interactive experiences](https://developer.apple.com/videos/play/meet-with-apple/219/)

### 14.1 Three Immersion Patterns

| Pattern | Description | Example |
|---------|-------------|---------|
| **Focus** | Dim passthrough to draw attention to content | Mindfulness app, media viewing |
| **Transportation** | Bring immersive world to the viewer's space | Encounter Dinosaurs (portal opens in room) |
| **Narrative** | Change immersion level to support story progression | Start in mixed, transition to full as story deepens |

### 14.2 Four Interaction Categories

| Category | Description | Example |
|----------|-------------|---------|
| **Passive** | Viewer observes, no interaction required | Apple Immersive Video playback |
| **Limited** | Simple, occasional interactions | Tap to proceed, look to trigger |
| **Hidden** | Subtle interactions the viewer may not notice | Head position triggers events, microphone input creates echo |
| **Active** | Full interactive engagement | Games, creative tools, object manipulation |

### 14.3 Sound as Attention Guide

- Spatial audio guides viewer gaze toward intended focal points
- Absence of expected sound "almost feels like somebody covered your ears"
- Randomization of sound location/timing creates naturalism
- Layering spatial sources with ambient background builds presence

### 14.4 Coordinate Space Awareness

- Immersive content is relative to the floor coordinate space
- Digital Crown press-and-hold recenters the experience
- Room scanning provides floor, wall, angled plane, and object recognition for content placement

## 15. System Environment Blending (visionOS 26) — Meet with Apple 217

Source: [What's new in interactive media for visionOS](https://developer.apple.com/videos/play/meet-with-apple/217/)

Immersive space content can now **blend with system environments** (e.g., Moon, Amalthea). Users can interact with your story in any system environment. New system environment in visionOS 26: Jupiter's moon **Amalthea**.

---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
