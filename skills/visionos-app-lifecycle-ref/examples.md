# visionOS App Lifecycle — Code Examples

All code examples extracted from Apple Developer Documentation.

---

## 1. App Declaration with Multiple Window Types

```swift
@main
struct MailReader: App {
    var body: some Scene {
        WindowGroup(id: "mail-viewer") {
            MailViewer()
        }

        Window("Connection Status", id: "connection") {
            ConnectionStatus()
        }
    }
}
```

Source: [Presenting windows and spaces](https://developer.apple.com/documentation/visionOS/presenting-windows-and-spaces)

---

## 2. Check Multiple Window Support

```swift
struct NewWindowButton: View {
    @Environment(\.supportsMultipleWindows) private var supportsMultipleWindows
    @Environment(\.openWindow) private var openWindow

    var body: some View {
        Button("Open New Window") {
            openWindow(id: "mail-viewer")
        }
        .opacity(supportsMultipleWindows ? 1 : 0)
    }
}
```

Source: [Presenting windows and spaces](https://developer.apple.com/documentation/visionOS/presenting-windows-and-spaces)

---

## 3. Open Window Programmatically (openWindow)

```swift
struct NewViewerButton: View {
    @Environment(\.openWindow) private var openWindow

    var body: some View {
        Button("New Mail Viewer") {
            openWindow(id: "mail-viewer")
        }
    }
}
```

Opening a different window type:

```swift
Button("Connection Status") {
    openWindow(id: "connection")
}
```

Source: [Presenting windows and spaces](https://developer.apple.com/documentation/visionOS/presenting-windows-and-spaces)

---

## 4. Open Immersive Space (openImmersiveSpace)

```swift
struct NewSpaceButton: View {
    @Environment(\.openImmersiveSpace) private var openImmersiveSpace

    var body: some View {
        Button("View Orbits") {
            Task {
                await openImmersiveSpace(id: "orbits")
            }
        }
    }
}
```

Source: [Presenting windows and spaces](https://developer.apple.com/documentation/visionOS/presenting-windows-and-spaces)

---

## 5. Dismiss Window (dismissWindow)

```swift
private struct ContentView: View {
    @Environment(\.dismissWindow) private var dismissWindow

    var body: some View {
        Button("Done") {
            dismissWindow(id: "connection")
        }
    }
}
```

Source: [Presenting windows and spaces](https://developer.apple.com/documentation/visionOS/presenting-windows-and-spaces)

---

## 6. Dismiss Immersive Space (dismissImmersiveSpace)

```swift
private struct ContentView: View {
    @Environment(\.dismissImmersiveSpace) private var dismissImmersiveSpace

    var body: some View {
        Button("Done") {
            Task {
                await dismissImmersiveSpace()
            }
        }
    }
}
```

No identifier needed — only one space can be open at a time.

Source: [Presenting windows and spaces](https://developer.apple.com/documentation/visionOS/presenting-windows-and-spaces)

---

## 7. Transition from Window to Immersive Space

**CRITICAL**: `dismissWindow` must be INSIDE the `Task`, after `await openImmersiveSpace`.

```swift
Button("Start") {
    Task {
        await openImmersiveSpace(id: "chessboard")
        dismissWindow(id: "start") // Runs after the space opens.
    }
}
```

**Wrong** — placing `dismissWindow` outside the Task may execute before the space opens:

```swift
// DON'T DO THIS
Button("Start") {
    dismissWindow(id: "start") // May run before space opens!
    Task {
        await openImmersiveSpace(id: "chessboard")
    }
}
```

Source: [Presenting windows and spaces](https://developer.apple.com/documentation/visionOS/presenting-windows-and-spaces)

---

## 8. Default Window Position (macOS)

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .defaultPosition(.bottomTrailing)
    }
}
```

Source: [Positioning and sizing windows](https://developer.apple.com/documentation/visionOS/positioning-and-sizing-windows)

---

## 9. Custom Window Placement (macOS)

```swift
@main
struct MyApp: App {
    var body: some Scene {
        Window("Status", id: "status") {
            StatusView()
        }
        .windowResizability(.contentSize)
        .defaultWindowPlacement { content, context in
            let displayBounds = context.defaultDisplay.visibleRect
            let size = content.sizeThatFits(.unspecified)
            let verticalOffset = 140

            let position = CGPoint(
                x: displayBounds.midX - (size.width / 2),
                y: displayBounds.maxY - size.height - verticalOffset)
            return WindowPlacement(position: position, size: size)
        }
    }
}
```

Source: [Positioning and sizing windows](https://developer.apple.com/documentation/visionOS/positioning-and-sizing-windows)

---

## 10. Default Window Placement (visionOS — relative to another window)

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup(id: "content") {
            ContentView()
        }
        WindowGroup(id: "trailingWindow") {
           TrailingWindowView()
        }
        .defaultWindowPlacement { content, context in
           guard let contentWindow = context.windows.first(where: { $0.id == "content" }) else {
               return WindowPlacement(nil)
           }
           return WindowPlacement(.trailing(contentWindow))
       }
    }
}
```

Source: [Positioning and sizing windows](https://developer.apple.com/documentation/visionOS/positioning-and-sizing-windows)

---

## 11. Default Window Size (2D)

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .defaultSize(CGSize(width: 600, height: 400))
    }
}
```

Source: [Positioning and sizing windows](https://developer.apple.com/documentation/visionOS/positioning-and-sizing-windows)

---

## 12. Window Resizability

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
                .frame(
                    minWidth: 100, maxWidth: 400,
                    minHeight: 100, maxHeight: 400)
        }
        .windowResizability(.contentSize)
    }
}
```

Source: [Positioning and sizing windows](https://developer.apple.com/documentation/visionOS/positioning-and-sizing-windows)

---

## 13. Volumetric Window Size

```swift
WindowGroup(id: "globe") {
    Globe()
}
.windowStyle(.volumetric)
.defaultSize(width: 1, height: 1, depth: 1, in: .meters)
```

Source: [Positioning and sizing windows](https://developer.apple.com/documentation/visionOS/positioning-and-sizing-windows)

---

## 14. Scene Restoration — Disable for Transient Windows

```swift
WindowGroup(id: "to-do") {
    ToDoList()
}

Window("Onboarding", id: "onboarding") {
    OnboardingView()
}
.restorationBehavior(.disabled)
```

Source: [Adopting best practices for scene restoration](https://developer.apple.com/documentation/visionOS/adopting-best-practices-for-scene-restoration)

---

## 15. Default Launch Behavior — .presented

```swift
@AppStorage("needsOnboarding") private var needsOnboarding = true

var body: some Scene {

    Window("Onboarding", id: "onboarding") {
        OnboardingView()
    }
    .restorationBehavior(.disabled)

    WindowGroup(id: "to-do") {
        ToDoList()
    }
    .defaultLaunchBehavior(needsOnboarding ? .automatic : .presented)
}
```

Source: [Adopting best practices for scene restoration](https://developer.apple.com/documentation/visionOS/adopting-best-practices-for-scene-restoration)

---

## 16. Default Launch Behavior — .suppressed for Secondary Windows

```swift
@AppStorage("hasOnboarded") private var needsOnboarding = true

var body: some Scene {
    Window("Onboarding", id: "onboarding") {
        OnboardingView()
    }
    .restorationBehavior(.disabled)

    WindowGroup(id: "to-do") {
        ToDoList()
    }
    .defaultLaunchBehavior(needsOnboarding ? .automatic : .presented)

    WindowGroup(id: "settings") {
        SettingsView()
    }
    .defaultLaunchBehavior(.suppressed)
}
```

Source: [Adopting best practices for scene restoration](https://developer.apple.com/documentation/visionOS/adopting-best-practices-for-scene-restoration)

---

## 17. Surface Snapping — Dynamic Content Based on Surface Type

```swift
import SwiftUI
import ARKit

struct ContentView: View {
    @Environment(\.surfaceSnappingInfo) private var snappedStatus
    @State private var showWhiteboard = false

    var body: some View {
        Group {
            if showWhiteboard {
                 WhiteboardView()
            } else {
                PaperView()
            }
        }
        .onChange(of: snappedStatus) {
            if snappedStatus.isSnapped {
                switch SurfaceSnappingInfo.authorizationStatus {
                case .authorized:
                    switch snappedStatus.classification {
                    case .some(.table):
                        showWhiteboard = true
                    default:
                        showWhiteboard = false
                    }
                case .denied:
                    print("Authorization denied.")
                case .notDetermined:
                    print("Please accept the authorization prompt.")
                case .restricted:
                    print("Access to surface snapping is restricted.")
                @unknown default:
                    print("Please accept the authorization prompt.")
                }
            } else {
                showWhiteboard = false
            }
        }
    }
}
```

**Requirements:**
- ARKit data access must be set up.
- `UIWantsDetailedSurfaceInfo = YES` in Info.plist.
- Only works in shared/mixed immersive spaces.

Source: [Adopting best practices for scene restoration](https://developer.apple.com/documentation/visionOS/adopting-best-practices-for-scene-restoration)

---

## 18. RealityView — Basic 3D Sphere

```swift
struct SphereView: View {
    var body: some View {
        RealityView { content in
            let model = ModelEntity(
                         mesh: .generateSphere(radius: 0.1),
                         materials: [SimpleMaterial(color: .white, isMetallic: true)])
            content.add(model)
        }
    }
}
```

Source: [Adding 3D content to your app](https://developer.apple.com/documentation/visionOS/adding-3d-content-to-your-app)

---

## 19. RealityView — With Update Closure

```swift
struct SphereView: View {
    var scale = false

    var body: some View {
        RealityView { content in
            let model = ModelEntity(
                         mesh: .generateSphere(radius: 0.1),
                         materials: [SimpleMaterial(color: .white, isMetallic: true)])
            content.add(model)
        } update: { content in
            if let model = content.entities.first {
                model.transform.scale = scale ? [1.2, 1.2, 1.2] : [1.0, 1.0, 1.0]
            }
        }
    }
}
```

Source: [Adding 3D content to your app](https://developer.apple.com/documentation/visionOS/adding-3d-content-to-your-app)

---

## 20. RealityView — Interactive with Tap Gesture

```swift
struct SphereView: View {
    @State private var scale = false

    var body: some View {
        RealityView { content in
            let model = ModelEntity(
                mesh: .generateSphere(radius: 0.1),
                materials: [SimpleMaterial(color: .white, isMetallic: true)])

            model.components.set(InputTargetComponent())
            model.components.set(CollisionComponent(shapes: [.generateSphere(radius: 0.1)]))
            content.add(model)
        } update: { content in
            if let model = content.entities.first {
                model.transform.scale = scale ? [1.2, 1.2, 1.2] : [1.0, 1.0, 1.0]
            }
        }
        .gesture(TapGesture().targetedToAnyEntity().onEnded { _ in
            scale.toggle()
        })
    }
}
```

**Required for interactions**: `InputTargetComponent` + `CollisionComponent` on the entity.

Source: [Adding 3D content to your app](https://developer.apple.com/documentation/visionOS/adding-3d-content-to-your-app)

---

## 21. Volumetric Window with Model3D

```swift
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            Model3D("balloons")
        }.windowStyle(style: .volumetric)
    }
}
```

Source: [Adding 3D content to your app](https://developer.apple.com/documentation/visionOS/adding-3d-content-to-your-app)

---

## 22. ImmersiveSpace Declaration

```swift
@main
struct MyImmersiveApp: App {
    var body: some Scene {
        WindowGroup() {
            ContentView()
        }

        ImmersiveSpace(id: "solarSystem") {
            SolarSystemView()
        }
    }
}
```

Source: [Adding 3D content to your app](https://developer.apple.com/documentation/visionOS/adding-3d-content-to-your-app)

---

## 23. Open Immersive Space with Error Handling

```swift
Button("Show Solar System") {
    Task {
        let result = await openImmersiveSpace(id: "solarSystem")
        if case .error = result {
            print("An error occurred")
        }
    }
}
```

Source: [Adding 3D content to your app](https://developer.apple.com/documentation/visionOS/adding-3d-content-to-your-app)
