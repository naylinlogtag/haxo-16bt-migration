# M3-05 — Monitor nearby fixed assets and field settings

**Milestone** — M3

**Priority** — 13 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R10, R14

**Depends on** — [M1-02](M1-02-discovery.md), [M1-04](M1-04-trip-view.md), [M3-04](M3-04-batch-and-groups.md)

**Required capabilities and inputs** — BLE advertising, preferences and diagnostics

**Estimated complexity** — High. Planning estimate.

**Parallel execution** — Coordinate the Cloud Upload preference and shared Nearby Loggers UI.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Review nearby logger readings, excursions and support information.

## Scope

Add group filtering, display preferences, upload preference and diagnostics.

## UI pages

- **New HAXO Fixed Asset Monitoring page** — Add an entry from the HAXO flow. Show nearby assets, group filtering, live values, last-seen time and excursion warnings. The Download action opens the correct logger's trip flow.
- **New HAXO Settings page or panel** — Add display units, UTC/local time, graph sensitivity, vibration, scan range and Cloud Upload. Include build information and privacy, support and diagnostics actions. Reuse existing Cimsense settings or diagnostics components where they fit.

## Implementation details

1. Read current values, excursion flags and last-seen time from nearby HAXO advertisements. Filter by the selected group. Open the correct serial when the user selects Download. Keep on-air values distinct from saved trip readings.
2. Use existing Cimsense settings and theme patterns for persistent display units, UTC/local time, graph sensitivity, vibration, scan range and upload preference. Verify each preference from the screen that uses it.
3. Expose the app/build details and support/privacy actions described by the plan. Keep diagnostics focused on the failed operation and build. Exclude tokens and credentials.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`screens/fixedasset.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/fixedasset.tsx) — nearby asset screen and list updates.
- **LogTag Link** · [`components/listitems/FixedAssetListItem.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/listitems/FixedAssetListItem.tsx) — live readings, excursion indicators and actions.
- **LogTag Link** · [`util/scanner.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/scanner.ts) — advertisement parsing.
- **LogTag Link** · [`screens/settings.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/settings.tsx) — preference persistence and settings entry points.
- **LogTag Link** · [`components/settings/SettingsSupport.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/settings/SettingsSupport.tsx) — support and diagnostics actions.
- **Cimsense UI** · [`src/stores/assetChartPrefsStore.ts`](<../../cimsense-cloud-ui/src/stores/assetChartPrefsStore.ts>) — persisted chart preference example.
- **Cimsense UI** · [`src/app/(main)/debug-logs.tsx`](<../../cimsense-cloud-ui/src/app/(main)/debug-logs.tsx>) — existing diagnostics screen.

## Acceptance checklist

- [ ] On a physical logger, verify current readings, last-seen time, an excursion warning and download for the same serial.
- [ ] Change units, UTC/local time, graph sensitivity, vibration, scan range and upload preference. Reopen the app and verify they take effect.
- [ ] Check app/build information and privacy and support links. Export diagnostics that identify the failed operation and build.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] Verify relevant scan settings with a nearby physical logger and check behavior after reopening the app.
- [ ] Check the Fixed Asset flow against its task checklist where it uses a physical logger.

## Verification strategy

Verify advertisement state on hardware, restart and verify settings, and check diagnostic artifacts for relevant information only. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Keep live advertisement values separate from trip data and confirm shared upload preference wiring. See the [risk register](../risks.md).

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
