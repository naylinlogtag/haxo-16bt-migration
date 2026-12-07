# Migration progress — historical snapshot

Do not update this file. For current status, open the goal files linked from the [task index](tasks/INDEX.md). Request a fresh summary when needed.

**Last updated** — 2026-12-07 (Pacific/Auckland)

**M1-02 Bluetooth recovery:** The user accepted both Bluetooth off/on and app permission recovery on Samsung and iPhone. All 70 affected HAXO tests passed after acceptance.

| Item | Current state |
| --- | --- |
| Current milestone | M1 implementation. API preparation remains scheduled for Week 2. |
| Active implementation | [M1-02](tasks/M1-02-discovery.md) — integrated locally as `3a69e75e2`; 574 post-merge tests passed. |
| Completed milestones | None evidenced. |
| Task completion | 2 of 15. See [the task registry](tasks/INDEX.md) for the live count. |
| Recent work | M1-02 now listens continuously while Nearby Loggers is in the foreground and has an inline Back arrow on Logger Details. Focused checks and independent review passed. |
| Blocked | No local M1-02 UI integration blocker. The matching API translation catalog remains an uncommitted companion change. |
| Manual verification | The user accepted the Android and iPhone checks for serial label match, button press after 18 seconds without Rescan, Read range, and Back/background behavior. The user also confirmed the remaining hands-on checks worked. See the [M1-02 evidence](test-evidence/M1-02/README.md). |
| Open implementation review findings | None blocking M1-02. |
| Decisions | See [decision records](decisions.md#decision-records) and [open questions](decisions.md#open). |
| Next action | Start M1-03 readiness when requested. The M1-02 task worktree was removed after preserving its environment file as an ignored backup in the main UI checkout. |

Historical workflow (superseded): At each phase, blocker, decision, review or evidence change, update the task checkpoint and relevant registry fields. Update this summary before handing off. On resume, read the [workflow checkpoint](workflow.md#resume-checkpoint), inspect the recorded branch and working tree, and compare outstanding evidence with the task. Save detailed evidence in the task or under `reports/`, then link it here when it affects readiness or integration.
