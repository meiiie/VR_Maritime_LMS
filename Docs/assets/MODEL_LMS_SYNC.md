# model_lms Asset Sync Workflow

`model_lms` is the source art and asset-library repository for this Unity
project:

<https://github.com/meiiie/model_lms>

It should not be merged wholesale into this Unity repository. The Unity project
should only receive runtime-ready, versioned assets that have passed import,
performance, and provenance checks.

## Repository Roles

| Repository | Role | Should contain |
| --- | --- | --- |
| `model_lms` | Source asset library | `.blend`, `.glb`, `.fbx`, renders, references, asset documentation, design-intent media |
| `VR_Maritime_LMS` | Unity runtime project | selected `.fbx`, materials, prefabs, scripts, scenes, Unity `.meta` files, optimized lesson assets |

## Why We Keep Them Separate

- Unity imports source-art folders slowly when they include many renders, source
  files, and marketing videos.
- Designers need editable `.blend` files, while the runtime team needs stable
  Unity GUIDs and scene references.
- Pull requests are easier to review when model changes and gameplay changes are
  not bundled together.
- Runtime builds should not carry unused source files or high-resolution preview
  media.

## Approved Sync Path

1. Update or create the source model in `model_lms`.
2. Export a versioned runtime asset, usually `.fbx` for Unity-native import.
3. Record source, author, license/provenance, export settings, and intended use
   in the relevant `model_lms` README.
4. Copy only the approved runtime asset into:

   ```text
   Assets/Project/Maritime/Models/<Equipment>/
   ```

5. Let Unity generate or update `.meta` files, then keep those `.meta` files in
   this repository.
6. Build or update prefabs/materials inside Unity.
7. Update:

   - `THIRD_PARTY_NOTICES.md`
   - `Docs/legal/LICENSE_AUDIT.md`
   - the equipment README if behavior or scale changed

8. Profile the scene if the asset is visible during Play Mode.

## Runtime Import Defaults

Use these defaults unless a model-specific note says otherwise:

| Setting | Default |
| --- | --- |
| Format | FBX for Unity runtime, GLB only when explicitly needed |
| Scale | 1 Unity unit = 1 meter |
| Mesh compression | Medium after visual inspection |
| Read/Write Enabled | Off unless runtime mesh access is required |
| Import materials | Extract and convert to Unity materials |
| Colliders | Use simple colliders; avoid mesh colliders for interactable controls |
| LOD | Required for large bridge, hull, and exterior assets |
| Git LFS | Required for binary model, image, audio, and animation files |

## Do Not Import

Do not copy these from `model_lms` into the Unity runtime repo unless there is a
specific approved reason:

- `.blend` source files
- render preview folders
- marketing videos
- reference screenshots
- archived source versions
- full showcase scenes intended only for design review

## Current Linked Asset Library

- Source library: <https://github.com/meiiie/model_lms>
- Unity runtime repository: <https://github.com/meiiie/VR_Maritime_LMS>
- Current status: asset provenance and redistribution rights are under audit.

Until the audit is complete, treat `model_lms` as a project source library for
this training prototype rather than a general-purpose public asset pack.
