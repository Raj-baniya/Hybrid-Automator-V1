# 06 — Wave 1 (Scenarios S02 to S10) Detailed Build Specification (Pure-Prose Implementation Reference for Antigravity IDE)

Document Role: Concrete Pure-Prose Implementation Blueprint and Engineering Reference for Wave 1 Commercial MVP Scenarios S02 through S10, formatted strictly without tables, ASCII diagrams, or pipe delimiters for seamless Markdown ingestion in Google Antigravity IDE.

Canonical Repository Layout: Base root path C:\Projects\hybrid_automator\ under the standard app/ architecture layout.

Strict Execution Rule: IDE sub-agents and automated runners must read and index only the specific active scenario section currently unlocked in PROGRESS.md. All components must be built as generic, reusable primitives located under app/packs/ rather than single-purpose, hardcoded scripts. Advancing to any subsequent scenario strictly requires satisfying the complete four-stage gate sequence comprising unit and contract suites, three-loop stability runs with zero memory or handle leaks, cross-scenario combo integration suites, and real physical Windows PC founder verification resulting in an Ed25519-signed verification receipt.

Revision Date: December 17, 2026

# Document Execution Directives

Isolated Execution Context: Antigravity IDE and connected autonomous agents must strictly index and process only the active scenario sub-clause currently unlocked in PROGRESS.md. Sub-agents must refrain from reading ahead into locked scenario blocks or ingesting irrelevant technical contexts, thereby eliminating prompt clutter, preventing context rot, and ensuring maximum reasoning accuracy on the designated module target.

Zero Cross-Contamination Architectural Standard: Developers and code generators are explicitly forbidden from introducing scenario-specific hardcoding, static file paths, or custom one-off bots into the core primitive libraries. All business logic developed under app/packs/ must expose modular, parameterized APIs designed to function as general-purpose operational primitives across future packs, workflows, and commercial automation scenarios.

Mandatory Four-Stage Gate Sequence: Prior to transitioning any scenario from in-progress to unlocked status in PROGRESS.md, scenario N must rigorously complete and pass four discrete verification stages. The first stage demands complete execution of all unit and contract test suites with zero failures. The second stage enforces the Three-Loop Stability Execution standard, requiring three consecutive clean end-to-end runs with zero unbounded memory growth, zero Win32 GDI or user handle leaks, and deterministic resource disposal. The third stage requires executing cross-scenario combo integration suites proving pipeline interoperability with prior unlocked capabilities. The fourth stage mandates real Windows PC founder verification, generating an authentic Ed25519-signed verification receipt logged permanently into data.db.

# 1. Scenario S02 — Invoice, Receipt & Accounting Reconciler

## Pack Unlock, File Layout & Test Suites

Unlocking Scenario S02 grants exclusive write authority over the generic document processing pack located at app/packs/files_docs/, bound to the central Coordinator coordination lock file locks/etl.lock. The pack contains the core implementation modules pdf_ocr.py, excel_ledger.py, tally_xml.py, and line_reader.py, along with the package initializer __init__.py. Shared core utilities invoked by this pack include the deterministic financial verifier app/core/math_gate.py and the byte-level snapshot manager app/core/undo_snapshot.py.

Validation of Scenario S02 is conducted via the dedicated pack test suite tests/packs/test_files_docs.py and the cross-scenario pipeline integration suite tests/integration/test_combo_s01_s02.py. In addition, the security verifier reviews this pack under the audit scope covering math gate numerical integrity, read-only document sandbox boundaries, and Excel formula injection protection, while the Coordinator retains exclusive ownership over locks/etl.lock and PROGRESS.md.

## Architecture & Technical Contracts

Document Ingestion & Cryptographic Deduplication: Incoming documents are ingested by re-using the filesystem monitoring primitive established in Scenario S01 located at app/packs/triggers/folder_watcher.py. MIME type inspection is handled strictly via pure-Python file signature analysis through the filetype library, with a secondary UTF-8 text fallback. In compliance with Frozen Contract Rule Number Seven, the use of python-magic and external libmagic C-binaries or dynamic link libraries is strictly forbidden to prevent Windows DLL loader vulnerabilities and unmanaged memory crashes. Before any parsing begins, the ingest engine computes the file SHA-256 digest and checks it against the processed_files table inside data.db. Any document whose hash already exists in the database bypasses execution immediately, ensuring zero redundant compute cycles.

Extraction Pipeline & Pydantic Schema Enforcement: The extraction engine inside pdf_ocr.py executes a dual-tier text recovery sequence. Primary extraction parses direct vector text streams and structural layout objects using pypdf and docling. If the extracted character density falls below a minimum threshold indicating a rasterized or scanned canvas, the pipeline falls back smoothly to offline RapidOCR inference, maintaining complete operational autonomy without external cloud API calls. All extracted entities are validated against strict Pydantic v2 data models where financial numbers are bound exclusively to Python Decimal types. The target model structure requires vendor name as a string, invoice number as a string, invoice date and due date as standard date objects, subtotal, tax, and grand total as Decimal instances, and an array of invoice line item models capturing description, quantity, unit price, and total line amount as Decimals.

