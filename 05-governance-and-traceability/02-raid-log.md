# RAID Log (Risks, Assumptions, Issues & Dependencies)

| Document ID | Version | Last Reviewed | Owner | Forum |
| :--- | :--- | :--- | :--- | :--- |
| `GOV-RAID-001` | 1.8 | 2026-09-18 | Preet Patel, Senior BA | Bi-Weekly Steering Committee |

> **Scoring:** `Score = Likelihood (1–5) × Impact (1–5)` · `15–25` **Red** · `8–14` **Amber** · `1–7` **Green**

---

## 1. Risks (`RSK-##`)
| ID | Description | L | I | Score | Trigger / Early Indicator | Mitigation & Contingency Plan | Owner | Status |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :---: |
| `RSK-01` | Legacy Core API throttles at 25 TPS during peak Monday morning disbursement waves. | 4 | 4 | **16 (R)** | Core latency > 2s or HTTP `429`/`503` > 2% | Implemented transactional outbox + token-bucket queue (`FR-15`) + nightly 3-way recon. Contingency: stagger ACH batch posting window. | Arch Lead | Mitigated → **Green** |
| `RSK-02` | FinCEN / regulatory BOI threshold updates mid-project causing rework. | 3 | 5 | **15 (R)** | Draft rule published by Treasury/FinCEN | Decoupled ownership threshold into configurable param (`BRL-02`) via `CR-004` so 25%→10% switch needs no code release. | CCO / BA | Mitigated → **Green** |
| `RSK-03` | Instant payout (FedNow/RTP) increases fraud loss velocity (irreversible funds). | 3 | 5 | **15 (R)** | First-party fraud alert > 0.3% of volume | Capped instant rail at \$100K, required ownership score ≥0.85, 30-day velocity cap (`BRL-12`), step-up MFA. Kill-switch disables FedNow → ACH in <5 min. | CISO / Treasury | Controlled (**Amber**) |
| `RSK-04` | Bank aggregator OAuth coverage gaps push >30% applicants to slow PDF fallback. | 3 | 3 | **9 (A)** | `KPI-04` Bank-Link < 70% in Pilot Week 2 | Added smart OCR PDF parser with instant quality checks (`FR-05`) so fallback still finishes in < 1 day. | PO / UX | Monitoring |
| `RSK-05` | Relationship Managers bypass portal and keep emailing PDFs (hurting `OBJ-02`). | 3 | 3 | **9 (A)** | >10% deals initiated offline after GA | Built immutable RM referral commission tracking (`BR-14`/`US-103`) + 30-day PDF link sunset. | VP Lending | Closed |
| `RSK-06` | Credit auto-approval model loosens credit quality beyond 2.2% 90+ DPD. | 2 | 5 | **10 (A)** | Early-payment default (30+ DPD first 60d) > 1.8% | Conservative DSCR truncation (`DEC-004`), 100-loan shadow run in Pilot, monthly vintage monitoring (`KPI-09`), instant STP cap reduction lever. | Chief Credit | Monitoring |

---

## 2. Assumptions (`ASM-##`)
| ID | Assumption | Validation Date / Method | Status |
| :---: | :--- | :--- | :---: |
| `ASM-01` | KYB/AML vendor maintains ≥99.9% uptime and passes SOC2 Type II InfoSec review by Week 8. | Completed Week 7 (99.94% historical) | ✅ Validated |
| `ASM-02` | Settlement bank maintains \$100K FedNow/RTP transaction limit across 2026. | Confirmed in SLA addendum | ✅ Validated |
| `ASM-03` | Ops allocates 2 Senior Underwriters at 50% capacity for refinement & UAT. | Named resources assigned Week 3 | ✅ Validated |
| `ASM-04` | ≥70% of SME applicants accept OAuth read-only bank linking. | Pilot hit **74.2%**; validated | ✅ Validated |

---

## 3. Issues (`ISS-##` — Realized Problems & Resolutions)
| ID | Date Opened | Issue Description | Impact | Resolution / Action | Owner | Status |
| :---: | :---: | :--- | :--- | :--- | :--- | :---: |
| `ISS-01` | 2026-05-12 | Legacy CRM contained 148 active deals with **free-text UBO notes** missing DOB or equity %. | Blocked automated ETL migration for 22% of queue. | Updated `STM-06`: staged records without auto-trust; Ops ran 3-day outreach sprint before cutover. | BA / UW Ops | Closed |
| `ISS-02` | 2026-07-24 | Sandbox FedNow simulator returned intermittent `504` causing duplicate ACH fallback in early QA test! | Critical double-pay bug caught pre-UAT. | Root cause fixed via `DISBURSEMENT_RECONCILING` state + mandatory `API-05` status query (`DEC-005`, `UAT-013`). | Arch / QA | Closed |
| `ISS-03` | 2026-08-08 | Bounced Reg B decline email for `@invalid-domain` left notice stuck in retry loop. | Risk of breaching 30-day statutory Reg B deadline. | Added 3-retry cap → auto-creates Ops **Postal Mail Fallback Task** tracked in `KPI-08`. | Legal / Eng | Closed |

---

## 4. Dependencies (`DEP-##`)
| ID | Dependency | Providing Team | Needed By | Status | Impact if Late |
| :---: | :--- | :--- | :---: | :---: | :--- |
| `DEP-01` | Enterprise SSO / MFA roles configured (5 RBAC groups) | Enterprise IAM | Week 12 | ✅ Done | Blocks Workbench QA |
| `DEP-02` | Snowflake CDC pipeline + PII masking views | Data Platform | Week 20 | ✅ Done | Delays `KPI-01`–`KPI-10` |
| `DEP-03` | Approved Reg B Notice & Loan Agreement templates | Legal / Fair Lending | Week 18 | ✅ Done | Blocks e-Sign & UAT-010 |
| `DEP-04` | FedNow production routing whitelist & liquidity account | Treasury / Partner Bank | Week 28 | ✅ Done | R1.1 GA falls back to ACH |
