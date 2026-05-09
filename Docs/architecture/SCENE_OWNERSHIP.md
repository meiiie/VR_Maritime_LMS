# Scene Ownership

## Main Scene

```text
Assets/Project/Scenes/MaritimeBridgeLMS.unity
```

This is the product scene for current development.

## Ownership Map

| Area | Owner path | Review focus |
| --- | --- | --- |
| Desktop VR hands | `Assets/Project/Scripts/DesktopMockVR` | Input mapping, hand pose, physical plausibility |
| Maritime equipment | `Assets/Project/Scripts/Maritime` | Domain correctness, equipment state |
| Lesson logic | `Assets/Project/Scripts/Maritime/Lessons` | Objectives, scoring, learner flow |
| Scene diagnostics | `Assets/Project/Editor/Maritime` | Safe editor automation, dry-run reports |
| Imported models | `Assets/Project/Maritime/Models` | Scale, orientation, provenance |
| Materials | `Assets/Project/Materials` | Performance, readability, visual consistency |

## Rule

If a GameObject matters to a learner, it needs a clear owner: either a domain component, a lesson objective, or a documented visual role.
