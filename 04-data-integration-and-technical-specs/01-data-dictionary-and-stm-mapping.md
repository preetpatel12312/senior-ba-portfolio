# Data Dictionary & Source-to-Target Mapping (STM)

| Document ID | Version | Status | Author | Data Steward / Arch | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DAT-STM-001` | 1.1 | Baselined | Preet Patel, Senior BA | Enterprise Data Architect | 2026-03-11 |

---

## 1. Migration & Lineage Scope (`STM-01`)
Supports:
1. **One-time migration** of in-flight legacy SME applications (`< 90 days` old) from **Legacy CRM (`crm_prod`)** and **Excel/SharePoint trackers** into the canonical **Lending Hub (`ips_hub`)**.
2. **Ongoing transactional sync** between `ips_hub`, **Legacy Core Banking (`core_ledger`)**, and **Snowflake Analytics (`edw_sme`)**.

---

## 2. Source-to-Target Mapping (STM) — Canonical Tables

| Map ID | Source System | Source Table.Column | Source Type | Target Table.Column (`ips_hub`) | Target Type | Transformation / Business Rule | Nullable? | PII Class |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| `STM-01` | Legacy CRM | `opp_header.opp_id` | `VARCHAR(20)` | `loan_application.legacy_ref_id` | `VARCHAR(36)` | Trim; preserve for crosswalk. Generate new UUIDv4 as PK `application_id`. | No | Internal |
| `STM-02` | Legacy CRM | `acct_org.legal_nm` | `VARCHAR(150)` | `business_entity.legal_name` | `VARCHAR(200)` | Trim, collapse double spaces, preserve punctuation for SoS match. | No | Internal |
| `STM-03` | Legacy CRM | `acct_org.tax_id_raw` | `VARCHAR(12)` | `business_entity.ein_token` | `VARCHAR(64)` | Strip hyphens; validate 9 digits (`^[0-9]{9}$`); **tokenize via Vault KMS**; store last 4 in `ein_last4`. | No | **Restricted** |
| `STM-04` | Legacy CRM | `acct_org.naics_cd` | `VARCHAR(10)` | `business_entity.naics_code` | `CHAR(6)` | Right-pad/map legacy 4-digit codes to 6-digit 2022 NAICS via `naics_crosswalk_lkp`; unmatched → Ops queue. | No | Internal |
| `STM-05` | Legacy CRM | `acct_org.incorp_dt` | `VARCHAR(20)` | `business_entity.formation_date` | `DATE` | Parse `MM/DD/YYYY` or `YYYY-MM-DD` to ISO `DATE`. Invalid/future → migration exception report. | No | Internal |
| `STM-06` | SharePoint UBO | `ubo_notes_freetext` | `TEXT` | `beneficial_owner.*` | Structured rows | **Cannot auto-trust free text (`GAP-03`).** Regex pre-parse to staging; **mandatory human Compliance verification** before active status. | Yes (stage) | **Restricted** |
| `STM-07` | Legacy CRM | `opp_fin.req_amt` | `FLOAT` | `loan_application.requested_amount_cents` | `BIGINT` | Convert dollars to **exact integer cents** (`ROUND(val*100)`) — eliminates floating-point rounding bugs. | No | Confidential |
| `STM-08` | Bank Aggregator | `metrics.dscr_12m` | `DECIMAL(9,4)` | `credit_assessment.dscr_value` | `DECIMAL(5,2)` | **Truncate down** to 2 decimals (`FLOOR(x*100)/100`) per Credit Policy (`DEC-004`). | Yes | Confidential |
| `STM-09` | Legacy CRM | `opp_header.stage_cd` | `VARCHAR(30)` | `loan_application.status` | `ENUM` | Lookup: `NEW`→`DRAFT`, `DOC_WAIT`→`SCREENING`, `UW_REV`→`REFER_REVIEW`, `APPR`→`APPROVED_PENDING_SIGN`. | No | Internal |
| `STM-10` | Portal / Auth | `referral.rm_code` | `VARCHAR(16)` | `loan_application.rm_referral_code` | `VARCHAR(16)` | Uppercase; FK soft-check against `rm_directory`; unmatched logged, not blocked (`FR-18`). | Yes | Internal |
| `STM-11` | Payment Gateway | `payout.settlement_ref` | `VARCHAR(64)` | `disbursement.rail_ref_id` | `VARCHAR(64)` | Exact pass-through; unique constraint per `disbursement_rail`. | Yes | Confidential |
| `STM-12` | Core Banking | `ln_master.acct_num` | `VARCHAR(24)` | `loan_application.core_loan_number` | `VARCHAR(24)` | Populated async via Core `LOAN_BOOKED` ACK event (`FR-15`). | Yes | Confidential |

---

## 3. Core Data Dictionary (Key Derived & Enum Fields)
| Field | Entity | Allowed Values / Formula | Validation / Retention |
| :--- | :--- | :--- | :--- |
| `ownership_pct` | `beneficial_owner` | `DECIMAL(5,2)` (`1.00`–`100.00`) | Sum of active natural/entity owners per `entity_id` ≤ `100.00` |
| `is_control_person` | `beneficial_owner` | `BOOLEAN` | Exactly **1** row per application must be `TRUE` at `SUBMITTED` |
| `rule_set_version` | `credit_assessment` | e.g., `RULESET-2026.03.1` | Immutable once written; links to exact JSON rules artifact |
| `idempotency_key` | `disbursement` | `disb-{app_short_id}-v{n}` | `UNIQUE NOT NULL` index prevents duplicate payouts |
| `pii_retention_until` | `loan_application` | `terminal_date + 7 YEARS` | Automated legal-hold flag overrides purge job (`NFR-07`) |

---

## 4. Migration Reconciliation & Quality Controls
Before marking Transition State 2 cutover complete, ETL runs **4 mandatory automated checks**:
1. **Row-Count Parity:** `SRC in-flight count (<90d) == TGT migrated + TGT rejected_to_ops_queue` (variance **= 0**).
2. **Dollar-Total Hash:** `SUM(requested_amount_cents) / 100` matches Legacy CRM report to **\$0.00 variance**.
3. **PII Zero-Leak Scan:** Automated CI query asserts `ein_token` and `ssn_token` contain **zero raw 9-digit patterns**.
4. **Daily 3-Way Post-Go-Live Recon (`FR-15`):** Compare `ips_hub.disbursement` (`FUNDED`) ↔ `Payment Gateway Settlement File` ↔ `Core Ledger GL 14020`. Any mismatch > **\$0.00** triggers Sev-2 Treasury ticket by **07:30 ET**.
