# Examples & Patterns

## 1. Widget Families for visionOS

visionOS 26 supports all standard iOS/macOS system widget families, plus one exclusive family.

### Supported WidgetFamily Values

| Family | Description | Platform |
|---|---|---|
| `.systemSmall` | Standard small widget | All platforms |
| `.systemMedium` | Standard medium widget | All platforms |
| `.systemLarge` | Standard large widget | All platforms |
| `.systemExtraLarge` | Extra large (horizontal) | iPadOS, macOS |
| `.systemExtraLargePortrait` | Extra large portrait (vertical) | **visionOS 26 exclusive** |

`systemExtraLargePortrait` is a vertically oriented version of the horizontal `systemExtraLarge`. Designed for poster-style and statement-piece widgets in spatial environments.

### Family Declaration

```swift
struct MyWidget: Widget {
    let kind: String = "MyWidget"

    var body: some WidgetConfiguration {
        AppIntentConfiguration(
            kind: kind,
            intent: MyWidgetIntent.self,
            provider: MyProvider()
        ) { entry in
            MyWidgetView(entry: entry)
                .containerBackground(.fill.tertiary, for: .widget)
        }
        .configurationDisplayName("My Widget")
        .description("Description of this widget.")
        .supportedFamilies([
            .systemSmall,
            .systemMedium,
            .systemLarge,
            .systemExtraLargePortrait
        ])
    }
}
```

### Physical Dimensions

Widget template sizes map to actual physical dimensions in the user's space. Each widget can be resized using a corner affordance from **75% to 125%** scaling while preserving layout. High-resolution assets are required due to close viewing distances.

### Automatic Availability

Widgets written for iOS and iPadOS using WidgetKit and SwiftUI are **automatically available** on visionOS 26. Widget views adopt new spatial visual treatments (depth, dimension) without code changes.

---

## 3. Proximity-Based Level of Detail

The `levelOfDetail` environment value enables proximity-aware content rendering. Widgets adapt information density based on how close the user is.

### LevelOfDetail Values

| Value | Description |
|---|---|
| `.default` | Full detail. User is at comfortable viewing distance. All content and interactive elements visible. |
| `.simplified` | Reduced detail. User is far away. Essential information only, larger type, glanceable content. |

### Reading Level of Detail

```swift
struct MyWidgetView: View {
    var entry: MyProvider.Entry
    @Environment(\.levelOfDetail) var levelOfDetail

    var body: some View {
        VStack {
            if levelOfDetail == .simplified {
                // Far away: show only essential info
                Text(entry.title)
                    .font(.largeTitle)
                    .fontWeight(.bold)
            } else {
                // Close up: show full detail
                Text(entry.title)
                    .font(.title)
                Text(entry.subtitle)
                    .font(.body)
                Text(entry.detail)
                    .font(.caption)
            }
        }
    }
}
```

### Design Guidelines

- **Shared elements:** Maintain shared elements across both thresholds for layout continuity
- **Layout adjustment:** Adjust layout thoughtfully rather than doing a full redesign
- **Type scaling:** Scale type size appropriately per distance
- **Interactive areas:** Position interactive targets to be easy to hit at all distances
- **Automatic animation:** Level of detail transitions animate automatically

### Example: Sports Score Widget

```swift
struct SportsWidgetView: View {
    var entry: SportsEntry
    @Environment(\.levelOfDetail) var levelOfDetail

    var body: some View {
        VStack(spacing: 8) {
            // Always visible: team names and scores
            HStack {
                Text(entry.homeTeam)
                Spacer()
                Text("\(entry.homeScore) - \(entry.awayScore)")
                    .font(levelOfDetail == .simplified ? .largeTitle : .title)
                    .contentTransition(.numericText())
                Spacer()
                Text(entry.awayTeam)
            }

            if levelOfDetail == .default {
                // Close up: show detailed game info
                Divider()
                Text(entry.gameStatus)
                    .font(.subheadline)
                Text(entry.lastPlay)
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
        }
    }
}
```

---

## 6. High-Frequency Timeline Updates and Animations

### Timeline Configuration

