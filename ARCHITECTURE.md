# Architecture Overview

Charm Assist splits work between a lightweight **Chrome extension** (UI and browser-tab integration) and a **localhost Python FastAPI helper** (AI inference, OCR, PDF processing, and encrypted local storage).

```text
+------------------------------------------------------------------+
| Chrome Browser (Side Panel Extension)                            |
|                                                                  |
|  - Visit Scribe UI (recording, live transcript, draft review)    |
|  - Work Queue UI (tasks, documents, refills, referrals, imaging) |
|  - Fax Hub (incoming triage, packet builder, sent archive)       |
|  - Full-Tab PDF Viewer & Filler                                  |
|  - EHR & Fax Tab Adapters (read/stage only; user clicks Save/Send)|
+-------------------------------+----------------------------------+
                                |
                                | HTTP over 127.0.0.1:8765
                                | (per-machine token + extension origin)
                                v
+------------------------------------------------------------------+
| Local Helper Service (Python / FastAPI)                          |
|                                                                  |
|  - Modular feature routes (scribe, docs, refills, referrals,     |
|    imaging, letters, labs, fax packet/triage, pdf, templates)    |
|  - Speech-to-text: local Whisper inference                       |
|  - Structured drafting & triage: local Ollama LLM (schema mode)  |
|  - OCR & PDF engine: local vision OCR + PDF render/flatten/check |
|  - Clinic & Routing Config: zero-PHI local JSON configuration    |
|  - Encrypted Local Vault: visits, audio, signed drafts, audit log|
+------------------------------------------------------------------+
```

---

## Component Boundaries

| Layer | Responsibility |
|---|---|
| **Side Panel UI** | Renders workflow cards, status badges, confirmation gates, and user settings. Keeps sensitive state in memory and never persists PHI in extension sync storage. |
| **Tab Adapters** | Isolate browser interactions for EHR and fax web apps behind narrow command allow-lists. Reads fetch structured data; writes stage fields inside visible UI forms for human review. |
| **Local Helper API** | Binds exclusively to `127.0.0.1`. Validates a per-install shared token and Chrome extension `Origin` header on every request. |
| **Feature Route Modules** | Each workflow lives in an isolated router module sharing only core utilities (vault access, model lock, audit logging, config paths) to keep maintenance safe and predictable. |
| **Local AI Pipeline** | Runs one transcription or structured-generation task at a time via a mutex to keep local memory usage bounded. Uses strict JSON schemas where supported to reduce format drift. |
| **Encrypted Vault** | Stores visit transcripts, temporary audio (short retention), staged refill/fax PDFs (short retention), provider signature images, and append-only audit logs inside an AES-256 encrypted local volume. |
| **Portable Config** | Stores clinic metadata, provider signing policies, role-based fax routing labels, and blank zero-PHI form templates separately from source code. |

---

## Key Data Flows

### 1. Visit Scribe
1. User explicitly starts recording inside the side panel.
2. Audio chunks stream to the local vault over `127.0.0.1` and are transcribed in background slices.
3. On stop, the local language model produces a structured draft (SOAP sections, diagnoses, medications, instructions).
4. Clinician edits, verifies, and stages selected sections into the open encounter. The clinician manually saves and signs inside the EHR.

### 2. Outbound Fax Packet
1. Helper merges selected PDFs (and optional cover sheet) in local memory or the encrypted vault.
2. Pre-fax packet gate runs deterministic checks: valid 10-digit recipient fax, non-empty PDF, blank/near-empty/garbled page detection, low-text OCR warnings, and optional workflow completeness checks.
3. User checks the visual review confirmation before staging the PDF into the configured fax adapter.
4. The user manually clicks **Send** in the fax service.

### 3. Incoming Fax Triage
1. Extension reads the fax inbox metadata from the authenticated browser tab.
2. On user click, PDFs are fetched locally and passed to the helper for OCR and classification.
3. Helper suggests a standardized filename, document category, and generic role/reviewer target.
4. Staff confirms patient match against the open chart (fail-closed on name or DOB mismatch) and explicitly clicks to upload, route, move, or delete.
