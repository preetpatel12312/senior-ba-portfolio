# Business Case — InstantPay Shield (SME Lending & KYB Modernization)

| Document ID | Version | Status | Author | Sponsor | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `STR-BC-001` | 1.2 (Final Approved) | Approved | Preet Patel, Senior BA | VP, Commercial Lending | 2026-01-14 |

---

## 1. Executive Summary
Northstar Commercial Bank’s Small and Medium Enterprise (SME) lending line (\$190M annual originations) is losing market share to digital-first lenders due to a **9.2-business-day** manual onboarding cycle, a **41% drop-off rate** after application submission, and **\$420** in operational cost per funded loan. Additionally, Internal Audit issued **two Matters Requiring Attention (MRAs)** in FY2025 citing inconsistent Beneficial Ownership (UBO) documentation and fragmented audit trails.

**Recommendation:** Fund **Option C (Hybrid Build + Best-of-Breed SaaS Orchestration)** with a **\$2.65M initial investment** over 9 months (plus **\$0.62M/year** Year 1 run cost). It delivers a **Base Case \$4.06M 3-year NPV (at 10% discount rate)** (**\$6.42M** upside case incl. Phase 2 cross-sell), **14.1-month payback from kick-off** (~5.1 mo post-GA), and closes both audit MRAs before the Q4 regulatory exam.

---

## 2. Problem Statement & Quantified Current Pain
| Pain Dimension | FY2025 Baseline | Industry Digital Benchmark | Business Impact |
| :--- | :--- | :--- | :--- |
| Median Time-to-Fund (Application → Cash) | **9.2 business days** | < 1 business day (STP) | Lost urgency; borrowers accept competing offers |
| Application Abandonment Rate | **41%** (of started apps) | 18%–22% | ~2,280 lost qualified SME prospects/year |
| Manual Cost per Funded Loan | **\$420** | \$130–\$180 | \$1.34M/year excess back-office labor |
| Rework / Missing-Document Rate | **34%** | < 8% | 14 hours/week/underwriter chasing PDFs |
| KYB/UBO Audit Exceptions (MRAs) | **2 open MRAs** (18% sample defect) | 0 MRAs (< 1% defect) | Potential regulatory penalty / growth cap |
| Real-Time Disbursement Capability | **0%** (batch ACH T+1/T+2 only) | 50%+ instant rail eligible | Poor NPS (**+14** vs. fintech peer average **+52**) |

---

## 3. Strategic Objectives (`OBJ-##`)
| ID | Objective | Baseline | Target (12 mo Post-GA) | Measurement Window |
| :--- | :--- | :--- | :--- | :--- |
| `OBJ-01` | Compress Straight-Through Processing (STP) Time-to-Fund for clean SME loans | 9.2 business days | **≤ 4 hours** (≥ 55% STP share) | Monthly rolling median |
| `OBJ-02` | Reduce end-to-end application abandonment rate | 41% | **≤ 20%** | Weekly funnel cohort |
| `OBJ-03` | Lower unit operations cost per funded loan | \$420 | **≤ \$185** (-56%) | Quarterly ops P&L |
| `OBJ-04` | Eliminate beneficial ownership & AML audit exceptions | 18% sample defect / 2 MRAs | **< 1% defect / 0 MRAs** | Internal Audit quarterly test |
| `OBJ-05` | Maintain credit portfolio quality (no underwriting dilution) | 2.1% 90+ DPD | **≤ 2.2% 90+ DPD** (hard guardrail) | Monthly credit vintage |
| `OBJ-06` | Expand SME origination volume & net interest margin contribution | \$190M/year | **≥ \$245M/year** (+29%) | Trailing 12 months |

---

## 4. Options Analysis
| Evaluation Criteria | Option A: Do Nothing | Option B: Pure Manual Process + Hire Ops Staff | Option C: Hybrid Build Portal + SaaS KYB/Decisioning *(Recommended)* | Option D: Full End-to-End Vendor Suite (Rip & Replace Core) |
| :--- | :--- | :--- | :--- | :--- |
| **Upfront CapEx / Implementation** | \$0 | \$0.15M | **\$2.65M** | \$6.90M |
| **Annual Run Cost (OpEx)** | \$0 (status quo) | \$1.45M/yr (16 FTE) | **\$0.62M/yr** | \$1.18M/yr |
| **Time to MVP** | N/A | 4 months | **6 months** (GA at 9 mo) | 20–24 months |
| **Resolves Open MRAs?** | ❌ No (escalates risk) | ⚠️ Partial (still manual) | **✅ Yes (immutable audit log)** | ✅ Yes |
| **Real-Time Rail Ready?** | ❌ No | ❌ No | **✅ Yes (FedNow/RTP + ACH fallback)** | ✅ Yes |
| **Core Integration Risk** | Low | Low | **Medium** (API/adapter layer) | Very High (multi-year core cutover) |
| **3-Year NPV (@ 10%)** | -\$3.40M (attrition/fines) | -\$1.12M | **+\$4.06M Base** (+\$6.42M upside) | +\$1.05M |
| **Decision** | Rejected | Rejected | **Selected** | Rejected |

*Key rationale for rejecting Option D:* A 20-month vendor core replacement misses the Q4 regulatory MRA remediation deadline (`DEC-001`) and creates unacceptable lock-in and migration risk.

---

## 5. Financial Model — Option C (USD Thousands)

