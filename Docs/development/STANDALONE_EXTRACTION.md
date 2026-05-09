# Standalone Extraction Notes

This repository was extracted from the prototype fork `meiiie/VR_LMS`, which itself was based on the Meta/Oculus FirstHand sample.

## Extraction Strategy

The first standalone pass keeps the project openable and reviewable rather than aggressively deleting every inherited dependency. It copies:

- `MaritimeBridgeLMS.unity`
- Direct scene GUID dependencies.
- Maritime scripts, models, materials, editor tools, and lesson code.
- Desktop mock VR hand simulation.
- Required Unity `ProjectSettings`.
- Required packages and local package workarounds.
- Documentation and attribution files.

The full FirstHand sample content is not copied wholesale.

## Why Not Clean Everything Immediately?

Unity scenes depend on GUIDs. Removing a model, animation, material, script, or package before Unity dependency validation can silently create missing references. This repository therefore starts as a safe standalone bootstrap. Pruning should happen in small pull requests with Unity verification.

## Next Pruning Targets

- Unused generated materials.
- Legacy prototype prefabs superseded by maritime FBX models.
- Local package copies that can safely return to registry dependencies.
- Any inherited sample asset not referenced by `MaritimeBridgeLMS.unity`.

## Verification After Each Prune

- Fresh clone imports.
- `MaritimeBridgeLMS.unity` opens.
- Console has no missing scripts or compile errors.
- Play Mode starts.
- Camera, hands, EOT, helm, compass, and lesson HUD are visible or intentionally hidden.
