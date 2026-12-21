# Business Rules Catalog & Decision Tables

| Document ID | Version | Rules Engine Ref | Author | Policy Owners | Effective Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `REQ-BRL-001` | 2.0 | `RULESET-2026.03` | Preet Patel, Senior BA | CCO & Chief Credit Officer | 2026-03-01 |

> **Why Separate Business Rules?** Credit thresholds, sanctions sensitivity, and payment limits change quarterly. Isolating them from functional code lets Northstar update policy in **≤ 3 business days** with full version history and zero unintended regressions.

---

## 1. Business Rules Catalog (`BRL-01` – `BRL-12`)

| Rule ID | Category | Plain-English Rule Definition | Parameter(s) / Current Value | Owner | Effective |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `BRL-01` | Eligibility | Borrower must be a US-formed legal entity (LLC, C-Corp, S-Corp, Partnership) with active status and no duplicate open application. | Duplicate window = **30 days** | Credit | 2026-03-01 |
| `BRL-02` | Compliance (CDD) | Capture every natural person owning ≥ **25%** equity (`CR-004` adds dormant config flag for **10%**) plus 1 Control Person. Any nested entity ≥25% triggers manual review. | Threshold = `0.25` (configurable) | CCO | 2026-03-01 |
| `BRL-03` | KYB | Entity EIN, legal name, and state of formation must match IRS/Secretary of State records; formation date ≥ **24 months** for STP eligibility. | Min age = **24 mo** (12–23 mo → `REFER`) | Credit / CCO | 2026-03-01 |
| `BRL-04` | AML / OFAC | Any OFAC/SDN match score ≥ **0.95** = immediate hard stop; score **0.80–0.94** or PEP/Adverse Media = Compliance Queue review. Pre-payout check max age = **24 hours**. | Hard ≥ `0.95`; Queue `0.80–0.94`; TTL = `24h` | CCO | 2026-03-01 |
| `BRL-05` | Industry Risk | Restricted NAICS codes (e.g., unlicensed MSB, cannabis, gambling, shell holdings) are ineligible for STP; Prohibited codes auto-decline. | Maintained in `restricted_naics_tbl` | CCO / Credit | 2026-03-01 |
| `BRL-06` | Credit — Cash Flow | Minimum **12-month Debt Service Coverage Ratio (DSCR)** and positive average daily balance (ADB) calculated from verified bank link/OCR. | STP ≥ **1.35**; Refer `1.10–1.34`; Decline < `1.10` | Credit | 2026-03-01 |
| `BRL-07` | Credit — Bureau | Commercial credit score (SBSS / Experian Intelliscore equivalent, 0–100 or FICO-SBSS scaled 300–850) drives auto-tiering. Using 300–850 normalized scale. | STP ≥ **710**; Refer `640–709`; Decline < `640` | Credit | 2026-03-01 |
| `BRL-08` | Credit — NSF / Overdraft | Excessive NSF/returned-item events in trailing 90 days indicate acute liquidity distress. | STP ≤ **2** NSFs; Refer `3–5`; Decline ≥ **6** | Credit | 2026-03-01 |
| `BRL-09` | Authority / Exposure | Auto-approval (STP) max loan amount capped at **\$250,000** (aggregate entity exposure). Loans **\$250,001–\$500,000** always require dual-control underwriting. | STP cap = **\$250K**; Dual control > **\$250K** | Credit | 2026-03-01 |
| `BRL-10` | Bankruptcy / Liens | Active Chapter 7/11 bankruptcy or unsatisfied federal tax lien > **\$25,000** results in automatic decline (`AA-04`). | Tax lien cap = **\$25K** | Credit | 2026-03-01 |
| `BRL-11` | Payment Rail | Disburse via **FedNow/RTP** iff `amount <= $100,000` AND routing number is real-time-enabled AND account-ownership score ≥ **0.85** AND fraud risk < **0.50**. Otherwise **ACH**. | Instant cap = **\$100K**; Match ≥ `0.85` | Treasury | 2026-03-01 |
| `BRL-12` | Fraud Velocity | Maximum **2** instant disbursements per entity in 30 days and maximum **\$150,000** instant rolling 30-day payout; higher triggers step-up ops release. | Max 2 txns / \$150K per 30d | CISO / Treasury | 2026-03-01 |

---

## 2. Decision Table `DT-01` — KYB, UBO & AML Risk Routing
*(Evaluated top-down; **highest severity rule wins** if multiple conditions fire.)*

