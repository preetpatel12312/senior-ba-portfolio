# Requirements Traceability Matrix (RTM)

| Document ID | Version | Status | Author | Audit Status | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GOV-RTM-001` | 1.3 | Live — Pre-GA | Preet Patel, Senior BA | Audit Verified | 2026-09-25 |

> **Purpose:** Proves 100% bi-directional traceability from **Strategic Objective → Business Requirement → Functional/NFR/Story → Business Rule / API / Data → UAT Scenario → Release** — ensuring zero "orphan" code and zero untested regulatory obligations.

---

## 1. End-to-End Traceability Matrix

| Obj | BR | FR / NFR | User Story | Rule / Decision | API / Data Ref | UAT Case | Release | Status |
| :---: | :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: |
| `OBJ-01`, `OBJ-02` | `BR-01` | `FR-01`, `FR-02`, `FR-13`, `NFR-09` | `US-101`, `US-401` | `BRL-01` | `API-01`, `STM-01`, `STM-02` | `UAT-001`, `UAT-002` | MVP | ✅ Verified |
| `OBJ-01`, `OBJ-03` | `BR-02` | `FR-04`, `FR-05` | `US-102` | `BRL-06` | `STM-08`, `BANK_ACCOUNT` | `UAT-003`, `UAT-004` | MVP | ✅ Verified |
| `OBJ-04` | `BR-03` | `FR-03`, `FR-06` | `US-201` | `BRL-02`, `BRL-03`, `CR-004` | `API-02`, `STM-03`, `STM-06` | `UAT-005`, `UAT-006` | MVP | ✅ Verified |
| `OBJ-04` | `BR-04` | `FR-07`, `FR-08` | `US-202` | `BRL-04`, `DT-01` | `API-02`, `COMPLIANCE_HIT` | `UAT-007`, `UAT-008` | MVP | ✅ Verified |
| `OBJ-01`, `OBJ-05` | `BR-05` | `FR-09`, `NFR-02` | `US-301` | `BRL-05`–`BRL-10`, `DT-02` | `CREDIT_ASSESSMENT`, `DEC-004` | `UAT-009`, `UAT-010` | MVP | ✅ Verified |
| `OBJ-03`, `OBJ-04`, `OBJ-05` | `BR-06` | `FR-11`, `FR-12`, `NFR-08` | `US-302` | `BRL-09` | `API-03`, `UNDERWRITING_DECISION` | `UAT-011` | MVP | ✅ Verified |
| `OBJ-04` | `BR-07` | `FR-10` | `US-301` | `AA-01`–`AA-07` | `ADVERSE_ACTION_NOTICE` | `UAT-010` | MVP | ✅ Verified |
| `OBJ-01`, `OBJ-06` | `BR-08` | `FR-14`, `NFR-04` | `US-402` | `BRL-11`, `DEC-005` | `API-04`, `API-05`, `DISBURSEMENT` | `UAT-012`, `UAT-013` | R1.1 GA | ✅ Verified |
| `OBJ-03`, `OBJ-04` | `BR-09` | `FR-15` | *(Core Tech)* | `DEC-001` | `STM-11`, `STM-12` | `UAT-014` | MVP / R1.1 | ✅ Verified |
| `OBJ-04` | `BR-10` | `FR-17`, `NFR-07`, `NFR-12` | `US-203` | — | `AUDIT_EVENT`, `DOCUMENT` | `UAT-015` | MVP | ✅ Verified |
| `OBJ-02` | `BR-11` | `FR-16` | *(Cross-Cut)* | — | Notification Service | `UAT-001`, `UAT-010` | MVP | ✅ Verified |
| `OBJ-01`–`OBJ-06` | `BR-12` | `NFR-11` | *(Data Team)* | — | `KPI-01`–`KPI-10` (`edw_sme`) | `UAT-016` | R1.1 GA | ✅ Verified |
| `OBJ-04`, `OBJ-05` | `BR-13` | `FR-04`, `FR-12`, `FR-14`, `NFR-06` | `US-402` | `BRL-12` | `API-04` | `UAT-013`, `UAT-015` | R1.1 GA | ✅ Verified |
| `OBJ-02`, `OBJ-06` | `BR-14` | `FR-18` | `US-103` | — | `STM-10` | `UAT-016` | R1.1 GA | ✅ Verified |

---

## 2. Coverage Summary Check
| Check | Count | Coverage |
| :--- | :---: | :---: |
| Business Requirements (`BR-01`–`BR-14`) mapped to ≥1 FR/NFR | 14 / 14 | **100%** |
| Must-Have BRs mapped to passing UAT scenario | 10 / 10 | **100%** |
| Regulatory `DT-01` / `DT-02` boundary & negative cases covered | 16 / 16 | **100%** |
| Open Sev-1 / Sev-2 RTM Gaps at GA Gate | 0 | **Clear** |

> *Audit Note:* Pre-exam Internal Audit sampled 5 random rows (`BR-03`, `BR-04`, `BR-07`, `BR-08`, `BR-10`) on 2026-08-21 and verified direct evidence links from requirement text to executed UAT test logs and `AUDIT_EVENT` payloads.
