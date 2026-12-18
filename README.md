# n8n AI Error Debugger

> When any n8n workflow fails, an AI model reads the error **and the data that caused it**, and logs the likely root cause and step-by-step fix within seconds — ready to be pushed straight to your WhatsApp, SMS or email.
> Built by **Bett • Automation** (Nairobi, Kenya). Demo project — includes a deliberately broken workflow to show it working.

## The problem

n8n's default error emails say *what* failed ("Cannot read properties of undefined"), not *why*. Finding the cause means opening the execution, comparing the payload with each node's settings and guessing — while the client waits.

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

**A diagnosis looks like this (one row in the Incidents sheet):**

| Field | Example |
| --- | --- |
| failed_node | Score lead |
| error_message | Cannot read properties of null (reading 'split') |
| cause | 'Map lead fields' reads body.e_mail but the webhook sends 'email', so email is empty. |
| evidence | Trigger data has key 'email'; mapping uses 'e_mail'. |
| fix_steps | 1. In 'Map lead fields', change email to {{ $json.body.email }}. 2. Add an IF 'Has a valid email?' that routes missing emails to a Stop and Error node. |
| fix_type / confidence / severity | mapping / high / high |
| needs_human | no |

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
| `tests/demo-run.md` | Break → diagnose → fix script with curl payloads |

## Safety by design

- **Suggests, never changes:** the AI only writes a diagnosis; nothing in n8n is edited automatically.
- **No secrets sent:** keys, tokens, passwords and auth headers are redacted; each field is capped at 1,500 characters.
- **Prompt-injection resistant:** payload text is treated as data (tested with "ignore previous instructions").
- **Never silent:** unreadable or off-schema AI answers fall back to `needs_human: true`.
- **Model-agnostic:** swap the Groq model (or use a self-hosted one) in one node.

## The lesson from the demo

The debugger catches **failures**. Bug 3 — warm leads silently dropped — never errors, so no AI can see it. The fixed workflow turns silent problems into visible ones: early validation with a clear *Stop and Error*, an action on every branch, and a run log on every path.

## Setup

See [`docs/SOP-attach-ai-debugger.md`](docs/SOP-attach-ai-debugger.md) and [`docs/google-service-account-setup.md`](docs/google-service-account-setup.md). You need: n8n (self-hosted or cloud) with the n8n API enabled, a free Groq API key, and a Google Sheet.
n8n node versions differ between releases; check any node that shows a warning after import. No credentials are included in this repo.

## Work with me

Want AI error monitoring on your automations, or a broken workflow rescued? **Bett • Automation** — n8n, Zapier, Make, AI agents.
[Upwork](https://www.upwork.com/freelancers/~012d5bef2439d7e6ce) · [LinkedIn](https://www.linkedin.com/in/bett-beuttah-b9777142a/) · [Claude Skills pack](https://github.com/kipbeuttahbett-hue/claude-skills-for-automation-freelancers)
