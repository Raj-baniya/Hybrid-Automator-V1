# PLAN 00 — Hybrid Automator Master Sequential Execution Index & Pre-Flight

**Purpose:** Single sequential execution order from Phase 0 through all 30 Scenarios (`S01`–`S30`) and Stage C Commercial Deployment.
**Target Workspace:** `C:\Projects\hybrid_automator` | **OS:** Windows 10/11 x64 | **Python:** `3.11.x` | **Default Mode:** Perfection / Frontier-First (`QualityMode="perfection"`, with `balanced` and `local_only` selectable).
**Rule:** Execute strictly in numerical order. Never unlock Step `N+1` until Step `N` passes the 6-Step Verification Gate + 3-Loop Stability Engine + Founder `[GREEN CHECK]`.

---

## 1. Phase 0 — Pre-Flight Workspace Freeze (Run Before Line 1 of Code)

Verify every prerequisite on your Windows PC before creating `feat/s00-core-harness`:

```powershell
# 1. Verify toolchain versions
python --version          # Must be 3.11.x
uv --version              # Package & lockfile resolver
git --version             # >= 2.25
ffmpeg -version           # Or bundled via imageio-ffmpeg

# 2. Verify Antigravity 2.0 repo governance files exist
$Required = @(
  "GEMINI.md",
  "PROGRESS.md",
  ".gitignore",
  ".agents\rules\core-security.md",
  ".agents\rules\media-ffmpeg.md",
  ".agents\rules\finance-decimal.md",
  ".agents\rules\git-and-tests.md",
  ".agents\agents\core-builder.md",
  ".agents\agents\pack-builder.md",
  ".agents\agents\test-engineer.md",
  ".agents\agents\security-verifier.md"
)
$Required | ForEach-Object { if (-not (Test-Path $_)) { throw "Missing: $_" } }
Write-Host "Phase 0 Pre-Flight OK" -ForegroundColor Green
```

**Antigravity IDE Settings Lock:**
- **Sandbox Mode:** `ON`
- **Auto-Proceed / Turbo Mode:** `OFF`
- **Active `.agents/skills/` Count:** Keep `<= 12` active skills per stage (swap bundles per phase so routing precision stays high).
- **First Action:** Run **Prompt A (Read-Only Onboarding)** in Antigravity. Confirm it repeats all 14 Frozen Canonical Contracts without writing any file.

---

## 2. Master Sequential Execution Order (42 Steps Total)

| Seq | Plan File | Stage / ID | Branch | Mode | Milestone Tag |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 00 | `PLAN_00` | Phase 0 Pre-Flight & Prompt A | `main` | Read-Only | - |
| 01 | `PLAN_01` | **M0.1** Bootstrap & `subprocess_safe.py` | `feat/s00-core-harness` | Sequential | - |
| 02 | `PLAN_01` | **M0.2** SQLite WAL `app.db` + `data_db.py` | `feat/s00-core-harness` | 2-Lane `/swarm` | - |
| 03 | `PLAN_01` | **M0.3** DPAPI Vault, Redactor, Receipts, `Decimal` | `feat/s00-core-harness` | `/boost` | - |
| 04 | `PLAN_01` | **M0.4** AST Gate, IPC Pipe, Job Object, Egress, Undo | `feat/s00-core-harness` | `/boost` | - |
| 05 | `PLAN_01` | **M0.5** Frontier Router, `SpecCard`, Compiler, Telegram | `feat/s00-core-harness` | 3-Lane `/swarm` | - |
| 06 | `PLAN_01` | **M0.6** Thin `PySide6` UI + Hello-Security Proof | `feat/s00-core-harness` | 3-Lane `/swarm` | `v0.1.0-stage0` |
| 07 | `PLAN_02` | **S01** Client E-Commerce Gifting Proof (Dual Prompt) | `feat/s01-client-gifting` | 4-Lane `/swarm` | `v0.2.0-s01-client` |
| 08 | `PLAN_02` | **S02** Invoice, Receipt, Line Reader & Tally XML | `feat/s02-invoice-accounting` | `/swarm` | - |
| 09 | `PLAN_02` | **S03** Raw Footage to Published Video Pipeline | `feat/s03-video-pipeline` | `/swarm` | - |
| 10 | `PLAN_02` | **S04** Instagram Growth & YouTube Operator | `feat/s04-ig-yt-growth` | `/swarm` | - |
| 11 | `PLAN_02` | **S05** Competitor War Room (HAR + Chaos + SSIM) | `feat/s05-competitor-war-room` | `/swarm` | - |
| 12 | `PLAN_02` | **S06** Overnight Pre-Work + Battery/Hotspot Guard | `feat/s06-overnight-prework` | `/swarm` | - |
| 13 | `PLAN_02` | **S07** B2B Lead Hunter & `<100ms` Reply Auto-Stop | `feat/s07-b2b-lead-hunter` | `/swarm` | - |
| 14 | `PLAN_02` | **S08** Legacy UIA Operator + Visual Screen Co-Pilot | `feat/s08-legacy-uia-portal` | `/swarm` | - |
| 15 | `PLAN_02` | **S09** Self-Healing Codebase (Git Worktrees + Aider) | `feat/s09-self-healing-code` | `/swarm` | - |
| 16 | `PLAN_02` | **S10** 0-Token Intrusion Shield + Local Skill Loader | `feat/s10-pc-threat-shield` | `/boost` | Wave 1 E2E |
| 17 | `PLAN_03` | **C.1** Offline Ed25519 Licensing & Clock Guard | `feat/stage-c-commercial` | `/boost` | - |
| 18 | `PLAN_03` | **C.2** Admin Center, Razorpay, Workspaces & Skill CDN | `feat/stage-c-commercial` | `/swarm` | - |
| 19 | `PLAN_03` | **C.3** PyInstaller + Velopack + India Cloud Signing | `feat/stage-c-commercial` | Sequential | - |
| 20 | `PLAN_03` | **C.4** Domain, CIMD & Stateless PKCE OAuth Broker | `feat/stage-c-commercial` | Sequential | - |
| 21 | `PLAN_03` | **C.5** 24/7 `ha-worker` Docker + Lease + Cloud Wizard | `feat/stage-c-commercial` | `/swarm` | - |
| 22 | `PLAN_03` | **C.6** 15-Min White-Glove Drill & Commercial E2E | `feat/stage-c-commercial` | Live VM | `v1.0.0-wave1-commercial` |
| 23-31 | `PLAN_04` | **Wave 2 (`S11`–`S19`)** Analytics, Voice, Ads, SEO, QA, Retail, MCP, Sentinels | `feat/s11-*` .. `feat/s19-*` | `/swarm` | `v1.5.0-wave2` |
| 32-42 | `PLAN_04` | **Wave 3 (`S20`–`S30`)** Legal, Pack 8, Tax, Logistics, Clinic, Scholar, Deals, IT/Doctor, 3D, Swarm/GEPA, Travel/Gov | `feat/s20-*` .. `feat/s30-*` | `/swarm` & `/boost` | `v2.0.0-wave3` |

