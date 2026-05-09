# Development Workflow

## Branching

```text
main
feature/<short-topic>
fix/<short-topic>
docs/<short-topic>
asset/<short-topic>
```

## Pull Request Checklist

- The Unity scene opens.
- The changed behavior is described.
- Screenshots or clips are attached for visual changes.
- New assets are listed in `THIRD_PARTY_NOTICES.md`.
- Generated assets include the prompt or tool note.
- No secrets or local state are committed.

## Code Review Focus

Reviewers should prioritize:

- Runtime regressions.
- Missing references or broken scene GUIDs.
- Unclear asset licensing.
- Performance risks in Play Mode.
- Interaction behavior that violates the training intent.

## Scene Change Policy

Scene changes should be small and named. When large reorganization is required, add a report or dry-run tool first so reviewers can see the intent.

## Asset Intake Policy

Prefer this order:

1. Internally authored assets.
2. Permissively licensed assets with clear redistribution rights.
3. Generated assets with prompt records.
4. Temporary placeholders clearly marked for replacement.

Never merge an asset whose license is unknown.
