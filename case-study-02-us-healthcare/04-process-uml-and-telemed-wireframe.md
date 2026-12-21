# Process Maps, UML Diagrams & Telemedicine Wireframe

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `HC-MOD-001` | 1.0 | Approved | Preet Patel | 2026-03-04 |

---

## 1. As-Is vs. To-Be Eligibility Verification Flow

```mermaid
flowchart TB
    subgraph ASIS["As-Is (Manual — 17.8 min/visit · 14.2% Denials)"]
        A1(["Patient Books Visit"]) --> A2["Shared Login Into<br/>Payer Portal / Phone IVR"]
        A2 --> A3["Copy/Paste Notes<br/>Into EHR Free Text"]
        A3 --> A4["⚠️ Missed Carve-Out /<br/>Expired Plan / Jan 1 Reset"]
        A4 --> A5["14.2% Claim Denials<br/>($610K/yr Rework)"]
    end

    subgraph TOBE["To-Be (CareBridge Verify — 14 sec · 3.1% Denials)"]
        B1(["Patient Books + Card OCR"]) --> B2{"48h Cache Valid?<br/>(Not Jan 1–2!)"}
        B2 -->|Yes| B5["Apply HC-DT-01<br/>+ State License Check"]
        B2 -->|No| B3{"Payer == UHC?"}
        B3 -->|Yes| B4["UHC Direct API<br/>(6s Timeout → Availity)"]
        B3 -->|No| B4A["Availity X12 270/271"]
        B4 --> B5
        B4A --> B5
        B5 -->|AUTO_CLEARED| B6(["Copay Shown +<br/>Telemed Room Unlocked"])
        B5 -->|CARVE_OUT / ERROR| B7["Exception Queue<br/>+ Immutable HIPAA Log"]
    end
```

---

## 2. Sequence Diagram — UHC Direct API with Availity Fallback & HIPAA Audit

```mermaid
sequenceDiagram
    autonumber
    actor Pt as Patient
    participant Portal as Telemed Portal
    participant Hub as CareBridge API
    participant UHC as UHC Direct API
    participant Avail as Availity (X12 270/271)
    participant Audit as HIPAA WORM Audit

    Pt->>Portal: Upload Card Photo / Confirm Check-In
    Portal->>Hub: POST /v1/eligibility/verify (X-Tenant-Id)
    Hub->>Hub: Verify BAA active, State License & Cache (bypass Jan 1–2)
    Hub->>Audit: Log PHI_READ_INIT (patient_token, actor_id)

    Hub->>UHC: GET /eligibility/v3 (6s timeout)
    alt UHC Healthy (200 OK)
        UHC-->>Hub: JSON Active, $30 copay, $450 ded remaining
        Hub->>Hub: Normalize → AUTO_CLEARED (source: UHC_DIRECT)
    else UHC Timeout / 5xx
        UHC--xHub: 504 Timeout (circuit breaker ticks)
        Hub->>Avail: POST X12 270 (270/271 EDI)
        Avail-->>Hub: X12 271 (EB*1, EB*B*$30, EB*C*$450)
        Hub->>Hub: Parse & Normalize → AUTO_CLEARED (source: AVAILITY_FALLBACK)
    end

    Hub->>Audit: Log PHI_READ_COMPLETE (zero raw PHI payload)
    Hub-->>Portal: 200 OK (Normalized Copay Summary)
```

---

## 3. Verification & Visit Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> CARD_PENDING
    CARD_PENDING --> VERIFYING: Confirm ID / DOB / Payer
    VERIFYING --> AUTO_CLEARED: EB01=1 + Telemed OK + License OK
    VERIFYING --> PATIENT_FIX_INPUT: AAA 72 / 73
    PATIENT_FIX_INPUT --> VERIFYING: Patient Updates Card
    VERIFYING --> CARVE_OUT_VERIFY: EB*MSG Separate Vendor
    VERIFYING --> MANUAL_PAYER_CALL: AAA 42 / Both APIs Fail
    VERIFYING --> INACTIVE_COVERAGE: EB01=6
    VERIFYING --> NON_COVERED_TELEMED: POS 02/10 Excluded
    VERIFYING --> HARD_STOP_LICENSE: State License Mismatch

    CARVE_OUT_VERIFY --> AUTO_CLEARED: Billing Cleared
    MANUAL_PAYER_CALL --> AUTO_CLEARED: Desk Confirmed Active
    INACTIVE_COVERAGE --> SELF_PAY_CONSENT: Patient Accepts Rate
    NON_COVERED_TELEMED --> SELF_PAY_CONSENT: Patient Signs ABN-Style

    AUTO_CLEARED --> ROOM_UNLOCKED: Telemed Check-In
    SELF_PAY_CONSENT --> ROOM_UNLOCKED: Payment Method Saved
    HARD_STOP_LICENSE --> TRANSFERRED: Re-Assigned Licensed MD
    ROOM_UNLOCKED --> [*]
    TRANSFERRED --> [*]
```

---

## 4. Wireframe — Patient Telemedicine Pre-Visit Check-In & Copay

```text
+------------------------------------------------------------------------------+
|  CareBridge Health   Virtual Visit Check-In                 🔒 HIPAA Secure  |
+------------------------------------------------------------------------------+
|  Appointment: Dr. A. Shah (Internal Medicine · Licensed in TX ✓)             |
|  Today, 3:30 PM CT · Video Visit (Telehealth POS 10)                         |
|                                                                              |
|  ✓ Insurance Verified (UnitedHealthcare · Member •••• 0044)                  |
|  +------------------------------------------------------------------------+  |
|  |  Estimated Cost Today:        $30.00 Copay                             |  |
|  |  Plan Deductible Remaining:   $450.00 of $1,500.00                     |  |
|  |  Telehealth Coverage:         Covered (In-Network)                     |  |
|  |  [i] Final amount may vary after payer processes your claim.           |  |
|  +------------------------------------------------------------------------+  |
|                                                                              |
|  Secondary Insurance (Optional): [+ Add Secondary Coverage (COB)]            |
|  [ ] I confirm I am physically located in Texas during this video visit.     |
|  [ ] I accept the HIPAA Telehealth Consent & Notice of Privacy Practices.    |
|                                                                              |
|  [Update Insurance Card]                       [Join Virtual Waiting Room →] |
+------------------------------------------------------------------------------+
```
* **Zero-Surprise Guardrail:** When `CARVE_OUT_VERIFY` fires, the copay card hides `$0.00` and displays `"Estimated cost pending final benefit verification"` with a callback ETA.
* **Patient Location Attestation:** Checkbox dynamically reflects the provider's licensed state(s); switching location to an unlicensed state triggers `HARD_STOP_LICENSE` transfer flow cleanly (`HC-DT-01 E1`).
