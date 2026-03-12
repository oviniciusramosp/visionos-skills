# Examples & Patterns

## 2. TabletopGame

`TabletopGame` is the central object that manages the entire tabletop experience.

```swift
@MainActor
public final class TabletopGame: Sendable {
    // Initialization
    public init()

    // Setup
    public func setup(_ tableSetup: TableSetup) async throws
    public func start() async throws

    // Equipment access
    public var equipment: [any Equipment] { get }
    public func equipment(forID id: EquipmentIdentifier) -> (any Equipment)?

    // State access
    public func state(forEquipment id: EquipmentIdentifier) -> BaseEquipmentState?
    public func dieState(forEquipment id: EquipmentIdentifier) -> DieState?
    public func cardState(forEquipment id: EquipmentIdentifier) -> CardState?
    public func counterState(forEquipment id: EquipmentIdentifier) -> CounterState?

    // Player / Seat
    public var localPlayer: Player { get }
    public var players: [Player] { get }
    public func seat(for player: Player) -> TableSeatIdentifier?
    public func claimSeat(_ seatID: TableSeatIdentifier) async throws

    // Actions
    public func addAction(_ action: TabletopAction) async throws
    public func proposeAction(_ action: TabletopAction) async throws -> Bool

    // Snapshot
    public var snapshot: TableSnapshot { get }

    // Networking
    public func coordinateWithSession(
        _ session: GroupSession<some GroupActivity>
    ) async throws

    // Observer
    public func addObserver(_ observer: some TabletopGame.Observer)
    public func removeObserver(_ observer: some TabletopGame.Observer)

    // Render Delegate
    public var renderDelegate: (any TabletopGame.RenderDelegate)? { get set }

    // Interaction
    public func addInteraction(_ interaction: some TabletopInteraction)
    public func removeInteraction(_ interaction: some TabletopInteraction)
}
```

**Lifecycle:**

```swift
let game = TabletopGame()
try await game.setup(myTableSetup)
game.renderDelegate = myRenderDelegate
game.addObserver(myObserver)
game.addInteraction(myInteraction)
try await game.start()
```

---

## 3. Tabletop / EntityTabletop Protocols

### Tabletop Protocol

Defines the logical table surface.

```swift
public protocol Tabletop: Identifiable, Sendable {
    var id: ID { get }
    var shape: TabletopShape { get }
}
```

### EntityTabletop Protocol

Extends `Tabletop` with RealityKit entity binding.

```swift
public protocol EntityTabletop: Tabletop {
    var entity: Entity { get }
}
```

### TabletopShape

Describes the physical shape and dimensions of the table surface.

```swift
public enum TabletopShape: Sendable, Hashable {
    case rectangular(width: Float, height: Float)
    case round(radius: Float)
}
```

**Dimensions are in meters.**

### Example -- Rectangular Table

```swift
struct GameTable: EntityTabletop {
    let id = UUID()
    let shape: TabletopShape = .rectangular(width: 0.8, height: 0.6)
    let entity: Entity

    init(entity: Entity) {
        self.entity = entity
    }
}
```

### Example -- Round Table

```swift
struct RoundPokerTable: EntityTabletop {
    let id = UUID()
    let shape: TabletopShape = .round(radius: 0.5)
    let entity: Entity

    init(entity: Entity) {
        self.entity = entity
    }
}
```

---

## 4. Equipment System

### Equipment Protocol

Defines a logical game piece.

```swift
public protocol Equipment: Identifiable, Sendable {
    var id: EquipmentIdentifier { get }
    var initialState: BaseEquipmentState { get }
}
```

### EntityEquipment Protocol

Extends `Equipment` with a RealityKit entity binding.

```swift
public protocol EntityEquipment: Equipment {
    var entity: Entity { get }
}
```

### EquipmentIdentifier

A unique, hashable, codable identifier for equipment.

```swift
public struct EquipmentIdentifier: Hashable, Codable, Sendable, CustomStringConvertible {
    public init(_ rawValue: String)
    public init()
    public var rawValue: String { get }
}
```

**Usage:**

```swift
let pawnID = EquipmentIdentifier("red-pawn")
let cardID = EquipmentIdentifier("ace-of-spades")
let autoID = EquipmentIdentifier() // auto-generated UUID
```

### BaseEquipmentState

The core state for any equipment piece.

```swift
public struct BaseEquipmentState: Sendable, Hashable, Codable {
    // Position and orientation on the table
    public var pose: TableVisualState.Pose2D

    // Bounding box for layout and collision
    public var boundingBox: BoundingBox

    // Who can interact with this equipment
    public var seatControl: SeatControl

    // Whether the equipment is face-up or face-down (relevant for cards)
    public var faceUp: Bool

    // Initializer
    public init(
        pose: TableVisualState.Pose2D,
        boundingBox: BoundingBox,
        seatControl: SeatControl = .any,
        faceUp: Bool = true
    )
}
```

### SeatControl

Controls which player(s) can interact with the equipment.

```swift
public enum SeatControl: Sendable, Hashable, Codable {
    case any                                     // Any player can interact
    case restricted(to: Set<TableSeatIdentifier>) // Only players in specified seats
}
```

**Usage:**

```swift
// Anyone can grab this pawn
let openState = BaseEquipmentState(
    pose: .init(position: .init(x: 0.1, y: 0.2), rotation: .zero),
    boundingBox: .init(width: 0.03, height: 0.03),
    seatControl: .any
)

// Only player at seat 0 can touch this
let restrictedState = BaseEquipmentState(
    pose: .init(position: .init(x: 0.0, y: 0.0), rotation: .zero),
    boundingBox: .init(width: 0.05, height: 0.08),
    seatControl: .restricted(to: [TableSeatIdentifier(0)])
)
```

### BoundingBox

Defines the 2D footprint of equipment on the table surface.

```swift
public struct BoundingBox: Sendable, Hashable, Codable {
    public var width: Float   // meters
    public var height: Float  // meters

    public init(width: Float, height: Float)
}
```

### Example -- PlayerPawn (EntityEquipment)