Line-by-Line RLM Document Reader Architecture: To eliminate language model context rot and maintain precise spatial tracking, line_reader.py indexes all raw document tokens into an external one-based line buffer held in memory outside the active LLM context window. Each entry in the buffer preserves the line index, page index, four-point bounding box coordinates, and normalized text. Pass One executes zero-token regular expressions and Decimal value jumps to establish anchor locations for subtotals, invoice dates, and vendor headers. Pass Two evaluates complex line items and split columns using overlapping sliding windows configurable between forty and eighty lines, applying a default overlap of five lines via the function read_lines(start, end). Furthermore, the reader directly streams line bounding box geometries to the PySide6 Reading Ruler UI overlay, providing the human operator with an interactive, pixel-aligned visual reading guide during document review.

Deterministic Math Gate & Ledger Mutex: Numerical verification is enforced within app/core/math_gate.py through uncompromising Decimal arithmetic rules. Invariant verification mandates that the absolute difference between the sum of subtotal plus tax and the grand total must be less than or equal to Decimal zero point zero one. Additionally, the accumulated sum of line item amounts must match the subtotal within that same zero point zero one tolerance, and the chronological invoice date must precede or equal the due date. Any invariant breach immediately raises a MathIntegrityError, halting execution prior to database or spreadsheet mutation. The engine automatically renders a visual crop of the mismatched PDF bounding region and forwards an urgent alert to Telegram. Downstream ledger updates executed in excel_ledger.py manipulate workbooks strictly through openpyxl with formula injection defense, preceded by a byte-level compressed delta snapshot (files.tar.zst) staged by undo_snapshot.py. On failure or operator rejection, the original file bytes are restored perfectly. Validated accounting entries are transformed into TallyPrime XML in tally_xml.py and posted exclusively to http://localhost:9000 through the loopback egress proxy.

## Mandatory HITL Gate Triggers

The S02 pipeline completely suspends automated processing and dispatches an interactive review card via Telegram upon encountering four mandatory operational conditions. First, any calculation discrepancy triggering a MathIntegrityError suspends the workflow with an attached cropped visual image of the erroneous bounding boxes. Second, any document where overall OCR extraction confidence falls below eighty-five percent, or where image blur and raster artifacts degrade character legibility, triggers human intervention. Third, any invoice proposing an outbound payment amount that exceeds pre-configured profile spending limits halts for cryptographic operator approval. Fourth, the pipeline immediately halts whenever it detects active vendor dispute notices, modified remittal addresses, or unrecognized bank account numbers not verified in the local ledger database.

## Combo Integration & Real-PC Verification Proof

The automated integration test suite tests/integration/test_combo_s01_s02.py executes across three consecutive loops to confirm that purchase orders generated in S01 are correctly matched and reconciled against S02 invoice streams without memory accumulation or handle leakage. On a live Windows host, founder verification requires staging three genuine vendor PDF invoices alongside one intentionally manipulated invoice featuring an invalid grand total. The reconciler must demonstrate a one-hundred percent detection rate on the tampered file by halting execution and raising MathIntegrityError. Valid invoices must append new ledger rows correctly to the target Excel file, and triggering an undo command must revert the workbook to its exact pre-run state, matching its initial SHA-256 digest byte-for-byte.

# 2. Scenario S03 — Raw Footage to Published Video Pipeline

## Pack Unlock, File Layout & Test Suites

Scenario S03 unlocks write access to the multimedia automation pack located at app/packs/media_video/, bound to the Coordinator lock file locks/media.lock. The pack contains three primary processing modules: silence_cut.py, captions.py, and vertical_crop.py, coupled with the desktop preview component ui/media_previewer.py. Automated testing is managed by tests/packs/test_media_pipeline.py and the cross-pipeline combo suite tests/integration/test_combo_s01_s03.py. The security audit scope for this pack focuses strictly on FFmpeg command-line parameter escaping and sub-process path injection defense on Windows hosts, while the Coordinator retains exclusive authority over locks/media.lock and PROGRESS.md.

## Architecture & Technical Contracts

Lossless Silence Trimming & Audio-Video Alignment: Silence detection is implemented within silence_cut.py by invoking FFmpeg’s silencedetect filter via the secure wrapper app.core.subprocess_safe.run_safe, enforcing shell=False and PYTHONUTF8=1. The filter isolates audio intervals dropping below minus thirty decibels that persist for longer than five hundred milliseconds. For segments aligning precisely with video keyframes, dead air is sliced losslessly using stream-copy segment concatenation. When fine-grained sub-frame accuracy is required, segments undergo single-pass GPU re-encoding. Video streams are pre-normalized across resolution, padding, square pixel aspect ratio (setsar equals one), constant thirty frames per second, YUV four-twenty-p pixel format, and normalized timebases, while audio transitions utilize equal-power crossfading to ensure artifact-free cuts.

