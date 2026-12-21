# BRD, Functional Requirements & HIPAA NFR Specification

| Document ID | Version | Status | Author | Compliance Reviewer | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `HC-REQ-001` | 1.2 | Baselined | Preet Patel | HIPAA Privacy & Security Officer | 2026-02-26 |

---

## 1. Business Requirements (`HC-BR-01` – `HC-BR-10`)
| ID | Priority | Requirement Statement | Linked Obj | Owner |
| :---: | :---: | :--- | :---: | :--- |
| `HC-BR-01` | Must | Verify patient insurance eligibility & benefits automatically at booking **and** within **48 hours** prior to telemedicine/clinic visits via **UHC API** and **Availity**. | `HC-OBJ-01`, `HC-OBJ-02` | VP RevCycle |
| `HC-BR-02` | Must | Normalize payer responses (X12 271 & REST JSON) into a single canonical coverage view showing active status, copay, deductible remaining, coinsurance, out-of-pocket max, and telehealth benefit indicator. | `HC-OBJ-03` | Billing Lead |
| `HC-BR-03` | Must | Allow insurance card OCR upload on mobile web to pre-fill Member ID, Group #, and Payer Name, requiring patient confirmation before verification call. | `HC-OBJ-01` | Product |
| `HC-BR-04` | Must | Route unverifiable, inactive, timeout, or behavioral-health carve-out responses to a **Front-Desk / Billing Exception Queue** with SLA timers and structured call-outcome codes. | `HC-OBJ-02` | Ops Manager |
| `HC-BR-05` | Must | Enforce **provider-to-patient state-licensure matching** before a telemedicine room opens (prevent unlicensed interstate encounters). | `HC-OBJ-04` | Clinical Ops |
| `HC-BR-06` | Must | Digitize **broker & clinic organization onboarding** with NPI (10-digit Luhn), Tax ID/TIN, clearinghouse enrollment tracking, and signed **BAA** gate before activating live PHI access. | `HC-OBJ-05`, `HC-OBJ-04` | Onboarding Lead |
| `HC-BR-07` | Must | Support **Secondary Insurance / Coordination of Benefits (COB)** sequencing (`HC-CR-002`) so primary payer determination completes cleanly before secondary lookup. | `HC-OBJ-02` | Billing Lead |
| `HC-BR-08` | Must | Enforce **Minimum Necessary RBAC** and **multi-tenant isolation** across Broker, Front Desk, Clinician, Billing, and Auditor roles; zero clinical/report visibility for Brokers. | `HC-OBJ-04` | Privacy Officer |
| `HC-BR-09` | Must | Record immutable **PHI Access & Modification Audit Logs** (including Medical Report downloads and Break-the-Glass emergency overrides) retained ≥ **6 years**. | `HC-OBJ-04` | Security Officer |
| `HC-BR-10` | Should | Track real-time KPIs: auto-verification %, p95 latency, eligibility denial rate by payer, and onboarding cycle time (zero PHI in analytics warehouse). | `HC-OBJ-01`–`05` | Analytics |

---

