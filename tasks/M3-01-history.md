# M3-01 — Save complete LTD files and reopen trips offline

**Milestone** — M3

**Priority** — 9 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R04, R13

**Depends on** — [M1-04](M1-04-trip-view.md)

**Required capabilities and inputs** — App storage, LTD byte map, fixtures and phones

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — Can run alongside M2-01 with distinct files.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Save a complete local trip and LTD that can be reviewed offline and used for later upload.

## Scope

Write the Bluetooth LTD according to the Link byte map in [Local HAXO references](../README.md#local-haxo-references). Use the pinned simulator for repeatable trips. Group by logger, sort by download date, and save optional phone location when available. Bind saved data to the appropriate signed-in user context.

## UI pages

- **Existing HAXO Trip View** — After a complete download, show whether the trip and LTD were saved. Keep the view usable when optional phone location is unavailable.
- **New HAXO Trip History page** — Add a History entry from the HAXO flow. List saved trips grouped by logger and sorted by download time. Reopen a saved trip in Trip View and provide deletion actions. The page and saved trip view must work offline for the original user.

## Implementation details

1. Persist a complete trip and immutable LTD bytes from one verified capture. Store the trip, file reference, download time, logger serial, owner and applicable team together. Keep interrupted writes and incomplete downloads out of History. Optional phone location must not block a download.
2. Use the pinned byte map and Link writer to check byte order, all four EEPROM pages, full log pages, retrieval UTC and offset, and Fletcher/CRC fields. Use the two-page fixture and a different log length to exercise computed lengths and offsets.
3. Group and sort History by serial and download time, reopen from local storage after an offline restart, and delete the selected trip or logger history without affecting unrelated files. Keep references used for later retry consistent with the saved file.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`screens/history.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/history.tsx) — History grouping, selection and deletion.
- **LogTag Link** · [`util/history.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/history.ts) — sorting and display dates.
- **LogTag Link** · [`util/storage/logger.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/storage/logger.ts) — legacy persistence patterns.
- **LogTag Link** · [`services/downloadLocation.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/services/downloadLocation.ts) — optional capture of phone location.
- **LogTag Link LTD export** · [`util/haxoLtdWriter.ts`](https://github.com/LogTag-International/LogTag-Link/blob/3f07586fb77961a41b19e03c22dca16a1481d820/LogicBTRN/util/haxoLtdWriter.ts) — ATILB-274 writer reference.
- **LogTag Link LTD export** · [`util/haxoLtdCapture.ts`](https://github.com/LogTag-International/LogTag-Link/blob/3f07586fb77961a41b19e03c22dca16a1481d820/LogicBTRN/util/haxoLtdCapture.ts) — retained Bluetooth frames and pages.
- **LogTag Link LTD export** · [`__tests__/haxoLtd.test.ts`](https://github.com/LogTag-International/LogTag-Link/blob/3f07586fb77961a41b19e03c22dca16a1481d820/LogicBTRN/__tests__/haxoLtd.test.ts) — LTD regression fixtures and checks.
- **Cimsense UI** · [`src/utils/storage.ts`](<../../cimsense-cloud-ui/src/utils/storage.ts>) — existing key-value preference pattern. Use file storage for LTD bytes.
- **Cimsense UI** · [`src/stores/useSession.ts`](<../../cimsense-cloud-ui/src/stores/useSession.ts>) — user and team identity.
- **Protocol and fixtures** · [Local HAXO references](../README.md#local-haxo-references).

## Acceptance checklist

- [ ] Save two trips, restart offline and reopen both as the original user. Delete one and verify the other still opens.
- [ ] Download with and without location permission. Store available coordinates when permission is granted.
- [ ] Validate the complete LTD against the byte map and reference trip. Check header, copied status and settings, full log pages, lengths and checksums. Include the two-page example and verify the captured status. Keep incomplete downloads out of History.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Download a physical trip, save it, close the app and reopen the saved trip without internet or the logger connected.

## Verification strategy

Validate byte-map fields and checksums on two log lengths. Test interrupted writes, restart offline, independent deletion and optional location. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Never treat a partial trip or failed save as durable History. See RISK-03. See the [risk register](../risks.md).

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
