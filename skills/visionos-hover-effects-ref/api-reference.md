# API Reference

## 8. ShaderGraph HoverState Node

In Reality Composer Pro, the **HoverState** node provides hover information to custom ShaderGraph materials.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `Intensity` | `Float` | `0.0` when not hovered, animates to `1.0` when hovered. Smoothly interpolated by the system. |
| `Time Since Hover Start` | `Float` | Seconds elapsed since the hover began. Resets when hover ends. Useful for animated effects. |

### Basic Highlight Pattern

ShaderGraph setup for a simple color-tint hover:

```
[HoverState] --Intensity--> [Multiply] --> [Add] --> [Surface Color]
                              ^                        ^
                         highlight color          base texture
```

Pseudocode equivalent:

```
float intensity = HoverState.Intensity;
float3 baseColor = texture.sample(uv).rgb;
float3 highlightColor = float3(0.3, 0.6, 1.0);  // blue tint
float3 finalColor = baseColor + highlightColor * intensity;
output.color = finalColor;
```

### Sweeping Glow Pattern

Animated glow that sweeps across the surface using `Time Since Hover Start`:

```
[HoverState] --Time Since Hover Start--> [Sine] --> [Remap 0..1] --> [Multiply] --> glow mask
[HoverState] --Intensity--> [Multiply with glow mask] --> final glow
[Geometry] --UV.x--> [Add with Time] --> [Sine] --> sweep direction
```

Pseudocode:

```
float t = HoverState.TimeSinceHoverStart;
float intensity = HoverState.Intensity;
float sweep = sin(uv.x * 6.28 + t * 3.0) * 0.5 + 0.5;  // moving wave
float glow = sweep * intensity * 0.4;
output.color = baseColor + glowColor * glow;
```

### Custom Vertex Attributes

You can also use the HoverState Intensity to drive vertex displacement for subtle geometry animation:

```
[HoverState] --Intensity--> [Multiply by displacement amount] --> [Add to vertex normal direction]
```

Keep vertex displacement subtle (1-3mm) to avoid visual artifacts.

---
