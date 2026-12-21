# Agile Product Backlog, Story Map & User Stories

| Document ID | Version | Status | Author | Sprint Cadence | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `REQ-AGL-001` | 1.1 | Active Backlog | Preet Patel, Senior BA | 2-Week Scrum (Sprints 1–12) | 2026-03-04 |

---

## 1. User Story Map (Release Slicing)
```mermaid
flowchart TB
    subgraph E1["EP-01: Digital Intake & Cash Flow"]
        U1["US-101: Guided Wizard + Save/Resume (MVP)"]
        U2["US-102: OAuth Bank Link + PDF Fallback (MVP)"]
        U3["US-103: RM Referral Attribution (R1.1)"]
    end
    subgraph E2["EP-02: Automated KYB/AML & Audit"]
        U4["US-201: Structured UBO Capture (MVP)"]
        U5["US-202: Real-Time OFAC/PEP & Hold (MVP)"]
        U6["US-203: One-Click Exam Evidence Pack (MVP)"]
    end
    subgraph E3["EP-03: Credit Decisioning & Workbench"]
        U7["US-301: Rules-Based Decisioning + Reg B (MVP)"]
        U8["US-302: Dual-Control Exception Approval (MVP)"]
    end
    subgraph E4["EP-04: Signing & Instant Disbursement"]
        U9["US-401: Embedded e-Sign & Re-price (MVP)"]
        U10["US-402: FedNow/RTP + Idempotent Fallback (R1.1)"]
    end
```

---

## 2. Definition of Ready (DoR) & Definition of Done (DoD)
* **DoR (before Sprint Pull):** INVEST-compliant · Mapped to `BR-##` / `FR-##` · Acceptance criteria written in Gherkin (`Given/When/Then`) incl. ≥1 negative & edge case · UX wireframe or API contract linked · Dependencies flagged · Compliance/Legal input resolved.
* **DoD (before Sprint Done):** Unit & integration tests passing (≥80% coverage on business rules) · Zero raw PII in logs (`NFR-12`) · Audit event verified · API schema matches OpenAPI spec · Deployed to QA/Staging & demoed to PO · No open Sev-1/Sev-2 bugs.

---

## 3. Prioritized User Stories (Detailed Sample — 10 Core Stories)

### `US-101` — Guided SME Loan Application with Save-and-Resume *(EP-01 · 8 pts · MVP)*
* **As a** small business owner seeking working capital, **I want** to complete my loan application in guided steps with automatic saving and email resume links, **so that** I can finish on my own schedule without re-entering data.
* **Linked:** `BR-01`, `FR-01`, `FR-02`, `NFR-09`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Save and resume preserves all entered fields
    Given I have completed Step 1 (Business Info) and entered partial data on Step 2 (Owners)
    When I close my browser and click the emailed magic link within 14 days
    Then I am authenticated via OTP and land on Step 2 with all prior inputs restored
    And my application status remains "DRAFT"

  Scenario: Expired resume link
    Given my magic link is older than 14 days
    When I click the link
    Then I am prompted to request a fresh OTP link without exposing whether an EIN exists

  Scenario: Duplicate active application guard
    Given an application for EIN "12-3456789" was submitted 10 days ago and is "IN_REVIEW"
    When I attempt to submit a new application with EIN "12-3456789"
    Then submission is blocked with a link to view my existing application status
  ```

### `US-102` — OAuth Bank-Account Linking with PDF Fallback *(EP-01 · 8 pts · MVP)*
* **As a** business applicant, **I want** to connect my operating checking account via read-only OAuth (or upload PDF statements if my bank is unavailable), **so that** my cash flow is verified immediately without mailing documents.
* **Linked:** `BR-02`, `FR-04`, `FR-05`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Successful bank link retrieves 12-month cash flow
    Given I select my bank and authorize read-only access
    When the aggregator returns 12 consecutive monthly balances and account holder name matches Legal Name
    Then the step marks "VERIFIED" and stores an account ownership score >= 0.85

  Scenario: Password-protected PDF rejected synchronously
    Given I choose PDF fallback because my credit union is not supported
    When I upload a password-protected PDF statement
    Then the upload is rejected within 5 seconds with message "Please upload an unlocked PDF statement"
    And no file is written to permanent document storage
  ```

### `US-103` — RM Referral Attribution Capture *(EP-01 · 3 pts · R1.1)*
* **As a** Relationship Manager, **I want** my referral code automatically captured when an SME applies through my link, **so that** I receive proper credit on self-service loans without pushing borrowers back to PDFs.
* **Linked:** `BR-14`, `FR-18`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Valid referral code locked at submission
    Given an applicant visits the portal with "?ref=RM-4021"
    When the application is submitted
    Then "RM-4021" is stored as an immutable attribution field

  Scenario: Invalid referral code never blocks borrower
    Given an applicant visits with "?ref=UNKNOWN-99"
    When the page loads
    Then the portal logs a warning internally and lets the applicant proceed normally
  ```

### `US-201` — Structured Beneficial Ownership (UBO) Capture *(EP-02 · 5 pts · MVP)*
* **As a** Compliance Officer, **I want** structured, validated identity fields for every ≥25% equity owner plus 1 control person, **so that** our FinCEN CDD records are complete and zero-defect for exams.
* **Linked:** `BR-03`, `FR-03`, `BRL-02`, `CR-004`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Ownership sum exceeds 100%
    Given I enter Owner A at 60% equity and Owner B at 50% equity
    When I attempt to continue to Loan Terms
    Then validation blocks progress with "Total ownership cannot exceed 100% (currently 110%)"

  Scenario: Entity has no owner with >= 25% equity
    Given I select "No individual owns 25% or more"
    When I enter one Control Person (e.g., CEO/CFO) with full KYC fields
    Then the control person requirement is satisfied and the step passes

  Scenario: Nested holding company triggers manual compliance review
    Given an owner record is marked as "Legal Entity" rather than "Natural Person" with 30% equity
    When KYB orchestration completes
    Then the application flags "COMPLEX_STRUCTURE" and routes to Compliance Queue
  ```

