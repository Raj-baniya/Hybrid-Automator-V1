# 00_AGENT_START_HERE — Hybrid Automator Master Onboarding and Antigravity Kit (Pure-Prose Implementation Reference)

Document Role: Mandatory First-Read Master Kickoff Manual and Antigravity Onboarding Reference for the Hybrid Automator V1 Architecture.

Local Repository Path: C:\Projects\hybrid_automator

Target Platform: Microsoft Windows 10/11 (x64) | Python 3.11+ | PySide6 (LGPLv3 dynamically linked) | SQLite WAL + FTS5 + sqlite-vec | uv (PEP 723 lockfile isolation) | aiogram v3 | mcp v2 (2026-07-28 Stateless Protocol Specification).

Core Engineering Mandate: 5-Layer Gate verification pipeline coupled with 3-Loop Multi-Run Solo and Cross-Scenario Combo tests, requiring real physical Windows PC Founder [GREEN CHECK] approval prior to recording clean atomic Git commits, pushing branches, or merging into main.

Revision Date: December 17, 2026.

Hybrid Automator V1 is architected from the ground up to unify local Windows automation with high-assurance security guarantees. The architecture natively incorporates the Sub-Second Live Desktop Co-Pilot fast path, featuring a Pre-Warmed Sandboxed Runner Pool with under 15 millisecond dispatch latency, a dual-speed runtime model distinguishing responsive live_copilot interactions from background_autopilot long-running jobs, an S08 frameless click-through PySide6 visual overlay equipped with double-Esc emergency kill switches and sub-50 millisecond physical input override detection, and an S12 full-duplex DXcam screen capture and Pipecat/Silero VAD WebSocket streaming bridge. This real-time automation layer operates alongside the 3-Layer Zero-Setup Auto-Resolving Skill Engine located in app/engine/skills/catalog_index.py, app/engine/skills/skill_resolver.py, and app/engine/skills/skill_security_gate.py, supplemented by bundled MIT, Apache, and BSD skills in resources/bundled_skills/.

# 1. Google Drive to Local Repo Mapping (10-Minute Windows Setup)

The single source of architectural truth for Hybrid Automator V1 consists of 13 master Google Docs situated within the Google Drive folder named HybridAutomatorV1. Any draft or reference files housed within the older Google Drive folder named Hybrid Automator represent legacy preliminary explorations; they serve purely as historical archival records. The active numbered documents 00 through 12 definitively supersede all historical notes, containing frozen contracts, security matrices, and granular code specifications.

Document 00 — Kickoff Manual & Setup Kit: Originating in Google Drive as 00_AGENT_START_HERE_and_Antigravity_Kit, this document maps directly to the local repository root file 00_AGENT_START_HERE.md. Its operational role is to serve as the master kickoff manual, repository scaffolding plan, and execution kit for the Google Antigravity IDE and CLI. Autonomous agents and human developers must extract the root files GEMINI.md, PROGRESS.md, .gitignore, and the five specialized Antigravity skills from its contents. Its extraction directive mandates that it must be read completely as the first step during onboarding before any code, configuration, or environment setup takes place.

Document 01 — Product & Commercial Vision: Originating in Google Drive as 01_Product_and_Commercial_Vision, this document maps to local file docs/01_Product_and_Commercial_Vision.md. It articulates the high-level business model, user personas, offline licensing mechanics, and the commercial boundary dividing the free local community runtime from enterprise commercial tiers. This document must be evaluated during the initial onboarding read sequence so that every developer and agent understands customer trust boundaries, offline execution expectations, and monetization constraints.

Document 02 — Core Architecture, Speed & Security: Originating in Google Drive as 02_Core_Architecture_Speed_and_Security, this document maps to local file docs/02_Core_Architecture_Speed_and_Security.md. It defines the fundamental engineering topology: Windows Named Pipe IPC, Conductor process orchestration, sandboxed Runner process isolation via Windows Job Objects and AppContainers, DPAPI secret encryption, fail-closed network egress proxies, and byte-exact mutation rollbacks. It is mandatory reading during initial onboarding to establish architectural grounding across the system.

Document 03 — Scenario Testing Roadmap: Originating in Google Drive as 03_Green_Check_Scenario_Testing_Roadmap, this document maps to local file docs/03_Green_Check_Scenario_Testing_Roadmap.md. It outlines the overarching milestone progression from Stage 0 (M0.1 through M0.4), Wave 1 client and operational packs (S01 through S10), Stage C commercial licensing, and the advanced capabilities across Wave 2 (S11 through S19) and Wave 3 (S20 through S30). It must be read during onboarding to establish verification gates and quality bar standards.

Document 04 — AI Developer Rules & Canonical Contracts: Originating in Google Drive as 04_AI_Developer_Start_Here_and_Rules, this document maps to local file docs/04_AI_Developer_Start_Here_and_Rules.md. It enshrines the 14 Frozen Canonical Contracts, AST security checks, strict coding conventions, OWASP Top 10 for Agentic Applications (ASI01 through ASI10) mitigations, and the 2-attempt stuck escalation protocol. It must be thoroughly digested before writing any line of production or test code.

Document 05 — Stage 0 & Scenario S01 Build Spec: Originating in Google Drive as 05_Stage0_and_Scenario1_Detailed_Build_Spec, this document maps to local file docs/05_Stage0_and_Scenario1_Detailed_Build_Spec.md. It contains granular file-by-file schemas, signatures, and logic for Stage 0 Core Harness and Scenario S01 Client Gifting Proof. Extraction directive: This specification must remain closed and unread during onboarding; agents must load it strictly on demand when actively implementing Stage 0 or Scenario S01.

Document 06 — Wave 1 (S02–S10) Build Spec: Originating in Google Drive as 06_Wave1_S02_to_S10_Detailed_Build_Spec, this document maps to local file docs/06_Wave1_S02_to_S10_Detailed_Build_Spec.md. It details the domain engines for accounting reconciliation, video pipelines, social growth, competitive intelligence, morning workspace prep, B2B lead hunting, legacy desktop automation, self-healing codebases, and PC threat shields. Extraction directive: Strictly on-demand; unopened until the assigned scenario in Wave 1 is actively unlocked.

Document 07 — Stage C Commercial Licensing Spec: Originating in Google Drive as 07_StageC_Commercial_Licensing_Admin_and_Release_Spec, this document maps to local file docs/07_StageC_Commercial_Licensing_Admin_and_Release_Spec.md. It governs Ed25519 digital signatures, machine-locked licensing, Razorpay payment verification, Velopack packaging, and Windows AppContainer ACL hardening. Extraction directive: Strictly on-demand; loaded solely when entering Stage C development.

Document 08 — Wave 2 & Wave 3 (S11–S30) Build Spec: Originating in Google Drive as 08_Wave2_and_Wave3_S11_to_S30_Detailed_Build_Spec, this document maps to local file docs/08_Wave2_and_Wave3_S11_to_S30_Detailed_Build_Spec.md. It specifies the advanced scenarios spanning heavy analytics, podcast dubbing, ad variants, visual QA, CIMD customer support, legal redlines, medical scheduling, and 3D simulation loops. Extraction directive: Strictly on-demand; untouched until Wave 2 or Wave 3 milestones are unlocked.

Document 09 — Git Workflow, Testing Matrix & Blocker Playbook: Originating in Google Drive as 09_Git_Workflow_Testing_Matrix_and_Blocker_Playbook, this document maps to local file docs/09_Git_Workflow_Testing_Matrix_and_Blocker_Playbook.md. It mandates branch naming standards, atomic commit structure (chore, feat, test, docs), the 3-loop testing matrix, and diagnostic procedures for writing blocker documents. Extraction directive: Mandatory read during onboarding.

Document 10 — Detailed Test Runbook (Stage 0, Wave 1, Stage C): Originating in Google Drive as 10_Detailed_Execution_and_Test_Runbook_Stage0_Wave1_StageC, this document maps to local file docs/10_Detailed_Execution_and_Test_Runbook_Stage0_Wave1_StageC.md. It contains exact execution commands, fixtures, adversarial edge-case suites, and physical founder checklists for early milestones. Extraction directive: Strictly on-demand during active verification runs for Stage 0, Wave 1, and Stage C.

