# API task guide

Use the API repo's `.editorconfig`, the SDK in `global.json`, and the formatting and build/test commands in `.github/workflows/pr_build_test.yml`. Match existing endpoint, parser, import and result-mapping patterns. Keep account access and duplicate behavior covered by focused tests. For API-01, record changed-file `dotnet format --verify-no-changes` results and relevant LTD parser and API unit-test results. Use the integration workflow for account, retry and import behaviors that need the full service or database. Record any unavailable check with its reason.

## Local branches and worktrees

Use the [shared Git workflow](git-workflow.md) from the API repository. Fetch API `origin/main` and check integration-branch ancestry before each task. Use `feat/haxo-16bt-support` as the API integration branch and name task branches `<type>/<task-id>-<short-summary>`, for example `feat/api-01-ltd-import`. Use a task worktree when the main checkout contains local edits. For local tests, copy any needed ignored Development settings into the task worktree and verify Git ignores them before running the API.

Follow the same plan, verification and local merge approval steps as UI work. Keep UI and API commits in their respective repositories.

## API companion to a UI task

Record the API companion in the owning task. Use a separate API branch and worktree, even when both changes share a task ID. Capture the contract and required approvals before implementation. Start with focused endpoint or service tests and a diff check before self-review. After acceptance, run the applicable API build, formatting, unit and integration checks. Record the test environment and confirm API compatibility before the UI integration acceptance is complete.

For [M2-01](tasks/M2-01-profiles.md#api-companion), verify HAXO model eligibility, profile CRUD, all four alarm slot intents, and that BLE deployment remains the supported path. Keep local environment setup issues visible in the evidence.

## Run the local API with a physical iPhone

Start the local Cimsense API on the Mac mini's LAN address and port 5087. The local launcher uses the isolated PostgreSQL database and local-only AWS client settings. If the API is already running, reuse it.

```sh
sh /Users/logtag/Documents/mine/run-cimsense-local-api.sh 192.168.24.181 5087
```

In another terminal, run this from the Cimsense UI checkout or task worktree. The working test iPhone uses the default Metro port 8081. Confirm that it is serving Cimsense Cloud UI if another Expo project is open.

```sh
MAC_IP=192.168.24.181

APP_VARIANT=logtagdev \
EXPO_PUBLIC_APIBaseURL="http://$MAC_IP:5087" \
EXPO_PUBLIC_WhiteLabelOrigin=http://localhost \
npm run ios -- --device 00008101-00111DE101BA001E
```

Use the Mac's current LAN IP if it changes. Keep the Mac and iPhone on the same network. Sign in to **HAXO Local Test** with the local test account. Use the ignored UI `.env.local` for login prefills and keep its values out of the workflow and evidence.

[Back to the task workflow](workflow.md)
