# Unity Setup

## Required Tools

- Unity 6, tested around `6000.4.x`.
- Git.
- Git LFS.
- Unity Hub.

## Clone

```powershell
git lfs install
git clone https://github.com/meiiie/VR_Maritime_LMS.git
```

## Open Project

Open the repository root in Unity Hub.

Scene entry point:

```text
Assets/Project/Scenes/MaritimeBridgeLMS.unity
```

## First Import

First import can take several minutes because Unity restores packages and imports FBX assets. Wait for compilation to finish before pressing Play.

## Expected Editor Warnings

During development, Unity may warn if Oculus runtime or a Quest headset is not attached. Desktop simulation should still be usable. Treat C# compile errors and missing script references as blockers.

## Local Files To Avoid

Do not commit:

- `Library/`
- `Logs/`
- `UserSettings/`
- `.mcp.json`
- `.codex/`
- `.claude/`
- generated `.csproj` and `.sln` files

## Verification Checklist

- `MaritimeBridgeLMS.unity` opens.
- Console has no C# compile errors.
- Play Mode starts.
- Both hands are visible or intentionally hidden by selection state.
- Engine Order Telegraph is visible from the camera.
- Briefing or lesson UI appears.
- Mouse/keyboard selection works: `1`, `2`, `3`.