```swift
struct PlayerPawn: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity
    let color: PawnColor

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(
                position: .init(x: 0.0, y: 0.0),
                rotation: .zero
            ),
            boundingBox: .init(width: 0.025, height: 0.025),
            seatControl: .any
        )
    }

    init(color: PawnColor, entity: Entity) {
        self.id = EquipmentIdentifier("pawn-\(color.rawValue)")
        self.entity = entity
        self.color = color
    }
}
```

### Example -- ConveyorTile (EntityEquipment)

```swift
struct ConveyorTile: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity
    let direction: TileDirection

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(
                position: .init(x: 0.0, y: 0.0),
                rotation: Angle2D(radians: direction.rotationRadians)
            ),
            boundingBox: .init(width: 0.06, height: 0.06),
            seatControl: .any
        )
    }

    init(id: String, direction: TileDirection, entity: Entity) {
        self.id = EquipmentIdentifier(id)
        self.entity = entity
        self.direction = direction
    }
}
```

---

## 5. Specialized States

### DieState

State for dice with face value and rolling status.

```swift
public struct DieState: Sendable, Hashable, Codable {
    public var faceValue: Int           // Current face value (1-6 for d6, etc.)
    public var isRolling: Bool          // Whether the die is currently rolling

    public init(faceValue: Int, isRolling: Bool = false)
}
```

**Usage:**

```swift
struct GameDie: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(position: .init(x: 0.2, y: 0.0), rotation: .zero),
            boundingBox: .init(width: 0.02, height: 0.02),
            seatControl: .any
        )
    }

    var initialDieState: DieState {
        DieState(faceValue: 1, isRolling: false)
    }

    init(entity: Entity) {
        self.id = EquipmentIdentifier("die-1")
        self.entity = entity
    }
}

// Reading die state
if let dieState = game.dieState(forEquipment: dieID) {
    print("Face value: \(dieState.faceValue)")
    print("Is rolling: \(dieState.isRolling)")
}
```

### CardState

State for cards with face-up/face-down status and grouping.

```swift
public struct CardState: Sendable, Hashable, Codable {
    public var faceUp: Bool             // Whether the card is face-up
    public var groupID: EquipmentIdentifier?  // Stack/hand the card belongs to

    public init(faceUp: Bool = false, groupID: EquipmentIdentifier? = nil)
}
```

**Usage:**

```swift
struct PlayingCard: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity
    let suit: Suit
    let rank: Rank

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(position: .init(x: 0.0, y: 0.0), rotation: .zero),
            boundingBox: .init(width: 0.063, height: 0.088),
            seatControl: .any,
            faceUp: false
        )
    }

    var initialCardState: CardState {
        CardState(faceUp: false, groupID: EquipmentIdentifier("draw-pile"))
    }

    init(suit: Suit, rank: Rank, entity: Entity) {
        self.id = EquipmentIdentifier("card-\(suit)-\(rank)")
        self.entity = entity
        self.suit = suit
        self.rank = rank
    }
}

// Reading card state
if let cardState = game.cardState(forEquipment: cardID) {
    print("Face up: \(cardState.faceUp)")
    if let group = cardState.groupID {
        print("In group: \(group)")
    }
}
```

### CounterState

State for counters, score trackers, and numeric indicators.

```swift
public struct CounterState: Sendable, Hashable, Codable {
    public var value: Int
    public var minimumValue: Int
    public var maximumValue: Int

    public init(value: Int, minimumValue: Int = 0, maximumValue: Int = Int.max)
}
```

**Usage:**

```swift
struct ScoreCounter: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(position: .init(x: -0.3, y: 0.2), rotation: .zero),
            boundingBox: .init(width: 0.05, height: 0.03),
            seatControl: .restricted(to: [TableSeatIdentifier(0)])
        )
    }

    var initialCounterState: CounterState {
        CounterState(value: 0, minimumValue: 0, maximumValue: 100)
    }

    init(seatIndex: Int, entity: Entity) {
        self.id = EquipmentIdentifier("score-\(seatIndex)")
        self.entity = entity
    }
}

// Reading counter state
if let counterState = game.counterState(forEquipment: counterID) {
    print("Score: \(counterState.value) / \(counterState.maximumValue)")
}
```

---

## 6. CustomEquipmentState (visionOS 26+)

**Availability:** visionOS 26.0+

`CustomEquipmentState` allows attaching arbitrary, codable custom data fields to any equipment. These fields are automatically synchronized across all networked participants.

```swift
public protocol CustomEquipmentState: Sendable, Hashable, Codable {
    // Conforming types just need to be Sendable, Hashable, Codable
}
```

**Defining a custom state:**

```swift
@available(visionOS 26.0, *)
struct ChessPieceState: CustomEquipmentState {
    var pieceType: ChessPieceType     // king, queen, rook, bishop, knight, pawn
    var hasMoved: Bool                // For castling/en passant rules
    var capturedBy: TableSeatIdentifier?
    var promotedTo: ChessPieceType?
}

enum ChessPieceType: String, Sendable, Hashable, Codable {
    case king, queen, rook, bishop, knight, pawn
}
```

**Using custom state with equipment:**

```swift
@available(visionOS 26.0, *)
struct ChessPiece: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(position: .init(x: 0, y: 0), rotation: .zero),
            boundingBox: .init(width: 0.03, height: 0.03),
            seatControl: .any
        )
    }

    var initialCustomState: ChessPieceState {
        ChessPieceState(
            pieceType: .pawn,
            hasMoved: false,
            capturedBy: nil,
            promotedTo: nil
        )
    }

    init(pieceType: ChessPieceType, position: TableVisualState.Point2D, entity: Entity) {
        self.id = EquipmentIdentifier("chess-\(pieceType.rawValue)-\(UUID().uuidString.prefix(4))")
        self.entity = entity
    }
}
```

**Reading custom state:**

```swift
if let customState: ChessPieceState = game.customState(forEquipment: pieceID) {
    print("Piece type: \(customState.pieceType)")
    print("Has moved: \(customState.hasMoved)")
}
```

**All custom fields are automatically synced across Group Activities sessions -- no additional networking code is required.**

---

## 7. Table and Seat Setup

### TableSetup

