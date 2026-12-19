# Security & Privacy Design

Charm Assist is engineered for clinical environments where protecting patient privacy and preventing accidental automated actions are non-negotiable.

---

## 1. Local-Only Processing
- **No Cloud AI:** Speech-to-text, structured note drafting, OCR, and fax classification run entirely on the local workstation.
- **Loopback Binding Only:** The helper API binds to `127.0.0.1:8765` and is never exposed to the local network or public internet.
- **Request Authentication:** Requests require a locally generated per-machine token and a Chrome extension `Origin` header.
- **Encrypted Storage:** Visit artifacts, temporary audio, staged documents, and signature assets reside inside an AES-256 encrypted local vault volume.
- **No Cloud-Sync Vaults:** On desktop platforms without mounted disk images, the helper refuses vault paths located inside consumer cloud-sync folders.

---

## 2. Human-in-the-Loop Controls
Every consequential action requires explicit user review and a click:
- Encounter notes are drafted for review and staged as unsigned drafts — the clinician saves and signs.
- Outbound faxes are staged into the fax adapter — staff reviews the packet and clicks **Send**.
- Document uploads, routing, inbox moves, and deletions require explicit confirmation prompts (two-click confirm for destructive actions).
- Suggested diagnoses or coding reminders are surfaced for clinician approval and are never auto-added or auto-signed.

---

## 3. Deterministic Safety Guards
Critical protections are enforced directly in application code rather than relying solely on AI prompts:
- **Fail-Closed Patient Matching:** Before uploading or extracting data, chart identity (name and DOB where available) is verified against the source document. Mismatches and ambiguities stop the action.
- **Controlled-Substance Signing Policy:** Providers configured with ink-only signing rules — and all DEA Schedule II–V prescriptions — cannot have saved digital signature images applied automatically. Schedule II refills are hard-blocked.
- **Pre-Fax Page-Quality Gate:** Outbound packets are checked for invalid fax numbers, corrupt/0-page PDFs, blank pages, near-empty pages, and garbled font-mapped text before fax staging is enabled.
- **In-Memory Staging for PDF Viewing:** Opened documents and patient context passed between tabs are held in short-TTL RAM storage with strict size and item limits.

---

## 4. Audit Logging & Hygiene
- **Hash-Chained Logs:** Actions that modify EHR or fax state and every saved-signature application are appended to local audit logs in the encrypted vault, stamped with the configured operator name.
- **Zero-PHI Configuration & Telemetry:** Clinic configuration exports, blank form templates, and local feature-usage counters exclude patient identifiers, API keys, and signatures.
- **Automated Repository Checks:** Pre-commit guards scan tracked files to block accidental patient identifiers, real dates of birth, or sensitive credentials from entering version control.
- **Public Documentation Separation:** This public repository contains documentation only and is published through a fail-closed scrub script from an isolated single-commit history.
