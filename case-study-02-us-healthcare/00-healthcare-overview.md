# Case Study 2: **CareBridge Verify** — HIPAA Telemedicine & Payer Eligibility Modernization

> **Author:** Preet Patel — Senior Business Analyst & Project Manager  
> **Disclaimer:** *CareBridge Health* and *CareBridge Verify* are a **fictional, sanitized portfolio case study** illustrating Senior Business Analysis mastery in US Healthcare (HIPAA), telemedicine workflows, and payer integrations (**UnitedHealthcare / UHC**, **Availity**, **X12 270/271 & 837/835** concepts). No proprietary employer, client, or patient data is disclosed.

---

## Executive Snapshot
| Attribute | Summary |
| :--- | :--- |
| **Institution** | CareBridge Health (fictional multi-state virtual-care & outpatient clinic group, 420 providers, 18 states) |
| **Business Problem** | Staff spent **17.8 min/visit** manually checking insurance across payer portals & phone queues, driving **14.2% eligibility-related claim denials**, **\$610K/yr** in rework/write-offs, delayed telemedicine start times, and HIPAA audit observations on unlogged PHI views. |
| **Solution** | Real-time automated eligibility & benefits orchestration (**Availity** clearinghouse + direct **UHC** API connector), X12 270/271 normalization, broker/organization onboarding workflows, telemedicine pre-visit copay & state-licensure checks, and immutable HIPAA audit logging. |
| **Delivery Style** | **Hybrid Agile** — HIPAA Security/BAA Stage-Gates + 2-week Scrum delivery |
| **Target Scale** | 380,000 patient visits/year · 35+ commercial payers · Multi-tenant clinic/broker onboarding |
| **Headline Outcome (90-Day PIR)** | Pre-visit verification time cut **17.8 min → 14 sec** (automated **79%** share) · Eligibility denials **14.2% → 3.1%** · Base Case **3-Yr NPV \$3.44M @ 10% WACC** · **0 HIPAA audit findings** |

---

## Document Navigation (8 Integrated Senior BA Artifacts)
1. [01-business-case-and-hipaa-scope.md](01-business-case-and-hipaa-scope.md) — Options analysis (manual vs. single-payer vs. hybrid Availity + UHC), 3-year financial model, HIPAA Privacy/Security/BAA scope boundaries.
2. [02-brd-and-hipaa-nfr-spec.md](02-brd-and-hipaa-nfr-spec.md) — `HC-BR-01`–`HC-BR-10`, `HC-FR-01`–`HC-FR-10` (with edge cases), and HIPAA Technical Safeguard NFRs (`45 CFR § 164.312`).
3. [03-agile-stories-and-eligibility-rules.md](03-agile-stories-and-eligibility-rules.md) — 6 INVEST User Stories w/ Gherkin ACs + Eligibility Routing Decision Table (`HC-DT-01`).
4. [04-process-uml-and-telemed-wireframe.md](04-process-uml-and-telemed-wireframe.md) — As-Is vs. To-Be swimlanes, Sequence Diagram (UHC API → Availity fallback), Visit Verification State Machine, and Pre-Visit Telemedicine Wireframe.
5. [05-edi-x12-mapping-erd-and-api.md](05-edi-x12-mapping-erd-and-api.md) — **X12 270/271 segment mapping** (`NM1`, `DTP`, `EB`, `AAA`), multi-tenant ERD with PHI isolation, and normalized REST API contract.
6. [06-rtm-raid-cr-and-decision-log.md](06-rtm-raid-cr-and-decision-log.md) — Bi-directional RTM, Healthcare RAID Log, worked **`HC-CR-002`** (Secondary Insurance / COB), and Decision Log (`HC-DEC-001`–`HC-DEC-005`).
7. [07-uat-scenarios-and-pir.md](07-uat-scenarios-and-pir.md) — 12 Healthcare UAT scenarios (incl. carve-outs, `AAA` errors, tenant isolation, Break-the-Glass) + 90-day PIR with honest variances.

---

## Consistent Identifier Convention
| Prefix | Meaning |
| :--- | :--- |
| `HC-OBJ-##` | Strategic Healthcare Objective |
| `HC-BR-##` / `HC-FR-##` / `HC-NFR-##` | Business, Functional & HIPAA Non-Functional Requirements |
| `HC-US-###` / `HC-DT-##` | User Stories & Eligibility Decision Tables |
| `HC-API-##` / `HC-UAT-###` | API Contracts & User Acceptance Test Scenarios |
| `HC-CR-###` / `HC-DEC-###` | Change Request & Architecture/Compliance Decisions |
