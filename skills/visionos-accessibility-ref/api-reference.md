# API Reference

## 1. RealityKit AccessibilityComponent

### 1.1 Component Definition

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

### 1.2 SupportedActions (OptionSet)

```swift
struct SupportedActions: OptionSet {
    static let activate: SupportedActions
    static let increment: SupportedActions    // For slider-like 3D controls
    static let decrement: SupportedActions    // For slider-like 3D controls
}
```

### 1.3 CustomContent

```swift
struct CustomContent: Equatable {
    init(label: LocalizedStringResource, value: LocalizedStringResource,
         importance: AXCustomContent.Importance)  // .default or .high
}
```

### 1.4 RotorType

```swift
enum RotorType: Equatable {
    case custom(LocalizedStringResource)
    case system(UIAccessibilityCustomRotor.SystemRotorType)
    // System types: .boldText, .heading, .image, .landmark, .link,
    //               .list, .misspelledWord, .table, .textField, .visitedLink
}
```

### 1.5 Deprecated Entity API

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

---

## 2. AccessibilityEvents

### 2.1 Event Types

| Event | Description |
|-------|-------------|
| `AccessibilityEvents.Activate` | User activated the element |
| `AccessibilityEvents.CustomAction` | User invoked a custom action |
| `AccessibilityEvents.Increment` | User incremented value |
| `AccessibilityEvents.Decrement` | User decremented value |
| `AccessibilityEvents.RotorNavigation` | User navigated via rotor |

### 2.2 Event Signatures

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

---

## 3. SwiftUI Accessibility Modifiers

### 3.1 Labels and Descriptions

| Modifier | Signature |
|----------|-----------|
| `.accessibilityLabel(_:)` | `func accessibilityLabel(_ label: Text) -> some View` |
| `.accessibilityLabel(_:isEnabled:)` | visionOS 2+. Conditional label. |
| `.accessibilityLabel(content:)` | visionOS 2+. View-builder variant. |
| `.accessibilityHint(_:)` | `func accessibilityHint(_ hint: Text) -> some View` |
| `.accessibilityValue(_:)` | `func accessibilityValue(_ value: Text) -> some View` |
| `.accessibilityHeading(_:)` | `.h1` through `.h6`, `.unspecified` |

### 3.2 Grouping

| Modifier | Signature |
|----------|-----------|
| `.accessibilityElement(children:)` | Options: `.combine` (merge), `.contain` (group), `.ignore` (hide children) |

### 3.3 Actions

| Modifier | Signature |
|----------|-----------|
| `.accessibilityAction(named:_:)` | Named custom action |
| `.accessibilityAction(_:_:)` | System action (`.magicTap`, `.escape`) |
| `.accessibilityAction(named:intent:)` | visionOS 2+. With App Intents. |
| `.accessibilityActions(content:)` | View-builder for multiple actions |

### 3.4 Custom Content

| Modifier | Signature |
|----------|-----------|
| `.accessibilityCustomContent(_:_:)` | Label and value strings |
| `.accessibilityCustomContent(_:_:importance:)` | With importance (`.default`, `.high`) |

### 3.5 Rotors

| Modifier | Signature |
|----------|-----------|
| `.accessibilityRotor(_:entries:)` | Custom rotor with `AccessibilityRotorEntry` items |

### 3.6 Traits

| Modifier | Signature |
|----------|-----------|
| `.accessibilityAddTraits(_:)` | Add traits to element |
| `.accessibilityRemoveTraits(_:)` | Remove traits from element |

Common traits: `.isButton`, `.isHeader`, `.isImage`, `.isLink`, `.isModal`, `.isToggle`, `.playsSound`, `.isStaticText`, `.isSearchField`, `.isSummaryElement`

### 3.7 Focus Management

| Modifier / Property Wrapper | Signature |
|------------------------------|-----------|
| `@AccessibilityFocusState` | Bool or optional enum binding |
| `.accessibilityFocused(_:)` | Bind Bool focus state |
| `.accessibilityFocused(_:equals:)` | Bind enum focus state |

### 3.8 Input Labels (Voice Control)

| Modifier | Signature |
|----------|-----------|
| `.accessibilityInputLabels(_:)` | Array of alternative voice command labels |

### 3.9 Linked Groups

| Modifier | Signature |
|----------|-----------|
| `.accessibilityLinkedGroup(id:in:)` | Link elements across views using namespace |

### 3.10 Touch and Interaction

| Modifier | Signature |
|----------|-----------|
| `.accessibilityDirectTouch(options:)` | Direct touch passthrough (e.g., piano keys). Options: `.silentOnTouch` |
| `.contentShape(.accessibility, _:)` | Custom accessibility hit shape |
| `.accessibilityActivationPoint(_:)` | Override activation point |
| `.accessibilityRespondsToUserInteraction(_:)` | Declare element interactive for Switch/Voice Control |

### 3.11 Drag and Drop

| Modifier | Signature |
|----------|-----------|
| `.accessibilityDropPoint(_:description:)` | Named drop target region |

### 3.12 Sort Priority

| Modifier | Signature |
|----------|-----------|
| `.accessibilitySortPriority(_:)` | Higher values read first |

### 3.13 Zoom

| Modifier | Signature |
|----------|-----------|
| `.accessibilityZoomAction(_:)` | Handle `.zoomIn` / `.zoomOut` directions |

### 3.14 Text Content Type

| Modifier | Signature |
|----------|-----------|
| `.accessibilityTextContentType(_:)` | Options: `.plain`, `.console`, `.fileSystem`, `.messaging`, `.narrative`, `.sourceCode`, `.spreadsheet`, `.wordProcessing` |

