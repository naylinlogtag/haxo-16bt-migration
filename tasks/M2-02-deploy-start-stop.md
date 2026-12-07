# M2-02 — Deploy, read back, start and stop

**Milestone** — M2

**Priority** — 7 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R06, R07, R08, R15

**Depends on** — [M2-01](M2-01-profiles.md) and a test logger with a disposable trip

**Required capabilities and inputs** — BLE writes, simulator and disposable hardware trip

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — One writer and an approved physical test window.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Apply a verified profile and confirm Start and Stop on the selected logger.

## Scope

Confirm eligibility and offer to download the previous trip. Use the pinned firmware reference for settings and state transitions. Run the pinned DeviceSimulatorV2 package for notes, alarm read-back and start/stop state checks before writing to the physical test logger. Use the physical logger for fresh sample acquisition and actual BLE behavior. See [Local HAXO references](../README.md#local-haxo-references).

## UI pages

- **Existing HAXO Nearby Loggers page** — Add a **Deploy Profile** action for one eligible logger.
- **New HAXO deployment page or panel** — Select a saved profile, show logger eligibility, offer to download an existing trip, show settings verification and enable Start only when the required read-back passes. Show confirmed or unconfirmed Start results.
- **Existing HAXO Trip View page** — Add **Stop Monitoring** for a selected logger when appropriate. Show the confirmation outcome and the status returned from the fresh read.

## Implementation details

1. Read the selected serial, state and sensor options before writes. Check eligibility and battery. Confirm the interim old-trip preservation path before Start clears the visible sample count. Durable History arrives in M3-01. Read current notes, alarm slots and first-configuration information before building the intended settings.
2. Apply the selected settings and require acknowledgements. Read back notes and all four slots independently. Keep unchanged slots as read and preserve a populated first-configuration date. Block Start if any required write or verification fails.
3. Send Start once, then verify fresh settings and status for the selected start mode. If the Start or Stop reply is lost, reconnect to the same serial and read status. Show an unconfirmed outcome when needed. Verify a fresh sample and independent read-back on hardware.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`hooks/useDeployProfile.ts:455`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDeployProfile.ts#L455) — profile writes, acknowledgement checks and Start.
- **LogTag Link** · [`util/configurationEligibility.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/configurationEligibility.ts) — deployment eligibility rules.
- **LogTag Link** · [`util/connection/connectionCommands.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connectionCommands.ts) — notes, excursion and monitoring commands.
- **LogTag Link** · [`hooks/useLoggerDetails.ts:508`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useLoggerDetails.ts#L508) — legacy Stop Monitoring flow.
- **LogTag Link** · [`__tests__/useDeployProfile.test.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/__tests__/useDeployProfile.test.tsx) — Link deployment behavior tests.
- **Cimsense UI** · [`src/api/ble/adapterReady.ts`](<../../cimsense-cloud-ui/src/api/ble/adapterReady.ts>) — adapter checks and cleanup pattern.
- **Protocol and fixtures** · [Local HAXO references](../README.md#local-haxo-references).

## Acceptance checklist

- [ ] Identify incompatible sensors, active trips and low battery. Preserve a populated first-configuration date.
- [ ] Read back notes and all four alarm slots. Check one changed slot, one explicitly disabled slot and untouched slots. Block Start on write failure or mismatched or missing read-back.
- [ ] Verify On Deploy, Push Button, soak delay and configured stop button. Check fresh status and start settings. After a lost Start reply, reconnect and check status without automatically resending Start.
- [ ] On both phones, independently check deployed settings and a new sample after a recording interval. Stop, reconnect to the same serial and confirm Stopped.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] With authorized disposable data, apply settings and read them back before Start.
- [ ] Verify Start and Stop against fresh status for the same serial.
- [ ] Check that interruption or lost replies do not cause a duplicate Start or a false success.

## Verification strategy

Run simulator write/read-back and lost-reply tests. On the designated logger, retain the previous trip and verify a fresh sample and Start/Stop state on both phones. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Lost Start replies must never trigger an automatic resend. Confirm the interim old-trip preservation path and approval before writes. See RISK-04. See the [risk register](../risks.md).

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
