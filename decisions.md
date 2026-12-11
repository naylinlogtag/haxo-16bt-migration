# Decisions

## Agreed

- **Local development.** An agent executing a task may create the default local HAXO-16BT integration branch from updated Cimsense UI main when it is missing. Each UI task branches from it and returns to it after local review and explicit merge approval.
- **Platform and sign-in.** Android and iOS support direct HAXO BLE for signed-in users after team selection. Keep web startup working.
- **Trip file and cloud path.** Upload the complete saved HAXO-16BT LTD through the Cimsense LTD import API for the selected team. The file contains the status captured from the logger, including Stopped when confirmed and captured.
- **Scope exclusions.** PIN unlock, factory reset, DFU, deployment-time profile XML upload, QR logger selection, and signed-out entry are outside this migration.

[Confluence migration plan, version 19](https://logtagint.atlassian.net/wiki/spaces/LMD/pages/958070786/Migration+Plan+from+LogTag+Link+to+Cimsense+Cloud+UI)

## Development sign-in

Use this account for the [LogTag Dev UAT web sign-in](https://logtag-dev.uat.cimsense-cloud.com/).

On this Mac, use the credentials in `.local/uat-credentials.md`.

Keep the local credentials out of commits, screenshots, logs and test evidence.

Run these commands from the active Cimsense UI task checkout or `/Users/logtag/Documents/cimsense-cloud-ui` when using the main working copy. Use the same configuration for both native platforms. The iOS command below installs on the physical test iPhone, not the simulator. If you use a different connected iPhone, replace the device ID with that phone’s ID.

```sh
APP_VARIANT=dev \
EXPO_PUBLIC_APIBaseURL=https://apicf-logtag-dev.uat.cimsense-cloud.com \
EXPO_PUBLIC_WhiteLabelOrigin=https://logtag-dev.uat.cimsense-cloud.com \
npm run ios -- --device 00008101-00111DE101BA001E

APP_VARIANT=dev \
EXPO_PUBLIC_APIBaseURL=https://apicf-logtag-dev.uat.cimsense-cloud.com \
EXPO_PUBLIC_WhiteLabelOrigin=https://logtag-dev.uat.cimsense-cloud.com \
npm run android
```

The native development configuration is confirmed. Native sign-in and access to the required test team are pending verification.

### Login prefills for local testing

The Cimsense Cloud UI branch `feat/haxo-16bt-support` supports login prefills for a local development build targeting LogTag Dev UAT. In the UI checkout used to run Expo, use the ignored `.env.local` file with these variable names:

- `EXPO_PUBLIC_TEST_LOGIN_EMAIL`
- `EXPO_PUBLIC_TEST_LOGIN_PASSWORD`

The values only prefill the form; testers still submit sign-in. Prefills are disabled in production builds, for other origins, and for impersonation or cross-cloud email links. If the fields are blank, check that the active checkout or worktree has the local file and restart Expo after changing it. Git does not carry the ignored file into a new worktree.

Use only an authorized UAT test account. Expo can embed `EXPO_PUBLIC_*` values in development bundles, so do not distribute a bundle built with these values. Never commit the file or include its values in screenshots, logs, or reports.

## Open

| Decision or check | Resolve during |
| --- | --- |
| Confirm the actual name of the local integration branch | M1-01 setup |
| Verify native sign-in and test team access on both phones using the commands above | M1-01 setup |
| Check whether cloud profiles need schema changes for HAXO settings and untouched alarm slots | API-01 / M2-01 |
| Verify how both phones obtain the MAC required by registration. Check whether team-wide descriptions are acceptable for users with area restrictions. | M2-03 |
| Confirm whether the M3 reference to visibility in LogTag Online® is a release check. The selected upload path is the Cimsense LTD API. | API-02 / M3-02 |
| Confirm if the product will offer a combined Download and Stop Monitoring action. If offered, capture a fresh status after the confirmed stop. | M2-02 / M3-02 |


## Decision records

Dates below record when the existing decisions were captured in this framework. Original approval evidence is linked where applicable.

| ID | Date | Context | Decision and rationale | Alternative considered | Consequence | Tasks | Approval |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DEC-01 | 2026-12-04 | Local work with parallel development | Use a local HAXO integration branch and scoped task branches. Keep tracker and evidence local | Shared feature branches and external PRs | Review locally and obtain explicit integration permission | All | User direction |
| DEC-02 | 2026-12-04 | Mirror Link outcomes in Cimsense | Require sign-in and team selection for native HAXO. Preserve offline reopening after sign-in | Explicit signed-out workflow | Defer signed-out access. Leave web and other onboarding compatible | M1 and M3 | Existing migration plan |
| DEC-03 | 2026-12-04 | Move saved trips to the selected team | Use the exact saved Bluetooth LTD and the existing Cimsense LTD API path | Legacy transfer or a new upload path | Verify access, data integrity and duplicate handling through API-02 | API-02, M3-01, M3-02 | Existing migration plan |
| DEC-04 | 2026-12-04 | Resume workflow without chat history | Make the task registry the execution-status authority. Keep evidence and next action in task checkpoints | Maintain status separately in each task | Refresh the progress rollup from the registry and task evidence | All | Framework convention |

**DEC-04 update:** Each goal file now owns execution status and the resume checkpoint. The index owns order and dependencies only. The progress summary is historical; report from goal files on request.

## Cross-task questions

| Question | Affected tasks | Resolution required |
| --- | --- | --- |
| How is the existing trip preserved before Start when durable History is scheduled later? | M2-02, M3-01 | Agree on an interim path before a physical Start test. Preserve the previous-trip offer. |
| Which shared Cloud Upload preference and default should the flows use before the settings control lands? | M2-03, M3-02, M3-05 | Confirm the contract and controlled tests first. Verify the final UI end-to-end in QA-01. |