Document 11 — Detailed Test Runbook (Wave 2 & Wave 3): Originating in Google Drive as 11_Detailed_Execution_and_Test_Runbook_Wave2_and_Wave3, this document maps to local file docs/11_Detailed_Execution_and_Test_Runbook_Wave2_and_Wave3.md. It provides fixtures and validation checklists for Scenarios S11 through S30. Extraction directive: Strictly on-demand during late-stage execution.

Document 12 — Hybrid Local & 24x7 Cloud Worker Architecture: Originating in Google Drive as 12_Hybrid_Local_and_24x7_Cloud_Worker_Architecture, this document maps to local file docs/12_Hybrid_Local_and_24x7_Cloud_Worker_Architecture.md. It provides specifications for headless Linux worker containers (ha-worker), lease-locking concurrency over SQLite/Postgres, AWS EC2 and GCP per-minute GPU burst orchestrators, and offline batch queue management. Extraction directive: Strictly on-demand when deploying cloud workers.

# 2. Target Local Directory Structure Walkthrough

The local repository at C:\Projects\hybrid_automator enforces strict structural modularity to prevent architectural decay, dependency crosstalk, and context saturation. At the root of the project reside five foundational governance files: 00_AGENT_START_HERE.md serves as the definitive onboarding guide; GEMINI.md acts as the architectural constitution holding the 14 Frozen Canonical Contracts and security invariants; PROGRESS.md tracks milestone status, git branches, and verification gates; .gitignore blocks secrets, heavy weights, and temporary artifacts; and pyproject.toml manages base project configuration and tool definitions.

Database migrations and schema versioning are isolated within the alembic/ directory. This folder contains env.py for migration runtime configuration, script.py.mako as the code generation template for new schema versions, and the alembic/versions/ subfolder containing sequentially named, immutable database migration scripts targeting the main system SQLite database.

Dependency pinning and virtual environment isolation are managed within the locks/ directory. Rather than maintaining a monolithic environment where conflicting dependencies cause failures, this directory contains isolated, hash-pinned lockfiles generated via uv following PEP 723 specifications. These include core.lock for Conductor primitives, stage0.lock for baseline harness dependencies, and discrete scenario lockfiles such as media.lock, browser.lock, and other isolated pack locks for specific automation packs.

The core application primitives are located inside app/core/. This folder encapsulates low-level Windows systems operations, security boundaries, and persistence. Specifically, subprocess_safe.py guarantees safe command execution with shell=False and UTF-8 encoding; secrets_vault.py delegates sensitive credentials to Windows DPAPI; scope_guard.py verifies network destination hostnames against strict manifest allowlists; undo_snapshot.py (also interfacing with time_machine.py) builds pre-mutation archive snapshots for byte-exact filesystem rollbacks; file_verifier.py evaluates binary signatures using pure-Python detection; math_gate.py enforces Decimal arithmetic for monetary values; data_db.py and db.py manage SQLite WAL connections; ast_gate.py statically parses Python scripts to reject dangerous calls; ipc_pipe.py establishes secure Named Pipe IPC channels; sandbox_runner.py enforces Windows Job Object limits; egress_proxy.py inspects outbound HTTP/S traffic; risk_policy.py classifies automation action risk tiers; input_mutex.py acquires global Win32 mutexes during mouse/keyboard playback; dpi.py manages Per-Monitor V2 DPI scaling; power_session.py detects user lock, sleep, and battery state transitions; catchup_queue.py schedules missed jobs upon wake; intrusion_shield.py provides zero-token threat containment; bug_bundle.py packages sanitized crash diagnostics; and license_guard.py verifies offline Ed25519 license validity.

Higher-level orchestration, compilation, and skill resolution reside in app/engine/. Here, llm_router.py executes BYOK free-first model routing; spec_card.py synthesizes user prompts into structured technical specifications; rubric_router.py selects domain verification checks; compiler.py compiles natural language specifications into standalone, zero-token .haagent packages; uv_installer.py handles fast sandboxed virtual environment provisioning; and telegram_gateway.py bridges remote control messages via aiogram v3. Crucially, the 3-Layer Zero-Setup Auto-Resolving Skill Engine is encapsulated under app/engine/skills/, featuring catalog_index.py for sub-5 millisecond vector and text indexing via SQLite FTS5 and sqlite-vec, skill_resolver.py for dynamic multi-layer matching, and skill_security_gate.py for static AST validation and prompt injection grading.

Modular domain automation agents reside in app/packs/, where each scenario (S01 through S30) maintains an independent subpackage containing its own schema, script logic, and domain tools. User interfaces and visual widgets reside in app/ui/, including main_window.py, settings_dialog.py, approval_modal.py, and the low-latency visual overlay in copilot_overlay.py. Commercial features including Razorpay billing integration, local admin centers, and packaging scripts reside under app/commercial/. Reusable pre-verified skills with permissive licenses reside in resources/bundled_skills/. Developer utilities reside in tools/, while executable entrypoints live in scripts/, notably run_conductor.py, run_ui.py, and validate_rubrics.py. Local technical specifications sit under docs/, active and resolved diagnostic blocker summaries live in blockers/, and comprehensive test suites live in tests/, subdivided into tests/unit/, tests/integration/, tests/combo/, tests/windows_paths/, tests/security/, tests/engine/, and tests/packs/.

Finally, the Antigravity 2.0 multi-agent governance system resides entirely within .agents/. Specialized subagent profiles are defined in .agents/agents/ for core-builder.md, pack-builder.md, test-engineer.md, and security-verifier.md. Modular domain rules triggered dynamically by file path globs are placed in .agents/rules/ as flat single-level markdown files: core-security.md, media-ffmpeg.md, finance-decimal.md, and git-and-tests.md. Custom autonomous execution skills are housed in .agents/skills/ containing gravitas, scenario-green-check-builder, owasp-agentic-security-gate, quality-slo-dora-gate, and git-workflow-guard.

# 3. Mandatory First-Read Sequence

Autonomous agents, Antigravity sessions, and software engineers must absorb the repository documentation in strict sequential order. This progression builds the architectural and security mental model layer by layer, respecting Antigravity 2.0 context limits, specifically the 24,000-byte per-file ceiling and the 20,000-token always_on context budget. Deep domain-specific rules are decoupled into flat, single-level files within .agents/rules/*.md and load dynamically on demand using snake_case trigger: glob YAML frontmatter, preventing context window saturation.

Step 1 — Read 00_AGENT_START_HERE.md: The developer or agent reads this master kickoff document in its entirety. This step establishes the onboarding workflow, the directory topology, the foundational platform specifications, and the strict operational boundary separating active modules from future locked stages.

Step 2 — Index GEMINI.md: The system indexes GEMINI.md as the core architectural constitution. This file enforces the 14 Frozen Canonical Contracts, BYOK free-first routing, permissive licensing boundaries, and Antigravity 2.0 agent dispatch protocols. By keeping GEMINI.md lean and under 10 KB, the project ensures it stays well within the 20,000-token always_on context budget while delegating specialized path rules to modular rule files.

Step 3 — Examine PROGRESS.md: The reader inspects the current status tracker in PROGRESS.md to ground itself in the active project state. This step identifies which milestones have been completed, which scenario branch is currently unlocked for work, and confirms that all verification criteria remain pending until verified on the founder's physical PC.

Step 4 — Read docs/01_Product_and_Commercial_Vision.md: This step internalizes the commercial model, target enterprise personas, the boundaries between the free local runtime and paid commercial modules, and the philosophy of zero recurring token fees for local desktop execution.

Step 5 — Read docs/02_Core_Architecture_Speed_and_Security.md: The reader studies the system-level engineering architecture, including Windows Named Pipe IPC semantics, user-session Conductor supervisor logic, sandboxed low-privilege Runner execution, DPAPI secrets isolation, fail-closed egress enforcement, and the byte-exact time machine undo snapshot mechanism.

Step 6 — Read docs/03_Green_Check_Scenario_Testing_Roadmap.md: This step introduces the testing framework, explaining the progression from Stage 0 core security harness through Wave 1, Stage C commercial licensing, and Waves 2 and 3 advanced packs, detailing the 5-Layer Gate and 3-Loop multi-run stability requirements.

Step 7 — Read docs/04_AI_Developer_Start_Here_and_Rules.md: The reader digests the operational coding rules, AST parsing policies, strict prohibition of shell=True and dynamic exec calls, OWASP Agentic ASI01 through ASI10 mitigations, and the 2-attempt stuck escalation workflow.

Step 8 — Read docs/09_Git_Workflow_Testing_Matrix_and_Blocker_Playbook.md: This step establishes Git discipline, detailing isolated feature branching, human-style atomic commits partitioned into chore, feat, test, and docs units, and the diagnostic template required when logging blocker files.

Step 9 — Index .agents/rules/*.md and .agents/agents/*.md: The agent registers the modular Antigravity 2.0 rule files triggered dynamically by glob patterns (core-security.md, media-ffmpeg.md, finance-decimal.md, and git-and-tests.md) and indexes the four specialized subagent profiles (@core-builder, @pack-builder, @test-engineer, and @security-verifier).

Step 10 — Load .agents/skills/*/SKILL.md: The final onboarding step loads the five custom execution skills governing verification loops, security gates, precision mathematics, and git workflow enforcement.

