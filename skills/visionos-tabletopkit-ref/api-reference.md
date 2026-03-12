# API Reference

## 16. Typical Dimensions Reference Table

All values in **meters**. These are practical starting points for common tabletop game components.

| Component              | Width   | Height/Depth | Notes                                      |
|------------------------|---------|--------------|---------------------------------------------|
| Table (rectangular)    | 0.60-1.00 | 0.40-0.80  | Board game table surface                    |
| Table (round)          | radius 0.30-0.60 | --   | Card game / poker table                     |
| Playing card           | 0.063   | 0.088        | Standard poker size (63mm x 88mm)           |
| Bridge card            | 0.057   | 0.088        | Bridge size (57mm x 88mm)                   |
| Tarot card             | 0.070   | 0.120        | Standard tarot (70mm x 120mm)               |
| Standard die (d6)      | 0.016   | 0.016        | 16mm cube                                   |
| Large die              | 0.020   | 0.020        | 20mm cube                                   |
| Pawn / meeple          | 0.020-0.030 | 0.020-0.030 | Small game piece                          |
| Chess piece (pawn)     | 0.025   | 0.025        | Standard chess pawn footprint               |
| Chess piece (king)     | 0.030   | 0.030        | Standard chess king footprint               |
| Poker chip             | 0.040   | 0.040        | Standard 40mm diameter                      |
| Game board tile        | 0.050-0.080 | 0.050-0.080 | Catan-style hex or square tile            |
| Score marker           | 0.015   | 0.015        | Small tracking token                        |
| Seat distance from center | 0.25-0.50 | --       | PlayerSeat position magnitude               |
| Table surface height   | 0.005-0.010 | --         | Thickness of the table entity               |
| Equipment hover height | 0.005-0.015 | --         | Y position above table for 3D entities      |

**Coordinate reminders:**
- Table center is `(0, 0)`.
- `x` positive = right, `y` positive = away from seat 0 (forward).
- 3D mapping: table `x` -> entity `x`, table `y` -> entity `-z`, entity `y` is height above table.
- 1 meter = 100 centimeters. A 0.063m card is 6.3cm wide.
