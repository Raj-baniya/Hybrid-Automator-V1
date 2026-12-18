---
name: scenario-green-check-builder
version: 1.0.0
description: Enforces incremental single-module implementation, testing loops, founder checks, and blocker escalation.
---

# Scenario Green Check Builder Skill

1. **Verification Pre-Check:** Confirm branch `feat/<stage>-<slug>` and read only the active stage criteria in `docs/03_Green_Check_Scenario_Testing_Roadmap.md` plus the active build spec/runbook.
2. **5-Layer Gate Pipeline:**
   - Layer 1: `ruff check .` + `ruff format --check .` + banned-pattern scan.
   - Layer 2: Pydantic v2 schema and `Decimal` math gate validation.
   - Layer 3: AST, 3-layer egress, DPAPI vault, and OWASP `ASI01`-`ASI10` audit via `@security-verifier`.
   - Layer 4: Unit and Unicode/spaced Windows path test suites (`tests/unit/`, `tests/windows_paths/`).
   - Layer 5: Cross-scenario combo integration (`tests/integration/`) and cumulative regression.
3. **3-Loop Stability Verification:** Execute Solo 3x, Combo 3x, and Cumulative Regression 2-3x with zero flakes or leaked handles.
4. **Live Founder Check:** Pause and output `[AWAITING FOUNDER GREEN CHECK]` until explicit human verification on a real Windows PC.
5. **2-Attempt Blocker Protocol:** Halt after 2 failed fix attempts and write `blockers/BLOCKER_<STAGE>_<slug>.md`.
