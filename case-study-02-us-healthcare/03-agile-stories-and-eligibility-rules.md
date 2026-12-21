# Agile User Stories & Eligibility Decision Table (`HC-DT-01`)

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `HC-AGL-001` | 1.1 | Active | Preet Patel | 2026-03-01 |

---

## 1. Core INVEST User Stories (Gherkin Acceptance Criteria)

### `HC-US-101` — Real-Time UHC Eligibility Check with Availity Failover *(8 pts)*
* **As a** clinic front-desk coordinator, **I want** eligibility verified automatically via UHC API with seamless failover to Availity when UHC is slow or down, **so that** patients aren’t delayed in virtual waiting rooms.
* **Linked:** `HC-BR-01`, `HC-FR-01`, `HC-API-01`
  ```gherkin
  Scenario: Direct UHC API returns active coverage with copay
    Given a patient has UHC Member ID "984210044" and appointment in 24 hours
    When eligibility verification runs
    Then the system calls UHC Direct API first and stores source "UHC_DIRECT"
    And displays "ACTIVE", $30 specialist copay, and remaining deductible within 4.5 seconds

  Scenario: UHC timeout transparently fails over to Availity
    Given UHC Direct API times out after 6 seconds
    When the orchestrator handles the timeout
    Then it automatically retries once via Availity X12 270/271
    And records source "AVAILITY_FALLBACK" without showing an error to the patient
  ```

### `HC-US-102` — January 1st Deductible Reset Cache Bypass *(3 pts)*
* **As a** billing lead, **I want** eligibility re-checked automatically on/after January 1 even if verified within the last 48 hours, **so that** we never quote last year’s exhausted deductible.
* **Linked:** `HC-FR-02`, `HC-DEC-003`
  ```gherkin
  Scenario: Cached Dec 31 result bypassed for Jan 1 visit
    Given eligibility was cached "VERIFIED" on Dec 31 at 14:00 with $0 remaining deductible
    When the patient checks in for a visit dated Jan 1
    Then the 48-hour cache is bypassed and a live 270/271 inquiry executes
  ```

### `HC-US-103` — Behavioral-Health Carve-Out Detection *(5 pts)*
* **As a** billing specialist, **I want** mental-health carve-out plans flagged instead of auto-cleared under general medical benefits, **so that** telehealth therapy claims aren’t denied later.
* **Linked:** `HC-FR-03`, `HC-DT-01`
  ```gherkin
  Scenario: Carve-out flag routes to manual verification queue
    Given X12 271 returns active medical plan (EB03=30) but separate MH vendor note in EB*MSG
    When parsing completes
    Then status sets to "CARVE_OUT_VERIFY" with extracted payer contact info
    And the copay field displays "Pending confirmation" (never "$0.00")
  ```

### `HC-US-104` — Broker & Clinic Onboarding BAA Gate *(5 pts)*
* **As a** HIPAA Privacy Officer, **I want** live PHI access blocked until a clinic/broker completes NPI/TIN checks and uploads a signed BAA, **so that** no unauthorized organization can transmit patient data.
* **Linked:** `HC-BR-06`, `HC-FR-08`
  ```gherkin
  Scenario: Unexecuted BAA blocks production promotion
    Given clinic org "Oakwood Virtual Clinic" passes NPI Luhn check but "baa_signed" is false
    When an Onboarding Specialist clicks "Activate Live Tenant"
    Then activation is blocked with "Signed BAA PDF required before live PHI access"
  ```

### `HC-US-105` — Minimum-Necessary Broker Visibility *(3 pts)*
* **As a** Privacy Officer, **I want** brokers strictly restricted from viewing diagnoses, visit notes, or Medical Reports, **so that** we enforce HIPAA Minimum Necessary rules.
* **Linked:** `HC-BR-08`, `HC-NFR-07`
  ```gherkin
  Scenario: Broker attempts direct URL access to Medical Report
    Given user holds role "BROKER_USER"
    When user requests GET /v1/patients/{id}/medical-reports/{rep_id}
    Then API returns 403 "FORBIDDEN_MINIMUM_NECESSARY" and writes an audit alert
  ```

### `HC-US-106` — Break-the-Glass Emergency Override *(5 pts)*
* **As an** on-call clinician, **I want** an emergency override to view a restricted record with mandatory reason and re-auth, **so that** patient care is never delayed while maintaining full accountability.
* **Linked:** `HC-FR-09`, `HC-DEC-004`
  ```gherkin
  Scenario: Emergency access logs and alerts Privacy Officer
    Given a clinician lacks standard relationship access to Patient P-9921
    When they re-authenticate and submit Break-the-Glass with reason "EMERGENCY_CARE"
    Then access unlocks for 60 minutes, an immutable audit record is written, and the Privacy Officer receives an alert within 5 minutes
  ```

---

## 2. Decision Table `HC-DT-01` — Eligibility Routing & Telemed Readiness
*(Top-down precedence; **most restrictive / riskiest rule wins**.)*

| Rule | Coverage Status (`EB01`) | Telehealth / POS `02/10` | Carve-Out Detected? | Provider Licensed in Patient State? | Resulting Status | Queue / Next Action | Patient-Facing Message |
| :---: | :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| `E1` | Any | Any | Any | **No** | **`HARD_STOP_LICENSE`** | Block video link; offer licensed provider transfer | "We’re matching you with a provider licensed in your state." |
| `E2` | **`6` (Inactive)** | Any | Any | Yes | **`INACTIVE_COVERAGE`** | Prompt card re-entry OR offer transparent self-pay rate | "Your plan appears inactive — update card or view self-pay price." |
| `E3` | `AAA` Error `72/73` | Any | Any | Yes | **`PATIENT_FIX_INPUT`** | Re-open Member ID / DOB field; alert desk if < 2h to visit | "Please confirm your Member ID and date of birth." |
| `E4` | `AAA` Error `42` / Both Fail | Any | Any | Yes | **`MANUAL_PAYER_CALL`** | Billing Queue (SLA: **before visit** or 4h) | "We’re confirming your coverage — no action needed now." |
| `E5` | `1` (Active) | Any | **Yes** | Yes | **`CARVE_OUT_VERIFY`** | Specialist Queue; suppress \$0 copay display | "Estimated cost pending final benefit verification." |
| `E6` | `1` (Active) | **Explicitly Excluded** | No | Yes | **`NON_COVERED_TELEMED`** | Offer in-person visit or signed self-pay consent (ABN-style) | "Telehealth may not be covered — review options below." |
| `E7` | `1` (Active) | Covered / Allowed | No | Yes | **`AUTO_CLEARED`** | Show copay/deductible estimate; unlock check-in | "You’re all set! Est. copay today: \$XX." |
