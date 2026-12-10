---
id: "openbb"
title: "OpenBB Workspace Integration API"
sidebar_label: "OpenBB Integration"
description: "The /openbb routes and discovery files that feed OpenBB Workspace widgets"
---

# OpenBB Workspace Integration API

The `/openbb` routes serve the widgets of [OpenBB Workspace](https://openbb.co) from your own instance. Each route calls the Fonrex route it adapts and reshapes the answer into one of the three formats OpenBB expects:

- **metric**: a list of tiles `[{"label": "...", "value": ..., "delta": ...}]`
- **chart**: a Plotly figure `{"data": [...], "layout": {...}}`
- **table**: a flat list of rows `[{...}, {...}]` for AgGrid

Setup is described in the [OpenBB Workspace guide](../guides/openbb-workspace.md).

## Authentication

| Route | Key |
|---|---|
| `GET /widgets.json`, `GET /apps.json` | None — OpenBB fetches them before a key is configured |
| `GET /openbb/...` | Required, in the `X-API-KEY` header (or `Authorization: Bearer`) |

A read-only key (`FONREX_READ_ONLY_API_KEYS`) is enough for every widget. CORS accepts the origins of `OPENBB_ALLOWED_ORIGIN` (`https://pro.openbb.co` by default).

## Discovery files

- `GET /widgets.json` — the 32 widgets: for each one, its name, category, type, route and parameters (`integrations/openbb/widgets.json`).
- `GET /apps.json` — two pre-assembled dashboards, **Fonrex — EU Markets** and **Fonrex — Screener & Macro** (`integrations/openbb/apps.json`).

## Routes

| Widget | Type | Route | Adapts |
|---|---|---|---|
| `fonrex_quote` | metric | `GET /openbb/quote/{ticker}` | `/quote/{ticker}` |
| `fonrex_macro_rates` | metric | `GET /openbb/macro/rates` | `/macro/rates` |
| `fonrex_macro_indicators` | metric | `GET /openbb/macro/indicators` (`geo`, EA by default) | `/macro/indicators` |
| `fonrex_eod` | chart | `GET /openbb/eod/{ticker}` (`period` 1y by default) | `/eod/{ticker}` |
| `fonrex_history` | chart | `GET /openbb/ticker/{symbol}/history` | `/ticker/{symbol}/history` |
| `fonrex_technical` | chart | `GET /openbb/technical/{ticker}` | `/technical/{ticker}` |
| `fonrex_technical_multi` | chart | `GET /openbb/technical/{ticker}/multi` | `/technical/{ticker}/multi` |
| `fonrex_technical_chart` | chart | `GET /openbb/technical/{ticker}/chart` | `/technical/{ticker}/chart` |
| `fonrex_fundamentals` | table | `GET /openbb/fundamental` | `/fundamental` |
| `fonrex_fundamentals_deep` | table | `GET /openbb/fundamental/deep` | `/fundamental/deep` |
| `fonrex_quotes_batch` | table | `GET /openbb/quotes` | `/quotes` |
| `fonrex_screener` | table | `GET /openbb/technical/screen` | `/technical/screen` |
| `fonrex_news` | table | `GET /openbb/news/{ticker}` | `/news/{ticker}` |
| `fonrex_news_feed` | table | `GET /openbb/news/feed` | `/news/feed` |
| `fonrex_dcf` | table | `GET /openbb/dcf/{ticker}` | `/dcf/{ticker}` |
| `fonrex_dcf_compare` | table | `GET /openbb/dcf/{ticker}/compare` | `/dcf/{ticker}/compare` |
| `fonrex_dcf_sensitivity` | table | `GET /openbb/dcf/{ticker}/sensitivity` | `/dcf/{ticker}/sensitivity` |
| `fonrex_insider_transactions` | table | `GET /openbb/insider-transactions/{ticker}` | `/insider-transactions/{ticker}` |
| `fonrex_sec_check` | table | `GET /openbb/sec/{ticker}/check` (`years` 3 by default) | `/sec/{ticker}/check` |
| `fonrex_esef_check` | table | `GET /openbb/esef/{ticker}/check` (`years` 3 by default) | `/esef/{ticker}/check` |
| `fonrex_etf_details` | table | `GET /openbb/etf/{isin}/details` | `/etf/{isin}/details` |
| `fonrex_index_constituents` | table | `GET /openbb/index/{index_name}/constituents` | `/index/{index_name}/constituents` |
| `fonrex_factor_exposure` | table | `GET /openbb/factors/exposure/{ticker}` | `/factors/exposure/{ticker}` |
| `fonrex_factor_returns` | chart | `GET /openbb/factors/{dataset}/chart` | `/factors/{dataset}` |
| `fonrex_risk` | table | `GET /openbb/risk/{ticker}` (`years` 3 and `confidence` 0.95 by default) | `/risk/{ticker}` |
| `fonrex_ratios` | table | `GET /openbb/ratios/{ticker}` (`years` 5 by default) | `/ratios/{ticker}` |
| `fonrex_scores` | table | `GET /openbb/scores/{ticker}` (`years` 5 by default) | `/scores/{ticker}` |
| `fonrex_macro_indicator_chart` | chart | `GET /openbb/macro/indicators/{indicator}/chart` (`geo` EA,DE,FR,IT,ES and 10 years by default) | `/macro/indicators/{indicator}` |
| `fonrex_treasury_curve` | chart | `GET /openbb/macro/treasury/curve/chart` (`curve` nominal, `compare` 1M,1Y by default) | `/macro/treasury/curve` |
| `fonrex_treasury_spread` | chart | `GET /openbb/macro/treasury/series/chart` (`tenor` 10Y-2Y and 10 years by default) | `/macro/treasury/series` |
| `fonrex_cot_positioning` | chart | `GET /openbb/cot/signals/chart` (`market` 13874A, `report` tff, the speculators and 3 years by default) | `/cot/signals` |
| `fonrex_cot_extremes` | table | `GET /openbb/cot/extremes` (`report` tff, its key markets by default) | `/cot/extremes` |

The macro widget takes a `currency` parameter (`USD`, `EUR`, or empty for both) and shows one card per series: the US 10-year rate, the euro AAA 10-year rate, the ECB deposit rate and the CISS stress index.

Each route takes the parameters of the route it adapts (see the corresponding API reference page), with a few differences: `/openbb/fundamental` has no `fmt`; `/openbb/technical/{ticker}/multi` has no `include_ohlcv` and defaults to `sma_20,ema_50,rsi_14`; `/openbb/technical/{ticker}/chart` defaults to `sma_20,rsi_14`; `/openbb/news/feed` returns 20 articles by default.

The factor exposure widget takes `model` (`ff3`, `ff5`, `carhart`), `frequency` and `window`. Its rows give the annualised alpha, one beta per factor with its standard error and t-stat, the R², the adjusted R², the annualised residual volatility and the periods, then the currency the prices were converted from and the warnings. The factor returns widget draws the cumulative returns of each factor of a dataset (`RF` left out), in US dollars, over the last 10 years unless `start` is given. See [Fama/French factors](./factors.md).

The risk widget takes `years` (1 to 10) and `confidence` (95 % or 99 %). Its rows give the period and the number of returns, the annualised return and volatility, the maximum drawdown with its peak, trough and recovery, the historical and Gaussian VaR and CVaR, Calmar, Sharpe and Sortino, and the risk-free rate used with its source — or why there is none. Returns, losses and rates are shown as percentages. See [Risk metrics](./risk.md).

The ratios widget gives one column per fiscal year (`years`, 1 to 10), most recent first: margins, ROA, ROE, ROIC, effective tax rate, liquidity, turnovers and days, solvency, and valuation at the share price of each year end. Ratios are shown as percentages, days to one decimal; the note of the latest year says why a ratio is empty, which of its lines are derived, or that two sources meet in it. The scores widget gives the Piotroski F-score, Altman Z'' and original Z, Beneish M-score and Ohlson O-score by fiscal year, each followed by its components, with the zone (or Ohlson's probability) and why a score is empty. See [Ratios and scores](./ratios-scores.md).

`GET /openbb/quote/{ticker}` never starts a realtime stream: the quote is real time once the ticker is subscribed with `POST /realtime/subscribe`, and the delayed Yahoo Finance price otherwise.

## Example

```bash
curl -s -H "X-API-KEY: $FONREX_API_KEY" "http://localhost:5000/openbb/quote/AIR.PA"
```

```json
[
  { "label": "AIR.PA Price", "value": 154.6, "delta": 0.13 },
  { "label": "Change", "value": "+0.20", "delta": "+0.13%" },
  { "label": "Previous Close", "value": 154.4, "delta": null },
  { "label": "Day High", "value": 155.48, "delta": null },
  { "label": "Day Low", "value": 155.1, "delta": null },
  { "label": "Volume", "value": 18250, "delta": null }
]
```

This example is a delayed Yahoo Finance quote. Tiles without a value (no previous close, no volume…) are left out.
