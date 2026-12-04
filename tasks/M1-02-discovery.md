# M1-02 — Discover and identify nearby loggers

**Milestone** — M1

**Priority** — 2 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R01, R14

**Depends on** — [M1-01](M1-01-native-ble-firmware.md)

**Required capabilities and inputs** — Native BLE, firmware ads and Android/iOS

**Estimated complexity** — Medium. Planning estimate.

**Parallel execution** — Parallel analysis with M1-03. Coordinate shared BLE files and the test logger.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Select the intended HAXO-16BT from the scan list or by pressing its button.

## Scope

Add HAXO advertisement handling, serial identity, scan ranges and selection feedback.

## UI pages

- **Existing HAXO Nearby Loggers page from M1-01** — Extend the scan area with Rescan, Short/Medium/Long range controls, and the nearby logger list. Show discovery progress, empty and permission states, and highlight the logger selected by button press.
- **Logger list row** — Show the available device identity and verify the full serial after connecting. Keep discovery in the same page so selecting by list or button leads to the same logger.

## Implementation details

1. Trace Link’s scan filters, manufacturer data parser and button flag. Classify HAXO candidates from available service and advertisement data, and retain the verified full serial as the logger identity once connected.
2. Apply Link’s Short (−50 dBm), Medium (−75 dBm) and Long (−100 dBm) RSSI thresholds and rules for updating the nearby list. Deduplicate repeated advertisements. Make sure ambiguous or stale button events cannot select the wrong row.
3. Use recorded or synthetic advertisements for range, malformed data and two-identity tests. Use both phones for actual advertisements and button selection. Preserve the In Range/empty/permission recovery behavior described by the task.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`util/scanner.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/scanner.ts) — advertisement service and manufacturer filtering.
- **LogTag Link** · [`hooks/useDownloadScanner.ts:162`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDownloadScanner.ts#L162) — button-active handling and list refresh.
- **LogTag Link** · [`hooks/useDownloadScanControls.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDownloadScanControls.ts) — scan controls and range changes.
- **LogTag Link** · [`util/device.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/device.ts) — serial and check-character handling.
- **LogTag Link** · [`screens/settings.tsx:332`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/settings.tsx#L332) — Short, Medium and Long RSSI options.
- **Cimsense UI** · [`src/api/logtag/LogTagBleClient.ts:371`](<../../../cimsense-cloud-ui/src/api/logtag/LogTagBleClient.ts>) — native scan lifecycle reference.
- **Cimsense UI** · [`src/api/logtag/__tests__/scanStreaming.test.ts`](<../../../cimsense-cloud-ui/src/api/logtag/__tests__/scanStreaming.test.ts>) — existing scan test patterns.

## Acceptance checklist

- [ ] On both phones, select by scan list and by logger-button press. The reported serial matches the printed label.
- [ ] Use two recorded or synthetic identities to check button selection and Short, Medium and Long RSSI filtering.
- [ ] Verify scan recovery and clear messages for empty results, unsupported devices or firmware, and permission failures.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Verification strategy

Test recorded advertisements, range cutoffs, duplicate messages and button selection using two identities. Verify actual scan and button behavior on both phones. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Check stale or ambiguous advertisements and permission recovery. See the [risk register](../risks.md).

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
