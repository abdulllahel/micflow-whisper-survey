# MicFlow Whisper survey

A multi-step survey for MicFlow Whisper, a free alternative to paid dictation apps.
Single static `index.html`, no build step.

## Bot and low-quality-response protections
Standard survey-research safeguards (layered, not a single check):
- 5 captcha types, one near the start and one right before the review/submit step
- hidden honeypot field
- two attention checks (a ratings-grid row and an instructed answer)
- completion-time (speeder) check and per-step timings
- straight-lining check on the ratings grid
- cross-question consistency check
- open-text sanity checks (duplicate, too short, gibberish)
- soft one-response-per-device guard

Responses are scored and flagged (`quality.score`, `quality.flags`, `quality.needs_review` in the payload), not silently dropped.
These checks run in the browser, so for real enforcement re-check them on a server.

## Receiving responses
Set `ENDPOINT` near the top of the script in `index.html` to a form backend that accepts a JSON POST.
Without it, answers stay in the respondent's browser and can be downloaded as JSON.
