# Business & Architecture Decision Log

| Document ID | Version | Maintained By | Retention |
| :--- | :--- | :--- | :--- |
| `GOV-DEC-001` | 1.4 | Preet Patel, Senior BA | Permanent Program Record |

> **Purpose:** Captures *why* pivotal trade-offs were chosen—including **rejected alternatives**—so teams don't re-litigate settled debates six months later and auditors can verify informed governance.

---

| ID | Date | Decision Summary | Context / Trigger | Alternatives Rejected | Decision Makers | Status / Impact |
| :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| `DEC-001` | 2026-01-14 | **Select Option C (Hybrid Build + SaaS KYB/Rules)** instead of Core Rip-and-Replace | 2 open MRAs needed closure before Q4 exam; \$6.9M core overhaul takes 20+ months. | Option A (Do Nothing), Option B (Hire 16 Ops FTEs), Option D (Full Vendor Core Suite) | Investment Committee, Sponsor | **Locked** — \$4.06M Base NPV; meets Q4 deadline |
| `DEC-002` | 2026-02-04 | **Externalize Credit & KYB Policies into Versioned Rules Engine** | Legacy Excel/hardcoded changes took 6–8 weeks IT cycle; `RSK-02` regulatory drift. | Hardcode inside Java/Node microservice (rejected: slow & weak audit trail) | Arch Lead, Credit, CCO | **Locked** — Policy deploy ≤3 days |
| `DEC-003` | 2026-02-19 | **Cap Release 1.0 MVP Pilot at ≤\$250K & 10% Invited SMEs** | Reduce blast radius before national rollout & instant rails. | Big-bang GA at \$500K (rejected by Chief Credit Officer & Audit) | Sponsor, Credit, Audit | **Locked** — Controlled Stage-Gate 2 |
| `DEC-004` | 2026-02-26 | **Truncate DSCR Down to 2 Decimals** (`FLOOR`, e.g., `1.349 → 1.34`) | Ambiguity raised in Three Amigos: could borderline borrowers round up into `AUTO_APPROVED`? | Standard `HALF_UP` rounding (rejected: silently loosens credit risk policy) | Chief Credit Officer, BA | **Locked** — Reflected in `DT-02` & `STM-08` |
| `DEC-005` | 2026-07-26 | **Block Blind ACH Fallback on Ambiguous FedNow `504` Timeouts** | `ISS-02` QA test exposed duplicate-payout exposure during network timeouts. | Auto-retry immediately via Same-Day ACH (rejected: catastrophic double-funding risk) | Head of Treasury, Arch Lead | **Locked** — Added `DISBURSEMENT_RECONCILING` + `API-05` |
| `DEC-006` | 2026-03-10 | **Preserve RM Referral Commission Attribution on STP Self-Service Loans** | RMs threatened to route SMEs back to offline PDFs if digital bypassed commissions (`RSK-05`). | Zero commission on digital self-service (rejected: sabotages adoption) | VP Lending, Finance | **Locked** — Added `BR-14` / `US-103` |
| `DEC-007` | 2026-04-09 | **Approve `CR-004` Option B (Parameterized BOI Flag)** | Pending regulatory guidance; \$42K inside contingency vs. \$185K future rewrite. | Option A (Defer), Option C (Enforce 10% for everyone immediately) | Sponsor, CCO, Arch | **Locked** — 0-day GA slip |
| `DEC-008` | 2026-08-14 | **Fail-Closed When WORM Audit Store Is Unavailable** (`503 AUDIT_UNAVAILABLE`) | Should approvals continue in degraded mode if audit logging glitches? | Best-effort async retry queue (rejected: allows un-audited fund release) | CCO, Internal Audit, CISO | **Locked** — Enforced in `FR-17` & `API-03`/`API-04` |
