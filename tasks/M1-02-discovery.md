# M1-02 — Discover and identify nearby loggers

**Milestone** — M1

**Priority** — 2 in the [task registry](INDEX.md)

**Status** — `DONE`

**Readiness or integration** — Integrated locally as `3a69e75e2`.

**Latest verified result** — User confirmed hands-on acceptance; 574 post-merge tests and diff check passed. See [evidence](../test-evidence/M1-02/README.md).

**Repository** — `cimsense-cloud-ui`

**Requirements** — R01, R14

**Depends on** — [M1-01](M1-01-native-ble-firmware.md)

**Required capabilities and inputs** — Native BLE, firmware ads and Android/iOS

**Estimated complexity** — Medium. Planning estimate.

**Parallel execution** — Parallel analysis with M1-03. Coordinate shared BLE files and the test logger.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Select the intended HAXO-16BT from the scan list or by pressing its button.

## Scope

Deliver the Link-equivalent single-logger scanning experience by the end of M1, not just the minimal M1-01 version-read screen. Use Cimsense controls, theme and typography. Batch scanning, saved groups and QR selection are not part of this task.

## UI pages

- **Devices entry** — Show Nearby Loggers in a dedicated native-only row between search and list options, in the same position for empty and populated teams. Keep the existing Add Device action in its original position for each state. Do not scan or prompt before opening Nearby Loggers. Leave Dashboard and web unchanged.

