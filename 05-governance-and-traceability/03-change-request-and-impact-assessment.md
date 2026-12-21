# Change Request & Impact Assessment — `CR-004`

| CR ID | Title | Requested By | Submitted | Priority | Status |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **`CR-004`** | Configurable Beneficial Ownership (BOI) Threshold Support (25% → future 10%) & Entity-Type Flag | Chief Compliance Officer | 2026-04-06 (Sprint 4) | High (Regulatory Prep) | **Approved (Option B)** |

---

## 1. Background & Change Description
During Sprint 4, Compliance Legal issued an advisory noting pending regulatory guidance that could lower certain high-risk industry Beneficial Ownership verification thresholds from **25% equity** to **10% equity**, and require explicit capture of **ownership entity layers**.

* **Requested Change:** Support configurable ownership threshold *by risk tier* (default `25%`, switchable to `10%` for High-Risk NAICS without code deployment) + persist `owner_type` (`NATURAL_PERSON` vs. `LEGAL_ENTITY`) and nested-entity alert flag.
* **Why Mid-Project?** Waiting until after GA would force a breaking schema migration on active `beneficial_owner` records and risk new audit observations.

---

## 2. Options & Impact Analysis

| Dimension | Option A: Defer to Phase 2 (2027) | Option B: Parameterized Schema + Config Flag Now *(Recommended)* | Option C: Enforce 10% for *All* Applicants Immediately |
| :--- | :--- | :--- | :--- |
| **Scope Added** | None now | Add `ubo_threshold_pct` config param to `BRL-02` + `owner_type` field + dynamic UI label | Same as B + rewrite KYB vendor pricing & borrower portal UX |
| **Cost Impact** | \$0 now (est. **\$185K** rework later) | **\$42,000** (covered within \$230K contingency!) | \$115,000 + higher vendor per-check fees (+\$68K/yr) |
| **Schedule Impact** | 0 days | **+4 sprint days** (absorbed inside Sprint 5 buffer; **0-day GA slip**) | **+3 weeks** (jeopardizes pre-exam audit window!) |
| **Customer Friction / Abandonment** | None | None today (keeps 25% default active) | **High** — pushes abandonment up est. +6–8 pts unnecessarily |
| **Compliance / Audit Posture** | ⚠️ Weak (re-migration risk) | **✅ Strong** (future-proof, exam-ready) | ✅ Strong, but gold-plated |
| **Data / API Impact** | Future breaking change | Non-breaking additive columns in `BENEFICIAL_OWNER` & `API-01` | Same + full Ops queue overload |
| **UAT Effort** | None | +2 test scenarios (`UAT-005` & `UAT-006`) | +12 test scenarios |

---

## 3. Detailed Artifact Impact Checklist (Option B)
| Artifact Updated | Specific Delta |
| :--- | :--- |
| [01-brd.md](../02-requirements-and-product-definition/01-brd.md) | `BR-03` updated to reference configurable tier flag |
| [02-frd-and-nfr-specification.md](../02-requirements-and-product-definition/02-frd-and-nfr-specification.md) | `FR-03` adds `COMPLEX_STRUCTURE` handling |
| [04-business-rules-and-decision-tables.md](../02-requirements-and-product-definition/04-business-rules-and-decision-tables.md) | `BRL-02` parameterizes threshold; `DT-01 R5` routes nested entities |
| [02-conceptual-and-logical-erd.md](../04-data-integration-and-technical-specs/02-conceptual-and-logical-erd.md) | `BENEFICIAL_OWNER.owner_type` enum + `BUSINESS_ENTITY.structure_type` |
| [03-api-contract-specification.md](../04-data-integration-and-technical-specs/03-api-contract-specification.md) | `API-01` JSON payload includes `owner_type` |
| [02-raid-log.md](02-raid-log.md) | `RSK-02` downgraded from **Red (15)** to **Green (4)** |

---

## 4. Formal Approval Decision
* **Approved Option:** **Option B** (\$42K from contingency; **\$188K contingency remaining**; **0-day slip** to Week 36 GA).
* **Approvers:** VP Commercial Lending (Sponsor), Chief Compliance Officer, Head of Engineering — signed **2026-04-09**.
* **Explicit Condition:** Keeping active threshold at **25%** until Compliance issues written policy activation memo for high-risk NAICS tiers.
