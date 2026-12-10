---
id: "data-model"
title: "Data Model & Schema Reference"
sidebar_label: "Data Model"
description: "Instruments, listings and provider mappings, per-listing prices on TimescaleDB, fundamentals and monitoring tables"
---

# Data Model & Schema Reference

The identity of an instrument has three levels:

- `assets` — the instrument, one per ISIN;
- `asset_listings` — where it is quoted: ticker, exchange, currency;
- `asset_mappings` — the identifier of the instrument or of a listing at a given provider (Yahoo symbol, page URL…).

The same ISIN is listed under several tickers and currencies; the same ticker can name different instruments on different markets; and providers do not accept the same identifiers. `models.py` is the reference for every column.

```mermaid
erDiagram
    ASSETS ||--o{ ASSET_LISTINGS : "is quoted as"
    ASSETS ||--o{ ASSET_MAPPINGS : "global mappings"
    ASSET_LISTINGS |o--o{ ASSET_MAPPINGS : "listing mappings"
    ASSET_LISTINGS ||--o{ PRICES_EOD : "price series"
    ASSETS ||--o{ PRICES_INTRADAY : "1-minute candles"
    ASSETS ||--o| FUNDAMENTALS_HIGHLIGHTS : "highlights"
    ASSETS ||--o{ FINANCIAL_STATEMENTS : "statements"
    ASSETS ||--o{ EARNINGS_HISTORY : "EPS history"
    ASSETS ||--o| ANALYST_RATINGS : "ratings"
    ASSETS |o--o{ NEWS_ARTICLES : "news"

    ASSETS {
        int id PK
        string isin "unique when not null"
        string name
        string sector
        string industry
        string quote_type
    }
    ASSET_LISTINGS {
        int id PK
        int asset_id FK
        string ticker
        string exchange
        string currency
        bool is_primary
        bool is_active
    }
    ASSET_MAPPINGS {
        int id PK
        int asset_id FK
        int asset_listing_id FK "nullable"
        string provider_name
        string provider_ticker
        string provider_url
        string source
    }
    PRICES_EOD {
        int asset_listing_id PK
        string resolution PK "1D 1W 1M"
        timestamptz time PK "session date, midnight UTC"
        int asset_id
        float open
        float high
        float low
        float close
        float adj_close
        bigint volume
    }
```

## Identity

| Table | Rule |
|---|---|
| `assets` | One row per ISIN: partial unique index `uq_assets_isin_not_null` (`WHERE isin IS NOT NULL`) |
| `asset_listings` | Unique on `(asset_id, ticker, exchange, currency)` (`uq_asset_listing_identity`); `is_primary` marks the default listing, at most one per instrument (`uq_asset_listings_one_primary`, partial unique index) |
| `asset_mappings` | Unique on `(asset_listing_id, provider_name)`. A mapping without listing applies to every listing of the instrument. `source` says where the identifier comes from: `csv_import`, `manual`, `isin_search`, `ticker_check`, `symbol_not_found`. The CIK of the SEC is a mapping of the instrument (provider `SEC`, no listing), and so is the LEI of its ESEF filings (provider `LEI`, source `isin_check`) |

`assets.gic_sector`, `gic_group`, `gic_industry` and `gic_sub_industry` stay empty until a real GICS source exists: Yahoo publishes no GICS, and its sector and industry go to `assets.sector` and `assets.industry`. Earlier versions copied them into `gic_sector` and `gic_industry`; those values are not cleared.

The Yahoo Finance mapping of a listing holds its **verified symbol** — found from the ISIN and checked against the listing's currency — or, with `source = 'manual'`, a symbol you set by hand.

## Prices

| Table | Description |
|---|---|
| `prices_eod` | TimescaleDB hypertable. Key `(asset_listing_id, resolution, time)`: one series per listing and resolution. `time` is the trading session date at midnight UTC. `open`, `high`, `low`, `close` are traded prices adjusted for splits; `adj_close` is also adjusted for dividends. Chunks older than 14 days are compressed (segmented by listing and resolution) |
| `price_series_adjustments` | One row per series (listing and resolution): how its bars are adjusted (`scheme`) and when it was last fetched in one piece (`fetched_at`). A series without a row is fetched again in full at its next ingestion |
| `prices_weekly`, `prices_monthly` | Continuous aggregates of the daily bars, per listing, refreshed daily; used when no `1W`/`1M` row is stored for the listing |
| `prices_intraday` | Hypertable of 1-minute candles from the realtime stream, per instrument, one-day chunks, purged after 30 days |
| `realtime_subscriptions` | Streamed tickers, restored at start-up |
| `ingest_log` | One row per ingestion: status, source, rows, range, duration, error |

