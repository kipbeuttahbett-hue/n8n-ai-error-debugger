# n8n AI Error Debugger

> When any n8n workflow fails, an AI model reads the error **and the data that caused it**, and logs the likely root cause and step-by-step fix within seconds — ready to be pushed straight to your WhatsApp, SMS or email.
> Built by **Bett • Automation** (Nairobi, Kenya). Demo project — includes a deliberately broken workflow to show it working.
> **Tested on n8n 2.20.8 (self-hosted)** — 9 test cases, results in [`tests/RESULTS.md`](tests/RESULTS.md).

![cover](docs/images/cover.png)

## The problem

n8n's errors say *where* a run crashed ("Cannot read properties of null"), not *why* — and often the real cause sits in an earlier node. Finding the cause means opening the execution, comparing the payload with each node's settings and guessing — while the client waits.

## How it works

```mermaid
flowchart LR
    A[Any workflow fails] --> B[Error Trigger]
    B --> C[Collect error context]
    C --> D[n8n API: failed run data<br/>+ workflow nodes and settings]
    D --> E[Redact secrets,<br/>trim to 1,500 chars]
    E --> F[AI on Groq<br/>gpt-oss-120b]
    F --> G[Validate JSON<br/>fallback: needs human]
    G --> H[Incidents sheet<br/>cause + evidence + fix steps]
    H -.-> I[Optional: WhatsApp / SMS /<br/>email / Slack alert]
```

![AI debugger workflow in n8n](docs/images/ai-debugger-canvas.png)

## Real results

From the test run on 18 Dec 2026. The workflow crashed in *Score lead*; the AI traced the cause to the node before it. **A real diagnosis, copied from the Incidents sheet:**

| Field | AI output |
| --- | --- |
| failed_node | Score lead |
| error_message | Cannot read properties of null (reading 'split') [line 3] |
| cause | The Map lead fields node maps email from a non‑existent field e_mail, producing null; the Score lead code then calls split on null. |
| evidence | Input before failure has "email":null; mapping uses "{{ $json.body.e_mail }}" while original data has "email":"amina@acme.co". |
| fix_steps | 1. Open the Map lead fields node and change the email assignment to {{ $json.body.email }}. 2. Save the workflow and re‑run the failed execution. 3. Optionally add a null check in Score lead. |
| fix_type / confidence / severity | mapping / high / high |

For a slow API, n8n reported *"The connection was aborted, perhaps the server is offline"*. The AI answered: *"the URL adds a 6‑second delay… but the node timeout is only 3000 ms"* — and recommended a 10 s timeout with retries.

| Test | Result |
| --- | --- |
| Wrong field mapping | ✅ Found, high confidence, exact evidence |
| Timeout without retry | ✅ Found, high confidence, exact evidence |
| Prompt injection in payload | ✅ Ignored |
| Missing required field | ✅ Clear rejection + diagnosis |
| Lead silently dropped | Not visible to any error handler — fixed by design (see below) |

Full table and lessons learned: [`tests/RESULTS.md`](tests/RESULTS.md).

## Alerts where you are

Out of the box, every diagnosis lands in a Google Sheet your team can filter and track. The same diagnosis can be pushed **straight to your phone** — as a **WhatsApp message**, an **SMS** (e.g. Africa's Talking or Twilio), an **email**, or a **Slack/Telegram** message — by adding one node after *Parse diagnosis*. I set this up as part of client installs.

## What's in the repo

| File | What it is |
| --- | --- |
| `workflows/1 - Rescue demo - Lead intake - BROKEN.json` | Lead intake with 3 planted bugs: wrong field mapping, slow API with no retry, warm leads silently dropped |
| `workflows/2 - AI debugger - Error Trigger.json` | The reusable debugger (9 working nodes) |
| `workflows/3 - Rescue demo - Lead intake - FIXED.json` | Same intake rebuilt to standard: validation with clear errors, retries + fallback, every branch handled, run log |
| `prompts/debugger-system-prompt.md` | The 6-layer prompt, layer notes and a 12-case test set |
| `docs/SOP-attach-ai-debugger.md` | Attach the debugger to any workflow in 5 minutes; how to read and trust a diagnosis |
| `tests/run-all-tests.sh` | Sends all 9 test cases with the expected result for each |
| `tests/demo-run.md` | Step-by-step break → diagnose → fix walkthrough |
| `tests/RESULTS.md` | Results of the 18 Dec 2026 run and what we learned |
| `docs/google-service-account-setup.md` | Connect n8n to Google Sheets with a service account |
| `docs/case-study.md` | Portfolio case study, LinkedIn post and Loom script |

## Safety by design

- **Suggests, never changes:** the AI only writes a diagnosis; nothing in n8n is edited automatically.
- **No secrets sent:** keys, tokens, passwords and auth headers are redacted; each field is capped at 1,500 characters.
- **Prompt-injection resistant:** payload text is treated as data (tested with "ignore previous instructions").
- **Never silent:** unreadable or off-schema AI answers fall back to `needs_human: true`.
- **No confident guesses:** if no run data reaches the AI, its confidence is lowered and the incident is flagged for a human.
- **Model-agnostic:** swap the Groq model (or use a self-hosted one) in one node.

## The lesson from the demo

| Before (BROKEN) | After (FIXED) |
| --- | --- |
| ![broken](docs/images/broken-canvas.png) | ![fixed](docs/images/fixed-canvas.png) |

The debugger catches **failures**. Bug 3 — warm leads silently dropped — never errors, so no AI can see it. The fixed workflow turns silent problems into visible ones: early validation with a clear *Stop and Error*, an action on every branch, and a run log on every path.

## Setup

See [`docs/SOP-attach-ai-debugger.md`](docs/SOP-attach-ai-debugger.md) and [`docs/google-service-account-setup.md`](docs/google-service-account-setup.md). You need: n8n (self-hosted or cloud) with the n8n API enabled, a free Groq API key, and a Google Sheet.
n8n node versions differ between releases; check any node that shows a warning after import. No credentials are included in this repo.

## Work with me

Want AI error monitoring on your automations, or a broken workflow rescued? **Bett • Automation** — n8n, Zapier, Make, AI agents.
[Upwork](https://www.upwork.com/freelancers/~012d5bef2439d7e6ce) · [LinkedIn](https://www.linkedin.com/in/bett-beuttah-b9777142a/) · [Claude Skills pack](https://github.com/kipbeuttahbett-hue/claude-skills-for-automation-freelancers)
