# M1-03 physical BLE evidence

Tested HAXO-16BT logger D01A001008YH, firmware 15.0.A, protocol 19. The logger was running. Values below are from the user's console output. The [Android console excerpt](android-console.txt) and [iPhone console excerpt](ios-console.txt) capture the initial read, cancellation and retry from the user’s pasted results. The [iPhone rerun excerpt](ios-cancel-retry-console.txt) records the separate repeat.

| Platform and scenario | Result |
| --- | --- |
| Android initial read | Complete. 9 of 9 log pages, 4 settings pages and 4 excursion reports. 576 stored words, 275 readings and 13 markers. |
| Android cancel | CANCELLED, completed false. |
| Android retry | Complete. 10 of 10 log pages. 582 stored words, 277 readings and 14 markers. |
| iPhone initial read | Complete. 10 of 10 log pages, 4 settings pages and 4 excursion reports. 600 stored words, 286 readings and 14 markers. |
| iPhone cancel and retry | Cancellation returned CANCELLED, completed false. Both retries completed with 1 of 1 log pages, 2 stored words, and 1 reading at 00:13:08 UTC on 8 December 2026, 23.40 °C and 51.40 %RH. |

The first sample from both initial reads matched the saved Link CSV timestamps and raw LTD values at 00:24:08 UTC on 7 December 2026, 26.65 °C and 54.25 %RH. The Android middle sample also matched at 11:49:08 UTC, 22.20 °C and 55.75 %RH. The iPhone middle sample matched at 12:19:08 UTC, 22.10 °C and 56.30 %RH. The interval was 5 minutes. [Saved Link exports](../../../mine/test-evidence/LogTag-Link/ATILB-267)

The cause of the change from 286 readings to one between the first iPhone read and the retry remains unconfirmed. The user directed us to skip matching later snapshots while the logger was recording. Stopped-trip parity remains unverified.

## Simulator loopback

The pinned DeviceSimulatorV2 package (16b85fd) listened on localhost. A Node 26.13.1 harness compiled and used the worktree’s actual trip simulator adapter and parser, with the iOS platform and Expo Device checks stubbed. It launched the server once with `device-sim ble --model HAXO-16BT --serial X11A900000 --data examples/haxo-16bt-readings.json` and once without `--data`. The seeded run matched all 37 temperature and humidity pairs and every UTC timestamp, including the first pair of 4.80 °C and 59.35 %RH and the five-minute interval. The empty run returned zero readings and zero log pages. Both validated four settings pages and four excursion reports. [Loopback results](simulator-loopback.txt)

[Full verification and baseline comparison](full-verification.md)