## 2. Functional Requirements (`HC-FR-01` – `HC-FR-10`) & Critical Edge Cases
| ID | Module | Functional Behavior | Critical Edge Case / Failure Mode |
| :---: | :--- | :--- | :--- |
| `HC-FR-01` | Router | For UHC member plans, call **Direct UHC API** first; on HTTP `5xx` or timeout > **6s**, transparently fail over to **Availity X12 270/271**. All other payers go directly to Availity. | Circuit breaker opens after 5 consecutive UHC errors in 60s → route 100% UHC to Availity for 5 min (`HC-DEC-002`). |
| `HC-FR-02` | Freshness | Cache verified eligibility per `{patient_id, payer_id, service_type}` for **48 hours**; auto-re-verify if appointment is >48h away or if coverage dates change. | Appointment occurs on **Jan 1–2** (annual deductible reset!) → force bypass cache even if verified Dec 31 (`HC-DEC-003`). |
| `HC-FR-03` | Parser | Parse X12 `271` `EB` loops for `service_type_code` (`30` Health Benefit Plan, `98` Professional Visit, `MH` Mental Health, `POS 02/10` Telehealth). | Behavioral-health / vision carve-out returns *generic medical active* with separate vendor phone → flag `CARVE_OUT_VERIFY` (do **not** mark copay \$0!). |
| `HC-FR-04` | Error Map | Map X12 `AAA` reject codes (`72` Invalid Member ID, `73` Name/DOB mismatch, `79` Provider ineligible, `42` Unable to respond) to plain-language front-desk prompts. | Never show raw EDI segments (`NM1*IL`) or payer stack errors to patients — display *"Please double-check your Member ID or upload a clear card photo."* |
| `HC-FR-05` | Card OCR | Extract Member ID, Group #, RxBIN, Payer Name from front/back photo (`JPG/PNG/PDF`, ≤10 MB); highlight confidence < 0.85 for manual edit. | Low-light blurry photo → immediate re-shoot prompt; **delete temp OCR image** from non-WORM buffer immediately after extraction. |
| `HC-FR-06` | COB (`CR-002`) | Allow Primary + Secondary insurance cards on patient profile; run checks sequentially, flagging `COB_CONFLICT` if payer responses disagree on primacy. | Duplicate primary entry with same payer + member ID → block client & server-side. |
| `HC-FR-07` | Telemed Gate | Before generating video link, verify: (a) patient location state == active provider license state, (b) HIPAA telehealth consent signed, (c) eligibility checked or self-pay acknowledged. | Emergency/urgent visit exception → allow **Clinician Override** with documented reason + flag billing queue (never block emergency patient care!). |
| `HC-FR-08` | Onboarding | Validate org NPI (10-digit Luhn check), TIN, taxonomy code, and require uploaded signed **BAA PDF** before flipping tenant status `SANDBOX → LIVE`. | Attempt to call live eligibility API before `baa_signed = TRUE` → reject `403 BAA_REQUIRED`. |
| `HC-FR-09` | Break-Glass | Allow authorized Clinician to access restricted patient medical report during emergency by entering reason code (`EMERGENCY_CARE`) + re-authenticating. | Immediately triggers email/alert to Privacy Officer within **5 min** for mandatory post-hoc audit review (`HC-DEC-004`). |
| `HC-FR-10` | Audit Log | Capture `{actor_id, role, tenant_id, patient_token, action, resource_type, ip_hash, correlation_id, timestamp_utc}` for every **read**, **export**, and **write** on PHI/reports. | Logging sink offline → **fail closed** on bulk report exports (`503 AUDIT_UNAVAILABLE`). |

---

## 3. HIPAA Technical Safeguards & NFRs (`HC-NFR-01` – `HC-NFR-08`)
| ID | HIPAA Citation / Category | Measurable Requirement |
| :---: | :--- | :--- |
| `HC-NFR-01` | `§ 164.312(a)(1)` Access Control | Unique user IDs (zero shared logins), SSO + MFA for staff, automatic **15-min idle session lock** on PHI screens. |
| `HC-NFR-02` | `§ 164.312(b)` Audit Controls | Append-only WORM audit log covering every PHI read/write/print/export; **≥ 6-year retention**. |
| `HC-NFR-03` | `§ 164.312(e)(1)` Transmission Security | **TLS 1.3** for all portal, API, and clearinghouse links; mTLS/IP allowlist for payer callbacks. |
| `HC-NFR-04` | `§ 164.312(a)(2)(iv)` Encryption at Rest | **AES-256** (KMS CMK per environment); zero PHI in app logs, Sentry breadcrumbs, or analytics exports (`NFR-PHI-SCRUB`). |
| `HC-NFR-05` | Performance | Normalized eligibility response p90 ≤ **4.5 s** (cache hit ≤ **200 ms**); UHC→Availity failover ≤ **8 s**. |
| `HC-NFR-06` | Availability / DR | **99.95%** uptime for telemedicine check-in; RPO ≤ **5 min**, RTO ≤ **60 min**. |
| `HC-NFR-07` | Tenant Isolation | Row-level security (`tenant_id`) enforced at DB layer — zero cross-clinic/cross-broker PHI leakage verified by pen-test. |
| `HC-NFR-08` | Accessibility | **WCAG 2.1 Level AA** on patient portal (large text, screen-reader friendly copay summary). |
