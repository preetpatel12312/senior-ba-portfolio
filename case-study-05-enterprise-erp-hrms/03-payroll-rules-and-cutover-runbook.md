# Payroll Rules, Cutover Runbook & 90-Day PIR

| Document ID | Version | Status | Author | Go-Live Sign-Off | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ERP-OPS-001` | 1.1 | Executed — Passed | Preet Patel | CFO & CHRO | 2026-09-15 |

---

## 1. Payroll, Overtime, Shift & Leave Rules (with Worked Edge Cases)

| Rule ID | Formula / Policy | Edge Case Worked Example |
| :---: | :--- | :--- |
| `PAY-01` | **Mid-Month Joiner Proration:** `(Monthly Gross / Calendar Days in Month) × Active Paid Days` | Joins **Apr 16** (30-day month, 15 active days), gross `\$6,000` → `(6,000 / 30) × 15 = $3,000.00`. |
| `PAY-02` | **Unpaid Leave (LWP) Deduction:** `(Monthly Gross / Calendar Days) × LWP Days` | 2 LWP days in 31-day May, gross `\$6,200` → deduction `(6,200 / 31) × 2 = $400.00`. |
| `PAY-03` | **Hourly Overtime:** `1.0×` up to `40 hrs/wk`; **`1.5×`** hours `40.01–60`; **`2.0×`** public holidays | Works `45 hrs` + `4 holiday hrs` @ `\$20/hr` → `(40×20) + (5×30) + (4×40) = $1,110.00`. |
| `PAY-04` | **Night Shift Differential:** `+12%` of base hourly rate for hours worked `22:00–06:00` | Shifts crossing midnight split cleanly by UTC/local timestamp so DST changes don't double-pay/under-pay! |
| `PAY-05` | **Retroactive Pay Delta:** Backdated promotion effective prior month posts separate **`RETRO_ADJ`** earning line (never overwrites closed pay period). | Closed April locked immutable; May payslip shows `+ $500.00 RETRO_ADJ (Apr)`. |
| `PAY-06` | **Offboarding Full & Final (F&F):** Accrue prorated unused PTO payout, subtract unreturned IT asset value **only** per signed policy & legal cap. | Laptop unreturned → triggers IT Asset flag before Finance releases F&F. |

---

## 2. Parallel Payroll Run Cutover Runbook
| Step | Timing | Action | Exit Gate / Owner |
| :---: | :---: | :--- | :--- |
| 1. Data Freeze & Cleansing | T − 35d | Deduplicate employee IDs, verify bank routing/account check-digits, reconcile active IT assets | **0** duplicate active IDs / HR + IT |
| 2. **Parallel Run #1 (Shadow)** | T − 28d | Run legacy Excel/payroll **and** CoreOps side-by-side on full 1,200 staff | Explain 100% of variances (gross, tax, net) |
| 3. Fix & Re-Test | T − 18d | Resolve rounding/shift-boundary defects; sign-off `SoD` audit test | 0 Sev-1 / Sev-2 defects |
| 4. **Parallel Run #2 (Gate)** | T − 7d | Re-run full cycle **live-equivalent**; compare bank-file totals penny-for-penny | **`$0.00` variance** required! (CFO sign-off) |
| 5. Go-Live Cutover | Day 0 | Legacy set read-only (7-yr archive); activate SSO + self-service + offboarding webhook | Hypercare war-room (10 bus. days) |

**Rollback Trigger:** Any unresolvable statutory tax error, **`>$0.00` unexplained bank-file total mismatch**, or SSO outage > 2 hrs on pay-run cutoff day → execute **last-known-good legacy payroll fallback** (kept warm for 1 cycle post-GA).

---

## 3. 90-Day Post-Implementation Review
| KPI | Baseline | Target | **90-Day Actual** | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Parallel Run Penny Variance | N/A | **\$0.00** | **\$0.00** *(Run #2)* | Run #1 caught 4 night-shift DST rounding items (fixed pre-GA!) |
| Monthly Payroll Close Time | 6.0 days | ≤ 2.0 days | **1.5 days** | 🟢 Exceeded |
| Payslip Manual Adjustments | 9.1% | ≤ 1.5% | **0.8%** | 🟢 Exceeded |
| Untracked / Ghost IT Assets | \$180K | < \$45K | **\$32K (-82%)** | 🟢 Offboarding laptop gate worked immediately |
