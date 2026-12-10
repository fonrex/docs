---
id: "risk"
title: "Risk Metrics API Reference"
sidebar_label: "Risk Metrics"
description: "Volatility, drawdown, value at risk, Calmar, Sharpe and Sortino of a listing, measured on its stored daily prices with the short-term rate of its currency"
---

# Risk Metrics API Reference

`GET /risk/{ticker}` measures the risk of a listing on the daily prices stored in your database: volatility, maximum drawdown, value at risk and expected shortfall, Calmar, Sharpe and Sortino. Nothing is fetched from a price source: ingest the prices first with `POST /historical/ingest` (see [Historical prices](./historical.md)).

| Route | What it does |
|---|---|
| `GET /risk/{ticker}` | The risk metrics of a listing over its last years of daily closes |

The same metrics are available as an [OpenBB widget](./openbb.md) (`fonrex_risk`) and as a Google Sheets formula (`=FONREX_RISK()`, see the [Google Sheets guide](../guides/google-sheets-connector.md)).

---

## <span className="api-method get">GET</span> `/risk/{ticker}`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `years` | integer | `3` | Years of daily closes measured, before the last close stored (1 to 10) |
| `confidence` | number | `0.95` | Confidence of the value at risk (0.5 to 0.999) |
| `currency` | string | — | Currency of the listing to read, when the ticker names several |
| `exchange` | string | — | Exchange of the listing to read |
| `isin` | string | — | Instrument of the listing to read, when several share a ticker |
| `force_refresh` | boolean | `false` | Measure again instead of returning the cached answer |

```bash
curl -s -H "X-API-KEY: $FONREX_API_KEY" "http://localhost:5000/risk/AIR.PA?years=3"
```

```json
{
  "ticker": "AIR.PA",
  "listing": { "ticker": "AIR.PA", "isin": "NL0000235190", "currency": "EUR", "exchange": "XPAR" },
  "years": 3,
  "start": "2023-11-28",
  "end": "2026-11-27",
  "returns": 766,
  "confidence": 0.95,
  "annualized_return": 0.1184,
  "annualized_volatility": 0.2457,
  "max_drawdown": { "value": -0.2963, "peak": "2024-03-28", "trough": "2024-09-11", "recovery": "2025-05-19" },
  "calmar_ratio": 0.3996,
  "historical_var": -0.0231,
  "historical_cvar": -0.0347,
  "gaussian_var": -0.0249,
  "gaussian_cvar": -0.0314,
  "sharpe_ratio": 0.4021,
  "sortino_ratio": 0.5712,
  "risk_free_rate": {
    "currency": "EUR",
    "source": "OECD, 3-month interbank rate (EA20)",
    "mean": 0.0298,
    "first_observation": "2023-11-01",
    "last_observation": "2026-09-01",
    "reason": null
  },
  "unit": "ratio",
  "warnings": []
}
```

The figures above are illustrative.

### What is measured

- **Every figure is a ratio** (`0.12` for 12 %). **Losses are negative**: the drawdown, the VaR and the CVaR are returns.
- **Returns** are simple daily returns between consecutive closes. They are measured on `adj_close` (dividends included) when every bar of the window has one; otherwise on the traded `close` of every bar, with a warning, so that the window never mixes the two bases.
- **Annualised return**: geometric, 252 trading days a year. **Annualised volatility**: the sample standard deviation of the daily returns × √252.
- **Maximum drawdown**: the deepest fall from a peak close, with the dates of the `peak`, the `trough` and the first close back at the peak (`recovery`, `null` when the price has not recovered).
- **Historical VaR**: the `1 − confidence` quantile of the daily returns; **historical CVaR** (expected shortfall): the mean of the returns at or below it. A 95 % daily VaR of `-0.023` means that 5 % of the days lost 2.3 % or more.
- **Gaussian VaR and CVaR**: the same measures on a normal distribution with the mean and standard deviation of the returns.
- **Calmar**: the annualised return divided by the absolute maximum drawdown.
- **Sharpe** and **Sortino**: computed on the excess return of each day over the risk-free rate of that day (an annual rate divided by 252). Sortino divides by the downside deviation below the risk-free rate.
- At least 61 daily closes are needed in the window (60 returns). A figure that cannot be measured (no variation, no drawdown, no risk-free rate) is `null`, never `NaN`.

### The risk-free rate of Sharpe and Sortino

The rate is a **short-term rate in the currency of the listing**, read day by day:

| Currency | Source | Frequency | A day without rate takes |
|---|---|---|---|
| USD | US Treasury par yield curve, 3-month maturity ([Treasury yield curves](./treasury-curves.md)) | Daily | The last day before it, at most 7 days earlier |
| GBP | SONIA of the Bank of England, monthly mean (since 1997) | Monthly | The last month stored, at most 3 months earlier |
| EUR, CHF, SEK, NOK, DKK, PLN, CZK, HUF, JPY, CAD, AUD… (24 currencies) | OECD, 3-month interbank rate of the area of the currency (`EA20` for the euro) | Monthly | The last month stored, at most 3 months earlier |

- A currency of minor unit is read as its major one: `GBX` (pence) as `GBP`.
- The OECD publishes a month about six weeks after its end, hence the 3 months carried. Its 3-month rate of the United Kingdom stopped in early 2026: the pound uses SONIA.
- **Without a rate, no fixed rate is used.** A currency without source (HKD, SGD…), or a day beyond the bounds above, gives `sharpe_ratio` and `sortino_ratio` = `null`, `risk_free_rate.reason` says why, and a warning is added. Every other metric is still measured. `DCF_RISK_FREE_RATE` is never used here: a wrong rate over several years would give a wrong ratio without saying so.
- `risk_free_rate.mean` is the mean annual rate over the days measured; `first_observation` and `last_observation` are the first and last day (USD) or month (OECD, SONIA) of the source that was used.

The OECD and Bank of England rates are stored in `macro_observations` and read again when they are older than `OECD_REFRESH_HOURS` / `BOE_REFRESH_HOURS` (24 by default). After a failed reading (refused, quota, no answer), the source is not asked again for `OECD_RETRY_MINUTES` / `BOE_RETRY_MINUTES` (15 by default) and the stored rates are used. The OECD allows about 60 downloads an hour. To load the rates in advance:

```bash
docker compose exec fonrex-api python scripts/load_short_rates.py                 # whole history the first time, then the last 24 months
docker compose exec fonrex-api python scripts/load_short_rates.py --source boe     # one source only: oecd, oecd_10y, boe or fred (the price-level index of the Ohlson score)
docker compose exec fonrex-api python scripts/load_short_rates.py --force          # even when read recently
```

### Cache and errors

- An answer is cached **6 hours** under a key holding every parameter. An ingestion of the ticker drops its cached answers. An answer without the rate of a currency that has a source (the source failed for a moment) is not cached.
- `404`: no listing for the ticker, or fewer than 61 daily closes stored in the window — the message says how many are stored.
- `422`: a series that cannot be measured (a close that is not positive).
- `503`: the database is unavailable or not at the latest migration, or the risk service did not start (no database, or the OECD or Treasury provider unavailable).
