# M1-04 physical test evidence

## iPhone

| Scenario | Observed result | Evidence |
| --- | --- | --- |
| Connect and download automatically | The app showed Connecting to device and then Downloading trip for D01A001008YH. | [Connecting](01-iphone-01-download-1.png), [Downloading](01-iphone-01-download-2.png) |
| Open Logger Details after download | Logger Details showed firmware 15.0.A, protocol 19, Mode Recording, a five-minute log interval and 243 readings. The displayed first reading was 10 December 2026 at 00:01:49 UTC, 23.7 °C and 53.0 %RH. The displayed last reading was at 19:51:49 UTC, 24.1 °C and 63.4 %RH. The metadata and readings layout are visible. | [Details and first readings](01-iphone-03-download-details-1.png), [Scroll through readings](01-iphone-03-download-details-2.png), [Last readings](01-iphone-03-download-details-3.png) |
| Cancel and start Retry | Cancel opened Download interrupted with Retry. The next screenshot shows Retry started a download for the same serial. The user confirmed Retry completed and opened Logger Details for the same serial. | [Interrupted](02-iphone-01-download-interrupt.png), [Retry started](02-iphone-02-download-interrupt-retry.png) |
| Select a logger outside the HAXO firmware family | The identity check showed “Select a HAXO-16BT logger to read its versions.” | [Unsupported logger](03-iphone-01-not-haxo-family.png) |

The user also confirmed that Back from Logger Details returns to Nearby Loggers and scanning resumes.

## Android

| Scenario | Observed result | Evidence |
| --- | --- | --- |
| Automatic download | Selecting D01A001008YH showed Connecting to device and Downloading trip. | [Connecting](04-android-01-download-1.png), [Downloading](04-android-01-download-2.png) |
| Open Logger Details | Firmware 15.0.A, protocol 19, Mode Recording, five-minute interval, 245 readings. The first visible sample is 10 December 2026 at 00:01:49 UTC, 23.7 °C and 53.0 %RH. The last visible sample is at 20:01:49 UTC, 24.2 °C and 63.3 %RH. Both values also appear in the later iPhone screenshots. | [Details](04-android-03-download-details-1.png), [First readings](04-android-03-download-details-2.png), [Last readings](04-android-03-download-details-3.png), [Later iPhone first readings](01-iphone-04-download-details-2.png), [Later iPhone last readings](01-iphone-04-download-details-3.png) |
| Cancel and start Retry | D01A001674X5 showed Download interrupted after cancellation. Retry started a new download for the same serial. The user confirmed it completed and opened Logger Details for D01A001674X5. | [Interrupted](05-android-01-download-interrupt.png), [Retry started](05-android-02-download-interrupt-retry.png) |
| Reject non-HAXO firmware family | The identity check showed “Select a HAXO-16BT logger to read its versions” for DD23DCF2D68F. | [Unsupported logger](06-android-01-not-haxo-family.png) |

The user confirmed that Back resumes scanning on Android and that returning to Devices retains the same team on both phones.

## Additional verification

See the [verification record](full-verification.md) for simulator and automated checks. Physical empty trip, matched stopped-trip comparison against Link and negotiated ATT MTU remain pending.
