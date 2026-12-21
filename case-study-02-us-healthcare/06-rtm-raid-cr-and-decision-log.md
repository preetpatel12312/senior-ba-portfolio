# RTM, RAID Log, Change Request (`HC-CR-002`) & Decision Log

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `HC-GOV-001` | 1.1 | Active | Preet Patel | 2026-06-18 |

---

## 1. End-to-End Traceability Matrix (RTM)
| Obj | BR | FR / NFR | Story | EDI / Rule | API / Table | UAT | Status |
| :---: | :---: | :--- | :---: | :--- | :--- | :---: | :---: |
| `HC-OBJ-01` | `HC-BR-01` | `HC-FR-01`, `HC-FR-02`, `HC-NFR-05` | `HC-US-101`, `HC-US-102` | `HC-DEC-002`, `HC-DEC-003` | `HC-API-01`, `ELIGIBILITY_CHECK` | `HC-UAT-001`–`003` | ✅ Verified |
| `HC-OBJ-02`, `03` | `HC-BR-02`, `04` | `HC-FR-03`, `HC-FR-04` | `HC-US-103` | `EB*B/C/MSG`, `AAA`, `HC-DT-01` | `ELIGIBILITY_CHECK` | `HC-UAT-004`–`006` | ✅ Verified |
| `HC-OBJ-01` | `HC-BR-03` | `HC-FR-05` | — | OCR confidence <0.85 | Card OCR svc | `HC-UAT-007` | ✅ Verified |
| `HC-OBJ-04` | `HC-BR-05` | `HC-FR-07` | — | `HC-DT-01 E1` | `PROVIDER.licensed_states` | `HC-UAT-008` | ✅ Verified |
| `HC-OBJ-05` | `HC-BR-06` | `HC-FR-08` | `HC-US-104` | NPI Luhn + BAA Gate | `ORGANIZATION_TENANT` | `HC-UAT-009` | ✅ Verified |
| `HC-OBJ-02` | `HC-BR-07` | `HC-FR-06` | — | `HC-CR-002` | `PATIENT_COVERAGE.cob_rank` | `HC-UAT-010` | ✅ Verified |
| `HC-OBJ-04` | `HC-BR-08`, `09` | `HC-FR-09`, `10`, `HC-NFR-01`–`07` | `HC-US-105`, `106` | `§164.312`, `HC-DEC-004` | `HIPAA_AUDIT_EVENT`, RLS | `HC-UAT-011`, `012` | ✅ Verified |

---

## 2. Healthcare RAID Log (Top Items)
| ID | Type | Description | Severity / Impact | Mitigation / Resolution | Status |
| :---: | :---: | :--- | :---: | :--- | :---: |
| `HC-RSK-01` | Risk | Availity scheduled Sunday maintenance window disrupts weekend urgent telehealth checks. | High (12) | Cache valid ≤48h + gracefully mark `MANUAL_PAYER_CALL` / self-pay option — never block urgent care. | Controlled |
| `HC-RSK-02` | Risk | Payer omits telehealth POS `02/10` indicator in generic `271` response, leading to surprise bills. | High (12) | Default unknown telehealth flag to softer warning copy; expand direct-payer map quarterly. | Monitoring |
| `HC-ISS-01` | Issue | `EB06=23` (total annual deductible) was initially parsed instead of `EB06=29` (**remaining** deductible) in SIT! | Critical | Caught pre-UAT via `HC-UAT-002`; added strict qualifier filter in parser unit tests. | Closed |
| `HC-DEP-01` | Dep | Legal execution of Availity + Cloud Vendor **BAAs** prior to staging PHI test data. | Critical | Completed Week 5; synthetic test data enforced until signed. | Closed |

---

## 3. Worked Change Request — `HC-CR-002` (Secondary Insurance / COB)
* **Requested By:** VP, Revenue Cycle (Sprint 4)
* **Change:** Add optional **Secondary Insurance (`cob_rank=2`)** capture & sequential primary→secondary eligibility check, plus `COB_CONFLICT` alert when payers disagree on primacy.
* **Impact Options:**
  * *Defer to Phase 2:* \$0 now, keeps **~2.1% dual-covered claim denials** (~`\$140K/yr` leakage).
  * ***Selected — Option B (Lightweight Sequential COB):*** **\$36K** from contingency, **+5 sprint days** (0-day GA slip), additive `cob_rank` column + 1 UAT scenario (`HC-UAT-010`).
  * *Full Automated Coordination & Secondary 837 Claim Splitter:* \$160K, +4 wks (rejected — out of R1.0 scope).
* **Approval:** VP RevCycle & Privacy Officer signed 2026-04-14.

---

## 4. Decision Log (`HC-DEC-001` – `HC-DEC-005`)
| ID | Date | Decision | Rejected Alternative(s) | Rationale |
| :---: | :---: | :--- | :--- | :--- |
| `HC-DEC-001` | 2026-02-10 | **Hybrid Availity + Direct UHC API** | Single-payer UHC only (28% reach); full EHR replacement (\$4.8M, 24 mo) | Balances 94% payer reach with deep real-time benefit data for top payer (29% vol). |
| `HC-DEC-002` | 2026-02-22 | **6s UHC Timeout + Circuit Breaker → Availity** | Wait 30s on UHC (stalls virtual waiting room) | Keeps p90 check-in snappy while preventing cascading outages. |
| `HC-DEC-003` | 2026-02-26 | **Force Cache Bypass on Jan 1–2** | Blind 48h TTL across calendar year boundary | Annual deductible resets invalidate Dec 31 estimates. |
| `HC-DEC-004` | 2026-03-01 | **Allow Break-the-Glass w/ Mandatory Re-Auth + 5-min Privacy Alert** | Hard block clinician emergency access | Patient safety first; accountability enforced via real-time Privacy audit. |
| `HC-DEC-005` | 2026-03-09 | **Zero Raw PHI in Logs, Sentry, or BI Warehouse** | Debug-log raw 271 payloads in Prod | Prevents accidental HIPAA breach via observability tools (`HC-NFR-04`). |