## Fundamentals

| Table | Description |
|---|---|
| `fundamentals_highlights` | Last snapshot of an instrument (valuation, profitability, dividend, short interest, solvency). `dividend_yield` is a ratio |
| `financial_statements` | One row per statement type (income, balance, cash flow), fiscal period and frequency. A fiscal year is three rows; calculations put them together with `financials/fiscal_years.py`. `currency` is the currency of the statements given by Yahoo (`NULL` when unknown); the DCF is made in it. The lines the ratios need were added by migration 030: `total_current_assets`, `total_current_liabilities`, `ppe_net`, `accounts_payable` (balance sheet) and `income_before_tax` (income statement); a bank or an insurer leaves the current lines `NULL`. A refresh writes only the lines that have a value: a figure Yahoo no longer gives stays, and a period without any value creates no row. `short_term_investments` is cleared when the cash comes from the line that already holds them, so that no ratio counts them twice |
| `xbrl_facts` | Facts of the XBRL filings of the SEC, kept apart from Yahoo: one value per `(cik, taxonomy, concept, unit, period_end, duration_days)`. `duration_days` is 0 for a balance at a date. A restatement replaces the value, and `accession`, `form` and `filed` name the filing it comes from |
| `sec_company_loads` | One row per company (CIK): name at the SEC, when its facts were last read, latest filing kept, number of facts |
| `esef_filings` | The ESEF filings of the index of filings.xbrl.org, one row per `fxo_id`: LEI of the company, period the index gives (can be wrong), country, links, counts of errors, and what the last reading found: `read_status` (`read`, `refused` with its reason, `missing`), `report_end` (the true period, from the figures), counts of values, breakdowns left out and conflicts dropped |
| `esef_facts` | The totals of the ESEF filings, kept apart from Yahoo: one value per `(lei, taxonomy, concept, unit, period_end, duration_days)`; `taxonomy` is `ifrs-full` or the prefix of an extension of the company. A restatement replaces the value; `fxo_id` names the filing, and the values go with it |
| `esef_entity_loads` | One row per company (LEI): legal name, when its filings were last read, number of filings, latest period read, number of values |
| `earnings_history`, `earnings_trend` | Actual vs estimated EPS; analyst estimates for `0q`, `+1q`, `0y`, `+1y` |
| `analyst_ratings` | One row per instrument, rewritten by each enrichment: mean, median, low and high price targets, number of analysts, the votes of the current month and their consensus. A value the fetch does not give is `NULL` (unknown, not zero) |
| `esg_scores` | E/S/G scores and 15 controversy flags |
| `outstanding_shares_history` | Share count history |
| `etf_details`, `etf_holdings` | Read for ETFs but not written by the application today |
| `fundamentals` | Legacy table, no longer written |

These tables are written by the deep enrichment from Yahoo Finance (`/fundamental/deep`, `import_assets.py --enrich-only`).

### After the upgrade to migration 030

Earlier versions wrote every line of a statement on each refresh, `NULL` included, and an empty period created a row with no figure. These rows can be deleted once, by hand (no migration does it): no reader gets anything from them, and the next enrichment creates the row again if Yahoo fills the period. Count them first, then delete them in a transaction and check that the count matches:

