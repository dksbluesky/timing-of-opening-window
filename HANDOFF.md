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

## Design refinement checkpoint (continued from ed801da)

- Updated only `index.html` dashboard presentation: warm-gray page, three equal outdoor metrics, gray segmented tabs, centered room temperature with faded status-colored arcs, centered RH/dew point, full-width recommendation strips, and six stacked whole-home counts. Replaced `mobile-dashboard.png` with the actual Chromium 390×844 capture.
- The room editor now disables Save and shows an error for blank or invalid readings, including RH 120%. Existing calculations, state, and weather hook were retained.
- Focused Chromium pass at 390×844 with the sample values: strict results were 客廳 建議關窗 / 主臥 建議開窗 / 次臥 關窗・除濕中. Page width was 390px with no horizontal overflow; the grid bottom was at 731px. No page errors.
- Automatic CWA weather rendered in the browser before switching to manual sample values: 台南市中西區, 22.2°C, RH 68%, dew point 16°C. This is a live reading from the test run, not a default.
- The named reference image `DK_window_dashboard_mockup.png` was not available in the workspace or attached files during this checkpoint, so exact visual comparison remains pending. Ask the user to attach it before claiming a precise match.

Next step: compare the screenshot with the reference once available and refine any concrete differences. Await approval before merge or deployment.

## Halo and typography refinement

- Replaced the room cards' solid segmented arcs with soft blurred status-colored halos; enlarged the centered temperature, lightened its weight, and formatted it to one decimal place. Adjusted the spacing below the reading. Renamed the missing-reading display and summary row from 待輸入 to 尚未輸入.
- Replaced `mobile-dashboard.png` with one actual 390×844 Chromium screenshot using the same sample rooms and outdoor values.
- Focused Chromium check: strict recommendations remained 客廳 建議關窗 / 主臥 建議開窗 / 次臥 關窗・除濕中; automatic CWA weather rendered before manual sample entry; invalid RH 120% still disabled Save; no page errors or horizontal overflow. Grid bottom: 731px.
- The named reference screenshot was still not accessible in the provided attachments or workspace, so exact pixel comparison remains pending. No merge or deployment has been made.

## Empty-room editor defaults

- For a room with no saved temperature or RH, the editor draft now starts at the original app's 26°C and 70% RH. The dashboard and localStorage remain empty until Save. Rooms with saved readings open with their last saved values. No formulas changed.
- Chromium check at 390px: empty room showed 尚未輸入; editor opened at 26/70; Cancel kept the dashboard empty; Save applied a reading; 25/65 saved in the editor reopened as 25/65 after reload. No page errors.

## Criterion cards in room editor

- Replaced the editor's one-line checks with rounded cards showing each criterion's actual value, threshold, and 符合/未符合 badge. Strict mode displays the 2°C dew point gap, 3°C temperature gap, and moisture source check. Physical mode displays both outdoor dew point comparisons and moisture source. Dew point framework displays its two comparisons and a caution-zone explanation when applicable. Dehumidifier override explains why the displayed underlying checks may differ from the final recommendation.
- No decision formulas or dashboard layout changed. Chromium check at 390px covered all three modes, caution zone, override note, and no page errors. The original UI image was not accessible in workspace attachments, so visual matching was based on the supplied description.
