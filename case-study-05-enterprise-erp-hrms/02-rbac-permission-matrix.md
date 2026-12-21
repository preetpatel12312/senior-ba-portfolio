# RBAC Permission Matrix & Segregation of Duties (`SoD`)

| Document ID | Version | Status | Author | Security Sign-Off | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ERP-SEC-001` | 1.0 | Baselined | Preet Patel | Internal Audit & IT Sec | 2026-02-12 |

> **Legend:** `C` = Create · `R` = Read · `U` = Update · `A` = Approve · `X` = Export · `—` = No Access  
> *(Scope modifiers: `own` = self only · `team` = direct/indirect reports · `all` = org-wide)*

---

## 1. 8-Role × 14-Module Permission Matrix
| Module | Employee | Line Manager | HR Ops | Payroll Spec. | Finance Appr. | IT Asset Admin | Auditor | Sys Admin |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Employee Profile (Non-PII) | `R/U* (own)` | `R (team)` | `CRUD (all)` | `R (all)` | `R (dept)` | `R (basic)` | `R (all)` | `R (all)` |
| 2. Sensitive PII (SSN/Bank/Tax) | `R/U (own)` | `—` | `R/U` | `R` | `—` | `—` | `R (masked)` | `—` |
| 3. Attendance & Punch Logs | `CR (own)` | `R/A (team)` | `RU` | `R` | `—` | `—` | `RX` | `—` |
| 4. Shift Scheduling & Swaps | `CR (own)` | `CRUA (team)` | `RU` | `R` | `—` | `—` | `R` | `—` |
| 5. Leave Requests & Balances | `CR (own)` | `R/A (team)` | `RU` | `R` | `—` | `—` | `RX` | `—` |
| 6. **Payroll Draft / Calculate** | `—` | `—` | `—` | **`CRU`** | `R` | `—` | `R` | `—` |
| 7. **Payroll Final Release / Bank File** | `—` | `—` | `—` | `—` | **`A/X`** | `—` | `RX` | `—` |
| 8. Payslip & Tax Forms | `R/X (own)` | `—` | `—` | `RX` | `R` | `—` | `RX` | `—` |
| 9. Expense Claims | `CR (own)` | `R/A (team)` | `R` | `R` | `A/X` | `—` | `RX` | `—` |
| 10. IT Assets & Inventory | `R (own)` | `R (team)` | `R` | `—` | `R` | **`CRUD`** | `RX` | `—` |
| 11. Onboarding / Offboarding Tasks | `R/U (own)` | `RU (team)` | `CRUD` | `R/U (bank)` | `R` | `RU (assets)` | `RX` | `—` |
| 12. Document Generation (Letters) | `R (own)` | `—` | `CRUX` | `R` | `—` | `—` | `RX` | `—` |
| 13. Parking / Facility Allocation | `CR (own)` | `R` | `RU` | `—` | `—` | `CRUD` | `R` | `—` |
| 14. Audit Log & Role Config | `—` | `—` | `—` | `—` | `—` | `—` | `RX (logs)` | `CRU (roles)` |

*\*Employee profile self-updates exclude job title, manager, salary, and department.*

---

## 2. Mandatory Segregation of Duties (`SoD`) Rules
1. **`SoD-01` (Ghost Employee Prevention):** `HR Ops` can create/activate employees, **cannot** calculate payroll or release bank files.
2. **`SoD-02` (No Self-Disbursed Payroll):** `Payroll Specialist` prepares/calculates payroll (`Module 6`), **cannot** approve/release final bank payment file (`Module 7`).
3. **`SoD-03` (Privileged Separation):** `Sys Admin` manages roles/SSO, **cannot** view salaries, bank accounts, or approve expenses — and every role-elevation event triggers an automated Audit email within 5 min.
4. **`SoD-04` (Terminated User Auto-Revoke):** Offboarding status flips `ACTIVE → TERMINATED` → kills SSO session and revokes API tokens within **15 minutes** (payroll final-settlement view stays accessible to Finance/Payroll only).
