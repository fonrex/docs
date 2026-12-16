---
id: "openbb-workspace"
title: "Connecting Fonrex to OpenBB Workspace"
sidebar_label: "OpenBB Workspace Guide"
description: "Connect your self-hosted Fonrex instance to OpenBB Workspace widgets and dashboards"
---

# Connecting Fonrex to OpenBB Workspace

[OpenBB Workspace](https://openbb.co) can use your Fonrex instance as a custom backend: European fundamentals, DCF valuations, technical indicators and news appear as OpenBB widgets.

## Prerequisites

1. A running Fonrex instance that OpenBB can reach. OpenBB Workspace in the browser (`pro.openbb.co`) calls your instance from your browser: `http://localhost:5000` works when the browser runs on the same machine; otherwise expose the instance through a tunnel or your network.
2. An API key of the instance. A **read-only** key (`FONREX_READ_ONLY_API_KEYS`) is enough for every widget and is the one to use.

## Step 1 — Add Fonrex as a data source

1. In OpenBB Workspace, right-click on the dashboard and select **Add data** (or open the backend connections).
2. Enter the URL of your instance, e.g. `http://localhost:5000` or `https://myfonrex.share.zrok.io`.
3. OpenBB reads `/widgets.json` and lists the 32 widgets. This file and `/apps.json` answer without a key.

## Step 2 — Add the key

Add a custom header to the connection:

- **Name**: `X-API-KEY`
- **Value**: `frx_live_...`

Every `/openbb/...` route requires it.

## Step 3 — Import the dashboards

`/apps.json` holds two dashboards:

**Fonrex — EU Markets** — one ticker:
- *Overview*: quote, macro rates, EOD chart, deep fundamentals, news
- *Valuation*: DCF valuation, model comparison and sensitivity matrix
- *Technical*: technical chart and multi-indicator chart
- *News*: news of the ticker and global feed
- *Watchlist*: batch quotes
- *Factors*: Fama/French 5-factor exposure of the ticker, returns of the European factors, the risk of the ticker (3 years, VaR at 95 %), and its ratios and scores (5 fiscal years)

**Fonrex — Screener & Macro** — discovery:
- *Screener*: technical screener (e.g. RSI < 30)
- *Macro Context*: FRED and ECB rates (USD and EUR), Eurostat indicators of the euro area, inflation of the main euro area countries over time, the US Treasury curve (today, 1 month and 1 year before) and the 10-year minus 2-year spread, the positioning of the leveraged funds on the E-mini S&P 500 and the most extreme positioning of the financial futures (CFTC), and index constituents

Import them from the Apps menu of OpenBB, or add widgets one by one to your own dashboard.

**Fonrex SEC Check** is in neither dashboard: it needs a US ticker that files with the SEC (`AAPL`, `MSFT`…), and the two dashboards follow European ones. Add it to your own dashboard; see [SEC filings](../api-reference/sec-filings.md).

**Fonrex ESEF Check** is not in them either: add it to your own dashboard with a share of the European Union (`AIR.PA`, `TTE.PA`, `BNP.PA`…) to check its Yahoo statements against its annual report; see [ESEF filings](../api-reference/esef-filings.md).

## Widgets

| Widget | Name | Category | Type |
|---|---|---|---|
| `fonrex_fundamentals` | Fonrex Fundamentals | Fundamentals | table |
| `fonrex_fundamentals_deep` | Fonrex Deep Fundamentals | Fundamentals | table |
| `fonrex_insider_transactions` | Fonrex Insider Transactions | Fundamentals | table |
| `fonrex_sec_check` | Fonrex SEC Check | Fundamentals | table |
| `fonrex_esef_check` | Fonrex ESEF Check | Fundamentals | table |
| `fonrex_ratios` | Fonrex Ratios | Fundamentals | table |
| `fonrex_scores` | Fonrex Scores | Fundamentals | table |
| `fonrex_etf_details` | Fonrex ETF Details | Fundamentals | table |
| `fonrex_eod` | Fonrex EOD History | Historical | chart |
| `fonrex_history` | Fonrex OHLCV History | Historical | chart |
| `fonrex_quote` | Fonrex Quote | Market Data | metric |
| `fonrex_quotes_batch` | Fonrex Batch Quotes | Market Data | table |
| `fonrex_index_constituents` | Fonrex Index Constituents | Market Data | table |
| `fonrex_technical` | Fonrex Technical Indicator | Technical | chart |
| `fonrex_technical_multi` | Fonrex Multi-Indicator | Technical | chart |
| `fonrex_technical_chart` | Fonrex Technical Chart | Technical | chart |
| `fonrex_screener` | Fonrex Technical Screener | Technical | table |
| `fonrex_news` | Fonrex News | News | table |
| `fonrex_news_feed` | Fonrex News Feed | News | table |
| `fonrex_dcf` | Fonrex DCF Valuation | Valuation | table |
| `fonrex_dcf_compare` | Fonrex DCF Models Comparison | Valuation | table |
| `fonrex_dcf_sensitivity` | Fonrex DCF Sensitivity Matrix | Valuation | table |
| `fonrex_macro_rates` | Fonrex Macro Rates | Macro | metric |
| `fonrex_macro_indicators` | Fonrex Macro Indicators | Macro | metric |
| `fonrex_macro_indicator_chart` | Fonrex Macro Indicator Chart | Macro | chart |
| `fonrex_treasury_curve` | Fonrex Treasury Curve | Macro | chart |
| `fonrex_treasury_spread` | Fonrex Treasury Spread | Macro | chart |
| `fonrex_cot_positioning` | Fonrex COT Positioning | Macro | chart |
| `fonrex_cot_extremes` | Fonrex COT Extremes | Macro | table |
| `fonrex_factor_exposure` | Fonrex Factor Exposure | Factors | table |
| `fonrex_factor_returns` | Fonrex Factor Returns | Factors | chart |
| `fonrex_risk` | Fonrex Risk | Risk | table |

The routes behind them are listed in the [OpenBB API reference](../api-reference/openbb.md).

## Good to know

- **Quotes**: the quote widget never starts a realtime stream. It shows the real-time price once the ticker is subscribed (`POST /realtime/subscribe` with a full-access key), the delayed Yahoo Finance price otherwise.
- **Prices and indicators** need the ticker's prices in the database; the EOD widget ingests them on first use.
- **DCF** needs the deep fundamentals of the ticker: open the deep fundamentals widget first.
- **Factor exposure** needs the daily prices of the ticker (`POST /historical/ingest`, or open the EOD widget first); the factor files and the ECB exchange rates are downloaded on first use.
- **Risk** needs the daily prices of the ticker too. Sharpe and Sortino use the short-term rate of its currency (US Treasury, SONIA, OECD); without one, the widget says why. See [Risk metrics](../api-reference/risk.md).
- **Ratios and scores** need the annual statements of the company (`/fundamental/deep` with `refresh=true`, or a reading of its SEC or ESEF filings), and the daily prices for the valuation ratios. A score is empty when one of its components cannot be measured, and for a bank or an insurer. See [Ratios and scores](../api-reference/ratios-scores.md).

## Troubleshooting

- **Connection refused**: check `docker compose ps` and that OpenBB can reach the URL.
- **401 / 403**: the `X-API-KEY` header is missing or does not match a key of your `.env` (restart the API after changing it).
- **CORS error**: the browser calls your instance from the OpenBB origin. `OPENBB_ALLOWED_ORIGIN` (default `https://pro.openbb.co`) lists the allowed origins, comma-separated.
