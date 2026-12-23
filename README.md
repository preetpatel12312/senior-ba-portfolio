# Senior Business Analyst Portfolio

> **Author:** **Preet Patel** — Senior Business Analyst & Project Manager  
> **Contact:** [preetpatel12312@gmail.com](mailto:preetpatel12312@gmail.com) · [LinkedIn](https://www.linkedin.com/in/preet-patel-018077248) · [GitHub](https://github.com/preetpatel12312) · [Live Portfolio Site](https://preetpatel12312.github.io/senior-ba-portfolio/) · [About & Resume](about/resume.md)  
> **Disclaimer:** All six portfolio case studies (*CS1: InstantPay Shield*, *CS2: CareBridge Verify*, *CS3: PharmaField IQ*, *CS4: MedAssist Copilot*, *CS5: CoreOps Unified*, and *CS6: PulseOps BI*) are fictional, sanitized demonstrations created to showcase end-to-end Senior Business Analysis deliverables across regulated and enterprise domains. All financial outcomes in those case studies are illustrative projections; no proprietary employer, client, or patient/customer data is disclosed.

---

## Featured Case Studies (47 Integrated Artifacts · 6 Distinct Domains)

| Case Study | Domain | Focus & Unique BA Artifacts | Headline Outcomes (Illustrative PIR) |
| :--- | :--- | :--- | :--- |
| **[CS1: InstantPay Shield](#flagship-case-study-1-instantpay-shield)** *(22 docs)* | **FinTech / Commercial Banking** | Digital SME lending, KYB/AML, FedNow/ACH idempotency, STM/ERD/API, RTM & UAT | **3.4 hrs** STP · **19%** abandonment · **0.6%** audit defect · **\$4.06M** Base NPV |
| **[CS2: CareBridge Verify](case-study-02-us-healthcare/00-healthcare-overview.md)** *(8 docs)* | **US Healthcare / HIPAA** | **UHC Direct API + Availity X12 270/271**, BAA gate, COB, Break-the-Glass, RLS | **14 sec** auto-verify (79%) · **3.1%** denials · **0 HIPAA findings** · **\$3.44M** Base NPV |
| **[CS3: PharmaField IQ](case-study-03-pharma-saas-ocr/00-overview.md)** *(5 docs)* | **Global Pharma SaaS / OCR** | Competitor **RICE** matrix, **10-country config**, OCR HITL eval & **LMS** rollout | **-64%** entry time · **78%** auto-OCR · **8.4%** rework · **94%** LMS completion |
| **[CS4: MedAssist Copilot](case-study-04-ai-prior-auth-copilot/00-overview.md)** *(4 docs)* | **AI Governance / HealthTech** | Grounded RAG, PHI redaction, **300-case Gold Set**, prompt injection & **Token ROI** | **28 → 9.5 min**/PA · **0** hallucinations/leaks · **\$0.11/PA** vs **\$13.88** freed |
| **[CS5: CoreOps Unified](case-study-05-enterprise-erp-hrms/00-overview.md)** *(4 docs)* | **Enterprise ERP / HRMS** | **Weighted RFP scorecard**, 8×14 **RBAC / SoD matrix**, Payroll rules & parallel cutover | **\$0.00** parallel variance · **1.5d** payroll close · **-82%** ghost IT assets |
| **[CS6: PulseOps BI](case-study-06-product-analytics-sql/00-overview.md)** *(4 docs)* | **SQL / Product Analytics** | **Production SQL** (CTEs, `PERCENTILE_CONT`), **A/B experiment** & Exec Memo | **3.2×** churn gap diagnosed · **\$250K–\$390K/yr** value · `EXP-014` spec |

---

## Flagship Case Study 1: **InstantPay Shield**
**Digital SME Lending, Automated KYB/KYC & Instant Disbursement Platform**

| Attribute | Summary |
| :--- | :--- |
| **Institution** | Northstar Commercial Bank (mid-market US commercial bank, ~\$18B assets) |
| **Business Problem** | Manual SME loan onboarding averaged **9.2 business days** across 4 disconnected systems, driving **41% application abandonment**, **\$420 cost per funded loan**, and repeated compliance audit observations on beneficial ownership tracking. |
| **Solution** | Unified digital onboarding portal, automated KYB/KYC & AML orchestration engine, policy-decoupled credit decisioning service, and idempotent real-time disbursement rails (FedNow/RTP with ACH fallback). |
| **Delivery Methodology** | **Hybrid** — Stage-gate executive governance & regulatory sign-off + 2-week Agile Scrum delivery sprints |
| **Target Scale** | \$50K–\$500K unsecured/working-capital SME loans · 12,000 applications/year · 5 internal user groups |
| **Headline Outcome (90-Day PIR)** | Straight-through processing (STP) time cut to **3.4 hours** (62% of clean applications) · Abandonment reduced **41% → 19%** · Year 2 steady-state benefit **\$3.57M/yr** (**\$3.42M** annualized at Day 90) · Base Case **NPV \$4.06M** (3-yr @ 10%; **\$6.42M** upside w/ Phase 2 cross-sell) |

---

## Consistent Identifier Convention (End-to-End Traceability)

Every artifact in this portfolio uses a single, cross-referenced numbering scheme so any stakeholder—from Chief Risk Officer to QA Engineer—can trace a single line item from strategy to production:

| Prefix | Meaning | Defined In |
| :--- | :--- | :--- |
| `OBJ-##` | Strategic Business Objective & KPI | [01-business-case.md](01-strategy-and-initiation/01-business-case.md) |
| `BR-##` | Business Requirement | [01-brd.md](02-requirements-and-product-definition/01-brd.md) |
| `FR-##` / `NFR-##` | Functional / Non-Functional Requirement | [02-frd-and-nfr-specification.md](02-requirements-and-product-definition/02-frd-and-nfr-specification.md) |
| `EP-##` / `US-###` | Agile Epic / User Story | [03-agile-backlog-and-user-stories.md](02-requirements-and-product-definition/03-agile-backlog-and-user-stories.md) |
| `BRL-##` / `DT-##` | Business Rule / Decision Table | [04-business-rules-and-decision-tables.md](02-requirements-and-product-definition/04-business-rules-and-decision-tables.md) |
| `API-##` | REST API / Webhook Contract | [03-api-contract-specification.md](04-data-integration-and-technical-specs/03-api-contract-specification.md) |
| `KPI-##` | Analytics & Reporting Metric | [04-reporting-and-kpi-specification.md](04-data-integration-and-technical-specs/04-reporting-and-kpi-specification.md) |
| `RSK-##` / `ASM-##` / `ISS-##` / `DEP-##` | RAID Log Items | [02-raid-log.md](05-governance-and-traceability/02-raid-log.md) |
| `CR-###` | Formal Change Request | [03-change-request-and-impact-assessment.md](05-governance-and-traceability/03-change-request-and-impact-assessment.md) |
| `DEC-###` | Architecture / Business Decision Log | [04-decision-log.md](05-governance-and-traceability/04-decision-log.md) |
| `UAT-###` | User Acceptance Test Scenario | [01-uat-test-plan-and-scenarios.md](06-testing-rollout-and-value-realization/01-uat-test-plan-and-scenarios.md) |

---

## Portfolio Navigation (22 Core Senior BA Deliverables)

### Phase 1 — Strategy & Initiation
* [01-business-case.md](01-strategy-and-initiation/01-business-case.md) — Executive summary, 4 options analysis, 3-year financial model (ROI/NPV/Payback), sensitivity analysis, and success metrics.
* [02-vision-and-scope.md](01-strategy-and-initiation/02-vision-and-scope.md) — Project charter, measurable goals, strict In-Scope / Out-of-Scope boundaries, MVP vs. Phase 2 phasing, constraints, and assumptions.
* [03-gap-analysis-as-is-vs-to-be.md](01-strategy-and-initiation/03-gap-analysis-as-is-vs-to-be.md) — Capability-by-capability As-Is vs. To-Be assessment across people, process, data, and technology.
* [04-stakeholder-matrix-and-raci.md](01-strategy-and-initiation/04-stakeholder-matrix-and-raci.md) — Power/Interest grid, 12-activity RACI matrix, governance cadence, and communication plan.

### Phase 2 — Requirements & Product Definition
* [01-brd.md](02-requirements-and-product-definition/01-brd.md) — Business Requirements (`BR-01`–`BR-14`), regulatory alignment (BSA/AML, FinCEN CDD, ECOA, Reg B, NACHA), and sign-off block.
* [02-frd-and-nfr-specification.md](02-requirements-and-product-definition/02-frd-and-nfr-specification.md) — Detailed functional specs (`FR-01`–`FR-18`), edge cases/failure modes, and measurable NFRs (`NFR-01`–`NFR-12`).
* [03-agile-backlog-and-user-stories.md](02-requirements-and-product-definition/03-agile-backlog-and-user-stories.md) — User Story Map, 4 Epics, 10 INVEST user stories with `Given/When/Then` Acceptance Criteria, plus DoR/DoD.
* [04-business-rules-and-decision-tables.md](02-requirements-and-product-definition/04-business-rules-and-decision-tables.md) — Externalized Business Rules Catalog (`BRL-01`–`BRL-12`), KYB/AML Risk Routing Decision Table, and Credit Auto-Decisioning Matrix.

### Phase 3 — Process, UML & UX Modeling
* [01-process-maps-as-is-to-be.md](03-process-modeling-and-ux/01-process-maps-as-is-to-be.md) — Mermaid swimlane diagrams contrasting legacy 9.2-day manual process vs. automated STP + exception escalation paths.
* [02-uml-sequence-and-state-diagrams.md](03-process-modeling-and-ux/02-uml-sequence-and-state-diagrams.md) — Use case overview, API/webhook sequence diagram (with retry & fallback), and Loan Application State Machine.
* [03-journey-map-and-wireframes.md](03-process-modeling-and-ux/03-journey-map-and-wireframes.md) — SME borrower journey map (pain points & emotions) and annotated ASCII wireframes covering normal, empty, loading, and error states.

### Phase 4 — Data, Integration & Technical Specs
* [01-data-dictionary-and-stm-mapping.md](04-data-integration-and-technical-specs/01-data-dictionary-and-stm-mapping.md) — Source-to-Target Mapping (legacy CRM/Core → Lending Hub), transformation rules, PII tags, and reconciliation controls.
* [02-conceptual-and-logical-erd.md](04-data-integration-and-technical-specs/02-conceptual-and-logical-erd.md) — Mermaid ER Diagram, entity definitions, keys, cardinality, audit history, and 7-year retention rules.
* [03-api-contract-specification.md](04-data-integration-and-technical-specs/03-api-contract-specification.md) — Endpoint specifications (`API-01`–`API-05`), JSON schemas, OAuth2/mTLS auth, `Idempotency-Key`, webhook HMAC verification, and error taxonomy.
* [04-reporting-and-kpi-specification.md](04-data-integration-and-technical-specs/04-reporting-and-kpi-specification.md) — Metric formulas (`KPI-01`–`KPI-10`), grain, dimensions, dashboard layout, refresh cadence, and source-of-truth rules.

### Phase 5 — Governance & Traceability
* [01-rtm-traceability-matrix.md](05-governance-and-traceability/01-rtm-traceability-matrix.md) — End-to-end Requirements Traceability Matrix linking `OBJ → BR → FR/US → Rule/API → UAT → Release`.
* [02-raid-log.md](05-governance-and-traceability/02-raid-log.md) — Scored Risks, Assumptions, Issues, and Dependencies with triggers, owners, and contingency plans.
* [03-change-request-and-impact-assessment.md](05-governance-and-traceability/03-change-request-and-impact-assessment.md) — Worked mid-project change request (`CR-004`: FinCEN BOI threshold/verification update) with cost, schedule, and compliance impact.
* [04-decision-log.md](05-governance-and-traceability/04-decision-log.md) — Architecture and business decisions (`DEC-001`–`DEC-008`) capturing rejected alternatives and rationale.

### Phase 6 — Testing, Rollout & Value Realization
* [01-uat-test-plan-and-scenarios.md](06-testing-rollout-and-value-realization/01-uat-test-plan-and-scenarios.md) — UAT strategy, entry/exit criteria, defect severity SLAs, and 16 test scenarios (happy path, negative, boundary, fraud, RBAC).
* [02-sop-training-and-change-management.md](06-testing-rollout-and-value-realization/02-sop-training-and-change-management.md) — Credit & Compliance Ops SOPs, phased rollout plan (canary → regional → GA), training matrix, and release notes.
* [03-post-implementation-review.md](06-testing-rollout-and-value-realization/03-post-implementation-review.md) — 90-day Benefits Realization report comparing Business Case projections vs. actuals, root-cause variances, and Phase 2 backlog.

---

## How to Review This Portfolio (Clients & Hiring Teams)
1. **Executive / Hiring Manager Screen (5 min):** Walk through [01-business-case.md](01-strategy-and-initiation/01-business-case.md) → [03-post-implementation-review.md](06-testing-rollout-and-value-realization/03-post-implementation-review.md) to show commercial thinking and benefits ownership.
2. **Product / BA Technical Round (15 min):** Open [04-business-rules-and-decision-tables.md](02-requirements-and-product-definition/04-business-rules-and-decision-tables.md), [02-uml-sequence-and-state-diagrams.md](03-process-modeling-and-ux/02-uml-sequence-and-state-diagrams.md), and [03-api-contract-specification.md](04-data-integration-and-technical-specs/03-api-contract-specification.md) to demonstrate precision on edge cases, policy decoupling, and integration contracts.
3. **Behavioral / Stakeholder Management:** Reference [03-change-request-and-impact-assessment.md](05-governance-and-traceability/03-change-request-and-impact-assessment.md) and [04-decision-log.md](05-governance-and-traceability/04-decision-log.md) to show how you handle scope shifts, compliance trade-offs, and executive alignment.

> *Tip:* All Mermaid diagrams render natively on GitHub, GitLab, VS Code (Markdown Preview), Obsidian, and Notion.
