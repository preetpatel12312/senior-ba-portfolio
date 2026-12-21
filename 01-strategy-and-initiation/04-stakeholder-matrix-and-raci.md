# Stakeholder Analysis, RACI Matrix & Communication Plan

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `STR-STK-001` | 1.1 | Active | Preet Patel, Senior BA | 2026-01-25 |

---

## 1. Stakeholder Power / Interest Matrix

```mermaid
quadrantChart
    title Stakeholder Mapping (Power vs. Interest)
    x-axis Low Interest --> High Interest
    y-axis Low Power --> High Power
    quadrant-1 Manage Closely (Key Players)
    quadrant-2 Keep Satisfied
    quadrant-3 Monitor
    quadrant-4 Keep Informed
    "VP Commercial Lending": [0.92, 0.90]
    "Chief Compliance Officer": [0.85, 0.95]
    "Chief Credit Officer": [0.78, 0.88]
    "Head of Engineering / Arch": [0.88, 0.78]
    "Internal Audit Director": [0.42, 0.85]
    "CISO / InfoSec": [0.35, 0.82]
    "Legal / Fair Lending Counsel": [0.48, 0.75]
    "Head of Treasury & Payments": [0.76, 0.62]
    "Underwriting Ops Manager": [0.90, 0.45]
    "Relationship Managers (RMs)": [0.74, 0.32]
    "Finance / FP&A": [0.30, 0.60]
    "Customer Support / Servicing": [0.60, 0.25]
```

### Stakeholder Register & Engagement Notes
| Role | Org Unit | Quadrant | Key Priorities / Concerns | Potential Resistance / Risk |
| :--- | :--- | :--- | :--- | :--- |
| VP, Commercial Lending *(Sponsor)* | Business | Manage Closely | Loan volume growth, time-to-fund, NPS, ROI | Pressure to bypass pilot if competitor launches promo |
| Chief Compliance Officer *(Co-Sponsor)* | 2nd Line Risk | Manage Closely | Zero MRA recurrence, UBO accuracy, OFAC SLA | Can halt Go-Live if audit pack incomplete |
| Chief Credit Officer | Credit Risk | Manage Closely | 90+ DPD ≤ 2.2%, sound model governance | Skeptical of "black-box" auto-approvals |
| Head of Engineering / Solution Architect | Technology | Manage Closely | API resilience, Core decoupling, NFRs | Pushback on scope creep / unvetted vendors |
| Internal Audit Director | 3rd Line | Keep Satisfied | Traceable RTM, immutable logs, sample evidence | Requires 45-day pre-exam validation buffer |
| CISO / InfoSec Lead | Security | Keep Satisfied | Encryption, OAuth/mTLS, vendor SOC2 Type II | Blocks vendor onboarding without pen-test sign-off |
| Legal / Fair Lending Counsel | Legal | Keep Satisfied | ECOA, Reg B adverse action notices, e-Sign | Requires exact wording sign-off on decline notices |
| Head of Treasury & Payments | Operations | Keep Informed | FedNow/RTP liquidity, cutoff times, reconciliation | Concerned about instant payout fraud losses |
| Underwriting Ops Manager | Operations | Keep Informed | Workbench UX, queue SLA fairness, training | Fear of headcount cuts unless redeployed messaging clear |
| Relationship Managers (RMs) | Sales | Keep Informed | Commission preservation on STP loans | May encourage offline PDFs if portal hurts relationships |

---

## 2. RACI Matrix — Key Program & BA Activities
> **R** = Responsible (executes) · **A** = Accountable (single final owner) · **C** = Consulted (two-way input) · **I** = Informed (one-way update)

| Activity / Deliverable | Senior BA | Sponsor (VP Lending) | CCO (Compliance) | Chief Credit Officer | Tech Lead / Arch | Ops / UW Manager | QA Lead | Internal Audit |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Business Case & ROI Baseline | **R** | **A** | C | C | C | C | I | I |
| 2. Vision, Scope & Out-of-Scope Freeze | **R** | **A** | C | C | C | C | I | I |
| 3. BRD Authoring & Business Sign-off | **R** | **A** | C | C | C | C | I | I |
| 4. Regulatory / AML / UBO Rules (`DT-01`) | R | I | **A** | C | C | C | I | C |
| 5. Credit Scoring & Auto-Decision Rules (`DT-02`) | R | C | C | **A** | C | C | I | I |
| 6. FRD / NFR & API Contract Specs | **R** | I | C | I | **A** | C | C | I |
| 7. Data Mapping (STM) & Reconciliation Controls | **R** | I | C | I | **A** | C | C | I |
| 8. Agile Backlog Refinement & AC Definition | **A/R** | C | C | C | C | C | C | I |
| 9. Change Requests (`CR-###` > \$50K / MRA impact) | R | **A** | C | C | C | I | I | I |
| 10. UAT Plan, Scenarios & Defect Triage | **R** | I | C | C | C | **A** | R | I |
| 11. Operational SOPs & Training Rollout | R | I | C | I | I | **A** | I | I |
| 12. Go-Live Decision & 90-Day PIR | R | **A** | **C (Veto)** | C | C | C | C | I |

---

## 3. Communication Plan & Governance Cadence
| Forum / Artifact | Audience | Frequency | Format / Channel | Owner | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Steering Committee Review | Sponsor, CCO, Credit, Tech, Audit | Bi-weekly (60 min) | Slide Deck + RAID Summary | Program Manager / Senior BA | Budget, Stage-Gates, Red risks, `CR` decisions |
| Rules & Compliance Working Group | Compliance, Legal, Credit, BA, Arch | Weekly (45 min) | Decision Table walkthrough | Senior BA | Close policy ambiguity, update `DEC-###` log |
| Three Amigos / Backlog Refinement | PO, Senior BA, Tech Lead, QA | 2×/week (45 min) | Jira / Confluence live review | Senior BA | Confirm INVEST, Gherkin ACs, edge cases |
| Sprint Review & Demo | Wider Ops, RMs, Treasury, Execs | Bi-weekly (45 min) | Live staging demo | PO / Squad | Gather early UX feedback, drive adoption |
| UAT Daily Triage | Ops UAT testers, QA, BA, Dev | Daily (30 min, Wk 21–24) | Defect board | QA Lead & Senior BA | Prioritize Sev-1/Sev-2 blockers |
| Executive Status Digest | All Steering + Finance | Weekly (Fri EOD) | 1-page RAG email + KPI link | Program Manager | Async transparency on milestones & blockers |
| RM Enablement Town Hall | 60+ Relationship Managers | Monthly pre-GA | Live webinar + FAQ | Underwriting Ops Manager | Commission clarity, portal demo, Q&A |
