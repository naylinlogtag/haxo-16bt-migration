# M1-01 — Prove native BLE firmware and protocol reads

**Milestone** — M1

**Priority** — 1 in the [task registry](INDEX.md)

**Status** — `DONE`

**Readiness or integration** — Integrated locally as `b6cfc743a`.

**Latest verified result** — Both phones read firmware 15.0.A and protocol 19 from the same HAXO. Android scan worked with Location denied and recovered after Bluetooth was restored. 549 post-merge tests passed.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R01, R02, R16

**Depends on** — Local HAXO integration branch, [LogTag Dev UAT account and native setup](../decisions.md#development-sign-in), test team, physical HAXO-16BT, Android phone and iPhone

**Required capabilities and inputs** — Expo dev build, HAXO logger, Android, iOS and UAT

**Estimated complexity** — Medium. Planning estimate.

**Parallel execution** — Serial implementation. Read-only tracing can run in parallel.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Read and display the firmware and protocol versions of one nearby HAXO-16BT after Cimsense sign-in and team selection.

## Scope

Reuse the existing BLE manager and permission handling. Use a HAXO-specific native NUS client and a minimal app entry point. Keep logger operations read-only. Discovery refinements, trip download and logger writes follow in later tasks.

## UI pages

Keep the Devices entry labeled **Nearby Loggers**. Use a text-only button or an existing generic Cimsense scan icon; do not use the Bluetooth word mark or symbol on this action.

- **[Existing Devices tab](<../../cimsense-cloud-ui/src/app/(main)/(tabs)/devices.tsx>)** — After sign-in and team selection, add a labeled, native-only **Nearby Loggers** button directly below the **Search Devices…** and **Add Device** row, above the grid, refresh, sort and filter controls. Show it even when the selected team has no devices.
- **Navigation** — Open the page through **Devices → Nearby Loggers → Select logger**. Attach the button to the Devices tab. The Dashboard and Add Device wizard retain their existing controls and routes.
- **New Nearby Loggers page** — Show the minimum device selection, connection status, firmware version, protocol version and a recoverable error state. M1-02 expands the discovery controls. M1-04 adds the trip view.

## Implementation details

1. Add a thin, authenticated native entry point after team selection. Use only the discovery needed to connect to one HAXO for this task. Leave button selection and range controls to M1-02.
2. Follow the Link NUS connection setup and firmware request path. Check the version command and reply against the pinned firmware snapshot. Reuse Cimsense’s BLE manager, adapter readiness and applicable permission handling. Connect, discover NUS, subscribe to TX before writing on RX, and wait for a validated version reply with a bounded timeout.
3. Map service missing, denied permission, radio off, disconnect, timeout and invalid replies to clear outcomes. Release listeners and the connection on exit or retry. Use the simulator’s firmware reply as a parser fixture and capture real replies on both phones.

## Code references

- **Cimsense UI** · [Shared dashboard screen](../../cimsense-cloud-ui/src/screens/dashboard/Dashboard.tsx) — Check the native Devices toolbar and its reuse by Dashboard before placing the action.

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`util/connection/connection.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connection.ts) — NUS setup, TX subscription and UART dispatch.
- **LogTag Link** · [`util/connection/connectionCommands.ts:182`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connectionCommands.ts#L182) — firmware request and command writes.
- **LogTag Link** · [`util/connection/connectionParser.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connectionParser.ts) — reply assembly and firmware report dispatch.
- **Cimsense UI** · [`src/api/ble/bleManager.ts`](<../../cimsense-cloud-ui/src/api/ble/bleManager.ts>) — lazy native BLE manager.
- **Cimsense UI** · [`src/api/ble/adapterReady.ts`](<../../cimsense-cloud-ui/src/api/ble/adapterReady.ts>) — adapter readiness and fault outcomes.
- **Cimsense UI** · [`src/api/logtag/LogTagBleClient.ts`](<../../cimsense-cloud-ui/src/api/logtag/LogTagBleClient.ts>) — permission and session lifecycle patterns. Its LTM protocol serves Wi-Fi loggers.
- **Cimsense UI** · [`src/app/(main)/_layout.tsx`](<../../cimsense-cloud-ui/src/app/(main)/_layout.tsx>) — authenticated layout and team context.
- **Protocol and fixtures** · [Local HAXO references](../README.md#local-haxo-references).

## Acceptance checklist

- [x] Signed-in users can enter the flow after choosing a team. A signed-out user is prompted to sign in.
- [x] On Android, connect to the physical test logger, subscribe to NUS TX, send the version request on RX and display the firmware and protocol reply.
- [x] Repeat the version read on iPhone using the same logger. Record both results, the logger label, OS versions and build.
- [x] Disconnect cleanly. A Bluetooth-off, denied permission or failed read has a clear result and can be retried after recovery.
- [x] On native Devices, verify the labeled button appears below the search row and above the toolbar, including with an empty device list. Tap it and confirm it opens Nearby Loggers directly.
- [x] Verify that the existing Add Device wizard and Dashboard still behave as before. The web app starts without loading the native BLE module or showing the Nearby Loggers action.

## Coding standards and local review

- [x] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [x] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Open Nearby Loggers after sign-in and team selection.
- [ ] Connect to the same logger and confirm firmware and protocol.
- [ ] Turn Bluetooth off, confirm the recovery message, turn it back on and retry.

## Verification strategy

Stub NUS version replies and adapter failures in Jest. Run the web export and onboarding regression. Collect the same physical logger’s version reply from both native builds. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Verify subscribe-before-write, wrong service, timeout and cleanup. See RISK-01, RISK-02 and RISK-10. See the [risk register](../risks.md).

## Progress and decisions

- Current phase and last checkpoint — DONE on 2026-12-04 (Pacific/Auckland). The user authorized the local commit and merge. The integration branch passed the affected regression checks. Independent review is cleared and both phones read the same physical logger. The user confirmed the default LogTag Dev UAT team on both phones and physical HAXO-16BT `D01A001008YH`.
- Next action — Check M1-02 readiness when starting the next task. Use the updated local integration branch as its base.

### Legacy and firmware findings

- The pinned Link `useDeviceConnection.connected` starts the version request and owns a bounded retry sequence. `connection.ts` connects and discovers services, then monitors Nordic UART Service (NUS) TX. `requestFirmwareRevision` sends a write with response to NUS RX. Await TX subscription in Cimsense before writing.
- Link `reportcodec0.js` sends `54 00 07 A5`. The pinned firmware (`source/comm_defs.h`, `source/commsHandler.c`) returns report `04` with a three-byte payload for major, minor and communications protocol. Frames use a payload-length byte and an additive checksum that makes the full sum zero modulo 256. Link also decodes a two-byte legacy firmware payload with no protocol field. Its compatibility path does not provide the HAXO version pair required in this task.
- The current local Link release adds LTD capture and guards against callbacks after disconnect. The pinned NUS version command and report contract agree with the release for M1-01.
- Simulator evidence — The pinned DeviceSimulatorV2 package ran in HAXO mode with synthetic serial `X11A900000` and the bundled readings fixture. A Mac loopback WebSocket probe sent only the version request. It received `02 03 04 15 0B 13 C4` (firmware 15.0.B, protocol 19). The corrected probe exited successfully. This verifies the fixture bytes. Physical GATT results are recorded below. The in-app simulator loopback exercise remains unverified.

### Scoped implementation plan

1. Attach the localized Nearby Loggers action only from the Devices tab. In the shared dashboard screen, place it after the search row and before the device-list controls on native layouts. Keep it independent of device count. Keep the route thin under the authenticated layout, reuse Devices permission checks, require selected team context and guard native access on web.
2. Add the read-only transport and independent frame decoder under `src/api/haxo/`. Use the lazy BLE manager, adapter readiness helper and shared Android permission handling. Keep scan and connection operations bounded. Match peripheral, NUS service and TX characteristic for notifications. Validate framing, length, report type and checksum. Release scan, listeners, timers and connections on exit, error or retry.
3. Add a minimal Nearby Loggers screen for scan/select, connection status, the firmware and protocol values and recoverable errors. Keep discovery enhancements and logger writes in later tasks. Add localized UI keys and record the companion API i18n catalog work required by the catalog drift check.
4. Cover valid and fragmented fixture replies, malformed replies, service missing, adapter faults, disconnect, timeout, retry and cleanup with Jest. Check Devices placement, web exclusion and existing onboarding. Run lint, type-check, Jest, web export and native UAT acceptance on both phones. Request independent review once there is a diff with evidence.

## Definition of done

The task-specific acceptance checklist and applicable [quality gates](../verification.md#quality-gates) have supporting evidence. Required review findings are resolved or explicitly accepted. Record any authorized integration and the final result in this task file.

## Local handoff and evidence

[Goal evidence folder](../test-evidence/M1-01/README.md)

- Base commit — `8cb2758dfe72561e94047e10b94a9d0630a666b2`. `git fetch origin` succeeded and `origin/main` remained at this SHA. Local integration branch — `feat/haxo-16bt-support`. Task branch — `feat/m1-01-native-ble-firmware`. Worktree — `/Users/logtag/Documents/mine/haxo-ui-worktrees/haxo-m1-01`.
- Commit status and files — Local UI commit `b6cfc743a15bbe6f100e73d853bb1be81bae4286` on `feat/m1-01-native-ble-firmware`. The worktree is clean and the commit passed `git show --check`. The Devices tab supplies the native action to the shared Header. The new authenticated route and screen handle scan, selection, status, read and retry. The HAXO client and decoder are under `src/api/haxo/`. Shared adapter cleanup and Android permission checks, four UI locale bundles, and feature and regression tests are in scope. The original UI checkout retains its existing `package-lock.json` edit.
- i18n — Added `screens.nearbyLoggers` in all four UI locales and corrected two existing Fusion setup messages. The local API `frontend-keys.csv` needs the matching English keys and revised values for the existing CI catalog drift check. API catalog work requires separate scope.
- Device enumeration — `adb devices -l` and `xcrun devicectl list devices --timeout 8` succeeded with local device access. Android reported a physical Samsung SM-S928Q and Xcode reported a connected physical iPhone 12. The UAT credentials file is readable. The user confirmed sign-in is available on both phones and selected logger `D01A001008YH`. The user confirmed the default UAT team for both phones. Both phones completed the signed-in version-read flow. See the native results below.
- Review — The independent reviewer identified missing Android scan location checks, action order within the Header, a delayed iOS disconnect race, and shared manager restart risk. The independent reviewer rechecked the fixes and reviewed the subsequent Android permission change. The Fusion guidance correction resolved the final review finding. No actionable code findings remain. Physical version reads passed on both phones. Physical iOS radio recovery and the simulator loopback app exercise remain unverified. The authorized local integration is recorded below.

### Software evidence

| Check | Result |
| --- | --- |
| Cimsense UI lint | `EXPO_OFFLINE=1 npm run lint` passed with 0 errors and 62 warnings. The clean base produced the same counts. |
| Targeted Jest | `TZ=UTC npm test -- --no-watchman --runInBand --runTestsByPath …` passed 467 tests across 8 suites. Covered the captured fixture, scan and read failures, cleanup, iOS delayed disconnect, Android permission recovery, Devices entry and empty state, Header order, and translation key parity. |
| TypeScript | `npm run type-check` passed on a clean source snapshot of the final diff. After starting native Expo, the worktree check reported errors in existing generated-route consumers and a timer type in unchanged `pushNotificationNavigation.ts`. The four generated-route errors also reproduced against the clean base with generated Expo types. |
| Existing onboarding | 71 tests passed across Fusion Connect, the LogTag logger permission flow, and the web serial-first Add Device entry. |
| Android permission follow-up | 63 Jest tests passed for the Android 12+ permission path, Android 11 fallback, manifest plugin and shared onboarding permission checks. A further 46 tests passed for Fusion setup guidance and locale parity. |
| Full Jest sweep | `TZ=UTC npm test -- --no-watchman --maxWorkers=3` ran 1,237 suites. 18,357 tests passed and 3 were TODO. Three suites had four failing tests during this run. The two Device Detail suites hit 5-second timeouts and passed on an isolated rerun (22 tests). The branding suite could not bind loopback in the sandbox and passed on an approved local rerun (3 tests). The full run began before the final Android permission and Fusion copy changes. Focused tests cover those changes. |
| Web export | `npm run web:build` passed with the CI test API settings. The final diff exported HTML and JavaScript. |
| Web startup | Local headless Chrome booted `/devices` and `/devices/nearby-loggers` and redirected both signed-out routes to the login form. No uncaught browser errors. The Devices entry test also verifies the action is hidden for web. |
| Diff hygiene | `git diff --check` passed in both repositories. New UI files passed a whitespace check against an empty file. |

### Native verification

| Platform | Observed result | Pending |
| --- | --- | --- |
| Android physical phone | Built and installed Cimsense UI 1.64.0 on Samsung SM-S928Q, Android 17 (API 37). Verified the packaged Android manifest has the BLE `neverForLocation` flag and retains the Wi-Fi fine location declaration. ADB launched the updated bundle over USB, opened Devices → Nearby Loggers and scanned with fine and coarse location denied, and Bluetooth Scan/Connect granted. Selected physical logger `D01A001008YH`. The app displayed firmware **15.0.A** and protocol **19**. With Bluetooth off, the app showed the actionable radio message. ADB restored Bluetooth and the retry scan completed. Disconnect and denied-permission outcomes also passed Jest. | Existing Fusion Gateway and LogTag Wi-Fi logger discovery have automated regression evidence and still need physical coverage for the app-wide manifest flag. |
| Physical iPhone | The default dev ID failed signing because Xcode could not find a matching development profile. The user approved local test ID `com.naylin.cimsense.local`. Updated only the ignored generated Xcode project. Xcode built and signed version 1.64.0 with embedded UAT JavaScript. Expo stalled during installation and the first direct attempts timed out. After unlock, `devicectl` installed and launched the signed build using the CoreDevice identifier and a 90-second timeout. Phone was iPhone 12, OS 27.2.1. The user confirmed that Devices → Nearby Loggers displayed the logger and read firmware **15.0.A** and protocol **19** from `D01A001008YH`. | Radio-off recovery was verified on Android and in unit tests. No physical iOS radio recovery was reported. |
| iOS Simulator | The iPhone 17 Debug simulator build compiled with zero errors. | The integrated app exercise using the loopback adapter remains pending. The simulator fixture bytes were verified separately on Mac loopback. |

The user requested scanning without location on Android. HAXO uses Android's Nearby Devices permission on API 31 and later, and retains the required location fallback on Android 11 and earlier. Fusion and Wi-Fi onboarding keep their existing preflight. See [Android Bluetooth permissions](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions). The dev app's Location permission was revoked for the physical test.

Automatic approval review rejected starting Metro on the LAN because it could expose the development bundle to other devices. Android uses loopback port 8090 via ADB reverse. The signed iPhone test build embeds its JavaScript bundle.

### Local integration

- Fast-forwarded `feat/haxo-16bt-support` from `8cb2758df` to the reviewed commit `b6cfc743a15bbe6f100e73d853bb1be81bae4286` using `git merge --ff-only`. Verified the integration and task branches point to the same commit. Returned the dedicated worktree to the task branch after verification.
- On the integration branch, `TZ=UTC npm test -- --no-watchman --runInBand --runTestsByPath …` passed **549 tests in 13 suites**. Covered the HAXO decoder and BLE client, Android permission manifest, adapter readiness, Devices entry and Header order, Dashboard, UI locales and onboarding regressions. `git show --check` passed and the worktree was clean.

| Gate | Result | Evidence |
| --- | --- | --- |
| G1 Requirements readiness | Pass | Default UAT team, both phones and the same physical logger confirmed. |
| G2 Architecture readiness | Pass | Link NUS and pinned firmware contract traced. Read-only HAXO path and platform permissions reviewed. |
| G3 Implementation quality | Pass | Static and build evidence above, with baseline issues and individual reruns recorded. All affected post-merge suites passed. |
| G4 Functional verification | Pass | Task checklist supported by the two physical reads, Android recovery, signed-out web smoke and automated UI and fault coverage. |
| G5 Parity | Pass | Pinned fixture and physical reads agree with the version frame contract. Later trip, identity and upload requirements remain open in the parity matrix. |
| G6 Independent review | Pass | Findings resolved and re-reviewed. |
| G7 Traceability | Pass | Approved local commit and fast-forward verified. Registry, progress and the parity matrix updated. |
