# Migration progress

**Last updated** — 2026-12-04 (Pacific/Auckland)

| Item | Current state |
| --- | --- |
| Current milestone | M1 readiness. API preparation remains scheduled for Week 2. |
| Active implementation | None. [M1-01](tasks/M1-01-native-ble-firmware.md#progress-and-decisions) is paused at G1 readiness. |
| Completed milestones | None evidenced. |
| Task completion | 0 of 15. See [the task registry](tasks/INDEX.md) for the live count. |
| Recent work | Checked Cimsense UI refs, local firmware and simulator references, and device enumeration for M1-01. |
| Blocked | M1-01 needs local integration branch setup. The agent may create it from updated `origin/main` when resuming. ADB detected a physical Android phone with approved local access. Native UAT sign-in, test team access, the iPhone and logger remain unverified. |
| Manual verification | Android and iOS native sign-in and all physical BLE acceptance remain pending. See [hardware checklist](verification.md#manual-hardware-checklist). |
| Open implementation review findings | None recorded. No implementation review has run. |
| Decisions | See [decision records](decisions.md#decision-records) and [open questions](decisions.md#open). |
| Next action | Resume M1-01 at G1. Create the default integration branch and task worktree if missing, inspect the code, and use ADB for Android checks. Continue independent checks while native sign-in and physical acceptance are pending. |

At each phase, blocker, decision, review or evidence change, update the task checkpoint and relevant registry fields. Update this summary before handing off. On resume, read the [workflow checkpoint](workflow.md#resume-checkpoint), inspect the recorded branch and working tree, and compare outstanding evidence with the task. Save detailed evidence in the task or under `reports/`, then link it here when it affects readiness or integration.
