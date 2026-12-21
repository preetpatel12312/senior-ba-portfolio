# Interview Walkthrough Guide & Panel Q&A — Preet Patel

> **Purpose:** Use this guide to turn the *InstantPay Shield* portfolio into crisp, confident, Senior-level interview stories across Hiring Manager, Technical BA, and Executive/Behavioral rounds.

---

## 0. Bridging Your Real Experience → This Portfolio (30-Second Opener)
Use this whenever a recruiter asks *"Walk me through your background and this portfolio"*:
> *"I have **4.5+ years as a Project Manager and Senior Business Analyst** delivering regulated platforms—most recently leading a **HIPAA-compliant US Healthcare platform** with **UnitedHealthcare (UHC) and Availity payer API integrations** (improving team velocity by **40%**), after owning **ERP/CRM/HRMS** suites at CHL Group and **Pharma SaaS** for **50+ clients across 10+ countries** at ecubix. Because HIPAA, payer APIs, and pharma compliance share the same DNA as banking—strict audit trails, third-party APIs, exception queues, and zero-defect onboarding—I built **InstantPay Shield** as an independent 22-artifact FinTech reference portfolio to showcase how I execute every BA deliverable end to end."*

| Real Resume Strength | Maps Directly To (*InstantPay Shield* Artifact) |
| :--- | :--- |
| **UHC & Availity payer APIs + Postman/Sentry** | `API-01`–`API-05` contracts, `Idempotency-Key`, webhook HMAC & `504` reconciliation |
| **Broker & org onboarding (IRVx)** | As-Is/To-Be BPMN swimlanes, UBO capture & borrower UX wireframes |
| **HIPAA & Pharma regulatory compliance** | BSA/AML/FinCEN BRD, WORM 7-yr audit log, anti-tipping-off holds & `CR-004` |
| **OCR implementation (ecubix)** | OAuth bank-link + OCR PDF quality fallback (`FR-05`, `UAT-004`) |
| **+40% Agile velocity & dual Agile/Waterfall** | Hybrid governance (`BRD` + `Story Map` + Gherkin ACs + `RTM`) |
| **150+ users trained across 50+ global clients** | `SOP`, role-based training matrix, phased rollout & stakeholder RACI |

---

## 1. The 5-Minute Executive / Hiring Manager Walkthrough
Open [index.html](../index.html) or [README.md](../README.md) and hit **4 beats only**:
1. **The Business Problem (45 sec):** *"Northstar’s SME lending took 9.2 business days across 4 disconnected systems—41% abandonment, \$420 cost per funded loan, and 2 open Internal Audit MRAs on beneficial ownership."*
2. **The Strategic Decision (60 sec):** *"Rather than a risky 20-month core rip-and-replace (\$6.9M), I modeled Option C—a hybrid portal plus SaaS KYB and decoupled rules engine—delivering \$4.06M Base Case NPV (3-yr @ 10%), closing both MRAs pre-exam, and phasing MVP at ≤\$250K."* (`01-business-case.md`, `DEC-001`)
3. **Senior Craft / Where Most Projects Break (90 sec):** *"Three highlights: (a) I externalized credit/KYB policy into versioned decision tables (`DT-01`, `DT-02`), (b) I designed safe `504` timeout handling so ambiguous FedNow timeouts never blindly trigger a duplicate ACH payout (`DEC-005`), and (c) I absorbed a mid-flight regulatory change (`CR-004`) via a \$42K config flag inside contingency with zero GA slip."*
4. **Honest Business Outcome (60 sec):** *"At Day 90, STP hit 3.4 hours (62% share), abandonment dropped to 19%, both MRAs closed at 0.6% defect—and I honestly flagged two variances: unit cost was \$194 vs. \$185 due to small credit unions needing PDF fallbacks, and only 38% of eligible accounts were FedNow-enabled yet. Those became Phase 2 priorities."* (`03-post-implementation-review.md`)

---

## 2. The 15-Minute Deep-Dive Technical BA Script
Show **5 specific artifacts** in order (~3 min each):
1. **[Business Rules & Decision Tables](../02-requirements-and-product-definition/04-business-rules-and-decision-tables.md)** — Point out boundary handling (`DSCR 1.349` truncates to `1.34` → `REFER`, `DEC-004`) and Reg B reason codes.
2. **[UML Sequence & State Machine](../03-process-modeling-and-ux/02-uml-sequence-and-state-diagrams.md)** — Walk through the `DISBURSEMENT_RECONCILING` state and why `COMPLIANCE_HARD_STOP` is terminal.
3. **[STM Data Mapping & ERD](../04-data-integration-and-technical-specs/01-data-dictionary-and-stm-mapping.md)** — Highlight money in `BIGINT` cents, PII tokenization, and refusing to auto-trust legacy free-text UBO notes (`STM-06` / `ISS-01`).
4. **[API Contract Spec](../04-data-integration-and-technical-specs/03-api-contract-specification.md)** — Explain `Idempotency-Key`, HMAC webhook replay window (5 min), and fail-closed `503 AUDIT_UNAVAILABLE` (`DEC-008`).
5. **[RTM & UAT](../05-governance-and-traceability/01-rtm-traceability-matrix.md)** — Trace one single requirement (`BR-08` → `FR-14` → `US-402` → `BRL-11` → `API-04/05` → `UAT-013`) in 30 seconds.

