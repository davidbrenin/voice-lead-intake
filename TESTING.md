# Voice-to-Lead — Test Matrix

Pipeline: Vercel recorder → n8n `/webhook/voice-lead` → Groq Whisper → transcript gate → Groq `gpt-oss-120b` extraction → missing-fields failsafe → Google Sheets / Discord / Respond.

| # | Input Scenario | Expected Routing | Expected Behavior | Result |
|---|---|---|---|---|
| 1 | Normal voicemail: name, phone, chipped tooth, Thursday morning | `normal` | `missing_fields: []`; Google Sheet row added; no Discord alert; structured response returned | ✅ Passed |
| 2 | Emergency voicemail: broken tooth, heavy bleeding, no phone/time | `emergency` | `urgency: Emergency`; `missing_fields` includes `phone`, `preferred_time`; Sheet row added; Discord alert fires; response returned | ✅ Passed |
| 3 | Short greeting: “Hello” | `ignored` | Stops after `Check Transcript`; does **not** call `Extract Lead`; no Sheet row; no Discord; returns `routing: ignored` | ✅ Passed |
| 4 | Spam / sales pitch or all four required fields missing | `spam` | `Is Useful Lead` routes to `No Operation` → `Spam Response`; no Sheet row; no Discord; returns `routing: spam` | ✅ Passed |
| 5 | Invalid audio: empty base64 / unsupported MIME / under 200 bytes | `invalid_input` | `Validate Audio` rejects before Whisper; returns friendly error JSON | ✅ Passed |
| 6 | Whisper API failure | `error` | Red error output → `Whisper Error Response` → Respond; no hang | ✅ Passed |
| 7 | Extraction API failure | `error` | Red error output → `Extract Error Response` → Respond; transcript preserved if available | ✅ Passed |
| 8 | Null required field returned by LLM (e.g. `phone: null`) | varies | `Parse Lead` deterministically adds `phone` to `missing_fields` even if the model forgot | ✅ Passed |
| 9 | Provided field mistakenly marked missing by LLM | varies | `Parse Lead` removes provided field from `missing_fields` | ✅ Passed |

## Notes
- Tested through both PowerShell webhook POST and the Vercel frontend recorder/upload.
- Frontend displays routing badge, transcript, lead fields, missing fields, summary, and friendly error banners.
- Every branch ends in `Respond to Webhook` so the browser does not hang waiting for a response.