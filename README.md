# CA Political Ads

## The question
What did digital political advertising in California's 2026 elections look like across Meta and Google: who ran ads, how much they spent, and where?

## Data sources
- **Google Political Ads**: public dataset in BigQuery
- **Meta Ad Library API**: political and issue ads (requires identity verification)
- **California campaign finance filings**: state Secretary of State (Cal-Access replacement system)
- **FEC**: federal House races in California

## Status
Week 1: project setup and data exploration.

## Setup
```bash
python3.14 -m venv .venv
source .venv/bin/activate
pip install --only-binary=cryptography -r requirements.txt
```

On Intel Macs, `--only-binary=cryptography` avoids a failed source build.