```swift
struct MyProvider: AppIntentTimelineProvider {
    typealias Entry = MyEntry
    typealias Intent = MyWidgetIntent

    func placeholder(in context: Context) -> MyEntry {
        MyEntry(date: Date(), value: 0)
    }

    func snapshot(for configuration: MyWidgetIntent, in context: Context) async -> MyEntry {
        MyEntry(date: Date(), value: 42)
    }

    func timeline(for configuration: MyWidgetIntent, in context: Context) async -> Timeline<MyEntry> {
        var entries: [MyEntry] = []
        let currentDate = Date()

        // Generate entries at intervals
        for offset in 0..<12 {
            let entryDate = Calendar.current.date(
                byAdding: .minute, value: offset * 5, to: currentDate
            )!
            let entry = MyEntry(date: entryDate, value: fetchValue(for: entryDate))
            entries.append(entry)
        }

        // Reload after the last entry
        let nextUpdate = Calendar.current.date(
            byAdding: .hour, value: 1, to: currentDate
        )!
        return Timeline(entries: entries, policy: .after(nextUpdate))
    }
}
```

### Timeline Reload Policies

| Policy | Description |
|---|---|
| `.atEnd` | Reload after the last entry date |
| `.after(Date)` | Reload after a specific date |
| `.never` | Never automatically reload |

### Forcing Timeline Reloads

```swift
// Reload a specific widget
WidgetCenter.shared.reloadTimelines(ofKind: "MyWidget")

// Reload all widgets
WidgetCenter.shared.reloadAllTimelines()
```

### Push-Based Widget Updates

```swift
// In your widget extension
struct MyWidgetPushHandler: WidgetPushHandler {
    func onPushReceived() async {
        // Fetch new data and update
        WidgetCenter.shared.reloadTimelines(ofKind: "MyWidget")
    }
}
```

APNs topic header: `[bundle-id].push-type.widgets`

### Content Transition Animations

WidgetKit automatically animates transitions between timeline entries. SwiftUI determines what changed and animates the differences.

```swift
struct AnimatedWidgetView: View {
    var entry: MyEntry

    var body: some View {
        VStack {
            // Numeric values animate with counting effect
            Text("\(entry.count)")
                .font(.title)
                .contentTransition(.numericText())

            // Text state changes interpolate smoothly
            Text(entry.isActive ? "Active" : "Inactive")
                .contentTransition(.interpolate)

            // Standard transitions
            if entry.showDetail {
                DetailView()
                    .transition(.push(from: .bottom))
            }
        }
        .animation(.smooth, value: entry.count)
    }
}
```

### ContentTransition Options

| Transition | Use Case |
|---|---|
| `.numericText()` | Animated counting effect for changing numbers |
| `.numericText(countsDown: true)` | Counting down variant |
| `.interpolate` | Smooth interpolation for text/content changes |
| `.identity` | No transition animation |
| `.opacity` | Fade transition |

### View Identity for Animations

```swift
Text(entry.value)
    .id(entry.identifier)  // Marks this as a new view when identifier changes
    .transition(.push(from: .leading))
```

---

## 7. Widget Interactivity

### Interactive Controls

Only `Button` and `Toggle` using `AppIntent` are supported for widget interactivity. Other controls are not available.

### Defining an App Intent

```swift
import AppIntents

struct ToggleTaskIntent: AppIntent {
    static var title: LocalizedStringResource = "Toggle Task"
    static var description = IntentDescription("Mark a task as complete or incomplete")

    @Parameter(title: "Task ID")
    var taskID: String

    init() {}

    init(taskID: String) {
        self.taskID = taskID
    }

    func perform() async throws -> some IntentResult {
        // Execute business logic
        let store = TaskStore.shared
        store.toggleTask(id: taskID)

        // Return result -- WidgetKit automatically solicits a new timeline
        return .result()
    }
}
```

### Button with AppIntent

```swift
struct TaskWidgetView: View {
    var entry: TaskEntry

    var body: some View {
        VStack {
            Text(entry.task.title)
                .font(.headline)

            Button(intent: ToggleTaskIntent(taskID: entry.task.id)) {
                Label(
                    entry.task.isCompleted ? "Completed" : "Mark Done",
                    systemImage: entry.task.isCompleted ? "checkmark.circle.fill" : "circle"
                )
            }
        }
        .containerBackground(.fill.tertiary, for: .widget)
    }
}
```

### Toggle with AppIntent

```swift
struct ToggleFavoriteIntent: AppIntent {
    static var title: LocalizedStringResource = "Toggle Favorite"

    @Parameter(title: "Item ID")
    var itemID: String

    init() {}
    init(itemID: String) { self.itemID = itemID }

    func perform() async throws -> some IntentResult {
        ItemStore.shared.toggleFavorite(id: itemID)
        return .result()
    }
}

// In widget view
Toggle(isOn: entry.isFavorite, intent: ToggleFavoriteIntent(itemID: entry.itemID)) {
    Label("Favorite", systemImage: "star.fill")
}
```

Toggle visually switches immediately on tap, without waiting for the AppIntent perform method to return.