```sql
-- Rows of financial_statements whose every figure column is NULL.
SELECT count(*)
FROM financial_statements AS fs
WHERE NOT EXISTS (
    SELECT 1
    FROM jsonb_each(
        to_jsonb(fs) - ARRAY['id', 'asset_id', 'statement_type', 'period_type',
                             'period_end', 'fetched_at', 'currency']
    ) AS figure(name, value)
    WHERE figure.value <> 'null'::jsonb
);

BEGIN;
DELETE FROM financial_statements AS fs
WHERE NOT EXISTS (
    SELECT 1
    FROM jsonb_each(
        to_jsonb(fs) - ARRAY['id', 'asset_id', 'statement_type', 'period_type',
                             'period_end', 'fetched_at', 'currency']
    ) AS figure(name, value)
    WHERE figure.value <> 'null'::jsonb
);
COMMIT;  -- or ROLLBACK if the count differs
```

Figures an earlier refresh already replaced by `NULL` cannot be rebuilt from Yahoo; they can only come back from a backup or from the SEC and ESEF filings (`xbrl_facts`, `esef_facts`). The new lines of the SEC filings need the companies read again: `scripts/load_sec.py --force` (`xbrl_facts` keeps only the concepts Fonrex maps). `scripts/statements_coverage.py` then reports, per source (Yahoo, SEC, ESEF), the share of the instruments whose latest fiscal year holds each line.

## News, macro and usage

| Table | Description |
|---|---|
| `news_articles` | Unique on `url`; indexes for the feed and the statistics. Old articles are not purged automatically |
| `macro_rates_cache` | Series read from FRED and the ECB (`source`), unique on `(series_id, observation_date)` |
| `macro_observations` | Eurostat indicators, the monthly 3-month rates and 10-year government bond yields of the OECD (source `oecd`, indicators `rate_3m` and `rate_10y`) the monthly SONIA of the Bank of England (source `boe`, indicator `rate_on`, `geo` `GBR`) and the annual US GNP price-level index of FRED (source `fred`, indicator `gnp_deflator`, `geo` `USA`, frequency `annual`, unit `index`; the size term of the Ohlson score): one value per `(source, indicator, geo, period)`; a period is dated by its first day and a revision replaces its value; `status` keeps the flag of the source (`e` for an estimate) |
| `macro_series_loads` | One row per series (indicator and country): when it was last read, first and last period, last update announced by the source |
| `yield_curve_points` | Daily yield curves of the US Treasury (nominal since 1990, real since 2003): one rate per `(source, curve, rate_date, tenor)`, as a ratio (a real yield may be negative); `tenor_months` sorts a curve; a maturity not published on a day has no row |
| `yield_curve_loads` | One row per year of a curve: when it was last read, number of days, first and last day. A past year read after its end is not read again |
| `cot_weeks` | Commitments of Traders of the CFTC (`legacy` since 1986, `tff` and `disaggregated` since June 2006): one line per `(report, market_code, report_date)`, the market being its CFTC contract market code (`13874A`), with the name of the market that week, its contract units and its open interest |
| `cot_positions` | The positions of each type of trader on a line, in contracts: `long`, `short`, and `spreading` for the types that have it (a non-reportable position may be negative in the Legacy history); removed with their line |
| `cot_loads` | One row per year of a report: when it was last read, the file that held it, number of report dates, first and last. The years up to 2016 come from one history file per report |
| `usage_logs` | One row per API request, written in background batches; IP not kept unless `USAGE_LOG_IP` asks for it; purged after `USAGE_LOG_RETENTION_DAYS` |

## Factors and exchange rates

| Table | Description |
|---|---|
| `factor_returns` | Returns of the Kenneth French Data Library, as ratios in US dollars. Key `(dataset, frequency, period_end, factor)`; a file is replaced whole at each download |
| `factor_dataset_loads` | One row per file (dataset and frequency): when it was downloaded, first and last period, number of periods, `source_note` (e.g. `CRSP 202608`) |
| `fx_rates` | ECB reference rates: `per_eur` units of `currency` for one euro, key `(currency, rate_date)` |
| `fx_rate_loads` | One row per currency: when it was last asked, first and last day stored |

See [Fama/French factors](../api-reference/factors.md).

## Monitoring

| Table | Description |
|---|---|
| `provider_health_log` | Hypertable, one row per checked value (`check_type` `canary`, `realtime` or `consensus`), 30-day retention |
| `provider_health_daily` | Daily aggregate per provider, unique on `(provider_name, date)` |
| `provider_alerts` | Alerts `canary_failed` and `high_outlier_rate`, active or resolved |
