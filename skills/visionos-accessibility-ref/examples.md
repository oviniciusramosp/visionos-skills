# Examples & Patterns

## 2. RealityKit AccessibilityComponent

### 2.1 Full API

```swift
struct AccessibilityComponent: Component {
    init()
    var isAccessibilityElement: Bool
    var label: LocalizedStringResource?
    var value: LocalizedStringResource?
    var traits: UIAccessibilityTraits
    var systemActions: AccessibilityComponent.SupportedActions
    var customActions: [LocalizedStringResource]
    var customContent: [AccessibilityComponent.CustomContent]
    var customRotors: [AccessibilityComponent.RotorType]
}
```

### 2.2 SupportedActions (OptionSet)

```swift
struct SupportedActions: OptionSet {
    static let activate: SupportedActions
    static let increment: SupportedActions    // For slider-like 3D controls
    static let decrement: SupportedActions    // For slider-like 3D controls
}
```

### 2.3 CustomContent

```swift
struct CustomContent: Equatable {
    init(label: LocalizedStringResource, value: LocalizedStringResource,
         importance: AXCustomContent.Importance)  // .default or .high
}
```

### 2.4 RotorType

```swift
enum RotorType: Equatable {
    case custom(LocalizedStringResource)
    case system(UIAccessibilityCustomRotor.SystemRotorType)
    // System types: .boldText, .heading, .image, .landmark, .link,
    //               .list, .misspelledWord, .table, .textField, .visitedLink
}
```

### 2.5 Basic Usage

```swift
var comp = AccessibilityComponent()
comp.isAccessibilityElement = true
comp.traits = [.button, .playsSound]
comp.label = "Cloud"
comp.value = "Grumpy"
comp.systemActions = [.activate]
cloud.components[AccessibilityComponent.self] = comp
```

### 2.6 Dynamic Value Updates

```swift
var isHappy: Bool {
    didSet {
        cloudEntities[id].components[AccessibilityComponent.self]?.value =
            isHappy ? "Happy" : "Grumpy"
    }
}
```

### 2.7 Deprecated Entity API

```swift
// DEPRECATED (do NOT use):
entity.isAccessibilityElement = true
entity.accessibilityLabel = "a bowling ball"

// MODERN (visionOS 1.0+):
var comp = AccessibilityComponent()
comp.isAccessibilityElement = true
comp.label = "a bowling ball"
entity.components[AccessibilityComponent.self] = comp
```

### 2.8 Reality Composer Pro (No-Code)

Select entity in RCP > check **Accessibility Enabled** > set **Label** and optional **Detailed Description**. This generates `AccessibilityComponent` automatically.

---

## 3. AccessibilityEvents

### 3.1 All Event Types

| Event | Description |
|-------|-------------|
| `AccessibilityEvents.Activate` | User activated the element |
| `AccessibilityEvents.CustomAction` | User invoked a custom action |
| `AccessibilityEvents.Increment` | User incremented value |
| `AccessibilityEvents.Decrement` | User decremented value |
| `AccessibilityEvents.RotorNavigation` | User navigated via rotor |

### 3.2 Event Signatures

```swift
struct Activate: Event, Sendable { var entity: Entity }
struct CustomAction: Event, Sendable { var entity: Entity; var key: LocalizedStringResource }
struct Increment: Event, Sendable { var entity: Entity }
struct Decrement: Event, Sendable { var entity: Entity }
struct RotorNavigation: Event, Sendable {
    var rotorType: AccessibilityComponent.RotorType
    var hostEntity: Entity
    var currentItem: Any?
    var searchDirection: UIAccessibilityCustomRotor.Direction
    var resultHandler: (Any) -> Void
}
```

### 3.3 Subscribing

```swift
// Activation
content.subscribe(to: AccessibilityEvents.Activate.self) { event in
    handleAction(for: event.entity)
}

// Increment/Decrement for slider-like 3D entities
content.subscribe(to: AccessibilityEvents.Increment.self) { event in
    adjustValue(for: event.entity, direction: .up)
}
content.subscribe(to: AccessibilityEvents.Decrement.self) { event in
    adjustValue(for: event.entity, direction: .down)
}

// Custom action
content.subscribe(to: AccessibilityEvents.CustomAction.self) { event in
    handleCustomAction(event.key, for: event.entity)
}
```

---

## 4. SwiftUI Accessibility Modifiers

### 4.1 Labels and Descriptions

```swift
// Basic label
Image(systemName: "star.fill")
    .accessibilityLabel("Favorite")

// View-builder variant (visionOS 2+)
TripView(trip: trip)
    .accessibilityLabel { label in
        if let rating = trip.rating { Text(rating) }
        label
    }

// Hint
Button("Delete") { deleteItem() }
    .accessibilityHint("Removes this item permanently")

// Value
Slider(value: $volume, in: 0...100)
    .accessibilityValue("\(Int(volume)) percent")

// Conditional (visionOS 2+)
Button(action: favorite) { Image(systemName: "sparkles") }
    .accessibilityLabel("Super Favorite", isEnabled: isSuperFavorite)

// Heading level
Text("Section Title")
    .accessibilityHeading(.h1)  // .h1 through .h6, .unspecified
```

