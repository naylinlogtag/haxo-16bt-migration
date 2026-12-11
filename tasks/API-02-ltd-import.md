# API-02 — Verify and add HAXO-16BT LTD import support

**Milestone** — M3

**Priority** — 9 in the [task registry](INDEX.md)

**Status** — `TODO`

**Readiness or integration** — Real LTD fixture, local API base and authorized test environment pending

**Repository** — `cimsense-cloud-api`

**Requirements** — R13

**Depends on** — Real HAXO-16BT LTD from LogTag Link, confirmed local API base and an authorized test environment. Create the task branch when implementation starts

**Required capabilities and inputs** — C#, real Link LTD and authorized test API

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — Independent of M3-01 once the required inputs are available. Early compatibility investigation can start when the fixture and test environment are ready.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Import a real HAXO-16BT LTD through the existing authenticated endpoint for the selected team.

## Scope

Run the compatibility investigation when the real Link LTD and authorized test environment are ready. Use the existing LTD import path and the Link Bluetooth byte map in [Local HAXO references](../README.md#local-haxo-references) to check the parser against the real reference file. Record the parser, capability or contract changes the UI depends on.

## UI pages

- **No UI page in this task.** Implement LTD import support in the API. The existing Cimsense Drive File View is the consuming screen. M3-02 owns any UI compatibility work and verifies the imported trip there.

## Implementation details

1. Run a real Link Bluetooth LTD through the existing import flow. Record the actual result and the exact error if it rejects the file. Trace format recognition, checksum validation, device capability and registration separately. Check the actual import gate before changing capability rules used by other LTD paths.
2. Compare parsed serial, firmware, readings, timestamps, settings, alarm slots and Stopped status against the Link export and byte map. Add focused parser and import regression coverage with a valid HAXO file and a damaged or truncated fixture.
3. Verify account scope, repeated requests with identical bytes and the receipt visible to the correct team. Record the existing duplicate behavior and what M3-02 must do for a lost reply. Preserve existing supported model behavior.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link LTD export** · [`util/haxoLtdWriter.ts`](https://github.com/LogTag-International/LogTag-Link/blob/3f07586fb77961a41b19e03c22dca16a1481d820/LogicBTRN/util/haxoLtdWriter.ts) — Bluetooth LTD header, sections and checksum encoding.
- **LogTag Link LTD export** · [`__tests__/haxoLtd.test.ts`](https://github.com/LogTag-International/LogTag-Link/blob/3f07586fb77961a41b19e03c22dca16a1481d820/LogicBTRN/__tests__/haxoLtd.test.ts) — Link reference output tests.
- **Cimsense API** · [`CIMSenseCloud.API/Endpoints/LtdImportEndpoints.cs`](<../../cimsense-cloud-api/CIMSenseCloud.API/Endpoints/LtdImportEndpoints.cs>) — authenticated team LTD entry point.
- **Cimsense API** · [`CIMSenseCloud.LogTag.Ltd/LtdReader.cs`](<../../cimsense-cloud-api/CIMSenseCloud.LogTag.Ltd/LtdReader.cs>) — LTD flavor and parse path.
- **Cimsense API** · [`CIMSenseCloud.LogTag.Ltd/LtdDeviceSupport.cs`](<../../cimsense-cloud-api/CIMSenseCloud.LogTag.Ltd/LtdDeviceSupport.cs>) — capability rules shared by other paths.
- **Cimsense API** · [`CIMSenseCloud.LogTag.API/Import/LtdImportPipeline.cs`](<../../cimsense-cloud-api/CIMSenseCloud.LogTag.API/Import/LtdImportPipeline.cs>) — parse, resolve device, receipts and duplicate detection.
- **Cimsense API** · [`CIMSenseCloud.API.UnitTests/LogTag/Import/LtdImportPipelineTests.cs`](<../../cimsense-cloud-api/CIMSenseCloud.API.UnitTests/LogTag/Import/LtdImportPipelineTests.cs>) — existing import regression coverage.
- **Protocol and fixtures** · [Local HAXO references](../README.md#local-haxo-references).

## Acceptance checklist

- [ ] Reproduce import with a real Link export. Record its reference serial, readings, timestamps, settings, alarms and captured status.
- [ ] Verify the supported file imports and those values match the reference. Include a real LTD captured when Stopped.
- [ ] Document required request fields, response, access scope and duplicate/retry behavior for M3-02. Verify another team cannot retrieve the upload.

## Coding standards and local review

- [ ] Follow the API repo's [API coding and verification rules](../api-workflow.md). Record the touched code, changed-file format check, focused tests and results.
- [ ] Review account access, import routing and duplicate behavior against the reference files. Record unresolved findings and baseline failures.

## Physical BLE scenario checklist

No direct BLE check. Use an LTD from a verified physical download where required by the task.

## Verification strategy

Use relevant .NET parser/import tests and an authorized API environment. Save the real Link LTD comparison, parse failure details if any, and access and duplicate results. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Keep capability changes scoped. Distinguish a lost response from a failed import. See RISK-05. See the [risk register](../risks.md).

## Progress and decisions

- Current phase and last checkpoint — Not started
- Next action and remaining inputs — See the [task registry](INDEX.md) and dependency list
- Decisions or discoveries — Pending. Link approved changes to [the decision record](../decisions.md#decision-records).

## Definition of done

The task-specific acceptance checklist and applicable [quality gates](../verification.md#quality-gates) have supporting evidence. Required review findings are resolved or explicitly accepted. Record any authorized integration and the final result in this task file.

## Local handoff and evidence

- Base commit, task branch, worktree and commit — Pending
- Changed files and summary — Pending
- Code references used and behavior preserved or intentionally changed — Pending
- Coding-standard review outcome — Pending
- Commands and outcomes — Pending
- Device, simulator or API evidence, as applicable — Pending
- Review findings, pending checks and next action — Pending
