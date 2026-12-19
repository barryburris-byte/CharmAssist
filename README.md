# Charm Assist

A **local-first AI clinical scribe and workflow assistant** built as a Chrome extension side panel paired with a localhost Python helper service.

All speech-to-text, structured note drafting, OCR, and document triage run **locally on the clinician's computer**. Patient data never touches a cloud AI API.

> **Repository notice:** This public repository contains **overview and architecture documentation only**. The application source code, clinic configuration, templates, and internal adapters are maintained in a separate **private** repository.

---

## Core Workflows

- **Local AI Visit Scribe** — Captures live visit audio, transcribes locally during the encounter, and drafts structured SOAP notes, diagnoses, medication/supplement lines, and patient instructions for clinician review.
- **Clinical Inbox & Document Triage** — Reads incoming lab and clinical documents locally, surfaces patient-match and date checks, and prepares routing or sign-off drafts for explicit human approval.
- **Pharmacy Refill & Specialty Form Assistant** — Extracts details from incoming refill authorization PDFs, verifies chart eligibility and DEA controlled-substance rules, fills standard form layouts, and prepares outbound fax drafts.
- **Fax Packet Builder & Incoming Fax Triage** — Assembles multi-document fax packets with a pre-fax completeness & blank/garbled-page gate, and classifies incoming faxes with suggested filenames and role-based routing for front desk confirmation.
- **Full-Tab PDF Viewer & Filler** — Renders scanned and fillable PDFs, auto-populates configured clinic and patient demographics in RAM, and flattens staff annotations before download, upload, or faxing.
- **Lab Report Extraction** — Reads faxed lab PDFs with patient-name and DOB verification gates and prepares structured results for review before manual entry.

---

## Design Principles

1. **Zero Cloud AI for PHI** — Transcription and language-model inference run entirely on-device (`127.0.0.1`).
2. **Human-in-the-Loop by Construction** — Nothing is automatically saved, signed, routed, completed, or faxed. Every external action requires an explicit user click and confirmation.
3. **Deterministic Safety Gates** — Critical rules (patient-identity match, blank/garbled fax page detection, DEA CII–V ink-signature requirements) are enforced in code rather than left solely to prompts.
4. **Portable Multi-Clinic Design** — Clinic details, providers, signing rules, staff roles, and fax adapters are separated into local configuration so deployments can be customized per clinic without leaking clinic data into shared docs.

---

## Documentation

| Document | Summary |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | High-level system architecture, component boundaries, and adapter design |
| [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md) | Local-only PHI handling, safety gates, vault encryption, and audit logging |
| [LICENSE](LICENSE) | Proprietary license notice (All Rights Reserved) |

---

## Status

Active development — **v0.35.10** (private codebase).
