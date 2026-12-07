# M1-02 local evidence

**Date:** 2026-12-07 (Pacific/Auckland). **Base:** `44bee2ca4fdbc3a2a4274e5ec3f721c7a903bf56`. **Build:** Cimsense Cloud UI 1.64.0 dev, LogTag Dev UAT. The uncommitted task worktree is recorded in the [task](../../tasks/M1-02-discovery.md#local-handoff-and-evidence).

| Check | Result |
| --- | --- |
| Locked dependencies | Node 20.20.2, `npm ci --include=optional`: passed. |
| Focused Jest | [423 tests passed, 8 suites](jest-focused.log). Includes live updates, all three range settings, stale rows, two identities, latched versus fresh press, response choice, radio-off recovery, stop before connection, same-session serial, Devices placement and i18n. |
| Full Jest | The [full serial run](jest.log) recorded 18,360 passed, 14 failed and 3 todo. Three i18n failures from this change were fixed and cleared in the final focused run. Date-related failures reproduced on the unchanged base, and [all five date suites pass in UTC](jest-tz-utc.log). The one onboarding permissions failure reproduces on the [base](permissions-base.log) and [final code](unrelated-final-rerun.log). A [parallel UTC repeat](jest-final-utc.log) was stopped after unrelated timeouts; those DeviceDetailView suites passed in the serial run, and asset readings passed in the final serial rerun. |
| ESLint | Direct repository ESLint on `src`: [0 errors, 62 warnings](lint.log), identical to [base](lint-base.log). Expo's npm wrapper failed to invoke ESLint under the installed npm; the direct check uses the repo's ESLint configuration. |
| TypeScript | [Task](type-check.log) and [base](type-check-base.log) report the same five errors in CalibrationTab, ProbePanel and pushNotificationNavigation. No errors in task-owned files. |
| Whitespace | `git diff --check` and checks for each new file: no whitespace diagnostics. |
| i18n | [23 added/reworded keys match the local API catalog](catalog-check.log). Catalog shape validated; no API changes. |
| Web | [Web export passed](web-build.log) with local prefills excluded. Browser startup reached the signed-out login form. Authenticated Dashboard/web and narrow native layout checks still need physical or authenticated evidence. |
| Independent review | The reviewer raised three findings: radio-off recovery during an owned scan, unavailable responders and late single press, and wording for Active versus Logging. All three fixed and cleared on re-review. |
| Android physical | ADB detected the Samsung SM-S928Q, connected the installed development client to the task bundle via USB, and verified the email and masked password were both prefilled. It reloaded the final reviewed bundle. The phone returned to the system lock screen before the signed-in scan-list check; no sign-in tap was submitted, and no values were retained in evidence. BLE acceptance and screenshots pending. |
| iOS physical | The default bundle ID lacked a valid profile. The user approved the local-only ID and generated AppDelegate change. Xcode built and signed the embedded debug bundle; both test prefills were confirmed in the artifact without printing values. The UDID-based install timed out; [CoreDevice ID install and launch passed](ios-device-install.log) on the physical iPhone 12. The installed build predates only the final German/Dutch status labels and the invariant °C wording change. On-device login, BLE acceptance and screenshots are pending. |

**iOS retry:** Expo later failed at `Connecting to: Log’s iPhone` with `Error: null`. The newer 11:38 debug bundle passed signature verification and was installed and launched directly using the iPhone's CoreDevice ID. Both local login prefills were verified in the new bundle. Physical BLE acceptance is still pending.

**UI follow-up:** 14 focused tests passed, including range settings, the passive button highlight, and clearing the highlight on Rescan while keeping readings. Targeted ESLint and the app diff check passed. Independent re-review cleared the highlight finding. No build or physical tests were run for this revision; the user will test it manually.

## Settings follow-up

- On the task branch at the recorded base, `npm test -- --runInBand --silent src/screens/haxo src/screens/team/__tests__/teamTabs.test.ts` using Node 20 passed **30 tests in 4 suites**. `git diff --check` passed.
- The full independent review found that generic Back could return to Dashboard on a direct link. The route now targets Devices explicitly; the reviewer confirmed the fix, with no remaining actionable finding.
- No new native build or device tests were run. For acceptance, use the [native UAT commands](../../decisions.md#development-sign-in) from the task worktree. On Android and iOS, change **Settings → Nearby Loggers → Read range**, return to **Devices → Nearby Loggers**, and confirm a new scan uses the range and Back returns to Devices. Capture the Settings tab and scan results, then complete the remaining [physical checklist](../../tasks/M1-02-discovery.md#acceptance-checklist). The setting is retained until the app process restarts. Full verification waits for human acceptance.

| Gate | Result |
| --- | --- |
| G1 Requirements readiness | Pass: scope, ownership, current integration base and previously proved UAT test inputs recorded. |
| G2 Architecture readiness | Pass: Link/firmware contracts and target design recorded. |
| G3 Implementation quality | Focused checks pass; full-suite and TypeScript base issues are recorded above. |
| G4 Functional verification | Pending physical: signed-in navigation, empty-team and longer-label layout, advertisements, radio/permissions, selection and screenshots. |
| G5 Parity | Pending physical: compare Link and Cimsense on the same HAXO. Synthetic two-identity, range and serial cases pass. |
| G6 Independent review | Pass: all findings resolved and cleared on re-review. |
| G7 Traceability | Checkpoint and evidence updated. Local integration not authorized or performed. |

**Approved row follow-up:** Nearby Loggers stays in a dedicated row on native Devices. Detected Devices uses alternating flat rows with full-row highlight. 351 focused tests (Header, Dashboard, NearbyLoggers, and Entry), targeted ESLint, diff check, and independent review passed. No build or physical check was run.

**Approved column follow-up:** Aligned Name, Status, Temp and Humidity columns, exact Link humidity icon, and smaller excursion and stale notes. Twelve focused UI tests and 40 locale tests passed; targeted lint and diff check passed. Independent review cleared. No native visual check was run.

**Connection and details follow-up:** 64 focused tests initially passed, with targeted lint and diff check. Independent review identified a missing cue for the first live button packet; the fix passed 16 focused tests and diff check and cleared re-review. No device/build checks ran for this revision. On both phones, test passive press, explicit connection, Cancel/Retry, and verify Logger Details serial against the label.

**Continuous listening follow-up:** 46 focused BLE\/screen tests passed with targeted lint and diff check. Review found missing empty guidance; the localized fix passed 47 focused screen\/locale tests and cleared re-review. No native tests or builds were run. Physical acceptance: wait more than 18 seconds on each phone, then press the logger without Rescan; check passive highlight, then confirm the Details Back arrow returns to the list and resumes listening.

**Stale row follow-up:** Like Link, missing advertisements no longer expire a detected row. The stale note remains until the next advertisement. Android scan mode and Read range are unchanged. 16 focused tests, diff check and independent review passed; Android retest pending.

**Physical screenshots supplied (2026-12-07):** 16 images from iPhone and Android. Reviewed the empty-team Devices entry, passive scan button cue, and Logger Details on both platforms. The [iPhone button cue](01-iphone-03-scan-button-pressed.png) and [Android button cue](02-android-03-scan-button-pressed.png) show the full-row highlight. Both [iPhone details](01-iphone-08-detail.png) and [Android details](02-android-08-detail.png) show verified serial `D01A001008YH`, firmware `15.0.A`, and protocol `19`. The Android cue screenshot shows other rows still listed with Not seen recently. Screenshots alone do not prove the elapsed scan time, printed-label match, Read range changes, or background/Back behavior. See the separate acceptance record below.

**Physical acceptance (2026-12-07):** The user confirmed the latest build on both Android and iOS passed the requested checks: the verified serial matched the printed label, the logger button was detected after more than 18 seconds without Rescan, Read range worked, and Back/background behavior was correct. Timing, printed label and navigation are user-observed results rather than claims from the screenshots. Full verification started; other checklist scenarios without specific evidence remain unverified.

The [iPhone connecting screen](01-iphone-07-connecting.png) and [Android connecting screen](02-android-07-connecting.png) also show the same target serial and Cancel action. The images do not establish that Cancel or Retry was exercised.

### Verification after physical acceptance

- **Mocked:** [Focused Jest rerun](final-jest-task-rerun.log) passed 526 tests across 16 suites. The two test-only `rerender` calls now pass `undefined` explicitly; independent re-review found no issues. Production code did not change.
- **Static:** [ESLint](final-lint-rerun.log) passed with 0 errors and 62 existing warnings. [TypeScript](final-type-check-rerun.log) still reports five baseline errors and no task-specific errors. [Diff check](final-diff-recheck.log) passed.
- **Build and smoke:** [Web export](final-web-build.log), [signed-out web smoke](final-web-browser-rerun.log), and [Android and iOS Metro exports](final-native-metro.log) passed. Authenticated web, native binary builds, and additional physical tests were not run.
- **Catalog:** [Local API catalog comparison](final-catalog-check.log) passed the shape check but flagged 15 missing keys and one wording mismatch. The [committed API baseline comparison](final-catalog-committed.log) flagged all 36 task additions or wording changes. The [live local catalog rerun](final-catalog-rerun.log) passed for all 36 keys. The matching API catalog remains uncommitted; no API files were changed in this pass.
- **Full suite:** [Serial Jest](final-jest.log) finished: 18,399 tests passed, 1 failed and 3 todo (1,239 of 1,240 suites passed). The only failure, the onboarding Bluetooth permission assertion, was reproduced on the [unchanged baseline](final-permissions-baseline.log).

### Android Bluetooth toggle follow-up

- **Physical, before fix (user):** Bluetooth busy appeared with the Samsung Bluetooth scan panel left open after toggling Bluetooth. Tapping Done in that panel, then Rescan in Nearby Loggers, recovered detection.
- **ADB and source inspection:** The BLE module logged scan stop during adapter shutdown and later adapter-on checks. The installed Android BLE module can skip scan cleanup when the adapter is no longer enabled; its adapter-state check clears the scan flag in turning-off and off states. These findings do not establish that Samsung's discovery itself blocked the app.
- **Mocked, after fix:** `TZ=UTC npm test -- --runInBand --silent src/api/haxo/HaxoBleClient.test.ts src/screens/haxo/useNearbyLoggers.test.tsx` passed 33 tests. The regression models native stop succeeding while leaving the scan flag active and verifies that HAXO can start a new scan afterward.
- **Static:** Focused ESLint on the two changed files and Git diff checks passed. No native build or repository-wide verification rerun for this follow-up.
- **Physical retest (user):** Recovery worked on [Android: Bluetooth off](03-android-01-bluetooth-off.png) → [scanning again](03-android-02-bluetooth-on.png) and [iPhone: Bluetooth off](04-iphone-01-bluetooth-off.png) → [scanning again](04-iphone-02-bluetooth-on.png). This is Bluetooth adapter off/on recovery, not app permission denial and re-granting.
- **Mocked, after physical acceptance:** `TZ=UTC npm test -- --runInBand --silent src/api/haxo src/screens/haxo` passed all 66 tests across 6 suites.

### Android app permission follow-up

- ADB `dumpsys package com.cimsense.cloudui.dev` reported `granted=false` and `USER_FIXED` for Bluetooth Scan and Connect. The device state was not changed.
- Nearby Loggers offers **Open Settings** alongside the Android permission message. The button opens app settings only when tapped; foreground scans continue to check permission without prompting.
- `TZ=UTC npm test -- --runInBand --silent src/screens/haxo/NearbyLoggers.test.tsx src/screens/haxo/useNearbyLoggers.test.tsx` passed all 21 tests across 2 suites. Physical retest pending.

**Physical acceptance:** The user confirmed recovery works on both phones and supplied screenshots: Android [permission message](05-android-01-permission.png), [Settings](05-android-02-settings.png), [Allow](05-android-03-permission-allow.png), and [system prompt](05-android-04-permission-prompt.png); iPhone [permission message](06-iphone-01-permission.png), [Settings](06-iphone-02-setting.png), and [Allow](06-iphone-03-permission-allow.png). After acceptance, all 70 HAXO client and screen tests passed across six suites, and the diff check passed.

### Local integration

Commit `3a69e75e2fddde7446942593faff5357c516c520` was fast-forwarded into `feat/haxo-16bt-support` after approval. The commit lint hook reported 0 errors and 62 warnings. Post-merge [UI regressions](post-integration-jest.log) passed 531 tests across 16 suites; [onboarding permission tests](post-integration-permissions.log) passed 43 tests. The integrated commit passed the diff check. The existing UI lockfile edit was preserved byte-for-byte. The API catalog was not changed or committed, and nothing was pushed. The M1-02 task worktree was removed after preserving its environment file as an ignored backup in the main UI checkout.
