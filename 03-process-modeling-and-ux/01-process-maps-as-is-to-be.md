# Process Maps — As-Is vs. To-Be (BPMN-Style Swimlanes)

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-BPM-001` | 1.1 | Approved | Preet Patel, Senior BA | 2026-03-06 |

---

## 1. As-Is Process — Manual SME Lending (Median **9.2 Business Days**)

Bottlenecks and defect points are highlighted with `⚠️` directly corresponding to `GAP-01`–`GAP-08`.

```mermaid
flowchart TB
    subgraph SME["SME Borrower"]
        A1(["Downloads PDF &amp;<br/>Emails RM"])
        A2["Scans &amp; Emails 12 mo<br/>Bank PDFs + Tax Docs"]
        A3["Signs Printed Note<br/>&amp; Scans Back"]
    end

    subgraph RM["Relationship Manager"]
        R1["⚠️ Re-keys PDF into CRM<br/>(38 min, 11% typo rate)"]
        R2["Chases Missing Docs<br/>(Avg 3.2 back-and-forths)"]
    end

    subgraph COMP["KYB / AML Analyst"]
        C1["⚠️ Manual SoS Lookup &amp;<br/>Free-Text UBO Notes<br/>(18% audit defect)"]
        C2["⚠️ Next-Day 6 PM Batch<br/>OFAC Screening"]
    end

    subgraph UW["Underwriter"]
        U1["⚠️ Manual Excel DSCR<br/>Calc + Email Approval"]
        U2["Drafts Decline Email<br/>(Risk of Late Reg B)"]
    end

    subgraph TRES["Treasury &amp; Ops"]
        T1["⚠️ Daily 3 PM Batch ACH<br/>(T+1 / T+2 Settlement)"]
        T2["Manual Core Booking<br/>&amp; Spreadsheet Recon"]
    end

    A1 --> R1 --> R2 --> A2 --> C1 --> C2
    C2 -->|"Clear"| U1
    C2 -->|"Hit via Email"| R2
    U1 -->|"Approved"| A3 --> T1 --> T2
    U1 -->|"Declined"| U2
```

### As-Is Cycle-Time Breakdown
| Stage | Avg Queue Wait | Touch Time | Key Pain |
| :--- | :---: | :---: | :--- |
| Intake & Re-keying | 1.1 days | 38 min | Duplicate entry, missing fields |
| Document Chasing | **3.4 days** | 52 min | 34% rework / unreadable PDFs |
| KYB & Batch AML | 1.8 days | 45 min | 2 MRAs, no structured UBO entity |
| Excel Underwriting & Approval | 1.9 days | 65 min | Email chains, no rule versioning |
| e-Sign + Batch ACH + Booking | 1.0 day | 25 min | Missed 3 PM cutoff adds +1 day |
| **Total End-to-End** | **9.2 business days** | **3.75 hrs labor** | **\$420 cost per funded loan** |

---

## 2. To-Be Process — InstantPay Shield (STP Median **3.4 Hours**)

```mermaid
flowchart TB
    subgraph SME["SME Borrower (Portal)"]
        B1(["Completes Guided Wizard<br/>+ Structured UBOs"])
        B2["OAuth Bank Link<br/>(or OCR PDF Fallback)"]
        B3["Reviews Offer &amp;<br/>Embedded e-Sign"]
        B4(["Funds Received"])
    end

    subgraph ORCH["InstantPay Shield (Automated Engine)"]
        O1["Schema Check + Dedup<br/>+ Save Audit Snapshot"]
        O2["Async KYB + Real-Time<br/>OFAC / PEP (DT-01)"]
        O3["Rules Engine Credit<br/>Eval (DT-02, v2026.03)"]
        O4["Auto Reg B PDF<br/>(Under 24h Delivery)"]
        O5["Pre-Flight: Fresh OFAC<br/>+ Ownership + Velocity"]
        O6{"Rail Router<br/>(BRL-11)"}
        O7["FedNow / RTP<br/>Idempotent API"]
        O8["Same-Day / Standard<br/>ACH Dispatch"]
        O9["Transactional Outbox<br/>→ Core Ledger + Recon"]
    end

    subgraph EXC["Exception Workbench (Compliance / UW)"]
        E1["Compliance Queue<br/>(4h/8h SLA, Disposition)"]
        E2["UW Workbench / Dual Control<br/>(16h/24h SLA, Override)"]
        E3["BSA Officer Hard Stop<br/>(No Disbursement)"]
    end

    B1 --> B2 --> O1 --> O2
    O2 -->|"KYB_PASS"| O3
    O2 -->|"HOLD Score 0.80–0.94 / PEP / Nested"| E1
    O2 -->|"HARD STOP ≥ 0.95"| E3
    E1 -->|"FALSE_POSITIVE w/ Evidence"| O3
    E1 -->|"CONFIRMED_HIT"| E3

    O3 -->|"AUTO_APPROVED ≤ $250K"| B3
    O3 -->|"REFER / > $250K"| E2
    O3 -->|"DECLINED"| O4
    E2 -->|"Approved (Maker ≠ Checker)"| B3
    E2 -->|"Declined"| O4

    B3 --> O5 --> O6
    O6 -->|"≤ $100K and Eligible"| O7 --> O9 --> B4
    O6 -->|"> $100K or Non-RTP"| O8 --> O9 --> B4
```

### To-Be Process Gains (STP Path vs. Exception Path)
| Path | Expected Volume Share | Target Median Time-to-Fund | Manual Touch Time |
| :--- | :---: | :---: | :---: |
| **Straight-Through Processing (STP)** | ~55%–62% | **≤ 4 hours** | **0 min** |
| **Standard UW Refer** | ~23% | 1.5 business days | 22 min |
| **Compliance / EDD Hold** | ~10% | 1.0–2.0 business days | 30 min |
| **Dual-Control (> \$250K)** | ~5%–12% | 2.0 business days | 40 min |
| **Instant Auto-Decline** | *(excluded from funded)* | Under 2 minutes (+ Reg B under 24h) | 0 min |

---

## 3. Exception Hand-Off Rules (SLA Escalation Ladder)
| Queue | Warning Alert | Escalation Target | Breach Action |
| :--- | :---: | :--- | :--- |
| `AML / OFAC Hold` | 75% of 4h SLA | Senior AML Lead | Auto-reassign + Slack/PagerDuty ping |
| `KYB / Nested Structure` | 75% of 8h SLA | KYB Team Lead | Highlight top of queue |
| `Standard Underwriting` | 75% of 16h SLA | UW Ops Manager | Rebalance load to available analyst |
| `Disbursement Reconciling` | **5 minutes** | Treasury + On-Call Eng | Sev-1 incident; block retries until status confirmed |
