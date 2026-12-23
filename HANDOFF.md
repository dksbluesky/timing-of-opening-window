# Multi-room dashboard handoff

Branch: `feature/multi-room-dashboard`  
First remote checkpoint: `a9755276b06a7d7008cc263b5426b870847f1fa5`  
Current branch tip: run `git rev-parse HEAD` after pulling; this file is included in the final commit, so its own SHA cannot be embedded here.

## Completed

- Replaced the long single-room page with a compact 2×2 dashboard: 客廳, 主臥, 次臥, 全屋狀態.
- Kept one shared CWA weather hook and all three original modes. Each room is evaluated independently with the original strict 2°C dew point and temperature difference checks, physical moisture checks, and dew point framework warnings.
- Added one room editor with temperature, RH, moisture source option, dehumidifier toggle, calculated dew point, difference, detailed checks, save and cancel.
- Stored each room's inputs and settings, and outdoor location/manual preferences, in new localStorage keys. Old versions had no persisted indoor reading, so no migration was needed. Missing readings stay blank.
- Bumped the service worker cache version. Saved an actual 390px browser screenshot at `mobile-dashboard.png`.

## Verification

- Chromium at 390×844 and 1280×800: no page errors or horizontal overflow; all four cards visible in first phone viewport.
- Strict example with outdoor 20.5°C / 78% and requested three room readings: 客廳 建議關窗, 主臥 建議開窗, 次臥 關窗・除濕中; summary counted each once.
- Switching off 次臥 dehumidifier restored its strict recommendation. Physical mode yielded 1 open / 2 closed; dew point framework yielded 1 open / 2 caution for the same example.
- Room edit cancel, invalid RH 120%, and reload persistence checked in Chromium. CWA main station API returned HTTP 200, success=true, 361 stations via curl. Browser UI was checked using manual outdoor test values; automatic in-browser station rendering was not independently confirmed.

## Remaining / next step

Await user review of the feature branch diff and screenshot. Do not merge or deploy without approval. If continuing, check live in-browser CWA rendering and any desired visual refinements, then update this handoff and push another checkpoint.
