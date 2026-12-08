# M1-03 full verification

Physical acceptance was approved on 8 December 2026. Verification used the M1-03 worktree based on integration commit 25688c4c8 and Node 26.13.1.

| Check | Result |
| --- | --- |
| Pinned simulator, seeded and empty | Passed using the app adapter and parser over localhost. The Node harness stubbed the iOS platform checks. All 37 seeded pairs and UTC timestamps matched. Empty mode returned zero readings and zero log pages. [Loopback output](simulator-loopback.txt) |
| `npm run lint` | Passed after fixing formatting in task files. Zero errors, 62 warnings. |
| `npm run type-check` | Five errors remain. Output is identical on integration commit 25688c4c8. The errors are in CalibrationTab, ProbePanel and pushNotificationNavigation. |
| `CI=1 EXPO_NO_TELEMETRY=1 npm run web:build` | Passed. Expo exported the static web build. The configured login prefill literals were absent from the emitted files. |
| iOS Simulator Debug build and launch | Passed. Xcode built the workspace for iOS Simulator with signing disabled. `simctl` installed and launched `com.naylin.cimsense.local` on an iPhone 17 Pro simulator running iOS 26.5. The simulator loopback above used the Node harness. |
| `git diff --check` | Passed. |

## Full Jest and follow-up runs

- `npm test -- --maxWorkers=4 --watchman=false` completed 1,241 suites. 1,233 passed and eight failed. 18,450 tests passed, 13 failed and three were marked TODO. All HAXO suites and Dashboard passed.
- Ten date or time-zone expectations in DeviceCard, CalibrationTab, DatePicker, dateTimeUtils and dateRangeUtils reproduced at the integration base commit in the same time zone. `TZ=UTC` reruns passed all five suites.
- CoordinatorSection exceeded its 5-second cleanup-hook timeout during the full run. It passed in the integration checkout and in the M1-03 rerun with `TZ=UTC`. Together, the six UTC rerun suites passed 470 tests.
- The onboarding permissions assertion for Bluetooth scanning copy reproduced on the integration branch.
- The branding suite could not bind a localhost listener in the sandbox. A rerun with localhost access passed all three tests.

The focused corrections made during verification fixed the TypeScript type of a mutable test fixture and ESLint formatting in the trip protocol, diagnostics and test files. These changes preserve the runtime behavior used for physical acceptance. The exact stopped-trip comparison remains unverified under the accepted running-logger scope.

## Post-merge verification

The authorized local fast-forward advanced `feat/haxo-16bt-support` to `09891a446`. The HAXO API, HAXO screens and Dashboard passed all 400 tests across eight suites with `npm test -- --runInBand --watchman=false src/api/haxo src/screens/haxo src/screens/dashboard/Dashboard.test.tsx`. The commit diff passed `git diff --check`. The existing integration checkout lockfile edit was preserved.
