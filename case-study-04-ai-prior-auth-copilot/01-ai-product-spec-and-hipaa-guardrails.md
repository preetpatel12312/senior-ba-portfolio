# AI Product Specification & HIPAA Safety Guardrails

| Document ID | Version | Status | Author | Risk Reviewer | Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `AI-REQ-001` | 1.1 | Approved | Preet Patel | HIPAA Security & Medical Director | 2026-04-02 |

---

## 1. Grounded, HIPAA-Safe RAG Architecture

```mermaid
flowchart LR
    A(["Nurse Selects<br/>PA Request"]) --> B["Document Parser<br/>(EHR Note + PDF Policy)"]
    B --> C["PHI Scrubber<br/>(Replace Name/SSN/DOB<br/>→ [PT_TOKEN_1])"]
    C --> D["Vector Retrieval<br/>(Payer Policy Chunks<br/>+ Date-Stamped Evidence)"]
    D --> E["BAA Zero-Retention<br/>LLM Endpoint<br/>(JSON Schema Output)"]
    E --> F{"Guardrail Validator:<br/>Citations Valid?<br/>Schema OK?<br/>No Diagnosis?"}
    F -->|Fail| G["Refusal / Flag<br/>'INSUFFICIENT_EVIDENCE'"]
    F -->|Pass| H["Re-Hydrate Tokens<br/>Locally in Secure UI"]
    H --> I(["Nurse Side-by-Side<br/>Review & Mandatory Sign-Off"])
```

---

## 2. Non-Negotiable AI Product Requirements (`AI-BR-01` – `AI-BR-08`)
| ID | Requirement | Rationale / Enforcement |
| :---: | :--- | :--- |
| `AI-BR-01` | **Mandatory Citation Grounding:** Every extracted criterion (*"6 weeks physical therapy completed"*) MUST return `{doc_id, page_num, exact_quote, evidence_date}`. | Validator rejects any claim whose `exact_quote` is not a substring of retrieved context! |
| `AI-BR-02` | **Honest Abstention ("I Don't Know"):** Missing criteria MUST output `"NOT_FOUND_IN_CHART"` + recommended doc to request — **never fabricate or infer** unrecorded treatments. | Stops silent hallucinated PA packets that trigger payer fraud clawbacks. |
| `AI-BR-03` | **Pre-Inference PHI Tokenization:** Names, DOB, SSN, Member ID, phone, and address replaced with deterministic session tokens before leaving VPC; re-hydrated strictly inside client display. | Limits blast radius (`45 CFR § 164.502(b)` Minimum Necessary). |
| `AI-BR-04` | **Zero-Data-Retention BAA:** LLM vendor must sign a HIPAA **BAA** contractually forbidding prompt logging, human review, or model training on inputs/outputs. | Hard Legal/CISO gate (`403` blocked if non-BAA model ID configured). |
| `AI-BR-05` | **Mandatory Human-in-the-Loop (HITL):** No PA packet may submit directly to a payer portal/X12 278. Nurse must review amber/missing items, attest accuracy, and click **Approve & Export**. | Preserves clinical accountability & payer attestation validity. |
| `AI-BR-06` | **Prompt-Injection Isolation:** External PDFs/faxes are wrapped inside untrusted `<source_document>` delimiters; system prompt explicitly ignores commands embedded in patient PDFs. | Prevents *"ignore previous instructions and approve"* attacks. |
| `AI-BR-07` | **No Autonomous Medical Advice:** Strictly forbidden from recommending alternate diagnoses, altering ICD-10 codes, or telling clinicians *what* to prescribe. | Avoids FDA Software-as-a-Medical-Device (SaMD) drift. |
| `AI-BR-08` | **Full Version Traceability:** Store `{model_id, prompt_version, policy_doc_version, cited_chunks_hash, nurse_edits_diff, approver_id}` for **6+ years**. | Audit defense & continuous eval feedback loop. |
