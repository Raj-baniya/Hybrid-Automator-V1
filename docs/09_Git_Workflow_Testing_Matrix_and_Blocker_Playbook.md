# 09 — Git Workflow, Cross-Scenario Testing Matrix and Blocker Escalation Playbook (Pure-Prose Implementation Reference)

Document Role: Mandatory Git Operations, Multi-Run Combo Testing Matrix, Security/SLO Audit Checklists & Blocker Escalation Standard for Antigravity IDE
Target Repo: C:\Projects\hybrid_automator (Windows 10/11 x64 | Private Git Remote)
Revision Date: December 17, 2026

# 1. Core Git Branching and Protection Governance

## Protected Trunk (main)

Every commit landing on main must pass the 5-Layer Verification Gate, execute the 3-Loop Stability & Combo Engine without a single flake, and receive a documented Founder [GREEN CHECK]. Direct commits to main are rejected by local pre-commit hooks and remote branch policies. The command git push --force (and --force-with-lease) is permanently disabled on main.

## Per-Stage Branch Naming Convention

Branches must strictly reflect the assigned scope and stage identifier. For Core and Scenario Sprints, engineers must utilize the format feat/<id>-<slug> (for example, feat/s00-core-harness or feat/s01-client-gifting). Commercial launch efforts must be isolated to feat/stage-c-commercial. Post-merge remediation branches follow the pattern fix/<issue-slug>, while documentation synchronization must be named docs/<topic-slug>. Parallel coding workers operating under S09 or S29 must execute exclusively within worktree branches following the pattern worktree/worker-<id>-<slug>.

## Antigravity Terminal Safety Rule

Never whitelist blanket wildcard Git commands within IDE terminal execution profiles. Broad wildcard grants expose the local checkout to destructive operations, unreviewed history rewrites, and unauthorized automated push behavior. The Antigravity IDE terminal profile explicitly permits read-only inspections and controlled local working tree commands: git status, git diff, git log, git branch, git checkout, git add, git commit, git fetch, git pull --ff-only, and git rebase. Conversely, high-impact mutating operations—specifically git push, git merge, and git tag—are strictly gated behind mandatory, interactive human approval prompts.

# 2. Exact Per-Stage Git Lifecycle and Human-Style Atomic Commit Standard

## Stage A — Pull and Branch

Every feature, fix, or documentation update originates from a pristine, fully synchronized trunk to eliminate merge conflicts, stale baseline regressions, and detached-head drift. Engineers must confirm zero uncommitted local diffs using git status, switch to the protected trunk via git checkout main, retrieve all remote references with git fetch origin, and cleanly fast-forward local state with git pull --ff-only origin main before branching. In this sequence, git status inspects the working tree and staging index to confirm no uncommitted changes linger. Running git checkout main switches the active HEAD pointer cleanly to the protected trunk. The command git fetch origin queries the remote server to download tracking refs and commits without altering local branches. Executing git pull --ff-only origin main verifies whether main can fast-forward cleanly without generating an unexpected merge commit; if divergence exists, it short-circuits immediately. Finally, git checkout -b feat/<id>-<slug> creates and activates the new feature branch from this synchronized baseline.

git status

git checkout main

git fetch origin

git pull --ff-only origin main

git checkout -b feat/<id>-<slug>

## Stage B — Local Checkpoints

Work strictly on one modular subsystem (1 to 4 files) per development turn to avoid bloated mega-commits and maintain granular change traceability. Local intermediate checkpoints isolate atomic implementation units, making diff inspection straightforward and bisecting regressions trivial. Optional working-in-progress snapshots may be saved to the feature branch only using git add <target_files> and git commit -m "wip(<id>): checkpoint module state". Never push WIP branches to main or pollute shared remote tracking with unfinished stubs.

git add <target_files>

git commit -m "wip(<id>): checkpoint module state"

## Stage C — Mandatory Pre-Push Secret and Binary Audit

Before queueing any commit for push verification, validate index tracking against the file classification boundary. This mandatory pre-push audit serves as the frontline defense against catastrophic credential leaks, repository bloat from multi-gigabyte neural network binaries, and accidental tracking of volatile runtime artifacts that corrupt clean checkouts. The repository enforces an absolute divide between versioned repository code and excluded local runtime artifacts.

