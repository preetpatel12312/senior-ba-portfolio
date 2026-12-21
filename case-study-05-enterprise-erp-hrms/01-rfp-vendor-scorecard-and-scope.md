# Weighted RFP Vendor Scorecard & Delivery Scope

| Document ID | Version | Status | Author | Decision Body | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ERP-RFP-001` | 1.1 | Approved | Preet Patel | CFO, CHRO & CIO | 2026-01-24 |

---

## 1. Weighted RFP Evaluation Scorecard *(Scores 1–5 · Weights sum to 100%)*
| Evaluation Criterion | Weight | Vendor A *(Global Suite)* | Vendor B *(Mid-Market SaaS + API)* *(Selected)* | Vendor C *(Low-Cost HRMS)* | Option D *(Build In-House)* |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Functional Fit (Payroll, Shifts, Leave, Assets) | **25%** | 5 (`1.25`) | **4 (`1.00`)** | 3 (`0.75`) | 4 (`1.00`) |
| Statutory Tax & Audit Compliance | **20%** | 5 (`1.00`) | **5 (`1.00`)** | 3 (`0.60`) | 2 (`0.40`) |
| API / ERP / GL Integration Readiness | **15%** | 4 (`0.60`) | **5 (`0.75`)** | 2 (`0.30`) | 4 (`0.60`) |
| Total 3-Yr Cost (TCO) | **15%** | 2 (`0.30`) | **4 (`0.60`)** | 5 (`0.75`) | 2 (`0.30`) |
| Implementation Time (Target ≤ 6 mo) | **10%** | 2 (`0.20`) | **4 (`0.40`)** | 5 (`0.50`) | 1 (`0.10`) |
| Security, SSO & RBAC / SoD Controls | **10%** | 5 (`0.50`) | **4 (`0.40`)** | 2 (`0.20`) | 3 (`0.30`) |
| Vendor Support & Local Statutory SLA | **5%** | 4 (`0.20`) | **4 (`0.20`)** | 3 (`0.15`) | 1 (`0.05`) |
| **Weighted Total Score (max 5.00)** | **100%** | `4.05` | **`4.35` ★** | `3.25` | `2.75` |

*Decision Rationale:* Vendor A scored strong functionally but cost **2.4× more** over 3 years and took 11 months. In-house build failed statutory tax maintenance risk (`2/5`). **Vendor B** won on API flexibility, compliance, and 5.5-month rollout.

---

## 2. Hybrid Delivery Scope
* **Waterfall Track (Compliance-Locked):** Core Master Data, Statutory Payroll Engine, GL Mapping, 2× Parallel Payroll Runs, Cutover Go/No-Go.
* **Agile Scrum Track (2-Week Sprints):** Employee Self-Service, Shift Swap UX, Expense Claims, IT Asset & Parking Allocation, Onboarding/Offboarding Checklists, Document Generator.
* **Explicitly Out of Scope (R1.0):** Global multi-country payroll entities outside home country; performance appraisal 360° module *(Phase 2)*.
