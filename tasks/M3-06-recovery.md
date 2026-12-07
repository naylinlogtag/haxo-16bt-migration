# M3-06 — Handle locked loggers and recoverable faults

**Milestone** — M3

**Priority** — 14 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R15

**Depends on** — [M1-04](M1-04-trip-view.md), [M2-02](M2-02-deploy-start-stop.md), [M2-03](M2-03-registration-rename.md)

**Required capabilities and inputs** — Fault injection and approved disposable logger trip

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — Fault test preparation may run in parallel. Use one physical writer.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Explain logger faults and preserve the trip when the user cancels recovery.

## Scope

Use a designated test logger. Use a disposable trip for any confirmed data-clearing recovery.

## UI pages

- **Existing HAXO Trip View download states and Rename dialog** — Add recoverable fault messages, an explicit Cancel action and a separate data-loss confirmation for supported Clear actions. Show the recovery outcome in the same flow.
- **Existing HAXO deployment page** — Show the failed step if a write or read-back fails. Keep the Start control unavailable while the required verification is unresolved.

## Implementation details

1. Trace how Link reads lock status and handles download, rename and write faults. Map them to typed outcomes with the failed step. Keep the previous valid trip and close the BLE session if the operation fails.
2. Offer Clear only where firmware and the migration requirement support it. Put the destructive action behind an explicit data-loss confirmation and verify Cancel leaves logger data and state unchanged.
3. Use simulator or mocked faults for repeatable failures. Verify confirmed recovery only on the designated physical test logger with a disposable trip. Read back identity, data and monitoring state and record the result.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`hooks/useDeviceConnection.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDeviceConnection.ts) — lock read, download errors, and clear/stop paths.
- **LogTag Link** · [`components/download/ChangeDeviceName.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/download/ChangeDeviceName.tsx) — rename faults and recovery prompt.
- **LogTag Link** · [`hooks/useDeployProfile.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDeployProfile.ts) — rejected writes and deployment recovery.
- **LogTag Link** · [`util/connection/connectionCommands.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connectionCommands.ts) — relevant recovery and status commands.
- **Cimsense UI** · [`src/api/logtag/LogTagBleClient.ts`](<../../cimsense-cloud-ui/src/api/logtag/LogTagBleClient.ts>) — typed disconnect and failure handling patterns.
- **Cimsense UI** · [`src/api/ble/adapterReady.ts`](<../../cimsense-cloud-ui/src/api/ble/adapterReady.ts>) — hardware and permission state examples.

## Acceptance checklist

- [ ] Check locked-download behavior. Trigger a download fault and verify Cancel preserves the trip.
- [ ] Check the data-loss warning and verify the result of confirmed Clear using a disposable trip.
- [ ] Trigger a hardware fault during rename and verify the rename cancels. Verify Cancel and supported recovery separately.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Check locked-logger behavior without attempting to unlock it.
- [ ] Trigger a supported connection or download fault; verify Cancel preserves the prior trip and Retry targets the same logger.

## Verification strategy

Inject read, write and rename failures. Verify Cancel first, then confirm supported Clear only on an explicitly authorized disposable trip. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Clear is destructive. Record same-serial data and state after the action. See RISK-04. See the [risk register](../risks.md).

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
