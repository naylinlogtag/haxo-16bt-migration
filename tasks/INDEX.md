# Migration task registry

This table owns task execution status and dependencies. Priority is the existing plan order. Readiness can differ from priority. The preparation rules below preserve early API and compatibility work. Task files hold scope, acceptance, checkpoints and evidence.

| Task | Title | Milestone | Order | Dependencies | Status | Blocker or readiness input | Verification |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [M1-01](M1-01-native-ble-firmware.md) | Native BLE firmware and protocol | M1 | 1 | None | DONE | Integrated locally as `b6cfc743a`. | Both phones read firmware 15.0.A and protocol 19 from the same HAXO. Android scan worked with Location denied and recovered after Bluetooth was restored. 549 post-merge tests passed. |
| [M1-02](M1-02-discovery.md) | Discovery and identity | M1 | 2 | M1-01 | DONE | Integrated locally as `3a69e75e2`. | User confirmed hands-on acceptance; 574 post-merge tests and diff check passed. See [evidence](../test-evidence/M1-02/README.md). |
| [M1-03](M1-03-trip-decoder.md) | Protocol-19 trip decoder | M1 | 3 | M1-01 | TODO | See dependencies and task inputs | Not verified |
| [M1-04](M1-04-trip-view.md) | Plain-text Trip View and retry | M1 | 4 | M1-02, M1-03 | TODO | See dependencies and task inputs | Not verified |
| [API-01](API-01-ltd-import.md) | HAXO-16BT LTD import | API | 5 | None | TODO | Real LTD fixture, local API base and authorized test environment pending | Not verified |
| [M2-01](M2-01-profiles.md) | Reusable HAXO profiles | M2 | 6 | M1-04 | TODO | See dependencies and task inputs | Not verified |
| [M2-02](M2-02-deploy-start-stop.md) | Deploy profile and Start/Stop | M2 | 7 | M2-01 | TODO | See dependencies and task inputs | Not verified |
| [M2-03](M2-03-registration-rename.md) | Registration and rename | M2 | 8 | M1-02, M2-02 | TODO | See dependencies and task inputs | Not verified |
| [M3-01](M3-01-history.md) | Offline History and local LTD | M3 | 9 | M1-04 | TODO | See dependencies and task inputs | Not verified |
| [M3-02](M3-02-cloud-upload.md) | Cloud upload and retry | M3 | 10 | API-01, M3-01 | TODO | See dependencies and task inputs | Not verified |
| [M3-03](M3-03-details-and-sharing.md) | Trip details and sharing | M3 | 11 | M3-01 | TODO | See dependencies and task inputs | Not verified |
| [M3-04](M3-04-batch-and-groups.md) | Batch and saved groups | M3 | 12 | M1-04, M2-02 | TODO | See dependencies and task inputs | Not verified |
| [M3-05](M3-05-fixed-assets-and-settings.md) | Fixed Assets and settings | M3 | 13 | M1-02, M1-04, M3-04 | TODO | See dependencies and task inputs | Not verified |
| [M3-06](M3-06-recovery.md) | Locked devices and recovery | M3 | 14 | M1-04, M2-02, M2-03 | TODO | See dependencies and task inputs | Not verified |
| [QA-01](QA-01-regression.md) | Final regression | QA | 15 | All 14 implementation tasks | TODO | See dependencies and task inputs | Not verified |

## Status transitions

- `TODO` — Identified and unstarted. Resolve dependencies and required inputs first.
- `READY` — Required upstream tasks are `DONE`, required inputs are confirmed, and scope and acceptance are clear.
- `IN_PROGRESS` — A named owner started the task and recorded a branch or verification location and next action.
- `IN_REVIEW` — The diff or QA evidence is reviewable. Keep any remaining manual verification visible.
- `BLOCKED` — A required action cannot proceed. Record the blocker, attempted work, unblocking action and any independent work that can continue. Re-evaluate eligibility when the blocker changes.
- `DONE` — Required acceptance, gates, code review and any authorized integration are complete, with evidence linked. A reproducible regression can reopen a task.

## Preparation and integration

- M1-01 is the intended first implementation. Resolve its readiness blockers first.
- Start API-01 in Week 2 as planned when its fixture, local base and authorized test environment are available. API investigation and UI work may proceed independently. The real team import is required for final M3-02.
- Registration/rename compatibility checks in M2-03 may start after M1-02. Full post-deploy integration requires M2-02. M3-02 may implement the scoped upload UI and retry logic against the agreed contract after M3-01, including controlled stub tests. Live integration waits for API-01. Record preparation under the owning task without promoting or closing it based on partial work.
- After M1-04, profile and History work can proceed with separate ownership. M3-02 and M3-03 can prepare independently after M3-01. Sequence changes if both touch Trip View, a shared service or a real logger. QA-01 follows all implementation tasks.

## Dependency map

Primary paths shown here. The registry also lists direct verification and integration prerequisites.

```mermaid
flowchart TD
  M101["M1-01"] --> M102["M1-02"]
  M101 --> M103["M1-03"]
  M102 --> M104["M1-04"]
  M103 --> M104
  M104 --> M201["M2-01"] --> M202["M2-02"] --> M203["M2-03"]
  M104 --> M301["M3-01"] --> M302["M3-02"]
  API["API-01"] --> M302
  M301 --> M303["M3-03"]
  M202 --> M304["M3-04"] --> M305["M3-05"]
  M203 --> M306["M3-06"]
  M302 --> QA["QA-01"]
  M303 --> QA
  M305 --> QA
  M306 --> QA
```
