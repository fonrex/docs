---
id: "import-assets"
title: "Asset CSV Import Pipeline Guide"
sidebar_label: "Import Assets"
description: "Import instruments and listings from CSV files with import_assets.py"
---

# Asset CSV Import Pipeline Guide

`import_assets.py` loads instruments and their listings from CSV files into the catalogue. It is idempotent: importing a file twice updates the rows instead of duplicating them.

## CSV format

```csv
name,ticker,isin,productType,currency
Airbus SE,AIR.PA,NL0000235190,STOCK,EUR
Apple Inc,AAPL,US0378331005,STOCK,USD
Apple Inc,APC.DE,US0378331005,STOCK,EUR
iShares Core MSCI World UCITS ETF,EUNL.DE,IE00B4L5Y983,ETF,EUR
```

| Column | Rule |
|---|---|
| `name` | Not empty |
| `ticker` | At most 20 characters |
| `isin` | 12 characters, `[A-Z]{2}[A-Z0-9]{10}` |
| `productType` | `STOCK` or `ETF` |
| `currency` | 3 upper-case letters |

Rows are deduplicated on `(isin, ticker, currency)`. The exchange of a listing is deduced from the ticker suffix (`AIR.PA` → `XPAR`, `BMW.DE` → `XETR`); a ticker without suffix gets no exchange.

The image ships two catalogues: `data/etf.csv` and `data/stocks.csv`.

## What the import writes

```
CSV file
  │ parse_csv(): validation, deduplication
  ▼
AssetImporter.run()  — batches of 200 rows
  ├─ one row of assets per ISIN
  ├─ one row of asset_listings per (instrument, ticker, exchange, currency)
  └─ default mappings: YahooFinance and GoogleFinance
```

- The first listing of an instrument is its **primary** listing; when none is primary yet, a listing in USD, GBP, JPY, CHF, CAD or AUD becomes primary. The listings already stored by an earlier batch or import count: an instrument has **at most one primary listing**, enforced by the unique index `uq_asset_listings_one_primary` (migration 029).
- A row whose exchange is known (from the file or the ticker suffix) matches the listing of that exchange only. A row **without exchange** matches the listing of the same instrument, ticker and currency whatever its exchange, the primary one first, then the oldest: the enrichment fills the blank exchange of an imported listing, and importing the file again must not create a second one.
- The import makes **no network call**. The Yahoo Finance mapping it writes is the ticker of the file, not verified: the first ingestion or fundamentals request of the listing replaces it with the Yahoo symbol verified from the ISIN and the currency.

## Commands

```bash
# One file
docker compose exec fonrex-api python import_assets.py --file data/etf.csv

# Simulation, nothing written
docker compose exec fonrex-api python import_assets.py --file data/etf.csv --dry-run

# Every CSV file of a directory
docker compose exec fonrex-api python import_assets.py --dir data/isin_data

# Without --file or --dir: data/etf.csv and data/stocks.csv
docker compose exec fonrex-api python import_assets.py
```

Options: `--batch-size` (rows per transaction, 200), `--verbose`.

A simple file name is looked up in `data/isin_data/`, then in the application folder; a relative or absolute path is used as it is.

## Enrichment from Yahoo Finance

The deep enrichment (profile, highlights, financial statements, earnings, analyst ratings) is a separate step:

```bash
# One instrument
docker compose exec fonrex-api python import_assets.py --enrich-only --isin US0378331005

# The instruments of a file
docker compose exec fonrex-api python import_assets.py --enrich-only --file data/etf.csv --limit 100
```

`--enrich-only` needs `--isin` or `--file`. Yahoo is asked with the symbol verified for the primary listing; an instrument without a verified symbol is skipped and the log says why. The profile step fills the blank fields of the instrument (sector, industry, summary, website…) and the blank exchange and currency of the listing the symbol was verified for; existing values are kept. `GET /fundamental/deep?ticker=...&refresh=true` does the same for one instrument through the API.

`make db-seed` imports the default catalogue and enriches it (`scripts/seed_database.py --enrich`).

## Removing ISIN duplicates

Databases created before the ISIN uniqueness rule may hold the same ISIN twice. `scripts/clean_isin_duplicates.py` merges them onto the oldest row:

```bash
docker compose exec fonrex-api python scripts/clean_isin_duplicates.py --diagnose-only   # read only
docker compose exec fonrex-api python scripts/clean_isin_duplicates.py --dry-run         # run, then roll back
docker compose exec fonrex-api python scripts/clean_isin_duplicates.py --create-index    # clean + unique index
```

## Removing listing duplicates

Before the matching rule above, importing a file again after its enrichment created a second listing (empty exchange) next to the enriched one. `scripts/clean_listing_duplicates.py` removes them and keeps the oldest listing:

```bash
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --dry-run   # run, then roll back
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py             # cleanup
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --isin US0378331005 --dry-run
```

- A duplicate without prices is deleted, with its mappings.
- Without `--move-prices`, a duplicate that holds prices is reported and kept. Prices are checked again right before each delete, so the script can run while the scheduler ingests.
- When the deleted duplicate was the primary listing, the kept listing becomes primary.

### Moving the prices of a duplicate

A duplicate usually holds prices because an older import made it a primary listing too: they are the prices of the same instrument and currency as the kept listing. `--move-prices` hands them to the kept listing, then deletes the duplicate. Pause the scheduler while it runs, and rehearse first: the report gives the bars moved and dropped per listing.

```bash
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --move-prices --dry-run
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --move-prices
```

- Each series (resolution) of the duplicate is checked on its own. When the kept listing holds bars at that resolution, the two series must agree on the sessions they share (close within 1 %; a close missing on one side only is a difference), and at least five sessions must be compared — for a duplicate series of five bars or fewer, as many as the shorter series holds.
- When the kept listing holds no bars at that resolution, nothing can be compared: the series moves only if the kept listing ends up with a trusted Yahoo symbol (its own, or the one handed over by the duplicate), so that the next ingestion fetches it again in full.
- All or nothing: if one series fails, nothing moves and the duplicate is reported with the comparison of each resolution. It may hold the prices of another instrument: check it by hand.
- Otherwise the bars the kept listing lacks are moved; on a shared session the kept bar stays, and only the fields it lacks (volume, adjusted close…) are taken from the duplicate. A series that receives bars is fetched again in full at its next ingestion, on one adjustment basis. The weekly and monthly aggregates are refreshed on the range of the moved bars.
- A trusted Yahoo symbol of the duplicate (verified, or set by hand) goes to the kept listing when that one has none; its other mappings are deleted with it.

## Next step

Ingest the prices of the imported listings — see [Ingesting historical data](ingest-historical-data.md).
