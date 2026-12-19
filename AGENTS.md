# Instructions for AI coding agents

- Follow the conventions already present in this repository.
- Read the relevant project documentation before implementing any feature, especially `docs/game-rules.md` and `docs/architecture.md`.
- Do not change finalized game rules, shape definitions, generation weights, or Refresh behavior without explicit user approval; raise a clarification if a change is needed.
- Prefer simple, maintainable solutions.
- Keep game rules and state transitions independent of Flutter widgets.
- Limit changes to the files needed for the requested task; never modify unrelated files.
- Write unit tests for game logic and cover relevant UI behavior with widget tests.
- Do not add dependencies without explaining why they are needed. Do not introduce Flame or a third-party state-management package without justification.
- After relevant application changes, run `dart format`, `flutter analyze`, and `flutter test`.
- Never commit or push changes without explicit user approval.
- Do not overwrite or delete existing work.
- Ask for clarification when requirements are ambiguous; document unresolved product choices as open decisions rather than inventing rules.

Project-specific product and architecture decisions are documented in `docs/game-rules.md` and `docs/architecture.md`.
