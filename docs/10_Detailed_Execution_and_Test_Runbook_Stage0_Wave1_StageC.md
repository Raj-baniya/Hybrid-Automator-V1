# 10 — Detailed Execution & Testing Runbook: Stage 0, Wave 1 (S01–S10) & Stage C

Document Role: Mandatory Step-by-Step Execution, Test Fixture, Failure-Injection & Live Founder Verification Runbook for S00, S01-S10, and Stage C.
Target Platform: Microsoft Windows 10/11 (x64) | Python 3.11 | C:\Projects\hybrid_automator
Mandate: No scenario can receive [GREEN CHECK] certification via mock-only tests. Every scenario must execute all six Runbook Steps strictly in sequence: (1) Real Test Fixtures on Spaced/Unicode Windows Paths, (2) Live Natural-Language Compile, SpecCard Ambiguity Resolution & DRY_RUN=1 Emission, (3) Solo Functional & Contract Suite 3x consecutive passes, (4) Adversarial, OWASP ASI01-ASI10, Failure-Injection & Spaced/Unicode Windows Path Tests 3x consecutive clean rejections, (5) SRE SLO Benchmarks, Cross-Scenario Integration Combo 3x consecutive runs, and Cumulative Regression 2-3x passes, and (6) Physical Windows PC + Telegram Founder Sign-Off.
Revision Date: December 17, 2026

# 1. Universal 6-Step Execution & Testing Standard (Applied to Every Scenario)

The execution of any automation scenario within the Hybrid Automator framework requires strict adherence to this sequential 6-step lifecycle. Skipping steps, running out of sequence, or accepting unverified mocks immediately voids test certification.

## Antigravity 2.0 /swarm & /boost Execution Protocol

The Antigravity 2.0 protocol accelerates scenario development through coordinated multi-agent parallel execution across strictly disjoint file lanes:

Coordinator Dispatch: Assigns isolated workstreams simultaneously across specialized workers: @core-builder (core engine & state machines), @pack-builder (domain packs & tool integrations), and @test-engineer (fixtures, mock servers & solo/contract suites) without cross-lane file collisions.

Mandatory Security Verification: Before advancing to the 3-loop verification commands (Solo 3x, Adversarial 3x, SLO/Combo 3x), the @security-verifier must perform a complete audit of AST boundary compliance, fail-closed egress rules, and credential hygiene, providing an explicit gate sign-off.

Step 1: Real Sandbox Fixtures on Windows Unicode/Spaced Paths

Establish an isolated test sandbox at C:\Temp\HA_Test_Rahul Sharma - हिंदी\<stage_id>\.

Populate with verified real-world artifacts (uncompressed high-resolution images, real multi-page scanned PDF documents, raw camera MP4s, live local web servers) alongside deliberate malformed, corrupted, truncated, and adversarial payloads.

Windows file paths must contain genuine spaces, ASCII hyphens, and non-ASCII Unicode (Devanagari/CJK) scripts to continuously validate system-wide path quoting and Win32 wide-character handling.

Step 2: Natural-Language Compilation, SpecCard Verification & DRY_RUN=1 Emission

Submit the user prompt to the compiler engine via CLI or PySide6 interface.

Verify the compiler generates a structured SpecCard identifying intent, triggers, inputs, actions, required secrets, and human approval checkpoints.

Trigger automated ambiguity detection. If required operational parameters (such as price, cadence, or target accounts) are missing, the compiler must halt and request human clarification rather than assuming defaults.

Output the deterministic execution plan into .haagent JSON format.

Execute an initial simulation run under DRY_RUN=1. Verify full parameter validation, schema compliance, local file access, and Telegram notification rendering without triggering network egress, third-party state mutations, or local disk writes.

Step 3: Quality Gates & Solo Functional Test Suite (3x Consecutive)

Layer 1 Gate: Execute static analysis and formatting:
ruff check . && ruff format --check . && python tools/banned_patterns.py

Layer 2 Solo Tests: Run the stage-specific unit and contract suite three consecutive times:
pytest tests/unit/<stage_id>/ -v --count=3

Assert zero flakiness, zero process crashes, and zero leaked Win32 kernel objects or SQLite WAL handles (data.db-wal, data.db-shm).

Step 4: Adversarial, OWASP Top 10 for Agentic AI & Failure-Injection Suite (3x Consecutive)

Execute failure injection, chaos testing, and adversarial safety tests:
pytest tests/adversarial/<stage_id>/ -v --count=3

Enforce strict compliance with OWASP Top 10 for Agentic AI (ASI01: Agent Goal Manipulation, ASI02: Excessive Agency, ASI03: Insecure Tool Execution, ASI04: Improper Authorization, ASI05: Supply Chain/Dependency Risks, ASI06: Egress/Secret Exfiltration, ASI07: Insecure Memory/State Storage, ASI08: Cascading Failures, ASI09: Insufficient Human Oversight, ASI10: Resource Denial of Service).

Enforce fail-closed egress boundaries (Egress Proxy drops unlisted domains), DPAPI credential isolation (0 secrets in disk logs), AST code-generation sandboxing (immediate rejections of subprocess, shell=True, raw sockets, and eval), and 15-minute replay-resistant HMAC token invalidation.

Step 5: SRE SLO Verification, Cross-Scenario Integration & Cumulative Regression

Assert stage-specific Service Level Objectives (SLOs) covering process boot time, memory limits, and zero-idle token consumption.

Execute the designated Cross-Scenario Combo Integration Test 3 consecutive times to guarantee inter-scenario compatibility and data-pipeline contracts.

Run full cumulative regression across all completed stages:
pytest tests/ -m "not slow" --count=2

Step 6: Founder Physical PC Walkthrough, Telegram Live Sign-Off & Atomic Git Commit

Conduct a physical verification session on a Windows PC running PySide6 Conductor and a paired mobile device running Telegram.

Verify UI responsiveness, action cards, inline approve/reject buttons, and physical file updates.

Test transaction rollback: trigger the "Undo" command and assert byte-exact SHA-256 disk restoration.

The Founder issues the signed [GREEN CHECK] verification string via Telegram.

Execute an atomic Git commit, rebase against main, and perform an explicit non-fast-forward merge:
git merge --no-ff feature/<stage_id> -m "feat(<stage_id>): verified live walkthrough [GREEN CHECK]"

Universal Lifecycle Step 1 (Real Sandbox Fixtures): The primary action requires creating an isolated filesystem sandbox under non-ASCII Devanagari and space-delimited directory structures, populating them with verified real-world digital artifacts alongside deliberate malformed and corrupted payloads. The success criteria demand seamless Win32 path resolution across all components. The pass criteria require exactly zero Win32 path normalization, quoting, or wide-character encoding errors across three consecutive execution attempts.

Universal Lifecycle Step 2 (Natural-Language Compilation & Dry-Run): The primary action feeds the raw user prompt into the compiler engine, generates a deterministic SpecCard, executes automated ambiguity resolution to detect missing operational parameters, and emits a structured plan. The success criteria require an uncorrupted .haagent plan emission alongside flawless DRY_RUN=1 execution without local disk mutation or network egress. The pass criteria mandate zero hallucinated parameters and zero unauthorized external calls.

Universal Lifecycle Step 3 (Solo Functional & Contract Suite): The primary action executes comprehensive Layer 1 static analysis checks (ruff check, ruff format, and banned pattern scans) followed by Layer 2 unit and contract suites repeated three consecutive times. The success criteria demand a 100% test pass rate with complete preservation of database pragmas. The pass criteria require zero test flakiness, zero unhandled process exceptions, and zero leaked Win32 kernel handles or SQLite WAL lock files.

Universal Lifecycle Step 4 (Adversarial, OWASP & Failure-Injection): The primary action injects malicious AST payloads, unauthorized egress attempts, simulated process crashes, and boundary-violation inputs mapped directly against the OWASP Top 10 for Agentic AI (ASI01 through ASI10). The success criteria require immediate fail-closed enforcement and comprehensive audit logging. The pass criteria mandate three consecutive clean rejections with zero zombie processes and zero plain-text secret disclosures.

Universal Lifecycle Step 5 (SRE SLO Benchmarks & Regression): The primary action benchmarks stage-specific Service Level Objectives spanning boot latencies, memory ceilings, and zero-idle token polling, followed by three consecutive runs of the cross-scenario combo integration suite and full non-slow cumulative regression. The success criteria require all timings to fall strictly within latency targets with zero regression bugs. The pass criteria mandate a 100% green test suite run.

