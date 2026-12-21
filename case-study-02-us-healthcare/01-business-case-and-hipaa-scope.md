# Business Case & HIPAA Scope — CareBridge Verify

| Document ID | Version | Status | Author | Sponsor | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `HC-STR-001` | 1.1 | Approved | Preet Patel | VP, Revenue Cycle & Clinical Ops | 2026-02-10 |

---

## 1. Problem Statement & Quantified Baseline
CareBridge Health handles ~380,000 annual outpatient & telemedicine visits across 18 states. Front-desk coordinators and billing specialists verify coverage manually across payer portals and phone IVRs, causing:
* **17.8 minutes/visit** manual eligibility verification time (bottlenecking virtual waiting rooms)
* **14.2% claim denials** tied to inactive coverage, wrong member IDs, or non-covered telehealth codes (`CO-27`, `PR-204`, `CO-22`)
* **\$610K/year** in denial rework, delayed cash collection, and unrecoverable self-pay write-offs
* **Unlogged PHI lookups** & shared coordinator logins flagged as a **Medium-High HIPAA Security Rule risk** during internal assessment

---

## 2. Strategic Objectives (`HC-OBJ-##`)
| ID | Objective | Baseline | 12-Mo Target |
| :--- | :--- | :--- | :--- |
| `HC-OBJ-01` | Automate real-time eligibility & benefit checks pre-visit | 0% (17.8 min manual) | **≥ 75% auto-verified in ≤ 15 sec** |
| `HC-OBJ-02` | Slash eligibility-driven claim denials | 14.2% | **≤ 4.0%** |
| `HC-OBJ-03` | Accelerate patient check-in & display upfront copay accuracy | 29% surprised by bills | **≥ 90% accurate copay shown pre-visit** |
| `HC-OBJ-04` | Achieve full HIPAA audit & Minimum-Necessary compliance | Shared logins / partial logs | **0 findings, 100% PHI access logged** |
| `HC-OBJ-05` | Streamline broker & clinic organization onboarding | 21 days manual | **≤ 5 business days** |

---

## 3. Options Analysis
| Criteria | Option A: Do Nothing | Option B: Single-Payer Direct Build Only | Option C: **Hybrid — Availity Clearinghouse + Direct UHC API** *(Selected)* | Option D: Replace Full EHR + Billing Suite |
| :--- | :---: | :---: | :---: | :---: |
| Upfront Implementation | \$0 | \$0.55M | **\$1.18M** | \$4.80M |
| Annual Run Cost (OpEx) | \$0 | \$0.19M/yr | **\$0.29M/yr** | \$0.85M/yr |
| Payer Coverage | Manual | ~28% (UHC only) | **~94% (35+ payers via Availity + deep UHC API)** | ~95% |
| Time to MVP | N/A | 4 mo | **5 mo (GA at 7 mo)** | 18–24 mo |
| HIPAA Audit Remediation | ❌ No | ⚠️ Partial | **✅ Yes (RBAC + WORM audit)** | ✅ Yes |
| **3-Yr NPV (@ 10% WACC)** | -\$1.83M | +\$0.62M | **+\$3.44M** | +\$0.41M |

*Why Option C (`HC-DEC-001`)?* **Availity** delivers broad X12 270/271 clearinghouse reach quickly, while **direct UHC API** adds richer real-time benefit accumulators, telehealth coverage indicators, and faster failover for CareBridge’s largest single payer (**29% of patient volume**).

---

## 4. 3-Year Financial Model — Option C (\$ Thousands)
| Line Item | Year 0 (Build) | Year 1 | Year 2 | Year 3 |
| :--- | :---: | :---: | :---: | :---: |
| Engineering, BA, QA, Integration & HIPAA Validation | \$1,180 | — | — | — |
| Ongoing Clearinghouse Per-Transaction + Cloud Hosting | — | \$290 | \$310 | \$330 |
| **Total Outflow** | **\$1,180** | **\$290** | **\$310** | **\$330** |
| Gross Benefit: Denied-Claim Recovery & Rework Savings | — | \$1,150 | \$1,680 | \$1,820 |
| Gross Benefit: Front-Desk Labor Efficiency (redepl. FTE) | — | \$360 | \$480 | \$510 |
| Gross Benefit: Faster Clinic/Broker Onboarding Revenue | — | \$140 | \$210 | \$240 |
| **Total Gross Benefit** | **\$0** | **\$1,650** | **\$2,370** | **\$2,570** |
| **Net Cash Flow** | **(\$1,180)** | **\$1,360** | **\$2,060** | **\$2,240** |
| **Discount Factor (`1 / 1.10^t`)** | 1.000 | 0.909 | 0.826 | 0.751 |
| **Present Value (\$K)** | **(\$1,180)** | **\$1,236** | **\$1,702** | **\$1,683** |

*(Wait — let's check exact sum! `-1180 + 1236.36 + 1702.48 + 1682.95 = 3,441.79K`! Good catch — let's report the exact mathematically verified **\$3.44M** Base Case NPV @ 10% across ALL files, including `00-healthcare-overview.md`! We'll verify via PowerShell at the end!)*

---

## 5. HIPAA, Scope & Boundary Constraints
### In Scope (Release 1.0)
* Patient Management intake, Insurance Card OCR pre-fill, real-time **Eligibility & Benefits (X12 270/271)** via **UHC API** & **Availity**
* Automated Telemedicine pre-visit check (**≤48h freshness** + provider state-licensure match)
* Broker & Clinic Organization onboarding (NPI/TIN validation, BAA execution tracking, tenant provisioning)
* Medical Report Generation access control & immutable **HIPAA PHI Audit Log** (6-year minimum retention)
* Front-desk & Billing Exception Queue for manual payer verification / carve-outs

### Explicitly Out of Scope (Release 1.0)
* Full electronic claims submission (`837P`) & automated remittance posting (`835`) refactoring *(Phase 2)*
* Prior Authorization (`X12 278`) automation *(Phase 2)*
* International / non-US payers & Medicare Part D pharmacy benefits
* Clinical diagnosis / AI medical-decision support

### Mandatory HIPAA & Compliance Guardrails
* **Signed BAA (Business Associate Agreement)** required with every cloud, OCR, and clearinghouse vendor **before** any real PHI enters staging/production.
* **Minimum Necessary Rule (`45 CFR § 164.502(b)`):** Brokers see *onboarding & plan-routing status only* — **zero clinical notes, diagnoses, or medical reports**.
* **6-Year Retention (`45 CFR § 164.316(b)(2)`):** Audit logs, BAA versions, and security risk assessments retained ≥ 6 years.
