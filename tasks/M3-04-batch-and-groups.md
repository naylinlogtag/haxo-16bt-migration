# M3-04 — Download and deploy to groups

**Milestone** — M3

**Priority** — 12 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R09

**Depends on** — [M1-04](M1-04-trip-view.md), [M2-02](M2-02-deploy-start-stop.md)

**Required capabilities and inputs** — BLE session control, physical and synthetic identities

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — Sequence writes to the same logger and reuse device workflows.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Run an operation on a group and see a result for each logger.

## Scope

Support logger-button selection, named groups, cancellation and failed-item retry.

## UI pages

- **Existing HAXO Nearby Loggers page** — Add multi-select, logger-button selection for a batch, and a named-group picker. Put create and edit group actions in a dialog or panel within the HAXO flow.
- **New batch progress and results panel** — Show download or deploy progress and the result for each serial. Provide cancellation and retry for the failed item. Reuse the existing saved-profile selection for batch deploy.

## Implementation details

1. Reuse single-logger workflows from M1 and M2. Keep batch results keyed by serial and record which step failed. A logger failure must leave the other results available.
2. Save and reopen a named group using stable identities. Support adding the intended logger by button press. Take a snapshot of the selected members when starting a run.
3. Run operations in order where they share the BLE session. On cancellation, clean up the active session and stop scheduling further loggers. Retrying a failed deploy must recheck the logger state and must not automatically repeat an unconfirmed Start.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`screens/download.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/download.tsx) — batch and group entry points.
- **LogTag Link** · [`components/download/CreateGroupModal.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/download/CreateGroupModal.tsx) — named group UI.
- **LogTag Link** · [`hooks/useBatchDownloadController.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useBatchDownloadController.ts) — per-item state and cancellation.
- **LogTag Link** · [`hooks/useDownloadBatchFlow.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDownloadBatchFlow.ts) — batch download and deployment orchestration.
- **LogTag Link** · [`__tests__/useDownloadBatchFlow.test.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/__tests__/useDownloadBatchFlow.test.tsx) — legacy batch behavior tests.
- **Cimsense UI** · [`src/screens/drive/useLtdUploadQueue.ts`](<../../cimsense-cloud-ui/src/screens/drive/useLtdUploadQueue.ts>) — per-item outcome and progress pattern. BLE uses its own task lifecycle.

## Acceptance checklist

- [ ] Save and reopen a group and check batch download and deployment using the physical logger.
- [ ] With two simulated identities, disconnect one logger and verify the other finishes. Retry only the failed serial and preserve completed work.
- [ ] Verify cancellation prevents further operations.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Where hardware is available, scan and process multiple physical loggers and check identity, per-logger outcomes and recovery. If only one is available, record which multi-logger checks were simulated and which remain pending.

## Verification strategy

Use two synthetic identities for an isolated failure and cancellation. Exercise a physical single-device batch. Verify per-serial retry and preserved successes. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

A retry must recheck state after an unconfirmed Start. Coordinate hardware session ownership. See the [risk register](../risks.md).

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