### 4.2 Grouping

```swift
HStack { indicator; content; favoriteBtn; replyBtn }
    .accessibilityElement(children: .combine)
// Options: .combine (merge), .contain (group), .ignore (hide children)
```

### 4.3 Actions

```swift
CardView(card: card)
    .accessibilityAction(named: "Favorite") { toggleFavorite() }
    .accessibilityAction(.magicTap) { quickAction() }
    .accessibilityAction(.escape) { dismiss() }

// With App Intents (visionOS 2+)
BeachView(beach)
    .accessibilityAction(named: "Favorite",
        intent: ToggleRatingIntent(beach: beach, rating: .fullStar))

// View builder
TripView(trip: trip)
    .accessibilityActions { MessageAttachments(attachments: trip.attachments) }
```

### 4.4 Custom Content

```swift
ProductView(product: product)
    .accessibilityCustomContent("Price", "$\(product.price)")
    .accessibilityCustomContent("Category", product.category, importance: .high)
```

### 4.5 Rotors

```swift
ScrollView {
    ForEach(messages) { message in MessageView(message: message) }
}
.accessibilityRotor("Unread Messages") {
    ForEach(messages.filter(\.isUnread)) { message in
        AccessibilityRotorEntry(message.title, id: message.id)
    }
}
```

### 4.6 Traits

```swift
Button(action: { filter.toggle() }) { Text("Filter") }
    .accessibilityAddTraits(.isToggle)
```

Common: `.isButton`, `.isHeader`, `.isImage`, `.isLink`, `.isModal`, `.isToggle`, `.playsSound`, `.isStaticText`, `.isSearchField`, `.isSummaryElement`

### 4.7 Focus Management

```swift
@AccessibilityFocusState var isFocused: Bool

MyView().accessibilityFocused($isFocused)

// With enum
enum FocusTarget: Hashable { case title, body, button }
@AccessibilityFocusState var focusTarget: FocusTarget?
TitleView().accessibilityFocused($focusTarget, equals: .title)
```

### 4.8 Input Labels (Voice Control)

```swift
Button("Play") { play() }
    .accessibilityInputLabels(["Play", "Start", "Begin", "Resume"])
// Voice Control users can say any of these
```

### 4.9 Linked Groups

```swift
HeaderView().accessibilityLinkedGroup(id: "section1", in: namespace)
ContentView().accessibilityLinkedGroup(id: "section1", in: namespace)
```

### 4.10 Touch and Interaction

```swift
// Direct touch (piano keys, etc.)
PianoKeyView().accessibilityDirectTouch(options: .silentOnTouch)

// Custom accessibility shape
Image("circle-button").contentShape(.accessibility, Circle())

// Activation point
CustomControl().accessibilityActivationPoint(.center)

// Declare interactive (for Switch/Voice Control)
DecorationView().accessibilityRespondsToUserInteraction(true)
```

### 4.11 Drag and Drop

```swift
SoundBoardView()
    .onDrop(of: [.audio], delegate: delegate)
    .accessibilityDropPoint(.leading, description: "Set Sound 1")
    .accessibilityDropPoint(.center, description: "Set Sound 2")
    .accessibilityDropPoint(.trailing, description: "Set Sound 3")
```

### 4.12 Sort Priority

```swift
VStack {
    HeaderView().accessibilitySortPriority(2)    // Read first
    ContentView().accessibilitySortPriority(1)
    FooterView().accessibilitySortPriority(0)    // Read last
}
```

### 4.13 Zoom

```swift
Image(imageName).scaleEffect(zoomValue)
    .accessibilityZoomAction { action in
        switch action.direction {
        case .zoomIn: zoomValue += 1.0
        case .zoomOut: zoomValue -= 1.0
        }
    }
```

### 4.14 Text Content Type

```swift
Text(content).accessibilityTextContentType(.sourceCode)
// Options: .plain, .console, .fileSystem, .messaging, .narrative,
//          .sourceCode, .spreadsheet, .wordProcessing
```

### 4.15 Large Content Viewer

```swift
Button(action: toggle) { Image(systemName: "star") }
    .accessibilityShowsLargeContentViewer {
        Label("Favorite", systemImage: "star")
    }
```

### 4.16 Charts

```swift
Chart(data) { /* ... */ }
    .accessibilityChartDescriptor(MyChartDescriptor())
// Conform to AXChartDescriptorRepresentable
```

### 4.17 Color Inversion

```swift
Image("photo").accessibilityIgnoresInvertColors(true)
```

### 4.18 Speech Modifiers

```swift
Text("$100.00").speechAlwaysIncludesPunctuation(true)
Text("API").speechSpellsOutCharacters(true)
Text("whisper").speechAdjustedPitch(-0.5)
Text("Update available").speechAnnouncementsQueued(true)
```

---