Speech Recognition & Path Sanitization: Audio extraction and transcription in captions.py extracts the master audio track into sixteen-bit, sixteen-kilohertz raw PCM WAV data. Transcription requests target the Groq Whisper API free tier as the primary provider, switching automatically to a local quantized INT8 or FP16 faster-whisper model whenever internet connectivity drops. The transcription engine generates high-retention subtitle files formatted as word-timed .ass scripts. To thwart injection vulnerabilities and avoid Windows path parsing failures caused by directory backslashes, all filesystem paths supplied to FFmpeg filtergraphs must be strictly escaped using the custom utility escape_ffmpeg_path(path).

Dynamic Focal Tracking & Hardware Cascade: In vertical_crop.py, active speaker detection and facial framing are computed frame-by-frame using MediaPipe under Apache-2.0 licensing. Sudden camera jitter during panning is dampened by an exponential moving average smoothing filter applied across the bounding box coordinates. The pipeline exports dual outputs consisting of a sixteen-by-nine horizontal master and a nine-by-sixteen vertical short at ten-eighty by nineteen-twenty resolution. Video encoding resolves dynamically through a hardware acceleration cascade that checks for NVIDIA NVENC, then Intel QSV, then AMD AMF, falling back to CPU-based libx264 encoding if hardware encoders are absent. The native PySide6 review interface in ui/media_previewer.py pairs a QMediaPlayer with a QVideoWidget, enabling frame stepping and cut-point scrubbing during operator review.

## Mandatory HITL Gate Triggers

Automated rendering halts and operator alerts are dispatched via Telegram under four specific conditions. Execution pauses whenever the engine encounters video stream corruption or detects audio-to-video synchronization drift exceeding one hundred and fifty milliseconds. It pauses if input footage lacks an audio stream or if overall audio levels register below minus forty decibels. Finally, execution suspends if multi-person framing presents ambiguous speaker focus, requiring the operator to manually choose the focal region via the preview interface.

## Combo Integration & Real-PC Verification Proof

Automated combo suite tests/integration/test_combo_s01_s03.py executes three consecutive loops validating video creation from raw input through rendering in directories containing spaces and non-ASCII Unicode characters, such as C:\Test Paths\日本語 Video\. Real-PC founder verification requires ingesting a two-minute raw 4K MP4 file, executing silence trimming, burning in subtitles, and producing a vertical nine-by-sixteen cut using local GPU acceleration, verifying that the entire process incurs zero third-party rendering fees.

# 3. Scenario S04 — Autonomous Instagram Growth Manager & YouTube Channel Operator

## Pack Unlock, File Layout & Test Suites

Scenario S04 unlocks write access to app/packs/social_growth/ along with the analytics engine module app/engine/outcome_analytics.py, guarded by the Coordinator lock file locks/social.lock. The pack includes source modules for competitive video teardowns in teardown.py, Instagram publishing in ig_graph.py, YouTube automation in youtube_api.py, and deterministic engagement handling in comment_dm.py. Verification is carried out by tests/packs/test_social_growth.py and the multi-scenario suite tests/integration/test_combo_s01_s03_s04.py. Security audits evaluate HMAC publish gate controls and egress proxy token injection, with the Coordinator controlling locks/social.lock and PROGRESS.md.

## Architecture & Technical Contracts

Competitive Analysis & Empirical Analytics: In teardown.py, reference content is downloaded via yt-dlp under secure sub-processes, separated into sampled frame images and raw audio streams using FFmpeg, and transcribed to text with Whisper. Video pacing, scene cut density, and caption placement metrics are compiled into structured JSON. Post-publish tracking in outcome_analytics.py records audience metrics at intervals of plus one hour, twenty-four hours, seventy-two hours, and seven days inside data.db. Outlier ratios are calculated against trailing thirty-day medians using Polars: values of two point zero or higher flag a post as a Winner, while ratios of zero point five or lower flag it as a Flop. If fewer than five historical posts exist in a cohort, the engine strictly outputs an Insufficient Signal indicator rather than generating fabricated statistical ratings.

Resumable Publishing & Zero-Token Messaging: Local video binaries are uploaded to Instagram via ig_graph.py using the official Meta Graph API Resumable Upload protocol directly from the workstation, bypassing external cloud storage buckets like AWS S3. Sensitive bearer tokens held in the DPAPI vault are injected on the wire by egress_proxy.py. Automated interactions in comment_dm.py run with zero token overhead by matching comments against deterministic regular expressions and keyword maps, recording comment IDs in data.db to prevent duplicate replies. In youtube_api.py, videos are uploaded in draft or unlisted status alongside three Pillow-generated thumbnail variants. The module monitors initial one-hour click-through rates and automatically swaps out titles and thumbnails if performance falls below predefined targets.

## Mandatory HITL Gate Triggers

All social media publishing requires strict human authorization. Prior to releasing any post, the engine delivers a preview card to Telegram containing video clips, copy, and selected thumbnails, accompanied by a fifteen-minute HMAC-signed approval button. Publishing without an active cryptographic signature is strictly blocked. Furthermore, immediate manual intervention is triggered whenever account profile settings or credentials change, when paid partnership disclosures are required, or when negative sentiment in comment threads exceeds predefined alert thresholds.