---

## 3. 10 Tough Senior BA Interview Questions & Strong Answers

### Q1. *"Why did you include BOTH a BRD and Agile User Stories? Isn't that redundant?"*
> **Answer:** It’s intentional right-sizing for a **hybrid regulated environment**. The BRD (`BR-01`–`BR-14`) serves executives, Legal, and Internal Audit as the baselined contract of *what* and *why*. Developers never build off a 40-page BRD—they pull thin, INVEST User Stories (`US-101`–`US-402`) with Gherkin ACs. The RTM keeps both synced without double-writing prose.

### Q2. *"Your Business Case cites \$4.06M Base NPV and \$6.42M upside—why not sell the \$6.42M number to get faster approval?"*
> **Answer:** Senior BAs protect credibility. The \$6.42M figure assumed Phase 2 deposit/card cross-sell that wasn’t in Phase 1 scope. I anchored funding approval solely on the **Base Case (\$4.06M)** and ran sensitivity stress tests (including +25% overrun and +60 bps credit loss) so Finance and the Investment Committee could trust the floor.

### Q3. *"Tell me about a subtle ambiguity you caught that could have caused a production bug or loss."*
> **Answer:** Two great examples from the portfolio:
> 1. **`DEC-004` (DSCR rounding):** Standard `HALF_UP` rounding turned `1.349` into `1.35`, silently letting borderline borrowers auto-approve. I forced explicit truncation (`FLOOR`) and wrote `UAT-009` specifically for `1.349`.
> 2. **`DEC-005` / `ISS-02` (FedNow `504` timeout):** Early QA showed an ambiguous timeout retrying on ACH—which causes a **double payout** if FedNow actually settled. We added `DISBURSEMENT_RECONCILING` and mandatory `API-05` status checks before any fallback.

### Q4. *"How do you handle a mid-project regulatory change request without blowing the launch date?"*
> **Answer:** Reference **`CR-004`** (FinCEN BOI threshold). Instead of giving a binary "yes/no," I framed **3 options**: defer (\$185K future rewrite), **parameterized config flag now (\$42K from contingency, 0-day GA slip)**, or enforce 10% for everyone immediately (+3 wks, +6–8 pt abandonment hit). Presenting trade-offs side-by-side made the executive decision take 15 minutes.

### Q5. *"How do you push back on stakeholders who want to bypass controls to move faster?"*
> **Answer:** Translate controls into **risk + dollar/regulatory ownership**, and document the decision. Example: when discussing audit-store glitches (`DEC-008`), instead of arguing theoretically, I asked Compliance & Audit whether they would sign off on disbursing funds with missing audit evidence. Everyone aligned on fail-closed (`503 AUDIT_UNAVAILABLE`).

### Q6. *"What if a Relationship Manager refuses to use your new portal?"*
> **Answer:** Adoption is a requirements problem, not just a training problem. Early stakeholder mapping surfaced `RSK-05`: RMs worried digital self-service would steal commissions. Adding `BR-14` / `US-103` (immutable `?ref=RM-XXXX` attribution) turned RMs into portal advocates instead of saboteurs.

### Q7. *"Why store monetary amounts as `BIGINT` cents and keep `KYB_AML_CHECK` as 1-to-N?"*
> **Answer:** Floating-point arithmetic introduces penny rounding bugs across interest/recon calculations—integer cents eliminate that. And regulators ask *"What did you know at the time of payout, not just at application?"* Keeping `KYB_AML_CHECK` append-only (`1-to-N`) preserves both submission and pre-disbursement snapshots with timestamps and rule versions.

### Q8. *"How do you handle dirty legacy data during migration?"*
> **Answer:** Never auto-trust free text for regulated attributes. In `STM-06` / `ISS-01`, 148 legacy deals stored UBO details as free-text SharePoint notes missing DOB/equity %. We staged them, flagged missing fields, ran a targeted 3-day Ops remediation sprint, and gated cutover on zero row-count and \$0.00 dollar-total variance.

### Q9. *"How do you verify an AML hit without violating anti-tipping-off rules?"*
> **Answer:** UI copy and API responses are separate contracts. Internally, Compliance sees `PEP Match (0.87)` and full evidence; externally, the applicant portal and emails *only* show neutral status wording (*"requires additional standard review — Ref APP-XXXX"*). We test that explicitly in `UAT-007`.

### Q10. *"What didn't go perfectly in the 90-day PIR—what would you do differently next time?"*
> **Answer:** Two honest lessons: (1) We profiled dirty legacy free-text fields too late (`ISS-01` should be audited in Discovery Week 2), and (2) 26% of regional SMEs used small credit unions unsupported by our primary bank-link aggregator, pushing unit cost to **\$194 vs. \$185 target**. Next time I’d validate bank-coverage overlap against our top 200 existing customers *before* selecting a single aggregator.
