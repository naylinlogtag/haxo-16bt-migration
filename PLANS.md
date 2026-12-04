# HAXO-16BT migration plan

## Objective and scope

Migrate the signed-in HAXO-16BT BLE workflow from LogTag Link to Cimsense Cloud UI on native Android and iOS. Keep web startup and existing onboarding working. Preserve the downloaded trip and captured logger status in its Bluetooth LTD. Upload that saved LTD through Cimsense's team-scoped import API. Keep [approved scope and unresolved decisions](decisions.md#open) visible. Signed-out workflows and SFTP evaluation belong to future work.

The [Confluence plan](https://logtagint.atlassian.net/wiki/spaces/LMD/pages/958070786/Migration+Plan+from+LogTag+Link+to+Cimsense+Cloud+UI) provides the migration scope and requirements. This tracker makes them executable. See the [task registry](tasks/INDEX.md) for order and eligibility, and [verification](verification.md) for R01–R16 traceability.

## Architecture

| Boundary | Legacy and target responsibility |
| --- | --- |
| Device and transport | Link connects to HAXO-16BT over BLE NUS. The UI reuses its existing BLE manager and adapter handling, with HAXO-specific native transport and a shared decoder. Keep direct BLE out of web startup. |
| Protocol and local data | Use Link and the pinned firmware for protocol behavior and the pinned byte map for Bluetooth LTD format. Run the same decoder against physical BLE and the loopback simulator. Save complete trips locally under the appropriate user and team context. |
| App and session | Expo Router hosts thin screens. Reuse Cimsense auth, team selection, permission gates, localization, profile services and Drive. Keep write, read-back and unconfirmed logger-state outcomes explicit. |
| Cloud import | Extend the existing Cimsense API LTD path as needed. Validate a real file and verify that the intended team can see a single import after retry. The listener remains a reference for current scope. |

## Milestones and integration checkpoints

| Milestone | Order and independently verifiable outcome |
| --- | --- |
| M1 · Read a trip | Prove version reads first, then discovery and decoding, then plain-text Trip View. Compare a known trip and verify recovery on physical Android and iOS. |
| API preparation and integration | Start compatibility work in Week 2 when inputs are ready. Establish the rejected or accepted behavior of a real Link LTD, verify the supported parser/import path, and record the team and retry contract before final M3 upload integration. |
| M2 · Configure one logger | Verify reusable profiles and all four slot intents. Read back settings, exercise Start and Stop safely, and integrate registration and rename. Begin registration compatibility checks after discovery while deployment work continues. |
| M3 · Complete field and cloud workflows | Save and reopen trips offline, add details and sharing, complete batch and Fixed Asset workflows, recover from supported faults, and verify single-import retry and team isolation through the approved Cimsense API. |
| QA · Regression and release readiness | Run R01–R16 on Android and iOS using the same physical logger in turn. Use synthetic identities for multi-logger cases. Record required automated, simulator and hardware results, approved differences and remaining limitations before release review. |

## Integration and rollback

Use the local task branch and review flow in [Git workflow](git-workflow.md). Before integration, verify dependent changes and rerun affected regressions against the current integration tip. Retain the base, local commits and evidence so the user can decide whether to revert a scoped change. Assess persistent History, pending uploads and already-written logger settings before a rollback. Data repair, device resets, remote changes and release actions require their own authorization.

Use [risks.md](risks.md) for risks and [decisions.md](decisions.md#open) for unresolved contracts, including test setup, old-trip preservation, upload preferences and area access.
