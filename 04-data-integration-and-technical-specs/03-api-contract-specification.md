# API & Webhook Contract Specification

| Document ID | OpenAPI Target | Version | Author | Architect Reviewer | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `INT-API-001` | OpenAPI 3.1 | 1.2 | Preet Patel, Senior BA | API Platform Lead | 2026-03-13 |

---

## 1. Cross-Cutting Security & Integration Standards
* **Base URL (Prod):** `https://api.northstarbank.internal/ips/v1` (external portal calls via BFF gateway).
* **Authentication:** OAuth 2.0 Client Credentials + **mTLS** for server-to-server vendor/core calls; JWT (15-min expiry) for portal & workbench users.
* **Tracing:** Every request/response propagates `X-Correlation-Id` (UUIDv4) logged across all downstream calls (`NFR-11`).
* **Webhook Verification:** Incoming vendor webhooks must include `X-Signature-HMAC-SHA256` + `X-Webhook-Timestamp` (reject if skew > **5 minutes** to block replay attacks).
* **Rate Limiting:** Internal BFF 300 req/min/user; Core Adapter throttled via token bucket to **25 TPS** (`RSK-01`).

---

## 2. Endpoint Inventory
| API ID | Method & Path | Direction | Purpose | Linked FR / Rule |
| :---: | :--- | :--- | :--- | :--- |
| `API-01` | `POST /applications/{id}/submit` | Portal → Hub | Validate completeness, lock UBOs & RM attribution, initiate async KYB/AML | `FR-01`–`FR-03`, `FR-18` |
| `API-02` | `POST /webhooks/kyb-aml` | Vendor → Hub | Deliver async KYB/SoS, OFAC/SDN, PEP & adverse media screening results | `FR-06`, `FR-07`, `DT-01` |
| `API-03` | `POST /applications/{id}/decisions/approve` | Workbench → Hub | Record Maker or Checker underwriting approval (enforces dual control & optimistic lock) | `FR-11`, `FR-12` |
| `API-04` | `POST /disbursements` | Hub → Pay GW | Initiate FedNow/RTP or ACH payout (**requires `Idempotency-Key`**) | `FR-14`, `BRL-11`, `BRL-12` |
| `API-05` | `GET /disbursements/status?key={key}` | Hub → Pay GW | Reconcile ambiguous `504` timeouts before permitting any retry/fallback | `FR-14`, `US-402` |

---

## 3. Detailed Contract — `API-01`: Submit Application
* **Headers:** `Authorization: Bearer <jwt>`, `X-Correlation-Id: <uuid>`, `Idempotency-Key: sub-{app_id}`
* **Request (Sample):**
  ```json
  {
    "application_id": "8f2b1c40-5b11-4f9e-91c2-2d9f88e11021",
    "requested_amount_cents": 18000000,
    "term_months": 36,
    "rm_referral_code": "RM-4021",
    "esign_consent_accepted": true,
    "beneficial_owners": [
      {
        "owner_type": "NATURAL_PERSON",
        "full_name": "Elena Morales",
        "ownership_pct": 55.00,
        "is_control_person": true,
        "ssn_vault_token": "tok_ssn_99a8c1f2"
      },
      {
        "owner_type": "LEGAL_ENTITY",
        "full_name": "Morales Ventures LLC",
        "ownership_pct": 25.00,
        "is_control_person": false
      }
    ]
  }
  ```
* **Response `202 Accepted`:**
  ```json
  {
    "application_id": "8f2b1c40-5b11-4f9e-91c2-2d9f88e11021",
    "status": "SCREENING",
    "submitted_at": "2026-07-14T14:22:08Z",
    "estimated_decision_seconds": 120
  }
  ```

---

## 4. Detailed Contract — `API-04`: Initiate Disbursement (`Idempotent`)
* **Headers:** `X-Correlation-Id: <uuid>`, **`Idempotency-Key: disb-app9042-v1`** *(mandatory — reject `400` if omitted)*
* **Request:**
  ```json
  {
    "application_id": "8f2b1c40-5b11-4f9e-91c2-2d9f88e11021",
    "amount_cents": 9500000,
    "currency": "USD",
    "rail_preference": "FEDNOW_AUTO_FALLBACK",
    "destination_account_token": "tok_acct_6721a",
    "routing_number": "021000021",
    "ofac_check_id": "chk_00891a2",
    "ownership_match_score": 0.94,
    "fraud_risk_score": 0.11
  }
  ```
* **Response `200 OK` (Instant Settled):**
  ```json
  {
    "disbursement_id": "dsb_44901",
    "idempotency_key": "disb-app9042-v1",
    "rail_used": "FEDNOW",
    "status": "SETTLED",
    "rail_reference": "FN-20260714-883920",
    "settled_at": "2026-07-14T15:04:19Z"
  }
  ```
* **Critical Re-Play Behavior:** Sending the same `Idempotency-Key` within **72 hours** returns the original cached response with `X-Idempotent-Replay: true` — **never executes a second debit/credit**. Sending the same key with a *different* payload returns `409 IDEMPOTENCY_CONFLICT`.

---

## 5. Standardized Error Taxonomy
| HTTP Status | Error Code | Trigger | Caller / System Behavior |
| :---: | :--- | :--- | :--- |
| `400` | `VALIDATION_FAILED` | Bad EIN, ownership >100%, missing `Idempotency-Key` | Show inline field errors; do not retry blindly |
| `403` | `DUAL_CONTROL_VIOLATION` | Maker == Checker on >\$250K or policy override | Block & write security audit event (`FR-12`) |
| `409` | `OPTIMISTIC_LOCK_CONFLICT` | Stale `row_version` on concurrent UW edit | Refresh workbench record; prompt user |
| `409` | `DUPLICATE_ACTIVE_APP` | Same EIN submitted within 30 days | Show link to active application |
| `422` | `PREFLIGHT_OFAC_STALE` | OFAC check older than 24h at payout | Trigger fresh re-screen before retry |
| `429` | `RATE_LIMIT_EXCEEDED` | Traffic burst > allowed TPS | Backoff using `Retry-After` header |
| `503` | `AUDIT_UNAVAILABLE` | WORM audit write failed | **Fail closed** — block approval/payout (`FR-17`) |
| `504` | `GATEWAY_TIMEOUT_AMBIGUOUS` | Payment rail timeout — finality unknown | **Enter `DISBURSEMENT_RECONCILING`; call `API-05` first!** |
