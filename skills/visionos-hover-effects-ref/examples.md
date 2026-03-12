# Examples & Patterns

## 1. SwiftUI HoverEffect

### .hoverEffect() Modifier

The primary API for adding hover feedback to SwiftUI views.

```swift
// Default automatic effect
Button("Tap Me") {
    performAction()
}
.hoverEffect()

// Specific effect style
Button("Tap Me") {
    performAction()
}
.hoverEffect(.highlight)
```

### HoverEffect Struct

Three built-in effect styles:

| Style | Description |
|-------|-------------|
| `.automatic` | System chooses the best effect for the context. Default. |
| `.highlight` | Applies a subtle highlight/spotlight that follows the gaze point on the surface. |
| `.lift` | Lifts the view toward the user and applies a specular highlight. |

```swift
// Each built-in style
Text("Automatic").hoverEffect(.automatic)
Text("Highlight").hoverEffect(.highlight)
Text("Lift").hoverEffect(.lift)
```

### contentShape for Hover

Control the hit-testing shape independently for hover:

```swift
RoundedRectangle(cornerRadius: 16)
    .fill(.blue)
    .frame(width: 200, height: 80)
    .contentShape(.hoverEffect, RoundedRectangle(cornerRadius: 16))
    .hoverEffect()
```

Use `.contentShape(.hoverEffect, shape)` to define the hover region separately from the interaction region (`.contentShape(.interaction, shape)`).

### Hierarchy Modifiers

Control how hover effects propagate through the view hierarchy:

```swift
// Disable hover effects for all descendants
VStack {
    Button("No Hover") { }
    Button("Also No Hover") { }
}
.hoverEffectDisabled()

// Check if hover effects are disabled in the environment
struct MyView: View {
    @Environment(\.isHoverEffectEnabled) var isHoverEffectEnabled

    var body: some View {
        Button("Action") { }
            .hoverEffect(isHoverEffectEnabled ? .highlight : .automatic)
    }
}
```

### Environment Values

```swift
@Environment(\.isHoverEffectEnabled) var isHoverEffectEnabled
```

Returns `false` when hover effects have been disabled by a parent via `.hoverEffectDisabled()`.

---

## 2. CustomHoverEffect Protocol (visionOS 2+)

Available starting visionOS 2.0. Allows defining custom visual transformations that run when the user looks at a view.

### Protocol Definition

```swift
protocol CustomHoverEffect {
    func body(content: Content, isActive: Bool) -> some CustomHoverEffect
}
```

### Block-Based Modifier

The simplest way to create a custom hover effect inline:

```swift
Button("Custom Hover") {
    performAction()
}
.hoverEffect { content, isActive, proxy in
    content
        .scaleEffect(isActive ? 1.05 : 1.0)
        .opacity(isActive ? 1.0 : 0.8)
}
```

**Parameters:**
- `content` -- A proxy representing the view's visual appearance. Apply modifiers to this.
- `isActive` -- `true` when the user is looking at the element, `false` otherwise.
- `proxy` -- A `GeometryProxy` providing the view's size and coordinate space.

### Precomputed Nature

Custom hover effects are **precomputed**, not evaluated at runtime per frame. The system captures two snapshots:
1. The view with `isActive = false` (idle state)
2. The view with `isActive = true` (hovered state)

The system interpolates between these two states. This means:
- No arbitrary Swift code executes during hover
- No state changes, network calls, or side effects
- Only the supported subset of SwiftUI modifiers works
- The effect is defined once and the system handles transitions

### Inline Usage

```swift
Image(systemName: "star.fill")
    .font(.largeTitle)
    .hoverEffect { content, isActive, proxy in
        content
            .scaleEffect(isActive ? 1.2 : 1.0)
            .rotationEffect(.degrees(isActive ? 15 : 0))
    }
```

### Reusable Struct Pattern

```swift
struct PulseHoverEffect: CustomHoverEffect {
    func body(content: Content, isActive: Bool) -> some CustomHoverEffect {
        content
            .scaleEffect(isActive ? 1.1 : 1.0)
            .opacity(isActive ? 1.0 : 0.85)
    }
}

// Usage
Button("Pulsing") { }
    .hoverEffect(PulseHoverEffect())
```

### Using GeometryProxy

