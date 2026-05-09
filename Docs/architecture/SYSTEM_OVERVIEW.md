# System Overview

VR Maritime LMS separates training logic from input hardware. Desktop simulation is the primary development loop; headset support should plug into the same interaction ports.

## Runtime Layers

```mermaid
flowchart TD
  Scene["MaritimeBridgeLMS Scene"] --> Rig["Desktop Mock VR Rig"]
  Rig --> Hands["Hand Visuals + Selection"]
  Rig --> Rays["Interaction Rays"]
  Hands --> Interactables["Bridge Interactables"]
  Rays --> Interactables

  Interactables --> Domain["Maritime Domain Components"]
  Domain --> Lesson["Lesson State Machine"]
  Lesson --> Objectives["Objective Evaluators"]
  Lesson --> UI["Briefing / HUD / Debrief"]

  Domain --> Diagnostics["Editor Diagnostics"]
```

## Domain Ports

```mermaid
classDiagram
  class IHeadingProvider {
    +float HeadingDegrees
  }
  class IRudderInput {
    +float RudderNormalized
  }
  class ShipWheel
  class HeadingFromRudderProvider
  class MagneticCompass

  IRudderInput <|.. ShipWheel
  IHeadingProvider <|.. HeadingFromRudderProvider
  HeadingFromRudderProvider --> IRudderInput
  MagneticCompass --> IHeadingProvider
```

The pattern is simple: lesson components should depend on narrow ports instead of concrete scene objects whenever the same behavior may later be driven by physical VR controllers.

## Input Strategy

```mermaid
flowchart LR
  Desktop["Mouse + keyboard"] --> Adapter["DesktopMockVRController"]
  Quest["Future Quest hands/controllers"] --> Adapter2["XR Input Adapter"]
  Adapter --> HandPose["Shared hand target + grip state"]
  Adapter2 --> HandPose
  HandPose --> Objects["Interactables"]
```

Desktop controls are not a temporary hack. They are the fast test harness for lesson design, interaction timing, camera framing, and physics tuning.

## Scene Ownership

- `Assets/Project/Scenes/MaritimeBridgeLMS.unity` is the main scene.
- `Assets/Project/Scripts/DesktopMockVR` owns desktop hand simulation.
- `Assets/Project/Scripts/Maritime` owns maritime domain behavior.
- `Assets/Project/Scripts/Maritime/Lessons` owns learning flow and scoring.
- `Assets/Project/Editor/Maritime` owns editor diagnostics and one-shot scene repair tools.

## Design Constraint

Any change that improves real VR but breaks desktop simulation should be treated as incomplete. The correct solution is usually another adapter, not a forked gameplay path.