- **Existing HAXO Nearby Loggers page from M1-01** — Use the Cimsense Add Device visual style for the scrollable logger list, and follow Link's list-first layout with scan status, Press to select and Rescan below the list. Put Short/Medium/Long under **Settings → Nearby Loggers** on Android and iOS, not on the scan page. Show the Detected Devices count, discovery progress and recoverable empty or error states.
- **Navigation** — Open Nearby Loggers from Devices using Cimsense’s existing Expo Router stack. Hide the native title bar and use the shared branded Cimsense header without search. Put Back beside Detected Devices. Back returns to Devices without changing the selected team; a direct entry without history also returns to Devices. Keep the existing auth and permission gates. Add a Settings tab only; do not add a main navigation tab or custom stack. [M1-04](M1-04-trip-view.md#implementation-details) extends this flow to Trip View.
- **Live discovery** — Start one continuous BLE scan while Nearby Loggers is focused and the app is in the foreground. Show **Scanning…** and add each logger as it is found. **Rescan** restarts the scan without clearing retained results. Do not restart on a timer. Stop for connection, leaving the list, or backgrounding the app; resume when the list is active again.
- **Logger list row** — Use flat alternating rows with full-row button-press highlighting and aligned Name, Status, Temp and Humidity columns. Use the Link humidity icon and show excursion and stale notes in small text below the values. Show the available friendly name (fall back to the logger identity), advertised status, temperature and humidity with units when available. Show unavailable readings as unavailable, not zero. Verify the full serial after connecting.
- **Selection** — Like Link, tint the logger row when a button-active advertisement is seen during a live scan, even when Press to select is off. This cue alone does not select or connect. Tapping a row selects and highlights that logger. **Press to select** only accepts a fresh physical button press after the mode is enabled. If multiple loggers respond, let the user choose rather than selecting one automatically. Keep the selected identity visible. Both paths feed the Download Trip action added in M1-04.

### Approved connection and details follow-up

The user also approved continuous listening while the Nearby Loggers list is visible in the foreground, with a manual Rescan and no periodic restart loop. Pause for connection, details, background and navigation away; resume when the list becomes active again. Keep passive highlighting and fresh-press-only auto-connect. Move the accessible Back arrow beside the Logger Details title.

Show a stronger full-row physical-button highlight, with a left accent and brief Button pressed label. Passive detection must not connect by itself. An explicit selection opens a dedicated Connecting screen with Cancel; a failed read offers Retry and Back to Nearby Loggers. A successful identity read opens a separate read-only Logger Details screen with the verified serial, firmware and protocol, plus advertised readings/status labeled Last detected when available. Download Trip and Trip View remain in M1-04. The user approved this plan in chat.

Implemented and independently cleared after fixing the passive cue for a logger first seen on a live press. The initial focused pass completed 64 tests; the final cue fix passed 16 affected tests and the diff check. Targeted ESLint passed on the initial implementation. No build, device checks, staging or integration. Awaiting physical acceptance of the latest revision.

## Implementation details

1. Trace Link’s scan filters, manufacturer data parser and button flag. Classify HAXO candidates from available service and advertisement data, and retain the verified full serial as the logger identity once connected.
2. Use Link’s Short (−50 dBm), Medium (−75 dBm) and Long (−100 dBm) RSSI thresholds as the baseline. Use a small buffer between the signal levels needed to enter and leave range so a marginal signal does not make a row flicker. Deduplicate repeated advertisements and update each row in place without reordering the list on every update.
3. During an active scan, tolerate several missed advertisements before marking a logger **Not seen recently**, but keep its last known row visible. A new advertisement updates the same row and clears the note. Time spent not scanning does not count toward staleness. Tune the signal buffer and stale delays based on HAXO advertisement behavior observed on both platforms. Request repeated advertisements only when needed for live row updates or button detection.
4. Use recorded or synthetic advertisements for range, malformed data and two-identity tests. Use both phones for actual advertisements and button selection. Preserve the Detected Devices/empty/permission recovery behavior described by the task.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`util/scanner.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/scanner.ts) — advertisement service and manufacturer filtering.
- **LogTag Link** · [`hooks/useDownloadScanner.ts:162`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDownloadScanner.ts#L162) — button-active handling and list refresh.
- **LogTag Link** · [`hooks/useDownloadScanControls.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDownloadScanControls.ts) — scan controls and range changes.
- **LogTag Link** · [`util/device.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/device.ts) — serial and check-character handling.
- **LogTag Link** · [`screens/settings.tsx:332`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/settings.tsx#L332) — Short, Medium and Long RSSI options.
- **Cimsense UI** · [`src/api/logtag/LogTagBleClient.ts:371`](<../../cimsense-cloud-ui/src/api/logtag/LogTagBleClient.ts>) — native scan lifecycle reference.
- **Cimsense UI** · [`src/api/logtag/__tests__/scanStreaming.test.ts`](<../../cimsense-cloud-ui/src/api/logtag/__tests__/scanStreaming.test.ts>) — existing scan test patterns.

## Acceptance checklist

- [ ] Verify the Devices entry on narrow Android and iOS screens, with longer translations and an empty team. Confirm the action is shown once, uses the same dedicated row for empty and populated teams, and does not trigger scanning or permission prompts on Devices. Check that Dashboard and web are unchanged.
- [ ] On Android and iOS, open Nearby Loggers from Devices and verify that the standard Cimsense header and Back action return to Devices with the same team selected.
- [ ] On Android and iOS, open **Settings → Nearby Loggers** with Devices permissions and change Read range. Verify the value is selected when revisiting Settings during the same app session, and that a new scan uses it. Check the tab is hidden on web and for users without Devices permissions. Capture the Settings tab and scan results on both phones.

- [ ] Compare Nearby Loggers with Link’s single-logger Download screen on Android and iOS. Verify Rescan refreshes the list, range changes update the visible results, and the press-to-select control shows when it is active. Save screenshots from both platforms in the goal evidence folder.
- [ ] On both phones, open Nearby Loggers and confirm an in-range HAXO appears without tapping Rescan. Verify that its row updates from new advertisements and shows Name, Status, Temperature and Humidity when available.
- [x] On both phones, wait more than 18 seconds on Nearby Loggers without tapping Rescan and press the logger button. Confirm immediate highlighting, then verify that backgrounding stops listening and returning to the visible list resumes it.
- [ ] On both phones, select by scan list and by logger-button press. The reported serial matches the printed label.
- [ ] With two logger identities, move one to the edge of range and back, then rescan and select the other. Verify no duplicates, flicker or row jumps; the returning logger updates its existing row if it is still listed. Check all three range filters and confirm manual Rescan retains prior results while refreshing.
- [ ] Verify a stale button advertisement does not select a logger, simultaneous responses require a choice, and scanning stops when connecting or downloading, leaving the screen or backgrounding the app. Use recorded or synthetic advertisements for two-identity and edge-of-range cases when only one physical logger is available.
- [ ] Verify scan recovery and clear messages for empty results, unsupported devices or firmware, and permission failures.

## Coding standards and local review

- [x] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [x] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Open Nearby Loggers and see the logger appear without Rescan; check its advertised row fields.
- [ ] Change range and move the logger away and back; confirm the list stays stable and Rescan retains visible results while refreshing.
- [ ] Select by row and by physical button and match the connected serial to the label.
- [x] Verify scanning recovers after turning Bluetooth off and back on on Android and iOS. See the [recovery screenshots](../test-evidence/M1-02/README.md#android-bluetooth-toggle-follow-up).
- [x] Verify recovery after denying and re-granting the app's OS Bluetooth permission on Android and iOS. See the [permission evidence](../test-evidence/M1-02/README.md#android-app-permission-follow-up).
- [ ] Verify leaving the page stops native scanning.

## Verification strategy

Test recorded advertisements, range cutoffs, duplicate messages and button selection using two identities. Verify actual scan and button behavior on both phones. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Check stale or ambiguous advertisements and permission recovery. See the [risk register](../risks.md).

## Progress and decisions

- The user confirmed the remaining hands-on checks were already tested and working, including the two-logger edge-of-range behavior and scan stop when leaving Nearby Loggers discussed at handoff. This is user-reported acceptance, not a new screenshot or log for each scenario. All 70 affected HAXO tests passed after the permission retest. Awaiting explicit local commit and merge approval for the updated UI work.

- Android permission denial follow-up: **Don't allow** could trigger another permission prompt on foreground resume. Automatic scans now check permission without requesting it; tapping **Rescan** explicitly requests it. The scan still resumes automatically when permission is granted. iOS permission handling is unchanged. All 68 HAXO tests passed, including simulated foreground return after denial. Awaiting Samsung retest.
- Android blocked permission: ADB confirmed Bluetooth Scan and Connect were denied with `USER_FIXED` on the test phone, so Android suppresses subsequent prompts. The permission error now offers **Open Settings** on Android, using existing translated text. No automatic settings launch or permission change. The 21 affected tests passed; physical recovery through the button remains pending.
- Latest Android behavior: opening Nearby Loggers requests permission once per visit, like **Rescan**. Returning to the foreground after the dialog only checks permission, so denial does not reopen the prompt. All 69 HAXO tests passed. Samsung retest pending.

- Android follow-up: After turning Bluetooth off and back on, Bluetooth `BUSY` appeared while Samsung's device scan stayed open. The user confirmed the previous workaround: **Done** in Samsung, then **Rescan** in Nearby Loggers.
- Scoped fix in `HaxoBleClient.ts`: ADB captured the app's stop request during adapter shutdown and later adapter-on checks, without a new scan starting on the affected attempt. The installed Android BLE manager can acknowledge `stopScan` while Bluetooth is disabled without clearing its own scan flag. After stopping an owned scan, HAXO now samples the adapter if Android still reports a scan; the native sample clears stale scan state when turning off or off. The existing busy guard for another scan stays in place, and no periodic restart was added. This explains a stale app scan flag, not whether Samsung's system scan independently affects discovery.
- Follow-up self-review and verification: 33 focused tests passed, including the stale flag regression; targeted ESLint and diff checks passed. After the user's physical retest, all 66 HAXO client and screen tests passed. No native rebuild was run for this follow-up.
- Physical retest: the user confirmed recovery works. The Android and iPhone screenshots show the Bluetooth-off message and scanning with detected devices after turning Bluetooth on again. They do not show revocation or re-granting of app permissions.

- Current phase and last checkpoint — DONE. Authorized UI integration fast-forwarded to `3a69e75e2`. 574 post-merge tests and diff check passed. The user supplied iPhone and Android screenshots and confirmed the serial matched the printed label, button presses were detected after 18 seconds without Rescan, Read range worked, and Back/background behaved as expected. See [physical and automated evidence](../test-evidence/M1-02/README.md).
- Next action and remaining inputs — M1-02 UI is integrated locally. The matching API catalog remains uncommitted and was left untouched. The M1-02 task worktree was removed after preserving its environment file as an ignored backup in the main UI checkout.
- Decisions or discoveries — No protocol change. The range is shared by Settings and scanning for the app session; restart persistence remains with M3-05.
- UI follow-up — The user requested the Add Device visual style and Link screen structure. The scan list now sits above the controls; the gear opens the session-local range settings; and physical button advertisements visibly tint the corresponding row during a live scan without bypassing the explicit selection flow. The user will verify this revision manually.
- Follow-up evidence — 14 focused tests passed; targeted ESLint and the app diff check passed. Independent re-review cleared the retained-button-highlight finding: Rescan keeps readings but does not replay an old highlight. No native build or device test was run for this revision.

### Approved Settings follow-up

The user approved this plan in chat. Implementation is in the existing task worktree; physical acceptance, full verification, and integration authorization are separate gates.

- Add **Nearby Loggers** as an Android/iOS-only tab in the existing Cimsense Settings area (the shared header gear), not in the main navigation. Use the existing Devices permission for this tab and its direct route, without granting access to other Settings pages. Keep the current default Settings destination for users who can already open it.
- Move **Read range** (Short/Medium/Long, default Long) out of the scan page's popup into that tab. Remove the duplicate in-page gear. Keep the existing RSSI thresholds and share the current range across the two screens for the app session; restart persistence stays in M3-05. Keep the Devices entry, shared header, and Back beside Detected Devices.
- After explicit approval, implement in the existing M1-02 worktree and run a diff check and focused tests for permissions, tab visibility and scan range. Request independent review of the full current diff. Then hand off for manual confirmation on both phones: change Read range in Settings, return to Nearby Loggers, and check that a scan uses the new range. Full verification remains gated on physical acceptance.
- Implementation result — Added the native-only Team Settings tab with the same Devices permission as scanning. Removed the scan modal and duplicate gear. Back targets Devices even when opening Nearby Loggers from a direct link. The full current diff was independently cleared; see [focused and physical evidence](../test-evidence/M1-02/README.md#settings-follow-up).

The proposed five-second automatic restart was withdrawn. Foreground listening now stays active without timed restarts.

Approved spacing follow-up: reduced the scan page’s left and right padding to 16 for the Back/Detected Devices row, list and footer. App diff check and incremental independent review passed. No build or physical check was run.

Approved icon follow-up: Detected Devices shows the filtered count; icon-only Click to Connect and Rescan follow an empty left slot reserved for Batch. The scan status and spinner are centered above the controls. Three focused UI tests passed for the icon change; the alignment-only change passed diff check and independent review. Physical acceptance is pending.

### G2 implementation plan

1. Move the Devices-only action into the existing header options toolbar; for the true-empty team use the existing empty state and the same Add Device action/permission. Preserve the Expo Router route and auth/team gates.
2. Extend the HAXO BLE client with live observations, clean cancellation and one continuous foreground scan. Use the existing adapter and native manager; keep web lazy-loaded. Decode the company payload without native imports. Track rows by peripheral ID, with active-scan aging and RSSI hysteresis.
3. Require an observed inactive-to-active button transition after arming. Collect responses briefly before auto-selecting one; leave multiple responders for manual choice. Stop scan and wait for cleanup before connecting. Verify HAXO version and read the logger serial in the same NUS session.
4. Verify with advertisement, button/range, connected identity, lifecycle and entry placement Jest coverage plus lint, type-check, diff-check and web export. Compare flow and readings with Link on physical Android and iOS; record only observed results.

### Legacy and wire baseline

- Pinned Link `scanner.ts`, `reportcodec0.js` and `useDownloadScanner.ts`: service discovery, little-endian hundredths, optional humidity, active flag and per-advertisement button flag. Link applies thresholds −50/−75/−100 dBm; M1-02 adds hysteresis, timed stale state and post-arm edge detection as required by the task.
- Pinned firmware: `bluetooth.c` advertises the manufacturer payload separately from its service UUID scan response. `structures.h` and `main.c` define the HAXO flags/reading fields and missing humidity. `configuration.h` and `button.c` define 2-second normal and 100-ms button advertisements and a 5-second latched flag. `commsHandler.c`, `memManager.c` and `fletchers.c` define the connected 10-byte serial and the two printed check characters.
- Current Link `release/1.2.0` differs from the pin in Settings, but not in the three RSSI values or the scoped scan, button and serial sources.

## Definition of done

The task-specific acceptance checklist and applicable [quality gates](../verification.md#quality-gates) have supporting evidence. Required review findings are resolved or explicitly accepted. Record any authorized integration and the final result in this task file.

## Local handoff and evidence

- Base commit, task branch, worktree and commit — Fresh `origin/main` is `472af5f4ca129604a449a2fc697f8be79041ec41`; the integration branch includes it and M1-01. Base `44bee2ca4fdbc3a2a4274e5ec3f721c7a903bf56`; task branch `feat/m1-02-discovery`; worktree `/Users/logtag/Documents/mine/haxo-ui-worktrees/haxo-m1-02`; task commit `3a69e75e2fddde7446942593faff5357c516c520`, also the local integration tip.
- Changed files and summary — Native scan and NUS identity under `src/api/haxo`; screen and lifecycle under `src/screens/haxo`; Devices/Header/Dashboard placement; English, German, French and Dutch UI copy; scoped Jest coverage. No tracked native configuration or API changes.
- Code references used and behavior preserved or intentionally changed — See the legacy baseline above. Range is session-local until M3-05. The 4 dBm hysteresis, 6.5-second stale state and 1.5-second button response window are starting values, not physical tuning results.
- Coding-standard review outcome — Thin native route and existing account gate retained; BLE framing independent of UI; translated controls and status; active operation owns subscriptions and cleanup. Independent re-review found no actionable issue.
- Commands and outcomes — See [local evidence](../test-evidence/M1-02/README.md).
- Device, simulator or API evidence, as applicable — Android development bundle and both login prefills verified on the physical phone with ADB. Xcode built, signed, installed and launched the embedded iPhone app. The iOS artifact contains both prefills; login and BLE still need on-device confirmation. M1-02 physical BLE acceptance is not inferred from the earlier M1-01 reads.
- Review findings, pending checks and next action — Fixed radio-off cleanup, stale responder choices and late-response handling, and Active/Inactive wording during soak. Reviewer rechecked and cleared all three. The user confirmed the final hands-on scenarios and authorized local integration. The baseline repository-wide Jest failure and TypeScript errors remain documented without being attributed to M1-02.