The Rule of Execution Boundary: This rule is absolute and non-negotiable. Specialized build specifications (docs/05, docs/06, docs/07, and docs/08) and operational test runbooks (docs/10, docs/11, and docs/12) must remain completely unloaded during onboarding. Antigravity instances and developers must open and read docs/05, docs/06, docs/07, docs/08, docs/10, docs/11, or docs/12 strictly on demand when actively prompted to implement and verify that specific Stage, Scenario, or Cloud Worker module. Under no circumstances should an agent read ahead into future locked specifications or generate scaffolding for unassigned scenarios.

# 4. Ready-to-Paste GEMINI.md

The following markdown content constitutes the verbatim body of GEMINI.md to be placed directly into C:\Projects\hybrid_automator\GEMINI.md:

# GEMINI.md — Hybrid Automator Agent Constitution & Canonical Directives

## 1. Core Architectural Thesis

Hybrid Automator compiles natural-language requests into isolated, self-executing, zero-token `.haagent` packages containing `script.py`, `manifest.json`, `checks.py`, and `data.db`. The core framework (~100-150 MB lean distribution) contains zero hardcoded single-purpose bots. It operates via a Windows User-Session Conductor, a low-privilege Sandboxed Runner (Windows 11 MXC or Windows 10 AppContainer + Job Objects), and an optional lightweight PySide6 Client Console over Named Pipes IPC secured with Windows Owner-DACLs.

The architecture features a Sub-Second Live Desktop Co-Pilot fast path (Pre-Warmed Runner Pool <15 ms dispatch, dual-speed live_copilot vs background_autopilot mode, S08 overlay + double-Esc stop, S12 full-duplex streaming bridge) alongside a 3-Layer Zero-Setup Auto-Resolving Skill Engine (`app/engine/skills/*`).

Model invocation implements Bring-Your-Own-Key (BYOK) Free-First Routing: Groq -> NVIDIA NIM -> Gemini Developer API -> OpenRouter Free Tier -> Optional Self-Hosted Kaggle Dual-T4 (Role A: `gemma4:26b-a4b-it-qat`) -> Local Ollama Fallback. Operational phases enforce strict cost locks: Free Mode operates at zero recurring API cost, while Paid Mode requires explicit per-stage cost authorization. Real-time GPU bursts use AWS EC2 / GCP per-minute GPU instances; Kaggle and Colab are strictly user-initiated offline batch GPU workloads. All runtime dependencies are strictly 100% commercially permissive: MIT, Apache-2.0, BSD, LGPLv3 (PySide6 dynamically linked), and standalone FFmpeg CLI. AGPL-3.0 and standard GPL copyleft code are strictly barred from the codebase.

## 2. Antigravity 2.0 Multi-Agent Dispatch Rules

- `/boost`: Dedicated for adversarial security-cage hardening during Stage 0 (M0.3/M0.4) to probe sandbox boundaries, bypass attacks, and permission drops.

- `/swarm`: Disjoint file-ownership lanes across multi-pack scenarios (S01-S30). Subagents operate in parallel on isolated files:

- `@core-builder`: `app/core/**`, `app/engine/**`, `scripts/**`

- `@pack-builder`: `app/packs/<pack_name>/**`

- `@test-engineer`: `tests/**`

- `@security-verifier` (MANDATORY): Static AST scans, egress checks, and audit verifications.

- Shared Files Rule: `pyproject.toml`, `locks/*.lock`, `alembic/versions/*`, `app/config.py`, and `PROGRESS.md` MUST NOT be touched by subagents concurrently; they are edited strictly sequentially by the Coordinator.

## 3. The 14 Frozen Canonical Contracts & Modern Capabilities

1. Subprocess Safety: All process invocations must use `app.core.subprocess_safe.run_safe(cmd: list[str], cwd: Path, timeout: int)` with `shell=False` and `PYTHONUTF8=1`. Usage of `shell=True`, `os.system()`, `eval()`, or `exec()` is strictly rejected at AST parse time.

2. Windows Spaces & Sandbox Containment: Paths with spaces/accents must execute cleanly. Process containment enforced via Windows Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, CPU/RAM caps) + AST Gate + Socket Guard; Win10 AppContainer / Win11 MXC ACLs applied at Stage C.

3. Database Architecture: System runtime state resides in SQLite (`app.db`) via Alembic (`journal_mode=WAL`, `synchronous=NORMAL`, `foreign_keys=ON`, `busy_timeout=5000`). Compiled agents use isolated `data.db` instances (`run_log`, `outcome_metrics`, `agent_kv`, `processed_files`).

4. Zero Plaintext Secrets: Credentials delegated to Windows DPAPI via `app.core.secrets_vault`. Secrets redacted from logs, crash bundles, and UI using Shannon entropy (>4.5) and regex filtering.

5. Fail-Closed Egress & ScopeGuard: Outbound network blocked by default unless declared in `manifest.json`. Enforced by `ast_gate.py`, Runner socket monkey-patch (reject non-127.0.0.1:<proxy_port>), and Conductor `egress_proxy.py` with strict dot-boundary verification (`app.core.scope_guard`).

6. Byte-Exact Undo Engine: Mutation snapshots capture pre-run state in `files.tar.zst` (<=50 MB/file cap). Database rollbacks clean sidecars and restore byte-for-byte verified `db_state.bak`.

7. Pure-Python File Verification: Signatures validated via pure-Python `filetype` + UTF-8 fallback. C-extension wrappers (e.g., `python-magic`) are banned.

8. Pydantic v2 Strict Schemas: Data boundaries enforce Pydantic v2 conventions (`max_length=2`). Deprecated v1 properties rejected. All currency and calculations require `Decimal` via `app.core.math_gate`.

9. FFmpeg Path Escaping & Stream Normalization: Windows paths in filter complexes sanitized via `escape_ffmpeg_path(path)` strictly escaping Windows backslashes and the drive-letter colon on discrete file paths (e.g., regex `^([A-Za-z]):`), never globally across filtergraph expressions. Media transitions using `xfade`/`acrossfade` require explicit stream normalization (matching framerate, dimensions, sample rate, and pixel format) to prevent filtergraph aborts.

10. Win32 Hooks, True UI State & Visual Co-Pilot: Keystroke hooks bind via Win32 `RegisterHotKey`. Low-level hooks (`WH_MOUSE_LL`, `WH_KEYBOARD_LL`) allowed only during interactive recording under `Global\HA_DesktopInputMutex`. UI reflects confirmed state transitions only. Sub-Second Live Desktop Co-Pilot operates with Pre-Warmed Runner Pool <15 ms dispatch, warm-runner state scrubbing or async recycle between distinct tasks/tenants, dual-speed live_copilot vs background_autopilot mode, native windowOpacity overlay annotations, scoped ElementFromPoint CacheRequest <20 ms, batched macro-actions including Paint drawing, double-Esc emergency stop, <50 ms human override, explicit user consent before streaming live desktop frames/audio to external multimodal APIs, and Guide Mode fallback on UIPI/UAC, passwords, OTPs, CAPTCHAs, or UPI payments.

