# Hybrid Automator V1 — Finalized Master Architecture & Build Blueprint

**Status:** LOCKED FOR DEVELOPMENT (Ready for Day-1 Kickoff)  
**Target OS:** Windows 10/11 Desktop Studio + Headless Linux Cloud Worker (`ha-worker` on AWS/GCP)  
**Orchestration:** Google Antigravity 2.0 (`/swarm`, `/boost`, `/teamwork`, Orchestrator Mode)  

---

## 1. Executive Summary & Competitive Edge

**Hybrid Automator V1** is a universal, local-first + 24/7 cloud automation platform for Windows that combines two modes into one unified engine:

1. **Compiled 0-Token Autopilot (Background & 24/7 Cloud):** Compiles plain-English prompts into portable, verifiable `.haagent` Python packages (`script.py`, `manifest.json`, `checks.py`, `data.db`) that run deterministically in milliseconds to seconds at **0 LLM tokens**—either on Windows or 24/7 on an AWS/GCP Linux container (`ha-worker`) when the user's PC is turned off.
2. **Live Desktop Co-Pilot (Real-Time Voice + Vision Control):** A Windows-native, sub-second real-time desktop co-pilot (matching and surpassing macOS-only live computer-use tools) that watches your screen continuously, draws interactive on-screen guides, talks to you with mid-sentence interruption, and controls any Windows app live (including drawing in Paint, filling forms, or navigating legacy software) with instant `< 50 ms` human override.

**Core Differentiator:** After running or watching a live desktop task once, Hybrid Automator compiles it into a deterministic **0-token `.haagent` script**—so repeated runs execute $10\times$–$100\times$ faster than live vision agents at zero recurring token cost.

---

## 2. System Topology & Hardened Security Cage (OWASP ASI01–ASI10)

The application is split into **four isolated OS processes** so buggy scripts never freeze the UI or touch secrets:

1. **PySide6 Desktop Client Console (`app/ui/`):** Thin UI for prompts, live logs, media preview, Skill Store, Cloud Wizard, and the transparent click-through **Co-Pilot Overlay** (`PerMonitorV2` DPI-aware). Stores **0 API keys** and runs **0 automation scripts**.
2. **Conductor (`app/core/conductor.py`):** Always-on background brain in the user's Windows session (non-Session-0 so UIA/DXcam work cleanly). Owns `app.db` (SQLite WAL), Windows DPAPI vault, Prompt Compiler, Cron/Event Scheduler, Fail-Closed Egress Proxy, and Telegram Topics Gateway.
3. **Sandboxed Runner (`app/core/runner.py`):** Locked inside **Windows Job Objects** (CPU/RAM caps) + **AppContainer / MXC ACLs** + `sitecustomize.py` runtime guards. Communicates over **Owner-DACL Named Pipes** restricted to the logged-in user's SID with single-use Ed25519 leases and a 2-second heartbeat / $\le 6.0\text{s}$ hard-kill watchdog.
4. **Headless Cloud Worker (`packaging/docker/ha-worker/`):** Identical Conductor + Runner + Egress Proxy + Telegram Gateway packaged without GUI for 24/7 AWS/GCP execution.

