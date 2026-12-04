# M1-01 — Prove native BLE firmware and protocol reads

**Milestone** — M1

**Priority** — 1 in the [task registry](INDEX.md)

**Status and blockers** — [Task registry](INDEX.md). Task-specific capability and input requirements are below.

**Repository** — `cimsense-cloud-ui`

**Requirements** — R01, R02, R16

**Depends on** — Local HAXO integration branch, [LogTag Dev UAT account and native setup](../decisions.md#development-sign-in), test team, physical HAXO-16BT, Android phone and iPhone

**Required capabilities and inputs** — Expo dev build, HAXO logger, Android, iOS and UAT

**Estimated complexity** — Medium. Planning estimate.

**Parallel execution** — Serial implementation. Read-only tracing can run in parallel.

## Context

Use the [migration plan](../PLANS.md), [execution workflow](../workflow.md), and [verification rules](../verification.md). Trace the references below from the legacy entry point to the target boundary. Record evidenced Link behavior and differences in this task.

## Goal

Read and display the firmware and protocol versions of one nearby HAXO-16BT after Cimsense sign-in and team selection.

## Scope

Reuse the existing BLE manager and permission handling. Use a HAXO-specific native NUS client and a minimal app entry point. Keep logger operations read-only. Discovery refinements, trip download and logger writes follow in later tasks.

## UI pages

- **[Existing Devices tab](<../../cimsense-cloud-ui/src/app/(main)/(tabs)/devices.tsx>)** — After sign-in and team selection, add a labeled, native-only **Nearby Loggers** button directly below the **Search Devices…** and **Add Device** row, above the grid, refresh, sort and filter controls. Show it even when the selected team has no devices.
- **Navigation** — Open the page through **Devices → Nearby Loggers → Select logger**. Attach the button to the Devices tab. The Dashboard and Add Device wizard retain their existing controls and routes.
- **New Nearby Loggers page** — Show the minimum device selection, connection status, firmware version, protocol version and a recoverable error state. M1-02 expands the discovery controls. M1-04 adds the trip view.

## Implementation details

1. Add a thin, authenticated native entry point after team selection. Use only the discovery needed to connect to one HAXO for this task. Leave button selection and range controls to M1-02.
2. Follow the Link NUS connection setup and firmware request path. Check the version command and reply against the pinned firmware snapshot. Reuse Cimsense’s BLE manager, adapter readiness and applicable permission handling. Connect, discover NUS, subscribe to TX before writing on RX, and wait for a validated version reply with a bounded timeout.
3. Map service missing, denied permission, radio off, disconnect, timeout and invalid replies to clear outcomes. Release listeners and the connection on exit or retry. Use the simulator’s firmware reply as a parser fixture and capture real replies on both phones.

## Code references

- **Cimsense UI** · [Shared dashboard screen](../../cimsense-cloud-ui/src/screens/dashboard/Dashboard.tsx) — Check the native Devices toolbar and its reuse by Dashboard before placing the action.

Legacy references are the behavior baseline. Target references are integration points to check on the task branch. Record relevant functions, contracts and limitations in the local handoff.

- **LogTag Link** · [`util/connection/connection.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connection.ts) — NUS setup, TX subscription and UART dispatch.
- **LogTag Link** · [`util/connection/connectionCommands.ts:182`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connectionCommands.ts#L182) — firmware request and command writes.
- **LogTag Link** · [`util/connection/connectionParser.ts`](https://github.com/LogTag-International/LogTag-Link/blob/cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b/LogicBTRN/util/connection/connectionParser.ts) — reply assembly and firmware report dispatch.
- **Cimsense UI** · [`src/api/ble/bleManager.ts`](<../../cimsense-cloud-ui/src/api/ble/bleManager.ts>) — lazy native BLE manager.
- **Cimsense UI** · [`src/api/ble/adapterReady.ts`](<../../cimsense-cloud-ui/src/api/ble/adapterReady.ts>) — adapter readiness and fault outcomes.
- **Cimsense UI** · [`src/api/logtag/LogTagBleClient.ts`](<../../cimsense-cloud-ui/src/api/logtag/LogTagBleClient.ts>) — permission and session lifecycle patterns. Its LTM protocol serves Wi-Fi loggers.
- **Cimsense UI** · [`src/app/(main)/_layout.tsx`](<../../cimsense-cloud-ui/src/app/(main)/_layout.tsx>) — authenticated layout and team context.
- **Protocol and fixtures** · [Local HAXO references](../README.md#local-haxo-references).

## Acceptance checklist

- [ ] Signed-in users can enter the flow after choosing a team. A signed-out user is prompted to sign in.
- [ ] On Android, connect to the physical test logger, subscribe to NUS TX, send the version request on RX and display the firmware and protocol reply.
- [ ] Repeat the version read on iPhone using the same logger. Record both results, the logger label, OS versions and build.
- [ ] Disconnect cleanly. A Bluetooth-off, denied permission or failed read has a clear result and can be retried after recovery.
- [ ] On native Devices, verify the labeled button appears below the search row and above the toolbar, including with an empty device list. Tap it and confirm it opens Nearby Loggers directly.
- [ ] Verify that the existing Add Device wizard and Dashboard still behave as before. The web app starts without loading the native BLE module or showing the Nearby Loggers action.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](../coding-standards.md). Check types, file placement, i18n and lifecycle handling where applicable. Record the review outcome.
- [ ] Record lint, type-check, Jest and diff-check results. Include web and Android/iOS evidence when applicable, or mark each pending check with its reason.

## Verification strategy

Stub NUS version replies and adapter failures in Jest. Run the web export and onboarding regression. Collect the same physical logger’s version reply from both native builds. Record the expected and observed results under [verification](../verification.md).

## Risks and edge cases

Verify subscribe-before-write, wrong service, timeout and cleanup. See RISK-01, RISK-02 and RISK-10. See the [risk register](../risks.md).

## Progress and decisions

- Current phase and last checkpoint — G1 readiness checked on 2026-12-04 (Pacific/Auckland). M1-01 remains BLOCKED.
- Next action — Create the default local integration branch if it is missing, then establish the task worktree using the [Git guide](../git-workflow.md#branches). Continue with local setup, code tracing, and software checks while physical acceptance is pending. Use [ADB for Android](../verification.md#android-verification-with-adb). Verify native sign-in and test team access on both phones, then collect BLE evidence from the same physical HAXO-16BT.
- Decisions or discoveries — Cimsense UI has only local `main`. Its tip matches the locally recorded `origin/main` at `8cb2758dfe72561e94047e10b94a9d0630a666b2`. The upstream was not fetched. The existing `package-lock.json` edit remains in the main checkout. The UAT credentials file is readable. Native sign-in and test team access remain unverified.

## Definition of done

The task-specific acceptance checklist and applicable [quality gates](../verification.md#quality-gates) have supporting evidence. Required review findings are resolved or explicitly accepted. Update the task registry and progress after any authorized local integration.

## Local handoff and evidence

- Base commit, task branch and worktree — Pending local integration branch setup. Inspected the existing checkout at `/Users/logtag/Documents/cimsense-cloud-ui`. No task worktree exists.
- Commit status and changed files — Local task, registry and progress checkpoint edits only. No app changes, commits or merges.
- Code references — Confirmed the pinned Link commit `cf2ef4e319b9b4cc738d8f06d615d86164ba6d2b` and local release tip `f161edaef061c1c1744b53168f58f071913cf9a6` resolve. Confirmed the pinned firmware and simulator directories exist. G2 protocol tracing and planning are pending readiness.
- Readiness commands — `git status --short --branch`, `git worktree list` and `git for-each-ref` confirmed the UI checkout and refs above. `git rev-parse` confirmed the local Link refs.
- Device checks — `adb devices -l` could not start the ADB listener in this session. `xcrun devicectl list devices --timeout 10` timed out. A USB inventory check showed no matching device entries. A later `adb devices -l` run with approved local access detected an attached Android phone. Native sign-in, iPhone and logger readiness remain unconfirmed.
- Verification and review — App lint, type-check, Jest, web export, builds and simulator or physical acceptance were not run. Independent implementation review is pending a reviewable diff. Resume at G1 with the confirmed branch and native UAT and hardware inputs.