```swift
.hoverEffect { content, isActive, proxy in
    content
        .offset(
            x: isActive ? proxy.size.width * 0.02 : 0,
            y: isActive ? -proxy.size.height * 0.02 : 0
        )
        .scaleEffect(isActive ? 1.05 : 1.0)
}
```

---

## 5. Effect Grouping

### HoverEffectGroup with @Namespace

Group multiple views so they respond to hover as a single unit:

```swift
struct CardView: View {
    @Namespace var hoverGroup

    var body: some View {
        HStack {
            Image(systemName: "photo")
                .hoverEffect { content, isActive, _ in
                    content.scaleEffect(isActive ? 1.1 : 1.0)
                }
                .hoverEffectGroup(hoverGroup)

            VStack(alignment: .leading) {
                Text("Title")
                    .hoverEffect(.highlight)
                    .hoverEffectGroup(hoverGroup)

                Text("Subtitle")
                    .hoverEffect { content, isActive, _ in
                        content.opacity(isActive ? 1.0 : 0.7)
                    }
                    .hoverEffectGroup(hoverGroup)
            }
        }
    }
}
```

When the user looks at any member of the group, all members activate simultaneously.

### Implicit Grouping with .hoverEffectGroup()

Apply `.hoverEffectGroup()` to a parent container to implicitly group all hover-enabled children:

```swift
HStack {
    Image(systemName: "star.fill")
        .hoverEffect(.highlight)

    Text("Favorite")
        .hoverEffect(.highlight)
}
.hoverEffectGroup()  // Both children activate together
```

---

## 6. Type Erasure and Conditional Effects

### Type-Erased Effects

Wrap effects in `HoverEffect(...)` for type erasure:

```swift
// Empty effect (no hover feedback)
.hoverEffect(HoverEffect(.empty))

// Wrap a built-in effect
.hoverEffect(HoverEffect(.highlight))

// Wrap a custom effect
.hoverEffect(HoverEffect(PulseHoverEffect()))
```

### Conditional Effects with Accessibility

```swift
struct AccessibleButton: View {
    @Environment(\.accessibilityReduceMotion) var reduceMotion

    var body: some View {
        Button("Action") { }
            .hoverEffect(
                reduceMotion
                    ? HoverEffect(.highlight)
                    : HoverEffect(PulseHoverEffect())
            )
    }
}
```

### Conditional Application

```swift
Button("Dynamic") { }
    .hoverEffect(isEnabled ? .lift : .automatic)
```

---

## 7. HoverEffectComponent (RealityKit)

For 3D entities in RealityKit scenes. Provides hover feedback on entities in immersive spaces and volumes.

### Setup Requirements

An entity **must** have both `InputTargetComponent` and `CollisionComponent` to receive hover effects:

```swift
let entity = ModelEntity(mesh: .generateBox(size: 0.2))

// Required: input targeting
entity.components.set(InputTargetComponent())

// Required: collision shape for hit testing
entity.components.set(CollisionComponent(
    shapes: [.generateBox(size: [0.2, 0.2, 0.2])]
))

// Add the hover effect
entity.components.set(HoverEffectComponent())
```

### Styles

#### Default / Spotlight Style

```swift
// These are equivalent
entity.components.set(HoverEffectComponent())
entity.components.set(HoverEffectComponent(.default))
entity.components.set(HoverEffectComponent(.spotlight(SpotlightHoverEffectStyle())))
```

The default spotlight effect adds a subtle light that follows the user's gaze across the entity surface.

#### SpotlightHoverEffectStyle

```swift
let spotlightStyle = SpotlightHoverEffectStyle(
    color: .white,   // Color of the spotlight
    strength: 1.0    // Intensity multiplier
)
entity.components.set(HoverEffectComponent(.spotlight(spotlightStyle)))
```

#### HighlightHoverEffectStyle

Highlights the entity with a uniform color overlay:

```swift
let highlightStyle = HighlightHoverEffectStyle(
    color: .cyan,    // Highlight tint color
    strength: 0.5    // Blend strength
)
entity.components.set(HoverEffectComponent(.highlight(highlightStyle)))
```

#### ShaderHoverEffectStyle

Uses a ShaderGraph material with a HoverState node for fully custom GPU-driven effects:

```swift
let shaderStyle = ShaderHoverEffectStyle()
entity.components.set(HoverEffectComponent(.shader(shaderStyle)))
```

Requires a Reality Composer Pro ShaderGraph material assigned to the entity that reads from the HoverState node. See Section 8.