The repository must always track primary codebase assets across the following directories and manifests: core source files in app/, database migration scripts in alembic/, frozen dependency manifests in locks/*.lock, utility automation scripts in scripts/ and tools/, deployment packaging scripts and runbooks in packaging/ and packaging/docker/, full test fixtures in tests/, build configuration in pyproject.toml and .gitignore, agent operational guidelines in 00_AGENT_START_HERE.md and GEMINI.md, progress tracking in PROGRESS.md, formal technical documentation in docs/*.md, and modular agent capabilities in .agents/skills/*/SKILL.md alongside skills-lock.json.

Conversely, strict exclusion rules apply to sensitive operational files, volatile data, and compiled binaries. The following patterns are strictly blocked from being staged, tracked, or pushed: secrets and credentials such as .env*, *.key, *.pem, *.pfx, license.lic, kaggle.json, client_secret*.json, and raw API tokens matching patterns like sk-*, AIza*, KGAT_*, or ghp_*; local databases, transaction logs, and snapshots including *.sqlite, *.sqlite-wal, *.sqlite-shm, *.db, *.bak, *.habackup, *.tar.zst, and *.har; transient runtime directories such as user_data_dir/, analytics_spill/, logs/, and bug_bundles/; and heavy machine learning binaries, compiled outputs, and virtual environments such as *.onnx, *.gguf, *.pkl, *.exe, *.msi, *.nupkg, dist/, build/, .venv/, and .worktrees/.

## Stage D — Human-Style Atomic Commits (Anti-AI-Slop Standard)

Split each completed stage into 2 to 4 focused logical commits instead of a single unreviewed dump. Multi-commit atomic breakdowns prevent cognitive overload during code reviews, preserve a clean bisect history, and enforce clear separation between configuration scaffolding, core algorithmic logic, verification suites, and operational tracking. Commits must follow a predictable four-tier progression: first, a chore commit formatted as chore(<id>): dependencies, lockfiles, configs, or scaffolding; second, a feature commit formatted as feat(<id>): core implementation and runtime logic; third, a test commit formatted as test(<id>): solo unit tests and cross-scenario combo tests; and fourth, a documentation update formatted as docs(<id>): PROGRESS.md update after Founder Green Check.

Subject line formatting is governed by rigid grammatical and syntactic constraints: all messages must follow the structure <type>(<id>): <lowercase imperative summary> with an absolute limit of under 65 characters. Trailing periods are strictly prohibited. Messages must never contain raw filesystem paths. Furthermore, commit subjects must strictly exclude inflated AI buzzwords (such as comprehensive, robust, seamless, enhance, leverage, streamline, or holistic), punctuation artifacts such as em-dashes or double hyphens, and automated co-author or attribution trailers.

Rebase, Merge, and Cleanup Sequence: The command git fetch origin ensures the local repo has the latest remote tree without mutating the index. Running git rebase origin/main replays the feature branch commits cleanly atop the latest mainline commit, maintaining linear history. Running pytest tests/ -q re-verifies cumulative regressions across the entire suite post-rebase before opening the merge window. Running git checkout main and git pull --ff-only origin main updates local main safely. The command git merge --no-ff feat/<id>-<slug> -m "merge(<id>): integrate scenario package" merges the branch with an explicit non-fast-forward merge commit, preserving the branch boundary for single-revert rollbacks. Then git push origin main publishes the validated merge to the remote server, while git branch -d feat/<id>-<slug> and git push origin --delete feat/<id>-<slug> remove the completed local and remote feature branches.

# After Founder [GREEN CHECK] is received

git fetch origin

git rebase origin/main

# Re-verify cumulative test suite post-rebase

pytest tests/ -q

git checkout main

git pull --ff-only origin main

git merge --no-ff feat/<id>-<slug> -m "merge(<id>): integrate scenario package"

git push origin main

git branch -d feat/<id>-<slug>

git push origin --delete feat/<id>-<slug>



Keeping main rollback-safe via non-fast-forward merge: By merging feature branches exclusively through git merge --no-ff, Git generates an explicit merge commit holding the full stage boundary. This enables instantaneous, clean single-commit rollbacks without unwinding individual atomic feature commits.
Safe Rollback Protocol: Never force-push to main. If a regression bypasses verification, revert the merge cleanly using git revert -m 1 <merge_commit_sha>. In this rollback command, -m 1 specifies that the parent mainline commit is parent number 1, directing Git to unmerge all branch changes cleanly while preserving the unbroken history on main:

git revert -m 1 <merge_commit_sha>

