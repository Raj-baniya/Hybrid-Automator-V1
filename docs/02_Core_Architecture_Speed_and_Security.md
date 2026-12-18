# 02 — Hybrid Automator: Core Architecture, Speed & Security (From Scratch)

Document Type: Technical Architecture Specification & Antigravity IDE Reference Handbook | Revision Date: December 17, 2026 | Target Platform: Windows 11 / Windows 10 (Build 19041+) & Headless Linux Container

## 1. System Topology (Process & Trust Boundaries)

Hybrid Automator separates intelligence/secrets from script execution so no automation can leak keys, freeze the UI, or escape its permissions.

Conductor (Background Core Engine): Running as an always-on user-session Windows service, the Conductor acts as the central orchestration brain of Hybrid Automator. It hosts the Model Router, Prompt Enhancer, Automation Compiler, Scheduler, Event Triggers, Windows DPAPI Secrets Vault, Localhost Egress Proxy, Telegram Gateway, uv Package Manager coordinator, and Ed25519 License Guard. Operating across Trust Boundary 1 and Trust Boundary 4, the Conductor maintains ownership of all API keys, user tokens, and security policies. It enforces a strict isolation discipline wherein untrusted agent automation scripts are never executed in-process, preventing script crashes or hostile behavior from destabilizing the core service.

Sandboxed Runner (Execution Worker): Created as a short-lived, dedicated child subprocess per execution run, the Sandboxed Runner executes a single compiled automation package (script.py) against its manifest.json constraints, checks.py post-run assertions, and isolated data.db database. Bound under Trust Boundary 2, the Runner operates within Windows Job Objects enforcing strict CPU quotas, memory ceilings, process count restrictions, and automatic child termination via JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE. Containment is augmented by an AST validation gate, sitecustomize.py socket interception, a continuous 2-second IPC heartbeat monitored by an authoritative 6-second kill watchdog, and Stage C Windows 11 Modular Container (MXC) or Windows 10 AppContainer/LPAC access-control provisioning.

Automation Package (.haagent artifact): Structured as a portable, versioned directory tree or compressed archive, the .haagent artifact encapsulates all assets required for a specific business workflow. Each package contains script.py with inline PEP 723 dependency metadata, manifest.json declaring allowed network domains, accessible folders, and risk classification, checks.py verification logic, an embedded SQLite data.db database, and a history subdirectory storing incremental code diffs and maturity state. The package operates under a read-only Cage Contract enforced via SHA-256 integrity pinning, ensuring deterministic execution and supporting byte-exact instant rollback to prior operational states.

Desktop Client Console (PySide6 UI): Presenting the primary user-facing Windows desktop graphical interface, the Client Console provides operational dashboards, agent lifecycle management controls, live execution streaming logs, in-app video and document previewers, settings configuration modals, and license management dialogs. Placed outside the privileged security boundary under Trust Boundary 1, the client interface maintains zero raw secrets or API keys in memory. All interactions with the Conductor occur over an Owner-DACL Named Pipe utilizing structured JSON-RPC 2.0 requests, UUIDv7 correlation tokens, and single-use Ed25519 permission lease handshakes.

App Doctor / Watchdog (Out-of-Process): Deployed as an independent external watchdog process introduced in Wave 3 (S27), the App Doctor continuously monitors Conductor process health, coordinates graceful recovery sequences, purges abandoned or orphaned Windows Job Objects, and initiates automated system restarts following unexpected faults. Operating strictly under administrative security bounds, the App Doctor is prohibited from altering Authenticode-signed binaries or degrading the structural integrity of Concentric Security Rings 1 through 6.

24/7 Cloud Worker (ha-worker Linux Container): Implemented as an optional headless container for deployment across AWS EC2, GCP, or generic Linux virtual private servers, the Cloud Worker executes automation bundles tagged with execution target "any". It conducts continuous background tasks including outbound Telegram long-polling, headless browser crawls, and recurring cron data extraction. Bound across Trust Boundaries 1 and 3, the worker operates under single-owner execution leases with zero inbound open network ports, synchronizing sensitive configuration through Argon2id and AES-256-GCM encrypted .habackup data structures.

The 4 Hard Trust Boundaries:

Boundary 1 (UI <-> Conductor): Communication occurs strictly over an Owner-DACL Named Pipe (\\.\pipe\HA_Conductor_<SID>) using JSON-RPC 2.0, UUIDv7 correlation_id, and single-use Ed25519 permission_lease_token handshakes. Zero raw secrets or keys are ever passed to or cached in the UI process.

Boundary 2 (Conductor <-> Sandboxed Runner): Stage 0 and Wave 1 (S01–S10) enforce OS containment via Windows Job Objects (strict CPU/RAM caps, process count limits, and JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE) paired with ast_gate.py and Runner sitecustomize.py Socket Guard, governed by a 2s heartbeat IPC loop with an authoritative 6s kill watchdog. Windows 11 MXC (Modular Container / App Isolation) or Windows 10 AppContainer/LPAC ACL provisioning is applied at Stage C via the Velopack installer post-install hook.

Boundary 3 (Runner <-> Egress Proxy): Runners are denied raw outbound internet sockets via 3-layer fail-closed enforcement: (a) static ast_gate.py blocking raw socket/ctypes/subprocess/eval/exec, (b) Runner sitecustomize.py monkey-patching socket.socket.connect and create_connection so any non-127.0.0.1:<proxy_port> destination is rejected (except explicitly whitelisted localhost bridges like TallyPrime localhost:9000), and (c) Conductor's Fail-Closed 127.0.0.1 Egress Proxy enforcing package manifest.json allowed domains and injecting DPAPI headers on the wire. Offline model weights such as rembg ONNX are pre-cached during pack installation before locking runtime egress.

