# QA-01 — Run the migration acceptance pass

**Milestone** — QA

**Priority** — 15 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R01–R16

**Depends on** — All implementation tasks

**Required capabilities and inputs** — Android/iOS, logger, fixtures and two test teams

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — Parallel evidence review is fine. Tests using the same logger must run in turn.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Verify the full HAXO-16BT workflow on Android and iOS.

## Scope

Use the pinned DeviceSimulatorV2 package in [Local HAXO references](../README.md#local-haxo-references) for checks that do not need physical BLE. Use the same physical logger on both phones for BLE acceptance and label simulator evidence. Use two test teams for cloud access checks.

## UI pages

- **No new UI page in this task.** Exercise the existing sign-in, team selection, Configuration Profiles and Drive pages, plus all HAXO pages and dialogs delivered by M1–M3. Record failures against the task that owns each screen or control.

## Implementation details

1. Run the verification matrix by feature and platform. Record Cimsense and Link commits, build variants, device/OS, firmware and protocol, fixture version and selected team. Keep simulator and physical results in separate rows.
2. On each phone use the same stopped reference trip for Link/Cimsense comparisons. Verify physical BLE, read-only download, deployment read-back, Start/Stop, offline History, sharing, and the signed-in team flow.
3. Roll up the actual commands, failed cases, retests and any unfinished checks. Use synthetic identities for multi-logger cases. Check completed task standards evidence and move any fix to the owning task or a dedicated local fix task.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`__tests__/useDeviceConnection.test.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/__tests__/useDeviceConnection.test.tsx) — download regression cases.
- **LogTag Link** · [`__tests__/useDeployProfile.test.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/__tests__/useDeployProfile.test.tsx) — deployment regression cases.
- **LogTag Link LTD export** · [`__tests__/haxoLtd.test.ts`](https://github.com/LogTag-International/LogTag-Link/blob/3f07586fb77961a41b19e03c22dca16a1481d820/LogicBTRN/__tests__/haxoLtd.test.ts) — file structure baseline.
- **Cimsense UI** · [`.github/workflows/pr_build_test.yml`](<../../cimsense-cloud-ui/.github/workflows/pr_build_test.yml>) — repo verification commands.
- **Cimsense UI** · [`src/screens/drive/DriveFileView.tsx`](<../../cimsense-cloud-ui/src/screens/drive/DriveFileView.tsx>) — cloud acceptance endpoint in the UI.
- **Cimsense API** · [`CIMSenseCloud.API.UnitTests/Endpoints/LtdImportEndpointsTests.cs`](<../../cimsense-cloud-api/CIMSenseCloud.API.UnitTests/Endpoints/LtdImportEndpointsTests.cs>) — import endpoint regression cases.
- **Protocol and fixtures** · [Local HAXO references](../README.md#local-haxo-references).

## Acceptance checklist

- [ ] Complete the verification matrix. Record the commands, local commits, firmware and platform results. Retest fixes on each affected platform.
- [ ] Compare physical trip and deployment evidence with the reference. Verify the signed-out sign-in gate, Stopped capture, physical LTD import and viewing, and original-user/team retry.
- [ ] Record remaining failures and unverified scenarios. Mark migration complete after required acceptance checks pass.

## Coding standards and local review

- [ ] Confirm completed tasks record their reviews against the [Cimsense UI coding standards](../coding-standards.md) or the [API coding and verification rules](../api-workflow.md).
- [ ] Apply the relevant repo standards to any changes made during QA and record the checks in the owning task.

## Physical BLE scenario checklist

- [ ] Rerun the applicable physical BLE scenarios on both platforms and record regressions, pending checks and approved differences.

## Verification strategy

Run the R01–R16 matrix and physical checklist. Link independent reports for both operating systems, the authorized cloud environment and regression retests. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Separate lab limitations from successful checks. Signed-out acceptance means the sign-in gate. Simulated multi-logger coverage does not establish physical multi-logger parity. See the [risk register](../risks.md).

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
