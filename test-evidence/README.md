# Test evidence by goal

Create a folder named after the tracker task ID for each goal, for example `test-evidence/M1-02/`. Save evidence here in the tracker checkout, not in a Cimsense Cloud UI task worktree.

- Add a `README.md` to each goal folder. Record the date, tested commit or build, platform, test scenario, expected and observed results, and anything not verified.
- Save screenshots and relevant logs alongside that README. Use names that identify the platform and scenario, such as `android-scan-location-denied.png`. If a check has no visual result, record the command and outcome instead.
- Remove credentials, tokens and confidential data from captures before saving them here. Never fabricate missing evidence.
- Link the goal folder from the task's local handoff. Confirm that the evidence is accessible before removing the UI worktree.
