# UAT Test Plan & Scenario Catalog

| Document ID | Version | Status | Author | UAT Sign-Off Owner | Execution Window |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TST-UAT-001` | 1.2 | Executed — Passed | Preet Patel, Senior BA | Underwriting Ops Manager | 2026-06-15 – 2026-07-03 (MVP) · 2026-09-07 – 2026-09-22 (R1.1) |

---

## 1. UAT Strategy, Entry & Exit Criteria
* **Environment:** Isolated `UAT` environment mirroring Production configs, sandboxed KYB/AML, `DocuSign`, Core Adapter, and FedNow simulator. **Synthetic masked test data only** (zero real customer PII).
* **Test Team:** 2 Senior Underwriters, 2 AML/Compliance Analysts, 1 Treasury Ops Lead, 1 Internal Auditor (evidence check), 2 RMs, facilitated by Senior BA + QA Lead.
* **Entry Criteria:** 100% of Sprint stories passed SIT · 0 open Sev-1 bugs · `RULESET-2026.03` loaded · SSO/RBAC (`DEP-01`) & Legal templates (`DEP-03`) live in UAT.
* **Exit Criteria (Go-Live Gate):** **100%** of Critical/Must UAT scenarios Passed · **≥95%** overall pass rate · **0 open Sev-1 / Sev-2** defects · Written sign-off from Ops, Credit, Compliance & Treasury.

### Defect Severity & Triage SLAs
| Severity | Definition | Resolution SLA | Blocks Go-Live? |
| :---: | :--- | :---: | :---: |
| **Sev-1 (Blocker)** | Double payout, OFAC bypass, PII leak, audit fail-open, data loss | **4 hours** | **Yes** |
| **Sev-2 (Critical)** | Core workflow broken, wrong Reg B code, dual-control bypass | **24 hours** | **Yes** |
| **Sev-3 (Major)** | Non-critical UI defect with documented workaround | Next sprint / pre-GA | Conditional |
| **Sev-4 (Minor)** | Cosmetic copy/alignment issue | Backlog | No |

---

## 2. UAT Scenario Matrix (`UAT-001` – `UAT-016`)

| ID | Category | Scenario & Key Test Data | Expected Result / Pass Criterion | Linked Trace | Result |
| :---: | :--- | :--- | :--- | :--- | :---: |
| `UAT-001` | Happy Path | Save mid-wizard on Step 2, close browser, resume via magic link + OTP (within 14d). | Restores all inputs; status stays `DRAFT`; welcome & status emails contain zero PII. | `BR-01`, `FR-01`, `US-101` | ✅ Pass |
| `UAT-002` | Negative / Boundary | Submit second app with same EIN within 30 days; also test reducing approved \$180K draw to \$95K before e-Sign. | Dup blocked with `409 DUPLICATE_ACTIVE_APP`; amount reduction regenerates note w/o re-pulling bureau & flips rail badge to `FEDNOW`. | `FR-02`, `FR-13`, `US-401` | ✅ Pass |
| `UAT-003` | Happy Path | Link mock checking account via OAuth with matching Legal Name & 12-mo cash flow. | `VERIFIED`, `ownership_match_score >= 0.85`, DSCR computed accurately. | `BR-02`, `FR-04`, `US-102` | ✅ Pass |
| `UAT-004` | Negative | Select PDF fallback → upload (a) password-protected PDF, (b) 16 MB PDF, (c) blurry scan. | All 3 rejected synchronously (<5s) with actionable hints; nothing persisted to S3 WORM. | `FR-05`, `US-102` | ✅ Pass |
| `UAT-005` | Boundary (`CR-004`) | Enter 2 owners summing to **110%** equity; then fix to **60% + 40%**; also test "No ≥25% owner" + 1 Control Person. | 110% blocked; 100% passes; "No ≥25%" enforces exactly 1 Control Person with complete KYC fields. | `BR-03`, `BRL-02`, `US-201` | ✅ Pass |
| `UAT-006` | Compliance (`CR-004`) | Enter `LEGAL_ENTITY` owner holding 25% equity; flip high-risk config flag in UAT to **10%**. | Flags `COMPLEX_STRUCTURE` → routes to KYB Specialist queue (`DT-01 R5`). Config flag updates prompt label w/o deploy. | `CR-004`, `FR-03` | ✅ Pass |
| `UAT-007` | Compliance / Fraud | Trigger fuzzy PEP/OFAC score **0.87** (`DT-01 R3`); attempt closing hit without rationale/evidence. | Routes to `COMPLIANCE_HOLD` (4h SLA); portal displays neutral review text (anti-tipping-off); save blocked without rationale + evidence doc. | `BR-04`, `FR-07`, `FR-08`, `US-202` | ✅ Pass |
| `UAT-008` | Security / Hard Stop | Trigger exact SDN hit **0.97** (`DT-01 R1`); attempt API disbursement override as Admin. | Permanent `COMPLIANCE_HARD_STOP`; payout blocked across UI & API; BSA Officer alert fired. | `DT-01`, `FR-07` | ✅ Pass |
| `UAT-009` | Boundary (`DEC-004`) | Clean SME with Score `760`, **DSCR `1.349`**, NSFs `0`, Amount `\$180K` (plus clean `1.62` Tier A control). | `1.349` **truncates to `1.34`** → routes to **`REFER_UNDERWRITER`** (`C9`), NOT `AUTO_APPROVED` (`C7`). Control hits Tier A (`C6`). | `BR-05`, `DT-02`, `DEC-004` | ✅ Pass |
| `UAT-010` | Regulatory (Reg B) | Decline via `Time in Business = 8 mo` & `DSCR = 0.95`; simulate bounced borrower email (`ISS-03`). | Auto-generates Reg B PDF w/ `AA-01` & `AA-03`; after 3 bounce retries, creates Ops **Postal Mail Fallback Task**. | `BR-07`, `FR-10`, `US-301` | ✅ Pass |
| `UAT-011` | RBAC / Dual Control | Loan for **\$320,000** (`C8`); Underwriter A (with dual Maker+Checker role) tries self-approval; concurrent claim test. | Self-approval blocked `403 DUAL_CONTROL_VIOLATION` + audit event; concurrent claim triggers `409 OPTIMISTIC_LOCK_CONFLICT`. | `BR-06`, `FR-12`, `US-302` | ✅ Pass |
| `UAT-012` | Happy Path (R1.1) | E-signed **\$75,000** loan, eligible routing number, fresh OFAC (<24h), velocity OK. | Settles via **FedNow** (`SETTLED`), `rail_reference` stored, Core booking event queued, receipt sent. | `BR-08`, `FR-14`, `US-402` | ✅ Pass |
| `UAT-013` | Resilience / Double-Pay | Simulate **FedNow `504` timeout** + replay identical `Idempotency-Key` + test stale OFAC (>24h). | Enters `DISBURSEMENT_RECONCILING` (**zero blind ACH fallback!**); replay returns cached response; stale OFAC blocks `422 PREFLIGHT_OFAC_STALE`. | `API-04`, `API-05`, `DEC-005` | ✅ Pass |
| `UAT-014` | Integration / Recon | Simulate Core maintenance **`503`** during funding; inject \$1.00 test mismatch in settlement file. | Buffers cleanly in `PENDING_LEDGER_POST`, posts on recovery; 3-way recon raises Sev-2 ticket by 07:30 ET. | `BR-09`, `FR-15`, `STM-12` | ✅ Pass |
| `UAT-015` | Audit & Fail-Closed | Export `Exam Evidence Pack` as Auditor; simulate WORM Audit Store offline; scan app logs for test SSN/EIN. | ZIP + SHA-256 manifest exports <15s; approval returns `503 AUDIT_UNAVAILABLE` (fail-closed); **0 raw PII** found in logs (`NFR-12`). | `BR-10`, `FR-17`, `DEC-008`, `US-203` | ✅ Pass |
| `UAT-016` | Analytics & RM | Submit app with `?ref=RM-4021` & invalid `?ref=BAD-99`; verify Snowflake dashboard refresh. | Valid code locked immutably; invalid code logs warning without blocking borrower; `KPI-01`–`KPI-10` reconcile to staging DB. | `BR-12`, `BR-14`, `US-103` | ✅ Pass |

---

## 3. UAT Sign-Off Summary
* **MVP Executed:** 12 / 12 MVP cases Passed · 0 open Sev-1/Sev-2 · 3 minor copy Sev-3 logged to Sprint 10.
* **R1.1 GA Executed:** 16 / 16 total Passed (post-fix of `ISS-02` & `ISS-03`). **Approved for Production Launch.**