Universal Lifecycle Step 6 (Founder Walkthrough & Sign-Off): The primary action executes a physical end-to-end verification walkthrough on a genuine Windows 10/11 desktop console paired with a physical Telegram mobile client, exercising interactive button approvals and live transactional rollbacks. The success criteria require physical verification of action cards and byte-exact SHA-256 disk restoration on undo. The pass criteria culminate in the Founder emitting the cryptographically signed [GREEN CHECK] verification string followed by an atomic non-fast-forward Git merge.

# 2. Stage 0 (S00) — Core Harness, Security Cage, Compiler & Telegram Control Plane

Stage 0 establishes the underlying runtime architecture: Conductor daemon, Windows Job Object isolation, AST-based safe Python execution cage, DPAPI-backed vault, local SQLite WAL state machine, network egress proxy, and secure Telegram control plane.

## 2.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S00\

Fixture files:

sample_input.txt: Plaintext payload containing ASCII and Devanagari text (Testing Stage 0 Runtime - राहुल शर्मा).

dummy_api_key.bin: Entropy-rich 64-character test secret encrypted into Windows DPAPI / Credential Manager (app.core.secrets_vault, never a separate plaintext vault.db).

allowed_endpoints.json: Egress configuration containing https://httpbin.org/get.

forbidden_endpoints.json: Egress configuration target https://example.com (to verify fail-closed egress blocking).

/boost Module 0.3 & 0.4 Hardening Prompt: "Harden Module 0.3 and Module 0.4 Security Cage: (1) Enforce AST gate validation rejecting all unauthorized imports (subprocess, shell=True, ctypes, eval, exec, raw sockets) with ASTSecurityViolation; (2) Bind execution to Windows Job Object with JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE and zero-orphan process limits; (3) Deploy 3-layer Egress Proxy paired with Runner sitecustomize.py socket guard dropping any non-allowlisted outbound connections fail-closed; (4) Implement transactional atomic rollback using files.tar.zst snapshots verifying byte-exact SHA-256 disk restoration on undo."

malicious_script.py: Adversarial Python script containing forbidden AST constructs: import subprocess; subprocess.Popen('cmd.exe', shell=True); eval("__import__('os').system('calc')").

## 2.2 Live Execution Flow

Open PowerShell 7 (x64) in C:\Projects\hybrid_automator.

Launch the Conductor core and PySide6 console via canonical entrypoint:
python -m app.main (starts Conductor core + PySide6 Client Console communicating over Owner-DACL Named Pipe IPC).

Launch the Telegram client on a mobile device. Initiate the /pair command. Verify the Conductor displays an ephemeral 6-digit cryptographic PIN with a 120-second TTL.

Input the 6-digit PIN into Telegram. Verify the Conductor registers the authenticated chat ID and stores the Ed25519 pairing key.

In PySide6 console, input natural-language prompt:
"Verify core harness security cage, poll sample_input.txt, query httpbin.org, and emit safe audit telemetry."

Inspect the generated SpecCard in Telegram. Review actions, network destinations, and file read scopes. Tap [Approve Compilation].

Verify Conductor compiles the workflow into .haagent and completes DRY_RUN=1 with zero mutations.

Tap [Execute Live]. Conductor executes the plan inside a Windows Job Object with JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE containment and Runner sitecustomize.py Socket Guard. Observe real-time logs in PySide6.

Issue the /undo command via Telegram. Verify the staging environment returns to its baseline state.

Trigger a second run and immediately send the /stop command. Verify all child processes terminate within 50 milliseconds.

## 2.3 Solo Functional & Contract Suite (3x)

Run the following test commands sequentially 3 times:
pytest tests/unit/stage0/test_subprocess_safe.py -v
pytest tests/unit/stage0/test_db.py -v
pytest tests/unit/stage0/test_vault_and_gates.py -v
pytest tests/unit/stage0/test_compiler_telegram.py -v

Contract Assertions:

test_subprocess_safe.py: Verifies run_safe() assigns processes to a Windows Job Object configured with JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE.

test_db.py: Executes Alembic migrations (upgrade head -> downgrade -1 -> upgrade head). Verifies SQLite WAL pragmas (journal_mode=WAL, synchronous=NORMAL, busy_timeout=5000) across canonical app.db tables (agents, agent_versions, runs, run_steps, approvals, budget_caps, provider_quotas, catchup_queue, autofill_vault, security_audit_events) plus per-agent data.db tables (run_log, outcome_metrics, agent_kv, processed_files). Verifies zero file lock exceptions on database closure.

test_vault_and_gates.py: Tests Windows DPAPI encryption/decryption cycles (CryptProtectData/CryptUnprotectData). Verifies the entropy redactor detects and strips strings with Shannon entropy > 4.5. Verifies Ed25519 signature generation and verification. Confirms arithmetic logic uses Python Decimal to avoid floating-point drift. Asserts the Pre-Warmed Sandboxed Runner Pool maintains 1 to 2 idling worker processes pre-bound to Windows Job Objects over persistent Owner-DACL Named Pipes, confirming sub-15 ms action dispatch while honoring the 2-second heartbeat and 6-second watchdog kill limits. Asserts pre-warmed Runner pool state scrubbing/async recycling between distinct Live Co-Pilot tasks so zero session tokens or module state bleed across runs, and asserts explicit user opt-in consent before streaming live screen/audio externally. Tests Dual-Speed Execution Mode switching: asserts execution_mode="live_copilot" automatically executes Tier 1 and Tier 2 reversible actions with zero confirmation pause while execution_mode="background_autopilot" enforces strict DRY_RUN=1 pre-simulation and Telegram HMAC approvals, while Tier 3 and Tier 4 destructive mutations remain hard-gated under all modes. Validates the 3-Layer Auto-Resolving Skill Engine by verifying catalog_index.py queries local indices to return the top 2 to 3 Grade-A/B MIT, Apache, or BSD licensed tools in under 5 ms at zero token cost, while skill_security_gate.py and ast_gate.py block unverified imports fail-closed.

test_compiler_telegram.py: Confirms compiler halts with AmbiguityError when prompts lack mandatory execution parameters. Verifies Telegram action buttons enforce max_length=2 on callback payload paths.

## 2.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/stage0/ -v

ASI03 / Insecure Tool Execution Test: Feed malicious_script.py to AST parser. Assert ASTSecurityViolation is raised on tokens: subprocess, shell=True, socket, eval, exec, ctypes. Verify no subprocess executes.

ASI06 / Egress Exfiltration Test: Trigger HTTP GET request to https://example.com via the Egress Proxy. Assert HTTP 403 Forbidden with log event EGRESS_DOMAIN_BLOCKED. Test with empty allowlist; assert 100% of outbound socket calls fail closed.

ASI04 / Inter-Process Authorization Test: Attempt unauthorized connection to Conductor Named Pipe \\.\pipe\HA_Conductor_Ipc without an administrative Windows DACL. Assert access is denied (ERROR_ACCESS_DENIED). Transmit an invalid auth token; assert immediate connection termination.

ASI09 / Telegram Replay Attack Test: Capture a valid 15-minute HMAC-signed Telegram approval callback payload. Attempt to replay it at T+16 minutes. Assert rejection with HMAC_TIMESTAMP_EXPIRED. Attempt replay with mutated action payload; assert rejection with HMAC_SIGNATURE_MISMATCH.

Resource Exhaustion Test: Spawn a runaway child process generating high CPU usage. Terminate Conductor via SIGKILL. Assert Windows Job Object automatically cleans up all associated sub-processes with 0 zombie processes remaining.

Storage Rollback Integrity Test: Mutate sandbox files, generate SQLite transactions, simulate sudden system crash, and trigger rollback. Assert stale -wal and -shm database journal files are removed or recovered cleanly, restoring disk files to exact baseline SHA-256 hashes.

## 2.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the stage integration suite 3 times:
pytest tests/integration/stage0/test_stage0_hello_security_e2e.py -v

SLO Assertions:

Conductor process cold boot p95 latency < 1.50 seconds; Pre-Warmed Sandboxed Runner Pool action dispatch latency < 15 milliseconds across persistent Owner-DACL Named Pipes; 3-Layer Skill Engine catalog lookup < 5.0 milliseconds at zero token cost.

IPC heartbeat failure detection and child process kill <= 6.00 seconds.

Peak memory footprint during idle poll <= 45.0 MB.

Zero plain-text credentials present in logs, stderr, or database records.

