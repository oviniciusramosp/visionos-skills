# Examples & Patterns

## 1. ARKitSession Setup and Authorization

```swift
let session = ARKitSession()
let worldTracking = WorldTrackingProvider()

// Check authorization
let status = await session.requestAuthorization(for: [.worldSensing])
guard status[.worldSensing] == .allowed else { return }

// Run provider
try await session.run([worldTracking])
```

## 2. Session Events Monitoring

```swift
for await event in session.events {
    switch event {
    case .dataProviderStateChanged(let providers, let newState, let error):
        if newState == .running { /* Ready */ }
    case .authorizationChanged(let type, let status):
        if type == .worldSensing && status != .allowed { /* Handle */ }
    }
}
```

## 3. Info.plist Requirement

```xml
<key>NSWorldSensingUsageDescription</key>
<string>This app uses world sensing to persist objects in your space.</string>
```

## 4. Processing Anchor Updates

```swift
for await update in worldTracking.anchorUpdates {
    switch update.event {
    case .added:
        // Anchor restored from previous session OR newly added
        let anchor = update.anchor
        restoreEntity(for: anchor.id, at: anchor.originFromAnchorTransform)

    case .updated:
        // Anchor transform refined or tracking state changed
        if update.anchor.isTracked {
            updateEntityPosition(for: update.anchor.id,
                               at: update.anchor.originFromAnchorTransform)
        }

    case .removed:
        // Anchor was deleted
        removeEntity(for: update.anchor.id)
    }
}
```

## 5. AnchorEntity with RealityKit

Creating an AnchorEntity from a WorldAnchor and attaching content:

```swift
// Create from WorldAnchor
let anchorEntity = AnchorEntity(.world(transform: anchor.originFromAnchorTransform))

// Attach to scene
content.add(anchorEntity)

// Add child entities
let model = try await Entity(named: "MyModel", in: realityKitContentBundle)
anchorEntity.addChild(model)
```

## 6. Complete Persistence Workflow

### 6.1 Data Model for User Content

Maps WorldAnchor IDs to app-specific data:

```swift
/// Maps WorldAnchor IDs to app-specific data
struct PersistedObject: Codable {
    var anchorID: UUID
    var modelName: String
    var customState: [String: String]  // App-specific metadata
}

@Observable
class PersistenceManager {
    var objects: [UUID: PersistedObject] = [:]

    private let saveURL: URL = {
        FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
            .appendingPathComponent("persisted_objects.json")
    }()

    func save() throws {
        let data = try JSONEncoder().encode(Array(objects.values))
        try data.write(to: saveURL)
    }

    func load() throws {
        guard FileManager.default.fileExists(atPath: saveURL.path) else { return }
        let data = try Data(contentsOf: saveURL)
        let list = try JSONDecoder().decode([PersistedObject].self, from: data)
        objects = Dictionary(uniqueKeysWithValues: list.map { ($0.anchorID, $0) })
    }
}
```

### 6.2 Placing a New Object

```swift
func placeObject(modelName: String, transform: simd_float4x4) async throws {
    let worldAnchor = WorldAnchor(originFromAnchorTransform: transform)

    // System persists the anchor
    try await worldTracking.addAnchor(worldAnchor)

    // Save app-specific mapping
    let persisted = PersistedObject(
        anchorID: worldAnchor.id,
        modelName: modelName,
        customState: [:]
    )
    persistenceManager.objects[worldAnchor.id] = persisted
    try persistenceManager.save()
}
```

### 6.3 Restoring on App Launch

```swift
func observeAnchors() async {
    for await update in worldTracking.anchorUpdates {
        switch update.event {
        case .added:
            // Check if we have saved data for this anchor
            if let persisted = persistenceManager.objects[update.anchor.id] {
                let entity = try? await Entity(named: persisted.modelName,
                                               in: realityKitContentBundle)
                if let entity {
                    let anchorEntity = AnchorEntity(
                        .world(transform: update.anchor.originFromAnchorTransform)
                    )
                    anchorEntity.addChild(entity)
                    content.add(anchorEntity)
                    trackedEntities[update.anchor.id] = anchorEntity
                }
            }
        case .updated:
            // Transform refinement handled automatically by AnchorEntity
            break
        case .removed:
            trackedEntities[update.anchor.id]?.removeFromParent()
            trackedEntities.removeValue(forKey: update.anchor.id)
        }
    }
}
```

### 6.4 Deleting a Persisted Object

```swift
func deleteObject(anchorID: UUID) async throws {
    // Remove from system persistence
    if let anchor = await worldTracking.allAnchors.first(where: { $0.id == anchorID }) {
        try await worldTracking.removeAnchor(anchor)
    }

    // Remove app data
    persistenceManager.objects.removeValue(forKey: anchorID)
    try persistenceManager.save()

    // Remove from scene
    trackedEntities[anchorID]?.removeFromParent()
    trackedEntities.removeValue(forKey: anchorID)
}
```

## 7. SpatialTrackingSession (visionOS 2.0+)

```swift
let spatialSession = SpatialTrackingSession()

let config = SpatialTrackingSession.Configuration(
    tracking: [.world],
    sceneUnderstanding: [.meshes],
    camera: .disabled
)
let result = await spatialSession.run(config)

// Check unsupported features
if !result.unsupportedCapabilities.isEmpty {
    // Handle gracefully
}
```

## 8. WorldAnchorCollection (visionOS 2.0+)

```swift
// Iterate all persisted anchors
for await anchor in worldTracking.allAnchors {
    print("Anchor: \(anchor.id), tracked: \(anchor.isTracked)")
}

// Or collect into array
let allAnchors = await Array(worldTracking.allAnchors)
```

## 9. SharePlay Anchor Sharing (visionOS 26.0+)

```swift
// Share an anchor with nearby participants
worldAnchor.isSharedWithNearbyParticipants  // Bool property

// Enable sharing when adding
var anchor = WorldAnchor(originFromAnchorTransform: transform)
// System handles the sharing via GroupActivity session
```

## 10. Scene/Content Persistence (visionOS 26)

### 10.1 Launch and Restoration Behavior

```swift
var body: some Scene {
    WindowGroup(id: "Editor") {
        EditorView()
    }

    Window("Inspector", id: "Inspector") {
        InspectorView()
    }
    // Prevent the inspector window from being launched on its own
    // without an editor window present.
    .defaultLaunchBehavior(.suppressed)
    // Prevent the inspector window from being persisted and restored
    // across different process or boot sessions.
    .restorationBehavior(.disabled)
}
```

### 10.2 Restoration Behavior for Auxiliary Windows

```swift
// Disable restoration for auxiliary windows
Window("Inspector", id: "Inspector") {
    InspectorView()
}
.restorationBehavior(.disabled)
```

### 10.3 Destruction Conditions

```swift
WindowGroup(id: "detail") {
    DetailView()
}
.destructionConditions(.all) // Allow system to destroy when not visible
```

### 10.4 Dynamic Launch Behavior

```swift
// .presented — always launch this scene
// .suppressed — don't launch on app start
// .automatic — system decides (default)
Window("Settings", id: "settings") {
    SettingsView()
}
.defaultLaunchBehavior(.suppressed)
```

### 10.5 Singleton Windows

Use `Window` (not `WindowGroup`) for single-instance windows:

```swift
var body: some Scene {
    // WindowGroup: multiple instances allowed
    WindowGroup(id: "editor") { EditorView() }

    // Window: single instance only
    Window("Inspector", id: "inspector") { InspectorView() }
        .defaultLaunchBehavior(.suppressed)
        .restorationBehavior(.disabled)
}
```
