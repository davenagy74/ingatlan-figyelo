# Real Estate Monitoring

Python automation prototype that collects property listings from five Hungarian real-estate portals, filters records, tracks previously seen listings and supports Telegram notifications.

## Technologies
Python, Requests, Beautiful Soup, Playwright, python-dotenv, CSV/JSON and GitHub Actions.

## Structure
- `jofogas_figyelo.py`: collection, filtering, fingerprints and notifications.
- `requirements.txt`: dependencies.
- `adatbazis.csv` and `lathato.json`: persisted listing and tracking data.
- `.github/`: automation configuration.

## Setup
Use Python 3 in a virtual environment and install dependencies:

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python -m playwright install chromium
```

Read the script and configure local environment variables `TELEGRAM_TOKEN` and `TELEGRAM_CHAT_ID` only if notifications are intended. Never commit credentials. Running `python jofogas_figyelo.py` performs external requests and can send notifications and modify tracking files; use a disposable copy for testing.

## Limitations
External page layouts and availability can change. Respect website terms, access restrictions, rate limits and data protection requirements. This is a portfolio automation prototype, not a guaranteed listing service.

[Portfolio case study](https://statikepkft.davenagy74.workers.dev/szoftverfejlesztes/ingatlanfigyelo/)