## Combo Integration & Real-PC Verification Proof

Integration suite tests/integration/test_combo_s01_s03_s04.py executes across three consecutive loops, confirming that assets created in S01 and edited in S03 stage cleanly for S04 social distribution without resource leakage. Real-PC founder verification processes a mock video through the entire pipeline, proving that zero network requests reach Meta or Google endpoints before the founder clicks the HMAC-signed Telegram approval button, and verifying that the comment automation engine emits no duplicate messages during simulated high-concurrency pings.

# 4. Scenario S05 — Competitor "War Room" Intelligence Monitor

## Pack Unlock, File Layout & Test Suites

Scenario S05 unlocks write permissions across the browser scraping and analysis suite located at app/packs/browser_scraping/, including tiered_fetcher.py and demo_recorder.py, along with shared resilience modules app/engine/fuzzy_har.py, app/engine/chaos_injector.py, and the visual monitoring tool app/packs/triggers/visual_radar.py. Pack activity is guarded by the Coordinator lock locks/browser.lock. Automated validation is handled by tests/packs/test_scraping_chaos.py and the full combo suite tests/integration/test_combo_s01_to_s05.py. Security audits evaluate hermetic HAR network replay and confirm zero unauthorized external data leakage, while the Coordinator retains exclusive ownership of locks/browser.lock and PROGRESS.md.

## Architecture & Technical Contracts

Tiered Scraping Cascade Architecture: The extraction engine in tiered_fetcher.py implements an escalating four-tier scraping strategy designed to maximize extraction speed and minimize resource use. Tier One handles lightweight headless requests using curl_cffi to mimic JA3 and TLS browser fingerprints, parsing incoming DOM structures with selectolax. When dynamic client-side hydration is detected, Tier Two takes over using Scrapling and Crawlee to execute JavaScript-rendered DOM passes. If anti-bot defenses are present, Tier Three activates Patchright and Camoufox stealth browser instances coupled with Crawl4AI to bypass detection. Finally, Tier Four ingests all extracted tabular and structured records directly into Polars DataFrames, enforcing schema consistency before writing to storage.

Hermetic Replay & Chaos Injection Testing: For offline test execution, app/engine/fuzzy_har.py provides the FuzzyHarMatcher utility routed through Playwright's context.route(). It strips dynamic and volatile parameters such as timestamps, nonces, CSRF tokens, request IDs, and session tokens before computing URL request hashes. It also blocks service workers to prevent non-deterministic browser caching and immediately drops unmatched external requests, ensuring zero data leakage. During integration testing, app/engine/chaos_injector.py introduces synthetic real-world failures, such as variable network latency from five hundred to three thousand milliseconds, synthetic HTTP 429, 500, and 503 errors, dynamic cookie banners, and mutated CSS class names, confirming that semantic ARIA locators like role and aria-label maintain robust element selection under adverse conditions.

Visual Structural Diffing Engine: Visual change detection is managed in app/packs/triggers/visual_radar.py by capturing full-page browser screenshots under a strict performance SLA of less than three seconds. The module computes Structural Similarity Index (SSIM) values and runs OpenCV contour bounding algorithms against reference snapshots to identify visual shifts. Changed areas—such as updated competitor pricing tables or headline modifications—are highlighted with red bounding boxes. Annotated diff images are then transmitted to Telegram, providing operators with clear visual context of competitor updates.

## Mandatory HITL Gate Triggers

Automated monitoring transitions to human review under two mandatory conditions. When macro-level shifts in competitor pricing or market positioning are detected, the system halts to notify the operator. In addition, any automated counter-actions—such as dynamic pricing updates or responsive marketing copy drafts—require explicit founder sign-off before deployment.

## Combo Integration & Real-PC Verification Proof

The automated test suite tests/packs/test_scraping_chaos.py must complete ten out of ten consecutive offline replay runs without external packet leaks, achieving one-hundred percent locator pass rates despite randomized CSS class mutations. On a live Windows host, founder verification targets a live pricing page, introduces synthetic DOM layout variations, calculates the resulting SSIM diff, and successfully sends highlighted visual change cards to Telegram.

# 5. Scenario S06 — Overnight "Pre-Work" Morning Workspace Prepper

## Pack Unlock, File Layout & Test Suites

Scenario S06 unlocks write permissions for core orchestration and communications infrastructure, including the event router app/engine/event_bus.py, power session manager app/core/power_session.py, queue handler app/core/catchup_queue.py, and the communications pack at app/packs/comms_crm/ containing imap_smtp.py and calendar_sync.py. Pack operations are bound to the Coordinator lock file locks/comms.lock. Automated validation is managed by tests/packs/test_overnight_ops.py and the cross-scenario suite tests/integration/test_combo_s02_s06.py. Security audits evaluate draft email isolation (guaranteeing zero automatic SMTP sends) and Windows power API safety, with the Coordinator managing locks/comms.lock and PROGRESS.md.

## Architecture & Technical Contracts