`TableSetup` defines the full configuration of a game session: the table, all equipment, and seating arrangement.

```swift
public struct TableSetup: Sendable {
    public var tabletop: any EntityTabletop
    public var seats: [PlayerSeat]
    public var equipment: [any Equipment]

    public init(
        tabletop: any EntityTabletop,
        seats: [PlayerSeat],
        equipment: [any Equipment]
    )
}
```

**Building a setup:**

```swift
let table = GameTable(entity: tableEntity)

let seats = [
    PlayerSeat(id: TableSeatIdentifier(0), position: .init(x: 0.0, y: -0.35)),
    PlayerSeat(id: TableSeatIdentifier(1), position: .init(x: 0.0, y: 0.35)),
    PlayerSeat(id: TableSeatIdentifier(2), position: .init(x: -0.35, y: 0.0)),
    PlayerSeat(id: TableSeatIdentifier(3), position: .init(x: 0.35, y: 0.0)),
]

let equipment: [any Equipment] = [
    pawn1, pawn2, die1, die2,
    scoreCounter1, scoreCounter2,
] + deck.cards

let setup = TableSetup(
    tabletop: table,
    seats: seats,
    equipment: equipment
)

try await game.setup(setup)
```

### PlayerSeat

Defines a seat position around the table.

```swift
public struct PlayerSeat: Sendable, Identifiable {
    public var id: TableSeatIdentifier
    public var position: TableVisualState.Point2D
    public var rotation: Angle2D

    public init(
        id: TableSeatIdentifier,
        position: TableVisualState.Point2D,
        rotation: Angle2D = .zero
    )
}
```

### TableSeatIdentifier

A unique identifier for a seat at the table.

```swift
public struct TableSeatIdentifier: Hashable, Codable, Sendable {
    public let rawValue: Int

    public init(_ rawValue: Int)
}
```

### TableSeatState

The current state of a seat (occupied or empty).

```swift
public struct TableSeatState: Sendable, Hashable {
    public var seatID: TableSeatIdentifier
    public var occupant: Player?
    public var isOccupied: Bool { get }
}
```

### Complete Seating Example

```swift
// Define 4 seats around a rectangular table
let seats: [PlayerSeat] = [
    // Bottom center -- facing up
    PlayerSeat(
        id: TableSeatIdentifier(0),
        position: .init(x: 0.0, y: -0.35),
        rotation: .zero
    ),
    // Top center -- facing down
    PlayerSeat(
        id: TableSeatIdentifier(1),
        position: .init(x: 0.0, y: 0.35),
        rotation: Angle2D(degrees: 180)
    ),
    // Left center -- facing right
    PlayerSeat(
        id: TableSeatIdentifier(2),
        position: .init(x: -0.40, y: 0.0),
        rotation: Angle2D(degrees: 90)
    ),
    // Right center -- facing left
    PlayerSeat(
        id: TableSeatIdentifier(3),
        position: .init(x: 0.40, y: 0.0),
        rotation: Angle2D(degrees: -90)
    ),
]

// Claim a seat for the local player
try await game.claimSeat(TableSeatIdentifier(0))

// Check seat occupancy
for seat in game.snapshot.seatStates {
    if let player = seat.occupant {
        print("Seat \(seat.seatID.rawValue): \(player)")
    } else {
        print("Seat \(seat.seatID.rawValue): empty")
    }
}
```

---

## 8. Positioning Types

### TableVisualState.Point2D

A 2D point on the table surface (in meters from center).

```swift
public struct Point2D: Sendable, Hashable, Codable {
    public var x: Float  // meters, positive = right
    public var y: Float  // meters, positive = forward/up on table

    public init(x: Float, y: Float)

    public static let zero = Point2D(x: 0, y: 0)
}
```

### TableVisualState.Pose2D

Position and rotation on the table surface.

```swift
public struct Pose2D: Sendable, Hashable, Codable {
    public var position: Point2D
    public var rotation: Angle2D

    public init(position: Point2D, rotation: Angle2D)

    public static let zero = Pose2D(position: .zero, rotation: .zero)
}
```

### Angle2D

A 2D rotation angle.

```swift
public struct Angle2D: Sendable, Hashable, Codable {
    public var radians: Float

    public init(radians: Float)
    public init(degrees: Float)

    public static let zero = Angle2D(radians: 0)

    public var degrees: Float { get }
}
```

**Coordinate System:**

- Origin `(0, 0)` is the center of the table surface.
- `x` increases to the right.
- `y` increases toward the "top" / "forward" direction on the table.
- Rotation is counterclockwise in radians.
- All spatial values are in **meters**.

```swift
// Place a piece 10cm to the right and 15cm forward, rotated 45 degrees
let pose = TableVisualState.Pose2D(
    position: .init(x: 0.10, y: 0.15),
    rotation: Angle2D(degrees: 45)
)
```

---

## 9. Interaction System

### TabletopInteraction Protocol

Handles player gestures and converts them into game actions.

```swift
public protocol TabletopInteraction: AnyObject, Sendable {
    func update(
        context: TabletopInteractionContext
    ) async
}
```

### TabletopInteractionContext

Provided to the `update` method with information about the current interaction.

```swift
public struct TabletopInteractionContext: Sendable {
    public var game: TabletopGame
    public var phase: InteractionPhase
    public var equipment: EquipmentIdentifier?
    public var tablePosition: TableVisualState.Point2D?
    public var gestureValue: GestureValue?
}
```

### InteractionPhase

```swift
public enum InteractionPhase: Sendable, Hashable {
    case began
    case changed
    case ended
    case cancelled
}
```

### Interaction Example -- Drag to Move

