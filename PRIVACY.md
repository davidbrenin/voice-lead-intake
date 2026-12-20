# Privacy & Data Handling — Voice-to-Lead Intake (Dental Clinic)

This document explains what data the demo processes, where it goes, who receives it, and what must change before it could be used with real patient information.

> **Demo disclaimer:** This repository uses fictional test data only (e.g., “Sarah Jones”, “555-0147”, “David”). Do **not** upload or record real patient information in the demo environment.

---

## 1. What Data Is Collected

When a caller records a voicemail in the browser or uploads an audio file:

| Data | Source | Notes |
|---|---|---|
| Audio recording (base64 in JSON) | Browser recorder / uploaded file | Temporary; used for transcription |
| Transcript | Groq Whisper | Full spoken text |
| Structured lead fields | Groq `gpt-oss-120b` extraction | `name`, `phone`, `issue`, `urgency`, `preferred_time`, `missing_fields`, `summary` |
| Metadata | n8n / frontend | Timestamp, MIME type, filename |

This can include **sensitive personal and health-related information** (names, phone numbers, dental complaints, transcripts).

---

## 2. Data Flow & Third Parties

```text
Browser (Vercel static site)
  │  audioBase64 + metadata over HTTPS
  ▼
Cloudflare Tunnel
  │  forwards to local n8n webhook
  ▼
n8n (self-hosted)
  ├─ validates audio
  ├─ sends audio to Groq Whisper for transcription
  ├─ sends transcript to Groq gpt-oss-120b for structured extraction
  ├─ writes useful leads to Google Sheets
  ├─ sends emergency alerts to Discord Webhook
  └─ returns JSON response to the browser
```

### Third-party services

| Service | Purpose | Data exposed |
|---|---|---|
| **Groq** | Whisper transcription + LLM extraction | Audio, transcript, prompt text |
| **Google Sheets** | Intake log (`Dental Clinic Voice Leads`) | Name, phone, issue, urgency, preferred time, missing fields, summary, transcript |
| **Discord** | Emergency alerts | Caller name, phone, issue, preferred time, summary, missing fields, transcript |
| **Vercel** | Static frontend hosting | No audio stored server-side by the app; requests go directly from browser to tunnel |
| **Cloudflare Tunnel** | Exposes local n8n over HTTPS | Transient network transport only |
| **n8n (local Docker)** | Orchestration & execution logs | Workflow execution metadata (and request payloads in local execution history) |

---

## 3. Demo vs. Production Boundaries

### In this demo
- Uses **fictional callers and recordings**.
- Google Sheet and Discord channel are owned by the developer / demo account.
- n8n runs locally on a laptop via Docker + `trycloudflare.com`.
- Webhook CORS is set to `*` for convenience.
- Local n8n execution history may temporarily retain request payloads.

### For a real clinic deployment (required before handling real patients)
1. **Ownership & Access Control**
   - Google Sheet must live in the **clinic’s Google Workspace**, restricted to authorized staff.
   - Discord alerts should go to a **private clinic-owned server/channel**, not a personal account.
   - n8n must be hosted on clinic-approved infrastructure (VPS / n8n Cloud / on-prem), with authentication and role-based access.

2. **Retention**
   - Define how long recordings, transcripts, Sheet rows, and Discord messages are kept (e.g., 30/60/90 days).
   - Automate deletion/archiving and avoid keeping raw audio longer than necessary (e.g., delete audio after transcription if not required).
   - Configure n8n execution data retention (`EXECUTIONS_DATA_PRUNE=true`) so sensitive payloads don’t sit indefinitely in local logs.

3. **Storage & Transport Security**
   - Restrict webhook CORS to the clinic’s exact domain (not `*`).
   - Keep API keys in n8n credentials / environment variables; never commit them to the repo.
   - Use HTTPS everywhere and protect the tunnel/server with access controls.
   - Consider encryption at rest for stored transcripts where required.

4. **Compliance**
   - **HIPAA (US):** A dental clinic handling patient data typically requires a HIPAA-compliant architecture and Business Associate Agreements (BAAs) with vendors such as Google Workspace, Groq, Discord, and hosting providers. Standard consumer tiers are not automatically HIPAA-compliant.
   - **GDPR (EU) / local laws:** Identify lawful basis, data subject rights, processor agreements, and data residency requirements.
   - This repository is **not** legal advice and is not certified compliant; a production clinic must perform its own compliance review.

5. **Vendor Review**
   - Confirm each third party’s data retention, training opt-out / zero-retention options, and processing agreements before sending real patient audio or transcripts.
   - Prefer clinic-controlled or HIPAA-eligible services where required.

---

## 4. Security Controls Already Implemented in the Demo
- Audio validation before Whisper (MIME allow-list, size limits).
- Pre-LLM transcript gate to avoid unnecessary processing of greetings/short audio.
- Prompt-injection awareness: transcripts are treated as untrusted data in the extraction prompt.
- Deterministic `missing_fields` reconciliation and malformed-output routing.
- Error branches so logging/notification failures do not silently break the intake response.
- No auto-booking or automatic replies to patients.

---

## 5. Practical Rule for This Repository
- **Never commit real audio, transcripts, phone numbers, or patient data.**
- Use only fictional recordings and placeholder values in screenshots, tests, and demo videos.
- If sharing a live demo link publicly, expect submissions to be processed by Groq, logged to the demo Google Sheet, and (for emergencies) posted to the demo Discord channel — label the demo accordingly.