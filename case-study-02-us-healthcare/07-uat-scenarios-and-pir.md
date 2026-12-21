# UAT Scenarios (`HC-UAT-001`–`012`) & 90-Day Post-Implementation Review

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `HC-TST-001` | 1.0 | Executed — Passed | Preet Patel | 2026-10-15 |

---

## 1. Key UAT Scenarios (Synthetic Non-PHI Test Data Only)
| ID | Category | Test Scenario | Expected Outcome | Result |
| :---: | :--- | :--- | :--- | :---: |
| `HC-UAT-001` | Happy Path | UHC active patient, video visit in TX (licensed MD). | Calls `UHC_DIRECT` <4.5s, shows `$30` copay & opens waiting room. | ✅ Pass |
| `HC-UAT-002` | EDI Qualifier | X12 `271` contains *both* `EB06=23` (`$1,500`) and `EB06=29` (`$450`). | Parses **`$450` remaining** (not `$1,500` total — regression check for `HC-ISS-01`). | ✅ Pass |
| `HC-UAT-003` | Resilience + Date | Simulate UHC `504` (>6s); also test Dec 31 cached check on Jan 1 visit. | Fails over to `AVAILITY_FALLBACK`; Jan 1 bypasses 48h cache cleanly. | ✅ Pass |
| `HC-UAT-004` | Carve-Out | Active medical `EB01=1` + `EB*MSG` separate MH vendor. | Routes `CARVE_OUT_VERIFY`; hides `$0.00` copay. | ✅ Pass |
| `HC-UAT-005` | Negative (`AAA`) | Availity returns `AAA*72` (Invalid Member ID) & `AAA*42` (Payer down). | `72` prompts patient card fix; `42` routes `MANUAL_PAYER_CALL` (zero raw EDI shown). | ✅ Pass |
| `HC-UAT-006` | Inactive / POS | Plan inactive (`EB01=6`); telehealth excluded (`POS 10`). | Offers card update / self-pay consent flow clearly. | ✅ Pass |
| `HC-UAT-007` | Card OCR | Blurry insurance photo uploaded on mobile web. | Rejects cleanly w/ retake prompt; temp image purged immediately. | ✅ Pass |
| `HC-UAT-008` | Telemed Safety | Patient in NY matched with TX-only licensed clinician. | `HARD_STOP_LICENSE` blocks room, transfers to NY-licensed provider. | ✅ Pass |
| `HC-UAT-009` | Onboarding Gate | Clinic passes NPI Luhn check with `baa_signed = false`. | Live activation blocked `403 BAA_REQUIRED`. | ✅ Pass |
| `HC-UAT-010` | COB (`HC-CR-002`) | Patient has Primary + Secondary; payers disagree on primacy. | Sequential checks run; flags `COB_CONFLICT` to Billing Queue. | ✅ Pass |
| `HC-UAT-011` | RBAC / Tenant | Broker tries Medical Report URL; Clinic A queries Clinic B token. | Both blocked (`403 FORBIDDEN_MINIMUM_NECESSARY` / RLS 0 rows) + audit alert. | ✅ Pass |
| `HC-UAT-012` | Break-Glass & Log | Clinician invokes `EMERGENCY_CARE` override; scan Sentry/logs for mock PHI. | 60-min access + 5-min Privacy Officer alert; **0 raw PHI** in logs/Sentry. | ✅ Pass |

---

## 2. 90-Day Post-Implementation Review (Forecast vs. Actuals)
| Objective / Metric | Baseline | Target | **90-Day Actual** | Status & Honest Variance |
| :--- | :---: | :---: | :---: | :--- |
| Pre-visit Verification Time | 17.8 min | ≤ 15 sec (≥75% auto) | **14 sec (79% auto)** | 🟢 Exceeded (`UHC_DIRECT` hit 99.4% availability) |
| Eligibility Claim Denial Rate | 14.2% | ≤ 4.0% | **3.1%** | 🟢 Exceeded (saved ~`\$1.08M` annualized run-rate) |
| Upfront Copay Accuracy | 71% | ≥ 90% | **87.6%** | 🟡 **-2.4 pt gap:** Small regional payers omit `POS 10` telehealth copay overrides; mapped in Phase 2 |
| HIPAA Audit Findings / Logs | Partial / shared | 0 findings / 100% | **0 findings / 100%** | 🟢 Clean pass; 2 legitimate Break-the-Glass events reviewed within SLA |
| Clinic / Broker Onboarding | 21 days | ≤ 5 bus. days | **4.6 bus. days** | 🟢 Met (digital BAA gate cut back-and-forth emails 70%) |

### Next-Phase Backlog (Phase 2)
1. **Automated Prior Authorization (`X12 278`)** & **Electronic Remittance (`835`) reconciliation**
2. **Direct secondary payer API connectors** for top 5 regional Medicaid/BCBS plans (lifting copay accuracy 87.6% → 94%+)
3. **Mental-health carve-out vendor directory lookup** inside the Billing Queue
