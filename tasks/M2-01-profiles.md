# M2-01 — Manage reusable HAXO profiles

**Milestone** — M2

**Priority** — 6 in the [task registry](INDEX.md)

**Status** — `TODO`

**Repositories** — `cimsense-cloud-ui` and separately approved companion work in `cimsense-cloud-api`

**Requirements** — R08

**Depends on** — [M1-04](M1-04-trip-view.md)

**Required capabilities and inputs** — Expo forms, profiles API and test team

**Estimated complexity** — Medium. Planning estimate.

**Parallel execution** — Can run alongside M3-01 with distinct files.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Create, edit, choose and delete a reusable HAXO profile.

## Scope

Reuse the Cimsense profile API. Identify any schema dependencies. Represent untouched alarm slots separately from explicitly disabled slots.

## UI pages

- **[Existing Team → Configuration Profiles list](<../../cimsense-cloud-ui/src/app/(main)/team/config-profiles.tsx>)** — Add HAXO profile entries and create, edit and delete actions within the existing feature and permission gates.
- **[Existing Configuration Profile editor flow](<../../cimsense-cloud-ui/src/app/(main)/team/config-profile-new.tsx>)** — Add the HAXO fields and four alarm slot controls. Confirm the saved profile can be reopened and selected. The physical deployment screen belongs to M2-02.

## Implementation details

1. Map Link’s reusable profile fields to the Cimsense profile request and response. Check start mode, interval, units, soak, notes, supported sensor options and alarm threshold, direction, duration and trigger. Record unsupported contract fields before adding editor choices that cannot round-trip.
2. Preserve three intents for each of the four alarm slots: unchanged, explicitly disabled and configured. Keep these distinct after editing, saving, reopening and selecting a profile.
3. Use the existing team profile screen and hooks as integration points. Keep the saved profile separate from physical logger state. M2-02 applies and verifies the profile over BLE.

## API companion

The local API's configurable profile model list requires `RemoteEditSupport=true`. HAXO-16BT (sensor type 250) has that flag set to false, so the current model list excludes it and new profile requests cannot use it. Add HAXO profile eligibility for model discovery, create and update while preserving `RemoteEditSupport=false` and BLE-only deployment.

Use existing typed profile fields where their meanings match. Verify whether `configuration.additionalSettings` can preserve a versioned HAXO payload through create, detail read and update. Cover the exact slot order and the **Leave unchanged**, **Disabled**, and **Configured** states for each of four slots, including thresholds, direction, duration, and trigger type. Propose a schema change only if the existing contract cannot support a validated round trip. Check that existing models and cloud-apply eligibility keep their current behavior.

Plan and approve the companion explicitly. Use a separate API worktree and a branch such as `feat/m2-01-haxo-profile-api` from the API integration branch. Confirm the API round trip before integrated UI acceptance. The local AWS client initialization error on the Configuration Profiles endpoint is an environment dependency to resolve for integration testing. Track it separately from HAXO eligibility. API-01 remains the LTD import task.

## Code references

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`screens/profile/create.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/screens/profile/create.tsx) — profile editor and save flow.
- **LogTag Link** · [`components/profile/ProfileCreateDetails.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/profile/ProfileCreateDetails.tsx) — recording options.
- **LogTag Link** · [`components/profile/ProfileCreateAlarms.tsx`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/components/profile/ProfileCreateAlarms.tsx) — alarm slot editor.
- **LogTag Link** · [`types/profile.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/types/profile.ts) — profile data shape.
- **Cimsense UI** · [`src/screens/team/TeamConfigProfilesScreen.tsx`](<../../cimsense-cloud-ui/src/screens/team/TeamConfigProfilesScreen.tsx>) — team profile management UI.
- **Cimsense UI** · [`src/api/device-config-profiles/useCreateDeviceConfigurationProfile.ts`](<../../cimsense-cloud-ui/src/api/device-config-profiles/useCreateDeviceConfigurationProfile.ts>) — profile create request and cache invalidation.
- **Cimsense API** · [`CIMSenseCloud.API/Validators/DeviceConfigurationProfiles/DeviceConfigurationProfileRequestValidators.cs`](<../../cimsense-cloud-api/CIMSenseCloud.API/Validators/DeviceConfigurationProfiles/DeviceConfigurationProfileRequestValidators.cs>) — request validation and supported fields.

## Acceptance checklist

- [ ] Create and edit a profile, reopen it and confirm the saved values. Delete it and verify it disappears.
- [ ] Check supported interval and mode combinations and preserve alarm thresholds, durations, trigger types and slot intent across a save.
- [ ] Record any API work that must be completed before profiles can store every supported field.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Physical BLE scenario checklist

- [ ] If the task calls for a logger check, hand off a saved profile for physical apply and read-back in M2-02. Profile editing and persistence alone do not require BLE.

## Verification strategy

Run form and profile contract checks. Reopen the same profile and verify the intent of each of its four slots. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Record unsupported fields or slot semantics before offering UI that cannot round-trip. See RISK-07. See the [risk register](../risks.md).

## Progress and decisions

- Current phase and last checkpoint — Planning on 11 December 2026. M1-04 is integrated at `1a74613c9`. Reviewed the pinned Link profile screens and the release branch, the Cimsense editor and list, and the local API request, model eligibility and persistence code. Waiting for plan approval.
- Next action and remaining inputs — Restore access for `git fetch origin`, which returned “Repository not found,” and verify the current upstream before creating the task worktree. After approval, copy the existing ignored `.env.local` into that worktree for LogTag Dev UAT login prefills. Confirm HAXO model eligibility and profile round-trip on an authorized test API.
- Decisions or discoveries — HAXO sensor type 250 is seeded with remote edits disabled, while the API profile model lookup requires remote edits. If reproduced in UAT, propose a separate API change for profile eligibility that preserves BLE-only deployment. The API stores configuration JSON and exposes `AdditionalSettings`. Verify whether a versioned four-slot HAXO payload can round-trip there before choosing a schema. Existing API updates return a new profile version and ID.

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
