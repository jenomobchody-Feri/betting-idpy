# Sportsbook payout check (ID reader Python, Python)

Confirms the account holder before paying out winnings. This repo is the ID reader Python version (Python).

A selfie is matched to the registration photo whenever a payout crosses the review limit.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Going further

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

If the scores look strange, the SDK docs are the place to start.
