# Customer Journey Map & Annotated UX Wireframes

| Document ID | Version | Status | Author | UX Partner | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `MOD-UX-001` | 1.0 | Reviewed | Preet Patel, Senior BA | Lead Product Designer | 2026-03-09 |

---

## 1. SME Borrower Journey Map (Emotional Curve & Opportunities)

| Stage | 1. Discover & Start | 2. Business & Owners | 3. Link Financials | 4. Review & Wait | 5. Offer & e-Sign | 6. Funding |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **User Goal** | Check eligibility quickly without hurting credit | Enter company & co-owner details once | Prove revenue cleanly | Know exact status & ETA | Adjust amount & sign safely | Receive cash same day |
| **Legacy Pain** | Static PDF, unclear max amount | Repeated questions; emailing SSNs | Hunting 12 PDF statements | "Black hole" 9-day wait | Printing, signing, scanning | Missed 3 PM ACH cutoff |
| **Legacy Emotion** | 😐 Skeptical | 😫 Frustrated | 😡 High Drop-Off (**41%**) | 😰 Anxious | 😐 Annoyed | 🙂 Relieved |
| **To-Be Moment of Truth** | Soft-check clarity + time estimate ("~8 min") | Smart auto-fill + plain-language UBO helper | 1-click OAuth bank link (+ instant PDF check) | Live tracker + neutral review ETA | Interactive loan slider + embedded e-Sign | Instant FedNow confirmation receipt |
| **Key Metric** | Step 1 → 2 Conv. | Validation error rate | Bank-link adoption ≥70% | Support ticket rate | Offer-to-sign % | Time-to-Fund ≤ 4h (`OBJ-01`) |

---

## 2. Wireframe A — Portal Step 2: Beneficial Ownership (UBO) Capture

```text
+------------------------------------------------------------------------------+
|  NORTHSTAR COMMERCIAL BANK   InstantPay Shield        [Save & Exit]  [Help]  |
|  [✓ 1. Business] — [● 2. Owners] — [○ 3. Financials] — [○ 4. Offer & Sign]   |
+------------------------------------------------------------------------------+
|  Ownership & Control Person (Required by Federal Law - FinCEN CDD)           |
|  List every individual owning 25% or more equity, plus 1 Control Person.     |
|                                                                              |
|  Total Equity Accounted For: [████████████████░░░░]  80%  (Remaining: 20%)   |
|  +------------------------------------------------------------------------+  |
|  | Owner #1 — Natural Person                          [Remove]  [Edit]    |  |
|  | Full Legal Name: * [ Elena Morales               ]  Equity %: * [ 55 ] |  |
|  | SSN (Encrypted): * [ •••-••-4812 ] [👁]             DOB: * [04/12/1984]|  |
|  | Residential Address: * [ 418 Oak St, Austin, TX 78701                ] |  |
|  | [x] Also designated as Control Person (CEO/Managing Member)            |  |
|  +------------------------------------------------------------------------+  |
|  +------------------------------------------------------------------------+  |
|  | Owner #2 — [v Legal Entity (Holding Co.) ]         [Remove]  [Edit]    |  |
|  | Entity Name: * [ Morales Ventures LLC            ]  Equity %: * [ 25 ] |  |
|  | [i] Because a legal entity owns ≥25%, our Compliance team will run a   |  |
|  |     brief additional verification step (usually within 1 business day).|  |
|  +------------------------------------------------------------------------+  |
|                                                                              |
|  [+ Add Another Owner]     [ ] No individual owns 25% or more                |
|                                                                              |
|  --------------------------------------------------------------------------  |
|  [< Back]                                          [Save & Continue →]       |
+------------------------------------------------------------------------------+
```

