---
id: "fundamentals"
title: "Fundamental Financials API Reference"
sidebar_label: "Fundamentals"
description: "Multi-provider fundamentals in an EODHD-compatible layout and stored deep fundamentals"
---

# Fundamental Financials API Reference

Two routes serve fundamentals:

- `GET /fundamental` builds one document from Yahoo Finance, the figures stored in the database and the scraped providers, with the source of every figure.
- `GET /fundamental/deep` returns what the deep enrichment stored: highlights, financial statements, earnings history and analyst ratings.

Ratios are ratios: a 0.32 % dividend yield is `0.0032`.

---

## <span className="api-method get">GET</span> `/fundamental`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `ticker` | string | — | Ticker (e.g. `AIR.PA`). `ticker` or `isin` is required |
| `isin` | string | — | ISIN of the instrument |
| `exchange` | string | — | Exchange, to choose a listing |
| `currency` | string | — | Currency, to choose a listing |
| `provider` | string | all | One provider name, or several separated by commas, instead of all of them |
| `fmt` | string | `eodhd` | `eodhd` (rendered document, EODHD-compatible layout) or `raw` (the answer of each provider) |
| `nocache` | boolean | `false` | Ignore the cached answer |

```bash
curl -s -H "X-API-KEY: $FONREX_API_KEY" "http://localhost:5000/fundamental?ticker=AIR.PA"
```

### The rendered document (`fmt=eodhd`)

The document follows a layout compatible with the EODHD fundamentals format (section and field names), so that tools written for that format can read it. Fonrex is not affiliated with or endorsed by EODHD: the name only says which format the document follows, and no request is sent to EODHD.

| Section | Content |
|---|---|
| `General` | Name, ISIN, exchange, currency, country, CIK, sector and industry, description, address, website, IPO date (`IPODate`, a UTC date such as `1980-12-12`) |
| `Highlights` | Market capitalisation, EBITDA, P/E, EPS, dividend yield, margins, returns, revenue… |
| `Valuation` | Trailing and forward P/E, price/sales, price/book, enterprise value ratios |
| `SharesStats` | Shares outstanding and float, insider and institution ownership, short interest |
| `Technicals` | Beta, 52-week high and low, moving averages |
| `SplitsDividends` | Dividend rate and yield, payout ratio, dates, last split |
| `AnalystRatings` | Consensus (`Rating`), target price, number of buy/hold/sell ratings, number of analysts (`AnalystCount`) and the `Sentiment` label displayed by Barron's and MarketWatch |
| `Holders`, `InsiderTransactions`, `ESGScores` | Holders, insider transactions (SEC Form 4 for US shares, otherwise those listed by the WSJ), ESG scores |
| `Earnings`, `Financials` | Stored earnings history and financial statements |
| `Competitors` | Competitors listed by the scraped providers (MarketWatch), numbered `0`, `1`… |
| `Providers` | What each provider returned |
| `Sources` | The source of each figure, e.g. `{"Highlights": {"PERatio": "YahooFinance", "PEGRatio": "database (2026-10-01)"}}` |
| `ETF_Data` | Only for an ETF |

Each figure is taken, in this order, from:

1. the Yahoo Finance answer of this request;
2. the figures stored by the deep enrichment, reported as `database (date of the fetch)`;
3. for the trailing P/E, the earnings per share and the dividend yield only, the scraped providers publishing the same quantity (Google Finance, Barron's, MarketWatch, WSJ, Investing.com); in `AnalystRatings`, the consensus label, the number of analysts and the sentiment displayed by Barron's and MarketWatch.

`General` takes the ISIN, the country and the CIK that the instrument and Yahoo leave empty from the providers that answered without error: SEC EDGAR first, then the providers above, then the others.

Estimates for the current year (Boursorama, ZoneBourse) and quarterly figures (Google Finance) are other quantities: they are never used as a fallback but remain available with `fmt=raw`.

### Which instrument is asked

For a listing of your catalogue, Yahoo Finance is asked with the **symbol verified for the listing** (found from the ISIN and checked against the currency of the listing), never with the bare ticker, which may be another instrument on Yahoo. Without a verified symbol, Yahoo is not asked and its entry says why. Scraped providers are searched by mapping, ISIN or ticker; a provider that answers about another ISIN is reported as an error.

Every value goes through the [validation layer](../monitoring/validation-layer.md) before it is used.

The complete answer is cached one hour; `nocache=true` bypasses it.

---

## <span className="api-method get">GET</span> `/fundamental/deep`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `ticker` / `isin` | string | — | The instrument (one of the two is required) |
| `refresh` | boolean | `false` | Fetch again from Yahoo Finance instead of using the cached answer |
| `sections` | string | `all` | `all`, or a comma-separated list among `highlights`, `statements`, `earnings`, `ratings` |

```bash
curl -s -H "X-API-KEY: $FONREX_API_KEY" \
  "http://localhost:5000/fundamental/deep?ticker=AIR.PA&sections=highlights,ratings"
```

Answer layout:

```json
{
  "asset_profile": { "isin": "NL0000235190", "ticker": "AIR.PA", "name": "Airbus SE", "exchange": "XPAR", "currency": "EUR" },
  "highlights": { "pe_ratio": 28.5, "dividend_yield": 0.0125, "roe": 0.162, "...": "..." },
  "statements": {
    "income":   { "annual": [ { "period_end": "2025-12-31", "...": "..." } ], "quarterly": [] },
    "balance":  { "annual": [], "quarterly": [] },
    "cashflow": { "annual": [], "quarterly": [] }
  },
  "earnings_history": [ { "...": "..." } ],
  "analyst_ratings": { "...": "..." },
  "meta": { "fetched_at": "2026-10-08T16:40:00+00:00", "source": "yfinance", "cache_hit": false, "symbol": "AIR.PA" }
}
```

The figures are fetched from Yahoo Finance with the verified symbol (`meta.symbol`) and stored. The enrichment also fills the blank fields of the instrument's profile (sector, industry, summary, website…) and the blank exchange and currency of the listing the symbol was verified for; existing values are kept.

- **Statements**: besides the totals, each statement holds the lines the ratios need: `total_current_assets`, `total_current_liabilities`, `ppe_net` and `accounts_payable` (balance sheet), `income_before_tax` (income statement). A bank or an insurer publishes no current assets nor liabilities: they stay `null`. A refresh never erases a stored figure: a line Yahoo no longer gives for a period keeps its stored value.
- **Analyst ratings**: the mean, median, low and high price targets, the number of analysts and the votes of the current month. A value Yahoo does not give is `null` (unknown, not zero). Without a verified symbol nothing is fetched: the answer is what the database already holds, `meta.source` is `database` and `meta.note` gives the reason. Complete answers are cached 24 hours per instrument; a request receives only the sections it asked for.

---

## Legacy routes

`GET /stocks` (market overview) and `GET /stocks/{ticker}/financials` remain from earlier versions. They ask Yahoo Finance with the ticker as typed; prefer `/fundamental`.
