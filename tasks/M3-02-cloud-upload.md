# M3-02 — Upload, retry and view the selected team's LTD

**Milestone** — M3

**Priority** — 10 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R13, R16

**Depends on** — [M3-01](M3-01-history.md) for local storage, [API-01](API-01-ltd-import.md) for final integration

**Required capabilities and inputs** — Team API/Drive, real LTD and two test teams

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — UI preparation after M3-01 with agreed API contract. Final integration requires API-01.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Upload the existing saved LTD once and let an authorised team member open it in Cimsense Cloud.

## Scope

Use POST /api/v1/ltd-imports and the existing LTD viewer. Add progress, cancellation and retry. Bind pending uploads to the original user and team.

## UI pages

- **Existing HAXO Trip History and Trip View** — Show the saved LTD's upload status, progress, cancel and retry actions for the original user and team. Use the agreed shared Cloud Upload preference contract. Verify both states with controlled inputs before M3-05 adds the HAXO Settings control. QA-01 verifies the final end-to-end behavior.
- **Existing [Drive](<../../cimsense-cloud-ui/src/app/(main)/(tabs)/drive.tsx>) and [Drive File View](<../../cimsense-cloud-ui/src/app/(main)/drive/[uploadGuid].tsx>)** — Verify that the imported LTD appears in the selected team's Drive and opens in the existing file viewer. Make a targeted compatibility change there only if it is needed to render the HAXO trip.

## Implementation details

1. Use the existing team LTD upload and Drive viewer. Capture the original user/team and exact saved file before starting. Recheck scope before upload or retry. A session or team change must prevent an old attempt from updating the new user's queue.
2. Show progress, cancellation and retry based on the transport and API contract. A timeout or lost response can occur after the API creates a receipt. Reconcile the outcome with API-01 before retry or use the confirmed duplicate behavior. Preserve the original file and captured status.
3. Verify a real interrupted upload, original-user retry, one imported trip, and access from the intended team only. Keep local BLE completion and cloud upload results distinct.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`hooks/useLoggerDetails.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/hooks/useLoggerDetails.ts) — legacy History retry entry point.
- **LogTag Link** · [`util/loggerUpload.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/loggerUpload.ts) — upload preference and separate registration behavior.
- **Cimsense UI** · [`src/api/uploads/useUploadTeamLtdFile.ts`](<../../cimsense-cloud-ui/src/api/uploads/useUploadTeamLtdFile.ts>) — team multipart import mutation.
- **Cimsense UI** · [`src/screens/drive/useLtdUploadQueue.ts`](<../../cimsense-cloud-ui/src/screens/drive/useLtdUploadQueue.ts>) — existing queue states and receipt reconciliation.
- **Cimsense UI** · [`src/screens/drive/DriveFileView.tsx`](<../../cimsense-cloud-ui/src/screens/drive/DriveFileView.tsx>) — existing imported-trip viewer.
- **Cimsense UI** · [`src/stores/useSession.ts`](<../../cimsense-cloud-ui/src/stores/useSession.ts>) — session and team changes.
- **Cimsense API** · [`CIMSenseCloud.LogTag.API/Import/LtdImportPipeline.cs`](<../../cimsense-cloud-api/CIMSenseCloud.LogTag.API/Import/LtdImportPipeline.cs>) — account and file-content duplicate handling.

## Acceptance checklist

- [ ] With Cloud Upload enabled, upload a real file and open it in Drive. Compare serial, readings, timestamps, settings, alarms and captured Stopped status.
- [ ] With Cloud Upload disabled, keep the file local and check that team registration can still run.
- [ ] Interrupt and retry the same saved file. Verify one import. Switch teams, sign out and sign in as another user to verify isolation. Resume once as the original user for the original team.
- [ ] If Download and Stop Monitoring is offered, verify fresh status before saving a file as Stopped. Report an unconfirmed stop and preserve the captured status.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Use a saved LTD from a verified physical download for the upload and retry checks. The upload itself does not require a BLE connection.

## Verification strategy

Test progress, cancellation, deduplication and user/team switches. Verify a real interrupted retry and one Drive result with two test teams. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

An old account's request must not update the next account's queue. Resolve lost-response behavior with API-01. See RISK-05. See the [risk register](../risks.md).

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