11. Stateless MCP v2 & Zero Embedded Secrets: Target `mcp v2` (2026-07-28 stateless spec). Authentication uses CIMD, OAuth 2.1 with S256 PKCE, and SHA-256 schema hash-pinning. No hardcoded third-party secrets.

12. Pack Isolation, Defensive Core & Hardware Guard: Pack virtual environments pinned in `locks/*.lock` via `uv` (PEP 723). 3-Layer Zero-Setup Auto-Resolving Skill Engine uses bundled MIT/Apache/BSD skills, `skill_catalog.db.zst` with FTS5 + sqlite-vec sub-5 ms lookup, and strict `ast_gate.py` + prompt-injection grading. DuckDB caps memory and temp directory at <=50% free resources. Background removal uses pre-cached rembg ONNX weights; all third-party model weights must pass commercial-license verification before Stage C distribution. DSPy 3.x with `dspy.GEPA`. Smart Battery & Metered-Hotspot Guard halts heavy local training/inference on battery (<25%) or metered cellular networks.

13. Git Hygiene (Atomic Commits): Work in `feat/<stage>-<slug>` branches with 2-4 focused commits (chore, feat, test, docs). Subjects lowercase imperative <65 chars, no AI buzzwords, em-dashes, or trailers.

14. 2-Attempt Stuck Protocol & Line-by-Line RLM Reader: Halt after 2 failed attempts, record `blockers/BLOCKER_<STAGE>_<slug>.md`. Document ingestion uses Line-by-Line RLM Reader (1-based line buffer + spatial bounding-box Reading Ruler) for precise multi-page retrieval.

## 4. Security, Reliability & Quality Frameworks

OWASP Top 10 Agentic (ASI01-ASI10), ISO/IEC 25010:2023, and DORA engineering velocity metrics:

- Conductor Availability: >= 99.9% uptime.

- Runner Initialization: p95 cold launch < 1.5 seconds; Pre-Warmed dispatch < 15 ms.

- Skill Catalog Lookup: p95 latency < 5 ms.

- Egress Dropped: 100% of out-of-scope traffic blocked.

- Plaintext Secret Leakage: 0% across dumps, logs, storage.

- Checkout Expiry Interlock: p99 latency < 5 ms.

- Named Pipe Heartbeat: Timeout disconnect at <= 6.0 seconds.

- Undo Fidelity: 100% byte-exact restoration.

Rationale Behind GEMINI.md Directives: The Core Architectural Thesis mandates compiled zero-token execution packages so that once an agent is generated, it runs locally without incurring recurring token charges or network latency. BYOK Free-First Routing ensures the developer experiences zero financial friction during early testing by cycling through high-speed free API tiers before requesting paid credits. The strict license policy prevents viral copyleft contamination (such as standard GPL or AGPL) from compromising commercial IP. Multi-agent dispatch rules in Antigravity prevent race conditions and merge conflicts across parallel agents by isolating file ownership. The 14 Frozen Canonical Contracts address known real-world Windows automation pitfalls: arbitrary command injection, unquoted path spaces, database lock contention, credential leaks, unbounded network egress, destructive data loss, unsafe native dependencies, floating-point currency drift, FFmpeg filtergraph failures, unhandled Windows UI elevation, brittle MCP connections, untrusted dependency updates, messy Git histories, and infinite error correction loops. Enforcing these constraints guarantees enterprise reliability.

# 5. Ready-to-Paste PROGRESS.md (Pure-Prose Non-Tabular Status Tracker)

The following pure-prose implementation tracker represents the verbatim contents to be written into C:\Projects\hybrid_automator\PROGRESS.md. In strict accordance with formatting rules, it avoids all Markdown tables, pipe characters, and ASCII grids in favor of structured paragraphs:

# Hybrid Automator V1 — Implementation Progress Tracker

## Milestone S00 (Stage 0 Core)

Milestone Identifier: S00.

Wave: Stage 0 Core Foundation.

Name: Stage 0 Core Harness, Security Cage, Compiler, Pre-Warmed Runner Pool, 3-Layer Skill Engine, and Telegram Bot.

Target Git Branch: feat/s00-core-harness.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Implements the baseline Windows Conductor daemon, Job Object sandbox, DPAPI vault, AST gate, ScopeGuard egress proxy, Named Pipe IPC, the Pre-Warmed Sandboxed Runner Pool with under 15 ms dispatch, the 3-Layer Zero-Setup Auto-Resolving Skill Engine in app/engine/skills/, and the aiogram v3 supervisor bot.

## Scenario S01 (Wave 1)

Milestone Identifier: S01.

Wave: Wave 1 Client Proofs.

Name: Client E-Commerce Gifting Proof including Product Studio, Video, Upload, and Order Tracking.

Target Git Branch: feat/s01-client-gifting.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Multi-view product rendering pipeline, isolated environment locking under locks/media.lock and locks/browser.lock, background removal via cached rembg ONNX models, and automated order status reconciliation.

## Scenario S02 (Wave 1)

Milestone Identifier: S02.

Wave: Wave 1 Operational Automations.

Name: Invoice, Receipt and Accounting Reconciler.

Target Git Branch: feat/s02-invoice-accounting.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Line-by-line RLM document reader, OCR extraction with spatial bounding boxes, Decimal precision arithmetic via math_gate, and automated two-way accounting reconciliation.

## Scenario S03 (Wave 1)

Milestone Identifier: S03.

Wave: Wave 1 Operational Automations.

Name: Raw Footage to Published Video Pipeline.

Target Git Branch: feat/s03-video-pipeline.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: FFmpeg stream normalization, filtergraph path escaping, automated caption generation, and multi-format video compilation.

## Scenario S04 (Wave 1)

Milestone Identifier: S04.

Wave: Wave 1 Operational Automations.

Name: Autonomous Instagram Growth Manager and YouTube Operator.

Target Git Branch: feat/s04-ig-yt-growth.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Social channel metric harvesting, schedule dispatch, creative metadata generation, and egress policy confinement.

## Scenario S05 (Wave 1)

Milestone Identifier: S05.

Wave: Wave 1 Operational Automations.

Name: Competitor War Room Intelligence Monitor with Fuzzy HAR and Chaos Testing.

Target Git Branch: feat/s05-competitor-war-room.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Resilient competitive website scraping, fuzzy network HAR diffing, price change alerts, and chaos fault injection tolerance.

## Scenario S06 (Wave 1)

Milestone Identifier: S06.

Wave: Wave 1 Operational Automations.

Name: Overnight Pre-Work Morning Workspace Prepper.

Target Git Branch: feat/s06-overnight-prework.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Nightly calendar ingest, document staging, local IDE preparation, and offline morning briefing synthesis.

## Scenario S07 (Wave 1)

Milestone Identifier: S07.

Wave: Wave 1 Operational Automations.

Name: Signal-Driven B2B Lead Hunter and Outreach Agent.

Target Git Branch: feat/s07-b2b-lead-hunter.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Company public hiring signal analysis, prospect qualification, contact enrichment, and draft generation under strict rate limits.

## Scenario S08 (Wave 1)

Milestone Identifier: S08.

Wave: Wave 1 Operational Automations.

Name: Legacy Software and Web Portal Operator with UIA, Mutex Freeze, and Live Desktop Co-Pilot Overlay.

Target Git Branch: feat/s08-legacy-uia-portal.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Windows UI Automation (UIA) driver, Global\HA_DesktopInputMutex input freezing, the Sub-Second Live Desktop Co-Pilot click-through overlay with double-Esc emergency stop, and batched macro actions.

## Scenario S09 (Wave 1)

Milestone Identifier: S09.

Wave: Wave 1 Operational Automations.

Name: Self-Healing Codebase and Bug-Fixer using Git Worktrees.

Target Git Branch: feat/s09-self-healing-code.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Isolated Git worktree test sandboxing, AST error localization, automated lint/test repair loops, and patch validation.

## Scenario S10 (Wave 1)

