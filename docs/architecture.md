# Brain Blocks architecture

## Design goals

- Target Android first, using Flutter and Dart.
- Keep the game engine pure Dart so rules can be tested without Flutter or a device.
- Keep the initial application offline with local persistence only; no backend, accounts, cloud services, or network dependency.
- Start with Flutter's built-in state and rendering tools. Add Flame or a third-party state-management package only if a concrete need justifies it.

## Layers

### Flutter presentation

Flutter widgets render the board, available shapes, score, best score, and game-over/restart controls. Drag-and-drop gestures become placement intents sent to the application layer; widgets render engine results and do not implement placement, clearing, scoring, or game-over rules. Exact drag alignment and preview behavior remain open in `game-rules.md`.

### Application coordination

A lightweight controller/view model (using Flutter/Dart primitives initially) receives UI intents, invokes the game engine, and exposes updated state to widgets. It coordinates restart confirmation in the UI flow and persistence at the application boundary when best score changes.

### Pure Dart game engine

The pure Dart engine owns deterministic rule operations: validating placements, applying a placement, clearing all completed rows and columns simultaneously (counting intersections once as cleared cells), calculating the fixed MVP score, checking available placements, and detecting game over. If the tray empties after placement, the next tray is generated before game-over detection. The finalized shape catalog and weighted generation configuration are data definitions, separate from engine algorithms. Each shape's initial selection weight is its category probability divided by the number of shapes in that category; the documented individual probabilities therefore describe the first selection from the full catalog. A deterministic weighted generator selects from the current eligible pool, removes each selected shape, and normalizes remaining weights before the next selection. It accepts injected randomness or a test sequence and generates up to three unique shapes for a tray. The engine also owns Refresh eligibility and its state transition: exclude every ID of the shapes being replaced from the selection pool, then continue weighted sampling without replacement until the required number of unique replacements is selected, and check whether replacements can fit.

### Models and state

Keep value models for board coordinates, cells, shapes, placements, score, and the current game state separate from widgets. The state should contain the board, current available shapes, current score, best score as supplied by the application layer, whether the game is over, and Refresh availability/usage. Exact model APIs can be chosen during implementation.

### Presentation configuration

Shape colours are presentation-only theme configuration keyed by stable shape ID. The same shape ID always maps to the same colour. Colour does not enter engine rules, scoring, placement, or generation.

### Local persistence

Define a small Dart-facing best-score repository interface. A local implementation stores the best score on the device and returns zero when data is missing or unreadable. Keep storage serialization and plugin details out of the game engine, and do not introduce a storage dependency until implementation selects and justifies one.

## Proposed folder structure

```text
lib/
  main.dart
  app/
    brain_blocks_app.dart       # App shell, theme, top-level composition
  game/
    models/                     # Board, shape, placement, and game-state values
    engine/                     # Pure Dart rules and deterministic transitions
  features/
    gameplay/                   # Screen, board/shape widgets, controller
  data/
    best_score_repository.dart  # Persistence contract and local implementation
test/
  game/                         # Pure Dart game-rule unit tests
  features/                     # Flutter widget tests for presentation/interaction
  data/                         # Repository tests where practical
```

This is a proposed structure, not a requirement to create all directories up front. Keep the first implementation small and introduce files when they have a clear responsibility.

## Testing boundaries

- **Game unit tests:** Exercise legal and illegal placement, line clearing, scoring, available-placement checks, and game-over transitions without `flutter_test` where practical.
- **Widget tests:** Verify that the UI renders state, translates interactions into intents, and reflects state changes. Avoid duplicating engine rule coverage in widget tests.
- **Persistence tests:** Verify best-score read/write behavior at the repository boundary, using a controllable local store or test double.
- Keep rules deterministic in tests; inject shape generation or randomness rather than depending on ambient randomness.
