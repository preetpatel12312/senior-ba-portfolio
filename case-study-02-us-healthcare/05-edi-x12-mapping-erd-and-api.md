# X12 270/271 Mapping, Multi-Tenant ERD & REST API Contract

| Document ID | Standards | Version | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `HC-DAT-001` | X12 005010X279A1 · OpenAPI 3.1 | 1.1 | Preet Patel | 2026-03-07 |

---

## 1. X12 270 / 271 Eligibility & Benefit Segment Mapping

| Direction | Loop / Segment | Element | Example Value | Canonical Field (`cb_hub`) | Parsing / Edge-Case Rule |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **270 Out** | `2100A / NM1*PR` | `NM109` | `87726` (UHC) | `payer.payer_id` | Lookup clearinghouse ID; route UHC → Direct API first |
| **270 Out** | `2100B / NM1*1P` | `NM109` | `1234567893` | `provider.npi` | Validate 10-digit **Luhn check** before sending |
| **270 Out** | `2100C / NM1*IL` | `NM109` | `984210044` | `coverage.member_id_token` | Tokenize at rest; send raw over TLS 1.3 only |
| **270 Out** | `2110C / EQ` | `EQ01` | `30` / `98` / `MH` | `request.service_type_code` | Always request `30` + visit-specific code (`MH` for therapy) |
| **271 In** | `2110C / EB` | `EB01` | `1` (Active) / `6` (Inactive) | `eligibility.coverage_status` | Map `1→ACTIVE`, `6→INACTIVE`, `U→MANUAL_CALL` |
| **271 In** | `2110C / EB*B` | `EB07` | `30` | `eligibility.copay_cents` | Filter `EB04=PR` / `EB03=98`; store integer cents (`3000`) |
| **271 In** | `2110C / EB*C` | `EB07` (`EB06=29`) | `450.00` | `eligibility.deductible_rem_cents` | `EB06=29` = Remaining (vs. `23` = Calendar Year Total!) |
| **271 In** | `2110C / EB*A` | `EB08` | `.20` | `eligibility.coinsurance_pct` | Multiply by 100 → `20.00%` |
| **271 In** | `2110C / EB*MSG` | `MSG01` | `"MH CARVE OUT..."` | `eligibility.carve_out_flag` | Regex triggers `CARVE_OUT_VERIFY` (`HC-FR-03`) |
| **271 In** | `2100C / DTP*291` | `DTP03` | `20260101-20261231` | `eligibility.plan_start / end` | Validate visit date falls inside range! |
| **271 In** | `2100C / AAA` | `AAA03` | `72`, `73`, `79`, `42` | `eligibility.error_code` | `72/73 → PATIENT_FIX_INPUT`; `42 → MANUAL_PAYER_CALL` |

---

## 2. Multi-Tenant Logical ERD (PHI Isolation + BAA Gate)

```mermaid
erDiagram
    ORGANIZATION_TENANT ||--o{ PROVIDER : "employs (1..N)"
    ORGANIZATION_TENANT ||--o{ PATIENT_COVERAGE : "isolates (1..N)"
    ORGANIZATION_TENANT ||--o{ ELIGIBILITY_CHECK : "audits (1..N)"
    PATIENT_COVERAGE ||--o{ ELIGIBILITY_CHECK : "history (1..N)"
    ORGANIZATION_TENANT ||--o{ HIPAA_AUDIT_EVENT : "logs (1..N)"

    ORGANIZATION_TENANT {
        uuid tenant_id PK
        varchar org_type "CLINIC | BROKER"
        varchar npi_10 "Luhn validated"
        varchar tin_token
        boolean baa_signed "Gate: must be TRUE"
        varchar baa_doc_uri
        varchar status "SANDBOX | LIVE"
    }
    PROVIDER {
        uuid provider_id PK
        uuid tenant_id FK
        varchar npi_10
        jsonb licensed_states "e.g. ['TX','FL']"
    }
    PATIENT_COVERAGE {
        uuid coverage_id PK
        uuid tenant_id FK
        varchar patient_token "Zero raw SSN"
        int cob_rank "1=Primary, 2=Secondary"
        varchar payer_id
        varchar member_id_token
        char member_last4
        varchar group_number
    }
    ELIGIBILITY_CHECK {
        uuid check_id PK
        uuid tenant_id FK
        uuid coverage_id FK
        varchar source_rail "UHC_DIRECT | AVAILITY"
        varchar status "AUTO_CLEARED | CARVE_OUT | ..."
        bigint copay_cents
        bigint deductible_rem_cents
        date plan_end_date
        varchar aaa_error_code
        timestamp verified_at
        timestamp expires_at "48h / Dec 31 cap"
    }
    HIPAA_AUDIT_EVENT {
        uuid audit_id PK
        uuid tenant_id FK
        varchar actor_id
        varchar actor_role
        varchar action "PHI_READ | REPORT_EXPORT | BREAK_GLASS"
        varchar patient_token
        varchar reason_code
        timestamp created_at "WORM 6+ yrs"
    }
```

*PostgreSQL Row-Level Security (RLS) policy:* `USING (tenant_id = current_setting('app.tenant_id')::uuid)` guarantees cross-clinic/broker isolation even against SQL mistakes (`HC-NFR-07`).

---

## 3. Normalized REST API Contract (`HC-API-01`)
**`POST /v1/eligibility/verify`**
* **Headers:** `Authorization: Bearer <jwt>`, `X-Tenant-Id: <uuid>`, `X-Correlation-Id: <uuid>`
* **Response `200 OK` (Normalized across UHC Direct & Availity X12 271):**
  ```json
  {
    "check_id": "elg_88120a",
    "source_rail": "AVAILITY_FALLBACK",
    "coverage_status": "ACTIVE",
    "routing_outcome": "AUTO_CLEARED",
    "service_type": "TELEHEALTH_POS_10",
    "copay_cents": 3000,
    "deductible_remaining_cents": 45000,
    "coinsurance_pct": 20.0,
    "carve_out_detected": false,
    "cache_hit": false,
    "expires_at": "2026-12-31T23:59:59Z"
  }
  ```
* **Key Error Codes:** `403 BAA_REQUIRED` (`baa_signed=false`), `403 FORBIDDEN_MINIMUM_NECESSARY` (broker requesting medical report), `422 INVALID_NPI_LUHN`, `503 AUDIT_UNAVAILABLE` (fail-closed on bulk report export).
