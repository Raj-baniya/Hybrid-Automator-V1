# GEMINI.md — Hybrid Automator Agent Constitution & Canonical Directives

## 1. Core Architectural Thesis
Hybrid Automator is a general-purpose Prompt-to-Python Compiler. It compiles natural-language automation requests into isolated, self-executing, zero-token `.haagent` packages containing `script.py`, `manifest.json`, `checks.py`, and `data.db`. The core framework (~100-150 MB lean distribution) contains zero hardcoded single-purpose bots.

### Split-Engine & Dual-Speed Execution Model
- **Windows Desktop App (`app/ui/` + Local Conductor):** Interactive studio for creating, training, and running local or Windows-only workflows at $0 server cost over an Owner-DACL Named Pipe (`\\.\pipe\HA_Conductor_<SID>`).
- **Sub-Second Live Desktop Co-Pilot Fast Path:** Pre-Warmed Sandboxed Runner Pool (<15 ms dispatch) supporting dual-speed `execution_mode` (`live_copilot` vs `background_autopilot`), S08 frameless click-through PySide6 overlay with double-Esc / <50 ms physical input override, and 3-Layer Zero-Setup Auto-Resolving Skill Engine (`app/engine/skills/`).
- **24/7 Headless Cloud Worker (`ha-worker` Linux Container — Stage C):** Runs the exact same `.haagent` engine 24/7 on AWS EC2, GCP, BYO-VPS, or Managed Add-On while the PC is off. Every `.haagent` `manifest.json` declares `"execution_target": "any" | "windows_only"`.
- **BYOK Free-First & Commercial-Safe Stack:** Groq -> NVIDIA NIM -> Gemini Developer API -> OpenRouter Free Tier -> Local Ollama Fallback (Perfection/Frontier-First default; Balanced and Local-Only selectable). Dependencies must be MIT, Apache-2.0, BSD, LGPLv3 (PySide6 dynamically linked), or standalone FFmpeg CLI. Zero AGPL-3.0 or GPL copyleft code.

## 2. Antigravity 2.0 Multi-Agent Dispatch Rules
- **`/boost`:** Dedicated for adversarial security-cage hardening during Stage 0 (`M0.3`/`M0.4`).
- **`/swarm`:** Disjoint file-ownership lanes across multi-pack scenarios (`S01`-`S30`):
  - `@core-builder`: `app/core/**`, `app/engine/**`, `scripts/**`
  - `@pack-builder`: `app/packs/<pack_name>/**`
  - `@test-engineer`: `tests/**`
  - `@security-verifier` (MANDATORY): Static AST scans, egress checks, and audit verifications.
- **Shared Files Rule:** `pyproject.toml`, `locks/*.lock`, `alembic/versions/*`, `app/config.py`, and `PROGRESS.md` MUST NOT be touched by subagents concurrently; they are edited strictly sequentially by the Coordinator.

