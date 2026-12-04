# HAXO-16BT migration task tracker

Implement the HAXO-16BT workflow in `cimsense-cloud-ui` for signed-in Android and iOS users. Start with native BLE reading. Add profile deployment and monitoring next, then complete field workflows and cloud upload.

- Requirements and acceptance criteria come from [Confluence migration plan, version 19](https://logtagint.atlassian.net/wiki/spaces/LMD/pages/958070786/Migration+Plan+from+LogTag+Link+to+Cimsense+Cloud+UI).
- Keep this tracker under `/Users/logtag/Documents/haxo-16bt-migration`. Keep code and commits in local Git branches.
- Start at [AGENTS.md](AGENTS.md). M1-01 is the intended first implementation after its readiness inputs are confirmed.
- Start with the [agent workflow](workflow.md) for one task. It links to the local Git guide, agent prompts, and API checks. See also [Decisions](decisions.md), [Verification](verification.md), and the [Task template](task-template.md).
- Read the [Cimsense UI coding standards](coding-standards.md) before implementing or reviewing a UI task.
- Use the [Codex setup guide](codex-setup.md) for agent and skill discovery. See the [framework assessment](reports/assessment.md) and [validation results](reports/framework-validation.md).

## Local HAXO references

| Reference | When to use it |
| --- | --- |
| [Link Bluetooth replies to LTD byte map](<../mine/haxo_16bt/ltd_file_format/Byte map from Link Bluetooth replies to the LTD file.md>) | Use this as the format reference for the HAXO-16BT Bluetooth LTD writer and API import checks. It covers format `0x1200`, copied status and EEPROM data, full log pages, retrieval timestamp, field byte order, checksums and CRCs. The 985-byte worked example has two log pages. Derive file length and trailing offsets from the actual log length. |
| [DeviceSimulatorV2 HAXO setup](../mine/haxo_16bt/DeviceSimulatorV2-osx-arm64-20261124T201555Z-16b85fd/docs/HAXO-16BT-BLE.md) | Use this exact Apple Silicon package for repeatable HAXO tests that do not require physical BLE. Start with the [simulator QA guide](../mine/haxo_16bt/DeviceSimulatorV2-osx-arm64-20261124T201555Z-16b85fd/README-QA.md) and use the HAXO loopback instructions with its development-only TypeScript adapter. |
| [Pinned LogicBT firmware snapshot](../mine/haxo_16bt/logicbt-firmware-b1ab14e52e5c819aba26c9660df94f3192f45541/Readme.md) | Consult this snapshot for command IDs, reply layout, settings and logger state transitions. Start with [command definitions](../mine/haxo_16bt/logicbt-firmware-b1ab14e52e5c819aba26c9660df94f3192f45541/source/comm_defs.h), [command handlers](../mine/haxo_16bt/logicbt-firmware-b1ab14e52e5c819aba26c9660df94f3192f45541/source/commsHandler.c) and [memory layout](../mine/haxo_16bt/logicbt-firmware-b1ab14e52e5c819aba26c9660df94f3192f45541/source/memManager.h). Record the version reported by the physical logger during hardware checks. |

## Code baselines

See [repository locations and branches](AGENTS.md#repository-locations) for the local LogTag Link and Cimsense UI checkouts.

- Task references use LogTag Link commit `cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b` from the migration plan for existing behavior. References labelled **LogTag Link LTD export** use commit `3f07586fb77961a41b19e03c22dca16a1481d820` from ATILB-274 for the Bluetooth LTD writer, capture and tests.
- Cimsense references link to local files. They were checked against UI `7b811d97b` and API `9db2a71ee`. Use the versions on the task branch when implementing. If a file moved or behavior differs, record the replacement path or the decision in the task.
- Each task includes a coding-standard checklist and review evidence. Read the linked standard before editing and use it again during local review.

## UI plan

Each task lists the pages and controls it owns. Use **Devices → Nearby Loggers** after sign-in and team selection. Place the labeled button below the Devices search row and above the list controls. See [M1-01 UI placement](tasks/M1-01-native-ble-firmware.md#ui-pages). New HAXO pages use the names listed in the tasks. Agents should choose routes and shared components that fit Cimsense's existing navigation and permissions.

## Task order

Use [the task registry](tasks/INDEX.md) for the ordered list, dependencies and readiness. Use [PLANS.md](PLANS.md) for milestone outcomes and [PROGRESS.md](PROGRESS.md) for the current checkpoint.
