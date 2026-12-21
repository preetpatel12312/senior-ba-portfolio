# Gap Analysis — As-Is vs. To-Be Capabilities

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `STR-GAP-001` | 1.0 | Approved | Preet Patel, Senior BA | 2026-01-29 |

---

## 1. Purpose
This gap analysis compares Northstar Commercial Bank’s **current-state (As-Is)** SME lending operations against the **target-state (To-Be)** architecture required to achieve `OBJ-01` through `OBJ-06`. Gaps are rated **Critical**, **High**, or **Medium** to directly inform MVP scope prioritization and change management effort.

---

## 2. Capability Comparison Matrix

| ID | Capability Domain | Dimension | As-Is State (FY2025) | To-Be State (Release 1.0) | Gap Rating | Closing Artifact / Solution |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| `GAP-01` | Application Intake & UX | Process / Tech | Static PDF downloaded from website, emailed to RM, manually re-keyed into CRM (avg 38 min/app; 11% typo rate). | Responsive web portal w/ save-and-resume, real-time EIN/address validation, auto-prefill, e-Sign (`DocuSign`). | **High** | `BR-01`, `FR-01`–`FR-03`, Wireframes |
| `GAP-02` | Document Collection & Verification | Process / Data | Borrowers email scans of tax returns & bank statements; no automated completeness or tamper check (34% rework). | OAuth bank-account aggregation (instant 12-mo cash flow) + fallback OCR upload with instant quality validation. | **High** | `BR-02`, `FR-04`–`FR-05` |
| `GAP-03` | KYB / Beneficial Ownership (UBO) | Compliance / Data | Analysts manually pull Secretary of State PDFs & store UBO names in free-text CRM notes (**18% audit defect**). | Automated KYB API orchestration; structured `beneficial_owner` entity capturing ≥25% equity & control person w/ immutable timestamps. | **Critical** | `BR-03`, `BRL-01`–`BRL-03`, ERD |
| `GAP-04` | AML / Sanctions / PEP Screening | Compliance | Batch check run once daily at 6 PM; hits resolved via email chain with no SLA or evidence link. | Real-time screening at submission + continuous re-screening on payout; SLA-tracked workbench queue with auditable disposition codes. | **Critical** | `BR-04`, `DT-01`, `FR-07`–`FR-08` |
| `GAP-05` | Credit Decisioning & Policy Control | Tech / People | Hard-coded Excel calculator + email approvals; policy changes take 6–8 weeks IT backlog & lack version control. | Externalized, versioned Rules Engine (`BRL-05`–`BRL-10`) producing `Approve / Refer / Decline` + Reg B reason codes. | **High** | `BR-05`, `DT-02`, `FR-09`–`FR-10` |
| `GAP-06` | Exception Management | People / Process | Spread across Outlook, SharePoint, and CRM tasks; no single queue or escalation visibility. | Unified Underwriter & Compliance Workbench with risk-based routing, dual-control for >\$250K, and breach alerts. | **High** | `BR-06`, `FR-11`–`FR-12` |
| `GAP-07` | Loan Disbursement & Settlement | Tech / Ops | Manual treasury file uploaded at 3 PM daily for T+1/T+2 ACH; zero duplicate-payout guardrails across retries. | Real-time FedNow/RTP for eligible loans ≤\$100K + automatic ACH fallback; strict `Idempotency-Key` enforcement. | **High** | `BR-08`, `API-04`, `FR-14` |
| `GAP-08` | Core Banking & Data Lineage | Data / Tech | Unreconciled spreadsheets between CRM, underwriting tool, and Core Ledger; no single `application_id` lineage. | Canonical `Lending Hub` database with Source-to-Target Mapping, event outbox, and daily 3-way reconciliation report. | **Critical** | `BR-09`, STM Mapping, ERD |
| `GAP-09` | Audit Trail & Regulatory Reporting | Compliance | Fragmented logs (< 1 yr online); compiling an exam sample takes 4 staff-days per request. | Immutable, append-only WORM audit log (7-yr retention); one-click Case Evidence Pack PDF/JSON export. | **Critical** | `BR-10`, `NFR-07` |
| `GAP-10` | Funnel & Portfolio Analytics | Data / Mgmt | Monthly static Excel pack built 12 days after month-end; abandonment stage invisible. | Near-real-time Snowflake dashboard tracking `KPI-01`–`KPI-10` (funnel drop-off, STP %, SLA breaches, vintage 90+ DPD). | **Medium** | `BR-12`, Reporting & KPI Spec |
| `GAP-11` | Staff Skills & Operating Model | People | RMs act as data-entry clerks; underwriters spend 60% time chasing documents instead of complex credit analysis. | Shift RMs to advisory/high-touch >\$250K deals; upskill underwriters on exception workbench & rule-tuning. | **Medium** | SOP & Change Management Plan |

---

## 3. Root-Cause Summary (Why Legacy Fixes Failed)
A previous 2024 CRM customization project failed to close `GAP-03` and `GAP-08` because it treated the symptom (UI forms) without introducing:
1. A **structured canonical data model** (enforcing UBO completeness at schema level).
2. A **decoupled business-rules layer** (preventing hardcoded compliance logic).
3. An **idempotent integration boundary** between onboarding, compliance, and core ledger.

---

## 4. Transition States & Migration Strategy
Because Northstar cannot halt lending for a big-bang cutover, the transition uses **3 controlled states**:

1. **Transition State 1 — Dual-Run Pilot (Weeks 24–27):**
   * New portal handles 10% invited clean SME applications (≤\$250K); legacy pipeline finishes existing queue.
   * Shadow reconciliation compares automated KYB/credit outcomes against manual underwriter review for the first 100 loans.
2. **Transition State 2 — Active Queue Cutover (Weeks 28–31):**
   * All *new* SME submissions enter InstantPay Shield; legacy applications in-flight < 90 days are migrated via ETL (`STM-01`) with exception triage.
   * Legacy intake PDF link redirected with 30-day sunset banner.
3. **Transition State 3 — Full Target State & Decommission (Week 36+):**
   * Read-only archive of legacy underwriting SharePoint folders (retained 7 years for regulatory discovery).
   * Standalone credit-bureau desktop licenses terminated (\$240K/yr savings).
