# Maritime Equipment Module

Source models live under `Assets/Project/Maritime/Models/<Equipment>/` and were
imported from <https://github.com/meiiie/model_lms>. The source library is under
license/provenance audit; see `Docs/assets/MODEL_LMS_SYNC.md` and the project
root notices before redistributing any model. Generated content (prefabs,
materials) sits next to the source FBX so a designer can find everything for one
device in one place.

## Architecture

We follow a **ports & adapters** layout so navigation instruments do not depend
on a specific input rig. Today the desktop simulator drives heading from the
player camera; tomorrow the same interface can wrap an OVR camera, an
integrated helm steering input, or a recorded gyro feed without touching the
equipment scripts.

```
Domain          Ports                   Adapters             Concrete equipment
(values)        (interfaces)            (Scene components)   (MonoBehaviour)

float           IHeadingProvider  <---  CameraHeadingProvider
                                                              MagneticCompass
                                                              (depends on IHeadingProvider)
```

## Conventions

- Scripts live under `Assets/Project/Scripts/Maritime/<Domain>/`. They share the
  existing `ComprehensiveDemoRuntime` assembly so calling code in `MaritimeLMS`
  (the LMS lesson namespace) can reference them without an extra asmdef.
- Namespaces mirror folders: `MaritimeLMS.Bridge`, `MaritimeLMS.Compass`, etc.
- New equipment classes are `sealed` MonoBehaviours with `[AddComponentMenu]`
  for designer discoverability. Apply `[DisallowMultipleComponent]` when only
  one instance per GameObject makes sense.
- Public properties use degrees (`HeadingDegrees`) and meters (`DepthMeters`)
  explicitly. Do not return raw `Vector3` for navigation values.
- An equipment script is responsible for **its own card/dial animation only**.
  Lesson logic (objective tracking, scoring) lives in the LMS layer and
  subscribes via events or properties.

## Adding a new equipment

1. Drop the FBX into `Assets/Project/Maritime/Models/<Equipment>/`.
2. Apply Unity's standard FBX import: Generic rig, Use External Materials
   (Legacy), Optimize Game Objects.
3. If the source mesh was authored Z-up (Blender), rotate the instance by
   `(-90, 0, 0)` once placed. Compass model already needs this.
4. Place the prefab in the scene under
   `Ship/Bridge_Structure/Maritime Training Station/`.
5. Author a sealed MonoBehaviour under `Scripts/Maritime/<Equipment>/` that
   depends only on the ports it needs (e.g. `IHeadingProvider`,
   `IRudderInput`, `IEnginePower`). Wire the references in the Inspector.
6. Cross-reference the model's `README.md` for canonical part names
   (e.g. `compass_card_pivot` for the compass).

## Implemented

- `MagneticCompass` - liquid-damped binnacle. Reads `IHeadingProvider`,
  drives `compass_card_pivot` on local Z. Reference:
  `_staging/model_lms/03_Magnetic_Compass/README.md`.
- `EngineOrderTelegraph` - 7-detent EOT (-90 to +90 in 30° steps) with
  ordered/answered pointers and configurable engine acknowledgement delay.
  Pivots auto-discovered by FBX name (`handle_lever_pivot`,
  `pointer_ordered_pivot`, `pointer_answered_pivot`). Exposes
  `NormalizedValue` so existing `MaritimeTelegraphLessonController` works
  unchanged when a designer rewires it from the legacy
  `DesktopLeverInteractable`.
- **Ship Hull (exterior)** - Handysize bulk carrier (LOA 120 m, beam 20 m,
  draft 7 m, Cb 0.82, ~3,000 verts). No script: a static prop instanced
  under `Ship/ShipHullExterior`. The bundled `ocean_plane` child is
  disabled because the project ships its own marine water shader.
  Identity rotation - the v3.3 FBX exports already in Y-up, unlike the
  Blender Z-up models for compass / EOT.
  Aligned so its `anchor_bridge_cabin` empty sits exactly on
  `Ship/Bridge_Structure` (world `(0, 10.23, -28)`) - placeholder station
  geometry remains until Phase 4 polish hides it.
- **Ship Wheel (helm)** - traditional 8-spoke helm (~3,632 verts,
  diameter 700 mm, lock-to-lock 720°). `ShipWheel` MonoBehaviour
  rotates the FBX `wheel_pivot` empty around local Y, exposes
  `RudderNormalized` ([-1, +1]) via `IRudderInput`. Public
  `BeginGrab`/`UpdateGrab`/`EndGrab` API matches `DesktopLeverInteractable`
  so the desktop driver can hook in. Optional spring-back to midships.
  Public events `RudderChanged(float)`, `HardPort`, `HardStarboard`,
  `Midships` are SerializedField-wired so designers can attach lesson
  hooks (alarm sound, scoring, etc.) without code.
