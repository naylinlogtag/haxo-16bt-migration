---
name: verify-parity
description: Compare Cimsense HAXO behavior or LTD output against the pinned Link reference and migration acceptance criteria.
---

# verify-parity

- **Inputs** — Task or requirement IDs, reference fixture or device and target build/commit.
- **Context** — Task acceptance, Link references and verification.md. Read approved decisions only when needed.
- **Procedure** — Compare inputs, expected output, ordering, units, timestamps, state and failure handling for relevant platforms. Separate static, mocked, simulated, integration and physical evidence.
- **Output** — Record each expected and actual outcome and a parity status with evidence. Link approved differences and unresolved gaps.
- **Checks and stopping conditions** — Keep verification read-only unless separately authorized test effects are specified. A missing fixture, phone or independent reference is an unverified or blocked case.
