# API task guide

Use the API repo's `.editorconfig`, the SDK in `global.json`, and the formatting and build/test commands in `.github/workflows/pr_build_test.yml`. Match existing endpoint, parser, import and result-mapping patterns. Keep account access and duplicate behavior covered by focused tests. For API-01, record changed-file `dotnet format --verify-no-changes` results and relevant LTD parser and API unit-test results. Use the integration workflow for account, retry and import behaviors that need the full service or database. Record any unavailable check with its reason.

[Back to the task workflow](workflow.md)