### Field-Level Annotations & Edge States (Wireframe A)
| Field / State | Rule / Behavior |
| :--- | :--- |
| `Equity %` live meter | Integer `1–100`. If sum > `100%`, disable `[Save & Continue]` and show inline red error: *"Total ownership cannot exceed 100% (currently X%)."* |
| `SSN` input | Masked by default, eye-toggle reveals briefly (auto-re-masks after 10 s), tokenized client-side before submission (`NFR-06`). Never logged. |
| `Owner Type = Legal Entity` | Triggers soft inline info banner (`DT-01 R5` `COMPLEX_STRUCTURE`) — sets realistic ETA without exposing AML jargon. |
| **No 25%+ Owner checkbox** | Hides equity owner requirement, forces **exactly 1 Control Person** card with full KYC fields (`US-201`). |
| **Empty / Error state** | If API save fails → preserve form values in browser memory, show toast *"Connection interrupted — your changes aren't lost. [Retry Save]"*. |

---

## 3. Wireframe B — Portal Step 5: Approved Offer & Amount Adjustment

```text
+------------------------------------------------------------------------------+
|  🎉 Good News, Apex Bakery LLC — You're Approved for up to $180,000!         |
+------------------------------------------------------------------------------+
|  Select Your Draw Amount (No credit re-pull required)                        |
|  $50,000  [================●==================]  $180,000    [$  95,000 ]    |
|                                                                              |
|  +-----------------------------+  +---------------------------------------+  |
|  | Terms Summary (Tier B)      |  | Funding Speed & Account               |  |
|  | APR:           11.00% fixed |  | Payout Method: ⚡ INSTANT (FedNow)    |  |
|  | Term:          36 months    |  | Eligible because draw ≤ $100,000      |  |
|  | Origination:   1.5% ($1,425)|  | Deposit To: Chase Checking •••• 6721  |  |
|  | Est. Monthly:  $3,110 / mo  |  | (Ownership verified ✓)                |  |
|  +-----------------------------+  +---------------------------------------+  |
|                                                                              |
|  [ ] I agree to E-SIGN Disclosures and acknowledge the Loan Summary.         |
|                          [ Review & Sign Agreement → ]                       |
+------------------------------------------------------------------------------+
```
* **Dynamic Rail Badge:** Sliding amount from `\$95,000` → `\$120,000` dynamically flips payout badge from **⚡ INSTANT (FedNow)** to **Standard / Same-Day ACH (1–2 business days)** (`BRL-11`, `US-401`).
* **Anti-Fraud Guardrail:** Clicking "Change Deposit Account" post-approval triggers **step-up MFA + Dual-Control Verification** (`FR-12`, `BR-13`) and temporarily removes instant-rail eligibility until ownership re-verifies.

---

## 4. Wireframe C — Compliance / Underwriter Workbench (Key States)

```text
+------------------------------------------------------------------------------+
|  IPS WORKBENCH | Queue: [AML Hold (4)] [UW Refer (11)] [Dual-Ctrl (2)] [All] |
|  Filter: [SLA < 1h ▾]  [Amt > $250K]  Search: [APP-____]        👤 J. Rivera |
+------------------------------------------------------------------------------+
|  ID         Entity Name        Amt       Flag                SLA    Owner    |
|  APP-9048   Harbor Tech LLC    $140K     PEP Match (0.87)   0:42⚠   Unassign |
|  APP-9051   Summit Auto Grp    $320K     Dual-Control Req   4:15    M. Chen  |
|  APP-9054   Greenline Foods    $85K      Nested Entity 25%  6:30    Unassign |
+------------------------------------------------------------------------------+
|  [Selected: APP-9048]  |  Disposition: ( ) False Positive  ( ) Confirm Hit   |
|  Evidence Side-by-Side |  Rationale*: [Required — min 20 chars]              |
|  • UBO: Marcus Vance   |  Attach ID*: [DOC-REF or URL]                       |
|  • PEP: M. Vance (2019)|  [Submit Disposition]   [Escalate to BSA Officer]   |
+------------------------------------------------------------------------------+
```
* **Empty State:** *"All SLA-priority items in this queue are clear. Next check refreshes automatically in 30s."*
* **Optimistic Locking Banner:** If another analyst claims `APP-9048` concurrently → *"M. Chen took ownership 12s ago. View is now Read-Only."*
* **Loading State:** Skeleton rows during query refresh; action buttons remain disabled until full evidence snapshot loads (prevents blind approvals).