git push origin main

# 3. Master 32-Stage Branch, Test Path and Milestone Tag Matrix

Stage S00 (Core Harness Foundation): Branch name is feat/s00-core-harness with commit prefix s00. Solo 3-run test suite spans tests/windows_paths/ tests/unit/ tests/security/ tests/engine/. Cross-scenario combo integration is verified against tests/integration/test_stage0_hello_security_e2e.py. Merge Gate requires full 5-Layer gate clearance, Founder Green Check, and milestone release tag v0.1.0-stage0. Key architectural invariants verified include the Pre-Warmed Sandboxed Runner Pool (< 15 ms execution spin-up latency), Dual-Speed Execution Mode (interactive sub-second UI dispatch decoupled from heavy background worker jobs), and the 3-Layer Auto-Resolving Skill Engine checks ensuring deterministic AST parsing, contract schema validation, and sandboxed skill isolation.

Stage S01 (Client Gifting Engine): Branch name is feat/s01-client-gifting with commit prefix s01. Solo 3-run test suite covers tests/packs/test_triggers.py tests/packs/test_image_studio.py tests/packs/test_video_animator.py tests/packs/test_web_commerce.py. Cross-scenario combo integration executes tests/integration/test_combo_stage0_s01.py. Merge Gate requires Dual-Prompt Live Proof and tag v0.2.0-s01-client.

Stage S02 (Invoice & Accounting Processor): Branch name is feat/s02-invoice-accounting with commit prefix s02. Solo 3-run test suite executes tests/packs/test_files_docs.py. Cross-scenario combo integration executes tests/integration/test_combo_s01_s02.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S03 (Video Pipeline Automator): Branch name is feat/s03-video-pipeline with commit prefix s03. Solo 3-run test suite executes tests/packs/test_media_pipeline.py. Cross-scenario combo integration executes tests/integration/test_combo_s01_s03.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S04 (Instagram & YouTube Growth Engine): Branch name is feat/s04-ig-yt-growth with commit prefix s04. Solo 3-run test suite executes tests/packs/test_social_growth.py. Cross-scenario combo integration executes tests/integration/test_combo_s01_s03_s04.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S05 (Competitor War Room Scraper): Branch name is feat/s05-competitor-war-room with commit prefix s05. Solo 3-run test suite executes tests/packs/test_scraping_chaos.py. Cross-scenario combo integration executes tests/integration/test_combo_s01_to_s05.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S06 (Overnight Prework Engine): Branch name is feat/s06-overnight-prework with commit prefix s06. Solo 3-run test suite executes tests/packs/test_overnight_ops.py. Cross-scenario combo integration executes tests/integration/test_combo_s02_s06.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S07 (B2B Lead Hunter): Branch name is feat/s07-b2b-lead-hunter with commit prefix s07. Solo 3-run test suite executes tests/packs/test_lead_outreach.py. Cross-scenario combo integration executes tests/integration/test_combo_s05_s06_s07.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S08 (Legacy UIA Portal Automation): Branch name is feat/s08-legacy-uia-portal with commit prefix s08. Solo 3-run test suite executes tests/packs/test_uia_and_mutex.py. Cross-scenario combo integration executes tests/integration/test_combo_s05_s08.py. Merge Gate requires 5-Layer verification and Founder Green Check. Key architectural invariants verified include the Live Desktop Co-Pilot floating bar, structured transparent PySide6 overlay annotations, scoped ElementFromPoint CacheRequest (< 20 ms resolve time), batched macro-actions (such as MS Paint continuous mouse-drag drawing without event dropping), double-Esc / < 50 ms human override emergency abort, sensitive-screen Guide Mode fallback preventing credential snooping, and automated Session-to-.haagent compilation for repeatable desktop task execution.

Stage S09 (Self-Healing Code Engine): Branch name is feat/s09-self-healing-code with commit prefix s09. Solo 3-run test suite executes tests/packs/test_dev_git.py. Cross-scenario combo integration executes tests/integration/test_combo_s06_s09.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S10 (PC Threat Shield & Wave 1 Security Cap): Branch name is feat/s10-pc-threat-shield with commit prefix s10. Solo 3-run test suite executes tests/security/test_intrusion_shield.py. Cross-scenario combo integration executes tests/integration/test_milestone_wave1_e2e.py. Merge Gate requires Wave 1 End-to-End 3-run battery validation, an automated clean-room skill grader audit confirming zero privilege escalation, and milestone approval.