### visionOS Interaction Methods

Users interact with spatial widgets via:
- **Look and pinch** (gaze + hand gesture)
- **Direct touch** (physically touching the widget)
- If no specific interactions exist, tapping the widget launches the parent app

---

## 8. Deep Linking from Widgets

### widgetURL (Whole Widget)

Makes the entire widget a single tap target that opens a URL.

```swift
struct SimpleWidgetView: View {
    var entry: MyEntry

    var body: some View {
        VStack {
            Text(entry.title)
            Text(entry.subtitle)
        }
        .widgetURL(URL(string: "myapp://detail/\(entry.itemID)")!)
    }
}
```

### Link (Subregions in Medium/Large)

`Link` works only in `.systemMedium`, `.systemLarge`, and `.systemExtraLargePortrait`. For `.systemSmall`, use `widgetURL`.

```swift
struct MultiLinkWidgetView: View {
    var entry: MultiItemEntry

    var body: some View {
        VStack {
            ForEach(entry.items) { item in
                Link(destination: URL(string: "myapp://item/\(item.id)")!) {
                    HStack {
                        Text(item.title)
                        Spacer()
                        Image(systemName: "chevron.right")
                    }
                }
            }
        }
    }
}
```

### Handling Deep Links in the App

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
                .onOpenURL { url in
                    // Parse the URL and navigate
                    if let itemID = parseItemID(from: url) {
                        NavigationState.shared.navigate(to: itemID)
                    }
                }
        }
    }
}
```

---

## 9. Widget Bundle Setup

### Single Widget

When your extension contains only one widget, annotate it directly with `@main`:

```swift
@main
struct MyWidget: Widget {
    let kind: String = "MyWidget"

    var body: some WidgetConfiguration {
        AppIntentConfiguration(
            kind: kind,
            intent: MyWidgetIntent.self,
            provider: MyProvider()
        ) { entry in
            MyWidgetView(entry: entry)
                .containerBackground(.fill.tertiary, for: .widget)
        }
        .configurationDisplayName("My Widget")
        .description("Widget description.")
        .supportedFamilies([.systemSmall, .systemMedium, .systemExtraLargePortrait])
        .supportedMountingStyles([.elevated, .recessed])
        .widgetTexture(.glass)
    }
}
```

### Multiple Widgets with WidgetBundle

```swift
@main
struct MyWidgetBundle: WidgetBundle {
    var body: some Widget {
        ClockWidget()
        WeatherWidget()
        SportsWidget()
        PhotoWidget()
    }
}
```

`WidgetBundleBuilder` supports up to 5 widgets. For more, nest bundles:

```swift
@main
struct MyWidgetBundle: WidgetBundle {
    var body: some Widget {
        PrimaryWidgets()
        SecondaryWidgets()
    }
}

struct PrimaryWidgets: WidgetBundle {
    var body: some Widget {
        ClockWidget()
        WeatherWidget()
        SportsWidget()
    }
}

struct SecondaryWidgets: WidgetBundle {
    var body: some Widget {
        PhotoWidget()
        MusicWidget()
        NewsWidget()
    }
}
```

---

## 10. Complete visionOS Widget Example

```swift
import WidgetKit
import SwiftUI
import AppIntents

// MARK: - Timeline Entry

struct CaffeineEntry: TimelineEntry {
    let date: Date
    let configuration: CaffeineWidgetIntent
    let cupCount: Int
    let dailyGoal: Int
    let beverageName: String
    let beverageImage: String
}

// MARK: - App Intent for Configuration

struct CaffeineWidgetIntent: WidgetConfigurationIntent {
    static var title: LocalizedStringResource = "Caffeine Tracker"
    static var description = IntentDescription("Track your caffeine intake")

    @Parameter(title: "Daily Goal", default: 4)
    var dailyGoal: Int
}

// MARK: - Interactive Intent

struct AddCupIntent: AppIntent {
    static var title: LocalizedStringResource = "Add Cup"
    static var description = IntentDescription("Add a cup of coffee")

    func perform() async throws -> some IntentResult {
        CaffeineStore.shared.incrementCount()
        return .result()
    }
}

// MARK: - Timeline Provider

struct CaffeineProvider: AppIntentTimelineProvider {
    typealias Entry = CaffeineEntry
    typealias Intent = CaffeineWidgetIntent

    func placeholder(in context: Context) -> CaffeineEntry {
        CaffeineEntry(
            date: Date(),
            configuration: CaffeineWidgetIntent(),
            cupCount: 2,
            dailyGoal: 4,
            beverageName: "Espresso",
            beverageImage: "espresso"
        )
    }

