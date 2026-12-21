# SOP, Training, Rollout Plan & Release Notes

| Document ID | Version | Status | Author | Ops Owner | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `OPS-CHG-001` | 1.0 | Active | Preet Patel, Senior BA | Underwriting Ops Manager | 2026-09-24 |

---

## 1. Phased Rollout Strategy (Zero Big-Bang Risk)
| Wave | Timing | Scope / Audience | Exit Criteria to Advance | Rollback Lever |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 0 — Dark Launch / Shadow** | Weeks 22–23 | Internal test + 25 shadow loans | Zero PII leaks; rules parity ≥98% vs. senior UW | Disable feature flag |
| **Wave 1 — MVP Pilot** | Weeks 24–27 | 10% invited SMEs (≤\$250K, ACH only), 2 regions | Zero P1 audit defects; 100-loan credit review OK | Redirect portal link to legacy queue |
| **Wave 2 — Regional Expansion** | Weeks 28–31 | 50% traffic + in-flight migration (`STM-01`) | Recon variance = \$0.00 for 10 straight business days | Freeze migration batch |
| **Wave 3 — National GA (R1.1)** | Week 36 | 100% SMEs, up to \$500K, **FedNow/RTP live** | 2 weeks stable KPIs; legacy PDF intake sunset | **5-min instant-rail kill-switch** (routes FedNow → ACH) |

---

## 2. Standard Operating Procedure (SOP) — Exception Quick-Reference

### 2.1 Compliance Analyst (`COMPLIANCE_HOLD` — 4h / 8h SLA)
1. Claim top SLA-priority item from **AML Hold** queue (`MOD-UX-001` Wireframe C).
2. Compare **exact UBO attributes** (DOB, address, citizenship, ID) against vendor hit snapshot.
3. Verify whether **entity ownership** is nested (`owner_type = LEGAL_ENTITY`); if yes, attach beneficial ownership org chart up to natural persons holding ≥25%.
4. Select Disposition:
   * `FALSE_POSITIVE` → *Mandatory*: 20+ char rationale + independent verification ref ID. Case automatically resumes `DT-02`.
   * `CONFIRMED_HIT` → Case locks permanently (`COMPLIANCE_HARD_STOP`). Notify BSA Officer via ticket immediately.
   * **Strict Prohibition:** Never mention "OFAC," "SDN," "sanctions," or "SAR" in any borrower communication or RM message.

### 2.2 Treasury Ops (`DISBURSEMENT_RECONCILING` — 5-min Sev-1 Trigger)
1. When PagerDuty fires for a loan stuck in `DISBURSEMENT_RECONCILING > 5 min`: **DO NOT manually trigger a replacement ACH wire!**
2. Run read-only rail status lookup (`API-05` button in Workbench) using the `idempotency_key`.
   * If `SETTLED` → enter `rail_ref_id`, transition to `FUNDED`.
   * If `NOT_SETTLED` confirmed in writing by gateway/bank → approve one retry via ACH fallback (`v2-ach`).
3. Every morning by **07:30 ET**, review Automated 3-Way Recon report (`Lending Hub` ↔ `Payment GW` ↔ `Core GL 14020`). Any non-zero variance must be logged before 09:00 ET.

---

## 3. Role-Based Training & Enablement Plan
| Role | Headcount | Training Format | Duration | Completion Gate |
| :--- | :---: | :--- | :---: | :--- |
| Underwriters & Senior UWs | 18 | Live sandbox workshop + Dual-Control drill | 3 hrs | Pass 2 mock `REFER` + 1 override case |
| AML / Compliance Analysts | 8 | Hands-on Queue Lab + Anti-tipping-off quiz | 2 hrs | 100% score on quiz + 3 mock dispositions |
| Treasury Ops | 5 | Tabletop **504 Timeout Simulation** + Recon Lab | 2 hrs | Sign-off by Head of Treasury |
| Relationship Managers (RMs) | 64 | Town Hall demo + 2-page PDF FAQ + Referral link kit | 45 min | Portal link bookmarked; commission FAQ ack |
| Internal Audit / Support | 12 | Self-paced video + Evidence Pack export guide | 30 min | Optional attestation |

* **Hypercare Support (Weeks 36–39):** Daily 15-min stand-up (BA, Ops Lead, On-Call Eng, Treasury) + dedicated `#ips-ga-warroom` channel + SLA of <30 min triage for Ops blockers.

---

## 4. Release Notes — InstantPay Shield v1.1 (GA, 2026-10-02)
* **New:** Self-service SME lending portal (\$50K–\$500K) with save-and-resume, OAuth bank linking, and smart OCR PDF validation.
* **New:** **Instant Funding via FedNow/RTP** for eligible approved draws up to **\$100,000** (automatic ACH fallback when ineligible).
* **New:** Automated FinCEN CDD Beneficial Ownership capture, real-time OFAC/PEP screening, dual-control Workbench, and one-click Exam Evidence Pack.
* **New:** RM referral attribution links (`?ref=RM-XXXX`) preserving sales credit on straight-through digital loans.
* **Retired:** Static downloadable PDF loan intake form *(redirects automatically to portal as of 2026-11-01)*.
* **Known Limitations (Phase 2 Backlog):** Native mobile app not included; SBA 7(a) & secured real-estate loans remain on legacy track; 26% of regional credit unions still fall back to PDF upload (`ISS-04` tracked in PIR).
