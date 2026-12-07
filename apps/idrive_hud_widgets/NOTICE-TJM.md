# TJM HUD Widgets

Imported into the TJM apps from https://github.com/bimmer-lab/apps.git (commit bfecc14c2305), app `idrive_hud_widgets`,
"HUD Widgets" by its author (MIT, see LICENSE). TJM changes (2026-11-10): the name
"TJM HUD Widgets", the TJM icon, vendor and logging id.

Needs on the head unit: cluster-render.

TJM change (2026-11-21): `kit/` holds the source's own kit modules (from its `kit/runtime`, the ones that differ
from the TJM kit), laid over the TJM kit by build.py, so its pixel images (record.setImage) reach the Store's
renderer (mgu-render/1) as they do in the source.
Refresh it after each update: `python auto-update\kit_overlay_ct.py "<TJM Apps>"` (master copy).
Updated to the source's commit bfecc14c2305 on 2026-12-07 (was 68a29e5a8bcc); the TJM changes kept.
