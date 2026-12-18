# 04 — Hybrid Automator: AI Developer Start-Here, 14 Frozen Canonical Contracts and Governance Rules (Pure-Prose Implementation Reference)

Revision Date: December 17, 2026 | Technical Charter, Invariant Contracts & Governance Specification

This technical charter establishes the foundational operational protocols, all 14 Non-Negotiable Frozen Canonical Contracts, the anti-bloat engineering discipline, the comprehensive 5-layer verification framework with multi-run stability loops, and human-style Git governance governing all software engineering sessions across the Hybrid Automator platform lifecycle. Designed for direct Markdown conversion and ingestion by Google Antigravity IDE, this specification enforces absolute determinism, zero-leakage security, and seamless developer onboarding across all active stages without relying on Markdown tables, pipe-delimited data structures, or synthetic ASCII diagrams.

# 1. Mandatory Read Order (For Every New Antigravity Session)

Step 1 requires every engineering session to begin strictly at the repository root with 00_AGENT_START_HERE.md. This initial file establishes the baseline developer onboarding procedure, platform architectural boundaries, the respective operational roles of GEMINI.md and PROGRESS.md, baseline .gitignore security rules, and the operational boundaries of the 5 Antigravity Skills. Ingesting this document first ensures that any agent immediately operates within established structural constraints, preventing premature actions, unauthorized file modifications, or misaligned project assumptions.

Step 2 requires immediate inspection of GEMINI.md and PROGRESS.md. This step loads real-world context, active session memory, invariant constraints, and the single-source-of-truth status tracker. To prevent context window saturation and catastrophic context drops, GEMINI.md must strictly remain under 10 KB, adhering to Antigravity 2.0's 24,000-byte per-file cap and preserving the critical 20,000-token always_on context budget. PROGRESS.md is inspected concurrently to identify the single active milestone currently unlocked for development.

Step 3 requires reading docs/01_Product_and_Commercial_Vision.md. This document introduces the commercial tier structure, Bring-Your-Own-Key (BYOK) model, strict boundary separation between Client Console and Admin Control Center, and absolute zero-leakage enterprise privacy rules. Internalizing this document prevents building features that violate enterprise data segregation or commercial licensing rules.

Step 4 requires ingesting docs/02_Core_Architecture_Speed_and_Security.md. This document defines the process topology, 6-tier feasibility ladder, latency budgets, 6 concentric security rings and 4 hard trust boundaries, repository tree, and SQLite database schema. Reviewing this document ensures developers understand how local worker sandboxes interact with OS resources before generating backend code.

Step 5 requires reading docs/03_Green_Check_Scenario_Testing_Roadmap.md. This file establishes the Scenario-by-Scenario Green-Check verification ladder spanning Stage 0, Scenarios S01 through S30, and Stage C commercial packaging. It sets the testing thresholds required before any milestone can transition from locked to unlocked.

Step 6 mandates reviewing docs/04_AI_Developer_Start_Here_and_Rules.md (this document). Reading this specification enforces all 14 Frozen Canonical Contracts, verification gates, anti-bloat coding rules, and Git hygiene standards, ensuring full alignment with repository-wide quality standards.

Step 7 directs dynamic ingestion of .agents/rules/*.md, .agents/agents/*.md, and .agents/skills/*/SKILL.md. These specialized rule sets, subagent role definitions, and execution skills are kept flat and modular to avoid inflating static context space. They are loaded dynamically via triggered glob patterns rather than consuming the permanent context budget, ensuring high execution fidelity for specific operational tasks.

Step 8 requires reading docs/09_Git_Workflow_Testing_Matrix_and_Blocker_Playbook.md. This file details the multi-run testing matrix, regression suites, and structured escalation protocols needed to triage build issues, environment discrepancies, or edge-case runtime failures.

Step 9 enforces strictly on-demand loading of downstream specifications and runbooks. Developers must never pre-load docs/05 (Stage 0 and S01 Build Spec), docs/06 (Wave 1 S02–S10 Build Spec), docs/07 (Stage C Commercial Spec), docs/08 (Wave 2 and Wave 3 S11–S30 Spec), docs/10 (Stage 0, Wave 1, and Stage C Runbook), docs/11 (Wave 2, Wave 3, and Bonus Workflows Runbook), or docs/12_Hybrid_Local_and_24x7_Cloud_Worker_Architecture.md until their prerequisite milestones are achieved and verified. Skipping mandatory sequence steps or reading ahead pollutes the agent's working memory, causes context rot, prompts hallucinated abstractions, and leads to accidental drift from active development requirements.

# 2. All 14 Non-Negotiable Frozen Canonical Contracts (Never Violate)

Every software module, background runner, agent script, and test harness across Stage 0 through Scenario S30 must strictly obey these 14 canonical contracts without deviation or compromise. Violations represent fatal architectural regressions that block progression and trigger immediate rejection by automated security gates.

## Contract 1 — Subprocess Safety

