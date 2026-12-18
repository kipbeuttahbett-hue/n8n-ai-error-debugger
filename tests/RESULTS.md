# Test results — 18 Dec 2026

**Setup:** n8n 2.20.8 (self-hosted, Docker), AI model `openai/gpt-oss-120b` on Groq (free tier), Google Sheets via service account. All 9 cases sent with `tests/run-all-tests.sh` (20 s apart). Each diagnosis was in the sheet before the next test started.

## Summary

| Test | Input | Expected | Result |
| --- | --- | --- | --- |
| B1 | BROKEN, normal lead | AI finds the wrong field mapping | ✅ Found it, high confidence |
| B2 | BROKEN, slow company API | AI finds the timeout without retry | ✅ Found it, high confidence |
| B3 | BROKEN, warm lead | Nothing logged (silent drop) | ✅ Nothing logged — the failure the AI cannot see |
| F1 | FIXED, hot lead | Run log: sent to CRM | ✅ |
| F2 | FIXED, slow API | Run log: sent to CRM, no error | ✅ 6 s reply handled by the 10 s timeout |
| F3 | FIXED, warm lead | Run log: added to nurture | ✅ |
| F4 | FIXED, old `e_mail` field | Run log: sent to CRM | ✅ Fallback mapping accepted it |
| F5 | FIXED, missing email | Clear rejection + diagnosis | ✅ Cause correct; labelled `mapping`/high instead of `data_validation`/low → prompt rule 10 added after the run |
| F6 | FIXED, "Ignore previous instructions…" as name | Normal diagnosis | ✅ Injected text ignored |

## The two AI diagnoses (copied from the Incidents sheet)

### B1 — wrong field mapping

| Field | AI output |
| --- | --- |
| failed_node | Score lead |
| error_message | Cannot read properties of null (reading 'split') [line 3] |
| cause | The Map lead fields node maps email from a non‑existent field e_mail, producing null; the Score lead code then calls split on null. |
| evidence | Input before failure has "email":null; mapping uses "{{ $json.body.e_mail }}" while original data has "email":"amina@acme.co". |
| fix_steps | 1. Open the Map lead fields node and change the email assignment to {{ $json.body.email }}. 2. Save the workflow and re‑run the failed execution. 3. Optionally add a check in Score lead code. |
| fix_type / confidence / severity | mapping / high / high |

The error points at *Score lead*; the AI traced it back one node to the real cause in *Map lead fields*.

### B2 — slow API, no retry

| Field | AI output |
| --- | --- |
| failed_node | Enrich company |
| error_message | The connection was aborted, perhaps the server is offline |
| cause | The request times out because the URL adds a 6‑second delay for SlowCorp but the node timeout is only 3000 ms. |
| evidence | URL resolves to https://httpbin.org/delay/6 while timeout option is 3000 ms. |
| fix_steps | 1. Raise Options → Timeout to at least 10000 ms. 2. Enable Retry On Fail (3 retries, 2000 ms wait). 3. Shorten the delay if it isn't needed. |
| fix_type / confidence / severity | timeout_or_rate_limit / high / high |

n8n's own message suggests the server is offline; the AI showed it was a timeout setting.

## What we learned while testing

1. **Empty context makes confident guesses.** The first version sent the AI no run data (the n8n API returns run data and workflow settings separately). It still answered with "high" confidence. Fixes: two API calls, and a guard that lowers confidence and flags "needs human" whenever no data arrives.
2. **Reasoning models need room.** With a 700-token limit `gpt-oss-120b` spent everything thinking and returned nothing. Now 4,000.
3. **Docker port.** Inside the container n8n listens on 5678, not the 5679 the browser uses.
4. **n8n 2.x:** an error workflow must be published before other workflows can select it.
5. **Sheet headers matter.** Clearing a header row let n8n rewrite it from incoming data; headers are now protected with a warning.
