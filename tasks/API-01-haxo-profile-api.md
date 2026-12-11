# API-01 — Add HAXO-16BT support to the profile API

**Milestone** — M2

**Priority** — 5 in the [task registry](INDEX.md)

**Status** — `TODO`

**Repository** — `cimsense-cloud-api`

**Requirements** — R08

**Depends on** — Authorized local or test API environment for the signed-in profile round trip.

**Consumers** — [M2-01](M2-01-profiles.md) for profile management and [M2-02](M2-02-deploy-start-stop.md) for BLE deployment.

## Goal and scope

Allow a signed-in team to discover HAXO-16BT as a profile model and create, read, update, select and delete a reusable configuration profile. Keep HAXO-16BT deployment over BLE. Follow the [API guide](../api-workflow.md) and [approval-first workflow](../workflow.md).

## Implementation plan inputs

1. Reproduce how the configurable model lookup and profile create/update validation handle HAXO-16BT. The local seed identifies it as sensor type 250 with `RemoteEditSupport=false`. The current configurable-model lookup only includes models with remote edit support. Add profile eligibility while preserving the existing remote edit flag and cloud-apply behavior.
2. Map supported HAXO settings to existing typed fields where their meanings match. Check whether `configuration.additionalSettings` can preserve a validated, versioned HAXO payload through create, detail read and update. Propose a schema change only if the existing contract cannot support that round trip.
3. Preserve the order and exact intent of all four alarm slots. Each slot can be **Leave unchanged**, **Disabled**, or **Configured**. A configured slot retains sensor channel, threshold, direction, trigger and duration. Verify firmware-supported mode and interval combinations with the Link reference.
4. Document the model/template response, validation errors, save payload, and the new profile ID returned by an update. Hand the verified contract to M2-01 and the deployment inputs to M2-02.

## Code references

- [M2-01 Link profile references](M2-01-profiles.md#code-references)
- [Configurable sensor types](<../../cimsense-cloud-api/CIMSenseCloud.Infrastructure/Repositories/SensorTypeTemplateMetadataProvider.cs>)
- [Profile endpoints](<../../cimsense-cloud-api/CIMSenseCloud.API/Endpoints/DeviceConfigurationProfileEndpoints.cs>)
- [Profile request and response configuration contracts](<../../cimsense-cloud-api/CIMSenseCloud.Core/ServiceTypes/DeviceConfigurationProfiles/DeviceConfigurationProfileContracts.cs>)
- [Profile model validation and persistence](<../../cimsense-cloud-api/CIMSenseCloud.Infrastructure/Repositories/DeviceConfigurationProfileRepository.cs>)

## Acceptance and verification

- [ ] HAXO-16BT appears in model discovery and the API accepts create and update requests for the local test team.
- [ ] A signed-in create, read, update and delete round trip preserves every supported field and all four numbered slot intents. Cover a mixed-state profile, invalid slot data, and the new version ID after update.
- [ ] Verify existing model behavior, team access, and that HAXO remains ineligible for cloud apply. Physical deployment and read-back are covered by M2-02.
- [ ] Run focused API tests and a diff check before self-review. After acceptance, record applicable .NET build, formatting, unit and integration outcomes and the API contract evidence.

## Progress and decisions

- Current phase — Scope identified. Implementation plan and approval pending.
- Local setup — The [physical iPhone and local API setup](../api-workflow.md#run-the-local-api-with-a-physical-iphone) verified signed-in access to the profile endpoints. A HAXO profile round trip remains pending.
- Next action — Confirm the contract and implementation plan. After approval, use an isolated worktree and `feat/api-01-haxo-profile-api` from the API `feat/haxo-16bt-support` integration branch.