Boundary 4 (Conductor <-> External LLM APIs): Outbound prompts dispatched to external language models pass through dynamic Shannon-entropy scanners and regular-expression filters to sanitize credentials, personal identifying information, and environment variables prior to egress transmission. Autonomous code generation complies with the immutable read-only Cage Contract, requiring pre-flight abstract syntax tree parsing via Ruff and strict banned-syntax validation before generated code can be persisted to disk or scheduled for worker dispatch.

## 2. General Compiler & Generic Runtime Primitives (Zero Hardcoded Single-Purpose Bots)

Hybrid Automator strictly avoids shipping rigid, hardcoded single-purpose bots. Instead, the platform is designed around a universal automation compiler and generic runtime primitives in app/packs/. Diverse end-user workflows (such as e-commerce catalog sync, invoice reconciliation, order tracking, and social media scheduling) are dynamically compiled on demand into portable, verifiable .haagent packages, where every compiled manifest.json includes "execution_target": "any" | "windows_only". This architecture decouples high-level task intent from low-level execution machinery, allowing the system to target the most efficient execution tier available while maintaining strict governance and deterministic recovery guarantees.

Prompt Enhancer & Pydantic v2 SpecCard: A fast BYOK model structures user natural language into an immutable Pydantic v2 SpecCard. The engine enforces max_length=2 clarifying questions to prevent open-ended chatting, tags budget with CostMode (free-first vs. paid), and establishes PhaseBinding locks for immutable execution steps.

Categorized Native Prompt Rubric Router: Implemented in app/engine/rubric_router.py and validated via scripts/validate_rubrics.py, this 3-step routing pipeline matches intent against modular skill rubrics in app/engine/skill_rubrics/ without leaking unneeded prompt tokens.

Tier 1 (Local Deterministic Python / CLI): The primary execution choice for all data parsing, format conversions, calculations, file transformations, and scheduled file operations. Using pure standard library Python, local SQLite, regex, FFmpeg, and Git CLI tooling, Tier 1 tasks execute with sub-millisecond dispatch times and consume exactly zero LLM tokens during runtime execution.

Tier 2 (Official Application API / SDK): Invoked when workflows require external cloud services or established enterprise desktop software. The compiler leverages official SDKs and REST/XML APIs, including the Instagram Graph API, Gmail and Google Calendar APIs, TallyPrime localhost XML interfaces, Slack WebClient, and GitHub SDKs, providing structured, token-efficient, and deterministic integration.

Tier 3 (Stateless Model Context Protocol MCP v2 Server): Employed when connecting with modular third-party tools or distributed infrastructure. The compiler binds against standardized Model Context Protocol (MCP v2) servers or synthesizes single-file Python MCP client wrappers utilizing 4-Path App Connectors with pinned tool invocation schemas.

Tier 4 (Stealth Browser Automation): Applied when official APIs are unavailable or paywalled. Web interactions execute via Patchright and Camoufox stealth browser engines utilizing semantic ARIA locators, encrypted persistent user profiles, offline Fuzzy HAR Replay, and Chaos Sandbox validation to resist detection and anti-bot mitigation.

Tier 5 (Windows UI Automation): Utilized to drive legacy native Windows desktop software lacking programmatic interfaces. UI automation relies on pywinauto and uiautomation semantic control trees to navigate menus, manipulate input fields, and trigger control elements reliably without relying on screen coordinates.

Tier 6 (Direct Screen / Touch Vision): Retained strictly as an absolute last resort when software controls cannot be reached via UI trees or APIs. The system captures screen regions using DXcam, scrcpy, MediaPipe, OpenCV, RapidOCR, and ONNX models, targeting visual elements directly while falling back to human confirmation when ambiguities arise.

