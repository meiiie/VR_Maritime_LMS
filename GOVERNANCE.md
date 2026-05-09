# Governance

VR Maritime LMS is maintained as a research and training prototype. The goal is to keep the project easy for a small team to extend without losing engineering discipline.

## Roles

- **Maintainer:** owns repository settings, releases, merge policy, and license hygiene.
- **Contributor:** opens focused pull requests and keeps documentation current.
- **Reviewer:** checks behavior, Unity import safety, training logic, and asset provenance.

## Decision Rules

- Keep `main` stable and openable.
- Prefer small, reversible changes.
- Preserve desktop simulation as the fastest feedback loop.
- Treat real VR support as a second input adapter, not a separate game.
- Do not add assets whose license is unclear.

## Merge Policy

Pull requests should be reviewed before merge. Emergency fixes may be merged by a maintainer, then documented immediately.

## Release Policy

Prototype releases should include:

- Unity version.
- Scene entry point.
- Known limitations.
- Tested controls.
- Asset and license changes.
