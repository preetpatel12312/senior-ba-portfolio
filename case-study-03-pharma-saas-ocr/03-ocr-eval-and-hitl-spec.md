# OCR Human-in-the-Loop (HITL) Evaluation Specification

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `PH-OCR-001` | 1.1 | Approved | Preet Patel | 2026-02-08 |

---

## 1. End-to-End OCR Processing & Confidence Routing

```mermaid
flowchart LR
    A(["Rep Captures Photo<br/>(Receipt / Business Card)"]) --> B["Quality Gate:<br/>Blur / Glare / Size"]
    B -->|Fail| C["Instant Retake Hint<br/>(Client-Side <2s)"]
    B -->|Pass| D["SHA-256 + Perceptual Hash<br/>Duplicate Check"]
    D -->|Match Found| E["Flag DUPLICATE_SUSPECT<br/>→ Finance Queue"]
    D -->|Unique| F["OCR Engine + Country<br/>Regex / Tax Parser"]
    F --> G{"Min Field<br/>Confidence?"}
    G -->|>= 0.92| H["AUTO_FILLED<br/>(1-Tap Rep Confirm)"]
    G -->|0.70 - 0.91| I["HIGHLIGHT_EDIT<br/>(Amber Fields Mandatory)"]
    G -->|< 0.70| J["MANUAL_ENTRY<br/>(Image Side-by-Side)"]
```

---

## 2. Accuracy Benchmarks & Release Gate Targets
Evaluated on a **500-document stratified benchmark** (thermal paper, crumpled, faded ink, M-Pesa screenshots, Vietnamese VAT invoices, English/French/Vietnamese/Hindi scripts):

| Extracted Field | Metric | Minimum Release Gate | Auto-Approve Threshold |
| :--- | :---: | :---: | :---: |
| **Total Amount & Currency** | Exact Match Rate | **≥ 96.0%** | Confidence `≥ 0.95` *(higher bar for money!)* |
| **Transaction Date** | Exact Match (ISO) | **≥ 94.0%** | Confidence `≥ 0.92` |
| **Merchant / Vendor Name** | CER (Char Error Rate) | **≤ 6.0%** | Confidence `≥ 0.88` |
| **Tax / GST / VAT ID** | Exact Match Rate | **≥ 91.0%** | Confidence `≥ 0.92` |
| **Duplicate Receipt Detection** | Recall (same + rotated/cropped) | **≥ 95.0%** | Perceptual hash Hamming dist `≤ 6` |
| **Processing Latency (p90)** | Capture → Form Pre-fill | **≤ 4.0 sec** (online) | Queued safely when offline |

---

## 3. Unit Economics (OCR vs. Manual Back-Office Re-Keying)
| Cost Item | Manual Keying | OCR + HITL Pipeline |
| :--- | :---: | :---: |
| Volume (6,400 reps × ~18 receipts/mo) | 115,200 pages/mo | 115,200 pages/mo |
| Cost / Page | \$0.48 (Finance review/rework) | **\$0.04** OCR + **\$0.09** HITL residual = **\$0.13** |
| **Monthly Cost** | **\$55,296** | **\$14,976** *(**\$40.3K/mo savings · ~\$484K/yr**)* |

*Critical Safety Rule:* Total Amount OCR **never** auto-submits silently — reps must tap **Confirm**, and Finance sees amber-bordered fields whenever confidence < `0.95`.
