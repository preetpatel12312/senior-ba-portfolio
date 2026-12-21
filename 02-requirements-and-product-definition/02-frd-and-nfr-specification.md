# Functional & Non-Functional Requirements Specification (FRD / NFR)

| Document ID | Version | Status | Author | Technical Reviewer | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `REQ-FRD-001` | 1.2 | Baselined | Preet Patel, Senior BA | Principal Solution Architect | 2026-03-02 |

---

## 1. Functional Requirements (`FR-01` – `FR-18`)
Each requirement specifies **core behavior**, **linked BR/rule**, and **critical edge cases / failure modes** (where production defects usually hide).

| ID | Module | Functional Specification | Linked BR / Rule | Key Edge Case / Failure Mode |
| :--- | :--- | :--- | :--- | :--- |
| `FR-01` | Portal Intake | Multi-step responsive wizard (Business Info → Owners → Loan Terms → Bank Link/Docs → Review & Sign) with auto-save every 30 s and magic-link resume valid for 14 days. | `BR-01` | Session expires mid-edit → persist draft server-side; warn 2 min prior; resume without losing typed inputs. |
| `FR-02` | Portal Intake | Validate EIN format (`XX-XXXXXXX`), US physical address (no PO Box for HQ), requested amount (`$50,000`–`$500,000`), and duplicate active applications for same EIN within 30 days. | `BR-01`, `BRL-01` | Applicant enters DBA instead of legal name → show fuzzy match suggestion, do not block until SoS lookup returns. |
| `FR-03` | Portal Intake | Capture structured UBO records for **every** natural person holding ≥25% equity plus exactly 1 designated Control Person. Dynamic UI forces sum-of-ownership validation (≤100%). | `BR-03`, `BRL-02`, `CR-004` | Layered/nested holding company owns >25% → flag `COMPLEX_STRUCTURE` and force manual Compliance review (`DT-01`). |
| `FR-04` | Bank Link & Docs | Integrate OAuth read-only bank aggregator to pull 12-month transaction history & verify account ownership name match against legal entity. | `BR-02`, `BR-13` | Applicant’s bank unsupported or OAuth revoked mid-check → seamlessly offer PDF upload fallback without resetting application. |
| `FR-05` | Bank Link & Docs | Accept PDF/PNG/JPEG uploads (max 15 MB/file, virus-scanned), run OCR readability & page-count checks (must detect ≥12 statement periods). | `BR-02` | Password-protected or blurry scan → reject synchronously with plain-language remediation hint; never fail silently. |
| `FR-06` | KYB Orchestration | Call KYB vendor (`API-02`) asynchronously with exponential backoff (3 retries: 2s, 8s, 30s) to verify entity active status, formation date, and EIN match. | `BR-03`, `BRL-03` | Vendor timeout after 3 retries → transition app to `PENDING_VENDOR_RETRY` (not `DECLINED`), raise Ops alert if >15 min. |
| `FR-07` | AML / OFAC | Screen legal entity + all UBOs + control person against OFAC/SDN, PEP, and adverse media lists at submission **and** again inside disbursement pre-flight check (max cache TTL 24 h). | `BR-04`, `DT-01` | Exact SDN match → immediate hard stop (`COMPLIANCE_HOLD`); **never** reveal "OFAC match" wording to applicant on portal. |
| `FR-08` | Compliance Queue | Route potential AML/PEP fuzzy matches (score ≥ 0.80) and `COMPLEX_STRUCTURE` cases to Compliance Analyst queue with SLA countdown (4 business hrs). Require structured disposition (`FALSE_POSITIVE`, `CONFIRMED_HIT`, `ESCALATE_SAR`). | `BR-04`, `BR-06` | Analyst attempts to close hit without attaching rationale note or supporting evidence ID → block save. |
| `FR-09` | Decision Engine | Invoke versioned Rules Engine (`DT-02`) once KYB + cash-flow + credit bureau inputs complete. Persist exact `rule_set_version` and input snapshot with decision output. | `BR-05`, `BR-10` | Mid-flight rule version update → in-progress applications lock to the version active at submission unless re-run explicitly. |
| `FR-10` | Adverse Action | When outcome = `DECLINED`, generate Reg B PDF listing up to 4 principal reason codes mapped from rules engine (no prohibited-basis attributes), dispatch via email + portal within 24 h (well under 30-day statutory cap). | `BR-07` | Applicant email bounces → trigger retry + postal mail fallback queue for Ops so 30-day statutory SLA is never breached. |
| `FR-11` | UW Workbench | Unified worklist filterable by status, loan amount, SLA risk, state, and assigned queue. Display side-by-side cash-flow ratios, KYB evidence, bureau summary, and decision trace. | `BR-06` | Concurrent claim by two underwriters → optimistic locking (`ETag` / `version`) prevents overwrite and alerts second user. |
| `FR-12` | Dual Control | Enforce four-eyes approval (`Maker ≠ Checker`) for: (a) loans > \$250,000, (b) any `REFER → APPROVE` policy override, or (c) payout bank-account change post-approval. | `BR-06`, `BR-13` | Same user holding both roles attempts self-approval → reject server-side with `403 DUAL_CONTROL_VIOLATION` + audit event. |
| `FR-13` | Offer & e-Sign | Present approved terms (amount, APR, term, fee schedule, payment estimate), allow borrower to accept ≤ approved amount, launch embedded `DocuSign` promissory note & ACH authorization. | `BR-01`, `BR-08` | Borrower lowers requested amount from \$200K to \$120K → regenerate promissory note & re-check rail eligibility without re-pulling bureau. |
| `FR-14` | Disbursement | Run pre-flight check (OFAC freshness ≤24h, account ownership match, daily velocity cap, fraud score), route ≤\$100K eligible routing numbers to **FedNow/RTP**, else **Same-Day/Standard ACH**. Require `Idempotency-Key` (`API-04`). | `BR-08`, `BRL-11` | FedNow returns network timeout (unknown finality) → **do not auto-fallback to ACH** (double-pay risk); enter `DISBURSEMENT_RECONCILING` until status webhook confirms finality. |
| `FR-15` | Core Ledger Sync | Publish loan booking & disbursement events via transactional outbox to Legacy Core Banking adapter; execute daily 3-way reconciliation (Lending Hub vs. Core Ledger vs. Payment Rail). | `BR-09` | Core adapter returns `503` during nightly maintenance window → buffer in dead-letter/retry queue; mark `PENDING_LEDGER_POST`, alert Ops if unresolved > 4 h. |
| `FR-16` | Notifications | Dispatch templated email/SMS notifications on key state transitions with unsubscribe handling (SMS optional) and RM copy for assigned accounts. | `BR-11` | Never include SSN, full EIN, account number, or decline details inside email/SMS bodies; link to authenticated portal. |
| `FR-17` | Audit & Evidence | Write append-only audit events for every state change, field edit, API call hash, rule evaluation, and user view of PII. Provide one-click `Exam Evidence Pack` export (PDF + signed JSON manifest). | `BR-10` | Audit store unavailable → fail-closed for approval & disbursement actions (`503 AUDIT_UNAVAILABLE`); never bypass logging. |
| `FR-18` | RM Attribution | Capture optional `rm_referral_code` on portal URL or manual lookup; lock immutable attribution upon submission for commission reporting. | `BR-14` | Invalid referral code → log warning, allow applicant to proceed (never block borrower checkout). |

