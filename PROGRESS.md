# PROGRESS.md — Hybrid Automator V1 Master Green-Check Tracker

## Stage 0 (S00) Granular Module Tracker (`feat/s00-core-harness`)

- **M0.1 — Bootstrap & Safe Subprocess:** `pyproject.toml`, `locks/core.lock`, `app/config.py`, `app/core/subprocess_safe.py` + Unicode/spaced path tests | Status: `[ ] Pending` | Solo 3x: `[ ]` | Commit: `-`
- **M0.2 — Persistence Layer:** `alembic/` migrations, `app/core/db.py` (SQLite WAL), `app/core/data_db.py` + combo M0.1-M0.2 | Status: `[ ] Pending` | Solo 3x: `[ ]` | Commit: `-`
- **M0.3 — Secrets, Receipts & Decimal Gate (/boost):** `app/core/secrets_vault.py`, `redactor.py`, `receipts.py`, `math_gate.py` + combo M0.1-M0.3 | Status: `[ ] Pending` | Solo 3x: `[ ]` | Commit: `-`
- **M0.4 — Security Cage, Pre-Warmed Pool & Undo (/boost):** `ast_gate.py`, `ipc_pipe.py`, `sandbox_runner.py`, `egress_proxy.py` + `sitecustomize.py`, `undo_snapshot.py`, `risk_policy.py` | Status: `[ ] Pending` | Solo 3x: `[ ]` | Commit: `-`
- **M0.5 — Compiler, 3-Layer Skill Engine & Telegram (/swarm):** `llm_router.py`, `spec_card.py`, `rubric_router.py`, `compiler.py`, `uv_installer.py`, `telegram_gateway.py`, `app/engine/skills/*` | Status: `[ ] Pending` | Solo 3x: `[ ]` | Commit: `-`
- **M0.6 — Thin PySide6 Console & Hello-Security Proof (/swarm + Live PC):** `app/main.py`, `app/ui/{main_window,settings_dialog,approval_modal}.py` + Live PC & Phone Green Check | Status: `[ ] Pending` | Solo 3x: `[ ]` | Commit: `-`

## Master Scenario Lock Status (Strict Sequential Unlock)

- **S00 (Core):** Stage 0 Core Harness, Security Cage, Compiler & Telegram (`feat/s00-core-harness`) — **ACTIVE / UNLOCKED** — Solo 3x: `[ ]` | Combo 3x: `[ ]` | Live-PC Green Check: `[ ]`
- **S01 (Wave 1):** Client E-Commerce Gifting Proof (`feat/s01-client-gifting`) — `[LOCKED]`
- **S02–S10 (Wave 1):** Invoice Reconciler, Video Pipeline, IG/YT Growth, Competitor War Room, Overnight Pre-Work, B2B Lead Hunter, Legacy UIA + Screen Co-Pilot, Self-Healing Code, Intrusion Shield — `[LOCKED]`
- **STC (Commercial):** Ed25519 Licensing, Velopack + Signing, Razorpay + Admin Center, CIMD OAuth Broker, 24/7 Cloud Worker `ha-worker` (`feat/stage-c-commercial`) — `[LOCKED]`
- **S11–S19 (Wave 2):** Heavy Analytics, Podcast/Dubbing + Live Voice Bridge, Ad Variants, Paid Ads FinOps, SEO Engine, Visual QA, Dynamic Pricing/<5ms Expiry, Support MCP/Memory, Bill-Slasher Sentinels — `[LOCKED]`
- **S20–S30 (Wave 3):** Contract Redline, Regulatory Audit, Tax Autofill Vault, Shipment IMAP IDLE, Clinic Prior-Auth, Scholar Study, Deal Sniper, IT Recovery/.habackup, Gaming/3D 20-60Hz, RFP Swarm/GEPA, Travel/Gov Tracker — `[LOCKED]`