All process spawning across the platform must strictly import and invoke run_safe and escape_ffmpeg_path from app.core.subprocess_safe. The explicit API signature mandates passing commands as an immutable sequence of strings (list-only cmd), completely forbidding string commands. Under the hood, run_safe explicitly wraps subprocess.run with shell=False, forcing environment variables PYTHONUTF8=1 and PYTHONIOENCODING=utf-8 across all child executions while stripping null bytes from every command argument. Child process output streams must be decoded using encoding="utf-8" with errors="replace" to prevent runtime decoding crashes on malformed binary output.

Direct calls to shell=True, os.system, eval, exec, or un-sanitized subprocess.Popen for external command-line utilities are strictly prohibited across all modules. If this contract is violated, arbitrary command injection vulnerabilities emerge, shell delimiter hijacking becomes possible, null-byte poisoning can corrupt executable parameters, and Windows console processes silently fall back to CP1252 truncation errors when spawning external executables or processing international file paths.

Automated enforcement is handled by Layer 1 static analysis checks, including ast_gate.py and custom Ruff rules. Any pull request or commit containing banned subprocess tokens, os.system invocations, or raw Popen constructors without run_safe wrappers is immediately flagged and rejected prior to test execution.

## Contract 2 — Windows Spaces and Non-ASCII Unicode Paths

Every file access, temporary directory creation, compiler invocation, CLI execution, and asset artifact emission must execute cleanly within filesystem paths that contain spaces, non-ASCII Unicode characters, Devanagari scripts, and extended directory depths. Code must strictly wrap and manipulate all file system locations using pathlib.Path objects rather than raw string primitives or legacy os.path string concatenations. Native Win32 wide-character handling must be respected across all file I/O operations.

Violating this contract leads to immediate runtime failures on Windows enterprise systems where usernames, corporate drive mount points, and project directories frequently contain spaces or regional Unicode characters. Unquoted string concatenations choke on whitespace, while non-Unicode APIs mangle multi-byte code points, corrupting path resolution and triggering unhandled WinError 2 file not found exceptions.

Automated enforcement is verified during Layer 2 and Layer 3 testing, where all test suites are executed inside synthetic temporary directories structured like C:\Temp\Rahul Sharma — Test\ and locations containing accented characters, Devanagari strings, and deep directory hierarchies. Any test failing to resolve or write artifacts inside these paths fails the verification gate.

## Contract 3 — Unified SQLite WAL and Per-Agent Portable DB

Conductor runtime state stored in app.db must be strictly managed through Alembic migrations, enforcing four mandatory PRAGMAs on every connection initialization: PRAGMA journal_mode=WAL, PRAGMA synchronous=NORMAL, PRAGMA foreign_keys=ON, and PRAGMA busy_timeout=5000. Concurrently, every compiled agent artifact must ship with its own standalone, fully portable data.db database initialized and managed through app/core/data_db.py, containing the standardized schema tables run_log, outcome_metrics, agent_kv, and processed_files. To prevent Windows filesystem lock contention (WinError 32), all database connection handles and file streams must be explicitly closed prior to performing copy, move, rename, or restore operations.

Failure to enforce WAL mode and explicit busy timeouts leads to persistent database locking conflicts, multi-process contention crashes, and potential database corruption during sudden worker termination. Omitting per-agent portable databases breaks agent self-containment, preventing clean offline artifact handoffs and rendering autonomous task verification impossible.

Automated enforcement occurs via database connection factories in app.core.database and app.core.data_db, which programmatically assert the presence and active status of all four PRAGMAs on connection open. Additionally, teardown hooks in test harnesses verify that zero file locks remain active on SQLite files at test conclusion.

## Contract 4 — Zero Plaintext Secrets and Shannon-Entropy Redaction

API keys, vendor credentials, OAuth tokens, and Telegram bot secrets must never be written as plaintext in source code, configuration files, environment files, or SQLite databases. All secrets must be securely stored inside Windows DPAPI and Windows Credential Manager using app.core.secrets_vault. Outbound application logs, diagnostic traces, exception stack dumps, and telemetry payloads must pass through app.core.redactor prior to emission, enforcing Shannon-entropy scanning alongside comprehensive regex redaction patterns.

Any string token exhibiting a Shannon entropy score exceeding 4.5 is automatically flagged and redacted, ensuring that high-entropy cryptographic keys, session tokens, and passwords cannot leak into log sinks. Violating this contract exposes credentials to local shoulder surfing, unauthorized disk scraping, third-party log ingestion vulnerabilities, and catastrophic corporate data compromise.

Automated enforcement is implemented via pre-commit hooks, Layer 1 secret scanners, and dedicated adversarial tests in Layer 3. The test suite attempts to intentionally log mock high-entropy API tokens and asserts that app.core.redactor replaces them with masked tokens before writing to disk.

## Contract 5 — 3-Layer Fail-Closed Egress Proxy and ScopeGuard

All network communication initiated by runner processes must be strictly controlled through a fail-closed 3-layer architecture. Layer one enforces static AST scanning via ast_gate.py to block banned networking imports (such as raw socket, urllib, or requests) inside user-submitted agent workflows. Layer two enforces low-level socket interception inside Runner sitecustomize.py by monkey-patching socket creation to reject any connection attempt not destined for 127.0.0.1:<proxy_port>, excepting explicitly whitelisted local inter-process bridges such as TallyPrime at localhost:9000. Layer three routes all outbound requests through the Conductor egress_proxy.py, validating destinations against the domain allowlist and injecting wire authorization headers retrieved from the DPAPI secrets vault.

