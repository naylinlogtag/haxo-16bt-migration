# M1-03 — Read and decode a protocol-19 trip

**Milestone** — M1

**Priority** — 3 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R02, R15

**Depends on** — [M1-01](M1-01-native-ble-firmware.md)

**Required capabilities and inputs** — Protocol-19 codec, fixtures and DevSimulatorV2

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — Parallel with M1-02 only with separate file ownership. Share no BLE hardware session.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Return a complete trip from the physical or simulator transport and report failed or incomplete downloads.

## Scope

Reuse the Link decoder where possible. Use the pinned firmware in [Local HAXO references](../README.md#local-haxo-references) for the wire protocol and the pinned DeviceSimulatorV2 package for loopback tests. Use one decoder for native BLE and the development-only WebSocket adapter.

## UI pages

- **No UI page in this task.** Implement the protocol client and decoder behind the Nearby Loggers flow. Its progress, success, empty and error results feed the Trip View in M1-04. Use the development simulator adapter or tests to exercise the decoder.

## Implementation details

1. Trace Link’s protocol-19 download from reply dispatch through status, settings and selected pages. Validate length and checksum as notification fragments arrive. Use the reported sensor option and sample count to identify required log pages and trim padding. Preserve complete raw status, EEPROM and log pages for the later LTD writer.
2. Track requested pages and assemble validated replies in page order. Handle replays and reject missing, invalid or wrong-session pages. Test empty logs, page boundaries, temperature-only data, invalid values and markers. Keep temperature, humidity, timestamps and time basis explicit in the decoded trip.
3. Feed the physical NUS transport and the pinned loopback adapter into the same parser. Verify every fixture pair and run a disconnect/timeout case where no completed trip is returned.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`hooks/useDeviceConnection.ts:402`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useDeviceConnection.ts#L402) — page handling, duplicate reports and completion.
- **LogTag Link** · [`util/connection/connectionCommands.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connectionCommands.ts) — selected-page request and split writes.
- **LogTag Link** · [`util/connection/codec/reportcodec19.js`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/codec/reportcodec19.js) — protocol-19 report and page decoding.
- **LogTag Link** · [`ATIFileProcessing.TypeScript/src/atiData.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/ATIFileProcessing.TypeScript/src/atiData.ts) — HAXO channels, time and alarm decoding.
- **LogTag Link** · [`__tests__/atiParserIntegration.test.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/__tests__/atiParserIntegration.test.ts) — Link decoder regression cases.
- **Cimsense UI** · [`src/api/ble/adapterReady.ts`](<../../cimsense-cloud-ui/src/api/ble/adapterReady.ts>) — native session readiness around the decoder.
- **Protocol and fixtures** · [Local HAXO references](../README.md#local-haxo-references).

## Acceptance checklist

- [ ] Read status, settings, notes, excursions and log pages. Validate checksums and record/page completeness.
- [ ] Run the pinned HAXO simulator in seeded and empty-log modes through the development adapter. Match all 37 seeded temperature/humidity pairs in order. Check the first pair of 4.80 °C and 59.35 %RH and the five-minute interval.
- [ ] Check empty and temperature-only trips, fragmented frames, invalid readings, markers and missing pages. An interrupted read produces no completed trip.
- [ ] Check locked-device read behavior and record any errors.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Read a known physical trip and verify complete pages, sample count, timestamps and channel values.
- [ ] Interrupt the read and confirm no partial trip is accepted. Capture physical decode evidence with M1-04.

## Verification strategy

Run protocol fixtures and the pinned loopback simulator. Compare seeded, empty, malformed and interrupted trips, then verify the physical decode with M1-04. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Check stale or missing pages and preservation of validated raw bytes for LTD. See RISK-03. See the [risk register](../risks.md).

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
