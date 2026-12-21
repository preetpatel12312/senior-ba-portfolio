# Business Requirements Document (BRD) — InstantPay Shield

| Document ID | Version | Status | Author | Business Owner | Effective Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `REQ-BRD-001` | 1.3 (Baselined) | Signed Off | Preet Patel, Senior BA | VP, Commercial Lending | 2026-02-18 |

> **Governance Note:** This BRD captures **what** Northstar Commercial Bank requires and **why**. Detailed system behavior resides in [02-frd-and-nfr-specification.md](02-frd-and-nfr-specification.md), iterative delivery slices in [03-agile-backlog-and-user-stories.md](03-agile-backlog-and-user-stories.md), and volatile policy parameters in [04-business-rules-and-decision-tables.md](04-business-rules-and-decision-tables.md).

---

## 1. Executive Context & Regulatory Drivers
InstantPay Shield modernizes SME working-capital lending (\$50K–\$500K) to meet six strategic objectives (`OBJ-01`–`OBJ-06`) and remediate **two open FY2025 Internal Audit MRAs**. Applicable regulatory frameworks:
* **BSA / AML & FinCEN CDD Rule (31 CFR § 1010.230):** Verify legal entity identity and capture Beneficial Owners (≥25% equity ownership + 1 control person).
* **OFAC Sanctions Screening:** Zero-tolerance real-time screening prior to credit commitment and prior to fund disbursement.
* **ECOA / Regulation B (12 CFR Part 1002):** Timely (≤30 days), accurate adverse action notices with specific principal decline reasons; prohibited-basis exclusion.
* **ESIGN Act / UETA:** Enforceable electronic signatures, consent disclosures, and tamper-evident PDF archival.
* **NACHA Operating Rules & FedNow/RTP Scheme Rules:** Account ownership validation, authorization retention, and instant payment finality/fraud controls.
* **GLBA / CCPA-ready Privacy Controls:** Encryption, least-privilege RBAC, PII masking, and customer data retention governance.

---

## 2. Business Requirements Catalog (`BR-01` – `BR-14`)