ScopeGuard strictly enforces allowed_domains. If the allowed_domains list is empty, ScopeGuard raises a fatal ValueError or activates offline_only mode, which immediately returns False for 100% of outbound URLs and shuts down external socket access. Domain matching is enforced strictly on dot-boundaries, preventing subdomain spoofing attacks (such as evil-api.stripe.com or stripe.com.attacker.com). Violating this contract allows unauthorized outbound exfiltration, SSRF vulnerabilities, and unmonitored external network connections.

Automated enforcement is validated by running adversarial network test suites in Layer 3 that attempt raw TCP connections, unproxied HTTP requests, and domain spoofing. The tests confirm that all unapproved connections are terminated and logged directly to security_audit_events.

## Contract 6 — Byte-Exact NTFS Undo

Local step snapshots and filesystem rollbacks must pack modified file states into files.tar.zst archives, enforcing a strict 50 MB per-file safety cap with automatic fallback to zipfile compression when zstandard libraries are unavailable. Before restoring any database state snapshot from db_state.bak, the undo engine must explicitly delete stale -wal and -shm SQLite sidecar files from the filesystem. This operational discipline prevents index desynchronization, phantom reads, and persistent database corruption caused by re-attaching stale WAL frames to restored database files.

Violating this contract results in corrupted transaction histories, unrecoverable file modifications during failed agent workflows, and silent database state corruption on rollback. Re-attaching an older SQLite main file while leaving newer WAL and SHM sidecars intact causes SQLite to replay invalid log frames, corrupting database tables.

Automated enforcement is maintained through snapshot verification tests in Layer 2, which write synthetic files, capture snapshots, simulate catastrophic failures, and execute full rollbacks. The tests assert that restored files match original SHA-256 hashes byte-for-byte and verify that no orphaned SQLite sidecars remain.

## Contract 7 — Pure-Python File Verification

File format inspection, MIME identification, and magic byte validation must be performed exclusively through pure-Python filetype libraries accompanied by UTF-8 text sniffing fallbacks. Introducing or depending upon C-extension python-magic, libmagic DLL wrappers, or external binary magic executables is strictly prohibited across all code paths. Text sniffing must gracefully evaluate byte sequences to differentiate between plain text formats, JSON payloads, XML structures, and binary streams.

Relying on C-based magic libraries introduces fatal binary ABI incompatibilities across Windows environments, causes DLL hell when packaging standalone executables with PyInstaller, and risks unhandled memory segmentation faults in runtime worker threads.

Automated enforcement is performed by Layer 1 static scanners, which actively scan pyproject.toml, requirements, and AST imports for python-magic, libmagic, or magic references. Layer 2 tests exercise file verification across a battery of valid and corrupted file samples to ensure pure-Python detection functions accurately.

## Contract 8 — Pydantic v2 Strict Schemas and Decimal Math Gate

All structured data models, configuration schemas, and runtime payloads must strictly utilize Pydantic v2 syntax and validators. Specific constraints include enforcing max_length=2 on SpecCard.clarifying_questions while completely eliminating deprecated Pydantic v1 patterns like max_items. Furthermore, all financial values, invoice line items, tax computations, currency conversions, and performance metric calculations must strictly use Python Decimal types processed through app.core.math_gate. Floating-point arithmetic is forbidden across financial pipelines.

Using IEEE 754 binary floating-point arithmetic for commercial and financial calculations introduces precision drift, cumulative rounding errors, and calculation discrepancies that violate tax reporting and audit compliance. Continuing to use legacy Pydantic v1 patterns causes schema validation failures and deprecation warnings that block future framework upgrades.

Automated enforcement is verified by static Ruff checks flagging float type annotations in financial schemas, combined with unit tests in app.core.math_gate asserting that non-Decimal inputs to monetary calculation routines raise immediate TypeError exceptions.

## Contract 9 — FFmpeg Path-Only Escaping and Stream Normalization

Escaping Windows backslashes and drive letter colons must be performed strictly and exclusively on isolated file path arguments via escape_ffmpeg_path(path). Global string replacement of colons across full filtergraph expressions is strictly forbidden, as it breaks essential filter parameter syntax such as scale=1080:1920 or fps=fps=30. In addition, all video and audio streams must undergo format, framerate, sample rate, SAR (sample aspect ratio set to 1), pixel format (yuv420p), and AVTB normalization prior to applying complex transition filters such as xfade or acrossfade.

Global colon replacement corrupts FFmpeg filter definitions, causing CLI filter parsing errors and catastrophic render aborts. Neglecting pre-normalization prior to xfade transitions leads to non-deterministic frame dropping, audio-video desynchronization, and silent rendering crashes when stitching heterogeneous media clips.

Automated enforcement is maintained through media pipeline unit tests that process varied input clips with diverse framerates, resolutions, and non-standard path names. Filtergraph command constructors are validated against syntax analyzers to ensure no global string substitutions have occurred.

## Contract 10 — AV-Safe Win32 Hooks, True UI State, and Sub-Second Live Desktop Co-Pilot Bounds