- **Marine Radar** - X-band PPI display (~700 verts, body 380×420×150mm,
  PPI 300mm round). `MarineRadar` MonoBehaviour rotates the FBX
  `sweep_pivot` empty around local Y at the configured RPM (default 30,
  matches typical X-band antenna). Range scale follows IMO/IEC 62388
  (0.5 / 1.5 / 3 / 6 / 12 / 24 nm). Public API: `RangeUp`/`RangeDown`/
  `SetRangeIndex`/`EnterStandby`/`EnterTransmit`. Reads `IHeadingProvider`
  (auto-discovered) so heading line stays correct when ship turns.
  UnityEvents: `RangeChanged(float)`, `TransmitStateChanged(bool)`.
- **ECDIS** (Electronic Chart Display) - chart display mandated by
  SOLAS V/19.2.10 (~450 verts, body 620×380×80mm). Z-up Blender — needs
  (-90, 0, 0) on instance. `ElectronicChartDisplay` MonoBehaviour
  manages zoom level (8 steps from 50m to 10km half-height), active
  chart layer enum (Standard / Targets / Route / Alarms), power state.
  Public API: `ZoomIn`/`ZoomOut`/`SetZoomIndex`/`SetLayer`/`PowerOn`/
  `PowerOff`. UnityEvents: `ZoomChanged(float)`, `LayerChanged(layer)`,
  `PowerStateChanged(bool)`. Actual chart rendering (S-57 ENC data,
  ship marker, route waypoints via RenderTexture + top-down camera) is
  deferred to a follow-up phase.
- **VHF Radio (DSC)** - GMDSS / SOLAS Chapter IV VHF marine radio
  (~600 verts, body 180×100×60mm). `VhfRadio` MonoBehaviour manages
  channel selection (1-88, with constants for 16 distress / 70 DSC),
  PTT (push-to-talk) state, volume, dual-watch, scan, and the 3-second
  distress hold per IMO MSC.1/Circ.1364. Hold the distress button for
  the full duration → `DistressAlertSent`; release early →
  `DistressHoldCancelled`. Powering off cancels in-flight PTT, hold,
  and dual-watch / scan. UnityEvents for every state change so lesson
  scripts can wire scoring or escalation.
- **AIS Transceiver** (Class A SOLAS V/19) - Raymarine AIS4000 reference
  (~3,700 verts, body 178×55×128mm with mount). Z-up Blender — needs
  (-90, 0, 0). `AisTransceiver` MonoBehaviour manages power + alarm
  states with auto-discovered green status LED + red alarm LED.
  LED visuals via `MaterialPropertyBlock` (no per-LED material instance,
  no leak — same pattern as `MarineTelegraphLessonFeedback`). Alarm
  pulse rate is configurable (default 2 Hz). Public API: `PowerOn`/
  `PowerOff`/`TriggerAlarm`/`ClearAlarm` + 7 D-pad press methods that
  raise events only when powered (`PressDpadUp`/`Down`/`Left`/`Right`/
  `PressOk`/`PressBack`/`PressMenu`). Powering off auto-clears the alarm
  to match real device behavior.
  After 3 display devices, the YAGNI rule still wins: each class is
  ~140 lines and the shared surface (power state + UnityEvent) is small
  enough that extracting `BridgeInstrumentDisplay` would only save ~5
  lines per device. If a 4th display lands and starts duplicating real
  logic (range/zoom step controllers, brightness, screen-on tween),
  refactor at that point.

## Phase 5 wiring (must be done in Unity Editor; MCP automation pending)

The Phase 5 scripts and the `ShipWheel_v1.0.fbx` ship in this branch but
the scene was not auto-wired due to a transient MCP cloud auth outage.
Complete the integration manually in Unity Editor:

1. Drag `Assets/Project/Maritime/Models/Helm/ShipWheel_v1.0.fbx` into the
   scene under `Ship/Bridge_Structure/Maritime Training Station/`.
2. Rename the instance to `ShipWheel`. Set the transform to:
   - position `(0, 10.25, -23.0)` (port-of-compass, on the bridge deck)
   - rotation `(-90, 0, 0)` (Z-up Blender → Y-up Unity)
   - scale `1`.
3. Add component **Maritime LMS / Ship Wheel** to the instance.
   In the inspector set `Wheel Pivot` to the child
   `ShipWheel_root/Wheel/wheel_pivot`. Leave detents and spring-back
   defaults unless the lesson dictates otherwise.
4. Create an empty GameObject `HeadingProvider` under
   `Ship/Bridge_Structure/`. Add component
   **Maritime LMS / Heading From Rudder Provider**. Drag the new
   `ShipWheel` into `Rudder Input Behaviour`.
