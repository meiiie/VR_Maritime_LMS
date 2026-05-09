# VR Maritime LMS

![VR Maritime LMS hero](Media/brand/maritime-vr-hero.png)

VR Maritime LMS is a Unity 6 training prototype for maritime bridge operations. It focuses on desktop-first VR simulation so the team can build, test, and review interaction design with mouse and keyboard before moving the same lesson logic toward real headset input.

[![Repo hygiene](https://github.com/meiiie/VR_Maritime_LMS/actions/workflows/repo-hygiene.yml/badge.svg)](https://github.com/meiiie/VR_Maritime_LMS/actions/workflows/repo-hygiene.yml)

## Current Scope

- First-person bridge familiarization lesson.
- Engine Order Telegraph, helm, compass, radar, ECDIS, AIS, and VHF training objects.
- Desktop mock VR hands with left/right/both-hand selection.
- Lesson state machine, objectives, debrief UI, diagnostics, and editor scaffolding tools.
- Standalone bootstrap extracted from the Oculus FirstHand prototype work, with attribution preserved.

## Open In Unity

1. Install Unity `6000.4.x` or newer in the Unity 6 line.
2. Clone this repository with Git LFS enabled:

   ```powershell
   git lfs install
   git clone https://github.com/meiiie/VR_Maritime_LMS.git
   ```

3. Open the repository folder in Unity Hub.
4. Open:

   ```text
   Assets/Project/Scenes/MaritimeBridgeLMS.unity
   ```

5. Press Play after Unity finishes importing packages and assets.

## Controls

| Input | Action |
| --- | --- |
| Mouse | Aim the desktop VR hand target |
| `1` / Numpad `1` | Select left hand |
| `2` / Numpad `2` | Select right hand |
| `3` / Numpad `3` | Use both hands |
| Left mouse / configured grab input | Interact with reachable equipment |

## Architecture

```mermaid
flowchart LR
  Player["Desktop trainee"] --> Input["DesktopMockVRController"]
  Input --> Hands["Mock VR hands"]
  Hands --> Objects["Maritime interactables"]
  Objects --> Lesson["LessonStateMachine"]
  Lesson --> UI["HUD / briefing / debrief"]

  Helm["ShipWheel"] --> Rudder["IRudderInput"]
  Rudder --> Heading["HeadingFromRudderProvider"]
  Heading --> Compass["MagneticCompass"]

  EOT["EngineOrderTelegraph"] --> Objective["TelegraphPositionObjective"]
  Radar["MarineRadar"] --> Objective
  VHF["VhfRadio"] --> Objective
  AIS["AisTransceiver"] --> Objective
  ECDIS["ElectronicChartDisplay"] --> Objective
```

More detail: [Docs/architecture/SYSTEM_OVERVIEW.md](Docs/architecture/SYSTEM_OVERVIEW.md).

## Repository Policy

This repository is the clean standalone home for the maritime training project. The earlier fork of Oculus FirstHand remains useful as an archive of rapid experiments, but new product work should happen here.

- `main` should stay stable and openable in Unity.
- Feature work should use pull requests.
- New assets need a license note or source entry in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Source models live in [meiiie/model_lms](https://github.com/meiiie/model_lms). Do not merge that repo wholesale into this Unity project; follow [Docs/assets/MODEL_LMS_SYNC.md](Docs/assets/MODEL_LMS_SYNC.md) and import only approved runtime assets.
- Do not commit API keys, `.mcp.json`, Unity `Library/`, generated IDE projects, or local AI-agent state.

## Legal And Attribution

This project includes code and asset work derived from the Meta/Oculus FirstHand sample, which is MIT licensed. The original license is preserved in [LICENSES/Meta-FirstHand-MIT.txt](LICENSES/Meta-FirstHand-MIT.txt). Additional notices are tracked in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The repository is intended for research, education, and prototype development. It is not certified maritime equipment and must not be used for real vessel operation.
