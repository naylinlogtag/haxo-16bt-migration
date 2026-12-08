# M1-03 — Read and decode a protocol-19 trip

**Milestone** — M1

**Priority** — 3 in the [task registry](INDEX.md)

**Status** — `DONE`

**Repository** — `cimsense-cloud-ui`

**Requirements** — R02, R15

**Depends on** — [M1-01](M1-01-native-ble-firmware.md)

**Required capabilities and inputs** — Protocol-19 codec, fixtures and DevSimulatorV2

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — Parallel with M1-02 only with separate file ownership. Share no BLE hardware session.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Return a complete trip from the physical or simulator transport and report failed or incomplete downloads.

## Scope

Reuse the Link decoder where possible. Use the pinned firmware in [Local HAXO references](../README.md#local-haxo-references) for the wire protocol and the pinned DeviceSimulatorV2 package for loopback tests. Use one decoder for native BLE and the development-only WebSocket adapter.

## UI pages

- **No UI page in this task.** Implement the protocol client and decoder behind the Nearby Loggers flow. Its progress, success, empty and error results feed the Trip View in M1-04. Use the development simulator adapter or tests to exercise the decoder.

## Implementation details

1. Trace Link’s protocol-19 download from reply dispatch through status, settings and selected pages. Validate length and checksum as notification fragments arrive. Use the reported sensor option and sample count to identify required log pages and trim padding. Preserve complete raw status, EEPROM and log pages for the later LTD writer.
2. Track requested pages and assemble validated replies in page order. Handle replays and reject missing, invalid or wrong-session pages. Test empty logs, page boundaries, temperature-only data, invalid values and markers. Keep temperature, humidity, timestamps and time basis explicit in the decoded trip.
3. Feed the physical NUS transport and the pinned loopback adapter into the same parser. Verify every fixture pair and run a disconnect/timeout case where no completed trip is returned.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`hooks/useDeviceConnection.ts:402`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDeviceConnection.ts#L402) — page handling, duplicate reports and completion.
- **LogTag Link** · [`util/connection/connectionCommands.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connectionCommands.ts) — selected-page request and split writes.
- **LogTag Link** · [`util/connection/codec/reportcodec19.js`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/codec/reportcodec19.js) — protocol-19 report and page decoding.
- **LogTag Link** · [`ATIFileProcessing.TypeScript/src/atiData.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/ATIFileProcessing.TypeScript/src/atiData.ts) — HAXO channels, time and alarm decoding.
- **LogTag Link** · [`__tests__/atiParserIntegration.test.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/__tests__/atiParserIntegration.test.ts) — Link decoder regression cases.
- **Cimsense UI** · [`src/api/ble/adapterReady.ts`](<../../cimsense-cloud-ui/src/api/ble/adapterReady.ts>) — native session readiness around the decoder.
- **Protocol and fixtures** · [Local HAXO references](../README.md#local-haxo-references).

## Acceptance checklist

- [x] Read status, settings, notes, excursions and log pages. Validate checksums and record/page completeness.
- [x] Run the pinned HAXO simulator in seeded and empty-log modes through the development adapter. Match all 37 seeded temperature/humidity pairs in order. Check the first pair of 4.80 °C and 59.35 %RH and the five-minute interval.
- [x] Check empty and temperature-only trips, fragmented frames, invalid readings, markers and missing pages. An interrupted read produces no completed trip.
- [x] Check locked-device read behavior and record any errors. Mocked Android and iOS transports returned LOCKED.

## Coding standards and local review

- [x] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [x] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [x] Read the running physical trip on Android and iPhone. Check complete pages and compare overlapping timestamps and channel values with the saved Link exports.
- [x] Interrupt the read on both phones and confirm no partial trip is accepted. The fresh read must complete after retry. Capture Trip View evidence with M1-04.

## Verification strategy

Run protocol fixtures and the pinned loopback simulator. Compare seeded, empty, malformed and interrupted trips, then verify the physical decode with M1-04. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Check stale or missing pages and preservation of validated raw bytes for LTD. See RISK-03. See the [risk register](../risks.md).

## Progress and decisions

- Current phase and last checkpoint — DONE. User authorized and verified local integration completed on 8 December 2026. Commit `09891a446` fast-forwarded into `feat/haxo-16bt-support`. The affected post-merge Jest run passed all 400 tests and the task worktree was removed.
- Next action and remaining inputs — M1-04 can build on the completed trip reader. Capture physical Trip View evidence with M1-04.
- Decisions or discoveries — M1-01 and M1-02 are integrated locally. Pinned firmware allows version, serial and lock-status reads with PIN lock active and rejects trip reads. Link release LTD validation checks the two EEPROM settings sections with backup copies, verifies serial/count/rollover consistency and checks the current log generation's Fletcher checksum. M1-03 proposes carrying these checks and retaining full raw pages for the future LTD writer.

### Proposed implementation and verification

1. Reuse the existing HAXO native operation lifecycle and version/serial logic. In one read-only session, verify protocol 19 and the selected serial, check lock status, then read four settings pages, notes, status, four indexed excursion reports and the selected log pages. Share one streaming frame parser and trip decoder between native NUS and the pinned development-only loopback adapter. Send the simulator's selected-page request as two 34-byte writes and use the native write limit on each phone.
2. Validate report sizes, checksums, EEPROM identity and page addresses. Select only the required 128-byte log pages, using 64 stored words per page and all 508 log pages after rollover. Accept identical replays once, reject conflicting, unexpected or incomplete replies, and use fresh session state on retry. Validate the persisted log checksum before decoding. If status and memory disagree because a recording advanced, allow one bounded fresh snapshot before returning an error. Preserve raw physical page order and bytes, including padding, independently of decoded order and count.
3. Return typed progress, empty, complete and error outcomes to the future Trip View. Decode °C and %RH with an explicit UTC basis following Link, including interval, button start, soak, high-speed timing, invalid readings, stored markers and circular-buffer order. Carry raw status, EEPROM and log pages with retrieval time and offset for later LTD export.
4. Before physical acceptance, run focused Jest and diff checks and self-review Link parity, lifecycle and failure cases. Use a development-only test harness to exercise the decoder before the M1-04 screen exists. Run the pinned loopback package in its seeded and empty modes, with the full 37-pair fixture and five-minute spacing as the seeded reference. Inject faults with fixtures, including a lost page, a mid-read disconnect and the locked reply. After physical acceptance, run lint, type-check, full Jest, diff and applicable web/native checks. Capture the stopped-trip comparison and interrupted retry evidence on Android and iOS with M1-04. Local integration requires separate authorization.

### Current Link read inventory

Reference: `release/1.2.0` at `e4d6ea8`. The single-logger download reads firmware and protocol, lock state, four settings pages, notes, the full status report, all four excursion reports, applicable log pages and the serial. The batch download uses the same report types. For M1-03, verify the serial up front and use the EEPROM serial as a consistency check.

| Read | Information to capture |
| --- | --- |
| Firmware and serial | Major and minor firmware bytes, protocol revision, 10 stored serial bytes and full printed serial with check characters. Identify HAXO-16BT from the protocol identity. |
| PIN-lock status | Active or inactive and a typed error if the trip read is blocked. |
| EEPROM settings | All 512 raw bytes at `0x0000`, `0x0080`, `0x0100` and `0x0180`. Preserve primary and backup copies. These hold the stored name, serial, notes, settings and counters, alarm configuration, reading summary accumulators, first-configuration date, trip number, last-log and elapsed-time fields, device and manufacturing metadata, calibration tables, internal lock and firmware fields, and checksums. Keep internal or sensitive bytes out of verification logs. |
| Notes | All 23 payload bytes and the decoded logger note. |
| Status | Monitoring state, stored sample-word count, display units, airplane setting and delay, soak delay, start mode, log interval, battery percentage, high-speed logging, sensor option, button-start wait counter, invalid-complete flag, circular-buffer enable and rollover count, exit-monitoring button setting, MAC address, min/max temperature and humidity, and the six start timestamp fields. Preserve the full 44-byte frame. |
| Excursions | All four reports, including each index, temperature and humidity thresholds, duration, direction, trigger mode and completion state. EEPROM also contains each excursion count. |
| Log pages | The complete 128-byte contents of each required page, including padding and original word flags. Decode temperature and humidity where present, invalid words, button marks, download marks, excursion flags and high-speed timing. A trip with zero stored words and zero rollover needs no log pages. |

The Nearby Loggers scan supplies live advertisement data such as local name, RSSI, current temperature/humidity, button, logger-active and excursion flags. The connected read uses the dedicated protocol replies above. Retrieval time and UTC offset are taken from the phone. The development harness reports safe summary fields only.

### Physical acceptance through logs

See the [physical BLE evidence](../test-evidence/M1-03/README.md).

During Android acceptance, the user requested restoring the Add Device icon beside Search Devices on empty native teams. M1-03 includes that layout correction. Nearby Loggers keeps its own row below search.

1. Use the [native development commands](../decisions.md#development-sign-in) from the integrated Cimsense UI checkout. For Metro, keep the same dev/UAT environment and set `EXPO_PUBLIC_HAXO_TRIP_TEST=1` before starting it. The harness is available in a debug bundle after signing into an authorized team. Stay on the Devices page during this test because Nearby Loggers has its own active scan.
2. Open React Native DevTools for the phone and run `globalThis.haxoTrip.scan().then(console.log).catch(console.error)`. Run `globalThis.haxoTrip.read('BLE_ID_FROM_SCAN', 'PRINTED_SERIAL').catch(console.error)`. Use the same stopped logger on both phones. Compare the `[HAXO trip]` summary with the Link download. Check serial, firmware, status, validated settings and excursion counts, expected and validated log pages, reading count, interval, first and last timestamps in UTC, and the first, middle and last channel values.
3. For a deterministic interruption, run `globalThis.haxoTrip.read('BLE_ID_FROM_SCAN', 'PRINTED_SERIAL', 1).catch(console.error)`. Expect `CANCELLED` with `completed: false` after the first validated log page. A Bluetooth-off or out-of-range interruption is also suitable and can return `DISCONNECTED`. Restore Bluetooth if applicable, then read the same logger again without the third argument. Expect a complete trip matching the first read. Check a locked device if an existing PIN-locked test logger is available.
4. Share the relevant `[HAXO trip]` summaries for Android and iOS. For later loopback verification, use the simulator package's iOS Simulator instructions and run `globalThis.haxoTrip.simulate().catch(console.error)` with the seeded server, then repeat with an empty server. The seeded summary includes all fixture readings for comparison.

### Saved LogTag Link reference

The user supplied existing Link exports in [ATILB-267](../../mine/test-evidence/LogTag-Link/ATILB-267) and cannot stop the running logger or provide a fresh Link capture. Use these files for overlapping readings during physical acceptance. The Android and iPhone Link CSVs agree on all 241 shared rows. The Android batch LTD contains 243 readings and 12 markers, compared with the later Cimsense Android read of 275 readings and 13 markers. Link CSV timestamps and raw LTD values match the two overlapping Cimsense samples visible in the log: 00:24:08 UTC at 26.65 °C and 54.25 %RH, and 11:49:08 UTC at 22.20 °C and 55.75 %RH on 7 December 2026. Both use a 5-minute interval. The Cimsense last sample at 23:14:08 UTC is later than the latest Link reference sample at 20:34:08 UTC. Full stopped-trip parity remains pending.

## Definition of done

The task-specific acceptance checklist and applicable [quality gates](../verification.md#quality-gates) have supporting evidence. Required review findings are resolved or explicitly accepted. Record any authorized integration and the final result in this task file.

## Local handoff and evidence

- Base commit, task branch, worktree and commit — Based on `25688c4c8`. Task branch `feat/m1-03-trip-decoder` and integration branch `feat/haxo-16bt-support` both point to `09891a446`. The task worktree was removed after verification. The integration checkout retained its existing lockfile edit, identical prefills and local iOS Debug bundle ID.
- Changed files and summary — `src/api/haxo/` contains the shared session, validator and decoder, native and loopback adapters, diagnostics and focused regression tests. The authenticated main layout registers the opt-in harness for native development bundles.
- Code references used and behavior preserved or intentionally changed — Read the pinned Link `cf2ef4e` download flow and protocol codec, release tip `e4d6ea8` capture and validation, the firmware `b1ab14e` report and memory layouts, and the simulator package `16b85fd` adapter and fixture. Cimsense entry point is `src/api/haxo/HaxoBleClient.ts` with `src/api/haxo/versionProtocol.ts` and the shared BLE adapter lifecycle. The proposed model keeps invalid values and stored markers explicit and reuses Link's later exact page-count rule at page boundaries.
- Coding-standard review outcome — Self-reviewed protocol field offsets and completeness, Link decoding and LTD capture parity, handling of byte copies, time and units, native write limits, cancellation, stale-reply rejection and guard conditions for the harness. Tightened cancellation during native cleanup and added full session bounds to loopback. Physical BLE evidence was accepted, and seeded and empty loopback verification passed.
- Commands and outcomes — `git fetch origin` and the authorized local merge succeeded. `npm ci --include=optional --prefer-offline --no-audit --no-fund` installed dependencies; the Husky setup could not write the shared Git config under the sandbox. `npm test -- --runInBand --watchman=false src/api/haxo src/screens/haxo/NearbyLoggersEntry.test.tsx` passed 62 tests across five suites on Node 26.13.1. The first Jest attempt hit a sandbox restriction in Watchman. `git diff --check` and whitespace checks on the new files passed. Full results and follow-up reruns are in the [verification evidence](../test-evidence/M1-03/full-verification.md).
- Device, simulator or API evidence, as applicable — Jest matched all 37 seeded pairs using protocol fixtures. User-supplied physical Android log for active logger D01A001008YH (firmware 15.0.A, protocol 19, state 4) reported complete. It validated 4 settings pages, 4 excursion reports and all 9 expected log pages. It decoded 576 stored words into 275 readings and 13 markers at a 5-minute interval. First reading 2026-12-07T00:24:08Z, 26.65 °C, 54.25 %RH. Last reading 2026-12-07T23:14:08Z, 23.45 °C, 45.95 %RH. Android interruption and retry passed on the same running logger. The interrupted read returned CANCELLED and completed: false. The fresh read completed with all 10 expected log pages validated, 582 stored words, 277 readings and 14 markers. Its last reading was 2026-12-07T23:24:08Z at 23.15 °C and 47.30 %RH. The user also supplied a complete physical iPhone read on the same running logger. It validated all 10 expected log pages, 4 settings pages and 4 excursion reports, and decoded 286 readings and 14 markers from 600 stored words at a 5-minute interval. The iPhone first and middle UTC samples matched the saved Link CSV timestamps and raw LTD values exactly (00:24:08 at 26.65 °C and 54.25 %RH, and 12:19:08 at 22.10 °C and 56.30 %RH on 7 December). iPhone cancellation returned CANCELLED and completed: false. The fresh connection completed with its one expected page validated, but the same logger reported 2 stored words and one reading at 2026-12-08T00:13:08Z (23.40 °C, 51.40 %RH) versus 600 words and 286 readings before cancellation. The read-only command sequence and disconnect path contain no logger mutation command. The iPhone rerun again returned CANCELLED with no completed trip, then successfully validated its one expected page and returned the same 00:13:08Z reading at 23.40 °C and 51.40 %RH. This confirms iPhone cancellation and retry on the current trip. The cause of the earlier trip change remains unconfirmed. The user directed us to skip matching later snapshots across phones because the logger is recording. Physical evidence for each phone is its own complete read, cancellation with no completed trip, and successful fresh retry. The saved Link overlap remains the parity evidence for the earlier trip. The stopped-trip comparison remains unverified. The user approved the running-logger physical evidence. The pinned simulator package passed both seeded and empty loopback cases through the app adapter on Node. `xcrun simctl list runtimes` could not connect to CoreSimulatorService during planning.
- Review findings, pending checks and next action — [Full verification and post-merge results](../test-evidence/M1-03/full-verification.md) are recorded. Stopped-trip parity remains unverified under the accepted running-logger scope. Nothing was pushed.
