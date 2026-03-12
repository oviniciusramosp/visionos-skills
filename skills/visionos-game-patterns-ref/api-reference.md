# API Reference

## 3. Physics World Root

### 3.1 PhysicsSimulationComponent as Camera

The physics simulation entity acts as the world root. Transforming it moves/rotates the entire physics world (like a camera):

```swift
// All physics entities are descendants of the simulation root
PhysicsSimulationComponent.nearestSimulationEntity(for: entity)

// Rotating the simulation entity rotates the entire world
// Translations are inverted -- moving root "forward" moves world "backward"
// This creates a camera-like effect
```

### 3.2 World-to-Level Transform

```swift
let worldToLevelMatrix = physicsRoot.transformMatrix(relativeTo: nil).inverse
```

---

## 13. Collision Groups

```swift
struct GameCollisionGroup {
    static let character = CollisionGroup(rawValue: 1 << 0)
    static let environment = CollisionGroup(rawValue: 1 << 1)
    static let collectible = CollisionGroup(rawValue: 1 << 2)
    static let shadowReceiver = CollisionGroup(rawValue: 1 << 3)
}
```

---
