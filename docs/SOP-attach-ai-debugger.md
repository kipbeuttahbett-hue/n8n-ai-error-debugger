# SOP — Attach the AI debugger to any n8n workflow (5 minutes)

**Purpose:** every failed run of a client workflow is diagnosed by AI and logged in an Incidents sheet with the likely root cause, evidence and fix steps.
**Owner:** Bett Automation · **Version:** 1.0 · 18 Dec 2026

## One-time setup (per n8n instance)

1. **Import** `2 - AI debugger - Error Trigger.json` (⋯ → Import from file).
2. **Credentials** (create with these exact names, or re-select them in each node):
   | Credential | Where to get it |
   | --- | --- |
   | `Groq - Bett` | console.groq.com → API Keys (free tier) |
   | `n8n API - Bett` | n8n → Settings → n8n API → Create API key. Base URL: `http://localhost:5679/api/v1` (or the client's n8n URL + `/api/v1`) |
   | `Google Service Account - Bett` | Google Cloud service account JSON key (see below); share the sheet with the service account email as Editor |
3. **API address:** in *Collect error context*, set `api_base` to the n8n API as n8n itself sees it — `http://localhost:5679/api/v1`, or `http://localhost:5678/api/v1` when n8n runs in Docker. Both *Get failed execution data* and *Get failed workflow* use the `n8n API - Bett` credential.
4. **Sheet ID:** `REPLACE_WITH_SHEET_ID` (already set to the demo sheet; change it for each client).
4. **Sheet tab** `Incidents` with columns: `time, workflow_name, failed_node, error_message, cause, evidence, fix_steps, fix_type, confidence, severity, needs_human, execution_url`.
5. **Clickable links:** set the environment variable `N8N_EDITOR_BASE_URL` (e.g. `http://localhost:5679`) so alerts include a working execution link.
6. **Model:** `openai/gpt-oss-120b` on Groq. If Groq retires it, pick its recommended replacement in the *Groq Chat Model* node — nothing else changes.
7. **Publish** the debugger workflow (n8n 2.x: an error workflow can only be selected once it is published). Do **not** set it as its own error workflow.
8. **Token limit:** keep *Groq Chat Model → Maximum Number of Tokens* at 4000 or more. Reasoning models think before answering; a low limit returns an empty answer on real (larger) incidents.

## Attach to a workflow (each time, ~1 minute)

1. Open the client workflow → **⋯ → Settings → Error workflow** → choose **AI debugger - Error Trigger** → Save.
2. **Activate** the client workflow. Error workflows only fire for active/production executions, never for manual test runs.
3. Force one failure (e.g. send a payload with a missing field, or point an HTTP node at a wrong URL) and confirm a diagnosis row appears in `Incidents`.
4. Undo the forced failure.

## Reading a diagnosis

| Field | Meaning | What you do |
| --- | --- | --- |
| `confidence: high` + `needs_human: false` | Evidence directly shows the cause | Apply the fix, re-run the failed execution |
| `confidence: medium` | Most likely cause | Open the execution link, confirm, then fix |
| `confidence: low` or `needs_human: true` | Missing data, credentials, external account or lost data | Investigate yourself; contact the client if access is needed |
| `severity: critical` | Data lost or customers affected now | Fix within the hour; tell the client |

## Optional: push alerts to the phone

Add one node after **Parse diagnosis**, connected in parallel with **Log incident**:
- **WhatsApp:** HTTP Request to the WhatsApp Cloud API with an approved utility template (cause + first fix step).
- **SMS:** Africa's Talking or Twilio node/HTTP Request — keep to cause + "see Incidents sheet" (160 characters).
- **Email / Slack / Telegram:** the built-in nodes.
Send only when `severity` is critical/high or `needs_human` is true, so the phone isn't flooded.

## Rules before trusting an AI fix

1. **Check the evidence line** against the execution — the AI must quote real field names and values.
2. **Never paste credentials** into a node to "test a fix"; fix credentials only in the Credentials screen.
3. **Re-run, don't re-send:** after fixing, use *Retry* on the failed execution so the original data is processed once.
4. If the same incident repeats 3 times in a day, stop and review the workflow design (missing validation, retries or fallbacks), not just the symptom.

## What the debugger cannot see

The debugger only sees runs that **fail**. A run that "succeeds" but does the wrong thing (a branch that goes nowhere, data mapped to an empty field) is invisible to it. Guard against silent failures with the build standards:
- validate required fields early and raise a clear **Stop and Error** when they're missing;
- give every IF/Switch branch an action;
- write a **run log** row at the end of every path, so missing rows reveal silent drops.

## Escalation

- Client-visible outage or data loss → message the client within 1 hour with what happened and the fix ETA.
- Credential or billing issues on the client's accounts → ask the client; never request passwords in chat.

## Security notes

- Keys, tokens, passwords and authorization headers are redacted before anything is sent to the AI; input is capped at 1,500 characters per field.
- The AI only suggests fixes — it changes nothing in n8n.
- For clients with strict data rules, switch the model to a self-hosted one (e.g. via Ollama) in the *Groq Chat Model* slot.
