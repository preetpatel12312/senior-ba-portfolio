# Case Study 6: **PulseOps BI** — SQL Funnel, Churn & SLA Analytics Deep-Dive

> **Author:** Preet Patel — Senior Business Analyst & Project Manager  
> **Disclaimer:** *PulseOps BI* is a **fictional, sanitized B2B SaaS analytics case study** demonstrating **production-style SQL**, **A/B experiment design**, **executive dashboard wireframing**, and **data-driven product decisioning**. All figures are illustrative.

---

## Executive Snapshot
| Attribute | Summary |
| :--- | :--- |
| **Product Context** | Multi-tenant B2B workflow SaaS (**480 active accounts**, **\$6.8M ARR**, avg ACV **\$14.2K**) experiencing elevated **first-90-day logo churn (14.8%)** and rising enterprise SLA tickets |
| **BA Role** | Diagnosed root causes via warehouse SQL, framed 3 prioritized product bets, designed an **A/B guided-onboarding experiment** (`N=120` accounts/arm), and defined executive KPI dashboard |
| **Core Finding** | Accounts that failed to connect their **first API integration within 7 days** churned at **3.2×** the rate of integrated accounts (**27.4% vs. 8.5%**) — *not* pricing! |
| **Projected Impact** | Guided API Setup Wizard + Day-3 CSM alert + webhook diagnostics projected at **\$250K–\$390K/yr** total value (direct ARR protected + support savings, validated via A/B test) |

---

## Navigation (4 Integrated Artifacts)
1. [01-sql-cohort-funnel-and-sla-queries.md](01-sql-cohort-funnel-and-sla-queries.md) — Production-style **SQL** (CTEs, window functions, cohort retention, step funnel, P90 SLA breach query, & data-quality checks).
2. [02-ab-experiment-and-dashboard-spec.md](02-ab-experiment-and-dashboard-spec.md) — **A/B Experiment Spec** (hypothesis, MDE, guardrails, ship/kill criteria) + **ASCII Executive Dashboard Wireframe**.
3. [03-insights-memo-and-recommendations.md](03-insights-memo-and-recommendations.md) — Crisp **1-page Executive Insights Memo** separating correlation vs. causation and recommending 3 sequenced bets.