---

## 3. Universal 6-Step Gate & 3-Loop Runner (Run After Every Single Step)

Every step must pass all 6 gates before `[AWAITING FOUNDER GREEN CHECK]`:
1. **Real Sandbox Fixtures:** Populate `C:\Temp\HA_Test_Rahul Sharma - हिंदी\<stage_id>\` (real files + deliberately corrupted/adversarial inputs).
2. **Live Compile + `DRY_RUN=1`:** Compile from natural language, verify ambiguity gate halts on missing fields, verify `DRY_RUN=1` causes 0 external mutations.
3. **Static Hygiene + Solo 3x Loop:** `ruff` + banned-pattern scan + 3 consecutive solo runs.
4. **Adversarial & OWASP `ASI01`–`ASI10` 3x Loop:** Inject escapes, unlisted domains, expired nonces, tampered files.
5. **SLO + Cross-Scenario Combo 3x + Cumulative Regression 2-3x.**
6. **Live Windows PC + Telegram Sign-Off** -> Atomic Git commits (`chore`, `feat`, `test`, `docs`) -> Rebase -> `git merge --no-ff`.

```powershell
# Copy-paste 3-Loop Verification Gate (replace <stage_id> and <combo_test>)
ruff check . ; if ($LASTEXITCODE -ne 0) { exit 1 }
ruff format --check . ; if ($LASTEXITCODE -ne 0) { exit 1 }

1..3 | ForEach-Object {
    Write-Host "Solo + Adversarial Loop $_/3" -ForegroundColor Cyan
    pytest tests/unit/<stage_id>/ tests/adversarial/<stage_id>/ -q
    if ($LASTEXITCODE -ne 0) { throw "Failed on Solo Loop $_" }
}

1..3 | ForEach-Object {
    Write-Host "Combo Loop $_/3" -ForegroundColor Yellow
    pytest <combo_test> -q
    if ($LASTEXITCODE -ne 0) { throw "Failed on Combo Loop $_" }
}

1..2 | ForEach-Object {
    Write-Host "Cumulative Regression $_/2" -ForegroundColor Green
    pytest tests/ -m "not slow" -q
    if ($LASTEXITCODE -ne 0) { throw "Regression failed on run $_" }
}
```

**2-Attempt Blocker Rule:** If any test or OS constraint fails twice on the same root cause, STOP immediately. Never weaken assertions. Write `blockers/BLOCKER_<STAGE>_<slug>.md` with redacted diagnostics and await founder direction.