| Rule Row | SoS / EIN Match | Entity Structure | OFAC / SDN Score | PEP / Adverse Media | Restricted NAICS | Resulting Status | Queue & SLA | Applicant Message |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| `R1` | Any | Any | **≥ 0.95** | Any | Any | **`COMPLIANCE_HARD_STOP`** | BSA Officer (2 hr) | Neutral review message *(no tipping off)* |
| `R2` | Any | Any | Any | Any | **Prohibited** | **`DECLINED` (`AA-07`)** | Auto (no queue) | Reg B Decline — Business type ineligible |
| `R3` | Any | Any | **0.80–0.94** | Any | Any | **`COMPLIANCE_HOLD`** | AML Analyst (4 hr) | Neutral review message |
| `R4` | Any | Any | < 0.80 | **True** | Any | **`COMPLIANCE_HOLD`** | EDD Analyst (8 hr) | Neutral review message |
| `R5` | Any | **Nested Entity ≥25%** | < 0.80 | False | Any | **`COMPLIANCE_HOLD`** | KYB Specialist (8 hr) | "Additional ownership verification needed" |
| `R6` | **Mismatch / Inactive** | Simple | < 0.80 | False | Clear | **`REFER_KYB`** | KYB Ops (6 hr) | "Please confirm legal name / EIN certificate" |
| `R7` | Match (Active) | Simple | < 0.80 | False | **High-Risk (Allowed)** | **`REFER_EDD`** | Credit + Compliance (12 hr) | "Under specialist review" |
| `R8` | Match (Active) | Simple | < 0.80 | False | Clear | **`KYB_PASS`** | Proceed to `DT-02` | "Verification complete" |

---

## 3. Decision Table `DT-02` — Credit Auto-Decisioning Matrix
*(Pre-condition: `DT-01` = `KYB_PASS`. First failing knockout rule produces `DECLINED` with mapped Reg B reason code.)*

| Tier / Rule | Time in Business | Bureau Score | 12-Mo DSCR | 90-Day NSFs | Open Lien / BK | Requested Amount | Outcome | Pricing Tier / Reg B Code |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `C1` | Any | Any | Any | Any | **Yes (> \$25K / BK)** | Any | **`DECLINED`** | `AA-04`: Public record / tax lien |
| `C2` | **< 12 mo** | Any | Any | Any | No | Any | **`DECLINED`** | `AA-01`: Insufficient business history |
| `C3` | Any | **< 640** | Any | Any | No | Any | **`DECLINED`** | `AA-02`: Business credit score below min |
| `C4` | Any | Any | **< 1.10** | Any | No | Any | **`DECLINED`** | `AA-03`: Insufficient cash-flow coverage |
| `C5` | Any | Any | Any | **≥ 6** | No | Any | **`DECLINED`** | `AA-05`: Excessive returned/NSF items |
| `C6` | ≥ 24 mo | **≥ 760** | **≥ 1.60** | 0 | No | ≤ \$250K | **`AUTO_APPROVED`** | **Tier A** (Prime + 2.25%) |
| `C7` | ≥ 24 mo | **710–759** | **1.35–1.59** | ≤ 2 | No | ≤ \$250K | **`AUTO_APPROVED`** | **Tier B** (Prime + 3.50%) |
| `C8` | ≥ 24 mo | ≥ 710 | ≥ 1.35 | ≤ 2 | No | **\$250K–\$500K** | **`REFER_DUAL_CONTROL`** | Senior UW + VP Credit (24 hr SLA) |
| `C9` | 12–23 mo *OR* | 640–709 *OR* | 1.10–1.34 *OR* | 3–5 | No | ≤ \$500K | **`REFER_UNDERWRITER`** | Standard UW Queue (16 hr SLA) |

### Boundary Case Check (Common Interview Trap!)
* *What if a borrower has Time in Business = 24 months, Score = 780, DSCR = 1.40, NSFs = 0, Amount = \$180K?* → Does **not** meet `C6` (DSCR < 1.60), so evaluates cleanly to **`C7` (`AUTO_APPROVED`, Tier B)** — **no gap**!
* *What if DSCR = 1.349?* → Explicitly rounded to 2 decimal places (`HALF_UP` → `1.35`) in engine spec? **No!** Credit Policy specified **truncation down to 2 decimals** (`1.34`) so borderline borrowers cannot round up into STP. Documented in `DEC-004`.

---

## 4. Reg B Adverse Action Reason Code Mapping
| Code | Customer-Facing Disclosure Text *(Legal Approved)* |
| :---: | :--- |
| `AA-01` | Length of time business has been established does not meet program minimum |
| `AA-02` | Commercial credit score does not meet underwriting threshold |
| `AA-03` | Insufficient historical business cash flow relative to proposed debt service |
| `AA-04` | Serious delinquency, tax lien, or bankruptcy record on file |
| `AA-05` | Frequency of non-sufficient funds (NSF) or overdraft events in recent banking history |
| `AA-07` | Industry or business activity outside current credit policy eligibility |
