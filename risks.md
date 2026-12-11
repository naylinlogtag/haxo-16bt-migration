# Migration risks

Probability is a planning estimate. Confirmed observations and unknown contract details are tracked separately in [decisions.md](decisions.md#open).

| ID | Risk | Probability | Impact | Mitigation | Tasks | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RISK-01 | Native build connects to the wrong UAT/Devtest target or cannot access its test team | Medium | High | Confirm Expo variant, API target and team before the first phone test | M1-01, M2-03, M3-02 | Open |
| RISK-02 | Firmware, permissions, MTU or radio behavior varies by phone | Medium | High | Compare the same physical logger on Android and iOS, then run interruption and recovery checks | M1-01–04, QA-01 | Open |
| RISK-03 | Missing or stale pages are treated as a complete trip | Medium | High | Check lengths, checksums, session identity and page completeness. Test empty, truncated and interrupted reads | M1-03, M3-01 | Open |
| RISK-04 | Start clears the old trip or a lost reply triggers a duplicate command | Medium | High | Agree how to preserve the previous trip. Use disposable data, verify write read-back and use fresh same-serial status before retry | M2-02, M3-06 | Open |
| RISK-05 | LTD imports differ from the Link file or retries produce duplicates | Medium | High | Compare a real reference LTD and receipt. Confirm the lost-response and duplicate contract, then verify two-team isolation | API-02, M3-02, QA-01 | Open |
| RISK-06 | MAC, role permissions or area limits block registration or rename | Medium | High | Run early compatibility checks on both platforms and keep unresolved capability questions open | M2-03 | Open |
| RISK-07 | Cimsense profiles cannot represent untouched versus disabled alarms | Medium | High | Verify profile round trip and all four alarm read-backs. Raise a contract decision before weakening behavior | API-01, M2-01, M2-02 | Open |
| RISK-08 | Simulator results are mistaken for hardware or synthetic identities reach an external environment | Medium | High | Record evidence type and keep synthetic runs local. Require approved devices, accounts and test targets | M1-03, M2-02, M3-04, QA-01 | Open |
| RISK-09 | Parallel tasks overlap or carry unverified assumptions between sessions | Medium | Medium | Assign file ownership, use separate worktrees when needed and checkpoint exact state and evidence | All | Mitigated by workflow |
| RISK-10 | Native HAXO changes break web startup or Wi-Fi/Fusion onboarding | Medium | High | Keep native dependencies behind a platform boundary and run targeted regressions and the web export | M1-01, M1-04, QA-01 | Open |
