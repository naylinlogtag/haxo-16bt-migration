# M1-04 verification

Physical acceptance was approved on 11 December 2026. See the [Android and iPhone evidence](README.md) for automatic download, Logger Details, cancellation and retry on the same serial, unsupported logger handling, scan resumption and team retention.

## Simulator protocol checks

The pinned DeviceSimulatorV2 build `16b85fd` ran through the existing TypeScript simulator adapter over localhost WebSocket.

| Scenario | Result |
| --- | --- |
| Seeded download | All 37 temperature and humidity pairs and UTC timestamps matched the fixture at five-minute intervals. The reader validated two log pages, four settings pages and four excursion records. |
| Empty download | Completed with zero readings and zero log pages. |
| Interrupted download | Cancellation after the first validated log page returned no completed trip. |

This harness exercised the trip reader with the simulator transport. Physical empty-trip behavior, exact stopped-trip comparison against LogTag Link and negotiated ATT MTU are pending. [Simulator output](simulator-loopback.txt)

## Translation catalog

The UI catalog check against the API seed CSV found 45 M1-04 keys requiring a companion API update and 16 pre-existing differences. The API catalog was checked read-only.

## Automated checks and builds

| Check | Result |
| --- | --- |
| `TZ=UTC npm test -- --maxWorkers=4 --watchman=false` | Initial full run finished with 1,237 passing suites and eight failing suites. There were 18,487 passing tests, 20 failures and three TODOs. See follow-up results below. |
| `TZ=UTC npm test -- --runInBand --watchman=false src/screens/haxo src/api/haxo src/i18n/resources.test.ts` | Passed all 129 tests across nine suites after correcting the translation findings. The English physical acceptance strings were unaffected. |
| `EXPO_NO_DOTENV=1 npm run lint` | Zero errors and 62 warnings. Scoped ESLint also passed after the translation correction. |
| `npm run type-check` | Four route typing errors reproduced at base commit `d576b27d9`. The task checkout also reports a timer type error in unchanged `src/utils/pushNotificationNavigation.ts`. The clean base archive did not reproduce that timer error. No errors remained in changed files. |
| `CI=1 EXPO_NO_TELEMETRY=1 EXPO_NO_DOTENV=1 npm run web:build` | Export passed. |
| `APP_VARIANT=dev EXPO_NO_DOTENV=1 ./gradlew :app:assembleDebug -PreactNativeArchitectures=arm64-v8a` | Android Debug build passed. |
| `xcodebuild` for `CIMSenseCloudDev`, Debug, iPhone 17 Pro simulator, signing disabled | Build passed. Physical iPhone screenshots provide the on-device UI evidence. |
| `git diff --check` and whitespace checks for untracked additions | Passed. |

Five timeout suites passed all 120 tests when rerun serially with a 30-second test timeout. The branding suite passed all three tests after loopback access was available. The onboarding permissions assertion for “Bluetooth scanning” failed on both the task branch and the clean base archive. Jest results are from the original full run and the specified reruns.

## Local integration

On 11 December 2026, the user authorized the local commit and merge. The integration branch `feat/haxo-16bt-support` fast-forwarded from `d576b27d9` to `1a74613c9`. The existing local lockfile edit was restored and its file hash verified. The post-merge regression run used the task worktree at the identical commit and passed all 129 tests across nine suites. `git diff --check d576b27d9..HEAD` passed.