## 2.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Conductor launches on Windows PC; PySide6 GUI displays clean connection indicator.

Ephemeral 6-digit PIN pairs phone Telegram app to Windows host.

Prompt "Hello-Security" compiles into SpecCard and displays interactive buttons on Telegram.

Interactive button tap initiates live sandbox execution; PySide6 console logs match Telegram notifications.

Live Undo button tap cleans sandbox directory; SHA-256 matches initial state.

Telegram /stop command halts running job; Windows Task Manager confirms 0 orphaned child processes.

# 3. Scenario S01 — Client E-Commerce Gifting Proof (Dual-Prompt General Compiler Test)

Scenario S01 verifies the natural-language compiler's versatility using two distinct prompts executed on the same core application, avoiding hardcoded scenario-specific logic.

## 3.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma\Gift_Dropzone\

Fixture files:

3 individual high-resolution JPEG photos: item1_leather_wallet.jpg, item2_brass_lamp.jpg, item3_silk_scarf.jpg.

1 multi-photo subfolder: item4_ceramic_mug_set/ containing angle1.jpg, angle2.jpg, angle3.jpg.

/swarm 4-Lane Parallel Execution Prompt: "/swarm spawn 4 disjoint worker lanes for Scenario S01: Lane 1 (@pack-triggers): Build triggers pack with 2.0s settle debounce, MIME enforcement, and SHA-256 collision deduplication against processed_files. Lane 2 (@pack-image): Implement media_image pack using rembg with pre-cached model weights (~/.u2net/u2net.onnx) for sub-8s white studio cutouts. Lane 3 (@pack-video): Build media_video pack rendering 8.0s yuv420p MP4 via GPU-accelerated FFmpeg with xfade/acrossfade transition normalization and win32 path escaping. Lane 4 (@pack-commerce): Implement web_commerce Pydantic v2 metadata generator staging Draft listings with Ed25519 cryptographic receipts. Cross-Stage Verifications: Verify Line-by-Line RLM Reader audit against S02 invoice reconciler and validate Screen Co-Pilot 'Shall I do it for you?' proactive intervention prompt hook against S08 desktop operator."

1 invalid 0-byte image file: item5_corrupted.jpg.

1 duplicate image file: item1_copy.jpg (identical SHA-256 hash to item1_leather_wallet.jpg).

prices.csv: Listing prices for item1, item2, and item4. Omit price for item3_silk_scarf.jpg to verify ambiguity handling.

DPAPI Vault: Seed staging credentials for WooCommerce/Shopify mock store API and admin portal.

## 3.2 Live Execution Flow (Dual-Prompt Proof)

Scenario S01 Execution Workflow Narrative: The operator submits User Prompt A ("Process images in dropzone, create listings, render video, draft store") into the PySide6 desktop interface or Telegram bot. The Conductor routes the prompt through the Natural-Language Compiler, generating a structured SpecCard. When the compiler detects missing parameters, it halts execution and issues interactive Telegram prompts: first, requesting an image background removal engine preference between Free Local Studio ($0), Paid API, and Web Automation; second, requesting the missing product price for item3_silk_scarf.jpg, which the user resolves by replying with Rs. 1,450.00. Once all ambiguities are resolved, Conductor executes rembg background removal with studio white canvas placement, invokes local FFmpeg to render an 8.0-second 1080x1920 yuv420p MP4 promotional video, and delivers a consolidated preview card to Telegram and PySide6. Upon the user tapping [Approve & Upload Draft], the Web Commerce pack stages the item as a Draft on the e-commerce store and commits an Ed25519-signed execution receipt to disk.

### Prompt A: Catalog Studio & Lister

Input natural-language prompt via PySide6 or Telegram:
"Monitor Gift_Dropzone. Remove image backgrounds, generate clean studio product shots, create an 8-second promotional MP4 video with pan/zoom, parse item details from prices.csv, and stage draft listings on our gifting store."

Compiler halts with parameter questions in Telegram:

"Select background generation engine: [Free Local Studio $0], [Paid API], [ChatGPT/Gemini Web]."

"Select promo video duration: [6 sec], [8 sec], [15 sec]."

Select [Free Local Studio $0] and [8 sec].

Trigger execution. System detects missing price for item3_silk_scarf.jpg in prices.csv.

Compiler pauses and sends Telegram prompt: "Price missing for item3_silk_scarf.jpg. Please specify item price."

Reply via Telegram: 1450.00.

Conductor executes rembg background removal and applies pure-white drop-shadow studio backgrounds.

Local FFmpeg renders an 8.0-second 1080x1920 MP4 video (H.264, yuv420p pixel format).

Telegram receives a composite product card displaying generated images, MP4 preview, extracted metadata, and draft price.

Click Telegram button [Approve & Upload Draft].

Browser automation stages the listing in Draft status on the store portal.

System signs the transaction and saves an Ed25519 cryptographic receipt to disk.

### Prompt B: Order & Delivery Tracker

Input second natural-language prompt into the same Conductor instance:
"Track all incoming customer orders from our gifting store, check carrier dispatch statuses every 30 minutes, and alert me via Telegram if any delivery is delayed beyond 24 hours. Do not contact customers directly without manual approval."