### Non-Negotiable Security & Reliability Invariants
* **Subprocess & Path Safety:** Every subprocess uses `run_safe([...], shell=False)` with `PYTHONUTF8=1`. Spaces and Unicode paths (e.g., `C:\Users\Rahul Sharma - हिंदी\`) are strictly supported; FFmpeg filter paths use `escape_ffmpeg_path()`.
* **3-Layer Fail-Closed Egress Proxy:** 100% interception of undeclared domains; zero plaintext secrets in logs, SQLite, or redacted bug bundles (Shannon-entropy redactor + DPAPI vault).
* **4-Tier Action Risk Policy:**
  * **Tier 1 (Read-Only):** Auto-runs.
  * **Tier 2 (Local Write / Reversible UI):** Auto-runs, logged, protected by `files.tar.zst` Time-Machine Undo (100% byte-exact rollback).
  * **Tier 3 (External Action — Post, Email, Message):** Requires explicit preview & HMAC-signed Telegram/UI approval until promoted to `Trusted`.
  * **Tier 4 (Financial, Deletion, Admin/UAC, Passwords, OTPs, CAPTCHA, UPI PINs):** **ALWAYS** hard-stops for human approval or UPI QR handoff.
* **Anti-Keylogger / AV Cleanliness:** Use Win32 `RegisterHotKey` for global shortcuts. Low-level `WH_MOUSE_LL` / `WH_KEYBOARD_LL` hooks are scoped strictly inside `Global\HA_DesktopInputMutex` during active UI control and immediately detached via `UnhookWindowsHookEx` on release.

---

## 3. Live Desktop Co-Pilot & Sub-Second Speed Architecture

To guarantee **sub-second live responsiveness** on Windows without compromising safety, Live Co-Pilot Mode eliminates five standard latency bottlenecks:

| Bottleneck | Standard Design | Fast-Path Solution in Hybrid Automator V1 | Target Latency |
| :--- | :--- | :--- | :--- |
| **1. Subprocess Cold Boot** | Spawn fresh Python worker (~1,500 ms) | **Pre-Warmed Runner Pool:** 1–2 idling sandboxed Runners pre-loaded with core imports over persistent Owner-DACL Named Pipes | **$< 15\text{ ms}$** |
| **2. Turn-Based Screenshots** | Speak $\rightarrow$ Whisper $\rightarrow$ Screenshot $\rightarrow$ REST | **Full-Duplex Streaming:** DXcam GPU framebuffer + C++ frame-diff + TurboJPEG ($\sim 1024\text{px}$) + Pipecat 16 kHz audio + Silero VAD over persistent WebSocket (Gemini Live / OpenAI Realtime) | **$< 15\text{ ms}$ capture** |
| **3. Full Windows UIA Crawls** | Walk entire Chrome/Electron tree (500–3,000 ms) | **Vision-First + Scoped `CacheRequest`:** Target normalized `PerMonitorV2` screen coordinates directly; call `ElementFromPoint` only to detect UAC/password fields or record locators | **$< 20\text{ ms}$** |
| **4. 1-Action-Per-Round-Trip** | 1 cloud call per click/type/enter | **Batched Macro-Actions + Local Reflex Loop:** Emit multi-step JSON action chains per tool call; use 20–60 Hz DXcam + local ONNX/OpenCV reflex loop for spinners/popups at 0 LLM tokens | **$\sim 300$–$600\text{ ms}$** |
| **5. Blocking Gates While Watching** | `SpecCard` + `DRY_RUN=1` + Telegram tap | **Dual-Speed Execution:** Live Mode executes Tier 1–2 immediately with `< 50 ms` physical mouse/keyboard override + double-`Esc` hard stop; Tier 3–4 walls still hard-pause | **Instant** |

### Live Co-Pilot Capabilities
* **Floating Top Bar (`RegisterHotKey`):** Seamless switching between live voice (Pipecat + Silero VAD + custom local wake-word) and text input mid-session.
* **Two Live Modes:**
  * **Guide Mode (Zero Mouse Control):** Draws animated circles, arrows, bounding boxes, and dismissible coaching notes on the transparent PySide6 overlay (`windowOpacity`, never `QGraphicsOpacityEffect`).
  * **Act Mode (Live Control):** Launches apps, clicks, types, and drags (e.g., opening Paint and drawing shapes, or generating high-detail art in Python/Pillow and pasting it straight into Paint). Automatically drops to Guide Mode on UAC/admin prompts, passwords, OTPs, CAPTCHAs, or payment screens.
* **Session-to-`.haagent` Compiler ("Show Me Once"):** Converts any completed live session into a deterministic 0-token `.haagent` script for instant future runs.

---

## 4. Universal Compiler, 6-Tier Ladder & 3-Layer Skill Engine

### Prompt-to-Python Compiler
1. **Prompt Enhancer & `SpecCard` (Pydantic v2):** Structures requests, asks `max_length=2` clarifying questions, tags `CostMode`, and locks `PhaseBinding`.
2. **Categorized Rubric Router (`app/engine/rubric_router.py`):** 3-step routing over modular rubrics with zero prompt bloat.
3. **6-Tier Feasibility Ladder (Strict Priority):**
   * **Tier 1:** Local Deterministic Python / CLI / SQL / GPU FFmpeg (`h264_nvenc` $\rightarrow$ `h264_qsv` $\rightarrow$ `h264_amf` $\rightarrow$ `libx264`).
   * **Tier 2:** Official App APIs / SDKs (Shopify, WooCommerce, IG Graph, YouTube, Gmail/Calendar, TallyPrime XML).
   * **Tier 3:** Stateless **MCP v2 (2026-07-28)** + CIMD OAuth 2.1 S256 PKCE + SHA-256 `schema_pin.py` + 4-Path SaaS Connectors.
   * **Tier 4:** Stealth Browser (`curl_cffi` $\rightarrow$ Scrapling $\rightarrow$ Patchright/Camoufox + Fuzzy HAR Replay + Chaos Sandbox).
   * **Tier 5:** Windows UI Automation (`pywinauto` / `uiautomation`).
   * **Tier 6:** Direct Screen / Touch Vision (`DXcam` / `scrcpy` / `MediaPipe` / `RapidOCR` / `ONNX`).
4. **On-Demand `uv` Isolation:** Reads PEP 723 dependencies against isolated hash-pinned `locks/*.lock` files into `%LOCALAPPDATA%\HybridAutomator\cache\uv\`.
5. **Pre-Flight & Maturity:** `DRY_RUN=1` + 24-Hour Shadow Mode + `checks.py` proof-of-work (`Draft` $\rightarrow$ `Trained` $\rightarrow$ `Trusted`).

### 3-Layer Zero-Setup Skill Engine & Skill Store
* **Layer 1 (Day-1 Bundled):** ~30 vetted Grade-A meta-skills in `resources/bundled_skills/`.
* **Layer 2 (Local Catalog Mirror):** Daily backend mirror of Grade-A/B MIT/Apache/BSD skills from `skillsdirectory.com` shipped as compressed `skill_catalog.db.zst` (SQLite FTS5 + `sqlite-vec`, `< 5 ms` lookup, 0 API calls per click, zero embedded commercial API keys).
* **Layer 3 (1-Click Skill Store UI):** Users browse and click **[Add Skill]** in PySide6; `skill_security_gate.py` runs `ast_gate.py` + injection pattern grading (`Grade A–F`) before caching into `%LOCALAPPDATA%\HybridAutomator\user_skills\`.

---

## 5. Hybrid Local + 24/7 Cloud Worker (`ha-worker`)

* **Manifest Routing:** Every `.haagent` declares `"execution_target": "any" | "windows_only"`.
  * **Cloud-Ready (~85%):** APIs, headless Patchright scraping, order tracking, Telegram bots, scheduled reports, lead hunting, cloud-folder watchers.
  * **Windows-Only (~15%):** Local Win32/WPF apps (TallyPrime on `C:\`), Live Desktop Co-Pilot, PC games.
* **Single-Owner Execution Lease:** `lease_owner` + `lease_expires_at` + `cloud_nodes` in `app.db` guarantee PC and Cloud never run the same job twice.
* **Encrypted Sync:** `.habackup` (Argon2id + AES-256-GCM) transfers credentials safely across machine SIDs; logs and `data.db` auto-sync when the PC wakes up.
* **GPU Burst Policy:** Real-time GPU bursts use AWS EC2 / GCP per-minute GPU instances or BYOK APIs. **Kaggle / Google Colab** is strictly restricted to user-initiated **offline batch GPU jobs** (PII-scrubbed, 480s busy-safe idle timer, `/shutdown`).

---

## 6. Master 30-Scenario Delivery Roadmap (Zero Hardcoded Bots)

Every scenario compiles dynamically through the shared general compiler and unlocks reusable packs in `app/packs/`. Each scenario requires **Solo 3x + Combo 3x + Real-PC Founder Green Check** before advancing.

* **Stage 0 (`S00` — Core Harness & Fast-Path Cage):** `run_safe`, SQLite WAL, DPAPI vault, AST Gate, Job Object sandbox, Pre-Warmed Runner Pool, Fail-Closed Egress Proxy, Time-Machine Undo, BYOK LLM Router, Telegram Topics Gateway, Prompt Compiler, Thin PySide6 Console.
* **Wave 1 — Commercial MVP Core (`S01`–`S10` $\rightarrow$ Unlocks Commercial Launch):**
  * `S01` Client E-Commerce Gifting Proof (Prompt A: AI Product Studio + Custom-Duration GPU FFmpeg Video + Auto-Lister; Prompt B: Concurrent Order & Delivery Tracker).
  * `S02` Invoice, Receipt & Accounting Reconciler (`Decimal` math gate + TallyPrime XML + Undo).
  * `S03` Raw Footage to Published Video Pipeline (16:9 + 9:16 MediaPipe crop + Whisper `.ass` captions).
  * `S04` Instagram Growth & YouTube Operator (Outlier guard, Comment-to-DM dedup, +24h A/B swap).
  * `S05` Competitor "War Room" Monitor (4-Tier fetcher, Fuzzy HAR Replay, Chaos Sandbox, SSIM Visual Radar).
  * `S06` Overnight "Pre-Work" Morning Prepper (0-LLM Event Bus, IMAP IDLE, Battery Guard, Catchup Queue).
  * `S07` Signal-Driven B2B Lead Hunter (Tier 3 HMAC batch gate + `< 100 ms` reply auto-stop).
  * `S08` Legacy UIA Operator + **Live Desktop Co-Pilot Core** (`DXcam`, `PerMonitorV2`, `copilot_overlay.py`, `Global\HA_DesktopInputMutex` `< 50 ms` yield, UIPI/UAC Guide-Mode fallback, `Win+L` lock pause).
  * `S09` Self-Healing Codebase & Bug-Fixer (Isolated Git Worktree + Aider + Ruff/pytest + Telegram diff).
  * `S10` Active PC Threat Containment (0-Token Intrusion Shield, Event ID 4625, 1-Click Redacted Bug Bundle, Local Skill Grader) + **Wave 1 Full E2E 3x**.
* **Stage C — Commercial Launch (`v1.0.0-wave1-commercial`):** Ed25519 offline `license.lic` + Machine GUID binding (Zero-Hostage policy), PyInstaller `--onedir` + Velopack + AppContainer ACLs + Azure Trusted Signing, FastAPI + PostgreSQL Admin Control Center + Razorpay webhooks (3-Way Data Separation), `ha-worker` Docker + 3-Mode Cloud Wizard, 50+ Starter Blueprints & 24-Hour Shadow Mode.
* **Wave 2 — Agency, Growth, Data & Live Voice (`S11`–`S19` $\rightarrow$ `v1.5.0-wave2`):**
  * `S11` Out-of-Core DuckDB/Polars Pipeline ($\le 50\%$ RAM/disk cap) | `S12` Podcast Dubbing + **Full-Duplex Live Voice Co-Pilot (Pipecat + Silero VAD + WebSocket Streaming)** | `S13` Dynamic Ad Variant Studio | `S14` Paid Ads Lab + 3-Level FinOps Hard-Stop | `S15` Self-Healing SEO Engine | `S16` Continuous Visual QA Tester | `S17` Dynamic Pricing + `< 5 ms` Retail Barcode Expiry Guard | `S18` Support Triage + Stateless MCP v2 + Scoped FTS5/`sqlite-vec` RRF Memory | `S19` Subscription & Cloud Bill-Slasher.
* **Wave 3 — Enterprise, Legal, Ops & Swarms (`S20`–`S30` $\rightarrow$ `v2.0.0-wave3`):**
  * `S20` Contract Review & Line-by-Line RLM Reading Ruler | `S21` Pack 8 Docker/WSL2 3-Pass Security Auditor | `S22` Tax Prep & 3-Tier Autofill Vault | `S23` Shipment & Customs Resolver (IMAP IDLE `< 1s`) | `S24` Clinic Scheduling & 0-LLM Urgent Symptom Guard | `S25` Academic Literature & Study Pipeline | `S26` Off-Market Deal Sniper & ROI Underwriter | `S27` IT Onboarding + 6-Stage Recovery + App Doctor + `.habackup` | `S28` 20–60 Hz Gameplay & Unreal/3D DualLoop | `S29` RFP Sniper + CEO/HR 4-Tier Caliber Swarm + `dspy.GEPA` + Batch GPU | `S30` Travel Disruption & Gov Renewal + **All 30 Scenarios E2E 3x**.
* **15 Bonus Workflows:** Automatically unlocked with zero new engine code once `S01`–`S30` pass.

---

## 7. Antigravity 2.0 Execution Rules & Tomorrow's Day-1 Kickoff

To ensure Antigravity 2.0 executes strictly without silent rule truncation or `/swarm` file collisions:
1. **Rule Hygiene:** Keep `GEMINI.md` at repo root (`always_on`) and modular `.agents/rules/*.md` one level deep, strictly `< 24,000 bytes` each, using `snake_case` YAML frontmatter (`trigger: always_on | glob | model_decision | manual`).
2. **Disjoint File Ownership:** During `/swarm`, each worker owns only its assigned pack + test files; `PROGRESS.md` and `locks/*.lock` are exclusively owned by the Coordinator.
3. **Blocker Protocol:** If any error persists across 2 consecutive attempts, halt immediately and write `blockers/BLOCKER_<STAGE>_<slug>.md` without weakening security or test tolerances.
4. **Hardening Mode:** Use `/boost` for security-critical modules (`S00` Cage, `S08` Input Mutex/Overlay, `S10` Intrusion Shield, `S18` MCP/Memory, `S21` Pack 8).

### Tomorrow's Exact Day-1 Sequence (Phase 0 $\rightarrow$ Stage 0)
1. Initialize `C:\Projects\hybrid_automator\` with `.gitignore`, `PROGRESS.md`, `GEMINI.md`, `.agents/rules/*.md`, and `.agents/skills/*/SKILL.md`.
2. Run **Stage 0 (`feat/s00-core-harness`)** in Antigravity: build `app/core/` (including `subprocess_safe.py`, `secrets_vault.py`, `ast_gate.py`, `egress_proxy.py`, `time_machine.py`, `prewarmed_runner.py`, and `conductor.py`).
3. Pass `pytest tests/integration/stage0/test_stage0_hello_security_e2e.py -v` **3x** + Founder PC sign-off.
4. Immediately unlock **`S01` (Client Gifting Proof)**—or pull **`S08` + `S12` Live Desktop Co-Pilot** forward right after `S01` if you want real-time voice-and-vision desktop control live first.