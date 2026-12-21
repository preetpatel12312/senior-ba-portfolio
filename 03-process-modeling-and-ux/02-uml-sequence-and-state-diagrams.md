# UML Diagrams — Use Case, Sequence & State Machine

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-UML-001` | 1.1 | Approved | Preet Patel, Senior BA | 2026-03-08 |

---

## 1. System Use Case Summary (Actors & Boundaries)
| Primary Actor | Core Use Cases |
| :--- | :--- |
| **SME Borrower** | Apply for loan, resume draft, link bank account / upload PDF, track status, adjust approved draw, e-sign promissory note |
| **Relationship Manager (RM)** | Share referral link, monitor assigned applicant progress *(read-only on compliance holds)* |
| **Compliance / AML Analyst** | Investigate fuzzy OFAC/PEP & nested UBO holds, record disposition with evidence, escalate SAR |
| **Underwriter / Senior UW** | Review `REFER` cases, record conditions, execute Maker/Checker dual-control approval (>$250K or override) |
| **Treasury Ops** | Monitor FedNow/RTP liquidity, resolve `DISBURSEMENT_RECONCILING` items, approve 3-way reconciliation variances |
| **Internal Auditor** | Read-only access to full immutable audit log, download one-click Exam Evidence Pack |

---

## 2. Sequence Diagram — End-to-End Submission, Screening & Safe Disbursement

```mermaid
sequenceDiagram
    autonumber
    actor SME as SME Borrower
    participant Portal as Web Portal
    participant Hub as Lending Hub API
    participant KYB as KYB / AML Vendor
    participant Rules as Rules Engine
    participant Sign as DocuSign
    participant Pay as Payment Gateway<br/>(FedNow / ACH)
    participant Core as Legacy Core Adapter

    SME->>Portal: Submit Application + UBOs + OAuth Token
    Portal->>Hub: POST /v1/applications/{id}/submit
    Hub->>Hub: Validate schema, dedup EIN, append WORM audit
    Hub-->>Portal: 202 Accepted (status: SCREENING)

    par Async Verification Orchestration
        Hub->>KYB: POST /kyb-aml/screen (correlation_id)
        KYB-->>Hub: Webhook HMAC: KYB_PASS, OFAC=0.12 (CLEAR)
    and Credit & Cash-Flow Pull
        Hub->>Rules: Fetch Bureau + 12-mo Cash Flow Metrics
    end

    Hub->>Rules: Evaluate DT-01 & DT-02 (ruleset v2026.03)
    Rules-->>Hub: AUTO_APPROVED (Tier B, max $180K)
    Hub->>Portal: Notify SME (Offer Ready)

    SME->>Portal: Accept $95K & Sign
    Portal->>Sign: Embedded Signing Session
    Sign-->>Hub: Webhook: ENVELOPE_COMPLETED
    Hub->>Hub: Pre-flight: OFAC ≤24h? Ownership ≥0.85? Velocity OK?

    Hub->>Pay: POST /v1/disbursements (Idempotency-Key: disb-9042-v1)
    alt Instant Rail Success (FedNow)
        Pay-->>Hub: 200 SETTLED (fednow_ref: FN-883920)
        Hub->>Core: Outbox Event: LOAN_BOOKED + FUNDED
        Core-->>Hub: 200 ACK (core_acct: LN-550192)
        Hub-->>SME: Confirmation Email / SMS (Funds Sent)
    else Ambiguous Timeout (504 Gateway Timeout)
        Pay--xHub: 504 Timeout (Finality Unknown)
        Hub->>Hub: State = DISBURSEMENT_RECONCILING (NO ACH FALLBACK!)
        Hub->>Pay: GET /v1/disbursements/status?key=disb-9042-v1
        Pay-->>Hub: 200 NOT_SETTLED (Safe to Retry/Fallback)
        Hub->>Pay: POST /v1/disbursements (ACH Fallback, key: disb-9042-v2-ach)
        Pay-->>Hub: 202 ACH_SUBMITTED
    end
```

---

## 3. Loan Application Lifecycle — State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT: Create App
    DRAFT --> DRAFT: Save / Resume (≤14d)
    DRAFT --> EXPIRED: Inactive > 14d
    DRAFT --> SUBMITTED: Submit + Consent

    SUBMITTED --> SCREENING: Run KYB / AML
    SCREENING --> PENDING_VENDOR_RETRY: Vendor Timeout (3x)
    PENDING_VENDOR_RETRY --> SCREENING: Retry OK
    PENDING_VENDOR_RETRY --> MANUAL_OPS_QUEUE: > 15 min Fail

    SCREENING --> COMPLIANCE_HOLD: Score 0.80–0.94 / PEP / Nested
    SCREENING --> COMPLIANCE_HARD_STOP: Score >= 0.95
    COMPLIANCE_HOLD --> DECISIONING: Cleared w/ Evidence
    COMPLIANCE_HOLD --> COMPLIANCE_HARD_STOP: Confirmed Hit
    COMPLIANCE_HARD_STOP --> [*]: Permanent Block (BSA)

    SCREENING --> DECISIONING: KYB_PASS
    DECISIONING --> DECLINED: Knockout Rule (Reg B <24h)
    DECISIONING --> REFER_REVIEW: Borderline / >$250K
    REFER_REVIEW --> DECLINED: UW Reject
    REFER_REVIEW --> APPROVED_PENDING_SIGN: Approved (Maker≠Checker)
    DECISIONING --> APPROVED_PENDING_SIGN: AUTO_APPROVED (≤$250K)

    APPROVED_PENDING_SIGN --> OFFER_EXPIRED: Unsigned > 30d
    APPROVED_PENDING_SIGN --> READY_TO_DISBURSE: e-Sign Complete

    READY_TO_DISBURSE --> COMPLIANCE_HOLD: Stale OFAC Re-Screen Hit
    READY_TO_DISBURSE --> DISBURSEMENT_IN_FLIGHT: Pre-Flight Pass
    DISBURSEMENT_IN_FLIGHT --> DISBURSEMENT_RECONCILING: 504 Timeout
    DISBURSEMENT_RECONCILING --> FUNDED: Confirmed Settled
    DISBURSEMENT_RECONCILING --> DISBURSEMENT_IN_FLIGHT: Confirmed Not Settled
    DISBURSEMENT_IN_FLIGHT --> FUNDED: FedNow/ACH Settled

    FUNDED --> PENDING_LEDGER_POST: Core 503 Maintenance
    PENDING_LEDGER_POST --> BOOKED_ACTIVE: Core ACK
    FUNDED --> BOOKED_ACTIVE: Core ACK

    BOOKED_ACTIVE --> [*]
    DECLINED --> [*]
    EXPIRED --> [*]
    OFFER_EXPIRED --> [*]
```

### Critical State Invariants (Enforced at Database/API Layer)
1. **`COMPLIANCE_HARD_STOP` is terminal** for disbursement — no role, not even Admin, may transition it to `APPROVED` or `READY_TO_DISBURSE`.
2. **`DISBURSEMENT_RECONCILING` blocks automatic fallback** until a definitive rail inquiry returns `NOT_SETTLED`.
3. **`DECLINED` always fires an async Reg B Notice job** tracked separately until `DELIVERED` or `POSTAL_FALLBACK_SENT`.
4. **Every transition writes `{from_state, to_state, actor_id, reason_code, correlation_id, timestamp_utc}`** to the immutable WORM audit table.
