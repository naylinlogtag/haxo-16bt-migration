# M1-04 — Show the trip and verify a physical retry

**Milestone** — M1

**Priority** — 4 in the [task registry](INDEX.md)

**Status** — `DONE`

**Repository** — `cimsense-cloud-ui`

**Requirements** — R02, R03

**Depends on** — [M1-02](M1-02-discovery.md), [M1-03](M1-03-trip-decoder.md)

**Required capabilities and inputs** — Expo UI, physical BLE and a reference trip

**Estimated complexity** — Medium. Planning estimate.

**Parallel execution** — Integrate discovery and decoder before starting.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Download a stored trip and show its timestamped measurements as plain text.

## Scope

Display logger identity, recorded status, interval, count and timestamped readings with units. Also show MAC address, notes, trip start and download times in UTC, battery level, configured start delay, last recorded temperature, display units and Circular Buffer using data already in the M1-03 result. The summary temperature uses the logger’s display units, and the Readings table keeps explicit °C and %RH units. Keep the workflow read-only and reuse the existing BLE reads.

## UI pages

Use LogTag Link’s Logger Details screen as the reference for the Trip View’s information hierarchy: put logger identity and status first, then trip metadata and timestamped readings. Use Cimsense Cloud UI’s shared components, theme colors, typography, spacing and navigation. Keep the M1 details and readings text-based; do not add charts, statistics or alarms until M3-03.

- **Existing Logger Details page** — Follow Link’s structure. Show logger information first and put the inline trip readings in the section where Link shows its chart. Selecting the logger starts the download automatically after identity verification.
- **Readings section** — Show the empty or completed readings in Logger Details. Use a dedicated downloading screen for progress, cancellation and Retry. Keep the results component reusable for History.

## Implementation details

Keep **Devices → Nearby Loggers → Logger Details**. Back from Logger Details returns to Nearby Loggers, then Devices, with the same team selected. Use the existing header and auth and permission gates.

1. Use a read-only section backed by M1-03 within Logger Details. Show logger serial, model, status, interval, reading count and timestamped readings. Include temperature and RH units and an explicit UTC or local time basis.
2. Represent connecting, downloading, empty, complete and interrupted results. Retry starts a fresh read for the selected serial. Closing the screen releases the active read and discards its partial result.
3. Compare the same stopped trip in Link and Cimsense. Record the displayed precision, count, first and last timestamps, channel values and recovery outcome for each phone.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`screens/loggerdetails.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/loggerdetails.tsx) — details screen flow.
- **LogTag Link** · [`components/loggerdetails/LoggerDetailsInfoRows.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/loggerdetails/LoggerDetailsInfoRows.tsx) — metadata rows.
- **LogTag Link** · [`components/loggerdetails/LoggerDetailsReadings.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/loggerdetails/LoggerDetailsReadings.tsx) — reading and unit presentation.
- **LogTag Link** · [`hooks/useDeviceConnection.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDeviceConnection.ts) — Link download completion and error paths.
- **Cimsense UI** · [`src/app/(main)/drive/[uploadGuid].tsx`](<../../cimsense-cloud-ui/src/app/(main)/drive/[uploadGuid].tsx>) — thin route and permission example.
- **Cimsense UI** · [`src/utils/dateTimeUtils.ts`](<../../cimsense-cloud-ui/src/utils/dateTimeUtils.ts>) — shared time helpers. Check the intended time basis before use.

## Acceptance checklist

- [x] On Android and iOS, open Logger Details from Nearby Loggers and download the trip on the dedicated download screen. Verify the standard Cimsense header and Back behavior return to Nearby Loggers and then Devices without changing the selected team.

- [ ] Compare the Trip View with LogTag Link’s Logger Details on Android and iOS. Verify that the information order and interactions in this task’s scope are familiar while the screen looks and behaves like Cimsense. Record intentional differences in the handoff.

- [ ] Show zero readings for an empty trip and offer Retry after interruption.
- [ ] On each phone, compare the same physical stopped trip with a saved LogTag Link download. Match channels, timestamps, interval, count and displayed values at the same precision.
- [ ] Record the negotiated ATT MTU where observable. Interrupt a download, reconnect to the same logger, and verify the complete retry.

## Coding standards and local review

- [x] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [x] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Download the same stopped trip on both phones and compare it with Link.
- [x] Interrupt, reconnect to the same logger and verify Retry returns the complete trip.
- [ ] Record negotiated ATT MTU where observable.

## Verification strategy

Run UI state tests and compare a stopped physical trip against Link on both phones. Capture the timestamps, values and retry outcome. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

An interrupted download must not surface as complete. Verify time basis and units. See the [risk register](../risks.md).

## Progress and decisions

- Current phase and last checkpoint — Physical acceptance and local integration were approved on 11 December 2026. Locally integrated as `1a74613c9`. All 129 focused regression tests passed after integration.
- Next action and remaining inputs — Physical empty trip, exact stopped-trip parity and negotiated ATT MTU remain pending under the approved physical scope. The companion API translation catalog update remains pending before opening a PR.
- Decisions or discoveries — M1-02 and M1-03 are DONE. Use the verified Nearby Logger selection and M1-03 reader. Link puts identity and status before trip details and shows download progress and cancellation. Propose UTC and Link CSV display precision while preserving decoder precision.

### Proposed implementation and verification

After the plan is approved and the M1-04 worktree is created, copy the existing ignored `.env.local` from the main Cimsense UI checkout into the task worktree for LogTag Dev UAT login prefills. Verify Git ignores the destination before using it. Keep the file contents out of logs, evidence and commits.

