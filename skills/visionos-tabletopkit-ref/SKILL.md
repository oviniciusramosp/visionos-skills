---
name: visionos-tabletopkit-ref
description: "Reference -- Complete TabletopKit framework API reference for visionOS including TabletopGame, Tabletop/EntityTabletop protocols, TabletopShape (.rectangular, .round), Equipment/EntityEquipment protocols, EquipmentIdentifier, BaseEquipmentState (SeatControl, Pose2D, BoundingBox), DieState, CardState, CounterState, CustomEquipmentState (visionOS 26), TableSetup, PlayerSeat/TableSeatIdentifier, TabletopInteraction protocol, TabletopGame.Observer (actionIsPending/actionWasConfirmed), TabletopGame.RenderDelegate, CustomAction (visionOS 26), GroupActivities integration, .tabletopGame SwiftUI modifier. Use when building tabletop games, board games, card games, or collaborative table experiences on visionOS."
---

# TabletopKit Framework API Reference

Complete API reference for building tabletop games, board games, card games, and collaborative table experiences on visionOS.

---

## 1. Overview

**TabletopKit** is a framework for building shared tabletop experiences in visionOS. It provides the infrastructure for defining game tables, equipment (cards, dice, pawns, counters), player seating, interaction handling, state synchronization across networked players, and RealityKit rendering.

**Availability:** visionOS 2.0+

**Import:**

```swift
import TabletopKit
```

**Architecture Concepts:**

- **Tabletop** -- Defines the physical table surface (shape, dimensions, entity).
- **Equipment** -- Game pieces placed on the table: cards, dice, pawns, counters, tiles, or custom objects.
- **Game** (`TabletopGame`) -- The central coordinator that owns the table, equipment, players, interactions, rendering, and networking.
- **Interaction** -- Logic that responds to player gestures (drag, tap, flip) and converts them into game actions.
- **Observer** -- Receives notifications when actions are pending, confirmed, or players change seats.
- **Render Delegate** -- Bridges TabletopKit state to RealityKit entities in the scene.
- **Networking** -- Built-in GroupActivities integration for multiplayer state sync with automatic conflict resolution.
- **State** -- Equipment state types (`BaseEquipmentState`, `DieState`, `CardState`, `CounterState`, `CustomEquipmentState`) describe the logical and visual configuration of each piece.

**Key Design Principles:**

- Declarative table and equipment definitions via protocols.
- Action-based state mutations (propose an action, the system confirms or rejects it).
- Automatic state replication across participants via GroupActivities.
- Clean separation between game logic (TabletopKit) and rendering (RealityKit).

---


---

## Supporting Reference Files

- See [API Reference](api-reference.md) for detailed API documentation
- See [Examples](examples.md) for complete code examples and patterns
