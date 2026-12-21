# Production SQL — Funnel, Cohort Retention & SLA Breach Analysis

| Document ID | Warehouse Dialect | Author | Date |
| :--- | :--- | :--- | :--- |
| `BI-SQL-001` | PostgreSQL / Snowflake ANSI SQL | Preet Patel | 2026-05-06 |

---

## 1. Query 1 — Onboarding Activation Funnel (Where Do Accounts Drop Off?)
```sql
WITH base AS (
  SELECT
    a.account_id,
    a.plan_tier,
    a.created_at::date AS signup_date,
    MAX(CASE WHEN e.event_name = 'workspace_created' THEN 1 ELSE 0 END) AS s1_workspace,
    MAX(CASE WHEN e.event_name = 'team_invited'      THEN 1 ELSE 0 END) AS s2_invited,
    MAX(CASE WHEN e.event_name = 'api_connected'
             AND e.event_ts <= a.created_at + INTERVAL '7 days'
             THEN 1 ELSE 0 END)                                         AS s3_api_7d,
    MAX(CASE WHEN e.event_name = 'first_workflow_live'
             AND e.event_ts <= a.created_at + INTERVAL '14 days'
             THEN 1 ELSE 0 END)                                         AS s4_live_14d
  FROM dim_accounts a
  LEFT JOIN fct_product_events e
    ON e.account_id = a.account_id
  WHERE a.is_test_account = FALSE
    AND a.created_at >= DATE '2025-10-01'
    AND a.created_at <  DATE '2026-04-01'
  GROUP BY 1, 2, 3
)
SELECT
  plan_tier,
  COUNT(*)                                                              AS signups,
  ROUND(100.0 * SUM(s1_workspace) / COUNT(*), 1)                        AS pct_workspace,
  ROUND(100.0 * SUM(s2_invited)   / NULLIF(SUM(s1_workspace), 0), 1)    AS pct_invited_of_s1,
  ROUND(100.0 * SUM(s3_api_7d)    / NULLIF(SUM(s2_invited), 0), 1)      AS pct_api7d_of_s2,
  ROUND(100.0 * SUM(s4_live_14d)  / NULLIF(SUM(s3_api_7d), 0), 1)       AS pct_live_of_s3
FROM base
GROUP BY plan_tier
ORDER BY signups DESC;
```
*Result insight:* **89%** finish workspace setup and **76%** invite teammates — the steep cliff hits at **`s3_api_7d` (only 44% on Mid-Market accounts)**.

---

## 2. Query 2 — 90-Day Churn Stratified by Day-7 API Activation
```sql
WITH activated AS (
  SELECT
    a.account_id,
    a.arr_usd,
    a.churned_90d::int AS is_churned_90d,
    BOOL_OR(e.event_name = 'api_connected'
            AND e.event_ts <= a.created_at + INTERVAL '7 days') AS api_7d_flag
  FROM dim_accounts a
  LEFT JOIN fct_product_events e
    ON e.account_id = a.account_id
  WHERE a.is_test_account = FALSE
    AND a.created_at <= CURRENT_DATE - INTERVAL '90 days' -- avoid right-censoring!
  GROUP BY 1, 2, 3
)
SELECT
  COALESCE(api_7d_flag, FALSE)                         AS activated_api_7d,
  COUNT(*)                                             AS accounts,
  ROUND(SUM(arr_usd) / 1000.0, 1)                      AS arr_k,
  ROUND(100.0 * AVG(is_churned_90d), 1)                AS churn_90d_pct
FROM activated
GROUP BY 1
ORDER BY 1 DESC;
```
*Result:* `TRUE` → **8.5%** churn (`N=247`) · `FALSE` → **27.4%** churn (`N=233`) — a **3.2× gap**! *(Note: `created_at <= CURRENT_DATE - 90 days` prevents right-censoring bias.)*

---

## 3. Query 3 — Support Ticket P90 SLA Breach & Trend by Tier
```sql
SELECT
  DATE_TRUNC('month', t.created_at)::date                               AS month,
  a.plan_tier,
  COUNT(*)                                                              AS total_tickets,
  ROUND(PERCENTILE_CONT(0.90) WITHIN GROUP
        (ORDER BY t.first_response_minutes) / 60.0, 2)                  AS p90_first_resp_hrs,
  ROUND(100.0 * SUM(CASE WHEN t.breached_sla THEN 1 ELSE 0 END)
        / COUNT(*), 1)                                                  AS sla_breach_pct
FROM fct_support_tickets t
JOIN dim_accounts a ON a.account_id = t.account_id
WHERE a.is_test_account = FALSE
  AND t.category IN ('API_AUTH', 'WEBHOOK_SYNC', 'ONBOARDING')
  AND t.created_at >= DATE '2025-10-01'
GROUP BY 1, 2
HAVING COUNT(*) >= 10
ORDER BY month DESC, sla_breach_pct DESC;
```

---

## 4. Mandatory Data-Quality Checks Run Before Reporting
1. **Test-account leak:** Assert `COUNT(*) WHERE email LIKE '%@pulseops.internal%' AND is_test_account = FALSE` = **`0`**.
2. **Duplicate events:** Deduplicate on `(account_id, event_name, idempotency_key)` before funnel aggregation.
3. **Null join coverage:** Verify ≥99.5% of `fct_support_tickets.account_id` match `dim_accounts` (`LEFT JOIN ... IS NULL` check).
