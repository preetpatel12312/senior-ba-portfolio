# Executive Insights Memo — Reducing First-90-Day SaaS Churn

**TO:** CEO, VP Product, VP Customer Success  
**FROM:** Preet Patel, Senior Business Analyst  
**DATE:** 2026-05-14  
**SUBJECT:** Root Cause of 14.8% Early Churn & 3 Prioritized Product Bets (**\$250K–\$390K/yr Opportunity**)

---

## 1. Bottom Line Up Front (BLUF)
Our recent uptick in 90-day logo churn (**12.9% → 14.8%**) is **not** driven by pricing or missing enterprise features. Warehouse SQL analysis (`BI-SQL-001`) shows **56% of Mid-Market accounts fail to connect their first API integration within 7 days**, and those accounts churn at **3.2×** the rate of integrated accounts (**27.4% vs. 8.5%**). Simultaneously, `API_AUTH` support SLA breaches climbed from **9.2% → 16.5%** in 5 months.

---

## 2. Important Analytical Caveat *(Correlation ≠ Causation)*
Before committing a full engineering quarter, note one honest nuance: *non-technical or low-urgency buyers* are both slower to connect APIs **and** more likely to churn regardless of UX. That is why Bet #1 is gated behind a controlled **A/B experiment (`EXP-014`)** rather than assuming 100% of the 18.9 pp gap is recoverable!

*Conservative uplift model (assuming **50%** causal attribution vs. pure selection bias):*
* **~320 annual new logos** (`\$14.2K` avg ACV): moving **+14 pp** (`~45` accounts/yr) from `27.4% → 8.5%` churn (`18.9 pp` delta) protects **~8.5 logos** on full attribution, or **~4.2–5 logos (~60K–70K)** purely from first-year signups—scaling to **\$121K–\$260K/yr** when compounding retained renewals & expansion across the `\$6.8M` ARR base.
* Plus **~\$130K/yr** support-cost avoidance from cutting `API_AUTH` SLA ticket volume ~30% → **\$250K–\$390K/yr total value**.

---

## 3. Three Prioritized Recommendations
| Priority | Initiative | Owner | Effort | Expected Impact |
| :---: | :--- | :--- | :---: | :--- |
| **1 (Now)** | **Launch `EXP-014`: Guided 3-Step API Setup Wizard + Live Key Tester** | Product + Eng | 3 weeks | Primary lever for `s3_api_7d` (+14 pp target) |
| **2 (Now)** | **Automated Day-3 & Day-5 CSM "No API Yet" Slack Alert** (uses Dashboard At-Risk view) | Customer Success | 3 days | Zero eng sprint wait; immediate save on high-ACV accounts |
| **3 (Next)** | **Interactive Webhook Replay & Self-Service `401/403` Diagnostics** | Platform Eng | 2 sprints | Cuts `API_AUTH` SLA ticket volume ~30% (**~\$130K/yr** support cost) |

## 4. Next Decision Needed
Approve **Sprint 12 allocation (3 wks)** for `EXP-014` and authorize **Day-3 CSM At-Risk alert** rollout this Friday. Next readout: **Week 6 interim guardrail check** (no early stopping on primary metric).