Global keyboard shortcuts must utilize Win32 RegisterHotKey APIs rather than permanent boot-time keyboard hooks. Low-level WH_MOUSE_LL and WH_KEYBOARD_LL hooks may only be installed temporarily while actively acquiring and holding the named system mutex Global\HA_DesktopInputMutex, and must immediately call UnhookWindowsHookEx as soon as input capture concludes. The PySide6 Client Console must reflect true runtime state, never updating UI state indicators to Running, Paused, or Stopped until the backend runtime explicitly acknowledges the transition.

The Live Desktop Co-Pilot operates with a Pre-Warmed Sandboxed Runner Pool maintaining 1 to 2 idling Runners ensuring sub-15 ms dispatch, governed by a 2-second heartbeat and a 6-second kill watchdog. It supports dual-speed execution modes (live_copilot versus background_autopilot) and utilizes native windowOpacity PySide6 overlay annotations. Targeting follows a vision-first approach combined with scoped ElementFromPoint CacheRequest executions taking under 20 ms, alongside batched macro-actions. Under the Pre-Warmed Runner State-Isolation Rule, between distinct Live Co-Pilot tasks or tenants, idle warm Runner processes must either asynchronously recycle or scrub temp directories, session tokens, and mutable module globals so zero state bleeds from one run into the next. The system guarantees physical human override detection in under 50 ms, responds immediately to the double-Escape hard stop, and automatically falls back to Guide Mode whenever UIPI elevation mismatches, UAC dialogs, password fields, OTP inputs, CAPTCHA challenges, or UPI and payment screens are detected.

Violating these hook constraints triggers aggressive antivirus heuristic detections, flags behavioral analysis alerts, and risks unhandled privilege escalation faults. Updating UI state optimistically creates desynchronization between user controls and underlying worker state, confusing operators during emergency pauses. Automated enforcement is validated through input mutex stress tests and mock UIPI privilege escalation scenarios in Layer 3.

## Contract 11 — Stateless 2026-07-28 MCP v2 and Zero Embedded Secrets

Model Context Protocol interactions must strictly import MCPServer from mcp.server and Client from mcp, adhering strictly to the 2026-07-28 specification while completely banning legacy FastMCP implementations. Client-Initiated Model Discovery (CIMD) must use OAuth 2.1 with S256 PKCE challenges, enforcing strict SHA-256 tool schema hash pinning through schema_pin.py, alongside RFC 9207 issuer validation and RFC 8707 resource parameters. Desktop client binaries and distributed packages must never embed confidential vendor client_secrets.

Embedding confidential client secrets inside desktop client executables exposes corporate credentials to extraction via static binary reverse-engineering or memory analysis. Using legacy or stateful MCP implementations introduces session desynchronization bugs and breaks interoperability with modern external tool providers.

Automated enforcement is handled by Layer 1 AST import filters that reject imports from fastmcp, coupled with binary inspection scripts that scan compiled release artifacts for embedded credentials or hardcoded secret signatures.

## Contract 12 — Isolated uv Packs, DuckDB Spill Caps, 3-Layer Skill Engine, and Commercial-Safe Core