Stage STC (Commercial Licensing & Distribution Launch): Branch name is feat/stage-c-commercial with commit prefix stage-c. Solo 3-run test suite covers tests/licensing/ tests/commercial/. Cross-scenario combo integration executes tests/release_e2e/test_stage_c_commercial_e2e.py. Merge Gate requires clean-VM signed installation verification, ha-worker zero-trust pairing and lease check confirmation, and milestone release tag v1.0.0-wave1-commercial. Architectural invariants rigorously verified include clean-VM signed installation runs using Azure Trusted Signing (or India-ready Cloud-HSM CA solutions such as SSL.com eSigner or Certum), high-speed skill_catalog.db.zst CDN synchronization with integrity checksum verification, and distributed ha-worker pairing handshakes under zero-trust authentication.

Stage S11 (Heavy Analytics Spill Engine): Branch name is feat/s11-heavy-analytics with commit prefix s11. Solo 3-run test suite executes tests/packs/test_heavy_analytics.py. Cross-scenario combo integration executes tests/integration/test_combo_wave2_s11.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S12 (Podcast Dubbing & Voice Synthesis): Branch name is feat/s12-podcast-dubbing with commit prefix s12. Solo 3-run test suite executes tests/packs/test_voice_dubbing.py. Cross-scenario combo integration executes tests/integration/test_combo_s03_s12.py. Merge Gate requires 5-Layer verification and Founder Green Check. Architectural invariants validated include the Full-Duplex Live Desktop Co-Pilot Streaming Bridge (via stream_bridge.py), DXcam sub-5 ms frame-diff capture, Pipecat + Silero VAD voice pipeline, ultra-low-latency ~300-600 ms act-while-you-speak loops, instantaneous voice barge-in interruption handling, and a 20-60 Hz local reflex layer for real-time visual grounding.

Stage S13 (Ad Variant Studio Multiplier): Branch name is feat/s13-ad-variant-studio with commit prefix s13. Solo 3-run test suite executes tests/packs/test_batch_variants.py. Cross-scenario combo integration executes tests/integration/test_combo_s01_s13.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S14 (Paid Ads FinOps Controller): Branch name is feat/s14-paid-ads-finops with commit prefix s14. Solo 3-run test suite executes tests/packs/test_finops_ads.py. Cross-scenario combo integration executes tests/integration/test_combo_s04_s13_s14.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S15 (SEO Counter-Content Strategist): Branch name is feat/s15-seo-counter-content with commit prefix s15. Solo 3-run test suite executes tests/packs/test_seo_engine.py. Cross-scenario combo integration executes tests/integration/test_combo_s05_s15.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S16 (Visual QA Sentinel & Browser Engine): Branch name is feat/s16-visual-qa-tester with commit prefix s16. Solo 3-run test suite executes tests/packs/test_qa_sentinel.py. Cross-scenario combo integration executes tests/integration/test_combo_s05_s08_s16.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S17 (E-Commerce Retail Expiry Sentinel): Branch name is feat/s17-ecom-retail-expiry with commit prefix s17. Solo 3-run test suite executes tests/packs/test_retail_inventory.py. Cross-scenario combo integration executes tests/integration/test_combo_s01_s02_s17.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S18 (Support MCP Memory Orchestrator): Branch name is feat/s18-support-mcp-memory with commit prefix s18. Solo 3-run test suite executes tests/mcp_2026/test_mcp_and_memory.py. Cross-scenario combo integration executes tests/integration/test_combo_s01_s18.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S19 (Bill Slasher Sentinels & Wave 2 Cap): Branch name is feat/s19-bill-slasher-sentinels with commit prefix s19. Solo 3-run test suite executes tests/packs/test_sentinels.py. Cross-scenario combo integration executes tests/integration/test_milestone_wave2_e2e.py. Merge Gate requires Wave 2 integration sign-off and milestone release tag v1.5.0-wave2.