    func snapshot(for configuration: CaffeineWidgetIntent, in context: Context) async -> CaffeineEntry {
        CaffeineEntry(
            date: Date(),
            configuration: configuration,
            cupCount: CaffeineStore.shared.todayCount,
            dailyGoal: configuration.dailyGoal,
            beverageName: "Espresso",
            beverageImage: "espresso"
        )
    }

    func timeline(for configuration: CaffeineWidgetIntent, in context: Context) async -> Timeline<CaffeineEntry> {
        let entry = CaffeineEntry(
            date: Date(),
            configuration: configuration,
            cupCount: CaffeineStore.shared.todayCount,
            dailyGoal: configuration.dailyGoal,
            beverageName: CaffeineStore.shared.lastBeverage,
            beverageImage: CaffeineStore.shared.lastBeverageImage
        )

        let nextUpdate = Calendar.current.date(byAdding: .minute, value: 15, to: Date())!
        return Timeline(entries: [entry], policy: .after(nextUpdate))
    }
}

// MARK: - Widget View

struct CaffeineWidgetView: View {
    var entry: CaffeineEntry
    @Environment(\.levelOfDetail) var levelOfDetail
    @Environment(\.widgetFamily) var widgetFamily
    @Environment(\.widgetRenderingMode) var renderingMode

    var body: some View {
        VStack(spacing: 12) {
            // Title -- always visible
            HStack {
                Image(systemName: "cup.and.saucer.fill")
                Text("Caffeine")
                    .font(levelOfDetail == .simplified ? .title : .headline)
            }

            // Cup count -- always visible, animates
            Text("\(entry.cupCount)")
                .font(levelOfDetail == .simplified ? .system(size: 72) : .system(size: 48))
                .fontWeight(.bold)
                .contentTransition(.numericText())

            if levelOfDetail == .default {
                // Close up: show detailed info
                Text("of \(entry.dailyGoal) cups")
                    .font(.subheadline)
                    .foregroundStyle(.secondary)

                ProgressView(value: Double(entry.cupCount), total: Double(entry.dailyGoal))

                if widgetFamily != .systemSmall {
                    Text("Last: \(entry.beverageName)")
                        .font(.caption)

                    Button(intent: AddCupIntent()) {
                        Label("Add Cup", systemImage: "plus.circle.fill")
                    }
                    .buttonStyle(.borderedProminent)
                }
            }
        }
        .widgetURL(URL(string: "caffeinetracker://today")!)
    }
}

// MARK: - Widget Configuration

struct CaffeineTrackerWidget: Widget {
    let kind: String = "CaffeineTracker"

    var body: some WidgetConfiguration {
        AppIntentConfiguration(
            kind: kind,
            intent: CaffeineWidgetIntent.self,
            provider: CaffeineProvider()
        ) { entry in
            CaffeineWidgetView(entry: entry)
                .containerBackground(.white.gradient, for: .widget)
        }
        .configurationDisplayName("Caffeine Tracker")
        .description("Track your daily caffeine intake.")
        .supportedFamilies([
            .systemSmall,
            .systemMedium,
            .systemExtraLargePortrait
        ])
        .supportedMountingStyles([.elevated, .recessed])
        .widgetTexture(.paper)
    }
}

// MARK: - Widget Bundle

@main
struct CaffeineWidgetBundle: WidgetBundle {
    var body: some Widget {
        CaffeineTrackerWidget()
    }
}
```

---

## 10. visionOS 26 Widget Enhancements -- WWDC25-317

Source: [What's new in visionOS 26](https://developer.apple.com/videos/play/wwdc2025/317/)

### 10.1 Level of Detail (Proximity-Based)

Show alternate views based on user proximity. The widget displays the right amount of information at different distances.

```swift
struct MyWidgetEntryView: View {
    @Environment(\.levelOfDetail) var levelOfDetail
    var entry: Provider.Entry

    var body: some View {
        switch levelOfDetail {
        case .simplified:
            // Simplified view for far distance
            SimplifiedView(entry: entry)
        default:
            // Full detail view for close distance
            DetailedView(entry: entry)
        }
    }
}
```

### 10.2 Widget Texture

Adjust widget appearance from glass to paper.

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
        // Glass texture (default) -- transparent, spatial feel
        .widgetTexture(.glass)

        // Paper texture -- opaque, printed feel, adapts to ambient light
        // .widgetTexture(.paper)
    }
}
```

### 10.3 Environment Occlusion

Widgets pinned to walls/tables automatically receive `EnvironmentBlendingComponent` behavior -- real-world objects occlude the widget naturally. No additional code required.

---
