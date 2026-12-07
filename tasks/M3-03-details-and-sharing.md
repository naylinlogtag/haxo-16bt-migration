# M3-03 — Show full trip details and share reports

**Milestone** — M3

**Priority** — 11 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R03, R05

**Depends on** — [M3-01](M3-01-history.md)

**Required capabilities and inputs** — Charts and native TXT/CSV/PDF sharing

**Estimated complexity** — Medium. Planning estimate.

**Parallel execution** — May run alongside upload preparation with separate Trip View ownership.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Open a saved trip with accurate details, charts and shareable reports.

## Scope

Add statistics, alarm details, markers, and TXT, CSV and PDF export.

## UI pages

Keep the [Cimsense navigation pattern from M1-04](M1-04-trip-view.md#implementation-details). Reuse the same Trip View for live downloads and trips opened from History, and let the standard Back action return to the screen that opened it.

Extend the same Trip View with the charts, statistics and alarm details in scope. Follow the information hierarchy and interactions of LogTag Link’s Logger Details screen where applicable, using Cimsense Cloud UI components and styling rather than copying Link’s visual design.

- **Existing HAXO Trip View, including trips opened from History** — Extend the details with Charts, Statistics and Alarms. Keep the timestamp basis, units, markers and invalid-data handling consistent with the readings.
- **Share actions on Trip View** — Add TXT, CSV and PDF choices and reuse the platform share flow. The reports use the same saved trip as the details view.

## Implementation details

1. Build details, charts, and TXT/CSV/PDF from the same saved trip. Preserve status, alarm summaries and timestamp basis so displayed values and reports can be checked against Link.
2. Use Link’s marker and invalid-value rules when computing extrema and MKT. Keep marker positions visible without treating them as temperature points. Check humidity and temperature-only sessions and the current unit preference.
3. Reuse Cimsense theme/chart components when they can use local saved data. Compare files on Android and iOS, including the serial, count, units, timestamps and PDF chart when available.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`screens/loggerdetails.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/loggerdetails.tsx) — device details and report entry points.
- **LogTag Link** · [`util/loggerStatistics.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/loggerStatistics.ts) — measurement-only extrema and markers.
- **LogTag Link** · [`components/chart/LineChart.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/chart/LineChart.tsx) — chart and markers.
- **LogTag Link** · [`services/loggerShare.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/services/loggerShare.ts) — share workflow.
- **LogTag Link** · [`util/loggerTextExport.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/loggerTextExport.ts) — TXT formatting.
- **LogTag Link** · [`util/CSVHandler.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/CSVHandler.ts) — CSV formatting.
- **LogTag Link** · [`util/pdfBuilder.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/pdfBuilder.ts) — PDF readings, alarms and pagination.
- **Cimsense UI** · [`src/components/charts/HighchartsWebView.tsx`](<../../cimsense-cloud-ui/src/components/charts/HighchartsWebView.tsx>) — chart UI integration pattern.
- **Cimsense UI** · [`src/screens/drive/DriveFileView.tsx`](<../../cimsense-cloud-ui/src/screens/drive/DriveFileView.tsx>) — existing trip presentation patterns.

## Acceptance checklist

- [ ] Compare the Trip View with LogTag Link’s Logger Details on Android and iOS. Verify that the information order and interactions in this task’s scope are familiar while the screen looks and behaves like Cimsense. Record intentional differences in the handoff.

- [ ] Compare trips with LogTag Link, including extrema, MKT, alarm durations and markers. Invalid values and markers do not distort extrema.
- [ ] Open each export type on both platforms. Check serial, units, timestamp basis, readings and the PDF graph when available.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Use a saved physical trip to compare details, charts, alarms and exports with Link. No new BLE connection is needed if a verified trip is already available.

## Verification strategy

Compare statistics, markers and report output with Link. Open TXT, CSV and PDF on Android and iOS from the same saved trip. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Exclude marker/invalid values from statistics and keep their correct chart positions. See the [risk register](../risks.md).

## Progress and decisions

- Current phase and last checkpoint — Not started
- Next action and remaining inputs — See the [task registry](INDEX.md) and dependency list
- Decisions or discoveries — Pending. Link approved changes to [the decision record](../decisions.md#decision-records).

## Definition of done

The task-specific acceptance checklist and applicable [quality gates](../verification.md#quality-gates) have supporting evidence. Required review findings are resolved or explicitly accepted. Update the task registry and progress after any authorized local integration.

## Local handoff and evidence

- Base commit, task branch, worktree and commit — Pending
- Changed files and summary — Pending
- Code references used and behavior preserved or intentionally changed — Pending
- Coding-standard review outcome — Pending
- Commands and outcomes — Pending
- Device, simulator or API evidence, as applicable — Pending
- Review findings, pending checks and next action — Pending