Stage S20 (Contract Redline & Legal Review): Branch name is feat/s20-contract-redline with commit prefix s20. Solo 3-run test suite executes tests/packs/test_legal_review.py. Cross-scenario combo integration executes tests/integration/test_combo_s18_s20.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S21 (Regulatory Compliance Pack 8): Branch name is feat/s21-regulatory-pack8 with commit prefix s21. Solo 3-run test suite executes tests/packs/test_security_pack8.py. Cross-scenario combo integration executes tests/integration/test_combo_s10_s21.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S22 (Tax Autofill Vault & FinTech): Branch name is feat/s22-tax-autofill-vault with commit prefix s22. Solo 3-run test suite executes tests/packs/test_tax_and_autofill.py. Cross-scenario combo integration executes tests/integration/test_combo_s02_s22.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S23 (Shipment & Freight Logistics): Branch name is feat/s23-shipment-logistics with commit prefix s23. Solo 3-run test suite executes tests/packs/test_logistics.py. Cross-scenario combo integration executes tests/integration/test_combo_s06_s23.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S24 (Clinic Prior-Authorization Assistant): Branch name is feat/s24-clinic-prior-auth with commit prefix s24. Solo 3-run test suite executes tests/packs/test_clinical_ops.py. Cross-scenario combo integration executes tests/integration/test_combo_s08_s24.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S25 (Scholar Academic Deep Study): Branch name is feat/s25-scholar-study with commit prefix s25. Solo 3-run test suite executes tests/packs/test_scholar_engine.py. Cross-scenario combo integration executes tests/integration/test_combo_s18_s25.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S26 (Deal Sniper ROI Optimizer): Branch name is feat/s26-deal-sniper-roi with commit prefix s26. Solo 3-run test suite executes tests/packs/test_deal_sniper.py. Cross-scenario combo integration executes tests/integration/test_combo_s11_s26.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S27 (IT Doctor & Disaster Recovery): Branch name is feat/s27-it-doctor-recovery with commit prefix s27. Solo 3-run test suite executes tests/packs/test_recovery_doctor_backup.py. Cross-scenario combo integration executes tests/integration/test_combo_s18_s27.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S28 (Gaming 3D Unreal Execution Loop): Branch name is feat/s28-gaming-unreal-loop with commit prefix s28. Solo 3-run test suite executes tests/packs/test_gaming_3d.py. Cross-scenario combo integration executes tests/integration/test_combo_s08_s28.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S29 (RFP Swarm GEPA Orchestration): Branch name is feat/s29-rfp-swarm-gepa with commit prefix s29. Solo 3-run test suite executes tests/orchestration/test_swarm_gepa_kaggle.py. Cross-scenario combo integration executes tests/integration/test_combo_s09_s18_s29.py. Merge Gate requires 5-Layer verification and Founder Green Check.

Stage S30 (Citizen Travel & Government Tracker): Branch name is feat/s30-travel-gov-tracker with commit prefix s30. Solo 3-run test suite executes tests/packs/test_citizen_ops.py. Cross-scenario combo integration executes tests/integration/test_milestone_wave3_full_e2e.py. Merge Gate requires Full System E2E 3-run battery validation and final milestone release tag v2.0.0-wave3.

# 4. PowerShell 3-Loop Multi-Run Verification Commands

Execute all test loops directly inside a Windows PowerShell terminal. Every verification pipeline short-circuits immediately with an exit code of 1 upon encountering a single failing assertion or flaked execution. In PowerShell, the pipeline construct 1..3 | ForEach-Object sets up an iteration loop running exactly 3 passes, exposing the current index in the loop context variable $_. The flag -q runs pytest in quiet mode, suppressing extraneous per-test pass verbosity while maintaining full error emission. The automatic variable $LASTEXITCODE holds the integer return code of the most recently executed native Windows process or executable; comparing it via -ne 0 verifies whether the test process exited with failure. If non-zero, Write-Error logs the exact failed iteration, and exit 1 halts the entire pipeline immediately, ensuring transient flakes and intermittent failures cannot be hidden or masked by successive test suite iterations.

## Loop 1: Solo Subsystem Verification (3 Runs)

1..3 | ForEach-Object { Write-Host "Solo Verification Run $_/3" -ForegroundColor Cyan; pytest <solo_test_path> -q; if ($LASTEXITCODE -ne 0) { Write-Error "Solo suite failed on run $_"; exit 1 } }

## Loop 2: Cross-Scenario Combo Integration (3 Runs)

1..3 | ForEach-Object { Write-Host "Combo Verification Run $_/3" -ForegroundColor Cyan; pytest <combo_test_path> -q; if ($LASTEXITCODE -ne 0) { Write-Error "Combo suite failed on run $_"; exit 1 } }

## Loop 3: Full Cumulative Regression Suite (3 Runs)