---

## 2. Non-Functional Requirements (`NFR-01` – `NFR-12`)

| ID | Category | Measurable Target / SLA | Verification Method |
| :--- | :--- | :--- | :--- |
| `NFR-01` | Performance | Portal API p95 response time ≤ **400 ms**, p99 ≤ **1,000 ms** at 250 concurrent users (excluding external vendor latency). | Load test (k6) in Staging |
| `NFR-02` | Decision Latency | End-to-end automated STP decision (submission → `Approve`/`Decline` offer ready) ≤ **120 seconds** at p90 when third-party APIs respond normally. | Synthetic monitoring |
| `NFR-03` | Availability | **99.9%** uptime monthly (≤ 43.8 min unplanned downtime) excluding scheduled Sunday 02:00–04:00 ET maintenance. | APM / SLA report |
| `NFR-04` | Resilience / DR | **RPO ≤ 5 minutes**, **RTO ≤ 2 hours** across `us-east-1` / `us-west-2` active-passive failover. | Annual DR game-day |
| `NFR-05` | Scalability | Support **3× peak Monday volume** (up to 1,500 applications/day) and 5-year active growth without schema refactoring. | Stress test (3× spike) |
| `NFR-06` | Security — Encryption | **TLS 1.3** in transit; **AES-256** (KMS-managed CMKs) at rest; SSN/EIN/bank account tokenized & masked (`***-**-1234`) in UI/logs. | InfoSec scan + Pen-test |
| `NFR-07` | Auditability & Retention | Append-only WORM storage (S3 Object Lock / immutable ledger) retained **7 years** post-loan payoff or decline (FinCEN/Reg B). | Audit test sample |
| `NFR-08` | Authentication / RBAC | External borrowers: email OTP + step-up MFA prior to e-Sign & payout; Internal staff: Enterprise SSO + MFA + least-privilege RBAC (5 roles). | IAM & pen-test audit |
| `NFR-09` | Accessibility | **WCAG 2.1 Level AA** compliance across all borrower-facing portal pages (keyboard nav, contrast ≥4.5:1, screen reader labels). | Axe scan + manual JAWS |
| `NFR-10` | Browser / Device | Latest 2 versions of Chrome, Edge, Safari, Firefox; responsive down to **360px** mobile viewport width. | Cross-browser QA matrix |
| `NFR-11` | Observability | Structured JSON logs with propagated `correlation_id` across portal → orchestrator → vendor → core; PagerDuty alerts for Sev-1 disbursement stalls > 5 min. | Chaos / alert drill |
| `NFR-12` | Privacy & Data Redaction | Zero raw SSN, TIN, account numbers, or OAuth tokens in application logs, Datadog traces, or analytics warehouse exports. | Automated CI log-scrubber test |

---

## 3. Out-of-Box Error Message Design Standards
* **No technical jargon** shown to applicants (never expose HTTP 500, stack traces, or vendor names).
* **Actionable guidance** (what happened + what to do next + support reference `APP-XXXX`).
* **Anti-tipping-off rule:** AML/OFAC/Fraud holds display a neutral *"Your application requires additional standard review (Ref: APP-XXXX). Expect an update within 1 business day."*
