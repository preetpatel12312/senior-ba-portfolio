# Reporting, Analytics & KPI Specification

| Document ID | Version | Status | Author | BI / Data Owner | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DAT-KPI-001` | 1.0 | Approved | Preet Patel, Senior BA | VP Lending & Head of BI | 2026-03-14 |

---

## 1. Source-of-Truth & Refresh Architecture
* **Source:** Nightly + hourly micro-batch CDC from `ips_hub` (Postgres) + `core_ledger` servicing snapshots into **Snowflake (`edw_sme.mart_lending_kpis`)**.
* **Zero PII Rule:** No SSN, raw EIN, full bank account, or applicant residential address enters `edw_sme` (`NFR-12`).
* **Dashboard Audience:** Executive Lending Scorecard (daily), Ops SLA Command Center (15-min refresh), Credit Risk Vintage Deck (monthly).

---

## 2. Canonical KPI Catalog (`KPI-01` – `KPI-10`)

| ID | KPI Name | Exact Calculation Formula | Grain / Slice Dimensions | Refresh | Target / Guardrail | Linked Obj |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: |
| `KPI-01` | **STP Time-to-Fund (Median)** | `PERCENTILE_CONT(0.5) (disbursement.settled_at - app.submitted_at)` where `decision_path = 'STP'` | Weekly, loan tier, rail | Hourly | **≤ 4.0 hrs** | `OBJ-01` |
| `KPI-02` | **STP Share (%)** | `COUNT(DISTINCT funded STP apps) / COUNT(DISTINCT all funded apps)` | Weekly, state, NAICS, amount band | Daily | **≥ 55%** | `OBJ-01`, `OBJ-03` |
| `KPI-03` | **Application Abandonment Rate** | `COUNT(apps in DRAFT/EXPIRED >14d) / COUNT(all started apps)` *(step-level funnel breakdown)* | Weekly, step (`1..5`), device, RM vs direct | Daily | **≤ 20%** | `OBJ-02` |
| `KPI-04` | **Bank-Link Adoption Rate** | `COUNT(OAuth verified) / COUNT(apps reaching Step 3)` | Weekly, bank institution | Daily | **≥ 70%** | `ASM-04` |
| `KPI-05` | **Cost per Funded Loan** | `(Monthly Ops FTE + SaaS Per-Check Fees + Bureau Cost) / COUNT(funded loans)` | Monthly, segment | Monthly | **≤ \$185** | `OBJ-03` |
| `KPI-06` | **KYB/UBO Audit Defect Rate** | `COUNT(sampled files w/ missing/invalid UBO or evidence) / COUNT(audited sample)` | Quarterly (min 60 files) | Quarterly | **< 1.0%** | `OBJ-04` |
| `KPI-07` | **Compliance Queue SLA %** | `COUNT(hits resolved ≤ SLA target) / COUNT(total resolved hits)` | Daily, hit type (`OFAC/PEP/NESTED`) | 15 min | **≥ 95%** | `OBJ-04` |
| `KPI-08` | **Reg B On-Time Notice %** | `COUNT(declined apps w/ notice delivered ≤ 30d) / COUNT(declined apps)` *(internal target ≤ 24h)* | Daily, delivery channel | Daily | **100%** (≤30d) | `OBJ-04` |
| `KPI-09` | **Portfolio 90+ DPD (Vintage)** | `Outstanding principal ≥90 days past due / Originated principal` by quarterly cohort | Monthly, pricing tier, STP vs UW | Monthly | **≤ 2.2%** *(hard stop)* | `OBJ-05` |
| `KPI-10` | **Instant Rail Success & Safety** | `FedNow/RTP settled ≤ 60s / eligible attempts` **AND** `duplicate payouts count` | Daily, receiving bank | 15 min | ≥ 98% / **0 duplicates** | `OBJ-01`, `OBJ-04` |

---

## 3. Edge-Case Definitions (Preventing Metric Arguments)
* **Excluded from `KPI-01` Time-to-Fund:** Business-hours clock? **No** — measured in *calendar hours* from borrower submission to confirmed bank settlement (reflects real customer perception!). Test/internal QA apps filtered via `is_test_account = FALSE`.
* **Abandoned vs. Declined:** Applications knocked out by `DT-02` count as *Completed → Declined*, **not** abandoned in `KPI-03`.
* **Holiday / Weekend Buffer for `KPI-07`:** Compliance queue SLA timer pauses outside defined Ops hours *except* `COMPLIANCE_HARD_STOP` (2h wall-clock).

---

## 4. Executive Scorecard Layout (4 Core Views)
1. **Growth & Funnel:** Started → Submitted → Approved → e-Signed → Funded waterfall + step-level drop-off heatmap.
2. **Speed & Unit Economics:** `KPI-01` STP distribution (p50/p90), `KPI-02` STP share, `KPI-05` unit cost trend vs. \$420 baseline.
3. **Compliance & Trust:** `KPI-06` defect rate, `KPI-07` live queue SLA burn-down, `KPI-08` Reg B bounced emails requiring postal fallback.
4. **Credit & Payment Health:** Vintage `KPI-09` 90+ DPD cohorts (STP vs. UW-approved comparison), `KPI-10` FedNow/ACH mix & 3-way recon variance badge.