### 3.15 Large Content Viewer

| Modifier | Signature |
|----------|-----------|
| `.accessibilityShowsLargeContentViewer(content:)` | Show enlarged version on long press |

### 3.16 Charts

| Modifier | Signature |
|----------|-----------|
| `.accessibilityChartDescriptor(_:)` | Conform to `AXChartDescriptorRepresentable` |

### 3.17 Color Inversion

| Modifier | Signature |
|----------|-----------|
| `.accessibilityIgnoresInvertColors(_:)` | Prevent color inversion (photos, etc.) |

### 3.18 Speech Modifiers

| Modifier | Signature |
|----------|-----------|
| `.speechAlwaysIncludesPunctuation(_:)` | Force punctuation reading |
| `.speechSpellsOutCharacters(_:)` | Spell out character by character |
| `.speechAdjustedPitch(_:)` | Adjust VoiceOver pitch (-1.0 to 1.0) |
| `.speechAnnouncementsQueued(_:)` | Queue instead of interrupt |

---

## 4. Announcement Priority

```swift
var announcement: AttributedString {
    var str = AttributedString("Camera Loading")
    str.accessibilitySpeechAnnouncementPriority = .low
    return str
}
```

| Priority | Behavior |
|----------|----------|
| `.high` | Cannot be interrupted; can interrupt others |
| `.default` | Can interrupt but is interruptible |
| `.low` | Queued; spoken after other utterances |

Post announcements:

```swift
AccessibilityNotification.Announcement("8 clouds in front of you").post()
```

---

## 5. VoiceOver Gesture Controls

| Gesture | Action |
|---------|--------|
| Right index finger pinch | Move focus to next item |
| Right middle finger pinch | Move focus to previous item |
| Right ring finger or left index finger pinch | Activate item |
| Left index finger triple-pinch and hold | Enter Direct Gesture mode |

---

## 6. Environment Values for Accessibility

```swift
@Environment(\.accessibilityReduceMotion) var reduceMotion
@Environment(\.accessibilityReduceTransparency) var reduceTransparency
@Environment(\.accessibilityDimFlashingLights) var dimFlashingLights
@Environment(\.accessibilityPrefersHeadAnchorAlternative) var prefersHeadAnchor
@Environment(\.accessibilityLargeContentViewerEnabled) var largeContentViewer
@Environment(\.legibilityWeight) var legibilityWeight         // .bold when Bold Text on
@Environment(\.colorSchemeContrast) var contrast              // .increased
@Environment(\.dynamicTypeSize) var dynamicTypeSize
@Environment(\.accessibilityEnabled) var accessibilityEnabled
@Environment(\.accessibilityVoiceOverEnabled) var voiceOverEnabled
@Environment(\.accessibilitySwitchControlEnabled) var switchControlEnabled
```

---

## 7. Pointer Control Modes

| Mode | Description |
|------|-------------|
| Head position | Focus follows head direction |
| Wrist position | Focus follows wrist tracking |
| Index finger | Focus follows index finger position |

---

## 8. XCTest Accessibility Audits

```swift
func testAccessibility() throws {
    let app = XCUIApplication()
    app.launch()
    try app.performAccessibilityAudit()
}

// Targeted audit with issue filtering
try app.performAccessibilityAudit(for: [.dynamicType, .contrast]) { issue in
    if let element = issue.element,
       element.label == "Decorative Image",
       issue.auditType == .sufficientElementDescription {
        return true  // Ignore this issue
    }
    return false
}
```

Audit types: `.action`, `.all`, `.contrast`, `.dynamicType`, `.elementDetection`, `.hitRegion`, `.parentChild`, `.sufficientElementDescription`, `.textClipped`, `.trait`

### Automation vs Accessibility Elements

```swift
// Expose to UI tests WITHOUT affecting VoiceOver
view.automationElements = [imageView, quoteTextView, newQuoteButton]
// vs. VoiceOver-specific
view.accessibilityElements = [quoteTextView, newQuoteButton]
```

---

## 9. Hearing Accessibility APIs

```swift
UIAccessibility.isClosedCaptioningEnabled
UIAccessibility.closedCaptioningStatusDidChangeNotification
```

---

## 10. API Availability Summary

| API / Component | Minimum OS | Notes |
|----------------|-----------|-------|
| `AccessibilityComponent` | visionOS 1.0 | RealityKit component for entity accessibility |
| `AccessibilityEvents.Activate` | visionOS 1.0 | Activation event |
| `AccessibilityEvents.Increment` / `.Decrement` | visionOS 1.0 | Value adjustment events |
| `AccessibilityEvents.CustomAction` | visionOS 1.0 | Custom action event |
| `AccessibilityEvents.RotorNavigation` | visionOS 1.0 | Rotor navigation event |
| `HoverEffectComponent` | visionOS 1.0 | Required for interactive RealityKit entities |
| `@AccessibilityFocusState` | visionOS 1.0 / iOS 15+ | Focus management |
| `.accessibilityLabel(_:isEnabled:)` | visionOS 2.0 | Conditional label |
| `.accessibilityLabel(content:)` | visionOS 2.0 | View-builder variant |
| `.accessibilityAction(named:intent:)` | visionOS 2.0 | App Intents integration |
| `performAccessibilityAudit()` | Xcode 15+ | XCTest automated audits |
| `accessibilitySpeechAnnouncementPriority` | visionOS 1.0 | Announcement priority control |
| `accessibilityPrefersHeadAnchorAlternative` | visionOS 1.0 | Head anchor preference |
