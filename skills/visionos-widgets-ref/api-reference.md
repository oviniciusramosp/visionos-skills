# API Reference

## 4. Widget Textures

The `widgetTexture` modifier controls the material appearance of the widget surface.

### WidgetTexture Values

| Texture | Description |
|---|---|
| `.glass` | Default. Transparent, reflective material. Lighter, layered look emphasizing clarity and contrast. Foreground elements shown in full color, unaffected by ambient lighting. |
| `.paper` | Opaque, matte surface. Print-like quality that blends with ambient light. Solid, tangible feel. Best for artwork and decorative content. |

### Configuration

```swift
struct PosterWidget: Widget {
    var body: some WidgetConfiguration {
        AppIntentConfiguration(
            kind: "PosterWidget",
            intent: PosterIntent.self,
            provider: PosterProvider()
        ) { entry in
            PosterWidgetView(entry: entry)
                .containerBackground(.black, for: .widget)
        }
        .supportedFamilies([.systemExtraLargePortrait])
        .supportedMountingStyles([.elevated])
        .widgetTexture(.paper)
    }
}
```

### Glass Texture Layers (System-Managed)

The glass texture is rendered with multiple layers for depth:

1. **System-provided frame** -- outer border
2. **Background/backplate** -- fully customizable by the developer
3. **UI Duplicate Layer** -- darker, shadow-like version of UI for depth effect
4. **UI Layer** -- bright, crisp text, glyphs, graphs in full color
5. **Coating Layer** -- soft reflective finish on top

### Paper Texture Layers

1. **System-provided frame** -- outer border
2. **Content layer** -- designer-controlled
3. **Subtle reflective coating** -- responds to ambient lighting

### When to Use Each

- **Glass:** Information-rich widgets, high legibility requirements, news widgets with editorial images in background and headlines in foreground
- **Paper:** Artwork, decorative content, immersive visuals, music poster widgets, photo widgets

---

## 11. Pre-visionOS 26: Widgets on visionOS

Before visionOS 26, widgets were **not spatial**. They existed in the standard 2D window chrome context:

- iOS/iPadOS widgets appeared in compatible app windows
- Lock Screen widget families (`accessoryCircular`, `accessoryRectangular`, `accessoryInline`) adapted to visionOS window chrome
- Widgets could not be placed independently in the spatial environment
- No surface snapping, mounting styles, or proximity awareness

visionOS 26 is the first version to introduce spatial widgets that persist in the user's physical environment.

### Adapting Existing Widgets

Existing iOS/iPadOS widgets automatically work on visionOS 26:
- Widget views adopt new visual treatments (depth, dimension) without code changes
- To take full advantage of spatial features, add visionOS-specific configuration:
  - `supportedMountingStyles`
  - `widgetTexture`
  - `levelOfDetail` environment value usage
  - `systemExtraLargePortrait` family support

---

## 13. Key Widget Configuration Modifiers

| Modifier | Type | Description |
|---|---|---|
| `.supportedFamilies([...])` | `[WidgetFamily]` | Declares supported widget sizes |
| `.supportedMountingStyles([...])` | `[WidgetMountingStyle]` | `.elevated` and/or `.recessed` |
| `.widgetTexture(...)` | `WidgetTexture` | `.glass` (default) or `.paper` |
| `.configurationDisplayName(...)` | `LocalizedStringResource` | Display name in widget gallery |
| `.description(...)` | `LocalizedStringResource` | Description in widget gallery |
| `.containerBackground(..., for:)` | `ShapeStyle, ContainerBackgroundPlacement` | Widget background style |
| `.widgetAccentedRenderingMode(...)` | `WidgetAccentedRenderingMode` | Image tinting behavior in accented mode |
| `.contentTransition(...)` | `ContentTransition` | Animation between timeline entries |

---

## 14. Quick Reference Checklist

To make a widget spatial on visionOS 26:

1. Add `import WidgetKit` and `import SwiftUI`
2. Define a `TimelineEntry` struct with required `date: Date` property
3. Create an `AppIntentTimelineProvider` with `placeholder`, `snapshot`, and `timeline` methods
4. Build the widget view using SwiftUI
5. Configure the widget with `AppIntentConfiguration`
6. Add `.supportedFamilies()` including `.systemExtraLargePortrait` for visionOS
7. Add `.supportedMountingStyles([.elevated, .recessed])` for surface placement
8. Add `.widgetTexture(.glass)` or `.widgetTexture(.paper)` for material appearance
9. Use `@Environment(\.levelOfDetail)` for proximity-aware layouts
10. Use `Button(intent:)` and `Toggle(isOn:intent:)` for interactivity
11. Use `.widgetURL()` or `Link` for deep linking
12. Use `.contentTransition(.numericText())` for animated number updates
13. Wrap in `@main struct WidgetBundle` if providing multiple widgets
