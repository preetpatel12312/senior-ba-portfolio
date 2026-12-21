# Multi-Country Localization & Regulatory Config Matrix

| Document ID | Version | Status | Author | Date |
| :--- | :--- | :--- | :--- | :--- |
| `PH-LOC-001` | 1.1 | Baselined | Preet Patel | 2026-01-29 |

> **Core Architecture Rule (`PH-DEC-001`):** **Zero country-specific code forks.** Every currency, date format, tax rule, HCP transfer-of-value cap, and consent disclosure loads dynamically from `tenant_country_policy`.

---

## 1. Regional Policy & Localization Configuration Matrix
| Region / Country | Currency / Decimals | Date / Number Format | Key Pharma / Expense Regulation | HCP Meal / Gift Cap Config | Offline Sync Mode | Languages |
| :--- | :---: | :---: | :--- | :---: | :---: | :--- |
| **United States** | `USD` (2) | `MM/DD/YYYY` | **Sunshine Act / Open Payments** (NPI + HCP spend category) | \$25/meal threshold alert; \$100+ requires receipt + VP | Standard | EN, ES |
| **Canada** | `CAD` (2) | `YYYY-MM-DD` | IMC Code of Ethical Practices; GST/HST tax split | Mandatory attendee list for sponsored lunches | Standard | EN, FR |
| **Australia** | `AUD` (2) | `DD/MM/YYYY` | Medicines Australia Code (public transparency report) | Hard cap per event + mandatory GST invoice | Standard | EN |
| **India** | `INR` (2) | `DD/MM/YYYY` | UCPMP 2024 (strict no-gift / travel rules); GSTIN | Block gift categories; mandate conference invite PDF | **Aggressive** (2G/3G) | EN, HI |
| **South Africa** | `ZAR` (2) | `YYYY/MM/DD` | Marketing Code Authority + POPIA consent | Mandatory written HCP consent flag | **Aggressive** | EN |
| **Kenya** | `KES` (0/2) | `DD/MM/YYYY` | PPB Pharma Guidelines; M-Pesa digital receipt OCR | Custom M-Pesa code dedup rule | **Aggressive** | EN, SW |
| **Vietnam** | `VND` (0) | `DD/MM/YYYY` | Circular 13/2009 / Decree 54; **zero-decimal** currency | Red-invoice VAT attachment required > 200K VND | **Aggressive** | VI, EN |
| **Sri Lanka** | `LKR` (2) | `DD/MM/YYYY` | NMRA local reporting rules | Manager dual-approval > LKR 15K | **Aggressive** | EN, SI |
| **Caribbean (JM / TT)** | `JMD` / `TTD` | `DD/MM/YYYY` | Local import/distributor sample lot tracking | Multi-currency USD reimbursement FX snapshot | Standard | EN |

---

## 2. Critical Cross-Border Edge Cases
1. **Zero-Decimal Currencies (`VND`):** Store **all** amounts in minor units + `currency_exponent` (`VND = 0`, `USD = 2`) — prevents 100× display inflation!
2. **FX Conversion Freeze:** Store `{original_amount, original_currency, fx_rate_snapshot, home_currency_amount, fx_date}` at *submission* time so later exchange-rate moves never distort approved reports.
3. **Offline Conflict Resolution:** If a rep submits a call offline and edits it on desktop later, **last-write-wins is banned** for regulated fields (HCP signature, sample lot qty) → route to `SYNC_CONFLICT_REVIEW`.
4. **Right-to-Erase vs. Pharma Audit Hold:** POPIA/privacy deletion requests mask contact PII **while retaining** anonymized statutory Open Payments / sample-distribution audit rows for required retention periods.
