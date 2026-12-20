# Voice-to-Lead Intake — Dental Clinic

A voice-first lead intake pipeline that turns messy clinic voicemails into structured lead records, logs them for the team, and escalates emergencies in real time.

## The Problem
Dental clinics miss calls when staff are busy, and written forms aren’t convenient for patients in pain. Staff end up listening to voicemails, manually writing down names and numbers, and still having to decide what is urgent.

## The Solution
A browser-based voice recorder posts a short voicemail to an n8n webhook. The pipeline:

1. Validates the audio before calling any paid API.
2. Transcribes it with Groq Whisper.
3. Filters out pure greetings and unusable short recordings before spending 120B-model credits.
4. Extracts a strict structured lead with Groq `openai/gpt-oss-120b`, including an `appointment_requested` flag.
5. Deterministically reconciles `missing_fields` — `name`, `phone`, `issue` are always required; `preferred_time` is only required when `appointment_requested` is true.
6. Routes malformed AI output to its own manual-review response (never into the lead log).
7. Logs useful leads to Google Sheets with error handling.
8. Sends a Discord alert only for `Emergency` cases, with error handling so a failed notification never hangs the response.
9. Returns structured JSON to the frontend.

**Human-in-the-loop:** the system never books an appointment or auto-replies to the patient. It produces an intake record for staff to review and follow up.

---

## Architecture

```text
Browser recorder (Vercel)
  └─ POST /webhook/voice-lead { audioBase64, mimeType, fileName }
        ↓
Validate Audio (JS)
  ├─ invalid → Invalid Audio Response → Respond
  └─ valid   → Groq Whisper (whisper-large-v3-turbo)
                  ├─ error → Whisper Error Response → Respond
                  └─ success → Check Transcript
                                 ├─ pure greeting / under 5 words → Ignored Response → Respond
                                 └─ meaningful → Groq gpt-oss-120b (reasoning_effort: low)
                                                   ├─ error → Extract Error Response → Respond
                                                   └─ success → Parse Lead (missing_fields reconciliation)
                                                                  → Is Malformed?
                                                                     ├─ yes → Malformed Response → Respond
                                                                     └─ no  → Is Useful Lead?
                                                                                ├─ no  → No Operation → Spam Response → Respond
                                                                                └─ yes → Google Sheets (Log Lead)
                                                                                           ├─ error → Prepare Response (with error note)
                                                                                           └─ success → Prepare Response
                                                                                                         → Is Emergency?
                                                                                                            ├─ yes → Discord Alert
                                                                                                            │          ├─ error → Return Response (with error note)
                                                                                                            │          └─ success → Return Response
                                                                                                            │          → Respond
                                                                                                            └─ no → Respond
```

---

## Tech Stack
- **n8n** — webhook orchestration & error routing
- **Groq Whisper** (`whisper-large-v3-turbo`) — speech-to-text
- **Groq `openai/gpt-oss-120b`** — structured intake extraction (`reasoning_effort: low`, `max_completion_tokens: 300`)
- **Google Sheets** — intake log (`Dental Clinic Voice Leads`)
- **Discord Webhooks** — emergency alert channel
- **Vercel** — static recorder frontend
- **Cloudflare Tunnel** — HTTPS tunnel to local n8n for the demo
- **DeepSeek** — Chief Technology Officer / AI pair-programming architect (system design, prompt engineering, debugging, QA review)

---

## API Contract

### Request
```http
POST /webhook/voice-lead
Content-Type: application/json

{
  "audioBase64": "<base64-encoded audio>",
  "mimeType": "audio/webm",
  "fileName": "voicemail.webm"
}
```

Allowed MIME types: `audio/webm`, `audio/ogg`, `audio/mp4`, `audio/mpeg`, `audio/wav`, `audio/x-m4a`, `audio/m4a`, `audio/mp3`, `audio/flac`.  
Size limits: minimum 200 bytes, maximum 20 MB (enforced by both frontend and backend).