5. Open the existing `MagneticCompass` GameObject. Replace the
   `Heading Provider Behaviour` reference (currently the camera-based
   `CameraHeadingProvider`) with the `HeadingProvider` GameObject.

After step 5 the ports & adapters loop runs end-to-end:
`ShipWheel → IRudderInput → HeadingFromRudderProvider → IHeadingProvider →
MagneticCompass`.

## Lesson architecture (Phase 12)

The lesson layer follows the same ports & adapters discipline as the
equipment layer. A lesson is *authored entirely in the inspector* — no
custom C# is needed to ship a new scenario.

```
LessonStateMachine                           (sealed Mono, orchestrator)
  ├─ phases : LessonPhaseGroup[]             (briefing → familiar → guided → assess → debrief)
  │     └─ objectives : LessonObjectiveBase[]  (heterogeneous — power, position, heading, event)
  └─ events : OnPhaseChanged / OnLessonCompleted

Concrete objectives (all sealed, [AddComponentMenu]):
  AisPowerObjective         polls AisTransceiver.IsPoweredOn
  VhfPowerObjective         polls VhfRadio.IsPoweredOn
  EcdisPowerObjective       polls ElectronicChartDisplay.IsPowered
  RadarTransmitObjective    polls MarineRadar.IsTransmitting
  TelegraphPositionObjective polls EngineOrderTelegraph.CurrentAnswer == required
  HelmHeadingObjective      polls MagneticCompass.HeadingDegrees within tolerance + hold time
  EventObjective            completes when NotifyTriggered() is invoked (designer wires UnityEvent)

Score:
  WrongHandPenaltyTracker   counts HandAwareLeverEvaluator.WrongHandUsed events
  LessonScore (POCO)        time, completion %, penalties, STCW letter grade

UI (TextMeshPro, world-space Canvas friendly):
  LessonHUDView             current phase + objective list + elapsed timer
  BriefingView              modal shown during Briefing phase, "Begin" button
  DebriefView               modal shown after Complete, score table + Restart
```

Reference frameworks (May 2026 SOTA):
- IMO Model Course 1.07 (Bridge Watchkeeping) — pedagogical phasing
- IMO Model Course 1.22 (Ship Simulator + BRM) — assessment structure
- STCW 2010 Manila Amendments, Function 1 — competency bands for grading
- SOLAS V/19 (carriage requirements), Ch IV (GMDSS) — equipment behaviour
- IMO MSC.1/Circ.1364 (VHF distress hold timing — 3 seconds)
- IMO/IEC 62388 (radar performance standards)

## Phase 12 lesson: "Bridge Familiarization & Departure"

The default scenario authored on `LessonStateMachine` mirrors a real cadet's
first watch on the bridge:

1. **Briefing** — modal explains the scenario, cadet clicks Begin.
2. **Familiarization** — cadet powers on AIS, VHF, ECDIS, and switches the
   radar to Transmit (4 objectives in parallel, all required).
3. **Guided** — set telegraph to **Slow Ahead** (right hand) and steer to
   course **045°T** (left hand on helm). HandAwareLeverEvaluator scores the
   hand; wrong hand drops the grade.
4. **Assessment** — VHF distress test on Channel 16 (3-second hold per
   IMO MSC.1/Circ.1364) wired through an `EventObjective` listening to
   `VhfRadio.DistressAlertSent`.
5. **Debrief** — `DebriefView` shows time, completion %, wrong-hand
   penalties, and a letter grade in STCW competency bands (A/B/C/D).

## Scene wiring (Unity Editor steps for Phase 12)

The code in this branch compiles as-is. To make the lesson runnable in
`MaritimeBridgeLMS.unity` complete the inspector wiring:

1. **Import models** — drag `Assets/Project/Maritime/Models/Ocean/Ocean_v1.1.fbx`
   and `Models/BridgeCabin/BridgeCabin_v1.0_empty.fbx` into the scene.
   - Bridge Cabin: position `(0, 10.23, -28)` to align with existing
     `Ship/Bridge_Structure` anchor; rotation identity (Y-up FBX).
     Disable any placeholder station geometry it replaces.
   - Ocean: position `(0, 0, 0)`, scale `1`. Note the README in
     `Models/Ocean/` recommends replacing the ocean material with URP
     BoatAttack water or a Shader Graph water shader for animated waves.
2. **Place equipment under cabin anchors** — Bridge cabin ships
   `anchor_AIS4000`, `anchor_ECDIS`, `anchor_Radar`, `anchor_ShipWheel`,
   `anchor_Compass`, `anchor_EOT`, `anchor_VHF` empties. Re-parent each
   existing equipment GameObject under its matching anchor and zero its
   local position.
