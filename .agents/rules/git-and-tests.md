---
trigger: glob
globs: "tests/**/*.py, PROGRESS.md"
---

# Verification Loops, Windows Path Safety & Git Hygiene Rules

1. **Spaced & Unicode Windows Paths:** Every file and CLI test suite must pass under genuine spaced and Unicode Windows directories (e.g., `C:\Temp\HA_Test_Rahul Sharma - हिंदी\`).
2. **3-Loop Stability Verification:** Execute every new module/scenario 3 consecutive times in Solo mode, 3 consecutive times in Cross-Scenario Combo integration (`tests/integration/`), and 2-3 times in Cumulative Regression with zero flakes or leaked handles.
3. **OWASP ASI01-ASI10 & SRE SLO Enforcement:** Assert fail-closed egress blocking (100%), zero plaintext secrets in logs/bundles, Runner cold boot p95 < 1.5s, IPC heartbeat kill <= 6.0s, and byte-exact Undo restoration.
4. **Human-Style Atomic Git Commits:** Never commit directly to `main`. Use `feat/<stage>-<slug>` with 2-4 focused commits (`chore`, `feat`, `test`, `docs`), lowercase imperative subjects under 65 chars, no file paths in subjects, no AI buzzwords, no em-dashes, and zero AI attribution trailers.
