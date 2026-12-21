# Conceptual & Logical Data Model (ERD)

| Document ID | Version | Status | Author | Data Architect | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DAT-ERD-001` | 1.1 | Approved | Preet Patel, Senior BA | Enterprise Data Architect | 2026-03-11 |

---

## 1. Logical Entity-Relationship Diagram (`ips_hub`)

```mermaid
erDiagram
    BUSINESS_ENTITY ||--o{ BENEFICIAL_OWNER : "has (1..N)"
    BUSINESS_ENTITY ||--o{ LOAN_APPLICATION : "submits (1..N)"
    BUSINESS_ENTITY ||--o{ BANK_ACCOUNT : "links (1..N)"
    LOAN_APPLICATION ||--o{ DOCUMENT : "attaches (0..N)"
    LOAN_APPLICATION ||--o{ KYB_AML_CHECK : "undergoes (1..N)"
    KYB_AML_CHECK ||--o{ COMPLIANCE_HIT : "raises (0..N)"
    LOAN_APPLICATION ||--o{ CREDIT_ASSESSMENT : "evaluated by (1..N)"
    CREDIT_ASSESSMENT ||--o{ ADVERSE_ACTION_NOTICE : "triggers (0..1)"
    LOAN_APPLICATION ||--o{ UNDERWRITING_DECISION : "reviewed by (0..N)"
    LOAN_APPLICATION ||--o{ DISBURSEMENT : "funds via (0..N)"
    BANK_ACCOUNT ||--o{ DISBURSEMENT : "receives (0..N)"
    LOAN_APPLICATION ||--o{ AUDIT_EVENT : "logs (1..N)"

    BUSINESS_ENTITY {
        uuid entity_id PK
        varchar legal_name
        varchar ein_token "Encrypted / Vault ref"
        char ein_last4
        char naics_code
        date formation_date
        varchar sos_state
        varchar structure_type "SIMPLE | COMPLEX_NESTED"
    }

    BENEFICIAL_OWNER {
        uuid owner_id PK
        uuid entity_id FK
        varchar owner_type "NATURAL_PERSON | LEGAL_ENTITY"
        varchar full_name
        varchar ssn_token "Restricted PII"
        date dob
        decimal ownership_pct "0.00 - 100.00"
        boolean is_control_person
        varchar verification_status
    }

    LOAN_APPLICATION {
        uuid application_id PK
        uuid entity_id FK
        varchar legacy_ref_id "Migration crosswalk"
        varchar core_loan_number "Async Core ACK"
        bigint requested_amount_cents
        bigint approved_amount_cents
        varchar status "State Machine Enum"
        varchar rm_referral_code
        date pii_retention_until "7 yrs post terminal"
        int row_version "Optimistic lock"
        timestamp submitted_at
    }

    BANK_ACCOUNT {
        uuid bank_account_id PK
        uuid entity_id FK
        varchar routing_number
        varchar account_token
        char acct_last4
        decimal ownership_match_score
        boolean rtp_fednow_eligible
        timestamp verified_at
    }

    KYB_AML_CHECK {
        uuid check_id PK
        uuid application_id FK
        varchar trigger_stage "SUBMISSION | PRE_DISBURSE"
        varchar vendor_ref_id
        varchar result_status "PASS | HOLD | HARD_STOP"
        decimal max_ofac_score
        boolean pep_flag
        timestamp screened_at
        timestamp expires_at "24h TTL"
    }

    COMPLIANCE_HIT {
        uuid hit_id PK
        uuid check_id FK
        varchar hit_type "OFAC | PEP | ADVERSE_MEDIA | NESTED"
        decimal similarity_score
        varchar disposition "OPEN | FALSE_POS | CONFIRMED | SAR"
        uuid analyst_id
        text rationale
        varchar evidence_doc_id
        timestamp resolved_at
    }

    CREDIT_ASSESSMENT {
        uuid assessment_id PK
        uuid application_id FK
        varchar rule_set_version "Immutable ref"
        int bureau_score
        decimal dscr_value "Truncated 2 dec"
        int nsf_count_90d
        varchar outcome "AUTO_APPROVED | REFER | DECLINED"
        varchar pricing_tier
        jsonb reason_codes
        timestamp evaluated_at
    }

    ADVERSE_ACTION_NOTICE {
        uuid notice_id PK
        uuid assessment_id FK
        varchar delivery_channel "EMAIL | POSTAL_FALLBACK"
        varchar delivery_status "QUEUED | DELIVERED | BOUNCED"
        date statutory_due_date "+30 days"
        timestamp delivered_at
    }

    UNDERWRITING_DECISION {
        uuid uw_decision_id PK
        uuid application_id FK
        uuid maker_user_id "Cannot equal checker"
        uuid checker_user_id "Required >$250K / override"
        varchar action "APPROVE | DECLINE | OVERRIDE"
        varchar reason_code
        timestamp decided_at
    }

    DISBURSEMENT {
        uuid disbursement_id PK
        uuid application_id FK
        uuid bank_account_id FK
        varchar idempotency_key UK
        bigint amount_cents
        varchar rail "FEDNOW | RTP | ACH_SAME_DAY | ACH_STD"
        varchar status "IN_FLIGHT | RECONCILING | SETTLED | FAILED"
        varchar rail_ref_id
        timestamp initiated_at
        timestamp settled_at
    }

    DOCUMENT {
        uuid document_id PK
        uuid application_id FK
        varchar doc_type "BANK_PDF | PROM_NOTE | REG_B | EVIDENCE"
        varchar storage_uri "Encrypted S3 WORM"
        char sha256_hash
        timestamp uploaded_at
    }

    AUDIT_EVENT {
        uuid event_id PK
        uuid application_id FK
        varchar correlation_id
        varchar actor_id
        varchar actor_role
        varchar action_type
        jsonb diff_sanitized "No raw PII"
        timestamp created_at "Append-only"
    }
```

---

## 2. Key Architectural Design Rules
1. **Multi-Check History (Not Overwrite):** `KYB_AML_CHECK` and `CREDIT_ASSESSMENT` are **1-to-N** append tables so submission checks, pre-disbursement re-screens, and re-evaluations are all preserved for audit reconstruction.
2. **Database-Enforced Dual Control:** Check constraint `CHECK (checker_user_id IS NULL OR checker_user_id <> maker_user_id)` prevents self-approval even if an API bug ever slipped through (`FR-12`).
3. **Money in Integer Cents:** All monetary amounts use `BIGINT` cents to avoid IEEE floating-point errors.
4. **Data Classification & Retention:**
   * **Restricted PII** (`ein_token`, `ssn_token`, `account_token`): Tokenized in external KMS vault; only masked last-4 stored operationally.
   * **WORM Retention:** `AUDIT_EVENT`, `DOCUMENT`, and `KYB_AML_CHECK` locked for **7 years** post-terminal state (`NFR-07`).
