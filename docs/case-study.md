# Portfolio pack — n8n AI Error Debugger

> Own demo project (not client work). Results from the 18 Dec 2026 test run — see `tests/RESULTS.md`.

## 1. Case study

### AI that finds the real cause of a failed n8n workflow — not just the error line

**The problem**
When an n8n workflow fails, the error points at the node that crashed, not the one that caused it. "Cannot read properties of null" or "server is offline" sends you digging through executions while the client waits, and some failures never raise an error at all.

**What I built**
An error workflow that runs whenever any workflow fails: n8n API (failed run data + workflow settings) → redact secrets → AI on Groq (`gpt-oss-120b`) with a tested 6-layer prompt → validated JSON → Google Sheets incident log with cause, evidence, fix steps, confidence and severity. If the AI answer is unreadable or the data is missing, it falls back to "needs human" instead of guessing. Alerts can also go to WhatsApp, SMS or email.

**The result**
In 9 tests on n8n 2.20.8, the AI found **both planted crash bugs with high confidence and exact evidence**: a field mapped from `e_mail` when the payload sent `email` (the crash showed up in the next node), and a 3-second timeout against a 6-second API — where n8n itself said "server offline". Each diagnosis was in the sheet before the next test ran. A prompt-injection payload was ignored.

## 2. Cover-image layout

- **Sizes:** 1600×1200 (Upwork/Fiverr), 1200×627 (LinkedIn) — see `docs/images/cover*.png`
- **Background:** navy #0F172A; orange #FF6D5A accents; white text
- **Headline:** "AI finds why your n8n workflow broke"
- **Subheadline:** "n8n • Groq AI • Google Sheets"
- **Visual:** 5 boxes — Workflow fails → Run data → AI diagnosis → Fix steps → Log + alert
- **Badge:** "2/2 bugs found, high confidence"

## 3. GitHub README

See the repository `README.md`.

## 4. LinkedIn launch post

```text
"Cannot read properties of null." n8n told me which node crashed. It didn't tell me why.

So I built an AI debugger for n8n.

When any workflow fails, it pulls the failed run's data and the workflow's settings, hides any keys, and asks an AI model on Groq for the root cause and the fix. The answer lands in a Google Sheet: cause, evidence, fix steps, confidence.

I tested it on a workflow with planted bugs:
→ It traced a crash back to the previous node: a field mapped as "e_mail" when the form sent "email".
→ It spotted a 3-second timeout on an API that takes 6 seconds, where n8n's own message said "server offline".

What it can't see: a lead silently dropped by a branch that goes nowhere. That needs validation and a run log, not AI.

If your automations break and you find out from your customers, message me.

#n8n #automation #AI #nocode #Kenya
```

## 5. Loom script (90 seconds)

| Time | Say | Show |
| --- | --- | --- |
| 0:00–0:10 | "When an n8n workflow fails, the error tells you where it crashed — not why. I built an AI that finds the why." | Cover image |
| 0:10–0:25 | "Here's a lead workflow with three planted bugs." | BROKEN canvas |
| 0:25–0:45 | "I send a normal lead. It crashes in Score lead… and seconds later the AI says the real bug is in the node before: email is mapped from e_mail." | Terminal curl → Incidents row B1 (cause + evidence) |
| 0:45–1:00 | "A slow API: n8n says 'server offline'. The AI says: 3-second timeout, 6-second API, add retries." | Incidents row B2 |
| 1:00–1:15 | "The third bug never errors — warm leads vanish. No AI can see that, so the fixed version validates input and logs every path." | FIXED canvas → Run log rows |
| 1:15–1:30 | "Diagnoses go to a sheet, or straight to your WhatsApp. Want this on your automations? Message me." | AI debugger canvas, links |