### GroupID (visionOS 26+)

Starting in visionOS 26, group multiple entities so they hover together:

```swift
let groupID = HoverEffectComponent.GroupID()

entityA.components.set(HoverEffectComponent(.default, groupID: groupID))
entityB.components.set(HoverEffectComponent(.default, groupID: groupID))

// Looking at either entity activates both
```

### ManipulationComponent Integration (visionOS 26+)

Starting in visionOS 26, entities with `ManipulationComponent` (direct/indirect manipulation) automatically receive system hover effects. You can still add `HoverEffectComponent` for custom behavior.

```swift
entity.components.set(ManipulationComponent())
// System automatically provides hover feedback
// Optionally override:
entity.components.set(HoverEffectComponent(.highlight(HighlightHoverEffectStyle(color: .yellow))))
```

### Complete Entity Setup Example

```swift
import RealityKit
import SwiftUI

struct ImmersiveView: View {
    var body: some View {
        RealityView { content in
            // Create a box entity
            let mesh = MeshResource.generateBox(size: 0.3, cornerRadius: 0.02)
            let material = SimpleMaterial(color: .blue, isMetallic: false)
            let entity = ModelEntity(mesh: mesh, materials: [material])

            // Position it
            entity.position = [0, 1.5, -1.0]

            // Required components for hover
            entity.components.set(InputTargetComponent())
            entity.components.set(CollisionComponent(
                shapes: [.generateBox(size: [0.3, 0.3, 0.3])]
            ))

            // Hover effect with spotlight
            let spotlight = SpotlightHoverEffectStyle(
                color: .white,
                strength: 1.5
            )
            entity.components.set(HoverEffectComponent(.spotlight(spotlight)))

            content.add(entity)
        }
    }
}
```

---

## 10. Metal Apps -- Compositor Services Tracking Areas (visionOS 26+)

Starting in visionOS 26, Metal-based apps using Compositor Services can implement hover effects through tracking areas textures.

### Tracking Areas Textures

Compositor Services provides a texture that maps screen regions to interactive objects. The system writes hover state into this texture, which the app reads in its Metal fragment shader.

### Layer Configuration

Configure the compositor layer to enable tracking areas:

```swift
let configuration = CompositorLayerConfiguration()
configuration.trackingAreasEnabled = true
```

### Registering Interactive Objects

Register interactive regions that should receive hover feedback:

```swift
// Register a tracking area for an interactive element
let trackingArea = TrackingArea(
    id: objectID,
    shape: .rectangle(width: 0.2, height: 0.1),
    transform: objectTransform
)
compositorLayer.addTrackingArea(trackingArea)
```

### Metal Fragment Shader

Read hover state from the tracking areas texture in a Metal fragment shader:

```metal
#include <metal_stdlib>
using namespace metal;

struct VertexOut {
    float4 position [[position]];
    float2 texCoord;
    uint   objectID;
};

fragment float4 hoverFragment(
    VertexOut in [[stage_in]],
    texture2d<float> baseTexture [[texture(0)]],
    texture2d<float> trackingAreasTexture [[texture(1)]],
    constant float &time [[buffer(0)]]
) {
    constexpr sampler s(address::clamp_to_edge, filter::linear);

    float4 baseColor = baseTexture.sample(s, in.texCoord);

    // Read hover intensity from tracking areas texture
    // The system writes hover state per-pixel for registered objects
    float4 hoverData = trackingAreasTexture.read(uint2(in.position.xy));
    float hoverIntensity = hoverData.r;  // 0.0 = not hovered, 1.0 = fully hovered

    // Apply highlight
    float3 highlightColor = float3(0.4, 0.7, 1.0);
    float3 finalColor = baseColor.rgb + highlightColor * hoverIntensity * 0.3;

    return float4(finalColor, baseColor.a);
}
```

### MSAA Considerations

When using MSAA (multisample anti-aliasing) with tracking areas:

- The tracking areas texture is **not** multisampled. It is a standard 2D texture.
- Resolve MSAA before reading tracking area data, or read from the resolved texture.
- Per-sample hover state is not available; hover intensity is per-pixel after resolve.

```metal
// If using MSAA, ensure you sample the resolved tracking texture
// Do NOT attempt to read tracking data from the MSAA render target directly
float4 hoverData = trackingAreasResolved.read(uint2(in.position.xy));
```

---