Milestone Identifier: S10.

Wave: Wave 1 Operational Automations.

Name: Active PC Threat Containment Agent with Zero-Token Intrusion Shield.

Target Git Branch: feat/s10-pc-threat-shield.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Local behavioral anomaly monitoring, zero-token regex/entropy intrusion detection, process suspension, and automated alert dispatch.

## Milestone STC (Stage C Commercial)

Milestone Identifier: STC.

Wave: Stage C Commercial Milestone.

Name: Offline Ed25519 Licensing, Velopack Packaging, AppContainer ACLs, Razorpay Gateway, Admin Center, and 24/7 Cloud Worker Architecture.

Target Git Branch: feat/stage-c-commercial.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Cryptographic machine-locked licensing, Velopack installer generation, AppContainer ACL sandbox configuration, Razorpay webhook validation, and deployment tooling for headless Linux ha-worker containers with 3-mode cloud wizards.

## Scenario S11 (Wave 2)

Milestone Identifier: S11.

Wave: Wave 2 Advanced Automations.

Name: Automated Data Pipeline and Executive Report Builder with DuckDB and Polars.

Target Git Branch: feat/s11-heavy-analytics.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Out-of-core DuckDB analytics with strict 50% RAM/disk caps, Polars transformation pipelines, and automated PDF executive briefings.

## Scenario S12 (Wave 2)

Milestone Identifier: S12.

Wave: Wave 2 Advanced Automations.

Name: Podcast and Multi-Language Dubbing Studio with Full-Duplex Voice and Vision WebSocket Streaming.

Target Git Branch: feat/s12-podcast-dubbing.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Local TTS synthesis using Kokoro and Piper, audio stream alignment, and the S12 full-duplex DXcam + Pipecat/Silero VAD WebSocket streaming bridge.

## Scenario S13 (Wave 2)

Milestone Identifier: S13.

Wave: Wave 2 Advanced Automations.

Name: Dynamic Ad and Thumbnail Variant Studio.

Target Git Branch: feat/s13-ad-variant-studio.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Programmatic image compositing, visual asset variation generator, font branding enforcement, and batch asset export.

## Scenario S14 (Wave 2)

Milestone Identifier: S14.

Wave: Wave 2 Advanced Automations.

Name: Paid Ads Creative and Testing Lab with 3-Level FinOps Caps.

Target Git Branch: feat/s14-paid-ads-finops.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Multi-platform ad variation testing, Decimal budget tracking, hard spending ceilings, and automated campaign pause controls.

## Scenario S15 (Wave 2)

Milestone Identifier: S15.

Wave: Wave 2 Advanced Automations.

Name: Self-Healing SEO and Counter-Content Engine.

Target Git Branch: feat/s15-seo-counter-content.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Search ranking tracking, gap analysis, competitor content comparison, and autonomous content refresh proposals.

## Scenario S16 (Wave 2)

Milestone Identifier: S16.

Wave: Wave 2 Advanced Automations.

Name: Continuous Visual App and Website QA Tester.

Target Git Branch: feat/s16-visual-qa-tester.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Automated visual regression testing, pixel-diff calculation, layout anomaly flagging, and multi-resolution viewport scans.

## Scenario S17 (Wave 2)

Milestone Identifier: S17.

Wave: Wave 2 Advanced Automations.

Name: E-Commerce Store and Dynamic Pricing with Retail Sub-5ms Expiry Guard.

Target Git Branch: feat/s17-ecom-retail-expiry.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Real-time inventory sync, dynamic pricing calculations via Decimal, and sub-5 ms cart checkout reservation expiry locks.

## Scenario S18 (Wave 2)

Milestone Identifier: S18.

Wave: Wave 2 Advanced Automations.

Name: Customer Support and Refund Triage with CIMD MCP v2 and Scoped Memory.

Target Git Branch: feat/s18-support-mcp-memory.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: MCP v2 stateless protocol server, CIMD client authentication, scoped conversational session memory, and refund authorization bounds.

## Scenario S19 (Wave 2)

Milestone Identifier: S19.

Wave: Wave 2 Advanced Automations.

Name: Autonomous Subscription and Cloud Bill-Slasher with Real-Life Sentinels.

Target Git Branch: feat/s19-bill-slasher-sentinels.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Cloud resource usage auditing, zombie subscription detection, automated downgrade recommendations, and sentinel cost guards.

## Scenario S20 (Wave 3)

Milestone Identifier: S20.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Contract Review and Redline Negotiation Loop.

Target Git Branch: feat/s20-contract-redline.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Legal document parsing, clause risk scoring, redline diff generation, and fallback clause suggestion engine.

## Scenario S21 (Wave 3)

Milestone Identifier: S21.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Continuous Regulatory and Audit Evidence Collector with Pack 8 Security.

Target Git Branch: feat/s21-regulatory-pack8.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Automated compliance evidence gathering, cryptographic log signing, tamper-evident audit bundle generation, and SOC2/ISO cross-referencing.

## Scenario S22 (Wave 3)

Milestone Identifier: S22.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Tax Prep, Deduction and Filing Organizer with 3-Tier Autofill Vault.

Target Git Branch: feat/s22-tax-autofill-vault.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Tax document classification, expense receipt matching, 3-tier DPAPI autofill vault security, and schedule preparation.

## Scenario S23 (Wave 3)

Milestone Identifier: S23.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Shipment Exception and Customs Delay Resolver using IMAP IDLE.

Target Git Branch: feat/s23-shipment-logistics.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Real-time logistics email monitoring via IMAP IDLE, customs documentation verification, carrier pinging, and automated exception routing.

## Scenario S24 (Wave 3)

Milestone Identifier: S24.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Clinic Scheduling, Intake and Prior-Auth Operator.

Target Git Branch: feat/s24-clinic-prior-auth.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Patient intake workflow automation, insurance portal verification, prior-authorization filing, and strict HIPAA field redaction.

## Scenario S25 (Wave 3)

Milestone Identifier: S25.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Academic Literature, Citation and Adaptive Study Pipeline.

Target Git Branch: feat/s25-scholar-study.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: ArXiv and academic paper ingestion, citation graph construction, concept summarization, and vector knowledge extraction.

## Scenario S26 (Wave 3)

Milestone Identifier: S26.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Off-Market Deal Sniper and ROI Underwriter.

Target Git Branch: feat/s26-deal-sniper-roi.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Real estate and business listing aggregation, DCF financial modeling via Decimal, zoning verification, and ROI underwriting briefs.

## Scenario S27 (Wave 3)

Milestone Identifier: S27.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Employee Onboarding and Internal IT Provisioner with Recovery, Doctor, and .habackup.

Target Git Branch: feat/s27-it-doctor-recovery.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Windows user provisioning, software installation scripts, machine health diagnostic doctor, and encrypted .habackup snapshot archives.

## Scenario S28 (Wave 3)

Milestone Identifier: S28.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Adaptive Gameplay and Unreal/3D Pipeline with 20-60 Hz DualLoop.

Target Git Branch: feat/s28-gaming-unreal-loop.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: High-frequency 20-60 Hz input and perception loop, 3D asset processing pipeline, memory-mapped shared buffer IPC, and Unreal Engine automation.

## Scenario S29 (Wave 3)

Milestone Identifier: S29.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Freelance / RFP Sniper and Prototype Builder with CEO+HR Swarm, GEPA, and Kaggle.

Target Git Branch: feat/s29-rfp-swarm-gepa.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: RFP opportunity scanning, multi-agent proposal synthesis, DSPy 3.x GEPA prompt optimization, and Kaggle offline batch model training.

## Scenario S30 (Wave 3)

Milestone Identifier: S30.

Wave: Wave 3 Enterprise & Complex Automations.

Name: Live Travel Disruption and Government Renewal Tracker.

Target Git Branch: feat/s30-travel-gov-tracker.

Solo 3x Execution Status: [ ] Pending.

Combo 3x Multi-Run Status: [ ] Pending.

Founder Live-PC Green Check: [ ] Pending.

Commit Hash: Pending verification.

Scope Summary: Flight status monitoring, itinerary re-booking alerts, government document expiration tracking, and multi-channel notification dispatch.