Zero-Idle-Token Event Bus Architecture: The event orchestration engine in app/engine/event_bus.py monitors diverse background triggers without consuming language model tokens during idle periods. Monitored sources include local cron schedules, filesystem Watchdog events, IMAP IDLE notifications, HMAC-signed local webhooks, and completed pipeline signals. The IMAP IDLE connection in imap_smtp.py uses imaplib.IMAP4_SSL paired with socket-level polling via select.select on TLS port 993, catching incoming emails in real time without continuous polling or token overhead.

Power Management & Idempotent Catch-Up Queue: To allow unattended overnight batch jobs, app/core/power_session.py calls the Win32 kernel API SetThreadExecutionState with continuous, system required, and away mode flags, releasing the lock as soon as active processing completes. A smart battery guard queries ctypes.windll.kernel32.GetSystemPowerStatus and defers heavy model and media tasks to the catch-up queue whenever AC power is disconnected and battery levels drop below twenty-five percent. Similarly, metered mobile connection flags defer bandwidth-intensive tasks while keeping lightweight Telegram alerts online. If a system sleep, power failure, or network drop interrupts processing, app/core/catchup_queue.py records unexecuted jobs in the catchup_queue table of app.db, using composite keys of task type and time bucket to guarantee that rescheduled tasks execute chronologically upon system wake without duplicating runs.

Workspace Preparation & Zero-SMTP Draft Isolation: Morning workspace preparation synchronizes calendar events via CalDAV and Google Calendar APIs in calendar_sync.py, cross-referencing attendee email domains against CRM records to compile detailed meeting briefs. Incoming email attachments are sanitized, and proposed responses are staged exclusively in the email account's Drafts folder. Automated SMTP transmission is strictly blocked, ensuring that outbound emails cannot be sent without human review and confirmation.

## Mandatory HITL Gate Triggers

Automated processing halts and requests operator intervention under two specific conditions. Outbound email replies staged in the Drafts folder require explicit operator review and manual sending. In addition, when schedule conflicts, overlapping calendar invites, or meeting priority disputes are detected, the system halts automated briefing updates and alerts the founder.

## Combo Integration & Real-PC Verification Proof

Integration testing via tests/integration/test_combo_s02_s06.py runs three consecutive loops to confirm that financial reconciliation records from S02 pipe accurately into daily morning briefings in S06 without handle leaks. Real-PC founder verification tests power interruption recovery by killing power or terminating network connections during active scheduling. Upon reboot, the system must recover via catchup_queue, process backlogged jobs chronologically, and output morning dossiers without duplicate draft generation or duplicate external actions.

# 6. Scenario S07 — Signal-Driven B2B Lead Hunter & Outreach Agent

## Pack Unlock, File Layout & Test Suites

Scenario S07 expands the CRM and communications suite with app/packs/comms_crm/crm_sync.py and the outbound transmission guard app/packs/comms_crm/outreach_guard.py, bound to the Coordinator lock file locks/comms.lock. Pack validation is driven by tests/packs/test_lead_outreach.py and the multi-scenario integration suite tests/integration/test_combo_s05_s06_s07.py. Security audits evaluate Tier Three outbound transmission locks and cryptographic HMAC approval validation, while the Coordinator retains exclusive ownership of locks/comms.lock and PROGRESS.md.

## Architecture & Technical Contracts

Lead Signal Capture & Staged Outreach Engine: The lead discovery module uses the scraping architecture from S05’s tiered_fetcher.py to scan public company registries, job boards, and negative competitor reviews for commercial signals. Target domains and company profiles are evaluated to generate personalized technical audit dossiers, which are stored in the local SQLite database data.db. Personalized outreach drafts are staged in a queue for operator review, preventing unverified messages from reaching prospects.

Tier Three Outbound Transmission Guard: Outbound communications are controlled by outreach_guard.py, which implements a strict security lock: zero outbound packets may be sent across SMTP, LinkedIn, or external APIs without an explicit cryptographic HMAC token issued via Telegram. In parallel, the module monitors active conversation threads using IMAP thread IDs. If an incoming prospect response is detected, the engine aborts active follow-up tasks within one hundred milliseconds, pausing automated actions and handing the thread over for immediate human interaction.

## Mandatory HITL Gate Triggers

Automated processing halts and requests human sign-off under two primary conditions. First, generated prospect batches and outreach messaging copy require founder approval before any message transmission can occur. Second, whenever an inbound response or objection is detected from a target contact, the outreach pipeline freezes immediately and alerts the operator.

## Combo Integration & Real-PC Verification Proof

Automated combo test tests/integration/test_combo_s05_s06_s07.py runs three consecutive loops validating the full sequence from signal detection in S05, through morning scheduling in S06, to outreach staging in S07. Live Windows PC founder verification tests a mock batch of five prospect messages, confirming that zero network packets exit the system before the founder approves the batch via the Telegram HMAC card. In addition, an injected mock reply must cause active follow-up tasks to abort within one hundred milliseconds.

# 7. Scenario S08 — Legacy Software & Web Portal Operator

## Pack Unlock, File Layout & Test Suites