```swift
@MainActor
class DragInteraction: TabletopInteraction {
    private var draggedEquipment: EquipmentIdentifier?

    func update(context: TabletopInteractionContext) async {
        let game = context.game

        switch context.phase {
        case .began:
            guard let equipmentID = context.equipment else { return }
            draggedEquipment = equipmentID

        case .changed:
            guard let equipmentID = draggedEquipment,
                  let position = context.tablePosition,
                  var state = game.state(forEquipment: equipmentID) else { return }

            state.pose.position = position
            let action = MoveEquipmentAction(
                equipmentID: equipmentID,
                newState: state
            )
            try? await game.addAction(action)

        case .ended:
            guard let equipmentID = draggedEquipment,
                  let position = context.tablePosition,
                  var state = game.state(forEquipment: equipmentID) else { return }

            // Snap to grid
            state.pose.position = snapToGrid(position)
            let action = MoveEquipmentAction(
                equipmentID: equipmentID,
                newState: state
            )
            try? await game.addAction(action)
            draggedEquipment = nil

        case .cancelled:
            draggedEquipment = nil
        }
    }

    private func snapToGrid(_ point: TableVisualState.Point2D) -> TableVisualState.Point2D {
        let gridSize: Float = 0.05
        return .init(
            x: (point.x / gridSize).rounded() * gridSize,
            y: (point.y / gridSize).rounded() * gridSize
        )
    }
}
```

### Interaction Example -- Tap to Flip Card

```swift
@MainActor
class TapToFlipInteraction: TabletopInteraction {
    func update(context: TabletopInteractionContext) async {
        guard context.phase == .ended,
              let equipmentID = context.equipment,
              var cardState = context.game.cardState(forEquipment: equipmentID)
        else { return }

        cardState.faceUp.toggle()

        let action = MoveEquipmentAction(
            equipmentID: equipmentID,
            newCardState: cardState
        )
        try? await context.game.addAction(action)
    }
}
```

### Registering Interactions

```swift
let dragInteraction = DragInteraction()
let flipInteraction = TapToFlipInteraction()

game.addInteraction(dragInteraction)
game.addInteraction(flipInteraction)

// Remove when no longer needed
game.removeInteraction(dragInteraction)
```

---

## 10. Observer Pattern

### TabletopGame.Observer Protocol

Receives notifications about game state changes.

```swift
public protocol Observer: AnyObject, Sendable {
    /// Called when an action is proposed but not yet confirmed
    func actionIsPending(
        _ action: TabletopAction,
        in game: TabletopGame
    ) async

    /// Called when an action has been confirmed and applied
    func actionWasConfirmed(
        _ action: TabletopAction,
        in game: TabletopGame
    ) async

    /// Called when a player changes seats
    func playerChangedSeats(
        player: Player,
        oldSeat: TableSeatIdentifier?,
        newSeat: TableSeatIdentifier?,
        in game: TabletopGame
    ) async
}
```

**Default implementations are provided so you only need to override what you use.**

### TableSnapshot

A point-in-time snapshot of the entire game state.

```swift
public struct TableSnapshot: Sendable {
    public var equipmentStates: [EquipmentIdentifier: BaseEquipmentState]
    public var dieStates: [EquipmentIdentifier: DieState]
    public var cardStates: [EquipmentIdentifier: CardState]
    public var counterStates: [EquipmentIdentifier: CounterState]
    public var seatStates: [TableSeatState]
}
```

### Observer Example

```swift
@MainActor
class GameObserver: TabletopGame.Observer {
    var turnHistory: [TabletopAction] = []

    func actionIsPending(
        _ action: TabletopAction,
        in game: TabletopGame
    ) async {
        // Show preview animation, ghost piece, etc.
        print("Action pending: \(action)")
    }

    func actionWasConfirmed(
        _ action: TabletopAction,
        in game: TabletopGame
    ) async {
        turnHistory.append(action)
        print("Action confirmed: \(action)")

        // Check win conditions after each confirmed action
        await checkWinCondition(game: game)
    }

    func playerChangedSeats(
        player: Player,
        oldSeat: TableSeatIdentifier?,
        newSeat: TableSeatIdentifier?,
        in game: TabletopGame
    ) async {
        if let newSeat {
            print("\(player) sat down at seat \(newSeat.rawValue)")
        } else {
            print("\(player) left their seat")
        }
    }

    private func checkWinCondition(game: TabletopGame) async {
        let snapshot = game.snapshot
        // Evaluate win condition from snapshot
    }
}

// Register
let observer = GameObserver()
game.addObserver(observer)

// Unregister
game.removeObserver(observer)
```

---

## 11. Render Delegate

### TabletopGame.RenderDelegate Protocol

Bridges TabletopKit state to RealityKit entities for visual representation.

```swift
public protocol RenderDelegate: AnyObject, Sendable {
    /// Called to create or retrieve the entity for an equipment piece
    func entity(
        for equipment: any Equipment,
        in game: TabletopGame
    ) -> Entity?

    /// Called when equipment state changes and the entity needs updating
    func equipmentStateDidChange(
        _ equipment: any Equipment,
        state: BaseEquipmentState,
        in game: TabletopGame
    )

    /// Called when die state changes
    func dieStateDidChange(
        _ equipment: any Equipment,
        state: DieState,
        in game: TabletopGame
    )

    /// Called when card state changes (flip, group changes)
    func cardStateDidChange(
        _ equipment: any Equipment,
        state: CardState,
        in game: TabletopGame
    )

    /// Called when counter state changes
    func counterStateDidChange(
        _ equipment: any Equipment,
        state: CounterState,
        in game: TabletopGame
    )
}
```

### RenderDelegate Example

