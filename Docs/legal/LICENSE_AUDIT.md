# License Audit

## Current Status

This repository is a standalone bootstrap extracted from a fork of Meta/Oculus FirstHand. The original FirstHand license is MIT and preserved in `LICENSES/Meta-FirstHand-MIT.txt`.

## Risk Areas

- Third-party assets inherited from the original sample.
- Maritime models imported from team asset libraries.
- Generated images and generated audio.
- Unity package license terms.

## Required Before Public Release

1. Confirm every asset listed in `THIRD_PARTY_NOTICES.md`.
2. Remove unused sample assets inherited from FirstHand.
3. Replace any unclear maritime model source with verified internal or permissively licensed assets.
4. Keep all original license files for retained third-party components.
5. Document generated media prompts and generation tools.

## Repository Rule

No new asset merge is complete until `THIRD_PARTY_NOTICES.md` is updated.
