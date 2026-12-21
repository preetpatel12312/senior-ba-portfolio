# A/B Experiment Spec & Executive Dashboard Wireframe

| Document ID | Status | Author | Experiment Owner | Date |
| :--- | :--- | :--- | :--- | :--- |
| `BI-EXP-001` | Ready for Launch | Preet Patel | Head of Product & CS | 2026-05-11 |

---

## 1. A/B Experiment Design — `EXP-014`: Guided API Setup Wizard
* **Hypothesis:** *Because **56% of Mid-Market accounts drop off before connecting their first API in 7 days**, replacing static API docs with an interactive **3-step Guided Setup Wizard + auto-key tester** (plus a Day-3 Slack alert to CSMs if incomplete) will lift **Day-7 API Activation** from **44% → ≥58% (+14 pp)** without increasing onboarding support tickets.*
* **Unit of Randomization:** **`account_id`** (never `user_id` — prevents teammates inside one company seeing mixed UX!).
* **Stratification:** Balanced by `plan_tier` (SMB vs. Mid-Market) and `tech_stack`.
* **Statistical Parameters:** Baseline `p₁ = 44%`, **MDE = +14 pp** (`p₂ = 58%`), two-sided `α = 0.05`, Power = **`80%`** → **~199 accounts per arm** (~10 weeks at 20 signups/wk/arm). Pre-register stopping rule: **no early peeking on the primary metric!**

| Metric Type | Metric | Baseline | Target / Guardrail |
| :--- | :--- | :---: | :--- |
| **Primary** | Day-7 First API Connected (`s3_api_7d`) | 44.0% | **≥ 58.0%** (`p < 0.05`) |
| **Secondary** | 90-Day Logo Churn *(lagged follow-up)* | 14.8% | Directionally ≤ 11.0% |
| **Guardrail 1** | `API_AUTH` Support Tickets / 100 Accounts | 18.2 | Must NOT exceed **22.0** |
| **Guardrail 2** | Median Time-to-First-Workflow-Live | 16.4 days | Must NOT regress > +0.5d |
| **Guardrail 3** | API Key Validation Error Rate (`401/403`) | 6.1% | Must stay **≤ 7.0%** |

* **Ship Rule:** Ship 100% iff Primary beats Control significantly (`p < 0.05`) **and** zero guardrails breach.  
* **Kill / Iterate Rule:** Any guardrail breaches > 10% worse → pause experiment immediately and inspect error logs.

---

## 2. Executive Churn & SLA Dashboard Wireframe

```text
+------------------------------------------------------------------------------+
|  PULSEOPS EXECUTIVE PULSE    [Last 90 Days ▾] [Tier: All ▾]  Data: 06:00 UTC |
+------------------------------------------------------------------------------+
|  [ARR Active]      [90-Day Churn]      [D7 API Activation]   [P90 SLA Resp]  |
|    $6.80M            14.8%  ▲+1.9pp      51.5%  ▼-4.2pp        6.4 hrs ⚠     |
+------------------------------------------------------------------------------+
|  ONBOARDING FUNNEL (All Cohorts)        |  90-DAY CHURN BY D7 API STATUS     |
|  1. Signup         [████████████] 100%  |  API Connected ≤7d: [███     ] 8.5%|
|  2. Workspace      [███████████ ]  89%  |  No API by Day 7:   [████████]27.4%|
|  3. Team Invited   [████████    ]  68%  |                                    |
|  4. API ≤7d ★      [█████       ]  44%  |  AT-RISK ACCOUNTS (No API @ Day 5) |
|  5. Live ≤14d      [████        ]  38%  |  • Vertex Ops ($24K) — CSM: Maya   |
|                                         |  • Cobalt Mfg ($18K) — CSM: Dev    |
+-----------------------------------------+------------------------------------+
|  TICKET SLA BREACH TREND (API_AUTH / WEBHOOK_SYNC)                           |
|  Oct: 9.2%  |  Nov: 11.0%  |  Dec: 12.8%  |  Jan: 14.1%  |  Feb: 16.5% ⚠     |
+------------------------------------------------------------------------------+
```