Scenario S08 unlocks desktop control and legacy automation components, including the input lock manager app/core/input_mutex.py, DPI scaling utility app/core/dpi.py, business operations pack at app/packs/business_ops/ containing screen_copilot.py and uia_driver.py, the UI overlay app/ui/copilot_overlay.py, and browser session protections in app/packs/browser_scraping/session_guards.py. Pack operations are bound to the Coordinator lock file locks/ops.lock. Automated validation is handled by tests/packs/test_uia_and_mutex.py and the cross-scenario combo suite tests/integration/test_combo_s05_s08.py. Security audits evaluate Win32 hook cleanup on mutex release, UI Privilege Isolation compliance, and UAC elevation handling, while the Coordinator manages locks/ops.lock and PROGRESS.md.

## Architecture & Technical Contracts

Global Input Mutex & Low-Level Hardware Hooks: Desktop automation processes serialize interactive GUI tasks using a named Win32 mutex, Global\HA_DesktopInputMutex, defined in app/core/input_mutex.py, while headless tasks run concurrently in the background. Low-level mouse and keyboard hooks (WH_MOUSE_LL and WH_KEYBOARD_LL) attach dynamically only while the mutex is held, avoiding permanent startup hooks that could trigger antivirus or keylogger false alarms. Hook procedures inspect the flags within MSLLHOOKSTRUCT and KBDLLHOOKSTRUCT structures. Synthetic events bearing injected flags are ignored, but genuine physical mouse or keyboard events instantly halt the automation runner in under fifty milliseconds. On mutex release or process termination, hooks detach cleanly via UnhookWindowsHookEx, and an interruption alert card is dispatched to Telegram.

Session Notification, UIPI Elevation & Per-Monitor DPI Scaling: Desktop session changes are monitored via WTSRegisterSessionNotification in app/core/power_session.py, which pauses automation immediately whenever the workstation locks. In app/core/dpi.py, process DPI awareness is set to Per-Monitor V2, normalizing coordinates from zero to one relative to target window bounding rectangles to ensure accurate alignment across mixed-DPI multi-monitor environments. User Interface Privilege Isolation (UIPI) is checked using OpenProcess with query permissions: access-denied results indicate an elevated administrative target, causing the system to switch automatically to Guide Mode because non-elevated processes cannot send synthetic input to elevated windows.

Live Screen Co-Pilot, Frameless Overlay & Action Chaining: The interactive Co-Pilot Bar launches via Win32 RegisterHotKey without persistent keyboard hooks, offering instant voice-to-text toggling and switching between Guide Mode (visual annotations only) and Act Mode (live input control). In app/ui/copilot_overlay.py, a frameless, transparent, click-through PySide6 overlay renders circles, arrows, highlight boxes, and dismissible coaching notes. To prevent window manager flicker, window opacity is animated directly rather than using graphics opacity effects. Target elements are identified using normalized screen coordinates, invoking single-depth UI Automation cache requests only when password fields, UAC prompts, or semantic locators need validation. Model actions are grouped and executed in rapid macro chains (clicks, typing, drag-and-drop), supported by an emergency double-Escape exit and automatic fallback to Guide Mode on sensitive screens like login prompts or payment gateways. In addition, completed interactive sessions can be compiled into zero-token Python .haagent scripts for fast, deterministic replay.

Legacy UI Automation & Session Guardrails: Automation for legacy desktop software uses pywinauto and uiautomation in uia_driver.py to navigate UI trees by control name and automation ID. In session_guards.py, VelocityGuard enforces rate limits on actions to avoid triggering portal abuse defenses. When the engine encounters session timeouts or multi-factor authentication challenges, it raises appropriate exceptions, pauses execution, and requests an OTP refresh via Telegram.

## Mandatory HITL Gate Triggers

Interactive desktop automation suspends operations and alerts the operator under three primary conditions. Physical mouse movements or keystrokes instantly trigger the hardware input lock, pausing the runner. MFA challenges, Captcha prompts, or expired login sessions pause automation and request operator input. In addition, significant unexpected UI changes in legacy software—such as missing automation IDs or altered control hierarchies—halt execution for human guidance.

## Combo Integration & Real-PC Verification Proof

The integration test suite tests/integration/test_combo_s05_s08.py runs three consecutive loops verifying that web monitoring triggers in S05 successfully initiate downstream desktop automation sequences in S08 without resource leaks. Real-PC founder verification tests desktop control against a standard Windows utility such as Notepad: the system must handle scaled displays without visual flicker, freeze automation within fifty milliseconds upon physical mouse input, log an Ed25519-signed interruption receipt in data.db, pause on workstation lock, and enforce Guide Mode when targeting elevated command windows.

# 8. Scenario S09 — Self-Healing Codebase & Bug-Fixer

## Pack Unlock, File Layout & Test Suites

Scenario S09 unlocks the developer git automation pack at app/packs/dev_git/, guarded by the Coordinator lock file locks/dev.lock. Source modules include worktree management in worktree_manager.py, automated patching in aider_runner.py, and patch validation in quality_gate.py. Pack validation is driven by tests/packs/test_dev_git.py and the cross-pipeline suite tests/integration/test_combo_s06_s09.py. Security audits evaluate git worktree isolation and enforce change gates preventing unapproved dependency additions or database schema modifications, while the Coordinator manages locks/dev.lock and PROGRESS.md.

