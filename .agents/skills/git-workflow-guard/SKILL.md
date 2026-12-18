---
name: git-workflow-guard
version: 1.0.0
description: Enforces human-style atomic Git commits, branch isolation, hygiene checks, and milestone tagging.
---

# Git Workflow Guard Skill

- **Branching:** Never commit directly to `main`. Use `feat/<stage>-<slug>`.
- **Pre-Commit Hygiene:** Block secrets, `.db`, `.tar.zst`, `.exe`, `.onnx`, and `.venv`; pass `ruff check .` and `ruff format --check .`.
- **Human-Style Atomic Commits:** Split into 2-4 focused commits (`chore`, `feat`, `test`, `docs`) with lowercase imperative subjects under 65 chars, no paths in subjects, no AI buzzwords, no em-dashes, and zero AI attribution trailers.
- **Merge & Tags:** Rebase onto `origin/main` and merge with `--no-ff` only after Founder `[GREEN CHECK]`.
