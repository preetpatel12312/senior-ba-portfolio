# Vision & Scope Document / Project Charter — InstantPay Shield

| Document ID | Version | Status | Author | Sponsor | Effective Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `STR-VS-001` | 1.1 | Baseline Approved | Preet Patel, Senior BA | VP, Commercial Lending | 2026-01-22 |

---

## 1. Product Vision Statement
> **For** US-based Small and Medium Enterprises seeking \$50K–\$500K in working capital **who** cannot afford a two-week wait across fragmented email/PDF requests, **InstantPay Shield** is a digital SME lending and verified-disbursement platform **that** delivers compliant credit decisions and same-day funding in hours—unlike our legacy manual process and slow regional competitors—**while** maintaining zero tolerance for AML/KYC gaps and bank-grade auditability.

---

## 2. Charter Summary & Authorization
* **Program Code:** `NSB-2026-IPS`
* **Business Sponsor:** VP, Commercial Lending (Accountable for `OBJ-01`, `OBJ-02`, `OBJ-06`)
* **Risk Co-Sponsor:** Chief Compliance Officer (Veto authority on `OBJ-04` and Go-Live gate)
* **Delivery Lead:** Senior Product/Delivery Manager (Agile Release Train + Gate tracking)
* **Authorized Budget:** \$2.65M CapEx (see Base Case in [01-business-case.md](01-business-case.md))
* **Target Milestones:**
  * **Discovery & Design Freeze:** Week 6 (2026-03-06)
  * **MVP Pilot (Internal + 10% Invited SMEs, Regional):** Week 24 (2026-07-10)
  * **Regulatory Pre-Exam Audit Check:** Week 30 (2026-08-21)
  * **General Availability (100% Footprint):** Week 36 (2026-10-02)

---

## 3. Scope Boundaries

### 3.1 In Scope — Release 1.0 (MVP + GA)
1. **Self-Service SME Application Portal** — Web responsive onboarding (desktop + mobile web), save-and-resume, e-signature, document upload with OCR check, real-time status tracker.
2. **Automated KYB/KYC & AML Orchestration** — Secretary of State registry verification, EIN match, Beneficial Ownership (≥25% equity + control person) capture, OFAC/PEP/Sanctions screening, adverse media check.
3. **Externalized Credit & Risk Decision Engine** — Integration with commercial credit bureau, bank-account cash-flow aggregator (OAuth read-only), automated scoring tiers (`Approve`, `Refer to Underwriter`, `Decline`).
4. **Underwriter & Compliance Workbench** — Unified exception queue, side-by-side evidence viewer, SLA timers, dual-approval workflows, reason-code capture (Reg B adverse action).
5. **Automated Disbursement & Rail Fallback** — Real-time FedNow/RTP payout for loans ≤ \$100,000 (eligible participating banks), automated Same-Day/Standard ACH fallback for > \$100,000 or non-participating routing numbers, idempotent posting to Core Banking.
6. **Data Migration & Governance** — Migration of active in-flight SME applications (< 90 days) and historical audit metadata for active loans; immutable 7-year audit log; executive KPI dashboard.

### 3.2 Explicitly Out of Scope (Release 1.0)
| Excluded Item | Rationale | Future Phase |
| :--- | :--- | :--- |
| Secured / Real-Estate Backed Loans & SBA 7(a) | Requires collateral appraisal & federal SBA workflow integration | Phase 2 (Q2 2027) |
| Loans > \$500,000 or Syndicated Credit | Requires formal Credit Committee memos beyond STP risk appetite | Phase 3 / Stays Manual |
| Native iOS / Android Mobile App | Responsive web covers 94% of applicant traffic without app-store cycle | Deferred |
| International / Non-US Entities | Cross-border KYB/FX/FATCA compliance outside MRA timeline | Deferred |
| Core Banking Ledger Replacement | Explicitly rejected in `DEC-001` due to cost and MRA deadline | Not Planned |
| Post-Funding Collections / Restructuring Module | Existing servicing platform meets current needs | Phase 2 Evaluation |

---

## 4. Phased Release Roadmap
```mermaid
flowchart LR
    P0["Phase 0: Discovery<br/>Weeks 1–6<br/>BRD, Rules, API Specs"] --> P1["Release 1.0 MVP Pilot<br/>Weeks 7–24<br/>US Entities, ≤$250K, 10% traffic"]
    P1 --> G{"Stage-Gate 2<br/>Zero P1 Audit Gaps<br/>90+ DPD Check"}
    G -->|Go| P2["Release 1.1 GA<br/>Weeks 25–36<br/>Up to $500K, FedNow/RTP, 100%"]
    P2 --> P3["Phase 2 (2027)<br/>SBA 7(a), Deposit Cross-Sell<br/>AI Doc Assist"]
```

---

## 5. Key Constraints & Assumptions
### Constraints (Non-Negotiable)
* **`CON-01` (Regulatory Deadline):** Open FY2025 MRAs must have demonstrable remediation evidence uploaded to Internal Audit **≥ 45 days before** the Q4 2026 OCC/FDIC exam window.
* **`CON-02` (Data Residency):** All PII, tax documents, and credit bureau payloads must reside strictly in US regions (`us-east-1` / `us-west-2` DR).
* **`CON-03` (Core Ledger Immutable):** Legacy Core Banking SOAP/REST adapter cannot be refactored during Release 1.0; lending hub must conform to its batch/async posting window and idempotency keys.
* **`CON-04` (Accessibility):** External SME portal must conform to **WCAG 2.1 Level AA**.

### Critical Assumptions (Tracked in [RAID Log](../05-governance-and-traceability/02-raid-log.md))
* **`ASM-01`:** Selected KYB/AML SaaS vendor achieves ≥ 99.9% uptime SLA and completes InfoSec review by Week 8.
* **`ASM-02`:** FedNow/RTP settlement bank partner maintains \$100K per-transaction instant limit throughout 2026.
* **`ASM-03`:** Commercial Lending Ops allocates 2 dedicated Senior Underwriters (50% capacity) for rule calibration, story refinement, and UAT execution.
* **`ASM-04`:** ≥ 70% of target SME applicants agree to read-only OAuth bank-account linking instead of uploading 12 months of PDF bank statements.

---

## 6. Dependencies on External Programs
* **Enterprise IAM Program (Okta/Entra ID):** SSO/MFA integration for internal underwriter & compliance roles (`DEP-01`).
* **Data Warehouse Team:** Nightly CDC feed into enterprise Snowflake analytics layer for `KPI-01`–`KPI-10` (`DEP-02`).
* **Legal & Fair Lending Team:** Approval of automated Adverse Action (Reg B) notice templates and ECOA model fairness testing (`DEP-03`).