## Architecture & Technical Contracts

Isolated Worktrees & Autonomous Bug Repair: To protect the main working branch from unstable edits, worktree_manager.py creates dedicated git worktrees under the directory .worktrees/fix-id using secure sub-process calls. Error handling logic in aider_runner.py parses application crash traces and test failures, generating a minimal reproduction test case that fails against the current codebase. The module then invokes Aider in an isolated context to generate targeted source code patches, applying a strict three-iteration retry limit to produce a passing build.

Deterministic Quality Gate & Merge Staging: Patches are validated inside the isolated worktree by quality_gate.py, which executes code formatting and lint checks via Ruff, followed by the unit test suite via pytest. When a patch passes all checks, the module compiles a standard unified git diff comparing the worktree branch to the main branch. A merge approval card is then sent to Telegram, allowing the operator to approve the merge or reject the patch and delete the temporary worktree.

## Mandatory HITL Gate Triggers

Automated bug-fixing halts and requires operator authorization under three specific conditions. Merging any worktree patch into the main production branch requires an HMAC-signed approval token from the founder. In addition, execution suspends if an automated patch adds new third-party dependencies to pyproject.toml, or if it proposes changes or drop statements targeting database schemas in data.db or app.db.

## Combo Integration & Real-PC Verification Proof

Integration testing via tests/integration/test_combo_s06_s09.py runs three consecutive loops confirming that morning operational logs from S06 can trigger automated bug triage in S09 without resource accumulation. Live PC founder verification introduces a simulated unit test failure on a feature branch. The repair runner must generate a valid patch within three iterations while leaving the main branch unchanged. Rejecting the patch must cleanly remove the temporary worktree directory, while approving the patch must merge the changes cleanly.

# 9. Scenario S10 — Active PC Threat Containment Agent (Built-In 0-Token Intrusion Shield) & Local Skill Grader

## Pack Unlock, File Layout & Test Suites

Scenario S10 unlocks core defensive and diagnostic components located at app/core/intrusion_shield.py and app/core/bug_bundle.py, along with the clean-room skill security evaluators app/engine/skills/skill_loader.py and app/engine/skills/skill_grader.py. Pack operations are bound to the Coordinator lock file locks/shield.lock. Automated validation is managed by tests/security/test_intrusion_shield.py and the milestone integration suite tests/integration/test_milestone_wave1_e2e.py. Security audits evaluate anti-lockout network allowlists, strict prohibitions against automated file deletion, and data redaction in diagnostic dumps, with the Coordinator managing locks/shield.lock and PROGRESS.md.

## Architecture & Technical Contracts

Zero-Token Defensive Monitoring & Event Auditing: The intrusion shield in app/core/intrusion_shield.py runs continuously as an offline defensive service within the Conductor process, operating with zero token overhead. Active network sockets and process bindings are audited using psutil to detect unauthorized outbound connections or suspicious reverse command shells, suspending offending processes within five hundred milliseconds. On hosts with elevated permissions, the shield monitors the Windows Security Event Log for Event ID 4625 (failed logon attempts). If five or more failed logon attempts occur within a sixty-second sliding window, the shield immediately adds blocking firewall rules using the Windows Defender Firewall API.

Anti-Lockout Guarantees & Forensic Logging: To prevent accidental network lockout, the shield enforces strict allowlist rules that protect loopback addresses (127.0.0.1/8 and ::1), private RFC 1918 subnets (10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16), local gateway and active DNS addresses discovered via Win32 IP helper APIs, user-defined allowlist entries in app.db, critical system executables (such as svchost.exe, services.exe, lsass.exe, and explorer.exe), and binaries signed with authentic Microsoft Corporation certificates. When a security event occurs, the shield records forensic details—including remote IP, port, process name, executable path, SHA-256 digest, parent process hierarchy, and command-line arguments—into the security_audit_events table of data.db. High-priority Telegram alerts provide interactive buttons to unblock false positives, report IPs, or export forensic records.

Diagnostic Packaging & Clean-Room Skill Grading: Diagnostic exports generated by app/core/bug_bundle.py package relevant logs and system traces into a zip archive, passing all text through app/core/redactor.py to ensure no DPAPI credentials, passwords, or personal data leak into the bundle. For extensible skills, skill_grader.py runs static analysis on skill metadata and source code before loading. The grader inspects markdown instructions for prompt injection attempts (such as instructions to ignore prior rules or pipe web downloads into a shell, deducting forty points) and performs AST scanning on Python scripts to flag restricted modules like subprocess, ctypes, winreg, and socket (deducting thirty-five points) as well as dangerous functions like eval and exec (deducting fifty points). Skills are assigned grades from A to F, and any skill scoring below sixty points is rejected to protect the host environment.

## Mandatory HITL Gate Triggers

