# Third-Party Notices

This repository is intentionally attribution-first. Every imported model, sample, plugin, dataset, sound, texture, generated asset, and code dependency must be listed here before merge.

## Meta / Oculus FirstHand

- Source: <https://github.com/oculus-samples/Unity-FirstHand>
- License: MIT
- Preserved license: [LICENSES/Meta-FirstHand-MIT.txt](LICENSES/Meta-FirstHand-MIT.txt)
- Usage in this project: bootstrap Unity settings, selected interaction/sample assets, and legacy prototype code paths used during the desktop VR maritime training migration.

## Unity Packages

Unity packages are consumed under their respective Unity package terms and package manifests.

- Unity 6
- Universal Render Pipeline
- XR Management
- Oculus XR Plugin
- Meta XR SDK packages
- TextMeshPro
- ProBuilder

## Unity MCP

- Package: `com.ivanmurzak.unity.mcp`
- Usage: editor-side Model Context Protocol integration for Unity automation and diagnostics.
- Note: Runtime secrets such as `.mcp.json` and bearer tokens are explicitly ignored and must never be committed.

## Maritime Models

The current maritime training models were integrated during the prototype handoff from the team model library:

- Source library: <https://github.com/meiiie/model_lms>
- Sync policy: [Docs/assets/MODEL_LMS_SYNC.md](Docs/assets/MODEL_LMS_SYNC.md)
- Current license status: provenance and redistribution review pending. Treat the source library as project-internal until the audit is complete, even though the GitHub repository is public.

- Bridge cabin
- Handysize hull
- Engine order telegraph
- Ship wheel
- Magnetic compass
- Marine radar
- ECDIS
- AIS transceiver
- VHF radio
- Ocean surface prototype

Before commercial distribution, run a final asset provenance review and replace or re-license any asset without a clear source record.

## Generated Brand Media

- File: `Media/brand/maritime-vr-hero.png`
- Generated for this repository using the Codex image generation skill.
- Prompt record: [Docs/media/BRAND_PROMPTS.md](Docs/media/BRAND_PROMPTS.md)

## Asset Intake Rule

For every new third-party asset, add:

- Source URL or internal source path.
- Author or vendor.
- License.
- Whether modification is allowed.
- Whether redistribution is allowed.
- Files imported into this repository.
