---
name: visionos-widgets-ref
description: API reference for spatial widgets on visionOS 26 using WidgetKit. Covers widget families, mounting styles (elevated/recessed), widget textures (glass/paper), proximity-based level of detail, widget interactivity with App Intents, deep linking, timeline updates, animations, and depth/dimension visual treatments. Use when building or adapting widgets for Apple Vision Pro.
user-invocable: true
---

# Spatial Widgets API Reference -- visionOS 26

> **Framework:** WidgetKit, SwiftUI
> **Platforms:** visionOS 26+
> **WWDC25 Sessions:** "What's new in widgets" (278), "Design widgets for visionOS" (255), "What's new in visionOS 26" (317)
> **Documentation:** [Updating your widgets for visionOS](https://developer.apple.com/documentation/WidgetKit/Updating-your-widgets-for-visionOS)

---

## 2. Wall and Table Snapping / Mounting Styles

Spatial widgets snap to physical surfaces -- walls (vertical) and tables (horizontal). Users can pin widgets to a surface, and they persist across sessions and device restarts.

### MountingStyle Options

| Style | Surface | Description |
|---|---|---|
| `.elevated` | Horizontal + Vertical | Default. Widget sits on top of the surface like a picture frame. Casts a grounded shadow. |
| `.recessed` | Vertical only | Widget is inset into the wall creating a cutout/window-like illusion. Content is set back for depth effect. |

### Configuration

```swift
struct MyWidget: Widget {
    var body: some WidgetConfiguration {
        AppIntentConfiguration(
            kind: "MyWidget",
            intent: MyWidgetIntent.self,
            provider: MyProvider()
        ) { entry in
            MyWidgetView(entry: entry)
                .containerBackground(.white.gradient, for: .widget)
        }
        .supportedFamilies([.systemSmall, .systemMedium, .systemExtraLargePortrait])
        .supportedMountingStyles([.elevated, .recessed])
    }
}
```

### Mounting Style Behaviors

**Elevated (default):**
- Works on both horizontal and vertical surfaces
- Widget sits directly on top of the surface
- On horizontal surfaces (desk, table), widget tilts gently toward the user
- Casts a grounded shadow in the spatial environment
- Best for: reminders, media, glanceable data

**Recessed:**
- Only available on vertical surfaces (walls)
- Creates a window-like visual effect with depth
- Content appears set back into the surface
- Fixed frame width (not user-customizable)
- Best for: weather, editorial content, immersive experiences

**Horizontal surface override:** On horizontal surfaces, the system always uses the elevated style regardless of developer configuration.

### Limiting to a Single Style

```swift
// Elevated only (default behavior)
.supportedMountingStyles([.elevated])

// Recessed only (removes horizontal surface support)
.supportedMountingStyles([.recessed])
```

When both styles are supported, users choose their preferred style during widget configuration.

### Persistence

Widgets persist at their placed location:
- Remain anchored across sessions and device restarts
- Only snap to physical surfaces, not virtual environments
- Displayed behind all virtual content to reinforce connection to physical space
- On walls, multiple widgets snap into a familiar grid layout

---

## 5. Depth, Dimension, and Visual Treatments

### Automatic Depth Treatments

Widgets on visionOS automatically receive spatial visual treatments:

- **Depth layering** through the glass texture multi-layer system
- **Grounded shadows** cast by elevated widgets on surfaces
- **Surface-aware rendering** that responds to physical environment
- **Ambient light response** (paper texture adapts throughout the day)

### Container Background

```swift
// Solid color background
.containerBackground(.blue, for: .widget)

// Gradient background
.containerBackground(.white.gradient, for: .widget)

// Material background
.containerBackground(.fill.tertiary, for: .widget)
```

### Color Personalization

visionOS provides **14 system color palettes** (7 light + 7 dark). Widgets start untinted showing full design colors. Users can personalize through the configuration UI.

- **Frame always receives tinting** (cannot be excluded)
- Developers can opt out of **background tinting** to preserve photos/illustrations
- Content tinting applies accent color to widget content

### Accented Rendering Mode for Images

```swift
Image(entry.coverImage)
    .widgetAccentedRenderingMode(.desaturated)
```

| Mode | Effect |
|---|---|
| `nil` | Applies primary content color (white) |
| `.accented` | Tints to accent color |
| `.desaturated` | Desaturates colors |
| `.accentedDesaturated` | Desaturates + applies accent color |
| `.fullColor` | Completely unmodified image |

### Detecting Rendering Mode

```swift
@Environment(\.widgetRenderingMode) var renderingMode

var body: some View {
    switch renderingMode {
    case .fullColor:
        // Full color presentation
        FullColorView(entry: entry)
    case .accented:
        // Accented/tinted presentation
        AccentedView(entry: entry)
    default:
        FullColorView(entry: entry)
    }
}
```

### Frame Width

visionOS provides **5 frame width options** from thin to thick. These are independent of template size. When using recessed mounting style, frame width is fixed and not user-customizable.

### Widget Resizing

Users can resize widgets from **75% to 125%** using a corner affordance. The layout is preserved during scaling. This requires high-resolution assets.

---

## 12. Key Environment Values

| Environment Value | Type | Description |
|---|---|---|
| `\.levelOfDetail` | `LevelOfDetail` | `.default` or `.simplified` based on user distance |
| `\.widgetFamily` | `WidgetFamily` | Current widget family size |
| `\.widgetRenderingMode` | `WidgetRenderingMode` | `fullColor` or `accented` |
| `\.widgetContentMargins` | `EdgeInsets` | Safe content margins |

---


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
