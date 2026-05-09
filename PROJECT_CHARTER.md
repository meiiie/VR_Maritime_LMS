# Project Charter

## Mission

Build a credible VR maritime bridge learning simulator that can be developed and tested rapidly on desktop, then adapted to real VR hardware without rewriting lesson logic.

## Target Learners

- Maritime students.
- Bridge resource management trainees.
- Developers prototyping maritime simulation workflows.

## Product Principles

- Training clarity over visual spectacle.
- Physical plausibility by default.
- Desktop-first iteration, headset-ready architecture.
- Asset provenance is part of engineering quality.
- Every interaction should teach or measure something.

## Near-Term Milestones

1. Stabilize the standalone Unity project.
2. Verify `MaritimeBridgeLMS.unity` imports without compile errors.
3. Re-check camera, hands, and telegraph interaction after the standalone split.
4. Prune any remaining FirstHand sample content not required by the maritime scene.
5. Add Play Mode tests for core lesson state transitions.
