---
name: owasp-agentic-security-gate
version: 1.0.0
description: Validates agent behaviors against the OWASP Top 10 for Agentic Applications (2026 ASI01-ASI10).
---

# OWASP Agentic Security Gate Skill

Audit every change against `ASI01`-`ASI10`:
- **ASI01 (Goal Hijack):** Strict Pydantic v2 `SpecCard` validation and categorized rubric routing.
- **ASI02 (Credential Flaws):** Windows DPAPI (`app.core.secrets_vault`) + Shannon-entropy (>4.5) redactor; zero plaintext keys.
- **ASI03 (System Invocation):** `run_safe` (`shell=False`, `PYTHONUTF8=1`) only; block `shell=True`, `os.system`, `eval`, `exec`.
- **ASI04 (Excessive Agency):** `files.tar.zst` undo snapshots + 4-Tier Risk Policy HITL gates.
- **ASI05 (Network Egress):** 3-layer fail-closed egress (`ast_gate.py` + `sitecustomize.py` socket guard + `egress_proxy.py`).
- **ASI06 (Memory Poisoning):** Scoped per-agent `data.db` and RRF memory with provenance tags and TTL.
- **ASI07 (Insecure IPC):** Owner-DACL Named Pipes + 2s heartbeat / 6s kill watchdog.
- **ASI08 (Supply Chain):** Hash-pinned `locks/*.lock` via `uv` PEP 723 + pre-cached model weights.
- **ASI09 (Auditability):** Immutable `run_log`, `security_audit_events`, and Ed25519 receipts.
- **ASI10 (Denial of Wallet/DoS):** Windows Job Object caps, DuckDB `<=50%` RAM/disk caps, and 3-level FinOps hard-stop caps.