### Response — Normal (booking with time)
```json
{
  "transcript": "Hi, this is Sarah Jones calling about a chipped front tooth. I'd like to book an appointment Thursday morning. My number is 555-0147.",
  "lead": {
    "name": "Sarah Jones",
    "phone": "555-0147",
    "issue": "chipped front tooth",
    "urgency": "Normal",
    "preferred_time": "Thursday morning",
    "appointment_requested": true,
    "missing_fields": [],
    "summary": "Caller Sarah Jones wants a Thursday morning appointment for a chipped front tooth."
  },
  "routing": "normal",
  "error": null
}
```

### Response — Normal (question, no appointment intent)
```json
{
  "transcript": "Hi, what are your Saturday hours?",
  "lead": {
    "name": null,
    "phone": null,
    "issue": "asking about Saturday hours",
    "urgency": "Normal",
    "preferred_time": null,
    "appointment_requested": false,
    "missing_fields": ["name", "phone"],
    "summary": "Caller asked about Saturday opening hours."
  },
  "routing": "normal",
  "error": null
}
```

Note: `preferred_time` is **not** in `missing_fields` because the caller did not request an appointment.

### Response — Emergency
```json
{
  "transcript": "Hi, I'm David. I have a broken tooth and it's heavily bleeding. I need help.",
  "lead": {
    "name": "David",
    "phone": null,
    "issue": "broken tooth with heavy bleeding",
    "urgency": "Emergency",
    "preferred_time": null,
    "appointment_requested": false,
    "missing_fields": ["phone"],
    "summary": "Caller David reports a broken tooth with heavy bleeding and needs immediate help."
  },
  "routing": "emergency",
  "error": null
}
```

### Response — Ignored greeting / under 5 words
```json
{
  "transcript": "Hello",
  "lead": null,
  "routing": "ignored",
  "error": "Voicemail was too short or didn’t contain enough information."
}
```

### Response — Spam / unusable
```json
{
  "transcript": "...",
  "lead": { "...": "..." },
  "routing": "spam",
  "error": "Voicemail was classified as spam or contained no usable lead info."
}
```

### Response — Invalid audio
```json
{
  "transcript": null,
  "lead": null,
  "routing": "invalid_input",
  "error": "Audio recording is too short or empty."
}
```

### Response — Malformed AI output
```json
{
  "transcript": "...",
  "lead": null,
  "routing": "error",
  "error": "AI returned malformed output. Please review the transcript manually."
}
```

### Response — Transcription failure
```json
{
  "transcript": null,
  "lead": null,
  "routing": "error",
  "error": "Transcription failed. Please try again or call the clinic."
}
```

### Response — Sheets failure (lead still returned)
```json
{
  "transcript": "...",
  "lead": { "...": "..." },
  "routing": "emergency",
  "error": "Lead was extracted but could not be saved to Google Sheets. Please log it manually."
}
```

### Response — Discord failure (emergency, alert not sent)
```json
{
  "transcript": "...",
  "lead": { "...": "..." },
  "routing": "emergency",
  "error": "Emergency alert failed to send to Discord. Please notify staff manually."
}
```

---

## Guardrails & Cost Controls
- **Audio validation before Whisper:** checks base64 presence, MIME allow-list, decoded byte size (min 200 bytes, max 20 MB).
- **Pre-LLM transcript gate:** `Check Transcript` ignores pure greetings and transcripts under 5 words — no 120B extraction call, no Google Sheet row, no Discord alert.
- **Conditional `preferred_time`:** required only when `appointment_requested` is true. Questions, complaints, and emergencies do not produce false `preferred_time` warnings.
- **Deterministic missing-field reconciliation:** `Parse Lead` forces any `null`/empty required field (`name`, `phone`, `issue`, plus `preferred_time` only when `appointment_requested` is true) into `missing_fields` and removes false positives.
- **Malformed-output routing:** invalid JSON or missing `urgency` is flagged `isMalformed` and routed to `Malformed Response` — never logged to Sheets, never sent to Discord, never shown as a valid lead.
- **Post-extraction gate:** `Spam` or all four required fields missing routes to `No Operation` → `Spam Response` (no Sheet, no Discord).
- **Emergency-only alerting:** Discord fires only when `lead.urgency === "Emergency"`.
- **Sheets/Discord error handling:** both nodes have error branches; a failed log or alert never hangs the webhook response — the frontend still receives the lead with an error note.
- **No auto-booking:** extraction only; staff follow up manually.
- **Prompt-injection resistance:** transcript is treated as untrusted data and explicitly labelled as such in the extraction prompt.
- **Graceful error responses:** invalid audio, Whisper failure, extraction failure, malformed output, Sheets failure, and Discord failure all return structured JSON instead of a hanging webhook.

