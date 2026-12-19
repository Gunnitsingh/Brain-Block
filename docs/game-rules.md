# Brain Blocks game rules

This document records finalized rules and identifies details that still need a product decision. Unknown behavior must not be inferred as a settled rule during implementation.

## Board

- The board is an 8 × 8 grid.
- Each cell is either **empty** or **occupied** by a placed block.
- A new game starts with an empty board.

## Shapes

- The player is offered up to 3 shapes at a time.
- A shape consists of block cells arranged in a pattern and is placed as a complete piece.
- Shapes cannot be rotated or flipped.
- Each shape has a stable unique ID and a fixed layout. Catalog entries are data/configuration, not shape-specific branches spread across engine methods.
- Shape generation is independent of UI widgets and must be deterministic when given an injected random source or test sequence.

### Shape catalog

`X` is an occupied cell and `.` is an empty position in the bounding box. Layout rows are separated by `/`. The entries below are connected, fixed-orientation shapes; rotation and reflection are not permitted.

| ID | Name | Layout | Occupied cells | Bounding dimensions (width × height) |
|---|---|---|---:|---:|
| S01 | Single | `X` | 1 | 1 × 1 |
| S02 | Domino | `XX` | 2 | 2 × 1 |
| S03 | Straight 3 | `XXX` | 3 | 3 × 1 |
| S04 | L3 | `XX / X.` | 3 | 2 × 2 |
| S05 | I4 | `XXXX` | 4 | 4 × 1 |
| S06 | O4 | `XX / XX` | 4 | 2 × 2 |
| S07 | T4 | `XXX / .X.` | 4 | 3 × 2 |
| S08 | L4 | `X. / X. / XX` | 4 | 2 × 3 |
| S09 | J4 | `.X / .X / XX` | 4 | 2 × 3 |
| S10 | S4 | `.XX / XX.` | 4 | 3 × 2 |
| S11 | Z4 | `XX. / .XX` | 4 | 3 × 2 |
| S12 | F5 | `.XX / XX. / .X.` | 5 | 3 × 3 |
| S13 | I5 | `XXXXX` | 5 | 5 × 1 |
| S14 | L5 | `X. / X. / X. / XX` | 5 | 2 × 4 |
| S15 | P5 | `XX / XX / X.` | 5 | 2 × 3 |
| S16 | T5 | `XXX / .X. / .X.` | 5 | 3 × 3 |
| S17 | U5 | `X.X / XXX` | 5 | 3 × 2 |
| S18 | V5 | `X. / X. / XXX` | 5 | 3 × 3 |
| S19 | W5 | `X.. / XX. / .XX` | 5 | 3 × 3 |
| S20 | X5 | `.X. / XXX / .X.` | 5 | 3 × 3 |

### Generation and colour

Choose a block-count category, then choose uniformly among shapes in that category. These initial category weights imply the listed individual probabilities; weights are balancing values and may be tuned after play-testing.

| Category | Total probability | Shapes | Individual probability |
|---|---:|---|---:|
| 1–2 blocks | 20% | S01, S02 | 10% each |
| 3 blocks | 25% | S03, S04 | 12.5% each |
| 4 blocks | 35% | S05–S11 | 5% each |
| 5 blocks | 20% | S12–S20 | approximately 2.22% each |

The listed individual probabilities describe the first selection from the full catalog. For each shape, its initial selection weight is its category probability divided by the number of shapes in that category. Subsequent selections use the remaining shapes' weights normalized across the eligible pool. After selecting a shape, remove it from that pool, then normalize the remaining weights before the next selection. Continue weighted sampling without replacement to generate a tray of up to three unique shapes. A normal refill generates three unique shapes after the tray has been fully used. Inject randomness (or a test sequence) so generation is deterministic in tests. Keep generation configuration separate from game-engine algorithms.

Each shape ID has one consistently assigned colour, so the same shape always uses the same colour. Use a coordinated palette with sufficient contrast and accessibility considerations. Colour is cosmetic and has no effect on rules, placement, scoring, or generation. Keep the colour mapping in presentation/theme configuration, outside the game engine.

## Selecting and placing shapes

- The player chooses one of the currently available shapes and places it on the board.
- The interaction is drag and drop.
- A legal placement covers only in-bounds cells that are all empty.
- A placement is illegal if any shape cell would be outside the board or overlap an occupied cell. An illegal placement leaves the board and available shapes unchanged.
- After a successful placement, that shape is removed from the tray.

**OPEN DECISION:** Define exact drag alignment to board cells, whether/how a placement preview appears, and how the UI communicates an invalid placement.

## Clearing rows and columns

- After each legal placement, identify every completely occupied row and column and clear them simultaneously.
- Every cell in a completed row or column becomes empty. A cell at an intersection of completed rows and columns is cleared once.
- Clearing is never sequential.

There are no remaining line-clearing behavior decisions for the MVP.

## Scoring

- Placement score equals the number of blocks in the successfully placed shape (1 point per block).
- Line-clear score is 10 points per completed row plus 10 points per completed column.
- All applicable row and column points are awarded when one placement completes multiple lines.
- Total awarded points = placement score + line-clear score.
- The MVP has no combo multipliers or bonuses.

There are no remaining scoring formula decisions for the MVP.

## Best score

- The best score is stored locally on the device.
- It is updated when the current score exceeds the stored best score.
- Missing or unreadable stored data safely falls back to a best score of zero.
- Best score is device-local; there are no accounts or cloud synchronization.

There are no remaining best-score behavior decisions for the MVP.

## Game over

- After a successful placement and line clearing, if shapes remain in the tray, check whether at least one remaining shape can legally fit somewhere on the board. If none can fit, the game is over.
- If the tray is empty, generate the next three unique shapes first, then check whether at least one can fit. If none can fit, the game is over.
- If no remaining shape can fit and Refresh is unused, offer Refresh before declaring game over. After Refresh, check whether at least one replacement shape can fit; if none can fit, the game is over.

### Refresh power-up

- Each game has one Refresh use.
- Refresh replaces only shapes currently remaining in the tray: two remaining shapes produce two replacements, and one remaining shape produces one replacement.
- The board, current score, and best score do not change.
- Exclude all IDs of the shapes being replaced from the replacement selection pool. Continue weighted sampling without replacement from the eligible pool until the required number of unique replacements is selected.
- Refresh is unavailable after it has been used and cannot be used when the tray is empty.
- Refresh eligibility and its state transition belong to the pure Dart game engine, not UI widgets.
- After the replacement set is generated, check whether at least one can fit. If none can fit, the game is over.

There is no other discard or skip mechanic. Normal tray refill remains: after all shapes in a tray are used, generate a fresh set of three unique shapes before checking for game over.

There are no remaining game-over behavior decisions for the MVP.

## Restart

- Restarting begins a new game with an empty board and a fresh set of 3 shapes.
- The current score resets to zero.
- Best score persists locally across restarts.
- The player must confirm before restarting an active game and discarding its state.

There are no remaining restart behavior decisions for the MVP.
