# Case Study 4: **MedAssist Copilot** — HIPAA-Safe AI Prior Authorization Assistant

> **Author:** Preet Patel — Senior Business Analyst & Project Manager  
> **Disclaimer:** *MedAssist Copilot* is a **fictional, sanitized portfolio case study** demonstrating modern **AI Product BA & Governance** skills inside a regulated US Healthcare (HIPAA) environment. No proprietary employer, vendor, or patient data is used.

---

## Executive Snapshot
| Attribute | Summary |
| :--- | :--- |
| **Product Scope** | Assistive RAG copilot that drafts **Prior Authorization (PA)** clinical packets from EHR notes & payer policies — **mandatory nurse/clinician sign-off before submission** |
| **Business Problem** | Nurses spent **28 min/PA** digging through 40-page PDFs & payer policies (`~4,500 PAs/mo`); **18.4%** rejected for missing documentation (*"failed conservative therapy"*, missing imaging dates) |
| **Safety Stance** | **Assistive, NEVER autonomous:** Zero auto-submit, zero clinical diagnosis, **inline citations required** for every claim, **zero-data-retention BAA** LLM endpoint, **PHI redaction** pre-inference |
| **Headline Outcome (90-Day PIR)** | Drafting time cut **28 min → 9.5 min (-66%)** · Missing-doc rejections **18.4% → 6.8%** · **\$0.11/PA** inference cost vs. **\$13.88/PA** nurse time saved · **0 PHI leaks / 0 un-cited hallucinations** |

---

## Navigation (4 Integrated Artifacts)
1. [01-ai-product-spec-and-hipaa-guardrails.md](01-ai-product-spec-and-hipaa-guardrails.md) — RAG architecture Mermaid diagram, **PHI redaction**, citation/grounding contract, refusal rules, and zero-retention BAA requirements.
2. [02-eval-rubric-goldset-and-testing.md](02-eval-rubric-goldset-and-testing.md) — **300-case Gold-Set Evaluation**, precision/recall/faithfulness rubric, adversarial prompt-injection tests, and release gates.
3. [03-governance-cost-roi-and-pir.md](03-governance-cost-roi-and-pir.md) — Exact **Token Economics vs. Nurse Labor ROI**, prompt/model version change control, drift monitoring, and 90-day PIR (honest failure mode: handwritten fax scans).
