# Brain Blocks implementation plan

The milestones below are ordered dependencies. Resolve remaining gameplay **OPEN DECISION** items in `game-rules.md` before implementing any behavior that depends on them. Finalized rules, shape definitions, generation weights, and Refresh behavior require explicit approval to change.

## 1. Project foundation

- Replace starter identity and establish the app shell and visual baseline.
- Use the finalized MVP rules and shape catalog/generation configuration; exact drag alignment and preview behavior remain open until decided.
- Set up the proposed separation between UI, engine, and persistence without adding unnecessary packages.

**Acceptance criteria**

- The app identifies itself as Brain Blocks and launches on the Android target.
- The agreed rules and architecture are reflected in documentation and code boundaries.
- Flutter presentation code has no game-rule implementation embedded in widgets.
- No network, account, advertising, or monetization dependency is introduced.

## 2. Game engine and unit tests

- Implement board, shape, placement, and game-state models in pure Dart.
- Implement placement validation, simultaneous line clearing, deterministic scoring, weighted unique shape generation, Refresh, shape availability, and game-over detection using finalized rules.
- Test all legal and illegal placement cases, including boundaries and overlaps, and verify invalid moves do not mutate state.
- Test multiple simultaneous row and column clears, including intersections, and scoring when multiple lines clear.
- Test all 20 shape definitions for occupied-cell count, connectivity, dimensions, and unique IDs.
- Test weighted generation category/shape selection and uniqueness, using injected fixed randomness or test sequences.
- Test Refresh with three, two, and one remaining shapes; verify board and scores do not change and refreshed shapes are not returned immediately.
- Test game-over handling before and after Refresh, including inability to use Refresh twice or with an empty tray.
- Test game-over detection with shapes remaining and after normal generation of a new tray when the previous tray empties.

**Acceptance criteria**

- Engine rule code can be exercised without rendering Flutter widgets.
- Tests cover every agreed rule and important edge cases, including placements, simultaneous clearing/intersections, multi-line scoring, the full catalog, weighted unique generation, Refresh transitions, and normal and Refresh game-over paths.
- State transitions are deterministic for fixed inputs.

## 3. Gameplay UI

- Build the 8 × 8 board and display the three available shapes.
- Implement drag-and-drop placement and clear feedback for valid/invalid actions.
- Connect widgets to the engine through a small application controller.
- Add widget tests for rendering, drag-and-drop interactions, and core interaction flows.

**Acceptance criteria**

- The player can place available shapes according to the finalized interaction rules.
- Invalid moves do not mutate game state.
- Rows and columns clear and the UI reflects engine state correctly.
- Widget tests verify representative gameplay, drag-and-drop, and game-over presentation.

## 4. Score and local persistence

- Display current and best scores.
- Persist best score locally and update it when a run exceeds it.
- Handle first launch and unreadable stored data by safely falling back to zero.
- Test restart confirmation flow and preservation of best score.

**Acceptance criteria**

- Best score survives app restart on the same device.
- Restart confirmation prevents accidental loss of an active game; confirmed restart resets board/current score and preserves best score.
- No cloud or network service is involved.
- Persistence behavior is tested at its boundary and does not leak into game rules.

## 5. Polish, sound and animations

- Refine layout, visual feedback, accessibility, and responsive behavior for Android devices.
- Add sound and animations only if desired, with controls and lifecycle behavior decided as needed.

**Acceptance criteria**

- Gameplay feedback is clear for placement, line clearing, scoring, and game over.
- Motion and sound remain usable and do not obscure or block gameplay.
- Optional effects can be disabled or omitted without changing game rules.

## 6. Device testing and release preparation

- Exercise the complete game on representative Android devices and screen sizes.
- Check app lifecycle, local persistence, performance, and release configuration.
- Prepare store assets and release metadata when the release scope is known.

**Acceptance criteria**

- A release build launches and supports a full offline game session on target Android devices.
- Best score remains available after closing and reopening the app.
- No network access is required for core gameplay.
- Release configuration and listing materials are reviewed before publishing.