1. Start the trip read automatically after logger selection verifies identity. Show progress on a dedicated downloading screen. When the read completes, show the readings in the chart area of Logger Details. Use the existing native route, account and Devices permission guards, shared Cimsense header and Back behavior.
2. Reuse the M1-03 reader and typed errors. Coordinate scan, identity read and trip read cleanup so that no two native BLE operations compete. Show connecting, download progress, empty, complete and interrupted states. Retry uses a fresh read of the same serial. Cancel pending work on Back, background or team/session change and ignore late results.
3. Show identity and recorded status first, then interval, reading count and a virtualized text list with UTC timestamps and explicit channel units. Use Link-equivalent display precision, keep raw decoder precision, and handle invalid samples and temperature-only trips. Keep presentation reusable for History. Use existing translation keys where applicable and check new keys against the API catalog before proposing any companion update.
4. Run focused Jest and diff checks, then self-review. On both phones, verify navigation, team preservation, complete and empty states, cancellation and retry. Compare the same stopped trip with Link where available and record ATT MTU where observable. Use saved Link overlap for running-trip comparisons only. After physical acceptance, run full lint, type-check, Jest, web export and applicable native/simulator checks. Request separate authorization for local integration.

### Physical acceptance handoff

Use the supplied Link screenshots as the layout reference. The downloading screen centers progress and keeps Cancel near the bottom. Logger Details keeps the Cimsense title bar and Back fixed above one continuous stack of alternating rows with bold inline labels. The rows show the logger name, serial, MAC address, model, notes, firmware, protocol, UTC start and download times, recorded status, battery, configured start delay, logging interval, reading count, last recorded temperature, display units and Circular Buffer. Check those values against the Link reference where available. Empty trips do not display a start date as if a reading had been taken. The text Readings table follows in the chart area. Advertised live readings remain visible in Nearby Loggers.

Use the [development sign-in and install commands](../decisions.md#development-sign-in) from the M1-04 worktree. The local iOS Debug project already uses the same test bundle identifier as M1-03. Keep the existing generated project when building. No diagnostics flag is needed for Trip View.

1. On Android and iPhone, sign in to LogTag Dev UAT and select a test team. From Devices, open Nearby Loggers, select the logger, verify its serial in Logger Details and confirm the trip starts automatically. Check that a dedicated downloading screen shows progress and Cancel before Logger Details opens. After completion, verify readings sit below the logger information in the chart area.
2. Check the recorded status, interval, reading count, UTC timestamps and units. Compare the same stopped trip with a matching Link export when available. If the logger is running, compare only overlapping samples. Test zero readings if an empty logger is available.
3. Interrupt a download with Cancel while it is still reading, or move out of BLE range. Verify the interruption state and that no partial result appears. Restore range if needed and tap Retry. A complete trip should appear for the same serial. Record ATT MTU if available from the native logs.
4. Use Back to return to Nearby Loggers and then Devices. Check that the selected team stays the same and scan resumes after the read releases BLE.

## Definition of done

The task-specific acceptance checklist and applicable [quality gates](../verification.md#quality-gates) have supporting evidence. Required review findings are resolved or explicitly accepted. Record any authorized integration and the final result in this task file.

## Local handoff and evidence

- Base commit, task branch, worktree and commit — Base `d576b27d9` includes upstream `9df0dffef`. Task branch `feat/m1-04-trip-view` was committed as `1a74613c9` and fast-forwarded into `feat/haxo-16bt-support`. The existing integration lockfile edit was restored and verified byte for byte. The completed task worktree was removed and the task branch was retained.
- Changed files and summary — Added an inline Readings section to verified Logger Details at the user’s direction. Reused the existing route and navigation. Added read progress and results, BLE cleanup coordination, translations and focused tests. Physical testing used the ignored login prefill and a generated iOS Debug project using `com.naylin.cimsense.local`.
- Code references used and behavior preserved or intentionally changed — Checked Link `release/1.2.0` at `779dd74`, including Logger Details rows, Downloading View and logger text export. Reused the Cimsense Nearby Loggers flow, shared Header, UTC time formatter and M1-03 reader. Trip View uses one-decimal Link export rounding and leaves raw decoder values untouched.
- Coding-standard review outcome — Self-reviewed native and account scoping, navigation, BLE scan cleanup and subscription lifecycle, cancellation and stale results, display precision and translations. Fixed scoped lint findings and checked the final diff including new files.
- Commands and outcomes — `npm test -- --runInBand --watchman=false src/screens/haxo src/api/haxo` passed 89 tests across eight suites. Scoped ESLint, diff whitespace check and `plutil -lint` passed. Expo iOS prebuild with `--no-install` generated the local project without changes to package.json. See the [full verification record](../test-evidence/M1-04/full-verification.md) for full Jest, follow-up checks, type-check, lint, web export and Android/iOS Debug build results.
- Device, simulator or API evidence, as applicable — [iPhone physical evidence](../test-evidence/M1-04/README.md) shows automatic download, Logger Details, cancellation, Retry started, and rejection of a non-HAXO firmware reply. The user confirmed that iPhone Retry completes for the same serial and that Back returns to Nearby Loggers with scan recovery. Android screenshots confirm automatic download, Logger Details, cancellation, Retry started and rejection of a non-HAXO firmware reply. The user confirmed Android Retry completion for the same serial, Android Back and scan recovery, and team preservation on return to Devices on both phones. `catalog-drift.js check` found 45 new English keys missing from the current local API catalog and 16 unrelated pre-existing keys. A companion API catalog update is needed before opening a PR. The API checkout was not changed.
- Review findings, pending checks and next action — [Full verification and post-merge results](../test-evidence/M1-04/full-verification.md) include the approved physical limitations, remaining type-check diagnostics, the onboarding permissions assertion reproduced on the base, and the pending API catalog follow-up. Integration was local only.