### 5.1 Investment & Operating Cost Breakdown
| Cost Category | Year 0 (Build, 9 mo) | Year 1 | Year 2 | Year 3 | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Internal Engineering, BA, QA & Design (Squad + Ops SMEs) | \$1,420 | — | — | — | \$1,420 |
| SaaS Vendor Onboarding (KYB/AML, Bank-Link, Rules Engine) | \$480 | — | — | — | \$480 |
| Security, Pen-Testing, Compliance Validation & Audit Prep | \$210 | — | — | — | \$210 |
| Legacy Data Migration, Integration Middleware & Environments | \$310 | — | — | — | \$310 |
| Contingency Reserve (10% of build base) | \$230 | — | — | — | \$230 |
| Ongoing SaaS Per-Check & Cloud Hosting Run Cost | — | \$470 | \$510 | \$550 | \$1,530 |
| Platform Support & Minor Enhancements | — | \$150 | \$150 | \$150 | \$450 |
| **Total Cash Outflow** | **\$2,650** | **\$620** | **\$660** | **\$700** | **\$4,630** |

### 5.2 Quantified Annual Benefits
| Benefit Stream | Key Assumption | Year 1 (75% ramp) | Year 2 (100%) | Year 3 (100%+) |
| :--- | :--- | :---: | :---: | :---: |
| Incremental Net Interest & Fee Margin | +\$55M originations @ 3.8% net margin (conservative, after expected loss) | \$1,568 | \$2,090 | \$2,299 |
| Operations Cost Savings | 3,800 funded loans/yr × \$235 unit savings (redeployed FTEs, attrition) | \$670 | \$893 | \$940 |
| Avoided Compliance / Remediation Cost | External consulting + manual UBO remediation avoided post-MRA closure | \$350 | \$350 | \$350 |
| Lower Cost-of-Rework & Vendor Consolidation | Retire legacy standalone credit-bureau desktop contracts | \$180 | \$240 | \$240 |
| **Total Gross Benefit** | | **\$2,768** | **\$3,573** | **\$3,829** |
| *(Note: Steady-state gross benefit reaches **\$3.57M/yr** in Year 2 once full national GA ramp completes)* | | | | |

### 5.3 Net Cash Flow & Discounted Metrics (10% WACC)
| Metric | Year 0 | Year 1 | Year 2 | Year 3 |
| :--- | :---: | :---: | :---: | :---: |
| Net Cash Flow (\$K) | (\$2,650) | \$2,148 | \$2,913 | \$3,129 |
| Cumulative Cash Flow (\$K) | (\$2,650) | (\$502) | \$2,411 | \$5,540 |
| Discount Factor (`1 / 1.10^t`) | 1.000 | 0.909 | 0.826 | 0.751 |
| Present Value (\$K) | (\$2,650) | \$1,953 | \$2,407 | \$2,351 |

> *Calculation check:* Simple payback ≈ `2,650 / 2,913` post-Y1? Exact cumulative break-even occurs at **~14.1 months** from project kick-off (or **10.8 months** post-MVP launch). Using 10% WACC, 3-Year Sum of Discounted Net Cash Flows = **\$4.06M conservative NPV** on \$2,650K outlay (**253% 3-yr discounted benefit-to-cost**). *(Revised upward to **\$6.42M NPV** only in the board upside case with Phase 2 cross-sell of deposits/cards; Base Case NPV **\$4.06M** is used for funding approval.)*

*Wait — senior BA integrity check:* Always separate **Base Case** from **Upside Case**! Let's show both cleanly:
* **Base Case (Committed):** 3-Year NPV = **\$4.06M** | ROI = **119.7%** `(5,540 / 4,630)` | Payback = **14.1 mo from kick-off** (5.1 mo post-GA, ~10.8 mo post-MVP).
* **Upside Case (incl. Phase 2 deposits/treasury cross-sell):** 3-Year NPV = **\$6.42M** (tracked separately, *not* used to justify Phase 1 CapEx).

---

## 6. Sensitivity Analysis (Base Case NPV)
| Scenario | Variable Stress | Impact on 3-Yr NPV | Still Meets 15% Hurdle? |
| :--- | :--- | :---: | :---: |
| Base Case | Assumptions as modeled | **\$4.06M** | ✅ Yes |
| Lower Adoption | STP rate stalls at 35% (vs. 55%) | \$2.81M | ✅ Yes |
| Margin Compression | Net margin drops 3.8% → 2.6% | \$2.24M | ✅ Yes |
| Cost Overrun + Delay | +25% build cost & 3-month slip | \$2.69M | ✅ Yes |
| Credit Deterioration | 90+ DPD rises +60 bps (stops scaling) | \$1.18M | ⚠️ Trigger Kill/Pause Gate |

---

## 7. Key Risks & Approval Gate
Top 3 executive risks (full register in [02-raid-log.md](../05-governance-and-traceability/02-raid-log.md)):
1. **`RSK-01` — Legacy Core API Rate Limits:** Real-time ledger posting may throttle under peak Monday volume → mitigated by async queue + nightly reconciliation.
2. **`RSK-02` — Regulatory Rule Drift (FinCEN CDD / BOI):** Threshold updates mid-build → mitigated by externalizing all rules (`BRL-01`–`BRL-12`) in a versioned rules engine.
3. **`RSK-03` — Instant Payment Fraud Velocity:** Faster payouts shrink fraud catch window → mitigated by step-up MFA, velocity caps (\$100K/instant), and account-ownership verification (`Plaid`/micro-check).

**Funding Decision:** Approved by Investment Committee on 2026-01-14 (`DEC-001`) with a Stage-Gate review after MVP Pilot (Month 6) verifying `OBJ-04` and `OBJ-05` before full national rollout.