Optional capability packs must resolve independently from hash-pinned lockfiles located under locks/*.lock, ensuring that installing or updating an add-on pack never modifies core dependencies in locks/core.lock. Embedded DuckDB engines must initialize with PRAGMA memory_limit capped at no more than 50% of available physical RAM and PRAGMA max_temp_directory_size capped at no more than 50% of available disk space to prevent host memory exhaustion. Advanced prompt optimization via DSPy 3.x must utilize dspy.GEPA with auto="light" and the standard 5-argument metric signature. Any ML capability requiring rembg must download and pre-cache ONNX model weights during pack installation before locking down runtime network egress.

The 3-Layer Zero-Setup Auto-Resolving Skill Engine indexes dynamically discoverable bundled skills through a local SQLite FTS5 and sqlite-vec catalog in skill_catalog.db.zst achieving under 5 ms lookup latency via catalog_index.py, running mandatory ast_gate.py AST security analysis and prompt-injection grading via skill_security_gate.py before caching or executing. Furthermore, the core distribution must contain exclusively commercial-friendly licensed dependencies (MIT, Apache-2.0, BSD, LGPLv3, and standalone FFmpeg CLI binaries), strictly excluding copyleft AGPL-3.0 or GPL packages and offensive penetration binaries, while restricting Kaggle and Colab integrations strictly to user-initiated offline batch GPU jobs. Third-party bundled model weights (such as rembg ONNX segmentation weights and local Whisper/TTS checkpoints) must pass an explicit commercial-license audit before Stage C commercial distribution. Official APIs and MCP take strict priority over browser automation/scraping, which carry third-party Terms of Service risk and require customer-owned authorized accounts.

Violating lockfile isolation causes dependency conflicts that destabilize core operations. Neglecting DuckDB memory and disk caps causes out-of-memory kernel panics or disk exhaustion on client machines. Including copyleft or offensive libraries jeopardizes commercial compliance and triggers enterprise endpoint security blocks. Automated enforcement is provided by license scanning scripts and database resource initialization tests.

## Contract 13 — Human-Style Atomic Git Governance

Engineering branches must be branched directly from an up-to-date main branch using the exact naming pattern feat/<stage>-<slug>. Development work must be organized into 2 to 4 small, atomic commits categorized by standard conventional prefixes: chore, feat, test, and docs. Commit messages must feature lowercase imperative subject lines under 65 characters, containing no file paths, no em-dashes, no AI attribution trailers, and none of the banned AI buzzwords: comprehensive, robust, seamless, enhance, leverage, streamline, or holistic.

Feature branches must undergo clean pre-push secret and binary audits before rebasing onto origin/main and merging via git merge --no-ff. Force-pushing to the main branch is strictly forbidden across all developer accounts and automated agents. Commits must represent logical increments of work that pass all local verification gates independently.

Violating Git governance creates noisy, untraceable project histories, obscures root causes during regressions, risks accidental credential leakage into remote history, and disrupts collaboration across engineering teams. Automated enforcement is maintained via pre-commit and pre-push hooks that inspect commit message syntax, character counts, banned vocabulary, and staged binary artifacts.

## Contract 14 — 2-Attempt Stuck / Blocker Escalation Protocol and Line-by-Line RLM Document Reader

If any unit test, integration test, build process, OS API call, or security gate fails after two focused remediation attempts, or directly conflicts with any Frozen Canonical Contract, all coding operations must immediately halt. Developers must not enter blind iterative trial-and-error loops, weaken assertions, or bypass security rules. The developer must construct a structured blocker report at blockers/BLOCKER_<STAGE>_<slug>.md detailing system metadata, Python and OS versions, exact reproduction commands, full redacted tracebacks, affected file lines, attempted fixes, invariant constraints, and 2 to 4 targeted research questions before awaiting founder guidance.

When reading extensive technical manuals, legal contracts, or system logs exceeding 100 pages, agents must implement the Line-by-Line RLM Document Reader standard. This protocol maintains a 1-based line buffer and reads documents sequentially across overlapping 40 to 80 line windows with strict token chunking, rather than truncating context, dropping appendices, or attempting to stuff entire raw files into prompt contexts.

Violating the blocker protocol consumes LLM context on futile loops, masks genuine bugs behind weakened assertions, and risks introducing silent data corruption. Bypassing the RLM document reader causes hallucinations and missing critical terms when analyzing enterprise contracts. Automated enforcement halts agent execution when repeated test failures match blocker patterns and verifies document chunking parameters in reading pipelines.

# 3. Strict Engineering & AI Coding Rules (Anti-Bloat + 3-Loop Testing)

Anti-bloat discipline and scenario locking dictate that developers work strictly on the active, unchecked milestone defined in PROGRESS.md. Forward-looking speculation, premature helper abstractions, and code written for locked downstream scenarios are strictly rejected until the founder inspects live execution proof and issues a formal Green Check. Development turns must be tightly scoped, implementing, testing, and verifying one focused module consisting of 1 to 4 files per turn. Developers must embody Lazy Senior Dev minimalism by selecting the simplest standard-library or pinned-dependency solutions, ruthlessly eliminating dead TODO comments, empty pass stubs, and speculative class hierarchies. Real-world Windows proof is prioritized over synthetic mocks, requiring every scenario to validate against actual Windows filesystem handles, media streams, system APIs, or desktop UI elements before sign-off.

Every scenario must pass a comprehensive 5-layer verification gate powered by a multi-run stability engine before any code can be merged or marked complete. Layer 1 mandates static and security hygiene, requiring clean passes for ruff check, ruff format --check, and automated banned-pattern scanners that reject shell=True, eval, exec, python-magic, legacy FastMCP, AGPL dependencies, and plaintext secrets. Every single file must pass static linting and type analysis without warnings.

Layer 2 verifies solo functional correctness and data quality by executing all scenario unit and schema tests across 3 consecutive standalone repetitions with zero test flakes, zero memory leaks, and zero dangling SQLite or Windows file locks. Any failure across these 3 runs resets the counter to zero.

Layer 3 evaluates adversarial resilience, OWASP ASI01 through ASI10 threat vectors, SRE performance SLOs, and Windows filesystem edge cases (including Unicode paths, space-delimited paths, command injection strings, and spoofed tokens) across 3 consecutive runs. The suite confirms that security violations log accurately into security_audit_events and that system performance remains within latency budgets.

Layer 4 validates cross-scenario integration and system stability by running the new scenario alongside prior verified scenarios in tests/integration/test_combo_*.py for 3 consecutive iterations, followed by 2 to 3 consecutive runs of the full cumulative regression suite across all completed milestones. This ensures zero cross-scenario interference or state pollution.

Layer 5 requires an interactive live demonstration on real Windows files, media streams, or OS APIs, pausing all engineering activity until the founder reviews execution proof and explicitly awards the Green Check. No automated agent may self-certify a milestone or unlock downstream tasks without explicit founder approval.

When leveraging Antigravity 2.0 multi-agent swarm capabilities, high-intensity /boost passes are reserved for adversarial security-cage hardening, such as Stage 0 M0.3 and M0.4 validation. Complex multi-pack scenarios S01 through S30 leverage /swarm with strictly disjoint file-ownership boundaries assigned across specialized subagents: @core-builder focuses on conductor logic, @pack-builder implements capability packs, @test-engineer writes test suites, and @security-verifier audits security boundaries. Critical shared files—specifically pyproject.toml, locks/*.lock, alembic/versions/, app/config.py, and PROGRESS.md—must never be concurrently touched by worker agents; they are modified strictly sequentially by the Swarm Coordinator after worker tasks pass individual verification gates.

# 4. Exact Per-Stage Git Workflow & Milestone Tags

Stage A encompasses workspace initialization and branch setup. The developer begins by pulling the latest clean main branch using git pull --ff-only origin main. A dedicated feature branch is then created using the standardized pattern git checkout -b feat/<stage>-<slug>, such as feat/stage-0-core-engine. Branching off uncommitted work or unverified branches is strictly prohibited.

Stage B covers local implementation checkpoints. As individual sub-modules pass Layer 1 static checks and Layer 2 functional tests, incremental progress is committed locally. Every commit message must use lowercase imperative subject lines under 65 characters with standard prefixes (chore, feat, test, docs) and contain no file paths, em-dashes, or banned AI vocabulary.

Stage C enforces a thorough pre-push secret and binary audit. Developers must review git status, git diff, and untracked file listings to verify that no virtual environments, temporary cache folders, binary build artifacts, or unencrypted credential files are staged. Rigorous .gitignore adherence must be confirmed before pushing to remote.

Stage D structures the branch into 2 to 4 clean, human-style atomic commits categorized by chore, feat, test, and docs. The branch is pushed to the remote repository for review, rebased onto origin/main, merged using a fast-forward-disabled merge via git merge --no-ff, and both local and remote feature branches are cleanly deleted.

Upon successfully passing all 5 verification layers and receiving founder sign-off for a major milestone, developers tag the repository with milestone release tags. Release v0.1.0-stage0 denotes completion and Green-Check sign-off of the Stage 0 Core Harness, Security Egress, and Compiler. Release v0.2.0-s01-client marks verified delivery of Scenario S01 Client E-Commerce Gifting Proof. Release v1.0.0-wave1-commercial celebrates completion of Wave 1 Scenarios S01 through S10 combined with Stage C Commercial Packaging. Release v1.5.0-wave2 marks the completion of Wave 2 Advanced Scenarios S11 through S19. Finally, release v2.0.0-wave3 signifies full platform delivery and verification of Wave 3 Autonomous System Scenarios S20 through S30.

# 5. Master PROGRESS.md Lifecycle Status Overview

Stage 0 (S00) — Core Harness, Security Cage, Compiler, Telegram and Thin PySide6 UI. Domain Focus: Subprocess safety, unified SQLite WAL, DPAPI vault, 3-layer egress proxy cage, NTFS undo engine, and PySide6 UI console. Status: [ ] In Progress. Green-Check Sign-off Date: Pending. Verification Commit Hash: Pending.

Wave 1 Core Scenarios (S01 through S10) Overview. Foundational automation scenarios designed to validate local execution capabilities across core vertical tasks.

Scenario S01 — Client E-Commerce Gifting Proof: Automated product photography studio operations, video rendering, storefront upload, and order tracking. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S02 — Invoice, Receipt & Accounting Reconciler: Multimodal OCR, Decimal math gate, and Tally XML generation. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S03 — Raw Footage to Published Video Pipeline: Hardware-accelerated FFmpeg, Whisper transcription, and vertical 9:16 reframing. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S04 — Autonomous Instagram Growth & YouTube Operator: Multi-platform social publishing, scheduling, and analytics synchronization. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S05 — Competitor War Room Intelligence Monitor: 4-tier web scraping, fuzzy HAR inspection, and network chaos recovery. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S06 — Overnight Pre-Work Morning Workspace Prepper: Local event bus, catch-up queues, and IMAP/calendar synchronization. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S07 — Signal-Driven B2B Lead Hunter & Outreach Agent: Human-in-the-loop review queues, lead enrichment, and automated reply shutoffs. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S08 — Legacy Software & Web Portal Operator: Windows UI Automation, mutex-scoped input locks, and secure OTP injection. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S09 — Self-Healing Codebase & Bug-Fixer: Isolated Git worktrees, Aider integration, and automated Ruff/pytest regression loops. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S10 — Active PC Threat Containment Agent: Zero-token host intrusion defense, process inspection, and automated network quarantine. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Stage C (STC) — Commercial Packaging. Domain Focus: PyInstaller and Velopack deployment, trusted code signing, Windows Defender SmartScreen hardening (WDSI), AppContainer ACLs, Ed25519 offline license validation, Razorpay billing webhooks, multi-tenant Admin Control Center, and the 24/7 background Cloud Worker service (ha-worker) with automated AWS and GCP deployment wizards. Status: [ ] Locked. Green-Check Sign-off Date: Pending. Verification Commit Hash: Pending.

Wave 2 Advanced Scenarios (S11 through S19) Overview. Advanced enterprise automations, large-scale media processing, and deep autonomous workflows across the platform.

Scenario S11 — Automated Data Pipeline and Executive Report Builder: Out-of-core DuckDB and Polars streaming (<=50% RAM and disk spill caps), Pandera schema validation, Plotly HTML and PDF executive reports. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S12 — Podcast and Multi-Language Dubbing Studio plus Full-Duplex Live Voice and Vision Co-Pilot: Local Kokoro/Piper neural TTS dubbing at $0 cloud TTS cost, custom wake word, Pipecat + Silero VAD, and Full-Duplex Live Desktop Co-Pilot WebSocket Streaming Bridge (app/packs/screen_copilot/stream_bridge.py). Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S13 — Dynamic Ad and Thumbnail Variant Studio: Sheet-driven Pillow and headless HTML5/Patchright multi-aspect rendering (1:1, 9:16, 16:9), overflow and distortion quarantine, UTM tagging. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S14 — Paid Ads Creative and Testing Lab: Rolling-median ROAS fatigue detection, DRY_RUN=1 creative drafts, and 3-Level Hard-Stop FinOps Governor (80% warning, 100% hard freeze). Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S15 — Self-Healing SEO and Counter-Content Engine: Rank decay detection (>30%), competitor gap extraction, +14-day outcome metrics, factual/pricing conflict halt, and draft-only CMS staging. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S16 — Continuous Visual App and Website QA Tester: Patchright user-journey walkthroughs, console/CLS capture, SSIM red-box diff PNGs, GitHub issue emission, and OTP/payment hard pause. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S17 — E-Commerce Store and Dynamic Pricing Manager plus Retail Sub-5ms Expiry Guard: GS1-128 barcode parsing, 3-stage expiry intake, p99 <5 ms 0-LLM Checkout Guard alarm overlay, and Decimal minimum margin-floor guard. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S18 — Customer Support and Refund Triage Agent: Stateless 2026-07-28 MCP v2 with CIMD/PKCE and SHA-256 schema pinning, 4-Path SaaS Connectors, tenant-scoped FTS5 + sqlite-vec RRF (k=60) memory with ASI06 provenance, and high-value refund/legal escalation gates. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S19 — Autonomous Subscription and Cloud Bill-Slasher: Zero-LLM Real-Life Sentinels (price hikes >5%, unused seats >30d, SSL expiry alerts), opt-in Shadow Work Miner disabled by default, and Wave 2 E2E milestone gate. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Wave 3 Autonomous System Scenarios (S20 through S30) Overview. Complex multi-agent swarms, autonomous system controllers, and high-stakes legal, logistics, and infrastructure workflows.

Scenario S20 — Contract Review and Redline Negotiation Loop: Line-by-Line RLM reader sliding windows, playbook comparison, native OOXML tracked-changes DOCX (w:ins/w:del), and ban on automated legal email sending. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S21 — Continuous Regulatory and Audit Evidence Collector (Defensive Pack 8): Isolated Docker/WSL2 container-only defensive security and compliance auditing (SOC 2, ISO 27001, HIPAA evidence), dot-boundary ScopeGuard, 3-pass code auditor with coverage_ledger.json, SARIF output, zero offensive binaries in Core dist/, and mandatory written scope authorization. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S22 — Tax Prep, Deduction and Filing Organizer: Dropzone OCR, Decimal reconciliation, 3-Tier DPAPI Autofill Vault keeping raw secrets out of LLM prompts, and non-bypassable hard stop before final tax filing. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S23 — Shipment Exception and Customs Delay Resolver: Zero-token IMAP IDLE (<1s detection), carrier hold API tracking, DAG schedule recalculation, and approval gates before paid rerouting or VIP alerts. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S24 — Clinic Scheduling, Intake and Prior-Auth Operator: Local encrypted scheduling/waitlist backfill, insurer prior-auth portal pre-fill pausing at clinician MFA, and 0-LLM symptom_guard.py (<500 ms urgent escalation, zero automated medical advice). Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S25 — Academic Literature, Citation and Adaptive Study Pipeline: arXiv/PubMed delta queries, line_reader.py, sqlite-vec deduplication, BibTeX export, outlier quarantine, SM-2 spaced repetition, and paywall pause. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S26 — Off-Market Deal Sniper and ROI Underwriter: Public property listing ingestion, DuckDB rental comps join, Decimal NOI/Cap-Rate/DSCR underwriting, and strict block on unsolicited broker outreach. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S27 — Employee Onboarding and Internal IT Helpdesk Provisioner: RBAC provisioning, 6-Stage Mid-Run Recovery, out-of-process App Doctor watchdog (cannot alter signed binaries or Security Rings 1-6), Clean Garbage janitor, and cross-SID Argon2id/AES-256-GCM .habackup vault. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S28 — Adaptive Gameplay and Unreal/3D Pipeline Automator: 20-60 Hz DXcam DualLoopEngine (0 LLM hot path), adbutils/ONNX, 300-frame Safe Pause replay buffer, <50 ms physical input yield, cost_mode="free" lock, and AWS/GCP per-minute GPU bursts only. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S29 — Freelance / RFP Sniper and Instant-Prototype Builder: CEO + HR 4-Tier Caliber Swarm (depth_cap=1, max_review_rounds=3), 1-2 API Multiplexer, 3-Stage QA Gate, git worktree prototype, dspy.GEPA holdout gate, and user-initiated offline batch Kaggle/Colab GPU jobs with PII scrubbing and 480s busy-safe idle shutdown. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

Scenario S30 — Live Travel Disruption and Government Renewal Tracker: <2s disruption detection, 300 DPI / <240 KB photo resizer, 4-layer CAPTCHA waterfall using local Whisper audio, Telegram UPI QR handoff (never storing UPI PINs, CVVs, passwords, or sensitive government ID digits), and Wave 3 Full System E2E milestone gate. Status: [ ] Locked. Green-Check Date: Pending. Commit Hash: Pending.

# 6. Copy-Paste Antigravity Kickoff Prompt (For Fresh Sessions)

When launching any fresh Antigravity IDE coding session, paste the following kickoff text into your initial prompt after workspace governance documents have been indexed:

Read all governance documents in this workspace (00_AGENT_START_HERE.md, GEMINI.md, PROGRESS.md, docs/01 through 04, docs/09, and .agents/skills/*/SKILL.md) carefully. Do NOT write speculative code yet. Confirm complete understanding of our development methodology: Strict Scenario Lock, One Small Module Per Turn, 5-Layer Verification Gate with 3-Loop multi-run stability engine and combo integration, Founder Green Check, and progression to the next scenario. Acknowledge and confirm all 14 Non-Negotiable Frozen Canonical Contracts: subprocess safety via run_safe, Windows spaces and Unicode paths, SQLite WAL and portable data.db, DPAPI secrets vault with entropy redaction, fail-closed ScopeGuard egress proxy, NTFS zstd undo, pure-Python filetype verification, Pydantic v2 strict schemas with Decimal math gate, FFmpeg path-only escaping with stream normalization, AV-safe Win32 hooks with true UI state, Pre-Warmed Sandboxed Runner Pool and Sub-Second Live Desktop Co-Pilot fast path, MCP v2 schema pinning, isolated uv packs with DuckDB resource caps, 3-Layer Zero-Setup Auto-Resolving Skill Engine, commercial-safe core dependencies, human-style Git governance, and the strict 2-attempt blocker escalation protocol. Verify OWASP ASI01 through ASI10 threat mitigation baselines and confirm that build specs docs/05 through 08, runbooks docs/10 through 11, and cloud spec docs/12 are loaded strictly on demand as needed for execution. Finally, propose the exact, bite-sized implementation plan for Stage 0 (Core Engine Harness, Security Proxy, SQLite Engine, and Hello-Security Test Automation) so we can execute one clean, verified module at a time.