# 6. Ready-to-Paste .gitignore (Complete Verbatim File & Rationale)

The following block contains the exact, complete .gitignore file required at the repository root C:\Projects\hybrid_automator\.gitignore:

# Virtual environments and package managers

.venv/

venv/

ENV/

env/

__pypackages__/

.uv/

# Python bytecode and runtimes

__pycache__/

*.py[cod]

*$py.class

*.so

.Python

# Caches and profiling

.cache/

.pytest_cache/

.mypy_cache/

.ruff_cache/

.coverage

htmlcov/

*.cover

# Secrets, certificates, and runtime credentials

*.env

*.env.*

!.env.example

*.key

*.pem

*.pfx

*.cert

*.crt

license.lic

kaggle.json

client_secret*.json

credentials*.json

token*.json

service_account*.json

# Databases and snapshot storage

*.sqlite

*.sqlite-wal

*.sqlite-shm

*.db

*.db-wal

*.db-shm

*.bak

*.habackup

*.tar.zst

*.har

# Application state, caches, and user profile data

user_data_dir/

analytics_spill/

logs/

*.log

bug_bundles/

blockers/resolved/

# Large binaries, weights, and ML models

*.onnx

*.gguf

*.bin

*.pt

*.pth

*.safetensors

*.pkl

*.h5

# OS, IDE and Windows artifacts

.DS_Store

Thumbs.db

ehthumbs.db

desktop.ini

$RECYCLE.BIN/

.idea/

.vscode/

*.swp

*.swo

# Build, distribution and compilation artifacts

dist/

build/

*.egg-info/

*.egg

*.exe

*.dll

*.msi

*.nupkg

.worktrees/

# Explicitly tracked project assets

!pyproject.toml

!locks/*.lock

!PROGRESS.md

!GEMINI.md

!00_AGENT_START_HERE.md

!.agents/skills/*/SKILL.md

!skills-lock.json

Line-by-Line Rationale for .gitignore Rules: Excluding virtual environments (.venv, venv, .uv) ensures that platform-dependent compiled binaries are never pushed to Git. Blocking bytecode and cache files prevents compiler clutter and cross-test state leakage. Banning all private keys, environment files (.env), license files (license.lic), API tokens, and cloud credential files guarantees that sensitive secrets are never committed to version control, upholding OWASP ASI02 and Contract 4. Excluding live databases, WAL journal files, and snapshot archives (*.sqlite, *.db, *.tar.zst, *.habackup) prevents repository bloat and race conditions. Excluding runtime logs, user data directories, and bug bundles keeps user runtime artifacts out of Git. Large machine learning weights (*.onnx, *.safetensors, *.gguf) are barred from Git history; they must be fetched via build scripts or local cache. Finally, the explicit exclamation mark overrides (!pyproject.toml, !locks/*.lock, !PROGRESS.md, !GEMINI.md, !00_AGENT_START_HERE.md, and !.agents/skills/*/SKILL.md) ensure that essential build governance files, scenario lockfiles, and Antigravity execution skills are reliably versioned.

# 7. Required Antigravity Skills (.agents/skills/)

To initialize the base Gravitas skill within the Antigravity environment, execute the following PowerShell command in Windows Terminal from the repository root:

npx skills add udaysharmadev/Gravitas --skill gravitas --agent antigravity --yes

The remaining four custom engineering skills must be established by populating their exact YAML frontmatter and markdown instructions within their dedicated directories under .agents/skills/:

## Skill 2: .agents/skills/scenario-green-check-builder/SKILL.md

---

name: scenario-green-check-builder

version: 1.0.0

description: Enforces incremental single-module implementation, testing loops, founder checks, and blocker escalation.

---

# Scenario Green Check Builder Skill

## Context & Invariants

- Operates under `C:\Projects\hybrid_automator`.

- Strictly enforces single-scenario focus. The agent must never touch or build artifacts for locked future scenarios.

- Granular iterations: Write or modify between 1 and 4 files per prompt.

## Execution Rules

1. Verification Pre-Check:

- Ensure the current target branch matches `feat/<stage>-<slug>`.

- Read the corresponding scenario criteria in `docs/03_Green_Check_Scenario_Testing_Roadmap.md`.

2. The 5-Layer Gate Pipeline:

- Layer 1: Static analysis via `ruff check` and `ruff format --check`.

- Layer 2: Schema validation via Pydantic v2 parsing models.

- Layer 3: AST and security rules scan (validates `app.core.subprocess_safe`, absence of `shell=True`, DPAPI vault usage).

- Layer 4: Unit test suite execution under `tests/unit/`.

- Layer 5: Integration test execution under `tests/integration/`.

3. The 3-Loop Stability Verification:

- Run the scenario workflow 3 consecutive times in isolation (Solo Loop). Confirm identical state transitions and zero resource leaks.

- Run the scenario interleaved with preceding active scenarios (Combo Loop 3x) to guarantee database, lock, and file isolation.

4. Live Founder Check:

- Pause execution and output the explicit string: `[AWAITING FOUNDER GREEN CHECK]`.

- Never proceed to commit, push, or mark `PROGRESS.md` until explicit human approval is received in chat.

5. Blocker Protocol:

- If an error, test failure, or environment conflict persists across 2 consecutive correction attempts, halt immediately.

- Write a diagnostic summary to `blockers/BLOCKER_<STAGE>_<slug>.md` detailing error logs, attempted remedies, and technical dependencies.

- Do not weaken test tolerances or bypass security policies.

Skill 2 Rationale & Timing: The scenario-green-check-builder skill activates whenever an agent begins implementing or modifying a specific scenario module. It prevents scope creep by strictly enforcing single-scenario focus, running the 5-Layer Gate, executing the 3-Loop multi-run stability cycle, and halting for the physical founder check before any git push.

## Skill 3: .agents/skills/owasp-agentic-security-gate/SKILL.md

---

name: owasp-agentic-security-gate

version: 1.0.0

description: Validates agent behaviors against the OWASP Top 10 for Agentic Applications (2026 ASI01-ASI10).

---

# OWASP Agentic Security Gate Skill

## Security Invariants

Inspect all proposed Python source files and execution plans against the ASI01-ASI10 threat matrix:

1. ASI01: Agent Goal Hijack & Prompt Injection:

- Untrusted text must never be concatenated into execution strings or raw tool instructions.

- All tool plans must be validated against static Pydantic models.

2. ASI02: Broken Identity & Credential Flaws:

- Reject plain text secrets in variables, config files, SQLite columns, and log messages.

- Require Windows DPAPI calls (`app.core.secrets_vault`) for authentication secrets.

3. ASI03: Uncontrolled System Invocation:

- Verify every invocation runs through `app.core.subprocess_safe.run_safe`.

- Flag and block `shell=True`, `os.system`, `subprocess.Popen(..., shell=True)`, `eval`, and `exec`.

4. ASI04: Excessive Agency & Unscoped Authority:

- Check mutations against the Undo Engine. Files modified must have pre-run tar snapshots (`app.core.time_machine`).

- Validate destructive actions against explicit interactive user confirmations.

5. ASI05: Network Egress Violations:

- All network calls must pass through `app.core.scope_guard.ScopeGuard`.

- Block requests when domain lists are empty, omitted, or fail strict dot-boundary validation.

6. ASI06: Memory & State Poisoning:

- Local vector and text knowledge storage must enforce provenance tracking and TTL expiration.

- Data written to `data.db` must sanitize input fields to prevent injection.

7. ASI07: Insecure Inter-Process Communication:

- Windows Named Pipes must verify Local System/Owner DACL tokens.

- Connections failing heartbeat responses within 6.0s must be dropped immediately.

8. ASI08: Supply Chain & Dependency Tampering:

- External libraries must be hash-pinned within `locks/*.lock` via uv PEP 723 specifications.

- Dynamic unpinned pip installations during runtime are prohibited.

9. ASI09: Insufficient Forensic Auditability:

- Every agent execution, network attempt, and filesystem mutation must generate structured audit logs inside SQLite `run_log`.

10. ASI10: Resource Exhaustion & Denial of Wallet:

- DuckDB analytical queries must hardcode `memory_limit` <= 50% free RAM and `max_temp_directory_size` <= 50% free disk.

- LLM invocation routines must observe token caps and cost gates.

Skill 3 Rationale & Timing: The owasp-agentic-security-gate skill executes during every code review and static analysis pass. It checks the entire codebase against the OWASP Top 10 for Agentic Applications (ASI01 through ASI10), immediately intercepting insecure subprocess invocations, plain text credential storage, and unverified network egress.

## Skill 4: .agents/skills/quality-slo-dora-gate/SKILL.md

---

name: quality-slo-dora-gate

version: 1.0.0

description: Enforces ISO/IEC 25010:2023 product standards, precision mathematics, and SRE SLO thresholds.

---

# Quality, SLO & DORA Gate Skill

## Quality Disciplines

1. ISO/IEC 25010:2023 Compliance:

- Functional Suitability: Complete implementation matching scenario specs without placeholder stubs.

- Performance Efficiency: Runner cold boot latency must stay under 1.5 seconds (p95).

- Reliability: Conductor daemon availability >= 99.9%; automated crash recovery via SQLite WAL rollbacks.

- Security: Zero secrets leakage, DPAPI encryption at rest, and fail-closed network policies.

- Maintainability: Strict modularization (1-4 files per turn, typed signatures, standard docstrings).

2. Data Quality & Precision Math:

- All currency values, unit measurements, and billing computations must use Python's `Decimal` via `app.core.math_gate`. Floating point arithmetic (`float`) for monetary transactions is banned.

- Data ingest pipelines must validate 6 Quality Pillars: Accuracy, Completeness, Consistency, Timeliness, Validity, and Uniqueness.

3. SRE Service Level Objectives (SLOs):

- Conductor IPC ping acknowledgment latency < 50 ms.

- Checkout and order expiration checks evaluated at p99 < 5 ms.

- Named Pipe heartbeat disconnect tolerance <= 6.0 seconds.

- Time-Machine Undo fidelity: 100% byte-exact restoration across target workspaces.

4. DORA Metrics Hygiene:

- Target small batch deployments (1-4 files per review unit).

- Change failure rate target: 0% in production (enforced via pre-commit 3x multi-run loops).

- Mean Time to Restore (MTTR): Sub-minute rollbacks enabled by `app.core.time_machine.restore()`.

Skill 4 Rationale & Timing: The quality-slo-dora-gate skill activates during test execution and performance evaluation. It enforces ISO/IEC 25010:2023 product standards, mandates Python Decimal precision for all calculations via math_gate, checks sub-5 ms latency SLOs, and maintains high DORA velocity.

## Skill 5: .agents/skills/git-workflow-guard/SKILL.md

---

name: git-workflow-guard

version: 1.0.0

description: Enforces human-style atomic Git commits, branch isolation, hygiene checks, and milestone tagging.

---

# Git Workflow Guard Skill

## Commit and Branching Rules

1. Branch Strategy:

- Never commit directly to `main`.

- Feature branches must use the format: `feat/<stage>-<slug>` (e.g., `feat/s00-core-conductor`, `feat/s01-client-gifting`).

2. Pre-Commit Hygiene Scan:

- Scan branch changes for accidental secrets, DPAPI decryption routines committed as plain text, or binary assets (`.exe`, `.db`, `.tar.zst`).

- Run formatting and linting: `ruff check .` and `ruff format --check .`.

3. Human-Style Atomic Commits:

- Split changes logically into 2 to 4 commits per module:

- `chore: ...` (environment, dependencies, boilerplate)

- `feat: ...` (actual implementation logic)

- `test: ...` (unit, integration, and combo test suites)

- `docs: ...` (spec updates, progress tracking)

- Commit Message Standards:

- Lowercase imperative subject line under 65 characters (e.g., `feat: implement named pipe ipc conductor`).

- Never include raw file paths inside commit subjects.

- Prohibited AI buzzwords: "comprehensive", "robust", "seamless", "enhance", "leverage", "streamline", "holistic".

- Do not use em-dashes (`—`).

- Do not append AI co-author trailers (e.g., `Co-authored-by: Claude`, `Co-authored-by: Gemini`).

4. Merge and Release Milestones:

- Merging into `main` requires passing all 5-Layer Gates, achieving 3x Solo and Combo test runs, and explicit founder approval.

- Use rebase followed by `--no-ff` merge.

- Tag releases upon scenario completion:

- Stage 0 Core: `v0.1.0-stage0`

- Scenario 1 Client Proof: `v0.2.0-s01-client`

- Wave 1 Complete: `v1.0.0-wave1-commercial`

- Wave 2 Complete: `v1.5.0-wave2`

- Wave 3 Complete: `v2.0.0-wave3`

Skill 5 Rationale & Timing: The git-workflow-guard skill triggers prior to committing, pushing, or merging changes. It validates branch naming, scans staged diffs for accidental credentials or binary bloat, enforces human-style atomic commit messages under 65 characters without AI buzzwords or em-dashes, and prevents direct commits to main.

# 8. Pre-Coding PowerShell Quickstart Walkthrough

## Step-by-Step PowerShell Setup (Execute in Windows Terminal)

# Step 1: Create repository directory and initialize Git

mkdir C:\Projects\hybrid_automator

cd C:\Projects\hybrid_automator

git init -b main

# Step 2: Establish base directory scaffolding

mkdir docs, locks, app, tools, scripts, blockers, tests

mkdir .agents\skills, .agents\rules, .agents\agents

mkdir app\core, app\engine, app\packs, app\ui, app\commercial

mkdir tests\unit, tests\integration, tests\combo, tests\windows_paths

# Step 3: Populate canonical files

# Export or paste 00_AGENT_START_HERE.md, GEMINI.md, PROGRESS.md, and .gitignore

# Copy Google Docs 01 through 12 to docs/*.md

# Step 4: Initialize Antigravity 2.0 native modular rules (.agents/rules/*.md)

# Create flat 1-level files with snake_case trigger: glob YAML frontmatter:

# .agents/rules/core-security.md (trigger: "app/core/**")

# .agents/rules/media-ffmpeg.md (trigger: "app/packs/video*/**")

# .agents/rules/finance-decimal.md (trigger: "app/**/pricing*/**")

# .agents/rules/git-and-tests.md (trigger: "tests/**")

New-Item -ItemType File -Path .agents\rules\core-security.md, .agents\rules\media-ffmpeg.md, .agents\rules\finance-decimal.md, .agents\rules\git-and-tests.md -Force

# Step 5: Initialize the 4 custom subagents (.agents/agents/*.md with subagent: true)

New-Item -ItemType File -Path .agents\agents\core-builder.md, .agents\agents\pack-builder.md, .agents\agents\test-engineer.md, .agents\agents\security-verifier.md -Force

# Step 6: Install base Antigravity Gravitas skill

npx skills add udaysharmadev/Gravitas --skill gravitas --agent antigravity --yes

# Step 7: Initialize the 4 custom skills

mkdir .agents\skills\scenario-green-check-builder

mkdir .agents\skills\owasp-agentic-security-gate

mkdir .agents\skills\quality-slo-dora-gate

mkdir .agents\skills\git-workflow-guard

# Populate each SKILL.md with the corresponding blocks from Section 7

# Step 8: Initialize virtual environment via uv

uv venv .venv --python 3.11

.venv\Scripts\activate

# Step 9: Initial baseline commit

git add .

git commit -m "chore: initialize hybrid automator project scaffolding"

In Windows Terminal (PowerShell), execute the nine sequential setup steps shown above to establish the clean local repository environment. Step 1 creates the base directory at C:\Projects\hybrid_automator and initializes the main Git branch. Step 2 scaffolds the entire modular directory structure, guaranteeing isolated boundaries for core, engine, packs, ui, commercial, tools, scripts, blockers, tests, and the .agents hierarchy. Step 3 populates the governance markdown files at root. Step 4 creates flat single-level rule files within .agents/rules/ with snake_case trigger globs to govern path-specific security, media, decimal math, and git policies without context saturation. Step 5 initializes the four specialized subagents. Step 6 installs the base Antigravity Gravitas skill. Step 7 establishes the four custom engineering skills. Step 8 initializes Python 3.11 under uv in .venv and activates the environment. Step 9 performs the clean initial baseline commit.