```swift
@MainActor
class GameRenderDelegate: TabletopGame.RenderDelegate {
    let rootEntity: Entity

    init(rootEntity: Entity) {
        self.rootEntity = rootEntity
    }

    func entity(
        for equipment: any Equipment,
        in game: TabletopGame
    ) -> Entity? {
        if let entityEquipment = equipment as? any EntityEquipment {
            return entityEquipment.entity
        }
        return nil
    }

    func equipmentStateDidChange(
        _ equipment: any Equipment,
        state: BaseEquipmentState,
        in game: TabletopGame
    ) {
        guard let entity = entity(for: equipment, in: game) else { return }

        // Convert 2D table position to 3D entity position
        let position = state.pose.position
        let rotation = state.pose.rotation

        entity.position = SIMD3<Float>(
            position.x,
            0.01, // slightly above table surface
            -position.y // table Y maps to negative Z
        )

        entity.orientation = simd_quatf(
            angle: rotation.radians,
            axis: SIMD3<Float>(0, 1, 0)
        )
    }

    func dieStateDidChange(
        _ equipment: any Equipment,
        state: DieState,
        in game: TabletopGame
    ) {
        guard let entity = entity(for: equipment, in: game) else { return }

        if state.isRolling {
            // Play rolling animation
            startRollingAnimation(entity: entity)
        } else {
            // Show final face value
            stopRollingAnimation(entity: entity)
            showFaceValue(entity: entity, value: state.faceValue)
        }
    }

    func cardStateDidChange(
        _ equipment: any Equipment,
        state: CardState,
        in game: TabletopGame
    ) {
        guard let entity = entity(for: equipment, in: game) else { return }

        let targetRotation: Float = state.faceUp ? 0 : .pi
        entity.orientation = simd_quatf(
            angle: targetRotation,
            axis: SIMD3<Float>(1, 0, 0)
        )
    }

    func counterStateDidChange(
        _ equipment: any Equipment,
        state: CounterState,
        in game: TabletopGame
    ) {
        guard let entity = entity(for: equipment, in: game) else { return }

        if let textEntity = entity.findEntity(named: "counter-label") as? ModelEntity {
            // Update text mesh with new value
            updateTextMesh(textEntity, text: "\(state.value)")
        }
    }

    // MARK: - Animation helpers

    private func startRollingAnimation(entity: Entity) {
        // Implementation: spin/bounce the die entity
    }

    private func stopRollingAnimation(entity: Entity) {
        // Implementation: stop animation, settle
    }

    private func showFaceValue(entity: Entity, value: Int) {
        // Implementation: orient die to show face value
    }

    private func updateTextMesh(_ entity: ModelEntity, text: String) {
        // Implementation: regenerate text mesh
    }
}
```

---

## 12. Actions

### TabletopAction

Base protocol for all game actions.

```swift
public protocol TabletopAction: Sendable {
    var equipmentID: EquipmentIdentifier { get }
}
```

### MoveEquipmentAction

The most common action -- moves equipment or changes its state.

```swift
public struct MoveEquipmentAction: TabletopAction, Sendable {
    public var equipmentID: EquipmentIdentifier
    public var newState: BaseEquipmentState?
    public var newDieState: DieState?
    public var newCardState: CardState?
    public var newCounterState: CounterState?

    // Move / update base state
    public init(
        equipmentID: EquipmentIdentifier,
        newState: BaseEquipmentState
    )

    // Update die state
    public init(
        equipmentID: EquipmentIdentifier,
        newDieState: DieState
    )

    // Update card state
    public init(
        equipmentID: EquipmentIdentifier,
        newCardState: CardState
    )

    // Update counter state
    public init(
        equipmentID: EquipmentIdentifier,
        newCounterState: CounterState
    )

    // Combined update
    public init(
        equipmentID: EquipmentIdentifier,
        newState: BaseEquipmentState?,
        newDieState: DieState? = nil,
        newCardState: CardState? = nil,
        newCounterState: CounterState? = nil
    )
}
```

**Usage examples:**

```swift
// Move a pawn to a new position
var pawnState = game.state(forEquipment: pawnID)!
pawnState.pose.position = .init(x: 0.15, y: 0.25)
try await game.addAction(
    MoveEquipmentAction(equipmentID: pawnID, newState: pawnState)
)

// Roll a die
try await game.addAction(
    MoveEquipmentAction(
        equipmentID: dieID,
        newDieState: DieState(faceValue: Int.random(in: 1...6), isRolling: false)
    )
)

// Flip a card face-up
var card = game.cardState(forEquipment: cardID)!
card.faceUp = true
try await game.addAction(
    MoveEquipmentAction(equipmentID: cardID, newCardState: card)
)

// Increment a counter
var counter = game.counterState(forEquipment: counterID)!
counter.value = min(counter.value + 1, counter.maximumValue)
try await game.addAction(
    MoveEquipmentAction(equipmentID: counterID, newCounterState: counter)
)
```

### CustomAction (visionOS 26+)

**Availability:** visionOS 26.0+

Allows defining game-specific actions with custom payloads that are automatically networked.

```swift
@available(visionOS 26.0, *)
public struct CustomAction<Payload: Sendable & Codable>: TabletopAction, Sendable {
    public var equipmentID: EquipmentIdentifier
    public var payload: Payload

    public init(equipmentID: EquipmentIdentifier, payload: Payload)
}
```

**Defining and using custom actions:**

```swift
@available(visionOS 26.0, *)
struct PromotePawnPayload: Sendable, Codable {
    let newPieceType: ChessPieceType
    let promotedBySeat: TableSeatIdentifier
}

// Create and dispatch
let promoteAction = CustomAction(
    equipmentID: pawnID,
    payload: PromotePawnPayload(
        newPieceType: .queen,
        promotedBySeat: TableSeatIdentifier(0)
    )
)
try await game.addAction(promoteAction)
```

**Handling custom actions in Observer:**

```swift
@available(visionOS 26.0, *)
func actionWasConfirmed(
    _ action: TabletopAction,
    in game: TabletopGame
) async {
    if let promoteAction = action as? CustomAction<PromotePawnPayload> {
        let payload = promoteAction.payload
        print("Pawn promoted to \(payload.newPieceType) by seat \(payload.promotedBySeat.rawValue)")
        // Update custom equipment state, swap model, etc.
    }
}
```

---

## 13. Networking -- GroupActivities Integration

TabletopKit integrates with the GroupActivities framework for multiplayer networking. State synchronization, conflict resolution, and participant management are handled automatically.

### GroupActivity Definition

```swift
import GroupActivities

struct BoardGameActivity: GroupActivity {
    static let activityIdentifier = "com.example.boardgame.play"

    var metadata: GroupActivityMetadata {
        var meta = GroupActivityMetadata()
        meta.title = "Board Game"
        meta.type = .generic
        meta.preferredBroadcastOptions = .spatial
        return meta
    }
}
```

### Coordinating with a GroupSession