# 7. CEO Execution Discipline, Phased Revenue Gates, Legal Boundaries and Success Metrics

The Revenue-First Vertical Slice Rule mandates that developers must not treat S00 through S30 as an all-or-nothing pre-revenue waterfall. Engineering priorities must focus on delivering Stage 0 (v0.1.0-stage0), Scenario S01 Client Gifting Proof (v0.2.0-s01-client), an interactive Live Desktop Co-Pilot MVP demo slice (Scenario S08 Guide/Act Mode running across Paint and Notepad), and Scenarios S02 and S03 directly into the hands of 5 to 10 paying design-partner businesses via Razorpay Payment Links and offline license.lic files before allocating capital or engineering effort to fund Wave 2 and Wave 3 builds.

Under the Schema Single-Source-of-Truth Rule, Alembic migration 001_initial_schema.py documented in Doc 05 Module 0.2 strictly establishes the canonical app.db column naming conventions (such as agent_id, run_id, step_id, and approval_id), while Doc 12 defines the authoritative Stage C cloud lease schema spanning the agents lease columns and cloud_nodes table. Developers are strictly forbidden from introducing conflicting database aliases, divergent naming schemes like agent_leases, or rogue secondary databases such as vault.db.

Strict compliance with Legal, Regulatory, and Compliance Boundaries is required across all runtime operations. All data processing must respect India's DPDP Act 2023 by enforcing explicit consent, transparent notice, data-fiduciary duties, and local-first data minimization. Formal BAA legal review is mandatory prior to ingesting or persisting live US HIPAA Protected Health Information (PHI) in Scenario S24. Defensive security assessments under Scenario S21 require prior written scope authorization. Workflows in Scenario S20 (legal contract review), Scenario S22 (tax compliance), and Scenario S24 (clinical intake) must be framed and operated strictly as assistive productivity tools requiring licensed professional human review, explicitly barring automated legal, CPA, or medical advice. Independent trademark clearance must be completed prior to commercial product name launch. Furthermore, live screen capture or audio streaming to cloud multimodal APIs (such as Gemini Live or OpenAI Realtime) during Live Desktop Co-Pilot sessions mandates explicit user opt-in consent and clear guidance for pausing capture over sensitive windows.

CEO Go/No-Go Metrics Before Scaling require weekly tracking across six primary performance indicators before any milestone progression or scale acceleration is authorized: first, white-glove onboarding duration maintaining a target of approximately 15 minutes; second, the percentage of repeat automated workflow executions operating entirely at zero LLM tokens; third, 30-day active workspace retention across design partners; fourth, total incoming support tickets generated per active customer; fifth, net contribution margin sustained after factoring in cloud expenses, payment processing fees (~2% + GST), and active customer support time; and sixth, zero unresolved Sev-1 or Sev-2 security defects across the platform.
