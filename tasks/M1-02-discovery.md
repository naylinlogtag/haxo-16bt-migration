# M1-02 — Discover and identify nearby loggers

**Milestone** — M1

**Priority** — 2 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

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

- **Devices entry** — Replace the dedicated Nearby Loggers row from M1-01 with a text-only secondary action in the existing Devices list toolbar. Put it to the left of the list controls; allow the toolbar to wrap on narrow screens or with longer translations. Leave the existing Add Device action in place. For an empty team, show Nearby Loggers alongside Add Device in the empty state instead of duplicating it in the toolbar. Keep the action native-only and do not scan or prompt for permissions until Nearby Loggers opens. Leave Dashboard and web unchanged.

- **Existing HAXO Nearby Loggers page from M1-01** — Extend the scan area with Rescan, Short/Medium/Long range controls, and the nearby logger list. Show discovery progress, the In Range list and count, and empty, Bluetooth-off and permission states with a recovery action. Provide a visible press-to-select control with an active state and instructions. Highlight the logger selected by button press.
- **Navigation** — Open Nearby Loggers from Devices using Cimsense’s existing Expo Router stack. Use the standard Cimsense header and Back behavior: Back returns to Devices without changing the selected team. Keep the existing auth and permission gates. Do not add a tab or custom navigation stack. [M1-04](M1-04-trip-view.md#implementation-details) extends this flow to Trip View.
- **Live discovery** — Start one time-limited scan automatically when Nearby Loggers opens and permissions allow it. Show **Scanning…** and add each logger as soon as it is found. When the scan stops, keep the results visible and show **Scan complete**. **Rescan** starts another pass without clearing the previous results first. Do not run a continuous scan loop. Stop scanning when connecting, starting a download, leaving the page or sending the app to the background.
- **Logger list row** — Show the available friendly name (fall back to the logger identity), advertised status, temperature and humidity with units when available. Show unavailable readings as unavailable, not zero. Verify the full serial after connecting.
- **Selection** — Tapping a row selects and highlights that logger. **Press to select** only accepts a fresh physical button press after the mode is enabled. If multiple loggers respond, let the user choose rather than selecting one automatically. Keep the selected identity visible. Both paths feed the Download Trip action added in M1-04.

## Implementation details

1. Trace Link’s scan filters, manufacturer data parser and button flag. Classify HAXO candidates from available service and advertisement data, and retain the verified full serial as the logger identity once connected.
2. Use Link’s Short (−50 dBm), Medium (−75 dBm) and Long (−100 dBm) RSSI thresholds as the baseline. Use a small buffer between the signal levels needed to enter and leave range so a marginal signal does not make a row flicker. Deduplicate repeated advertisements and update each row in place without reordering the list on every update.
3. During an active scan, tolerate several missed advertisements before marking a logger **Not seen recently**, and give it time to reappear before removing it. If it reappears while still listed, update the same row. Keep inactive scan results as the last known results; time spent not scanning does not count toward removal. Try a 15–20 second scan window initially and tune the window, signal buffer and stale delays based on HAXO advertisement behavior observed on both platforms. Request repeated advertisements only when needed for live row updates or button detection.
4. Use recorded or synthetic advertisements for range, malformed data and two-identity tests. Use both phones for actual advertisements and button selection. Preserve the In Range/empty/permission recovery behavior described by the task.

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

- [ ] Verify the Devices entry on narrow Android and iOS screens, with longer translations and an empty team. Confirm the action is shown once, has no dedicated row, and does not trigger scanning or permission prompts on Devices. Check that Dashboard and web are unchanged.
- [ ] On Android and iOS, open Nearby Loggers from Devices and verify that the standard Cimsense header and Back action return to Devices with the same team selected.

- [ ] Compare Nearby Loggers with Link’s single-logger Download screen on Android and iOS. Verify Rescan refreshes the list, range changes update the visible results, and the press-to-select control shows when it is active. Save screenshots from both platforms in the goal evidence folder.
- [ ] On both phones, open Nearby Loggers and confirm an in-range HAXO appears without tapping Rescan. Verify that its row updates from new advertisements and shows Name, Status, Temperature and Humidity when available.
- [ ] On both phones, select by scan list and by logger-button press. The reported serial matches the printed label.
- [ ] With two logger identities, move one to the edge of range and back, then rescan and select the other. Verify no duplicates, flicker or row jumps; the returning logger updates its existing row if it is still listed. Check all three range filters and confirm completed scans retain their results.
- [ ] Verify a stale button advertisement does not select a logger, simultaneous responses require a choice, and scanning stops when connecting or downloading, leaving the screen or backgrounding the app. Use recorded or synthetic advertisements for two-identity and edge-of-range cases when only one physical logger is available.
- [ ] Verify scan recovery and clear messages for empty results, unsupported devices or firmware, and permission failures.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Verification strategy

Test recorded advertisements, range cutoffs, duplicate messages and button selection using two identities. Verify actual scan and button behavior on both phones. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Check stale or ambiguous advertisements and permission recovery. See the [risk register](../risks.md).

## Progress and decisions

- Current phase and last checkpoint — Not started
- Next action and remaining inputs — See the [task registry](INDEX.md) and dependency list
- Decisions or discoveries — Pending. Link approved changes to [the decision record](../decisions.md#decision-records).

## Definition of done

The task-specific acceptance checklist and applicable [quality gates](../verification.md#quality-gates) have supporting evidence. Required review findings are resolved or explicitly accepted. Update the task registry and progress after any authorized local integration.

## Local handoff and evidence

- Base commit, task branch, worktree and commit — Pending
- Changed files and summary — Pending
- Code references used and behavior preserved or intentionally changed — Pending
- Coding-standard review outcome — Pending
- Commands and outcomes — Pending
- Device, simulator or API evidence, as applicable — Pending
- Review findings, pending checks and next action — Pending