```swift
@MainActor
class GameCoordinator: ObservableObject {
    let game = TabletopGame()
    var groupSession: GroupSession<BoardGameActivity>?

    func startMultiplayer() async {
        // Activate the activity
        let activity = BoardGameActivity()
        let result = try? await activity.activate()

        // Listen for incoming sessions
        for await session in BoardGameActivity.sessions() {
            self.groupSession = session

            // Setup the game table and equipment
            try await game.setup(createTableSetup())

            // Connect to the group session for networking
            try await game.coordinateWithSession(session)

            // Start the game
            try await game.start()
        }
    }

    func stopMultiplayer() {
        groupSession?.end()
        groupSession = nil
    }
}
```

### State Sync Behavior

- **Automatic replication:** All equipment states, die states, card states, counter states, and custom states are automatically synchronized.
- **Conflict resolution:** TabletopKit uses last-writer-wins with ordering based on the action's timestamp. Conflicting moves to the same equipment are resolved deterministically.
- **Latency compensation:** Pending actions show locally before server confirmation. If rejected, the state rolls back.
- **Player join/leave:** New players receive the full current state on join. When a player leaves, their seat is released.

### Full Networking Example

```swift
@MainActor
class MultiplayerGameManager: ObservableObject {
    let game = TabletopGame()
    private var groupSession: GroupSession<BoardGameActivity>?
    private var tasks = Set<Task<Void, Never>>()

    func observeGroupSessions() {
        let task = Task {
            for await session in BoardGameActivity.sessions() {
                await configureSession(session)
            }
        }
        tasks.insert(task)
    }

    private func configureSession(
        _ session: GroupSession<BoardGameActivity>
    ) async {
        self.groupSession = session

        // Setup game
        let setup = createTableSetup()
        try? await game.setup(setup)

        // Connect networking
        try? await game.coordinateWithSession(session)

        // Join the session
        session.join()

        // Setup rendering, interactions, observers
        game.renderDelegate = GameRenderDelegate(rootEntity: rootEntity)
        game.addObserver(GameObserver())
        game.addInteraction(DragInteraction())

        // Start
        try? await game.start()

        // Claim an available seat
        if let availableSeat = findAvailableSeat() {
            try? await game.claimSeat(availableSeat)
        }

        // Listen for participant changes
        let participantTask = Task {
            for await participants in session.$activeParticipants.values {
                await handleParticipantChange(participants)
            }
        }
        tasks.insert(participantTask)
    }

    private func findAvailableSeat() -> TableSeatIdentifier? {
        for seatState in game.snapshot.seatStates {
            if !seatState.isOccupied {
                return seatState.seatID
            }
        }
        return nil
    }

    private func handleParticipantChange(
        _ participants: Set<Participant>
    ) async {
        print("Active participants: \(participants.count)")
    }
}
```

---

## 14. SwiftUI Integration

### .tabletopGame Modifier

The `.tabletopGame` modifier connects a `TabletopGame` instance to a RealityKit `RealityView` within a SwiftUI volumetric window.

```swift
extension View {
    public func tabletopGame(
        _ game: TabletopGame,
        in content: RealityViewContent
    ) -> some View
}
```

### Volumetric Window Setup

```swift
import SwiftUI
import RealityKit
import TabletopKit

@main
struct BoardGameApp: App {
    @StateObject private var gameManager = GameManager()

    var body: some Scene {
        WindowGroup {
            ContentView()
        }

        ImmersiveSpace(id: "game-space") {
            GameView()
                .environmentObject(gameManager)
        }
        .immersionStyle(selection: .constant(.mixed), in: .mixed)

        // Volumetric window for the tabletop
        WindowGroup(id: "game-table") {
            GameTableView()
                .environmentObject(gameManager)
        }
        .windowStyle(.volumetric)
        .defaultSize(width: 1.0, height: 0.1, depth: 0.8, in: .meters)
    }
}
```

### GameTableView with RealityView

```swift
struct GameTableView: View {
    @EnvironmentObject var gameManager: GameManager

    var body: some View {
        RealityView { content in
            // Load table entity from Reality Composer Pro
            guard let tableScene = try? await Entity(
                named: "GameTableScene",
                in: realityKitContentBundle
            ) else { return }

            content.add(tableScene)

            // Setup game with the loaded scene
            await gameManager.setupGame(
                tableEntity: tableScene,
                content: content
            )
        } update: { content in
            // React to state changes if needed
        }
        .tabletopGame(gameManager.game, in: content)
        .gesture(
            DragGesture()
                .targetedToAnyEntity()
        )
    }
}
```

### Complete GameManager

```swift
@MainActor
class GameManager: ObservableObject {
    let game = TabletopGame()
    private var renderDelegate: GameRenderDelegate?
    private var observer: GameObserver?
    private var interaction: DragInteraction?

    func setupGame(
        tableEntity: Entity,
        content: RealityViewContent
    ) async {
        // Create table
        let table = GameTable(entity: tableEntity)

        // Create seats
        let seats = createSeats()

        // Create equipment
        let equipment = await createEquipment()

        // Build setup
        let setup = TableSetup(
            tabletop: table,
            seats: seats,
            equipment: equipment
        )

        // Configure game
        try? await game.setup(setup)

        // Set render delegate
        let delegate = GameRenderDelegate(rootEntity: tableEntity)
        self.renderDelegate = delegate
        game.renderDelegate = delegate

        // Add observer
        let obs = GameObserver()
        self.observer = obs
        game.addObserver(obs)

        // Add interaction
        let drag = DragInteraction()
        self.interaction = drag
        game.addInteraction(drag)

        // Start
        try? await game.start()

        // Claim first available seat
        try? await game.claimSeat(TableSeatIdentifier(0))
    }

    private func createSeats() -> [PlayerSeat] {
        [
            PlayerSeat(id: TableSeatIdentifier(0), position: .init(x: 0, y: -0.3)),
            PlayerSeat(id: TableSeatIdentifier(1), position: .init(x: 0, y: 0.3)),
        ]
    }

    private func createEquipment() async -> [any Equipment] {
        // Load entities and create equipment
        var pieces: [any Equipment] = []

        // Add pawns
        for i in 0..<4 {
            let entity = ModelEntity(
                mesh: .generateCylinder(height: 0.03, radius: 0.01),
                materials: [SimpleMaterial(color: .red, isMetallic: false)]
            )
            let pawn = PlayerPawn(
                color: PawnColor(rawValue: i)!,
                entity: entity
            )
            pieces.append(pawn)
        }

        return pieces
    }
}
```

