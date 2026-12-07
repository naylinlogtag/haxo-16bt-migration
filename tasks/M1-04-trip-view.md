# M1-04 — Show the trip and verify a physical retry

**Milestone** — M1

**Priority** — 4 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R02, R03

**Depends on** — [M1-02](M1-02-discovery.md), [M1-03](M1-03-trip-decoder.md)

**Required capabilities and inputs** — Expo UI, physical BLE and a reference trip

**Estimated complexity** — Medium. Planning estimate.

**Parallel execution** — Integrate discovery and decoder before starting.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Download a stored trip and show its timestamped measurements as plain text.

## Scope

Display identity, status, interval, count and timestamped values with units. Keep the workflow read-only.

## UI pages

Use LogTag Link’s Logger Details screen as the reference for the Trip View’s information hierarchy: put logger identity and status first, then trip metadata and timestamped readings. Use Cimsense Cloud UI’s shared components, theme colors, typography, spacing and navigation. Keep the M1 details and readings text-based; do not add charts, statistics or alarms until M3-03.

- **Existing HAXO Nearby Loggers page** — Add the **Download Trip** action for the selected logger and connect it to the M1-03 read operation.
- **New HAXO Trip View page** — Show progress, logger identity, status, interval, reading count and the plain-text readings with timestamps and units. Add empty and interrupted states with Retry. Use this page again when M3-01 adds History.

## Implementation details

Follow Cimsense’s existing Expo Router stack navigation: **Devices → Nearby Loggers → Trip View**. Push Trip View from Nearby Loggers and use the standard Cimsense stack header and back behavior. Back returns to Nearby Loggers, and Back again returns to Devices. Preserve the selected team and use the existing auth and permission gates. Do not add a new tab or custom navigation stack. When M3-01 opens Trip View from History, use the same screen and return to History on Back.

1. Use a thin route and a read-only screen backed by M1-03. Show logger serial, model, status, interval, reading count and timestamped readings. Include temperature and RH units and an explicit UTC or local time basis.
2. Represent connecting, downloading, empty, complete and interrupted results. Retry starts a fresh read for the selected serial. Closing the screen releases the active read and discards its partial result.
3. Compare the same stopped trip in Link and Cimsense. Record the displayed precision, count, first and last timestamps, channel values and recovery outcome for each phone.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`screens/loggerdetails.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/loggerdetails.tsx) — details screen flow.
- **LogTag Link** · [`components/loggerdetails/LoggerDetailsInfoRows.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/loggerdetails/LoggerDetailsInfoRows.tsx) — metadata rows.
- **LogTag Link** · [`components/loggerdetails/LoggerDetailsReadings.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/loggerdetails/LoggerDetailsReadings.tsx) — reading and unit presentation.
- **LogTag Link** · [`hooks/useDeviceConnection.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDeviceConnection.ts) — Link download completion and error paths.
- **Cimsense UI** · [`src/app/(main)/drive/[uploadGuid].tsx`](<../../cimsense-cloud-ui/src/app/(main)/drive/[uploadGuid].tsx>) — thin route and permission example.
- **Cimsense UI** · [`src/utils/dateTimeUtils.ts`](<../../cimsense-cloud-ui/src/utils/dateTimeUtils.ts>) — shared time helpers. Check the intended time basis before use.

## Acceptance checklist

- [ ] On Android and iOS, open Trip View from Nearby Loggers. Verify the standard Cimsense header and Back behavior return to Nearby Loggers and then Devices without changing the selected team.

- [ ] Compare the Trip View with LogTag Link’s Logger Details on Android and iOS. Verify that the information order and interactions in this task’s scope are familiar while the screen looks and behaves like Cimsense. Record intentional differences in the handoff.

- [ ] Show zero readings for an empty trip and offer Retry after interruption.
- [ ] On each phone, compare the same physical stopped trip with a saved LogTag Link download. Match channels, timestamps, interval, count and displayed values at the same precision.
- [ ] Record the negotiated ATT MTU where observable. Interrupt a download, reconnect to the same logger, and verify the complete retry.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Download the same stopped trip on both phones and compare it with Link.
- [ ] Interrupt, reconnect to the same logger and verify Retry returns the complete trip.
- [ ] Record negotiated ATT MTU where observable.

## Verification strategy

Run UI state tests and compare a stopped physical trip against Link on both phones. Capture the timestamps, values and retry outcome. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

An interrupted download must not surface as complete. Verify time basis and units. See the [risk register](../risks.md).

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