3. **Create lesson controller** — empty GameObject `Lesson` with components:
   `LessonStateMachine`, `WrongHandPenaltyTracker`. Authoring the phases
   array on the state machine:
   - Phase 0: `Briefing`, `requiresManualAdvance = true`, no objectives.
   - Phase 1: `Familiarization` — drag `AisPowerObjective`,
     `VhfPowerObjective`, `EcdisPowerObjective`, `RadarTransmitObjective`
     monos (each on its own GameObject anywhere in the scene) into
     `objectives`. `requireAllComplete = true`.
   - Phase 2: `Guided` — drag `TelegraphPositionObjective` (required =
     SlowAhead) and `HelmHeadingObjective` (heading 45°, ±5°, hold 2 s).
   - Phase 3: `Assessment` — drag an `EventObjective` (wire
     `VhfRadio.DistressAlertSent` → `EventObjective.NotifyTriggered`).
   - Phase 4: `Debrief`, `requiresManualAdvance = true`, no objectives.
4. **Build the UI Canvas** — World-space Canvas in front of player
   (`(0, 11, -26)` works) with three child panels:
   - `HUD` panel: TMP fields for title, phase, objectives, elapsed —
     wire onto `LessonHUDView`.
   - `Briefing` panel: title TMP, body TMP, Button "Begin" — wire onto
     `BriefingView`. Set GameObject inactive by default (the view shows
     it when phase is Briefing).
   - `Debrief` panel: title TMP, score TMP, grade TMP, Button "Restart" —
     wire onto `DebriefView`.
5. **Hand-aware scoring** — keep the existing `HandAwareLeverEvaluator`
   on the telegraph; `WrongHandPenaltyTracker` will auto-discover it.

After step 5, press Play: briefing modal appears → click Begin →
familiarization tasks → guided procedure → assessment → debrief score.

## Roadmap

- Hook `EngineOrderTelegraph` to a desktop/XR grab driver so the lever can be
  user-controlled (today it's programmatic only via `SetOrder`).
- Replace the legacy `MarineTelegraph` placeholder with the new EOT once
  interaction is wired; rewire `MaritimeTelegraphLessonController.telegraph`.
- Radar, ECDIS, AIS - share a `BridgeInstrumentDisplay` panel base when 3+
  display devices land (extract base then per YAGNI, not before).
- Replace baked Ocean material with URP BoatAttack water shader for animated
  waves (currently static-displaced plane from Blender export).
- Add audio cues (objective complete chime, phase voice-over) and cmi5/xAPI
  telemetry export of `LessonScore` for LMS integration.

## Desktop controls (Modifier-Capture pattern, Phase 11)

Controls follow Unity XR Interaction Simulator 3.x conventions so the desktop
mock matches what the cadet will encounter when they jump to a real headset.

| Action | Default key | Notes |
|---|---|---|
| Look (head/HMD) | Mouse move | Cursor locked. ESC to release for menus, click in viewport to re-lock. |
| Walk | W / A / S / D | LeftShift sprints. |
| Vertical body translation | Space (up) / LeftCtrl (down) | XR Device Simulator convention. |
| **Switch active hand** | **1 = left, 2 = right, 3 = both** | Natural left→right ordering matching what you see on screen. Selected hand closes slightly into a "ready" grip. |
| **Move RIGHT hand with mouse** | **Hold T** | Camera freezes; mouse delta drives the right hand in 3D space. Position persists when released. |
| **Move LEFT hand with mouse** | **Hold Y** | Same as T but for left hand. |
| Move both hands together | Hold T + Y | Both controllers move with the mouse. |
| Hand depth (forward/back) | Mouse wheel while T or Y held | Only when not currently grabbing — scroll keeps its hold-distance role during a grab. |
| Grab / release | LMB hold / release | Grabs whatever the active hand is on (auto-snap helps). |

**Auto-snap (gravity-glove)**: Once the hand is within ~0.35 m of an
interactable, it magnetically pulls toward the surface (Half-Life Alyx
gravity-glove inspiration). Strength is configurable on
`DesktopMockVRController` (`Auto-Snap` section).

## Test strategy

Until headless tests are set up, verify in Play Mode:

1. Open `Assets/Project/Scenes/MaritimeBridgeLMS.unity`.
2. Press Play. Mouse to look, WASD to walk.
3. Hold **T**, move mouse — right hand should glide through 3D space and
   snap toward the telegraph / wheel / radar when within ~35 cm.
4. With right hand on the telegraph lever, click & hold LMB to grab,
   keep T held while moving the mouse to swing the lever, release LMB to
   let go.
5. Compass card should rotate smoothly opposite to the camera yaw and settle
   within ~1 second per `swingDamping`.
6. `MagneticCompass.HeadingDegrees` and `MagneticCompass.CardinalDirection`
   should match the camera Y rotation.
