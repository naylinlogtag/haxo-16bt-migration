# Migration progress

**Last updated** — 2026-12-04 (Pacific/Auckland)

| Item | Current state |
| --- | --- |
| Current milestone | M1 implementation. API preparation remains scheduled for Week 2. |
| Active implementation | None. [M1-01](tasks/M1-01-native-ble-firmware.md#local-integration) is complete and integrated locally. |
| Completed milestones | None evidenced. |
| Task completion | 1 of 15. See [the task registry](tasks/INDEX.md) for the live count. |
| Recent work | Fast-forwarded `feat/haxo-16bt-support` to `b6cfc743a`. All 549 affected tests passed on the integration branch. |
| Blocked | No M1-01 blocker. The API translation catalog update remains separate companion work. |
| Manual verification | Android 1.64.0 read firmware 15.0.A and protocol 19 from `D01A001008YH` with Location denied. The iPhone confirmed the same values. Bluetooth-off recovery passed on Android. Physical iOS radio recovery and physical Fusion Gateway and LogTag Wi-Fi logger discovery remain unverified. See [hardware checklist](verification.md#manual-hardware-checklist). |
| Open implementation review findings | Initial review findings and the Android permission follow-up were resolved. No actionable code findings remain. |
| Decisions | See [decision records](decisions.md#decision-records) and [open questions](decisions.md#open). |
| Next action | Check readiness for [M1-02](tasks/M1-02-discovery.md) when starting the next task. Use the updated local integration branch as its base. |

At each phase, blocker, decision, review or evidence change, update the task checkpoint and relevant registry fields. Update this summary before handing off. On resume, read the [workflow checkpoint](workflow.md#resume-checkpoint), inspect the recorded branch and working tree, and compare outstanding evidence with the task. Save detailed evidence in the task or under `reports/`, then link it here when it affects readiness or integration.