IDE Setting Notice: In Antigravity IDE, ensure Sandbox Mode is ON and Auto-Proceed / Turbo Mode is OFF. Keep git push, merge, and tagging operations strictly gated behind human approval.

# 9. Copy-Paste Antigravity Prompts

### Prompt A: One-Time Deep Onboarding (No Code Execution)

You are the Lead Principal Systems Architect and Antigravity Implementation Engine for Hybrid Automator V1 (local repository: C:\Projects\hybrid_automator).

Perform a thorough read and indexing of our repository configuration and documentation in the mandatory order:

1. 00_AGENT_START_HERE.md

2. GEMINI.md

3. PROGRESS.md

4. docs/01_Product_and_Commercial_Vision.md

5. docs/02_Core_Architecture_Speed_and_Security.md

6. docs/03_Green_Check_Scenario_Testing_Roadmap.md

7. docs/04_AI_Developer_Start_Here_and_Rules.md

8. All skills in .agents/skills/*/SKILL.md

DO NOT WRITE CODE. DO NOT CREATE FILES.

Verify the 14 Frozen Canonical Contracts, confirm the OWASP ASI01-ASI10 security requirements, and affirm that you understand the 5-Layer Gate and 3-Loop testing pipeline. Summarize your readiness, print the current scenario status from PROGRESS.md, and await instructions to begin Stage 0.

### Prompt B: Build Stage 0 (One Module Per Turn)

We are executing Stage 0 Core (S00) on branch feat/s00-core-harness.

Review docs/05_Stage0_and_Scenario1_Detailed_Build_Spec.md and docs/10_Detailed_Execution_and_Test_Runbook_Stage0_Wave1_StageC.md strictly for Stage 0 requirements, including the Pre-Warmed Runner Pool (<15 ms dispatch) and 3-Layer Zero-Setup Auto-Resolving Skill Engine primitives in app/engine/skills/.

Implement the first core module: app/core/subprocess_safe.py and its corresponding test suite tests/windows_paths/test_subprocess_safe.py.

Requirements:

1. run_safe() implementation enforcing shell=False, list-only commands, timeout enforcement, and PYTHONUTF8=1.

2. FFmpeg path escaping utility escape_ffmpeg_path().

3. Comprehensive unit tests covering normal execution, timeout handling, and space/unicode paths (e.g., C:\Users\Rahul Sharma - Test\).

4. Strictly 1-4 files. Verify using ruff check and pytest.

5. Execute the active stage's exact 6-step execution, fixture, adversarial, combo, and Founder Green-Check checklist from docs/10 before outputting "[AWAITING FOUNDER GREEN CHECK]".

Do not proceed to other modules until this module passes all checks.

### Prompt C: Execute Scenario S01 (First Real-World Client Proof)

Stage 0 is complete and verified. We are now advancing to Scenario S01: Client E-Commerce Gifting Proof on branch feat/s01-client-gifting.

Reference docs/05_Stage0_and_Scenario1_Detailed_Build_Spec.md and docs/10_Detailed_Execution_and_Test_Runbook_Stage0_Wave1_StageC.md for Scenario 1 specifications.

Build Module 1: The Multi-View Product Image Pipeline.

Constraints:

1. Strict Pydantic v2 schemas for studio configuration.

2. Isolated uv lock execution under locks/media.lock and locks/browser.lock without modifying core dependencies.

3. Fail-closed egress verification for any external assets.

4. Run 5-Layer Gate validation and 3-Loop multi-run checks.

5. Execute the active stage's exact 6-step execution, fixture, adversarial, combo, and Founder Green-Check checklist from docs/10.

6. Once tests pass and checklists are verified, output "[AWAITING FOUNDER GREEN CHECK]" and pause for review on the physical Windows PC.

### Prompt D: Continue Next Unlocked Scenario (S02 through S30 / Stage C)

The prior scenario has received the Founder [GREEN CHECK], clean atomic commits have been recorded, and the branch has been merged into main.

Check PROGRESS.md to identify the next unlocked scenario.

Create and checkout the designated target branch feat/<stage>-<slug>.

Review the scenario requirements in docs/03_Green_Check_Scenario_Testing_Roadmap.md alongside the build specs and the corresponding runbook in docs/10_Detailed_Execution_and_Test_Runbook_Stage0_Wave1_StageC.md (Stage 0, S01-S10, Stage C) or docs/11_Detailed_Execution_and_Test_Runbook_Wave2_and_Wave3.md (S11-S30).

Implement the first module (1-4 files maximum) adhering strictly to the 14 Frozen Canonical Contracts, OWASP ASI01-ASI10, and Decimal math constraints.

Execute the active stage's exact 6-step execution, fixture, adversarial, combo, and Founder Green-Check checklist from docs/10 or docs/11, run the 5-Layer Gate, and pause for approval with "[AWAITING FOUNDER GREEN CHECK]".

### Prompt E: /boost Kickoff — Stage 0 Security Cage Hardening

/boost

Target: Stage 0 Security Cage Hardening (M0.3 & M0.4) on branch feat/s00-core-harness.

Directives:

1. Conduct rigorous adversarial fuzzing and escape simulations against Windows Job Object limits (memory caps, kill-on-close, Pre-Warmed Runner Pool dispatch boundaries).

2. Probe the AST Gate, 3-Layer Skill Engine resolver security gate, and sitecustomize.py socket patch with obfuscated/dynamic network calls and verify 100% fail-closed egress drop.

3. Validate DPAPI Shannon entropy redaction under aggressive random key injection.

4. Stress-test byte-exact time machine rollbacks after injected disk corruption.

Adhere strictly to .agents/rules/core-security.md and output "[AWAITING FOUNDER GREEN CHECK]" once all adversarial tests pass cleanly.

### Prompt F: /swarm Kickoff — Scenario S01 4-Lane Parallel Pack Build

/swarm

Target: Scenario S01 (Client E-Commerce Gifting Proof) on branch feat/s01-client-gifting.

Execute parallel implementation using disjoint file-ownership lanes:

- Lane 1 (@core-builder): Implement runner IPC invocation and image worker integration in app/core/ and app/engine/.

- Lane 2 (@pack-builder): Implement studio models and pipelines in app/packs/triggers/, app/packs/media_image/, app/packs/media_video/, and app/packs/web_commerce/.

- Lane 3 (@test-engineer): Implement unit, combo, and space-path tests in tests/unit/ and tests/windows_paths/.

- Lane 4 (@security-verifier): Execute AST scans, verify scope guard network policy, and validate 0-plaintext secrets.

Shared Files Constraint: pyproject.toml, locks/media.lock, locks/browser.lock, alembic migrations, and PROGRESS.md are strictly updated sequentially by Coordinator.

Enforce 5-Layer Gate and 3-Loop checks before pausing with "[AWAITING FOUNDER GREEN CHECK]".

CEO Vertical-Slice & Commercial Prioritization Note: Rather than waiting through all 30 scenarios before validating market demand, the founder can treat Stage 0 (v0.1.0-stage0), Scenario S01, a pulled-forward Live Desktop Co-Pilot MVP slice (S08 Guide/Act Mode demo), and S02/S03 as the initial Design-Partner Paid Pilot wedge. This focused commercial package enables onboarding 5 to 10 paying Windows businesses early, validating core revenue mechanics while directly benchmarking onboarding time, 0-token repeat-run rate, and ongoing support cost per customer.

Prompt Usage Protocols: Prompt A is executed once at the start of a clean session to perform deep read-only onboarding and verify that the AI assistant understands all constraints without touching code. Prompt B is executed iteratively to build Stage 0 Core module-by-module. Prompt C is pasted when Stage 0 is verified to launch Scenario S01. Prompt D advances execution across unlocked scenarios (S02 through S30 and Stage C). Prompt E initiates the /boost adversarial security cage hardening workflow for Stage 0. Prompt F initiates the /swarm 4-lane parallel pack build across core, pack, test, and security lanes with sequential Coordinator synchronization.