### `US-202` — Real-Time OFAC/PEP Screening & Anti-Tipping-Off Hold *(EP-02 · 8 pts · MVP)*
* **As a** Chief Compliance Officer, **I want** automated sanctions and PEP screening at submission and pre-disbursement with strict anti-tipping-off messaging, **so that** prohibited parties are never funded.
* **Linked:** `BR-04`, `FR-07`, `FR-08`, `DT-01`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Potential fuzzy match routes to Compliance Workbench
    Given an applicant's UBO matches a PEP entry with similarity score 0.87
    When screening completes
    Then application status becomes "COMPLIANCE_HOLD" with a 4-business-hour SLA timer
    And the applicant portal displays only neutral review text (no mention of OFAC/PEP/sanctions)

  Scenario: Confirmed sanctions hit blocks disbursement permanently
    Given a Compliance Analyst selects disposition "CONFIRMED_HIT" with rationale and evidence attachment
    When the disposition is saved
    Then all disbursement actions are permanently disabled and an alert fires to BSA Officer
  ```

### `US-203` — One-Click Exam Evidence Pack Export *(EP-02 · 5 pts · MVP)*
* **As an** Internal Auditor, **I want** to export a complete tamper-evident Case Evidence Pack for any application, **so that** exam sampling takes minutes instead of four staff-days.
* **Linked:** `BR-10`, `FR-17`, `NFR-07`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Complete evidence export
    Given an application has reached a terminal state (FUNDED or DECLINED)
    When an authorized Auditor clicks "Export Evidence Pack"
    Then a ZIP downloads within 15 seconds containing summary PDF, KYB/AML snapshots, rule version JSON, audit log, and SHA-256 manifest
    And the export event itself is appended to the audit log
  ```

### `US-301` — Rules-Based Decisioning & Reg B Adverse Action *(EP-03 · 8 pts · MVP)*
* **As a** Chief Credit Officer, **I want** credit decisions generated by versioned rules with mapped Reg B reason codes, **so that** underwriting is fast, consistent, and legally compliant.
* **Linked:** `BR-05`, `BR-07`, `FR-09`, `FR-10`, `DT-02`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Clean SME qualifies for straight-through approval
    Given KYB is "PASS", AML is "CLEAR", DSCR >= 1.35, Bureau Score >= 710, and Amount <= $250,000
    When the Decision Engine evaluates the application
    Then outcome is "AUTO_APPROVED", rule_set_version is stored, and offer generation begins

  Scenario: Auto-decline delivers Reg B notice with up to 4 reason codes
    Given outcome is "DECLINED" due to Time in Business < 24 mo and DSCR < 1.05
    When the decline finalizes
    Then a Reg B PDF listing exact approved reason descriptions is generated and queued for delivery within 24 hours
    And if email bounces, a postal fallback task is automatically created
  ```

### `US-302` — Dual-Control Exception & Override Approval *(EP-03 · 5 pts · MVP)*
* **As an** Underwriting Operations Manager, **I want** mandatory four-eyes approval for loans >\$250K or policy overrides, **so that** no single employee can approve excessive risk or commit internal fraud.
* **Linked:** `BR-06`, `FR-12`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Self-approval blocked server-side
    Given Underwriter A recommends overriding a "REFER" decision to "APPROVE"
    When Underwriter A attempts to click "Final Approve" (even holding dual role)
    Then the API returns 403 "DUAL_CONTROL_VIOLATION"
    And the case routes to another eligible Senior Underwriter
  ```

### `US-401` — Embedded e-Sign & Amount Reduction Re-Pricing *(EP-04 · 5 pts · MVP)*
* **As an** approved SME borrower, **I want** to reduce my accepted loan amount before e-signing, **so that** I borrow only what I need without restarting underwriting.
* **Linked:** `BR-01`, `FR-13`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Borrower lowers loan from $180K to $95K
    Given I am approved for up to $180,000
    When I adjust requested draw to $95,000 and proceed to e-Sign
    Then the promissory note regenerates immediately without re-running the credit bureau
    And payout eligibility re-evaluates to "FEDNOW_ELIGIBLE" (since <= $100,000)
  ```

### `US-402` — FedNow/RTP Instant Disbursement with Safe Timeout Handling *(EP-04 · 13 pts · R1.1)*
* **As the** Head of Treasury, **I want** eligible loans ≤\$100K paid instantly via FedNow/RTP with strict idempotency and no blind ACH fallback on ambiguous timeouts, **so that** borrowers receive cash fast with zero risk of double-funding.
* **Linked:** `BR-08`, `FR-14`, `API-04`
* **Acceptance Criteria:**
  ```gherkin
  Scenario: Happy path instant disbursement
    Given loan is e-signed, amount is $75,000, OFAC check is < 24h old, and routing number supports FedNow
    When disbursement triggers with Idempotency-Key "disb-app9042-v1"
    Then payment settles via FedNow and status updates to "FUNDED" with settlement reference

  Scenario: Ambiguous network timeout prevents double payout
    Given FedNow returns HTTP 504 Timeout (unknown finality)
    When the retry worker executes
    Then status enters "DISBURSEMENT_RECONCILING"
    And the system MUST NOT initiate an ACH fallback until FedNow status inquiry confirms "NOT_SETTLED"
  ```
