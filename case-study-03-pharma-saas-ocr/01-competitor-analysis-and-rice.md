# Competitor Analysis & RICE Feature Prioritization

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `PH-STR-001` | 1.0 | Approved | Preet Patel | 2026-01-18 |

---

## 1. Competitor Landscape Matrix (Mid-Market Global Pharma SaaS)
| Capability | **PharmaField IQ (Target)** | Vendor A (Legacy Enterprise CRM) | Vendor B (Regional Field App) | Vendor C (Generic Expense App) |
| :--- | :---: | :---: | :---: | :---: |
| Offline-First Mobile Call Logging | **✅ Full SQLite queue** | ⚠️ Limited | ✅ Good | ❌ No |
| **Built-In Receipt / Rx Card OCR** | **✅ Multi-currency HITL** | ❌ Add-on ($$$) | ❌ No | ✅ Receipts only |
| Config-Driven Country Compliance | **✅ Single codebase** | ⚠️ Heavy custom code | ❌ Single-country | ❌ No pharma rules |
| Integrated Rep **LMS** & Certifications | **✅ Native micro-learning** | ❌ Third-party | ❌ No | ❌ No |
| Mid-Market Implementation Time | **4–6 weeks** | 6–9 months | 3–5 weeks | 2 weeks |
| Typical Cost / Rep / Month | **\$28–\$35** | \$95–\$140 | \$22–\$30 | \$12–\$18 |

**Strategic Gap Won:** Enterprise CRMs overcharge and take 6+ months; cheap regional apps lack offline OCR, pharma compliance rules, and LMS onboarding.

---

## 2. RICE Prioritization (`RICE = (Reach × Impact × Confidence) / Effort`)
*Scale:* **Reach** = active reps impacted/quarter · **Impact** = `3` massive, `2` high, `1` medium, `0.5` low · **Confidence** = `%` · **Effort** = person-months

| Rank | Feature Candidate | Reach (reps/qtr) | Impact | Confidence | Effort (PM) | **RICE Score** | Release Decision |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **Config-Driven Country Tax/Compliance Engine** | 6,400 | 3 | 90% | 4.0 | **4,320** | **MVP (R1.0)** |
| **2** | **Offline-First Call & Sample Log Sync** | 5,800 | 3 | 95% | 4.5 | **3,673** | **MVP (R1.0)** |
| **3** | **OCR Expense & Clinic Card Capture (HITL)** | 5,200 | 2 | 85% | 3.0 | **2,947** | **MVP (R1.0)** |
| **4** | **Integrated LMS Micro-Learning & Quiz Gates** | 4,500 | 2 | 80% | 3.0 | **2,400** | **R1.1** |
| **5** | **Duplicate Receipt Hash & Policy Anomaly Alert** | 6,400 | 1 | 90% | 2.5 | **2,304** | **R1.1** |
| **6** | **Doctor-Visit Route Map AI Optimizer** | 3,100 | 1 | 60% | 4.0 | **465** | **Deferred (Phase 2)** |
| **7** | **Custom White-Label Skins per Region** | 1,200 | 0.5 | 90% | 2.0 | **270** | **Rejected (High Fork Cost)** |
