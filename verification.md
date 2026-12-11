# Verification

## Feature parity matrix

Each row links to the owning task and its **Code references** for the pinned legacy and current target implementation. Use the task checklist to record detailed expected and observed results. Implementation status is separate from evidence. Update these rows after verification. Allowed parity statuses are Not verified, Passed, Failed, Partially verified, Blocked and Approved difference. An approved difference requires a decision link and verification of the approved target behavior.

| Requirement | Task and source references | Expected target behavior | Implementation | Verification method | Result | Known differences | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R01 Discovery and identity | [M1-01](tasks/M1-01-native-ble-firmware.md), [M1-02](tasks/M1-02-discovery.md) | Read a valid firmware and protocol reply. Match label and button-selected serial, filter scan range and recover after permission failures. | Version read integrated. Scan identity and range work pending. | Physical Android/iOS, simulator fixture and Jest | Partially verified | Android 12+ HAXO scan uses Nearby Devices permission. | Both phones read firmware 15.0.A and protocol 19. [M1-01 evidence](tasks/M1-01-native-ble-firmware.md#local-integration) |
| R02 Trip read | [M1-01](tasks/M1-01-native-ble-firmware.md), [M1-03](tasks/M1-03-trip-decoder.md), [M1-04](tasks/M1-04-trip-view.md) | Match complete trip pages, ordered samples and timestamps. Reject incomplete output. | Version transport integrated. Trip read pending. | Known Link trip, simulator, interrupted physical read | Not verified | — | [M1-01 evidence](tasks/M1-01-native-ble-firmware.md#local-integration) for the version transport only. |
| R03 Details, charts and excursions | [M1-04](tasks/M1-04-trip-view.md), [M3-03](tasks/M3-03-details-and-sharing.md) | Show required details, marks, alarms, extrema and MKT using the saved trip. | Not started | Link comparison, formatter tests, Android/iOS views | Not verified | Cimsense uses its own UI components. | Pending |
| R04 Offline History and optional location | [M3-01](tasks/M3-01-history.md) | Reopen saved trips offline for the original user. Location is optional. | Not started | Offline restart on both phones and storage tests | Not verified | Offline History follows Cimsense sign-in. | Pending |
| R05 Export and sharing | [M3-03](tasks/M3-03-details-and-sharing.md) | TXT, CSV and PDF preserve values, units and time basis. | Not started | Compare files shared on Android and iOS | Not verified | — | Pending |
| R06 Single-logger configuration | [M2-02](tasks/M2-02-deploy-start-stop.md) | Check eligibility and verify all required settings before Start. | Not started | Mock/simulator failures and independent physical read-back | Not verified | — | Pending |
| R07 Start and Stop Monitoring | [M2-02](tasks/M2-02-deploy-start-stop.md) | Send Start once. Verify transitions and Stop with fresh status for the same serial. | Not started | Simulator and physical write/read-back tests | Not verified | — | Pending |
| R08 Profiles and four alarm slots | [API-01](tasks/API-01-haxo-profile-api.md), [M2-01](tasks/M2-01-profiles.md), [M2-02](tasks/M2-02-deploy-start-stop.md) | Persist a reusable profile. Distinguish unchanged, disabled and configured slots. | Not started | Profile contract and four-slot read-back | Not verified | Potential API field gaps remain open. | Pending |
| R09 Batch operations and groups | [M3-04](tasks/M3-04-batch-and-groups.md) | Operate by serial, isolate failures and cancel future batch work. | Not started | Synthetic multi-logger and a physical run | Not verified | — | Pending |
| R10 Fixed Asset monitoring | [M3-05](tasks/M3-05-fixed-assets-and-settings.md) | Display live values and excursion state and download the intended device. | Not started | Timed advertisement and physical checks | Not verified | — | Pending |
| R11 Team registration | [M2-03](tasks/M2-03-registration-rename.md) | Register the correct model and serial once with its intended team. | Not started | Native and compatibility route test; rerun registration | Not verified | Cimsense selected team and auth. | Pending |
| R12 Device rename | [M2-03](tasks/M2-03-registration-rename.md) | Sync and cache the friendly name for the selected team and serial. | Not started | Two phones, role/area access and offline cache | Not verified | Area-policy result is pending. | Pending |
| R13 LTD upload and retry | [API-02](tasks/API-02-ltd-import.md), [M3-01](tasks/M3-01-history.md), [M3-02](tasks/M3-02-cloud-upload.md) | Save the exact LTD, import and compare a real stopped file, and retry without duplicate or cross-team visibility. | Not started | LTD binary fixture, API tests, Drive and two-team integration | Not verified | Use Cimsense LTD import rather than legacy TCP. | Pending |
| R14 Field settings and support | [M1-02](tasks/M1-02-discovery.md), [M3-05](tasks/M3-05-fixed-assets-and-settings.md) | Persist scan, display and field preferences and provide appropriate diagnostics. | Not started | Restart and settings/diagnostic checks | Not verified | — | Pending |
| R15 Locked devices and recovery | [M1-03](tasks/M1-03-trip-decoder.md), [M2-02](tasks/M2-02-deploy-start-stop.md), [M3-06](tasks/M3-06-recovery.md) | A failed operation preserves the prior trip. Confirm only supported recovery explicitly. | Not started | Injected faults plus approved disposable-trip test | Not verified | — | Pending |
| R16 Session and team handling | [M1-01](tasks/M1-01-native-ble-firmware.md), [M3-02](tasks/M3-02-cloud-upload.md) | Gate signed-out entry. Bind upload retries and access to the original user/team. | Signed-in Nearby Loggers entry integrated. Upload retry handling pending. | Native team context, signed-out web smoke, Jest and future upload tests | Partially verified | Signed-out use is deferred. | Signed-out entry redirected to login. [M1-01 evidence](tasks/M1-01-native-ble-firmware.md#local-integration) |

## Quality gates

Follow the [phase order](workflow.md#one-task-per-run). Before self-review, run only minimal focused checks. Run full required verification after human physical acceptance. The user performs hands-on physical checks and supplies screenshot evidence; agents record the results and keep missing checks pending.

Record **Pass**, **Fail**, **Blocked**, or **N/A** for each applicable gate. A pass has evidence. A fail has an observed discrepancy. A blocker names the missing input and what will unblock it. Use N/A only when the task scope makes the check irrelevant, with a reason. Pending or unavailable checks cannot pass.

| Gate | Evidence required |
| --- | --- |
| G1 Requirements readiness | Task scope, dependencies, inputs, acceptance and ownership confirmed |
| G2 Architecture readiness | Target design and source contracts traced. Required approvals recorded |
| G3 Implementation quality | Actual static, type, unit and applicable build checks. Review against target repo standards |
| G4 Functional verification | Expected and observed task acceptance, platform outcomes and failure/retry cases |
| G5 Parity | Link comparison or documented approved difference, with integrity and compatibility checks |
| G6 Code self-review | Review results with file/line evidence. Critical/high findings resolved or explicitly accepted by the user |
| G7 Traceability | The task file records status, approvals, decisions, linked evidence and the next action. Authorized integration is recorded where applicable |

Review coding standards even when automated checks are unavailable. Record baseline failures separately and investigate any new failures. Keep superseded verification evidence with its build or branch context.

## Android verification with ADB

Use ADB first for Android device discovery, installation and launch checks, UI inspection, screenshots and focused logs. Start with `adb devices -l`. If ADB is absent from PATH on this Mac, use `/Users/logtag/Library/Android/sdk/platform-tools/adb`. Select the intended emulator or phone with `adb -s` and its device serial when more than one is attached.

If ADB reports that its local listener cannot start with `Operation not permitted`, check the session's sandbox permissions. If available, request permission to run ADB with local socket access and retry once. If access remains blocked, record the exact error and continue independent checks. A listener error does not establish that a device is absent.

Use the emulator for installation, navigation and UI checks. Use a physical Android phone and the same HAXO-16BT used on iOS for the required BLE acceptance. ADB enumeration confirms device visibility only. Record sign-in, team selection and BLE replies separately.

## Manual hardware checklist

Use the task checklist for exact acceptance. Record Android and iOS separately for the same logger where required. A mock or loopback run provides protocol evidence. Physical BLE evidence requires a phone and logger.

- [ ] Verify exact native build and authorized UAT/Devtest target, test team access, device serial, firmware, protocol and safe starting state.
- [ ] Check Bluetooth off/permission denied, scan and button discovery, selection, NUS connect, firmware reply, and disconnect or reconnect.
- [ ] Verify observed MTU and timeout behavior when available, an interrupted download, and a complete retry. Compare page/reading count, units, timestamps and values against a Link reference.
- [ ] Use an approved disposable trip for profile writes, Start and Stop. Verify read-back and fresh same-serial state, including lost replies. Preserve the previous trip when required.
- [ ] Verify offline reopening, diagnostics and share output, and supported recovery as applicable. Obtain explicit approval before a Clear or other destructive action.
- [ ] Verify authorized cloud import, retry, team visibility and denied cross-team access where required. Keep the actual receipt reference and upload count.

## Physical BLE scenarios by goal

Run the applicable scenarios on a physical Android phone and iPhone, using the same HAXO-16BT in turn unless the scenario needs more than one. Record each phone's result separately in the goal evidence folder. A fixture does not replace a required physical check. Mark unavailable scenarios pending; do not check them off. These are verification scenarios for the existing task scope, not new features.

- [M1-01](tasks/M1-01-native-ble-firmware.md#physical-ble-scenario-checklist)
- [M1-02](tasks/M1-02-discovery.md#physical-ble-scenario-checklist)
- [M1-03](tasks/M1-03-trip-decoder.md#physical-ble-scenario-checklist)
- [M1-04](tasks/M1-04-trip-view.md#physical-ble-scenario-checklist)
- [M2-01](tasks/M2-01-profiles.md#physical-ble-scenario-checklist)
- [M2-02](tasks/M2-02-deploy-start-stop.md#physical-ble-scenario-checklist)
- [M2-03](tasks/M2-03-registration-rename.md#physical-ble-scenario-checklist)
- [M3-01](tasks/M3-01-history.md#physical-ble-scenario-checklist)
- [M3-02](tasks/M3-02-cloud-upload.md#physical-ble-scenario-checklist)
- [M3-03](tasks/M3-03-details-and-sharing.md#physical-ble-scenario-checklist)
- [M3-04](tasks/M3-04-batch-and-groups.md#physical-ble-scenario-checklist)
- [M3-05](tasks/M3-05-fixed-assets-and-settings.md#physical-ble-scenario-checklist)
- [M3-06](tasks/M3-06-recovery.md#physical-ble-scenario-checklist)
- [API-02](tasks/API-02-ltd-import.md#physical-ble-scenario-checklist)
- [QA-01](tasks/QA-01-regression.md#physical-ble-scenario-checklist)

## Evidence to record

- Record the date, task, local commit, build variant, platform and OS. Include firmware, protocol version, logger state and serial when relevant.
- For automated checks, record the command, result and tested scenarios. For simulator runs, use the pinned package in [Local HAXO references](README.md#local-haxo-references). Record the package, fixture or empty-log mode, tested behavior and whether the run used iOS Simulator over loopback. Label each result Static, Mocked, Simulated, Integration or Physical. Reserve Android and iOS physical BLE results for phone-and-logger tests.
- For physical BLE, record Android and iOS separately. Record the same logger and the comparison trip, count, timestamp basis and result where relevant.
- For cloud checks, record the environment, team access result, import count and comparison values. Keep credentials and session tokens out of test evidence.
- Save screenshots, relevant logs and test results for each goal in the [tracker evidence folder](test-evidence/README.md). Link the goal folder from the task handoff. Use [QA-01](tasks/QA-01-regression.md) to verify coverage at the end.