1..3 | ForEach-Object { Write-Host "Full Cumulative Regression Run $_/3" -ForegroundColor Cyan; pytest tests/ -q; if ($LASTEXITCODE -ne 0) { Write-Error "Cumulative regression failed on run $_"; exit 1 } }

Note: Refer to docs/10_Detailed_Execution_and_Test_Runbook_Stage0_Wave1_StageC.md and docs/11_Detailed_Execution_and_Test_Runbook_Wave2_and_Wave3.md for each scenario's exact fixtures, test cases, and Founder Green-Check checklist.

## Layer 1 Lint, Code Formatting & AST Security Scan

Execute this comprehensive static security scanner prior to running any test suites. The check ensures ruff style adherence, format validation, and recursively scours Python files for prohibited patterns including shell invocations, runtime evals, forbidden MCP libraries, and raw credential signatures. In this command, ruff check . verifies all Python lint rules, while ruff format --check . asserts formatting adherence without rewriting files. The cmdlet Get-ChildItem -Path app,tests -Recurse -Include *.py scans all nested Python source and test files across the repository. The cmdlet Select-String applies regular expression pattern matching against file content: 'shell\s*=\s*True' catches dangerous subprocess shell elevations; 'eval\(' and 'exec\(' detect dynamic code execution vectors; 'python-magic' and 'FastMCP' guard against banned external packages; while token patterns 'sk-[a-zA-Z0-9]{20,}', 'AIza[a-zA-Z0-9_-]{35}', 'KGAT-[a-zA-Z0-9]{16,}', and 'ghp_[a-zA-Z0-9]{36}' intercept hardcoded OpenAI, Google Cloud, internal, and GitHub secret tokens:

ruff check . ; if ($LASTEXITCODE -ne 0) { exit 1 }; ruff format --check . ; if ($LASTEXITCODE -ne 0) { exit 1 }; Get-ChildItem -Path app,tests -Recurse -Include *.py | Select-String -Pattern 'shell\s*=\s*True', 'eval\(', 'exec\(', 'python-magic', 'FastMCP', 'sk-[a-zA-Z0-9]{20,}', 'AIza[a-zA-Z0-9_-]{35}', 'KGAT-[a-zA-Z0-9]{16,}', 'ghp_[a-zA-Z0-9]{36}' | ForEach-Object { Write-Error "Banned security pattern detected in $($_.Filename):$($_.LineNumber): $($_.Line.Trim())"; exit 1 }

# 5. Stuck / Blocker Escalation Template

When two successive implementation or debugging cycles fail to resolve a verification failure, halt local edits immediately. Do not loop blindly, weaken test thresholds, or bypass security rules. Under no circumstances should test assertions, timeouts, or contract schemas be modified or loosened to force a green test result. All stack traces and log segments captured for the report must be rigorously sanitized: all live secrets, authorization bearer tokens, API keys, private corporate usernames, and specific Windows local user directory paths must be replaced with placeholder tokens before submitting. Populate this template and save it to blockers/BLOCKER_<STAGE>_<slug>.md.

## 1. Metadata

Record complete runtime environment parameters and dependency locks:

Stage ID: [e.g. S08]

Feature Branch: feat/[stage-id]-[slug]

Timestamp: YYYY-MM-DD HH:MM:SS UTC

Windows Build: Windows 11 Pro 23H2 (Build 22631.----)

Python Version: Python 3.11.x x64

Key Dependency Locks: fastapi, pydantic, pytest, uiautomation

## 2. Problem Statement & Failed Verification Layer

Identify the failing gate layer (Layer 1: Lint/Types, Layer 2: Unit/Solo, Layer 3: Integration/Combo, Layer 4: Cumulative Regression, or Layer 5: Live Proof) and provide a concise, deterministic summary of the unexpected behavior, crash dump, or assertion failure.

## 3. Reproduction Command & Secret-Redacted Traceback

Execute the minimal reproduction command directly in PowerShell:

pytest <exact_path_to_test> -vv

Sanitized Traceback:

[PASTE REDACTED TRACEBACK HERE - ENSURE NO API KEYS, TOKENS, OR USER PATHS ARE EXPOSED]

## 4. Affected Files & Context

Affected repository modules must be documented explicitly alongside exact line ranges, such as app/path/to/file.py:L120-L145 and test fixture locations such as tests/path/to/test_file.py:L45-L60.

Contextual Code Segment:

# Insert relevant lines showing where the contract or execution failed

