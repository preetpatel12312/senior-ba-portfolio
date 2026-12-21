# AI Governance, Unit Economics (Token ROI) & 90-Day PIR

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `AI-GOV-001` | 1.0 | Completed | Preet Patel | 2026-09-30 |

---

## 1. Unit Economics — Token Cost vs. Nurse Time Saved
*Assumptions:* **4,500 PAs/month** · Nurse fully loaded rate = **\$45/hr (\$0.75/min)** · Average context ≈ **14,000 input tokens** + **1,500 output tokens** (incl. 1 retry buffer avg `1.12×`).

| Cost / Benefit Component | Calculation | Per PA | Monthly (4,500 PAs) |
| :--- | :--- | :---: | :---: |
| **LLM Inference (BAA Zero-Ret.)** | `(14K × $3.00/M + 1.5K × $15.00/M) × 1.12` | \$0.072 | \$324 |
| **OCR + Vector Hosting + Redaction** | Infra amortized across 4,500 PAs | \$0.038 | \$171 |
| **Total Variable AI Run Cost** | | **\$0.11 / PA** | **\$495 / mo** |
| **Nurse Time Saved (90-Day Actual)** | `28.0 min → 9.5 min` (**18.5 min saved** × \$0.75/min) | **\$13.88 / PA** | **\$62,438 / mo** |
| **Net Monthly Operational Value** | `Gross labor freed − AI run cost` | **\$13.77 / PA** | **\$61,943 / mo** *(**~\$743K/yr**)* |

*(Note: Build CapEx = \$380K → simple payback ≈ **6.1 months** post-GA, excluding additional revenue gain from fewer PA denials!)*

---

## 2. Model & Prompt Change Control Lifecycle
1. **Trigger:** New payer policy PDF, drift alert (edit rate > 20%), or vendor model deprecation.
2. **Sandbox Regression:** Run full 300-case Gold Set (`AI-EVL-001`) comparing `vCurrent` vs. `vCandidate`.
3. **Medical Director + Privacy Sign-Off:** Required if faithfulness drops > 0.5 pts, abstention drops, or any new data field touches the prompt.
4. **Canary Rollout:** 10% clinics for 48 hrs → 100% GA with instant rollback to previous immutable `prompt_version`.

---

## 3. 90-Day Post-Implementation Review (Honest Results)
| Metric | Baseline | Target | **90-Day Actual** | Notes / Honest Variance |
| :--- | :---: | :---: | :---: | :--- |
| Drafting Time / PA | 28.0 min | ≤ 12.0 min | **9.5 min (-66%)** | 🟢 Exceeded |
| Missing-Doc Rejection Rate | 18.4% | ≤ 8.0% | **6.8%** | 🟢 Exceeded |
| Nurse Acceptance Without Major Edit | N/A | ≥ 75% | **81%** | 🟢 Strong trust driven by inline citations |
| **Uncited Hallucination / PHI Incidents** | N/A | **0** | **0** | 🟢 Clean HIPAA security review |
| **Handwritten Fax Scan Accuracy** | N/A | ≥ 85% | **61% (Gap!)** | 🟡 **Honest failure mode:** Messy cursive faxes bypass auto-draft → routed straight to manual nurse queue with clear banner; exploring specialized handwriting OCR in Phase 2 |