| ID | Priority (MoSCoW) | Requirement Statement (*The business requires the ability to…*) | Linked Obj | Source / Owner |
| :--- | :---: | :--- | :---: | :--- |
| `BR-01` | **Must** | Capture SME loan applications (\$50K–\$500K) digitally via a self-service responsive web portal with save-and-resume, guided validation, and legally binding e-signature consent. | `OBJ-01`, `OBJ-02` | VP Lending |
| `BR-02` | **Must** | Obtain 12 months of business cash-flow data via OAuth read-only bank linking, with an alternate PDF upload path featuring automated legibility and completeness checks. | `OBJ-01`, `OBJ-02`, `OBJ-03` | UW Ops Mgr |
| `BR-03` | **Must** | Automatically verify legal entity registration (Secretary of State), EIN match, and collect structured Beneficial Ownership records (≥25% equity owners + 1 control person) per FinCEN CDD rules (`CR-004` updated to support future ≥10% tier flag). | `OBJ-04` | CCO (Compliance) |
| `BR-04` | **Must** | Perform real-time OFAC/Sanctions, PEP, and adverse-media screening at application submission **and** immediately prior to disbursement, routing hits to Compliance for auditable disposition. | `OBJ-04` | CCO (Compliance) |
| `BR-05` | **Must** | Evaluate eligible applications through a **versioned, business-configurable decisioning engine** (decoupled from core application code) that assigns `Approve`, `Refer`, or `Decline` outcomes using approved credit and KYB rules. | `OBJ-01`, `OBJ-05` | Chief Credit Officer |
| `BR-06` | **Must** | Provide a unified Underwriter & Compliance Exception Workbench featuring SLA timers, evidence viewing, role-based routing, and mandatory dual-control approval for loans > \$250,000 or policy overrides. | `OBJ-03`, `OBJ-04`, `OBJ-05` | UW Ops Mgr |
| `BR-07` | **Must** | Automatically generate and deliver compliant **Reg B Adverse Action Notices** (with mapped principal reason codes) within 30 calendar days of decline and maintain ECOA fairness audit metadata. | `OBJ-04` | Legal / Fair Lending |
| `BR-08` | **Must** | Disburse approved, e-signed loans via **FedNow/RTP instant rails** when ≤ \$100,000 and destination bank is eligible, with automatic **ACH fallback** and strict duplicate-disbursement prevention. | `OBJ-01`, `OBJ-06` | Head of Treasury |
| `BR-09` | **Must** | Maintain a single canonical Lending Hub record reconciled daily against the Legacy Core Banking ledger and payment rail settlement files, with automated discrepancy alerting. | `OBJ-03`, `OBJ-04` | Finance / Arch |
| `BR-10` | **Must** | Record an immutable, tamper-evident audit trail (who, what, when, before/after, rule version, vendor response snapshot) retained for **7 years**, exportable as a one-click Exam Evidence Pack. | `OBJ-04` | Internal Audit |
| `BR-11` | **Should** | Notify SME applicants and assigned Relationship Managers (RMs) proactively via email/SMS at every lifecycle milestone, pending action, SLA breach, and funding confirmation. | `OBJ-02` | VP Lending |
| `BR-12` | **Should** | Publish near-real-time executive dashboards measuring funnel drop-off, STP %, median time-to-fund, unit ops cost proxy, compliance SLA adherence, and 90+ DPD vintage trends. | `OBJ-01`–`OBJ-06` | FP&A / Risk |
| `BR-13` | **Should** | Protect disbursement flows against account-takeover and first-party fraud using step-up MFA, bank-account ownership match, and configurable velocity limits. | `OBJ-04`, `OBJ-05` | CISO / Treasury |
| `BR-14` | **Could** | Preserve RM attribution and commission tracking on fully self-service STP loans so sales incentives remain aligned with digital adoption. | `OBJ-02`, `OBJ-06` | VP Lending |

---

## 3. Business Process Impact & Policy Governance
1. **No Override Without Reason & Second Eyes:** Credit officers may override a `Refer` (never a hard OFAC/Sanctions block), but overrides require structured reason codes and VP/Senior Credit Officer second approval.
2. **Prohibition of Free-Text Compliance Evidence:** UBO identity attributes, screening hits, and ownership percentages must be captured as typed, validated fields (`GAP-03` closure).
3. **Rule Deployment SLA:** Business-approved updates to credit thresholds or KYB risk scores must be deployable in **≤ 3 business days** via versioned rules configuration without a full application release.

---

## 4. Assumptions Specific to Requirements
* Legal approves standard loan agreement and Reg B templates prior to Sprint 6 (`DEP-03`).
* Existing `DocuSign` enterprise account supports embedded signing sessions within the responsive portal.
* RMs will not submit offline PDFs after the 30-day transition sunset window (`03-gap-analysis-as-is-vs-to-be.md`).

---

## 5. BRD Formal Sign-Off Block
| Role | Name | Decision | Date | Conditions / Notes |
| :--- | :--- | :---: | :---: | :--- |
| Business Sponsor (VP, Commercial Lending) | `[Sponsor Name]` | Approved | 2026-02-18 | MVP pilot capped at ≤\$250K |
| Chief Compliance Officer | `[CCO Name]` | Approved | 2026-02-18 | Subject to pre-exam audit pack walkthrough |
| Chief Credit Officer | `[Credit Officer]` | Approved | 2026-02-17 | Dual-control mandatory >\$250K |
| Head of Engineering / Architecture | `[Arch Lead]` | Approved | 2026-02-16 | Core API rate limits tracked in `RSK-01` |
| Legal / Fair Lending Counsel | `[Counsel Name]` | Approved | 2026-02-18 | Reg B reason-code mapping required in UAT |