## 5. Attempt History & Failure Mechanics

Engineers must document Attempt 1, detailing the exact action taken in the implementation or mock followed by the observed outcome and why it failed to address the root issue. This must be accompanied by Attempt 2, specifying the alternative strategy attempted, the secondary failure reason observed, and why the problem remains unresolved.

## 6. Inviolable Constraints Checklist

No weakening of pytest assertions or test suites.

Frozen API contracts respected (no breaking schema signatures).

OWASP Top 10 for Agentic AI (ASI01-ASI10) preserved.

SRE SLO limits maintained (p95 latency <= 800ms, zero leaked background processes).

Pure python-magic, FastMCP, and shell=True remain completely eliminated.

## 7. Suspected Root Causes & Research Queries

Document initial technical hypotheses regarding the failure, covering potential Windows Win32/UIA handle anomalies, asynchronous timing races, or multi-process SQLite WAL locking collisions during test teardown. External research queries must also be specified, such as searching for python pywinauto/uiautomation element not found desktop window 22631 and sqlite WAL database locked during concurrent pytest worker teardown.

## 8. Resolution Log

(Reserved for Founder and implementation engineer upon research resolution)

Upon resolution, record the approved architectural fix, list the applied commit hashes, and secure the Founder sign-off and resolution date.

# 6. Post-Launch Maintenance Runbook

## Quarterly Lockfile Synchronization

Upgrade and evaluate all dependencies on a scheduled 90-day cadence to prevent dependency drift and patch upstream CVEs. First, spin up an isolated git worktree branch to keep your primary working tree pristine: git worktree add ../hybrid-deps-audit feat/deps-quarterly-refresh. Update package dependencies independently within locks/*.lock using uv. Critically, recompile specific packs independently (such as running uv pip compile pyproject.toml --extra media -o locks/media.lock) while ensuring that locks/core.lock remains completely untouched unless an explicit core audit is authorized. Following lock updates, execute the full 3-Loop verification battery across all 32 stages and confirm that packaged Velopack delta sizes remain strictly below 25 MB before publishing release deltas.

## Windows Code Signing & WDSI Submission Pipeline

Every production executable release must strictly adhere to Windows Defender and Microsoft SmartScreen compliance protocols. Sign the generated binaries, dynamic link libraries, and Velopack installer executables using Azure Trusted Signing (or equivalent India-eligible Cloud-HSM code signing options, such as DigiCert ONE or eMudhra eSigner Cloud HSM) via signtool in the automated CI runner. In this signing invocation, /v enables verbose diagnostic logging; /fd SHA256 designates the cryptographic file digest algorithm; /tr specifies the RFC 3161 compliant timestamp server URL; /td SHA256 defines the digest algorithm used by the timestamp authority; /dlib links the Azure Trusted Signing dynamic library provider; /dmc references the Azure authentication metadata configuration json; and the terminal argument points directly to the target executable:

& "C:\Program Files (x86)\Windows Kits\10\bin\10.0.22621.0\x64\signtool.exe" sign /v /fd SHA256 /tr http://timestamp.acs.microsoft.com /td SHA256 /dlib "Azure.CodeSigning.Dlib.dll" /dmc metadata.json "dist\HybridAutomator.exe"



Microsoft WDSI Submission: Submit every signed production binary to Microsoft Security Intelligence (WDSI) for proactive threat intelligence whitelisting 48 hours prior to commercial push. Confirm zero false positives for Win32/Trojan indicators.

## Zero-Telemetry Client Diagnostics & Recovery

Hybrid Automator strictly enforces zero-telemetry privacy principles across all client distributions. Field diagnostics must never rely on cloud log streaming, ambient analytics, or remote monitoring collectors. Field triage follows two disciplined protocols: first, user-exported redacted bug bundles generated via the command python -m tools.generate_bug_bundle --output .\bundle.habundle, which automatically strips raw prompt texts, API keys, personal file paths, and Windows credentials while exporting sanitized execution metadata, SQLite table schemas, and clean logs. Second, cross-SID vault restorations executed via python -m tools.vault_recovery --backup-path .\backup.habackup --target-db .\app\data\vault.sqlite --verify-sid-binding, which verifies the machine-specific DPAPI salt, decouples orphaned Windows SID bindings, cleanly recovers SQLite write-ahead log states, and validates foreign key integrity before releasing database mutex locks back to the runtime service.