---

## 15. Complete Setup Example

A complete, compilable example that brings together all components.

```swift
import SwiftUI
import RealityKit
import TabletopKit
import GroupActivities

// MARK: - App Entry Point

@main
struct MyBoardGameApp: App {
    @StateObject private var coordinator = GameCoordinator()

    var body: some Scene {
        WindowGroup(id: "game-table") {
            BoardGameView()
                .environmentObject(coordinator)
        }
        .windowStyle(.volumetric)
        .defaultSize(width: 1.0, height: 0.15, depth: 0.8, in: .meters)
    }
}

// MARK: - Group Activity

struct MyBoardGameActivity: GroupActivity {
    static let activityIdentifier = "com.example.myboardgame"

    var metadata: GroupActivityMetadata {
        var meta = GroupActivityMetadata()
        meta.title = "My Board Game"
        meta.type = .generic
        return meta
    }
}

// MARK: - Table

struct MyGameTable: EntityTabletop {
    let id = UUID()
    let shape: TabletopShape = .rectangular(width: 0.7, height: 0.5)
    let entity: Entity

    init(entity: Entity) {
        self.entity = entity
    }
}

// MARK: - Equipment: Pawn

enum PawnColor: Int, Sendable, Codable {
    case red = 0, blue, green, yellow
}

struct Pawn: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity
    let color: PawnColor
    let startPosition: TableVisualState.Point2D

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(position: startPosition, rotation: .zero),
            boundingBox: .init(width: 0.025, height: 0.025),
            seatControl: .any
        )
    }

    init(color: PawnColor, startPosition: TableVisualState.Point2D, entity: Entity) {
        self.id = EquipmentIdentifier("pawn-\(color.rawValue)")
        self.color = color
        self.startPosition = startPosition
        self.entity = entity
    }
}

// MARK: - Equipment: Die

struct Die: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(position: .init(x: 0.25, y: 0.0), rotation: .zero),
            boundingBox: .init(width: 0.02, height: 0.02),
            seatControl: .any
        )
    }

    var initialDieState: DieState {
        DieState(faceValue: 1, isRolling: false)
    }

    init(entity: Entity) {
        self.id = EquipmentIdentifier("game-die")
        self.entity = entity
    }
}

// MARK: - Equipment: Card

struct Card: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity
    let value: Int

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(position: .init(x: -0.2, y: 0.0), rotation: .zero),
            boundingBox: .init(width: 0.063, height: 0.088),
            seatControl: .any,
            faceUp: false
        )
    }

    var initialCardState: CardState {
        CardState(faceUp: false, groupID: EquipmentIdentifier("draw-pile"))
    }

    init(value: Int, entity: Entity) {
        self.id = EquipmentIdentifier("card-\(value)")
        self.value = value
        self.entity = entity
    }
}

// MARK: - Equipment: Score Counter

struct Score: EntityEquipment {
    let id: EquipmentIdentifier
    let entity: Entity
    let seatIndex: Int

    var initialState: BaseEquipmentState {
        BaseEquipmentState(
            pose: .init(position: .init(x: -0.3, y: seatIndex == 0 ? -0.2 : 0.2), rotation: .zero),
            boundingBox: .init(width: 0.04, height: 0.03),
            seatControl: .restricted(to: [TableSeatIdentifier(seatIndex)])
        )
    }

    var initialCounterState: CounterState {
        CounterState(value: 0, minimumValue: 0, maximumValue: 50)
    }

    init(seatIndex: Int, entity: Entity) {
        self.id = EquipmentIdentifier("score-\(seatIndex)")
        self.seatIndex = seatIndex
        self.entity = entity
    }
}

// MARK: - Interaction

@MainActor
class BoardGameInteraction: TabletopInteraction {
    private var activeEquipment: EquipmentIdentifier?

    func update(context: TabletopInteractionContext) async {
        switch context.phase {
        case .began:
            activeEquipment = context.equipment

        case .changed:
            guard let eqID = activeEquipment,
                  let pos = context.tablePosition,
                  var state = context.game.state(forEquipment: eqID)
            else { return }

            state.pose.position = pos
            try? await context.game.addAction(
                MoveEquipmentAction(equipmentID: eqID, newState: state)
            )

        case .ended:
            guard let eqID = activeEquipment,
                  let pos = context.tablePosition,
                  var state = context.game.state(forEquipment: eqID)
            else { return }

            state.pose.position = pos
            try? await context.game.addAction(
                MoveEquipmentAction(equipmentID: eqID, newState: state)
            )
            activeEquipment = nil

        case .cancelled:
            activeEquipment = nil
        }
    }
}

// MARK: - Observer

@MainActor
class BoardGameObserver: TabletopGame.Observer {
    func actionIsPending(_ action: TabletopAction, in game: TabletopGame) async {
        // Preview pending action (e.g., ghost piece)
    }

    func actionWasConfirmed(_ action: TabletopAction, in game: TabletopGame) async {
        // React to confirmed action
        print("Action confirmed for equipment: \(action.equipmentID)")
    }

    func playerChangedSeats(
        player: Player,
        oldSeat: TableSeatIdentifier?,
        newSeat: TableSeatIdentifier?,
        in game: TabletopGame
    ) async {
        print("Player moved from seat \(String(describing: oldSeat)) to \(String(describing: newSeat))")
    }
}

// MARK: - Render Delegate

@MainActor
class BoardGameRenderDelegate: TabletopGame.RenderDelegate {
    let root: Entity

    init(root: Entity) {
        self.root = root
    }

    func entity(for equipment: any Equipment, in game: TabletopGame) -> Entity? {
        (equipment as? any EntityEquipment)?.entity
    }

    func equipmentStateDidChange(
        _ equipment: any Equipment,
        state: BaseEquipmentState,
        in game: TabletopGame
    ) {
        guard let entity = entity(for: equipment, in: game) else { return }
        entity.position = SIMD3<Float>(
            state.pose.position.x,
            0.005,
            -state.pose.position.y
        )
        entity.orientation = simd_quatf(
            angle: state.pose.rotation.radians,
            axis: [0, 1, 0]
        )
    }

    func dieStateDidChange(_ equipment: any Equipment, state: DieState, in game: TabletopGame) {
        // Animate die roll or show result
    }

    func cardStateDidChange(_ equipment: any Equipment, state: CardState, in game: TabletopGame) {
        guard let entity = entity(for: equipment, in: game) else { return }
        let flip: Float = state.faceUp ? 0 : .pi
        entity.orientation = simd_quatf(angle: flip, axis: [1, 0, 0])
    }

    func counterStateDidChange(_ equipment: any Equipment, state: CounterState, in game: TabletopGame) {
        // Update counter display
    }
}

// MARK: - Game Coordinator

@MainActor
class GameCoordinator: ObservableObject {
    let game = TabletopGame()
    private var renderDelegate: BoardGameRenderDelegate?
    private var observer: BoardGameObserver?
    private var interaction: BoardGameInteraction?
    private var sessionTask: Task<Void, Never>?

    func setupGame(rootEntity: Entity) async {
        // Table
        let tableEntity = ModelEntity(
            mesh: .generateBox(width: 0.7, height: 0.005, depth: 0.5, cornerRadius: 0.02),
            materials: [SimpleMaterial(color: .brown, isMetallic: false)]
        )
        rootEntity.addChild(tableEntity)
        let table = MyGameTable(entity: tableEntity)

        // Seats
        let seats = [
            PlayerSeat(
                id: TableSeatIdentifier(0),
                position: .init(x: 0, y: -0.3),
                rotation: .zero
            ),
            PlayerSeat(
                id: TableSeatIdentifier(1),
                position: .init(x: 0, y: 0.3),
                rotation: Angle2D(degrees: 180)
            ),
        ]

        // Equipment
        var allEquipment: [any Equipment] = []

        // Pawns
        let pawnPositions: [(PawnColor, Float, Float)] = [
            (.red, -0.1, -0.15),
            (.blue, 0.1, -0.15),
            (.green, -0.1, 0.15),
            (.yellow, 0.1, 0.15),
        ]
        let pawnColors: [UIColor] = [.red, .blue, .green, .yellow]
        for (i, (color, x, y)) in pawnPositions.enumerated() {
            let entity = ModelEntity(
                mesh: .generateCylinder(height: 0.03, radius: 0.012),
                materials: [SimpleMaterial(color: pawnColors[i], isMetallic: false)]
            )
            rootEntity.addChild(entity)
            allEquipment.append(
                Pawn(color: color, startPosition: .init(x: x, y: y), entity: entity)
            )
        }

        // Die
        let dieEntity = ModelEntity(
            mesh: .generateBox(size: 0.02, cornerRadius: 0.002),
            materials: [SimpleMaterial(color: .white, isMetallic: false)]
        )
        rootEntity.addChild(dieEntity)
        allEquipment.append(Die(entity: dieEntity))

        // Cards
        for i in 1...5 {
            let cardEntity = ModelEntity(
                mesh: .generateBox(width: 0.063, height: 0.001, depth: 0.088),
                materials: [SimpleMaterial(color: .systemIndigo, isMetallic: false)]
            )
            rootEntity.addChild(cardEntity)
            allEquipment.append(Card(value: i, entity: cardEntity))
        }

        // Score counters
        for seatIdx in 0..<2 {
            let counterEntity = ModelEntity(
                mesh: .generateBox(width: 0.04, height: 0.005, depth: 0.03),
                materials: [SimpleMaterial(color: .darkGray, isMetallic: false)]
            )
            rootEntity.addChild(counterEntity)
            allEquipment.append(Score(seatIndex: seatIdx, entity: counterEntity))
        }

        // Setup
        let setup = TableSetup(
            tabletop: table,
            seats: seats,
            equipment: allEquipment
        )

        try? await game.setup(setup)

        // Render delegate
        let rd = BoardGameRenderDelegate(root: rootEntity)
        self.renderDelegate = rd
        game.renderDelegate = rd

        // Observer
        let obs = BoardGameObserver()
        self.observer = obs
        game.addObserver(obs)

        // Interaction
        let inter = BoardGameInteraction()
        self.interaction = inter
        game.addInteraction(inter)

        // Start game
        try? await game.start()

        // Claim seat
        try? await game.claimSeat(TableSeatIdentifier(0))
    }

    func startMultiplayer() {
        sessionTask = Task {
            for await session in MyBoardGameActivity.sessions() {
                try? await game.coordinateWithSession(session)
                session.join()
            }
        }
    }

    func stopMultiplayer() {
        sessionTask?.cancel()
        sessionTask = nil
    }
}

// MARK: - SwiftUI View

struct BoardGameView: View {
    @EnvironmentObject var coordinator: GameCoordinator

    var body: some View {
        RealityView { content in
            let root = Entity()
            content.add(root)
            await coordinator.setupGame(rootEntity: root)
        }
        .tabletopGame(coordinator.game, in: content)
        .gesture(
            DragGesture()
                .targetedToAnyEntity()
        )
        .task {
            coordinator.startMultiplayer()
        }
    }
}
```

---

## 14. visionOS 26 TabletopKit Updates -- WWDC25-317

Source: [What's new in visionOS 26](https://developer.apple.com/videos/play/wwdc2025/317/)

### 14.1 CustomEquipmentState

Add your own data fields to game pieces (Equipment). Custom state is **automatically networked** for seamless synchronization across participants.

```swift
// Define custom state for equipment
struct MyPieceState: CustomEquipmentState {
    var health: Int
    var color: Color
    var ownerID: Player.ID?
}
```

### 14.2 CustomActions

Define your own actions to trigger throughout play. Custom actions are **networked effortlessly** -- ownership changes, dynamic color updates, score tracking, etc.

```swift
// Define a custom action
struct ChangeOwnerAction: CustomAction {
    var equipmentID: EquipmentIdentifier
    var newOwner: Player.ID
}
```

**Sample code:** See the **TabletopKit Mini-Game** sample project for complete implementation patterns.

---