Defensive operations adhere strictly to human authorization guardrails. Under no circumstances may the shield automatically delete, modify, or quarantine personal or work files without explicit, interactive founder approval. In addition, sustaining temporary firewall blocks beyond the initial cooldown window requires manual operator confirmation via Telegram.

## Combo Integration & Real-PC Verification Proof

The milestone integration suite tests/integration/test_milestone_wave1_e2e.py executes three consecutive end-to-end runs covering all Wave 1 scenarios from S01 through S10. The suite validates concurrent operations across Conductor, Runner pools, PySide6 UI components, Telegram messaging, egress proxies, undo snapshots, and threat containment, confirming zero memory growth or handle leaks across the system. Passing this milestone completes Stage B and unlocks the commercial launch gate in PROGRESS.md.

# Wave 1 Disjoint File-Ownership Partitioning (S02–S10)

To enable parallel development across autonomous sub-agents without lock collisions or merge conflicts, file ownership across Wave 1 scenarios S02 through S10 is divided into strictly disjoint file sets. Central orchestration state files—specifically PROGRESS.md and lock files under locks/*.lock—are reserved exclusively for the central Coordinator agent.

Scenario S02 File Ownership: The S02 sub-agent holds exclusive write authority over pack code in app/packs/files_docs/*.py and test files in tests/packs/test_files_docs.py and tests/integration/test_combo_s01_s02.py. The security audit scope covers math gate integrity, sandbox boundaries, and Excel formula injection protection, while the Coordinator retains exclusive ownership of locks/etl.lock and PROGRESS.md.

Scenario S03 File Ownership: The S03 sub-agent holds exclusive write authority over app/packs/media_video/*.py and ui/media_previewer.py, along with test suites tests/packs/test_media_pipeline.py and tests/integration/test_combo_s01_s03.py. The security audit scope covers FFmpeg parameter escaping and sub-process path injection prevention, with the Coordinator retaining ownership of locks/media.lock and PROGRESS.md.

Scenario S04 File Ownership: The S04 sub-agent manages pack modules in app/packs/social_growth/*.py and app/engine/outcome_analytics.py, paired with test suites in tests/packs/test_social_growth.py and tests/integration/test_combo_s01_s03_s04.py. Security audits evaluate HMAC publish gate verification and egress proxy bearer token routing, with the Coordinator controlling locks/social.lock and PROGRESS.md.

Scenario S05 File Ownership: The S05 sub-agent owns scraping and analysis modules including app/packs/browser_scraping/tiered_fetcher.py, app/packs/browser_scraping/demo_recorder.py, app/engine/fuzzy_har.py, app/engine/chaos_injector.py, and app/packs/triggers/visual_radar.py. Associated test suites are tests/packs/test_scraping_chaos.py and tests/integration/test_combo_s01_to_s05.py. Security reviews focus on hermetic network replay and preventing data leaks, with the Coordinator managing locks/browser.lock and PROGRESS.md.

Scenario S06 File Ownership: The S06 sub-agent controls orchestration and comms modules including app/engine/event_bus.py, app/core/power_session.py, app/core/catchup_queue.py, app/packs/comms_crm/imap_smtp.py, and app/packs/comms_crm/calendar_sync.py, tested via tests/packs/test_overnight_ops.py and tests/integration/test_combo_s02_s06.py. Security reviews focus on draft email isolation and power API safety, while the Coordinator controls locks/comms.lock and PROGRESS.md.

Scenario S07 File Ownership: The S07 sub-agent manages outreach logic in app/packs/comms_crm/crm_sync.py and app/packs/comms_crm/outreach_guard.py, validated by tests/packs/test_lead_outreach.py and tests/integration/test_combo_s05_s06_s07.py. Security reviews verify Tier Three HMAC transmission guards, while the Coordinator retains locks/comms.lock and PROGRESS.md.

Scenario S08 File Ownership: The S08 sub-agent owns desktop automation files including app/core/input_mutex.py, app/core/dpi.py, app/packs/business_ops/screen_copilot.py, app/ui/copilot_overlay.py, app/packs/business_ops/uia_driver.py, and app/packs/browser_scraping/session_guards.py. Test suites include tests/packs/test_uia_and_mutex.py and tests/integration/test_combo_s05_s08.py. Security reviews evaluate hook cleanup on release, UIPI compliance, and UAC elevation handling, with the Coordinator managing locks/ops.lock and PROGRESS.md.

Scenario S09 File Ownership: The S09 sub-agent holds exclusive ownership over app/packs/dev_git/*.py and test suites tests/packs/test_dev_git.py and tests/integration/test_combo_s06_s09.py. Security reviews assess worktree isolation and change gates on dependencies or database schemas, with the Coordinator managing locks/dev.lock and PROGRESS.md.

Scenario S10 File Ownership: The S10 sub-agent manages app/core/intrusion_shield.py and app/core/bug_bundle.py, evaluated via tests/security/test_intrusion_shield.py and tests/integration/test_milestone_wave1_e2e.py. Security reviews verify anti-lockout network allowlists, strict prohibitions against automated file deletion, and diagnostic data sanitization, while the Coordinator retains exclusive control over locks/shield.lock and PROGRESS.md.
