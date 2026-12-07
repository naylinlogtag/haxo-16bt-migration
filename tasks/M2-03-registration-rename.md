# M2-03 — Register and rename within the selected team

**Milestone** — M2

**Priority** — 8 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R11, R12

**Depends on** — [M1-02](M1-02-discovery.md) for compatibility checks, [M2-02](M2-02-deploy-start-stop.md) for post-deploy integration

**Required capabilities and inputs** — Compatibility API and native UAT team/MAC checks

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — Compatibility checks after M1-02. Post-deploy integration after M2-02.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Register the deployed logger and sync its friendly name with the selected team.

## Scope

Check compatibility in Week 2. Use existing compatibility routes, the session token in the access_token header, and a 12-character uppercase hexadecimal MAC without separators.

## UI pages

- **Existing HAXO deployment page** — Add the selected team's registration result after successful deployment. Keep the BLE deployment and registration outcomes visible separately.
- **Existing HAXO Nearby Loggers page and Trip View** — Add a rename dialog from the selected logger's details. Show the saved friendly name on the matching nearby row and details view, including when the cached name is used offline.

## Implementation details

1. Before UI integration, check all three compatibility routes with the intended Cimsense session and team. Verify how each phone obtains the required MAC. Do not use an iOS peripheral identifier as a MAC. Record any missing identity or area-access decision.
2. Run registration after successful deployment for the same serial and selected team. Keep registration outcome separate from BLE outcome. Verify a retry does not create a second device, and keep registration available when Cloud Upload is disabled.
3. Save and sync the friendly name through the compatibility routes. Use a team-and-serial scoped cache so offline names stay associated with the correct device. Test a second phone and an account/team switch.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`util/team.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/team.ts) — registration and description calls.
- **LogTag Link** · [`util/loggerUpload.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/loggerUpload.ts) — team token and registration-only behavior.
- **LogTag Link** · [`components/download/ChangeDeviceName.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/download/ChangeDeviceName.tsx) — name validation and legacy rename flow.
- **Cimsense API** · [`CIMSenseCloud.LogTag.API/Endpoints/LogTagBtEndpoints.cs`](<../../cimsense-cloud-api/CIMSenseCloud.LogTag.API/Endpoints/LogTagBtEndpoints.cs>) — registration and description endpoints.
- **Cimsense API** · [`CIMSenseCloud.API.UnitTests/LogTag/Endpoints/LogTagBtEndpointsTests.cs`](<../../cimsense-cloud-api/CIMSenseCloud.API.UnitTests/LogTag/Endpoints/LogTagBtEndpointsTests.cs>) — auth, registration and route behavior tests.
- **Cimsense UI** · [`src/stores/useSession.ts`](<../../cimsense-cloud-ui/src/stores/useSession.ts>) — active team/account and session lifecycle.
- **Cimsense UI** · [`src/api/apiClient.ts`](<../../cimsense-cloud-ui/src/api/apiClient.ts>) — auth interceptor and request patterns.

## Acceptance checklist

- [ ] On Android and iOS verify registration auth and how the logger MAC is obtained. Check description route auth and area-restricted access.
- [ ] Register after deployment. Repeating registration leaves one device with the correct serial in the selected team.
- [ ] Rename the logger, verify the same serial shows its new name on another team phone, and reopen the cached name offline.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Connect to the intended logger and verify the serial and identity required for registration on each platform.
- [ ] Verify registration and rename affect the intended logger and team.

## Verification strategy

Check compatibility routes, MAC availability on both phones, authorized roles and two-device rename results. Check a retry and offline cache. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Report role/area uncertainty and missing MAC separately from BLE success. See RISK-06. See the [risk register](../risks.md).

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