On-Demand Library Auto-Setup (uv): Conductor reads PEP 723 dependencies or isolated hash-pinned lockfiles (locks/*.lock) and installs only needed packages into a shared local uv cache (%LOCALAPPDATA%\HybridAutomator\cache\uv\) in seconds.

Dry-Run & Offline Stress Testing: External writes/posts/payments are intercepted in DRY_RUN=1 mode. For web portals, the Fuzzy HAR Replay & Chaos Sandbox replays captured traffic offline (stripping volatile timestamps/UUIDs/nonces and injecting synthetic popups/429s/latency) before touching live accounts.

Sandboxed Execution & Telegram Control: Runner executes with checkpointing to SQLite WAL. Tier 3/4 external actions pause and send inline approval cards (or video previews / UPI QR codes) to the automation's dedicated Telegram Topic.

Verification, Proof-of-Work & Self-Improvement: checks.py verifies the real outcome (e.g., file exists, math balances, HTTP post ID returned). Logs feed into Failure Memory and Outcome Analytics so agents graduate safely through Draft $\rightarrow$ Trained $\rightarrow$ Trusted (and auto-demote if reliability drops).

Visual Screen Co-Pilot & "Show Me Once" Recorder: Event-driven DXcam capture + Windows UIA tree + local SSIM diff (0 idle tokens), transparent click-through PySide6 highlight overlay (animating native windowOpacity under PerMonitorV2 DPI scaling—never QGraphicsOpacityEffect on top-level translucent windows), "Shall I do it for you?" takeover gated by the 4-Tier Risk Policy (falling back to Highlight-Only Guide Mode on elevated/UAC prompts, passwords, OTPs, CAPTCHAs, and UPI PINs/payments), and "Show Me Once" demonstration recording into deterministic .haagent scripts.

Line-by-Line RLM Reader & Spatial Reading Ruler: Stores dense PDFs, OCR outputs, contracts, and logs outside the LLM prompt inside a 1-based line-indexed buffer (line_no, page_or_hwnd, bounding_box, text) within the read-only sandbox; executes Pass 1 zero-token regex/Decimal/FTS5 line jumps followed by Pass 2 overlapping 40–80 line sliding windows (read_lines(start, end)) and drives a transparent PySide6 Reading Ruler highlight bar over the active line.

24-Hour Shadow Mode & 50+ Business Starter Blueprints: Optional 24-hour shadow execution posting side-by-side Telegram preview cards before one-tap [Go Live Now], paired with a lightweight JSON catalog of 50+ Starter Prompt Blueprints and pre-flight document checklists.

3-Layer Zero-Setup Auto-Resolving Skill Engine: Designed to expand agent capabilities dynamically without bloating base installations or introducing external package dependencies at build time, the skill engine operates across three synchronized layers managed by catalog_index.py, skill_resolver.py, and skill_security_gate.py.

Layer 1 (Bundled Core Skills): Provides approximately 30 pre-tested, immutable skill modules located in resources/bundled_skills/. Every bundled skill is strictly vetted under permissive MIT, Apache 2.0, or BSD licensing, guaranteeing out-of-the-box support for fundamental file formats, standard mathematical validations, text manipulations, and common Windows system queries without network access.

Layer 2 (Local Indexed Catalog): Implemented in app/engine/skills/catalog_index.py, this layer maintains a compressed local SQLite catalog indexed via SQLite Full-Text Search (FTS5) and vector similarity (sqlite-vec). Catalog searches match natural language user intent against known capability manifests in under 5 milliseconds with zero LLM token consumption.

Layer 3 (Dynamic Auto-Resolver & Security Gate): When a requested workflow exceeds local capabilities, skill_resolver.py queries curated repositories through the Conductor's egress proxy, validating permissive open-source licenses and translating Unix shell assumptions into cross-platform Windows primitives using pathlib and subprocess_safe.run_safe. Skill definitions are injected into compilation contexts using progressive disclosure capped at under 5,000 tokens. Before disk storage in %LOCALAPPDATA%\HybridAutomator\user_skills\, skill_security_gate.py subjects candidate code to AST syntax verification, banned-pattern filtering via ast_gate.py, and prompt injection scans.

## 3. Speed Engineering & Windows Production Operations

Zero-LLM Hot Paths: Scheduled runs, file watchers, retail barcode checks (<5 ms), comment keyword matching, and ETL pipelines run in pure compiled Python with 0 LLM latency or cost.

Hardware-Accelerated Media: Direct FFmpeg CLI filtergraphs auto-detect Windows GPUs (h264_nvenc $\rightarrow$ h264_qsv $\rightarrow$ h264_amf $\rightarrow$ libx264 fallback) with path-only escape_ffmpeg_path sanitization for 3–8x faster rendering than Python frame piping.

Fast Package Caching: Bundled uv hardlinks wheels from a single local cache so new automations spin up in seconds without bloating the base installer.

SQLite WAL Mode: Write-Ahead Logging with busy_timeout and indexed tables prevents UI freezes during concurrent background runs.

Event-Driven Execution: Zero busy-polling; triggers wake only on filesystem events, cron timers, webhooks, or threshold crossings.

Sleep & Lock-Screen Production Resilience: Active automations engage SetThreadExecutionState(ES_CONTINUOUS | ES_SYSTEM_REQUIRED) to prevent unexpected Windows standby. Session changes register via WTSRegisterSessionNotification to safely freeze sensitive UI interactions when the desktop locks.

Catchup Queue & Power Failure Recovery: Missed schedules caused by sleep, system shutdown, or network drops are persisted to an idempotent SQLite catchup queue with exponential backoff and jitter.

Desktop Input Safety Mutex & Clean Hooks: Low-level input during UI automation is governed by Global\HA_DesktopInputMutex. Human interference is detected via temporary WH_MOUSE_LL and WH_KEYBOARD_LL hooks scoped strictly within the active mutex, immediately calling UnhookWindowsHookEx on release to maintain Antivirus cleanliness.

PerMonitorV2 High-DPI Coordinate Scaling: Screen coordinates normalize across mixed multi-monitor setups using window-relative DPI scaling factors, preventing off-target clicks on scaled displays.

NTFS-Safe Time-Machine Undo & DB Backups: Byte-exact state rollbacks are packaged as files.tar.zst with a strict 50 MB per-file cap. SQLite recovery cleans stale -wal and -shm sidecars before restoring db_state.bak.

Clean Garbage Management & Portable Vault Backup: Background LRU and TTL sweeps evict stale execution artifacts and temporary browser profiles. Cross-SID vault migration is safely performed via password-derived Argon2id + AES-256-GCM encrypted .habackup bundles.

FFmpeg Cross-Dissolve Stream Normalization: Pre-normalize clips (scale, pad, setsar=1, constant fps=30, yuv420p, settb=AVTB) before xfade=transition=dissolve, pair every video xfade with matching acrossfade audio crossfade, and compute transition offsets as sum(prior_durations) - (index * dissolve_duration).

Smart Laptop Battery & Metered-Connection Guard: Zero-token GetSystemPowerStatus and Windows Network List Manager policy that defers heavy local GPU/FFmpeg renders or large model downloads to catchup_queue when battery < 25% or on a metered mobile hotspot while keeping lightweight Telegram alerts active.

### Sub-Second Live Desktop Co-Pilot Fast Path (5 Latency Eliminations & Dual-Speed Execution)

Pre-Warmed Sandboxed Runner Pool (< 15 ms dispatch): Maintain 1 to 2 pre-warmed, Job-Object-sandboxed Python Runner processes idling with sitecustomize.py and core libraries pre-imported over persistent Owner-DACL Named Pipes. Dispatching live actions drops startup latency from ~1,500 ms to under 15 ms while preserving 2s heartbeat / 6s kill watchdog and KILL_ON_JOB_CLOSE isolation.

Full-Duplex Bidirectional Streaming & Act-While-Speaking: Stream DXcam GPU framebuffer deltas (5–15 FPS, sub-5 ms frame-diff so static screens send 0 bytes, TurboJPEG downscale to ~1024px) alongside raw 16 kHz Pipecat audio and local Silero VAD over a single persistent WebSocket to a native real-time multimodal API (Gemini Live API or OpenAI Realtime API) so execution begins while the user finishes speaking.

Vision-First Targeting + Scoped CacheRequest UIA (< 20 ms): Avoid full Windows UIA tree walks during live interactive sessions. Target normalized PerMonitorV2 screen coordinates directly from the live vision stream, invoking Win32 UIA ElementFromPoint with a single-depth CacheRequest only for password/UAC safety checks or semantic locator recording.

Batched Macro-Actions & 20–60 Hz Local Reflex Loop: Emit batched action chains in a single model turn (e.g., click, type, Enter, or mouse drag sequences) to cut cloud round-trips by 3x–5x, backed by a 0-token local DXcam/OpenCV reflex layer (reusing the S28 DualLoopEngine pattern) to wait for spinners, verify clicks, and dismiss predictable popups.

Dual-Speed Execution Modes (Live Co-Pilot vs. Background Autopilot):

Warm-Runner State Isolation & Live-Stream Consent: Between distinct Live Co-Pilot sessions or tenant workspaces, idling pre-warmed Runner processes must either be recycled asynchronously in the background after task completion or have temporary directories, session tokens, and mutable module globals scrubbed so zero state bleeds across runs. Furthermore, before streaming continuous desktop screenshots or microphone audio to external real-time multimodal APIs (such as Gemini Live or OpenAI Realtime), the system requires an explicit opt-in consent notice in the UI and warns operators to pause streaming on sensitive windows (passwords, banking, tax portals, or client PII).

Live Co-Pilot Mode (User Present): Tier 1 (read) and Tier 2 (reversible UI clicks/typing/drawing) execute immediately with zero confirmation pauses. Physical mouse/keyboard movement (< 50 ms via Global\HA_DesktopInputMutex) and double-Esc serve as the instant safety override. Tier 3/4 walls (payments, UPI, UAC/admin prompts, passwords, OTPs, CAPTCHAs, file deletes, external sends) automatically drop from Act Mode to Highlight-Only Guide Mode.

Background Autopilot Mode (Unattended): Retains full SpecCard ambiguity checks, DRY_RUN=1 simulation, and Telegram HMAC approval cards, and silently compiles finished Live Co-Pilot sessions into 0-token .haagent Python scripts for millisecond repeat runs.

Target Latency Budget Analysis (Standard Turn-Based Pipeline vs. Optimized Fast Path):

In the Worker Dispatch stage, a standard turn-based architecture incurs an overhead of approximately 1,500 milliseconds to cold-boot a fresh Python interpreter and load application dependencies. The fast-path architecture maintains pre-warmed, sandboxed worker processes idling over persistent Named Pipes, reducing dispatch latency to under 15 milliseconds.

In the Screen Capture and Encode stage, traditional GDI or desktop duplication pipelines require between 150 and 400 milliseconds to pull full display frames and encode PNG images. The optimized path utilizes DXcam direct GPU framebuffer access paired with C++ frame-difference calculation and TurboJPEG downscaling to approximately 1024 pixels, completing capture and encoding in under 15 milliseconds while omitting static frames entirely.

In the Perception and Targeting stage, full accessibility tree traversals across deep Windows UI hierarchies consume between 800 and 2,500 milliseconds. The live fast path operates vision-first, deriving normalized PerMonitorV2 screen coordinates directly from incoming frames and issuing targeted Win32 ElementFromPoint calls with single-depth CacheRequest scopes only when verifying password fields or recording locators, reducing target resolution to under 20 milliseconds.

In the Model Decision Loop stage, standard turn-based architectures make discrete multi-second round-trip HTTP POST requests to cloud vision models, accumulating 2,000 to 4,500 milliseconds of latency per action step. The fast path maintains a persistent full-duplex WebSocket connection to streaming multimodal endpoints, batching multiple macro-actions into single turns and driving a local 20 to 60 Hz reflex loop to achieve response latencies between 300 and 600 milliseconds.

In the Repeat Task Execution stage, conventional interactive agents replay multi-step desktop workflows by continuously re-evaluating vision models, consuming approximately 120,000 milliseconds and substantial API budgets for routine operations. The Hybrid Automator compiler synthesizes completed sessions into deterministic Tier 1 through Tier 3 .haagent Python scripts, executing subsequent runs in 500 milliseconds to 5 seconds with zero ongoing LLM token consumption.

## 4. Hardened Security Architecture (6 Security Rings, OWASP ASI & SRE SLOs)

The 6 Concentric Security Rings:

Ring 1 (Secrets & Credential Vault): Windows DPAPI and Credential Manager backing for BYOK keys and platform tokens; zero plaintext on disk or in logs. Shannon-entropy regex scanner redacts keys dynamically. 3-tier Autofill Vault isolates web credentials.

Ring 2 (OS Process Containment & Cage Contract): Stage 0 and Wave 1 (S01–S10) enforce containment via Windows Job Objects (CPU/RAM caps, process count limits, and KILL_ON_JOB_CLOSE) combined with ast_gate.py and Runner sitecustomize.py Socket Guard, while Win11 MXC / Win10 AppContainer/LPAC ACL provisioning is applied at Stage C via the Velopack installer post-install hook. Strict Cage Contract confines runners strictly to their assigned package directory and dropzone.

Ring 3 (Network Egress & ScopeGuard): 3-layer fail-closed enforcement: (a) static ast_gate.py blocks raw sockets, ctypes, subprocess, eval, and exec; (b) Runner sitecustomize.py rejects all connections outside 127.0.0.1:<proxy_port> (except whitelisted localhost bridges like TallyPrime localhost:9000); (c) Fail-Closed 127.0.0.1 HTTP/HTTPS Egress Proxy strictly validates allowed outbound destinations against manifest.json and injects DPAPI credentials. Rembg ONNX weights are pre-cached during pack installation before locking egress; packages tagged offline_only receive zero socket access.

Ring 4 (Static Pre-Execution & AST Gate): Pre-flight AST parsing, Ruff linting, and Gitleaks scanning block unsafe patterns (eval, exec, shell=True, socket calls). SHA-256 MCP tool schema pinning protects tool invocation contracts from runtime manipulation.

Ring 5 (IPC & Remote Authentication Integrity): Owner-DACL Named Pipes with single-use Ed25519 permission leases, 15-minute single-use Telegram HMAC nonces, and 256-bit Bearer tokens for local bridging.

Ring 6 (Binary Integrity, Intrusion Shield & Kill-Switch): Authenticode and Azure Trusted Signing, WDSI clearance, Built-In 0-Token Intrusion Shield detecting anomalous token loops or system calls, and instant Global Emergency Stop triggered via Ctrl+Alt+Shift+Esc or /emergency_stop.

OWASP Top 10 for Agentic Applications (2026 ASI01–ASI10) Compliance Architecture:

ASI01 (Prompt Injection - Direct & Indirect): Addressed through strict brain-body architectural separation. The Conductor orchestrates planning while isolated Sandboxed Runners execute code. Intent routing passes through the 3-step rubric router, and all emitted execution logic is verified by ast_gate.py prior to runner dispatch, preventing hostile text prompts from altering underlying execution rules.

ASI02 (Insecure Tool Output Handling): Neutralized through mandatory checks.py assertions and Pydantic v2 SpecCard validation. Outputs generated by external tools, APIs, or system utilities are treated as unverified data, parsed strictly against type-validated schemas, and verified for physical correctness before passing downstream.

ASI03 (Excessive Agency & Unbounded Scope): Mitigated through the 4-tier action risk policy, human-in-the-loop approval modals, and explicit package manifest.json boundaries. Agents are confined to declared filesystem directories, restricted network domains, and fixed execution budgets, preventing unauthorized autonomous expansion of system privileges.

ASI04 (Ecosystem & Supply-Chain Risk): Handled by pinning package dependencies to cryptographic SHA-256 hashes within isolated uv lockfiles. Dynamic libraries are resolved from verified offline wheel caches, and core binaries are signed with Authenticode and Azure Trusted Signing certificates to ensure binary provenance.

ASI05 (Resource Exhaustion & Denial of Service): Prevented by encapsulating execution workers inside Windows Job Objects with strict CPU, memory, and process count ceilings. System-wide usage is governed by a 3-level FinOps quota manager, enforcing hard limits on token expenditure, concurrent subprocesses, and per-task timeouts.

ASI06 (Memory & Context Poisoning): Countered by assigning each agent an isolated data.db database. Cross-run memory retrieval utilizes scoped Reciprocal Rank Fusion combining FTS5 text search and sqlite-vec vector similarity, tagging memory fragments with explicit provenance metadata and time-to-live expiration policies.

ASI07 (Insecure Inter-Agent Communication): Secured by restricting inter-process communication to Owner-DACL Named Pipes on local Windows environments and HMAC-authenticated WebSockets for distributed nodes. Ephemeral Ed25519 permission lease tokens and single-use 15-minute Telegram nonces ensure message integrity and origin authentication.

ASI08 (Cascading Failures & Autonomous Loops): Arrested by the built-in 0-token Intrusion Shield and 6-stage self-recovery engine. The supervisory layer detects repetitive token sequences, cyclical execution patterns, and anomalous failure frequencies, terminating runaway processes via the 6-second watchdog kill-switch.

ASI09 (Confidential Data Exfiltration): Blocked by the fail-closed egress proxy, Windows DPAPI credential isolation, and real-time Shannon-entropy redaction scanners. Runners operate with direct external sockets disabled, ensuring outbound payloads cannot transmit unredacted secrets or credentials across network boundaries.

ASI10 (Lack of Auditability & Traceability): Resolved by recording immutable execution logs to SQLite WAL database tables, generating cryptographic diff receipts for local modifications, and maintaining an append-only security_audit_events register documenting security-relevant state transitions across all rings.

Commercial ML Model Weight License Audit Note: Pre-cached machine learning model weights (such as rembg ONNX segmentation checkpoints, Whisper, Kokoro, and Piper weights) require a rigorous commercial-license audit prior to commercial redistribution in Stage C, even when the underlying Python wrapper library itself carries an MIT or Apache-2.0 license.

Production SRE Service Level Objectives (SLOs):

Conductor Service Availability: $\ge$ 99.9% uptime during active user sessions.

Runner Subprocess Boot Latency: p95 < 1.5 seconds from trigger to first instruction.

Undeclared Network Egress Blocking: 100.0% fail-closed interception of unlisted domains.

Plaintext Secret Leakage Rate: 0.0% in logs, SQLite tables, or bug report bundles.

Checkout Expiry Guard Precision: p99 < 5 ms release of locked stock across retail flows.

Deadlock IPC Watchdog Termination: $\le$ 6.0 seconds hard kill following lost 2s heartbeat.

Undo File & DB Rollback Accuracy: 100.0% byte-exact restoration of snapshots and SQLite state.

4-Tier Action Risk Policy:

Tier 1 (Read-Only): Runs automatically.

Tier 2 (Local File/DB Write): Runs automatically, logged, and protected by Time-Machine Undo snapshots (tar.zst / zip).

Tier 3 (External Action — Post, Email, Message): Requires explicit preview & approval via UI or Telegram until Trusted.

Tier 4 (Financial, Deletion, Irreversible): ALWAYS requires explicit human approval (e.g., UPI QR handoff — never touches bank PINs, CVVs, or OTPs).

Windows Path & Subprocess Safety: Every subprocess call uses subprocess.run([...], shell=False) with PYTHONUTF8=1. Windows paths with spaces or Unicode (e.g., C:\Users\Rahul Sharma\) are strictly supported, and FFmpeg filtergraph file paths escape drive colons cleanly without breaking filter syntax.

Anti-Keylogger / AV Cleanliness: Never install persistent global keyboard hooks (use Win32 RegisterHotKey for shortcuts). Never ship offensive security binaries inside the core installer.

## 5. Just-in-Time Advanced Engines (Wave Activation Roadmap)

To guarantee fast Stage 0 setup and eliminate premature complexity, advanced runtime engines activate just-in-time across designated delivery waves:

Wave 1 (Foundation & Desktop Core): Core Cage Contract, General Compiler & Rubric Router, Telegram Topics Gateway, Generic Media/FFmpeg Animator, 3-Mode Image Studio, Patchright/Camoufox with Fuzzy HAR & Chaos Sandbox, IMAP/Calendar connectors, Windows UIA, Git Worktree isolation, and 0-Token Intrusion Shield.

Wave 2 (High-Throughput Local Scale & Governance): Out-of-Core DuckDB/Polars streaming engine (capped at $\le$50% host RAM with disk spill buffer), Local Kokoro/Piper neural dubbing, 3-Level FinOps Governor, retail <5ms Checkout Guard, 2026-07-28 CIMD MCP + Stateless OAuth Broker (zero embedded client_secret), Scoped Memory (FTS5 + sqlite-vec Reciprocal Rank Fusion with ASI06 provenance and TTL), and Real-Life Sentinels.

Wave 3 (Enterprise Autonomy & Swarm Intelligence): Pack 8 Docker/WSL2 3-Pass Security Auditor, 6-Stage Mid-Run Self-Recovery & App Doctor, 20–60 Hz Gaming Dual-Loop, CEO + HR 4-Tier Caliber Swarm with 1–2 API Multiplexer and 3-Stage QA Gate, dspy.GEPA (dspy==3.4.1+) prompt evolution, and Optional Kaggle / Google Colab compute federation restricted strictly to user-initiated offline batch GPU jobs (never live servers; NvidiaTeslaT4 only, Role A batch failover with 480s busy-safe idle timer & /shutdown, Role B batch fp16 ONNX/GGUF compilation lab), while real-time on-demand GPU bursts utilize AWS EC2 / GCP per-minute GPU instances or hosted BYOK inference APIs.

## 6. Canonical Repository Structure (Single V1 app/ Layout)

hybrid_automator/

├── .agents/                             # Agent specifications & operational instructions

│   ├── rules/                           # Frozen prompt rules, Cage Contracts & governance

│   └── agents/                          # Canonical agent personas, roles & definitions

├── pyproject.toml

├── PROGRESS.md                          # Green-Check status tracker & Frozen Contracts

├── docs/                                # 01–04 master architecture & roadmap docs

│   └── 12_Hybrid_Local_and_24x7_Cloud_Worker_Architecture.md

├── packaging/                           # Packaging scripts and deployment assets

│   └── docker/

│       └── ha-worker/                   # Headless Linux worker container (added at Stage C)

├── locks/                               # Isolated hash-pinned uv lockfiles per domain pack

├── alembic/                             # Alembic migrations for Conductor app.db

├── scripts/                             # Maintenance scripts (e.g., validate_rubrics.py)

├── tools/                               # Founder tools (generate_license.py Ed25519 signer)

├── blockers/                            # Frozen architectural blockers & bug trackers

├── tests/                               # Unit, security/adversarial, Windows-path & scenario tests

└── app/

├── main.py                          # Velopack.App().run() entry point

├── config.py                        # Paths, constants, hardware/GPU detection

├── core/                            # Hardened runtime primitives & trust boundaries

│   ├── subprocess_safe.py           # run_safe() shell=False, UTF-8 & escape_ffmpeg_path

│   ├── db.py                        # Conductor SQLite WAL engine & Alembic bindings

│   ├── data_db.py                   # Per-agent SQLite data.db manager

│   ├── secrets_vault.py             # Windows DPAPI / Credential Manager + Shannon redactor

│   ├── redactor.py                  # Real-time Shannon entropy & regex credential scrubber

│   ├── receipts.py                  # Cryptographic SHA-256 diff receipts & audit logging

│   ├── math_gate.py                 # Decimal math cross-checker & post-run assertion gate

│   ├── ipc_pipe.py                  # Owner-DACL Named Pipe server & Ed25519 lease validator

│   ├── input_mutex.py               # Global\HA_DesktopInputMutex & temporary LL hooks

│   ├── dpi.py                       # PerMonitorV2 high-DPI scaling & coordinate translation

│   ├── power_session.py             # SetThreadExecutionState & WTSRegisterSessionNotification

│   ├── catchup_queue.py             # Persistent SQLite missed-schedule execution recovery

│   ├── bug_bundle.py                # Safe sanitized diagnostic bundle exporter

│   ├── ast_gate.py                  # Pre-execution static AST + banned-pattern gate

│   ├── sandbox_runner.py            # Win11 MXC / AppContainer + Job Objects + watchdog

│   ├── egress_proxy.py              # Fail-closed localhost domain allowlist proxy

│   ├── undo_snapshot.py             # Byte-exact tar.zst local file rewind & DB snapshot

│   ├── risk_policy.py               # Tier 1–4 policy & HITL approval state machine

│   ├── license_guard.py             # Ed25519 offline license.lic verifier + Machine GUID

│   ├── intrusion_shield.py          # 0-token AST loop & anomaly detector

│   └── emergency_stop.py            # Global hotkey & process termination switch

├── engine/                          # Intelligence, compilation & dispatch

│   ├── llm_router.py                # BYOK free-first router (Groq -> Gemini -> OpenRouter -> Ollama)

│   ├── rubric_router.py             # 3-step native prompt rubric router

│   ├── skill_rubrics/               # Modular skill rubrics validated by scripts

│   ├── skills/                      # 3-layer zero-setup dynamic skill resolution engine

│   │   ├── catalog_index.py         # SQLite FTS5 + sqlite-vec skill catalog index

│   │   ├── skill_resolver.py        # Dynamic package resolver & progressive disclosure manager

│   │   └── skill_security_gate.py   # AST license gate & prompt-injection validation

│   ├── compiler.py                  # Prompt Enhancer -> Spec Card -> .haagent package emitter

│   ├── scheduler.py                 # Zero-LLM cron, dropzone watcher, catchup queue

│   └── telegram_gateway.py          # aiogram v3 Topics control + inline HMAC approval nonces

├── packs/                           # Generic modular runtime primitives

│   ├── files_docs/                  # Dropzone, PDF/OCR, Excel, math cross-check

│   │   └── line_reader.py           # 1-based line buffer & RLM spatial reader

│   ├── media_video/                 # FFmpeg GPU, silence cut, Whisper, .ass captions

│   ├── social_growth/               # Social APIs, Comment-to-DM, analytics, growth workflows

│   ├── browser_scraping/            # Patchright/Camoufox, Fuzzy HAR Replay, CAPTCHA

│   ├── comms_crm/                   # IMAP/Gmail, Calendar, webhooks, CRM sync

│   ├── business_ops/                # Windows UIA, TallyPrime XML, Inventory Guard

│   │   ├── screen_copilot.py        # Visual Screen Co-Pilot & Show Me Once recorder

│   ├── screen_copilot/              # Real-time visual co-pilot & streaming bridge

│   │   └── stream_bridge.py         # Sub-second full-duplex live copilot streaming bridge (S12)

│   ├── gaming/                      # Reflex loops, frame telemetry & 20–60 Hz input actions

│   ├── dev_git/                     # Git worktrees, Ruff/pytest auto-fix

│   ├── security_audit/              # Static-first scanners + Docker scope-locked audit

│   └── vision_sentinels/            # 0-LLM sentinels, DXcam/scrcpy/MediaPipe/ONNX loops

├── ui/                              # PySide6 Client Console

│   ├── main_window.py               # Dashboard, Agent Controls, Live Logs, Output Preview

│   ├── settings_dialog.py           # BYOK keys, Telegram setup, License status

│   ├── approval_modal.py            # Dry-run diff & Tier 3/4 approval UI

│   └── copilot_overlay.py           # Click-through translucent highlight overlay

└── commercial/                      # Admin Control Center (FastAPI + Postgres) & Razorpay

Production Windows Packaging Note: Hybrid Automator builds using PyInstaller in --onedir mode bundled with Velopack (vpk pack --mainExe HybridAutomator.exe). velopack.App().run() is executed as the very first instruction in app/main.py to manage seamless zero-elevation background updates.

## 7. Unified SQLite WAL Database Split

To maintain clean process isolation, high concurrent write performance, and portable migration across machines, Hybrid Automator enforces a clean two-database split between system orchestration state and autonomous agent runtime data.

Conductor Core Database (app.db) — Alembic-Managed System State:

Canonical Schema Primary-Key Alignment: In the Alembic migration (001_initial_schema.py), primary keys follow the canonical identifiers defined in Doc 05 Module 0.2 verbatim (agent_id, version_id, run_id, step_id, approval_id, entity_id, provider_name, queue_id, field_key, event_id) rather than a generic id column, ensuring Docs 02 and 05 remain strictly unified when generating SQL migrations and ORM models.

The agents table: Stores registered automation identities and operational status. Columns comprise id (unique primary key), name (human-readable label), domain (business domain pack classification), package_path (local path to the .haagent directory), status (constrained to draft, trained, trusted, or disabled), risk_tier (governing Action Risk Policy classification), and created_at (record creation timestamp).

The runs table: Tracks discrete execution lifecycles. Columns include id (unique run identifier), agent_id (foreign key referencing the agent), trigger_type (identifying cron, dropzone, webhook, manual, or fast-path trigger), status (state lifecycle spanning queued, running, waiting_approval, succeeded, failed, or stopped), started_at (execution start timestamp), finished_at (completion timestamp), duration_ms (elapsed execution duration in milliseconds), error_msg (captured error message if faulted), and receipt_path (filesystem pointer to execution receipt).

The run_steps table: Records granular execution steps within individual runs. Columns contain id (primary key), run_id (foreign key to the parent run), step_index (zero-based order sequence), name (step label or action identifier), status (step execution state), undo_snapshot_path (pointer to byte-exact tar.zst pre-step snapshot), and output_json (structured output or returned metadata).

The approvals table: Manages human-in-the-loop decisions for elevated risk operations. Columns comprise id (primary key), run_id (foreign key to the waiting run), tier (associated Action Risk Tier), nonce (cryptographic 15-minute single-use token), summary_text (plain-language action summary presented to operator), decision (state lifecycle containing pending, approved, or rejected), and decided_at (timestamp of operator decision).

The outcome_metrics table: Records business performance metrics derived from agent execution. Columns include id (primary key), agent_id (foreign key to agent), run_id (foreign key to run), metric_name (recorded metric name), metric_value (numerical value), outlier_ratio (statistical deviation indicator), and recorded_at (timestamp of metric capture).

The agent_versions table: Captures immutable release history for automated packages. Columns contain id (primary key), agent_id (foreign key to agent), version (semantic version string), code_hash (SHA-256 digest of package contents), manifest_json (serialized package manifest configuration), and created_at (version creation timestamp).

The budget_caps table: Enforces LLM financial governor thresholds per agent. Columns comprise id (primary key), agent_id (foreign key to agent), monthly_token_cap (maximum permissible monthly token expenditure), tokens_consumed (cumulative consumed token tally), and cost_mode (governing free-first vs paid model routing).

The provider_quotas table: Tracks real-time API rate limits across upstream LLM providers. Columns include provider (provider identifier such as Groq, Gemini, or OpenRouter), minute_rate_limit (maximum allowable requests per minute), requests_this_minute (current request count in sliding window), and cooldown_until (timestamp indicating rate-limit penalty cooldown).

The catchup_queue table: Guarantees execution delivery for missed scheduled runs following system sleep or power interruptions. Columns contain id (primary key), agent_id (foreign key to agent), missed_scheduled_time (original intended execution timestamp), attempts (retry counter), and status (pending, executing, or discarded).

The autofill_vault table: Maintains web login configurations without storing raw credentials in plaintext. Columns comprise id (primary key), domain (target website domain), username (account username), dpapi_secret_ref (Windows DPAPI encrypted reference to stored password), and totp_secret_ref (DPAPI encrypted reference to two-factor seed).

The security_audit_events table: Provides an append-only audit register for security-relevant occurrences. Columns include id (primary key), agent_id (optional foreign key to associated agent), ring_level (Security Ring level where event surfaced), event_type (security event category), details (structured description of triggered security rule), and timestamp (event occurrence timestamp).

The orchestration_tasks table (Wave 3 Swarm): Tracks distributed multi-agent collaborative tasks. Columns comprise id (primary key), swarm_id (swarm execution grouping identifier), parent_task_id (optional pointer to originating task), assigned_role (specific agent role responsible for task completion), and status (task coordination status).

The orchestration_messages table (Wave 3 Swarm): Logs structured inter-agent messages. Columns include id (primary key), task_id (foreign key to parent orchestration task), from_role (emitting agent role), to_role (target agent role), and payload_json (serialized structured data payload).

The subagent_rosters table (Wave 3 Swarm): Defines active subagent composition within a swarm instance. Columns contain id (primary key), swarm_id (associated swarm group), subagent_name (individual subagent handle), and caliber_tier (assigned competence tier determining model capability).

The subagent_role_metrics table (Wave 3 Swarm): Measures historical performance per swarm role. Columns comprise id (primary key), role (evaluated swarm role identifier), token_cost (cumulative token usage incurred), success_rate (percentage of verified task completions), and avg_duration_ms (average task execution duration in milliseconds).

Per-Agent Portable Database (data.db) — Managed by app/core/data_db.py:

The run_log table: Captures append-only execution log events local to the agent. Columns include id (primary key), timestamp (event timestamp), level (log severity level spanning DEBUG, INFO, WARNING, or ERROR), message (log description), and context_json (structured contextual variables).

The outcome_metrics table: Stores local outcome telemetry specific to package runs. Columns comprise id (primary key), run_id (foreign key to execution run), metric_name (recorded metric name), metric_value (numerical value), and recorded_at (timestamp of metric logging).

The agent_kv table: Provides a persistent key-value store for cross-run agent memory and state retention. Columns contain key (unique string lookup identifier), val_json (serialized JSON state payload), and updated_at (timestamp of latest update).

The processed_files table: Enforces idempotency for dropzone and file processing pipelines. Columns comprise file_hash (SHA-256 cryptographic digest of ingested file), file_path (original source filesystem path), processed_at (timestamp of ingestion completion), and status (processing state indicating success, skipped, or failed).

This canonical split keeps system-wide orchestration inside app.db via Alembic while ensuring every .haagent bundle remains portable with its own isolated data.db managed by app/core/data_db.py.