---

## Security & Privacy
See [`PRIVACY.md`](./PRIVACY.md) for the full data-flow document. Summary:

- **Demo uses fictional data only** (e.g., “Sarah Jones”, “555-0147”, “David”). Do not record real patient information in the demo environment.
- **Third parties receiving data in the demo:** Groq (audio + transcript), Google Sheets (structured lead), Discord (emergency alerts). Vercel serves static files only; Cloudflare Tunnel is transit.
- **Before any real dental clinic deployment:** use clinic-owned Google Workspace + private Discord server, restrict webhook CORS to the clinic domain, define retention and deletion rules, host n8n on clinic-approved infrastructure, and complete HIPAA/GDPR/local compliance review. This repository is not certified compliant and is not legal advice.

---

## Setup Runbook

1. Create a Google Sheet named **Dental Clinic Voice Leads** with columns:
   `Timestamp | Caller Name | Phone | Issue | Urgency | Preferred Time | Missing Fields | Summary | Transcript`
2. Create a Discord channel webhook for emergency alerts.
3. Create a Groq API key and configure Header Auth (`Authorization: Bearer gsk_...`).
4. Start n8n in Docker and import `workflows/voice-to-lead.json`.
5. Attach credentials:
   - Header Auth → `Transcribe Audio`, `Extract Lead`
   - Google Sheets → `Log Lead`
   - Discord Webhook → `Emergency Alert`
6. In **Voice Webhook → Options → Allowed Origins**, use `*` for demo or your Vercel domain.
7. Publish the workflow.
8. Start Cloudflare tunnel:
   ```powershell
   cloudflared tunnel --url http://localhost:5678
   ```
9. Update `WEBHOOK_URL` in `website/index.html` to the current tunnel URL + `/webhook/voice-lead`.
10. Push to GitHub, deploy on Vercel with **Root Directory = `website`**.
11. Test recording + upload in browser; confirm response cards, Google Sheet row, and Discord emergency alert.
12. Review `PRIVACY.md` before handling any real patient data.

---

## Example PowerShell Test (single line)

Before running the test, make sure a short test voicemail exists at:

```text
C:\n8n-files\test-lead.m4a
```

This is the host folder mounted into the n8n Docker container as `/home/node/.n8n-files`. If you don’t have a file there, record ~10 seconds of audio with Windows Voice Recorder and save it as `test-lead.m4a` in `C:\n8n-files\`.

Then run:

```powershell
$b64=[Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\n8n-files\test-lead.m4a")); $body=@{audioBase64=$b64;mimeType="audio/mp4";fileName="test-lead.m4a"}|ConvertTo-Json -Compress; Invoke-RestMethod -Uri "http://localhost:5678/webhook/voice-lead" -Method Post -ContentType "application/json" -Body $body | ConvertTo-Json -Depth 5
```

If you use a different audio file (`.wav`, `.mp3`, `.webm`), update both the file path in the command and the `mimeType` value to match (e.g. `audio/wav`, `audio/mpeg`, `audio/webm`).

---

## Grounding & Validation Tests
See `TESTING.md` for the full matrix covering normal, emergency, greeting/ignored, spam, invalid audio, malformed AI output, and failure fallbacks.

## Known Limitations
- Uses Groq Whisper + `gpt-oss-120b` over cloud API; audio leaves the local machine during transcription and extraction.
- `trycloudflare.com` URLs rotate on tunnel restart; update `WEBHOOK_URL` and redeploy Vercel when the tunnel changes.
- n8n runs locally for this demo; production requires a VPS or n8n Cloud for 24/7 uptime.
- Extraction only — no calendar booking or patient auto-reply.
- `Check Transcript` uses a simple word-count + greeting regex; unusual short-but-real calls may need threshold tuning.
- `appointment_requested` is inferred by the LLM; ambiguous voicemails may be classified either way. Staff should still review the transcript before scheduling.
- Demo webhook CORS is `*`; restrict to the exact domain in production.