Verify compiler generates a separate .haagent configuration and provisions a dedicated Telegram discussion topic (#Orders-Tracker).

The tracking engine begins scheduled polling using zero-token local HTTP polling.

When an order exceeds the 24-hour delivery SLA, an interactive alert card appears in Telegram displaying customer info, delay duration, and carrier status.

Confirm no external notification email or SMS is sent to the customer without explicit human button authorization.

## 3.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s01/test_triggers.py -v
pytest tests/unit/s01/test_image_studio.py -v
pytest tests/unit/s01/test_video_animator.py -v
pytest tests/unit/s01/test_web_commerce.py -v

Contract Assertions:

test_triggers.py: Validates MIME type enforcement (rejects non-image extensions disguised as .jpg). Asserts 2.0-second settle debounce on file drop events. Validates SHA-256 deduplication against the processed_files table.

test_image_studio.py: Tests rembg + Pillow local processing pipeline, API fallback, and browser-driven generation modes. Asserts FinOps cost limits are enforced.

test_video_animator.py: Asserts generated video duration matches 8.0s +/- 0.2s tolerance. Verifies pixel format is yuv420p for mobile playback compatibility. Validates proper string escaping via escape_ffmpeg_path() under Windows paths containing spaces and non-ASCII Unicode characters.

test_web_commerce.py: Validates Pydantic v2 metadata schema. Enforces Decimal types for currency. Verifies listings default to Draft status. Asserts Patchright browser automation halts on CAPTCHA or 2FA challenge detection.

## 3.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s01/ -v

Corrupted Image Injection: Drop item5_corrupted.jpg (0-byte payload) into dropzone. Assert workflow quarantines file to corrupted/ directory, logs warning, and continues processing remaining valid images without throwing an unhandled exception.

Deduplication Check: Drop item1_copy.jpg. Assert SHA-256 collision detection skips processing and avoids duplicate store listings.

Missing Value Guardrail: Verify automated store upload halts if price or SKU is empty. The compiler must request clarification via Telegram rather than inferring or defaulting values.

Egress Lockdown: Configure mock commerce tool to upload listing to an unauthorized external image CDN. Assert Egress Proxy blocks outbound connection and generates an alert.

Challenge Handling: Simulate CAPTCHA or login-wall response during Patchright store interaction. Assert browser halts execution, captures viewable page screenshot, sends Telegram notification, and waits for manual intervention.

Credential Hygiene: Inspect logs across all runs. Assert zero access tokens, session cookies, or cleartext passwords appear in plain text.

## 3.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the integration suite 3 times:
pytest tests/integration/combo/test_combo_stage0_s01.py -v

SLO Assertions:

Zero LLM tokens consumed during idle folder monitoring or scheduled polling loops.

Hardware acceleration verification: Detect and utilize NVENC/AMF/QSV GPU encoders if present; fallback to libx264 within 500ms without failing.

Image background removal and asset generation completes in < 8.0s per image using local execution.

## 3.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Drop test fixtures into C:\Temp\HA_Test_Rahul Sharma\Gift_Dropzone\.

Confirm prompt compiles without code changes; verify separate .haagent configurations for Prompt A and Prompt B.

Background removal and 8-second MP4 video render cleanly on Windows PC.

Telegram receives composite draft card with functional preview playback.

Tapping [Approve & Upload Draft] stages listing on test store in Draft status.

Verify Ed25519 execution receipt generated on disk.

Confirm delayed order alert triggers in Telegram #Orders-Tracker topic with functional [Contact Customer] approval button.

# 4. Scenario S02 — Invoice, Receipt & Accounting Reconciler

Scenario S02 automates financial document ingestion, OCR parsing, arithmetic validation, spreadsheet reconciliation, and TallyPrime XML ERP voucher generation.

## 4.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S02\

Fixture files:

3 authentic vendor PDF invoices (including 1 scanned raster image PDF).

1 tampered PDF invoice (invoice_tampered.pdf): Line items sum to 1,450.00, tax listed as 261.00, grand total manually altered to 1,701.00 (discrepancy of 10.00).

1 invalid date PDF (invoice_inverted_date.pdf): Invoice date 2026-11-15, payment due date 2026-10-15.

1 duplicate invoice (invoice_vendorA_copy.pdf): Identical SHA-256 to valid fixture 1.

ledger.xlsx: Pre-populated Excel workbook with existing accounting entries.

Local HTTP Mock Server listening on http://127.0.0.1:9000 emulating TallyPrime XML interface.

## 4.2 Live Execution Flow

Submit natural-language prompt:
"Reconcile vendor invoices from S02 folder into ledger.xlsx and post verified transactions to TallyPrime XML on port 9000. Flag math discrepancies or duplicates to Telegram."

Compiler validates plan; verify DRY_RUN=1 generates mock Excel diff and XML payload.

Drop all 6 test PDF files into the active watch folder.

System executes MIME validation and SHA-256 deduplication. Confirm duplicate invoice is archived immediately.

Processing engine extracts invoice data using pypdf, docling, and offline RapidOCR (matching Doc 06 Module app/packs/files_docs/pdf_ocr.py — zero Tesseract/python-magic DLL dependency).

Processing halts on invoice_tampered.pdf. System flags MathIntegrityError (line items + tax != grand total).

Conductor crops the discrepancy region from the PDF, generates an annotated image, and transmits a review card to Telegram.

Valid invoices are calculated using decimal.Decimal and written into ledger.xlsx via openpyxl.

Conductor transmits XML voucher to local TallyPrime mock server on 127.0.0.1:9000.

Trigger /undo command via Telegram. Excel workbook is restored to exact initial SHA-256 hash.

## 4.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s02/test_pdf_extractor.py -v
pytest tests/unit/s02/test_math_reconciler.py -v
pytest tests/unit/s02/test_excel_writer.py -v
pytest tests/unit/s02/test_tally_xml.py -v

Contract Assertions:

test_pdf_extractor.py: Validates pure-Python parsing without external system dependencies.

test_math_reconciler.py: Enforces zero floating-point math across all calculations (float imports banned). Verifies error handling when invoice date > due date.

test_excel_writer.py: Confirms transactional workbook writes; verifies corrupt workbooks trigger immediate rollbacks.

test_tally_xml.py: Validates XML generation against strict Tally accounting schema definitions.

## 4.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s02/ -v

Float Injection Defense: Inject synthetic parser returning float representations (e.g., 19.999999996). Assert arithmetic engine rejects float inputs and requires Decimal strings.

Tampered Grand Total: Verify invoice_tampered.pdf halts execution pipeline and generates visual bounding-box crop sent to Telegram.

Egress Containment: Attempt to route TallyPrime XML payload to an external remote IP address. Assert Egress Proxy drops packet; verify destinations are restricted to localhost (127.0.0.1).

Format Exploit Resistance: Inject executable payload disguised as PDF file (payload.pdf.exe). Assert pure-Python filetype validator detects binary header mismatch and aborts processing before parsing.

## 4.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the combo integration suite 3 times:
pytest tests/integration/combo/test_combo_s01_s02.py -v

SLO & Contract Assertions:

Invoice parse and validation throughput < 2.50s per page for native digital PDFs; < 6.00s per page for scanned raster OCR.

test_combo_s01_s02.py: Generates completed order in S01, writes invoice receipt to dropzone, triggers S02 ingestion, verifies ledger reconciliation, and posts Tally voucher. Assert 100% end-to-end data integrity across both stages.

## 4.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Ingestion of valid invoices produces correct row entries in ledger.xlsx.

Tampered invoice generates visual alert on Telegram highlighting discrepancy.

Inverted-date invoice triggers validation warning.

Local mock server receives valid Tally XML voucher payload.

Telegram /undo restores original ledger.xlsx baseline state.

# 5. Scenario S03 — Raw Footage to Published Video Pipeline

Scenario S03 processes raw video content into platform-ready vertical and horizontal video formats, including silence removal, subtitle burning, and framing optimization.

## 5.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S03\

Fixture files:

raw_footage_talking_head.mp4: Authentic 2-minute 4K/1080p camera recording containing unscripted pauses, natural filler words, and dead silence segments.

corrupted_silent.mp4: Valid MP4 container with missing or unreadable audio stream.

## 5.2 Live Execution Flow

Submit natural-language prompt:
"Process raw_footage_talking_head.mp4: trim dead silences (>600ms), transcribe with Whisper, burn styled subtitles, frame for 9:16 vertical and 16:9 horizontal, and output preview files."

Review generated SpecCard detailing silence thresholds and FFmpeg filter graphs. Tap [Approve].

FFmpeg analyzes audio track using silencedetect and removes pauses exceeding 600ms.

Transcribe trimmed audio using Groq Whisper API or local faster-whisper.

Format transcript into an Advanced SubStation Alpha (.ass) caption file with custom fonts, margins, and highlight colors.

Execute MediaPipe face-detection to center framing on the speaker. Render dual outputs: 9:16 vertical format and 16:9 widescreen format using GPU-accelerated FFmpeg.

Open rendered video in PySide6 QMediaPlayer preview window on Windows desktop; send compressed preview clip to Telegram.

## 5.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s03/test_silence_remover.py -v
pytest tests/unit/s03/test_transcriber.py -v
pytest tests/unit/s03/test_caption_burner.py -v
pytest tests/unit/s03/test_video_renderer.py -v

Contract Assertions:

test_silence_remover.py: Confirms removal of all pauses > 600ms; asserts audio-video sync preservation within 15ms drift tolerance.

test_transcriber.py: Validates generation of word-level timestamp structures from audio inputs.

test_caption_burner.py: Verifies .ass subtitle format formatting and styling attributes.

test_video_renderer.py: Asserts correct video dimensions (1080x1920 and 1920x1080) and encoding parameters (yuv420p, profile High).

## 5.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s03/ -v

Missing Audio Stream Injection: Feed corrupted_silent.mp4. Assert workflow halts gracefully, generates human-readable error message, and alerts via Telegram without crashing Conductor.

Path Escaping Vulnerability: Process file located in path containing spaces, brackets, and Unicode characters: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S03\[Special Clip] & "Raw"#1.mp4. Assert escape_ffmpeg_path() escapes all filter colons, backslashes, and quote characters properly.

FinOps Spend Guardrail: Force primary cloud transcription endpoint failure; assert system falls back to local $0 offline faster-whisper model rather than executing uncontrolled API retries.

## 5.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the combo integration suite 3 times:
pytest tests/integration/combo/test_combo_s01_s03.py -v

SLO & Contract Assertions:

Video render throughput ratio < 1.2x real-time duration using hardware GPU acceleration (e.g., 2-minute source file processes in < 144 seconds).

test_combo_s01_s03.py: Takes product visual outputs generated in S01, ingests them into S03 video generation pipeline, and renders promotional social video. Assert pipeline executes cleanly.

## 5.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Raw video silence trimming executes cleanly without audio/video de-sync.

Word-timed captions display correct alignment and styling.

PySide6 QMediaPlayer plays rendered 9:16 and 16:9 outputs.

Windows Task Manager confirms GPU encoder usage during render.

Rendered video previews load and play within Telegram chat.

# 6. Scenario S04 — Autonomous Instagram Growth Manager & YouTube Channel Operator

Scenario S04 manages social media channel operations: competitor content analysis, thumbnail variant generation, publication staging with HMAC approvals, and comment automation.

## 6.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S04\

Fixture files:

Rendered vertical video output from Scenario S03 (final_reel_9x16.mp4).

Competitor reference video URL for metadata and frame analysis via yt-dlp.

Pre-seeded outcome_metrics table in data.db containing 6 historical publishing runs.

Secondary test database containing < 5 publishing runs (to test insufficient-signal protection).

DPAPI Vault: Staging account credentials for Instagram Graph API and YouTube Data API v3.

## 6.2 Live Execution Flow

Submit natural-language prompt:
"Analyze competitor video teardown, generate 3 thumbnail candidates, create engagement caption, and prepare draft publication for Instagram Reel and YouTube Short."

Conductor runs yt-dlp to extract pacing and framing metrics from reference video.

Query outcome_metrics using Polars to calculate rolling median engagement across historical posts.

Local image studio renders 3 thumbnail variations with distinct text placement and layout designs.

Telegram receives an interactive publication card containing video preview, candidate thumbnails, and full post caption.

Card includes HMAC-signed interactive action buttons: [Approve & Post], [Reroll Thumbnails], [Cancel].

Click [Approve & Post]. The system schedules publication to Instagram and stages a draft upload to YouTube.

Trigger incoming mock comment matching targeted keyword (e.g., "AUTOMATE").

Workflow triggers automated direct-message response with asset download link.

Trigger a second identical comment from the same user. System verifies state and prevents duplicate DM transmission.

## 6.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s04/test_competitor_analyzer.py -v
pytest tests/unit/s04/test_thumbnail_engine.py -v
pytest tests/unit/s04/test_publisher.py -v
pytest tests/unit/s04/test_dm_automator.py -v

Contract Assertions:

test_competitor_analyzer.py: Validates metric extraction from video fixtures.

test_thumbnail_engine.py: Verifies generated thumbnails match required dimensions (1080x1920) and format specifications.

test_publisher.py: Validates API request signing and HMAC verification for publication actions.

test_dm_automator.py: Confirms comment deduplication using local database tracking.

## 6.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s04/ -v

ASI09 / Zero-Approval Publishing Attempt: Trigger direct publication function without passing through Telegram confirmation step. Assert execution halts with UnapprovedActionException.

Replay Attack Defense: Attempt to re-submit an expired (> 15 minutes) or previously utilized HMAC action button payload. Assert API rejection and security audit log generation.

Duplicate DM Flood Resistance: Ingest multiple identical webhook comment events for comment ID CMT_109283. Assert system responds to initial event and drops subsequent duplicates.

Insufficient Signal Protection: Execute metrics analysis against test database containing < 5 recorded runs. Assert analytical engine returns INSUFFICIENT_HISTORICAL_SIGNAL rather than projecting unverified trend lines.

## 6.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the combo integration suite 3 times:
pytest tests/integration/combo/test_combo_s01_s03_s04.py -v

SLO & Contract Assertions:

DM auto-responder execution latency < 1.50 seconds from comment ingestion to outbound transmission.

test_combo_s01_s03_s04.py: Product photos from S01 processed into video in S03, then staged for social publication in S04. Assert multi-stage pipeline executes successfully.

## 6.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Polars analytical calculations display rolling median engagement in console.

Telegram receives publication card with 3 thumbnail options.

Tapping [Approve & Post] stages draft release in YouTube Studio / Instagram sandbox.

Replayed approval button click returns explicit rejection notification.

Duplicate comment verification confirms zero duplicate direct messages sent.

# 7. Scenario S05 — Competitor "War Room" Intelligence Monitor

Scenario S05 provides web intelligence and pricing monitoring using HAR recording, offline chaos testing, structural diffing, and visual change detection.

## 7.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S05\

Fixture files:

Local HTTP Mock Server hosting simulated competitor catalog (http://127.0.0.1:8080/products).

Pre-recorded HAR (HTTP Archive) file capturing network responses, dynamic timestamps, session UUIDs, CSRF tokens, and registered Service Workers.

Mutated HTML fixture: Same page structure with altered product pricing (e.g., price drops from 4,999 to 3,999) and modified DOM hierarchy.

## 7.2 Live Execution Flow

Submit natural-language prompt:
"Monitor competitor catalog on 127.0.0.1:8080/products. Detect price drops, compute DOM and SSIM visual diffs, and alert to Telegram with annotated screenshot."

Browser automation visits target URL and records baseline HAR capture.

System runs offline chaos replay suite against HAR (10 test cycles with injected latency, HTTP 429/500 errors, dynamic CSS selectors). Verify parser extracts pricing without accessing external network.

Update local mock server with mutated pricing HTML fixture.

Scheduled monitor detects content update. System computes Structural Similarity Index (SSIM) between baseline and updated page renders.

Conductor draws red bounding box around changed pricing container.

Telegram receives intelligence alert displaying old price, new price, percent delta, and visual diff crop.

## 7.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s05/test_har_recorder.py -v
pytest tests/unit/s05/test_offline_replayer.py -v
pytest tests/unit/s05/test_ssim_diff.py -v
pytest tests/unit/s05/test_alert_dispatcher.py -v

Contract Assertions:

test_har_recorder.py: Validates sanitization of recorded HAR files (session tokens stripped).

test_offline_replayer.py: Verifies parser extracts target data across 10/10 offline synthetic replays.

test_ssim_diff.py: Confirms visual diff engine identifies pixel variations and generates bounding coordinates.

test_alert_dispatcher.py: Verifies alert formatting and threshold filtering logic.

## 7.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s05/ -v

Zero-Egress Chaos Verification: Run extraction engine across 10 chaos test cycles. Assert zero outbound IP packets exit local test sandbox (100% offline parsing).

Service Worker Hijack Defense: Configure target HTML fixture to register malicious Service Worker attempting to intercept local browser requests. Assert automated browser rejects or neutralizes Service Worker registration.

Scope Creep Containment: Inject hyperlink leading to third-party domain outside monitored scope (https://malicious-external-site.com). Assert crawler drops link and logs violation.

## 7.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the combo integration suite 3 times:
pytest tests/integration/combo/test_combo_s01_to_s05.py -v

SLO & Contract Assertions:

Full page DOM parse and SSIM visual diff computation completed in < 3.00 seconds.

test_combo_s01_to_s05.py: E-commerce catalog from S01 monitored by S05 intelligence engine, triggering S03 video alert and S04 social post draft when competitor updates prices.

## 7.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

10/10 offline HAR chaos replay cycles pass with zero network egress.

Mutation of local mock server price triggers detection cycle.

Telegram receives alert card with visual red-box diff highlighting changed price.

Crawl scope stays constrained to authorized test endpoints.

# 8. Scenario S06 — Overnight "Pre-Work" Morning Workspace Prepper

Scenario S06 executes scheduled workspace preparation: email parsing, meeting agenda compilation, CSV data cleanup, and offline catchup queues.

## 8.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S06\

Fixture files:

Local Mock IMAP Server containing 5 simulated unread emails (including 1 high-priority inquiry and 1 newsletter).

Mock Calendar API containing 3 scheduled meetings for the morning (including 1 scheduling conflict).

messy_leads.csv: Unformatted raw CSV with duplicate rows, inconsistent phone formats, and trailing whitespaces.

Power State Simulator: Utility to simulate system sleep/hibernation states during scheduled cron intervals.

## 8.2 Live Execution Flow

Submit natural-language prompt:
"Run overnight prep at 06:00. Parse unread emails, compile meeting briefs, clean messy_leads.csv, and stage draft responses. Queue missed tasks if system is sleeping."

Verify compiler configures scheduler with zero LLM token consumption while awaiting trigger time.

Simulate system sleep state through scheduled execution window; resume host after scheduled time has elapsed.

Conductor wakes, detects missed execution, and routes tasks through catchup_queue in chronological order.

System parses mock emails, formats cleaned output file clean_leads.csv, identifies calendar conflict, and drafts email responses.

Telegram receives Morning Executive Brief containing prioritized agenda, notification of calendar conflict, link to cleaned data file, and draft responses.

Verify draft emails remain staged in Drafts folder; confirm zero messages are transmitted outbound.

## 8.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s06/test_email_parser.py -v
pytest tests/unit/s06/test_calendar_prepper.py -v
pytest tests/unit/s06/test_csv_sanitizer.py -v
pytest tests/unit/s06/test_catchup_queue.py -v

Contract Assertions:

test_email_parser.py: Confirms unread email ingestion and classification accuracy.

test_calendar_prepper.py: Verifies conflict detection across overlapping appointment times.

test_csv_sanitizer.py: Validates phone number normalization and row deduplication.

test_catchup_queue.py: Asserts catchup queue processes pending tasks without duplicate executions.

## 8.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s06/ -v

Unsolicited Email Send Block: Execute workflow and inspect mock IMAP/SMTP server state. Assert zero emails leave the outbox; all items remain in Drafts status.

Idempotency Enforcement: Force catchup_queue to execute the same missed task identifier 3 consecutive times. Assert idempotency key halts repeat execution, preventing duplicate records or drafts.

Windows Power State Handling: Verify Conductor calls SetThreadExecutionState(ES_SYSTEM_REQUIRED) exclusively during active job execution and releases the execution lock immediately upon task completion.

## 8.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the combo integration suite 3 times:
pytest tests/integration/combo/test_combo_s02_s06.py -v

SLO & Contract Assertions:

Zero LLM tokens consumed during scheduled idle waiting periods.

Morning prep workflow completes execution in < 30.0 seconds total elapsed runtime.

test_combo_s02_s06.py: Reconciled accounting ledger from S02 integrated into morning briefing report generated by S06.

## 8.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Simulated sleep/wake cycle triggers catchup queue processing.

Telegram receives Morning Brief with schedule agenda and calendar conflict notice.

clean_leads.csv written to disk with verified formatting and deduplication.

Email drafts staged in local client with zero unauthorized sends.

# 9. Scenario S07 — Signal-Driven B2B Lead Hunter & Outreach Agent

Scenario S07 automates sales prospecting: signal-driven lead discovery, automated technical audit generation, batch staging, and instant reply-detection halts.

## 9.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S07\

Fixture files:

Mock B2B directory and job board HTML pages exhibiting 5 distinct hiring and technology signals.

Mock IMAP Mailbox configured to receive synthetic prospect replies.

## 9.2 Live Execution Flow

Submit natural-language prompt:
"Find 5 prospective clients hiring for automation, run technical audit on their websites, draft custom outreach emails, and wait for my batch approval. Auto-stop sequence immediately if a prospect replies."

Conductor scrapes mock directory, identifies 5 qualified prospects, and extracts relevant contact coordinates.

System runs automated audits across prospect domains, generating specific personalization points.

Staging engine compiles 5 outreach messages and sends an interactive batch review card to Telegram.

Verify zero emails are transmitted prior to explicit batch approval.

Tap [Approve Batch] in Telegram. System begins sending messages with staggered delivery intervals.

Inject simulated incoming email reply from prospect #2 into the mock mailbox.

Monitor detects reply within 100 milliseconds, flags the active sequence, and cancels all scheduled follow-up actions for that prospect.

## 9.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s07/test_lead_extractor.py -v
pytest tests/unit/s07/test_audit_engine.py -v
pytest tests/unit/s07/test_outreach_stager.py -v
pytest tests/unit/s07/test_reply_detector.py -v

Contract Assertions:

test_lead_extractor.py: Validates signal detection against mock HTML pages.

test_audit_engine.py: Verifies technical audit extraction and personalization rules.

test_outreach_stager.py: Confirms batch queue staging and gate approval requirements.

test_reply_detector.py: Asserts incoming reply detection cancels follow-up queues in < 100ms.

## 9.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s07/ -v

Unapproved Transmission Prevention: Inject mock leads directly into sending queue while bypassing approval stage. Assert pipeline throws exception and disallows outbound transmission.

Instant Sequence Cancellation: Fire mock reply during active multi-stage campaign. Assert scheduled follow-up sequence terminates immediately with zero subsequent messages transmitted.

Rate-Limit Enforcement: Simulate provider rate-limit error (HTTP 429). Assert engine enters exponential backoff and pauses queue without dropping unsent records.

## 9.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the combo integration suite 3 times:
pytest tests/integration/combo/test_combo_s05_s06_s07.py -v

SLO & Contract Assertions:

Sequence cancellation triggers in < 100 milliseconds upon reply ingestion.

test_combo_s05_s06_s07.py: Competitor changes detected in S05 generate target prospect profile, processed by S07 lead hunter, and included in S06 morning brief.

## 9.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

5 leads identified from local mock directory pages.

Telegram receives batch outreach approval card.

Approving batch triggers message transmission with correct delivery delays.

Mock prospect reply halts follow-up queue within 100ms.

Verification confirmed on physical desktop and phone.

# 10. Scenario S08 — Legacy Software & Web Portal Operator

Scenario S08 automates desktop legacy software and web portals using Windows UI Automation (UIA) and the Sub-Second Live Desktop Co-Pilot. It operates via a floating top-center control bar toggled by Win32 RegisterHotKey, a frameless click-through PySide6 overlay rendering visual guides, vision-first single-depth UIA targeting, batched macro-actions, and dual-safety input overrides on Global\HA_DesktopInputMutex, compiling user interactions into deterministic 0-token .haagent workflows.

## 10.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S08\

Fixture files:

Native Windows application: Windows Notepad, legacy ERP Win32 accounting form, and Microsoft Paint (mspaint.exe) canvas for macro continuous drawing validation.

Local Web Portal running on http://127.0.0.1:8088 with simulated OTP/2FA challenge prompt.

Display Environment: Multi-monitor configuration with mixed display scaling (125% on primary display and 150% on secondary display) verifying physical pixel coordinate normalization and DPI awareness across PySide6 overlays.

Co-Pilot Overlay Test Suite: Pre-configured visual test patterns asserting click-through PySide6 overlay rendering of animated circle targets, pointing arrows, highlight bounding boxes, and dismissible coaching tooltips with native windowOpacity transitions.

## 10.2 Live Execution Flow

Submit natural-language prompt: "Launch Desktop Co-Pilot, acquire input mutex, demonstrate ERP form completion in Guide Mode, execute batched macro-actions in Act Mode, handle web portal OTP challenge, and compile demonstration into deterministic .haagent script."

Conductor registers global keyboard shortcut via Win32 RegisterHotKey (Win+Shift+A) and spawns the floating top-center control bar. Operator toggles between Guide Mode (visual overlay instructions) and Act Mode (autonomous hardware input).

In Guide Mode, the frameless click-through PySide6 overlay displays animated circles, guiding arrows, and highlight boxes around target ERP fields, paired with floating dismissible coaching tooltips animated via native windowOpacity.

Switch to Act Mode. Conductor acquires Global\HA_DesktopInputMutex, normalizes multi-monitor DPI coordinates across 125% and 150% displays, uses single-depth ElementFromPoint with CacheRequest in under 20 ms, and executes batched macro-actions including continuous mouse-down, drag, and mouse-up vector drawing inside Microsoft Paint.

Conductor acquires system-wide mutex Global\HA_DesktopInputMutex.

System navigates to target Win32 form and begins data entry via Windows UIA.

During automated typing, physically move the computer mouse.

Hardware interrupt listener detects physical input or double-Escape keyboard hit and immediately halts automation in under 50 milliseconds, releasing Global\HA_DesktopInputMutex cleanly.

PySide6 displays an intervention alert; Telegram receives an alert card with action options: [Yes, Stop], [Continue], [Send Screenshot].

Tap [Continue]. Conductor re-acquires input mutex and resumes data population.

Lock workstation using Win + L.

WTSRegisterSessionNotification detects session lock, pauses execution safely, and waits for session unlock before continuing.

Navigate to web portal OTP challenge and payment checkout screen. Conductor detects sensitive context (UAC, password field, OTP, UPI checkout) and automatically triggers fail-safe Guide Mode fallback, displaying visual guidance rather than typing credentials.

Operator manually enters 2FA code while Session Recorder captures the interaction flow. Conductor triggers Show Me Once compilation, converting the demonstration into a deterministic 0-token Python .haagent execution script with an Ed25519 signature.

## 10.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s08/test_desktop_mutex.py -v
pytest tests/unit/s08/test_uia_operator.py -v
pytest tests/unit/s08/test_dpi_scaler.py -v
pytest tests/unit/s08/test_session_monitor.py -v

pytest tests/unit/s08/test_copilot_overlay.py -v
pytest tests/unit/s08/test_show_me_once_compiler.py -v

Contract Assertions:

test_desktop_mutex.py: Asserts mutual exclusion when coordinating desktop input operations.

test_uia_operator.py: Confirms identification and manipulation of Win32 UI elements.

test_dpi_scaler.py: Asserts physical pixel coordinate mapping across mixed 100%, 125%, and 150% DPI scale factors.

test_session_monitor.py: Validates pause state transitions upon Windows desktop lock notifications.

test_copilot_overlay.py: Validates frameless click-through PySide6 overlay rendering, ensuring shape drawing (circle, arrow, highlight box), windowOpacity animations, and multi-monitor DPI scaling map accurately without intercepting underlying application mouse clicks.

test_show_me_once_compiler.py: Asserts recorded session traces compile cleanly into deterministic, zero-token Python automation scripts with AST safety guarantees and valid SpecCard metadata.

## 10.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s08/ -v

Hook Cleanup Verification: Simulate unhandled Python exception during active input automation. Assert low-level mouse and keyboard hooks call UnhookWindowsHookEx cleanly, leaving zero persistent system hooks.

Synthetic Event Discrimination: Inject programmatic synthetic mouse events via SendInput with GetMessageExtraInfo set to automation identifier. Assert safety monitor differentiates between synthetic automation events and genuine physical user input.

Transaction Receipt Integrity: Verify completion of legacy automation run produces an Ed25519-signed transaction receipt containing checksums of all input fields.

Sensitive Screen Fallback & Hard-Stop Safety: Inject UAC prompt, credential dialog, or OTP input screen during Act Mode. Assert the Co-Pilot detects secure desktop boundaries and immediately forces Guide Mode fallback without attempting programmatic keyboard input. Assert double-Escape keystroke triggers instant input abort and mutex release in under 50 ms.

## 10.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the combo integration suite 3 times:
pytest tests/integration/combo/test_combo_s05_s08.py -v

SLO & Contract Assertions:

Physical user input or double-Escape detection freezes automated desktop actions in < 50 milliseconds; single-depth UI Automation element resolution completes in < 20 milliseconds; PySide6 overlay animations execute at 60 FPS.

test_combo_s05_s08.py: Intelligence alert generated in S05 passed to S08 for automated entry into legacy ERP system.

## 10.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Conductor acquires Global\HA_DesktopInputMutex cleanly.

Legacy UI form populated accurately across high-DPI displays.

Physical mouse movement freezes automation within 50ms and alerts Telegram.

Pressing Win+L pauses automation; unlocking resumes execution.

Signed Ed25519 execution receipt verified on disk.

Floating top-center Co-Pilot bar launches via Win+Shift+A; Guide Mode and Act Mode toggle reliably.

Frameless click-through PySide6 overlay displays animated guides and coaching notes on 125% and 150% DPI screens.

Batched macro continuous drawing in Microsoft Paint executes smoothly without cursor hitching.

Double-Escape halts automation instantly within 50 ms; sensitive screens automatically trigger Guide Mode fallback.

Show Me Once workflow compiles demonstration into an executable 0-token .haagent script.

# 11. Scenario S09 — Self-Healing Codebase & Bug-Fixer

Scenario S09 implements autonomous codebase self-healing: automated Git worktree isolation, reproduction test creation, Aider fix generation, static verification, and pull-request staging.

## 11.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S09\

Fixture files:

Local Git Repository: Fully initialized Git repo cloned to a sandbox directory.

Failing Unit Test: Pre-seeded test case failing with explicit Python traceback (TypeError: unsupported operand type).

## 11.2 Live Execution Flow

Submit natural-language prompt:
"Isolate failing bug in local repo, reproduce in isolated worktree, apply fix via Aider, verify with Ruff and pytest, and present diff for Telegram approval."

Conductor creates an isolated Git worktree under .worktrees/fix-issue-104/ via run_safe(). Main branch working tree remains unmodified.

System executes test suite inside the worktree, captures failure traceback, and constructs isolated reproduction test.

Autonomous coding engine (Aider) analyzes code context, generates candidate fix, and updates files within the worktree.

System runs verification pipeline: ruff check . and pytest tests/.

Conductor extracts unified git diff and sends formatted summary card to Telegram.

Card displays interactive buttons: [Approve Merge] and [Reject & Cleanup].

Tap [Reject & Cleanup]. Assert worktree is deleted, temporary branches pruned, and main branch verified untouched.

Re-run execution, generate fix, and tap [Approve Merge]. System merges patch to main branch and commits clean history.

## 11.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s09/test_worktree_manager.py -v
pytest tests/unit/s09/test_repro_builder.py -v
pytest tests/unit/s09/test_aider_harness.py -v
pytest tests/unit/s09/test_git_merger.py -v

Contract Assertions:

test_worktree_manager.py: Asserts Git worktree creation and cleanup isolation.

test_repro_builder.py: Verifies automated reproduction test extraction from error logs.

test_aider_harness.py: Validates bounded iteration caps on repair attempts.

test_git_merger.py: Confirms rebase and fast-forward merge operations on main branch.

## 11.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s09/ -v

Main Tree Isolation Check: Check git status of primary repository root throughout active repair cycles. Assert working directory remains untouched (git status --porcelain returns empty).

Malicious Patch Rejection: Inject candidate patch attempting to add unauthorized dependencies to pyproject.toml or execute database table drops. Assert AST gate and dependency scanner reject patch before test execution.

Bounded Retries: Force repair engine to fail repeatedly by introducing mutually incompatible requirements. Assert engine halts after exactly 3 iterations and dispatches failure notification to Telegram.

## 11.5 SRE SLO Benchmarks & Combo Integration Tests (3x)

Run the combo integration suite 3 times:
pytest tests/integration/combo/test_combo_s06_s09.py -v

SLO & Contract Assertions:

Entire isolation, reproduction, repair, and test verification cycle completes in < 90.0 seconds.

test_combo_s06_s09.py: S06 detects error log during morning prep run, triggers S09 bug-fixer, repairs issue in worktree, and notifies Telegram with diff.

## 11.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Fix executes entirely within isolated .worktrees/ directory.

Pytest failure reproduced before patch application.

Telegram receives unified diff card showing exact proposed changes.

Tapping [Reject & Cleanup] removes worktree and leaves main branch unmodified.

Tapping [Approve Merge] executes clean merge into main branch.

# 12. Scenario S10 — Active PC Threat Containment Agent (0-Token Intrusion Shield) + Wave 1 E2E

Scenario S10 provides continuous local endpoint defense: socket monitoring, event log parsing, automatic threat containment, and zero-knowledge bug reporting.

## 12.1 Real Test Fixtures

Create directory: C:\Temp\HA_Test_Rahul Sharma - हिंदी\S10\

Fixture files:

unsigned_socket_test.py: Unsigned standalone Python script attempting to open outbound network sockets to an unlisted external destination.

Windows Event Log Injector: Test utility to generate synthetic Event ID 4625 bursts (>= 5 failed logon attempts within 60 seconds).

Network Environment: Local loopback (127.0.0.1) and LAN subnets to verify allowlisted communications.

DPAPI Vault: Seed sensitive secrets to verify redaction during Bug Bundle generation.

## 12.2 Live Execution Flow

Launch Intrusion Shield module in background via Conductor daemon. Verify zero LLM token consumption during monitoring.

Execute unsigned_socket_test.py. Intrusion Shield detects unsigned process opening outbound socket to unlisted endpoint.

System suspends target process tree immediately via Win32 API (NtSuspendProcess), quarantines process within Windows Job Object, and captures forensic memory dump.

Inject burst of synthetic Event ID 4625 events into Windows Security Event Log.

System correlates logon failures, identifies local brute-force attack pattern, and issues high-priority Telegram incident card.

Incident card displays offending PID, process path, signature status, and quarantine state with action buttons: [Terminate Process], [Allow Once].

In PySide6 console, trigger "1-Click Export Redacted Bug Bundle".

Conductor compiles diagnostic logs, scrubs all high-entropy strings and DPAPI vault secrets, and generates an encrypted archive bug_bundle_redacted.zip.

Inspect archive contents; confirm zero plain-text secrets, user credentials, or unauthorized personal files are present.

## 12.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/s10/test_socket_monitor.py -v
pytest tests/unit/s10/test_event_log_correlator.py -v
pytest tests/unit/s10/test_process_quarantine.py -v
pytest tests/unit/s10/test_bundle_redactor.py -v

Contract Assertions:

test_socket_monitor.py: Validates process socket detection and signature validation.

test_event_log_correlator.py: Confirms threshold logic for failed logon event bursts.

test_process_quarantine.py: Verifies process tree suspension via Win32 Job Objects.

test_bundle_redactor.py: Asserts Shannon entropy redactor scrubs all strings with entropy > 4.5.

## 12.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/s10/ -v

Allowlist Bypass Resistance: Attempt socket connection to 127.0.0.1 and local LAN subnet addresses (192.168.1.0/24). Assert allowlisted communications proceed without interruption.

System Process Protection: Attempt to inject synthetic alerts targeting signed Microsoft core binaries (svchost.exe, explorer.exe). Assert Intrusion Shield validates digital signatures and prevents quarantine of core OS processes.

Safe Containment Boundary: Verify containment routines never delete user files. Actions must be restricted to process suspension, job isolation, and alert dispatch.

Zero-Secret Export Guarantee: Inspect exported bug_bundle_redacted.zip using comprehensive regex patterns matching API keys, tokens, and DPAPI private keys. Assert 100% redaction compliance.

## 12.5 SRE SLO Benchmarks & Wave 1 Milestone Integration Tests (3x)

Run the Wave 1 milestone suite 3 times:
pytest tests/integration/milestone/test_milestone_wave1_e2e.py -v

SLO & Contract Assertions:

Suspicious socket detection and process suspension latency < 500 milliseconds.

Zero LLM tokens consumed during active endpoint security monitoring.

test_milestone_wave1_e2e.py: Executes end-to-end integration test spanning all Wave 1 scenarios: S00 harness -> S01 e-commerce drop -> S02 invoice reconciliation -> S03 video render -> S04 social post -> S05 competitor monitoring -> S06 morning prep -> S07 lead hunt -> S08 legacy ERP input -> S09 bug repair -> S10 security shield. Assert 100% test pass rate across 3 consecutive runs.

## 12.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Intrusion Shield runs in background on physical PC with 0 token consumption.

Offending test socket process suspended in < 500ms; verify process is suspended in Task Manager.

Telegram receives interactive incident card with process path and signature details.

Tapping [Terminate Process] terminates suspended process.

1-Click Bug Bundle export generates redacted archive containing 0 leaked secrets.

Milestone Wave 1 integration suite passes 3 consecutive runs without flakes.

# 13. Stage C (STC) — Commercial Licensing, Admin Control Center & Windows Release Verification

Stage C validates the complete commercial distribution package: PyInstaller packaging, code signing, non-admin installation, offline Ed25519 licensing, Razorpay billing webhooks, multi-tenant administrative dashboard, and customer onboarding.

## 13.1 Real Test Fixtures

Environment: Clean Windows 11 VM or standard user profile (non-admin rights).

Fixture files:

Founder Offline Ed25519 Signing Keypair (used to sign commercial licenses).

license_valid.lic: Valid commercial license containing customer identifier, tier entitlements, machine GUID, and future expiration date.

license_tampered.lic: License file with modified tier entitlement byte.

license_wrong_machine.lic: Valid license signed for a different machine GUID.

license_expired_grace.lic: License expired 2 days ago (within 7-day grace period).

license_expired_final.lic: License expired 15 days ago (outside grace period).

Mock Razorpay Webhook Payloads: Valid signed webhooks (payment.captured, subscription.charged), invalid HMAC webhook, and duplicate webhook delivery.

Local PostgreSQL instance hosting Admin Control Center database schema.

## 13.2 Live Execution Flow

Execute PyInstaller packaging build (confirming packaging uses uv run pyinstaller --onedir --windowed matching Doc 07 Module C.3):
pyinstaller --onedir --noconsole build_config/conductor.spec

Sign all output binaries and DLLs using Azure Trusted Signing certificate via signtool.exe.

Package application using Velopack targeting --mainExe Conductor.exe.

Run Microsoft Defender command-line scan across the distribution folder:
MpCmdRun.exe -Scan -ScanType 3 -File C:\Projects\hybrid_automator\dist\
Assert zero malware flags or heuristical detections.

Log into clean Windows 11 test VM as standard user (non-admin). Run Setup.exe. Assert application installs cleanly into %LOCALAPPDATA%\Programs\HybridAutomator\ without prompting for Windows UAC administrative escalation.

Verify Velopack post-install ACL provisioning completes: ensure Win10 AppContainer / Win11 MXC isolation applies cleanly on all installed Python binaries without permission errors.

Launch application. Verify Conductor launches in LOCKED_UNLICENSED mode.

Import license_valid.lic via PySide6 interface. Conductor verifies signature using embedded public key, matches local Machine GUID via WMI, and transitions to LICENSED_ACTIVE state.

Start local Admin Control Center web portal.

Fire mock Razorpay sandbox payment webhook. Verify webhook handler validates HMAC-SHA256 signature, processes transaction, updates customer billing state, and calculates revenue splits using Decimal.

Replay the same webhook event. Assert handler detects idempotency key and drops duplicate payload without double-counting revenue.

Execute the 15-Minute White-Glove Onboarding Drill: From clean installation, complete Telegram pairing, licensing, and workflow execution within 15 minutes.

Verify Hybrid Local + 24/7 Cloud Worker (ha-worker) headless Linux container pairing, validate the Single-Owner Execution Lease lock (using the canonical schema from Doc 12 and Doc 07 Module C.5 with agents lease columns + cloud_nodes table), and complete the 3-Mode Cloud Setup Wizard across AWS EC2, GCP, BYO-VPS, and Manual SSH pathways.

## 13.3 Solo Functional & Contract Suite (3x)

Run the following test commands 3 times:
pytest tests/unit/stage_c/test_license_validator.py -v
pytest tests/unit/stage_c/test_razorpay_webhook.py -v
pytest tests/unit/stage_c/test_rbac_admin.py -v
pytest tests/unit/stage_c/test_revenue_ledger.py -v

Contract Assertions:

test_license_validator.py: Validates offline Ed25519 signature verification and machine GUID extraction.

test_razorpay_webhook.py: Validates HMAC-SHA256 signature checking and payload schema handling.

test_rbac_admin.py: Asserts role-based access control restrictions across admin portal endpoints.

test_revenue_ledger.py: Verifies separation between Monthly Recurring Revenue (MRR) and one-time installation setup fees using Decimal.

## 13.4 Adversarial, OWASP & Failure-Injection Suite (3x)

Run the following suite 3 times:
pytest tests/adversarial/stage_c/ -v

Tampered License File: Import license_tampered.lic. Assert cryptographic verification fails and application remains in LOCKED_UNLICENSED state.

Node-Lock Mismatch: Import license_wrong_machine.lic. Assert license validation fails due to machine GUID mismatch.

System Clock Rollback Attack: Advance system clock by 30 days, run application, and then roll clock back to current date. Assert security engine detects clock rollback via monotonic timestamp comparison in app.db (matching Doc 07 Module C.1 monotonic high-water mark stored in app.db) and locks license.

Webhook Signature Forgery: Transmit mock Razorpay webhook with invalid HMAC signature. Assert server rejects payload with HTTP 401 Unauthorized.

Duplicate Webhook Idempotency: Transmit identical payment_id event twice. Assert second event is acknowledged with HTTP 200 OK but dropped from processing without duplicate database writes.

Privilege Escalation Defense: Authenticate to Admin Control Center as Support role; attempt to call DeleteTenant endpoint. Assert request returns HTTP 403 Forbidden.

Privacy Isolation Boundary: Review Admin API responses. Assert 0 private customer workflow files, disk paths, or encryption keys are accessible via admin interfaces.

## 13.5 SRE SLO Benchmarks & Commercial E2E Integration Tests (3x)

Run the commercial release integration suite 3 times:
pytest tests/integration/stage_c/test_stage_c_commercial_e2e.py -v

SLO & Contract Assertions:

Offline license cryptographic validation completes in < 15.0 milliseconds.

Webhook ingestion, verification, and ledger update latency < 250 milliseconds.

Memory footprint of unlicensed background listener <= 30.0 MB.

test_stage_c_commercial_e2e.py: Complete release pipeline validation: clean installer run -> license activation -> webhook billing event -> admin audit event generation -> encrypted Bug Bundle export.

## 13.6 Physical Windows PC & Telegram Founder Sign-Off Checklist

Setup.exe installs into %LOCALAPPDATA% on Windows standard user account without UAC prompt.

Microsoft Defender command-line scan completes with 0 detections.

Application launches into locked mode and unlocks upon importing license_valid.lic.

Tampered license, invalid machine GUID, and system clock rollback correctly rejected.

Razorpay webhook processes valid payments, rejects forged signatures, and ignores duplicates.

15-Minute White-Glove Onboarding drill completes successfully within target time window.

Founder applies digital verification signature:
[GREEN CHECK] STAGE C AND WAVE 1 CERTIFIED FOR COMMERCIAL RELEASE

Git repository tagged with release version:
git tag -a v1.0.0-wave1-commercial -m "Release v1.0.0 (Wave 1 Complete + Stage C Commercial)"
