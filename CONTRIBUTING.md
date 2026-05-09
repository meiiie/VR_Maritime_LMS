# Contributing

Thank you for helping build VR Maritime LMS. The project is still early, so disciplined changes matter more than speed.

## Development Flow

1. Create an issue for meaningful work.
2. Branch from `main`.
3. Keep each pull request focused on one user-facing outcome.
4. Include screenshots or short clips for scene, camera, hand, UI, and asset changes.
5. Update docs when controls, scene layout, licensing, or architecture changes.
6. Ask for review before merge.

## Pull Request Quality Bar

A PR should answer:

- What changed?
- Why does it matter for maritime VR training?
- How was it tested in Unity?
- What risk remains?
- Which third-party assets or generated assets were added?

## Unity Rules

- Keep `main` openable in Unity.
- Do not commit `Library/`, `Logs/`, `UserSettings/`, `.mcp.json`, `.codex/`, `.claude/`, or generated IDE files.
- Keep Unity `.meta` files with their assets.
- Prefer additive scene changes over large destructive rewrites.
- For major scene reorganizations, add a dry-run editor tool or a report first.

## Interaction Rules

- Desktop simulation must remain usable without a headset.
- Real headset input must not break desktop testability.
- Hand, body, and object interactions should respect physical plausibility unless a lesson explicitly uses assisted "magic hand" training behavior.
- Any non-physical affordance must be visible and documented as an intentional training abstraction.

## Asset Rules

- Record every asset source in `THIRD_PARTY_NOTICES.md`.
- Prefer original, permissively licensed, or internally authored assets.
- Avoid importing large packages when a small extracted asset is enough.
- Use Git LFS for binary media and models.

## Commit Style

Use short imperative commit messages:

```text
Add EOT lesson objective
Fix right-hand telegraph grip pose
Document asset provenance workflow
```

## Local Checks

Before opening a PR:

```powershell
git status --short
git lfs ls-files
```

Then open Unity, load `Assets/Project/Scenes/MaritimeBridgeLMS.unity`, and verify that the scene imports without compile errors.