## 3. The 14 Frozen Canonical Contracts
1. **Subprocess Safety:** Always use `from app.core.subprocess_safe import run_safe, escape_ffmpeg_path` wrapping `subprocess.run([...], shell=False)` with `PYTHONUTF8=1` and `PYTHONIOENCODING=utf-8`. Never use `shell=True`, `os.system()`, `eval()`, or `exec()`.
2. **Windows Spaces & Unicode Paths:** Every path handler, CLI call, and storage engine must pass cleanly under Windows paths containing spaces and non-ASCII Unicode characters (e.g., `C:\Temp\HA_Test_Rahul Sharma - हिंदी\`).
3. **Database Architecture:** System runtime state resides in `app.db` via Alembic (`journal_mode=WAL`, `synchronous=NORMAL`, `foreign_keys=ON`, `busy_timeout=5000`). Compiled agents execute against isolated `data.db` instances (`run_log`, `outcome_metrics`, `agent_kv`, `processed_files`).
4. **Zero Plaintext Secrets:** All API keys, OAuth tokens, and Telegram tokens live strictly in Windows DPAPI / Credential Manager via `app.core.secrets_vault`. Outbound logs, diagnostics, and telemetry pass Shannon-entropy (>4.5) + regex redaction via `app.core.redactor`.
5. **3-Layer Fail-Closed Egress & ScopeGuard:** (a) static `ast_gate.py` blocking raw `socket`/`ctypes`/`subprocess`/`eval`/`exec`, (b) Runner `sitecustomize.py` rejecting non-`127.0.0.1:<proxy_port>` sockets (except explicitly allowlisted localhost bridges like `localhost:9000`), and (c) Conductor Fail-Closed `127.0.0.1` Egress Proxy validating `manifest.json` `allowed_domains` and injecting DPAPI auth headers on the wire.
6. **Byte-Exact NTFS Undo:** Local step snapshots pack file states into `files.tar.zst` (50 MB per-file cap with `zipfile` fallback) and explicitly delete stale `-wal` and `-shm` sidecars before restoring `db_state.bak`.
7. **Pure-Python File Verification:** Always use pure-Python `filetype` with UTF-8 text sniffing fallback. Never add `python-magic` or external libmagic DLLs.
8. **Pydantic v2 & Decimal Math Gate:** Strict Pydantic v2 schemas (`max_length=2` on `SpecCard.clarifying_questions`; never v1 `max_items`). All financial, invoice, and metric calculations strictly use `Decimal` via `app.core.math_gate`.
9. **FFmpeg Path-Only Escaping & Stream Normalization:** Escape Windows backslashes and drive colons strictly on file paths via `escape_ffmpeg_path(path)`. Media transitions using `xfade`/`acrossfade` require explicit stream normalization (`scale`, `pad`, `setsar=1`, `fps=30`, `yuv420p`, `settb=AVTB`).
10. **OS Containment, Win32 Hooks & Visual Co-Pilot:** Stage 0 and Wave 1 (`S01`-`S10`) enforce OS containment via Windows Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, CPU/RAM/process caps) + `ast_gate.py` + `sitecustomize.py` Socket Guard; Win10 AppContainer / Win11 MXC ACL provisioning activates at Stage C via Velopack. Global hotkeys use Win32 `RegisterHotKey`. Low-level `WH_MOUSE_LL`/`WH_KEYBOARD_LL` hooks attach strictly while holding `Global\HA_DesktopInputMutex` and call `UnhookWindowsHookEx` immediately on release. PySide6 UI reflects confirmed runtime states only.
11. **Stateless MCP v2 & Zero Embedded Secrets:** Use `from mcp.server import MCPServer` and `from mcp import Client` (never legacy `FastMCP`). CIMD discovery uses OAuth 2.1 + S256 PKCE with SHA-256 tool schema pinning. Client binaries never embed confidential vendor `client_secrets`.
12. **Isolated uv Packs, Pre-Cached Weights, DuckDB Caps & Battery Guard:** Optional packs resolve independently from hash-pinned `locks/*.lock` files without mutating `locks/core.lock`. Model weights pre-download during `uv` pack install. DuckDB enforces `memory_limit <= 50%` free RAM and `max_temp_directory_size <= 50%` free disk. Smart Battery (<25%) & Metered-Hotspot Guard defers heavy local renders/downloads to `catchup_queue`.
13. **Human-Style Atomic Git Governance:** Work on `feat/<stage>-<slug>`, split into 2-4 focused commits (`chore`, `feat`, `test`, `docs`) with lowercase imperative subjects under 65 chars, no paths in subjects, no AI buzzwords, no em-dashes, and zero AI attribution trailers. Never force-push to `main`.
14. **2-Attempt Stuck Protocol & Line-by-Line RLM Reader:** Stop after 2 failed fix attempts, write redacted diagnostics to `blockers/BLOCKER_<STAGE>_<slug>.md`, and await Founder guidance. Dense document/screen inspection uses the Line-by-Line RLM Reader (`1`-based line buffer + Reading Ruler).
