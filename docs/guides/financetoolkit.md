---
id: "financetoolkit"
title: "FinanceToolkit from Your Instance"
sidebar_label: "FinanceToolkit"
description: "Feed FinanceToolkit in a notebook with the statements and prices of your Fonrex instance, read through the HTTP API with a read-only key"
---

# FinanceToolkit from Your Instance

[FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) computes ratios, models and scores from statements and daily prices, which it usually downloads from Financial Modeling Prep or Yahoo Finance. A small helper of the Fonrex repository, `integrations/financetoolkit/fonrex_financetoolkit.py`, gives it the data of your instance instead: the statements Fonrex has checked (the SEC or ESEF filing first, then Yahoo for the same year and currency) and your stored prices.

The helper runs in a notebook, wherever FinanceToolkit runs. It reads the **HTTP API** of your instance with a **read-only key**, never the database (the notebook is not on the server), and calls only routes that write nothing. Neither the helper nor FinanceToolkit is in the API image: FinanceToolkit is not a dependency of Fonrex.

:::tip Fonrex computes the same figures
`GET /ratios/{ticker}` and `GET /scores/{ticker}` give the ratios and the Piotroski, Altman, Beneish and Ohlson scores computed in Fonrex, with the source and the reason of every `null` (see [Ratios and scores](../api-reference/ratios-scores.md)). Use FinanceToolkit for its other models, or to work in its frames.
:::

## Set-up

In the notebook's environment:

```bash
pip install financetoolkit httpx pandas
```

Copy `integrations/financetoolkit/fonrex_financetoolkit.py` of the Fonrex repository next to the notebook. It needs pandas only, and you pass it the HTTP client. Then give the notebook a read-only key (`FONREX_READ_ONLY_API_KEYS` in `.env`, see [Configuration](../getting-started/configuration.md)).

The helper reads the prices already stored and fetches none. Ingest the daily prices of each listing beforehand, with a full-access key:

```bash
curl -X POST -H "Authorization: Bearer <full-access key>" \
  "http://localhost:5000/historical/ingest?ticker=AAPL&resolution=1D"
```

## Use

```python
import httpx
from financetoolkit import Toolkit
from fonrex_financetoolkit import fetch_inputs

headers = {"Authorization": "Bearer <read-only key>"}
with httpx.Client(base_url="http://localhost:5000", headers=headers, timeout=60) as client:
    inputs = fetch_inputs(client, ["AAPL", "MSFT"], years=10)

for warning in inputs.warnings:
    print(warning)

toolkit = Toolkit(**inputs.toolkit_kwargs())
toolkit.ratios.collect_profitability_ratios()
toolkit.models.get_altman_z_score()
```

`listings` chooses one listing of a ticker shared by several, as the routes of Fonrex do: `fetch_inputs(client, ["AIR"], listings={"AIR": {"exchange": "XPAR"}})`.

**Read `inputs.warnings` before using the figures.** They name the lines Fonrex derived rather than read from a filing (income before tax, total debt, total liabilities…), the lines read from another concept than the year before, statements that change currency over the years, a bank or an insurer, a listing and statements in two currencies, and the lines written as 0 (below).

## What the helper reads

| Route | What for |
|---|---|
| `GET /statements/{ticker}?years=…` | The annual lines the ratios and scores of Fonrex read, each with its source ([reference](../api-reference/ratios-scores.md#get-statementsticker)) |
| `GET /ticker/{symbol}/history?interval=1D` | The daily prices stored for the listing |

It never calls `GET /eod/{ticker}`: that route ingests a listing it holds nothing of, which is a write and a provider request, even with a read-only key.

## Conventions

- **Names.** Each line is written under FinanceToolkit's normalized names (`total_equity` becomes both `Total Shareholder Equity` and `Total Equity`), so no `format_location` is needed. The full map is `LINE_NAMES` in the helper.
- **Signs.** Capital expenditure, dividends paid and shares repurchased are negative, as in the statements FinanceToolkit downloads. Interest expense and D&A stay positive. Fonrex itself serves them all as positive amounts.
- **Computed lines.** Cost of goods sold, EBIT, EBITDA, free cash flow, net debt, cash and short-term investments, goodwill and intangibles are computed the way Fonrex does, and only when every line they need is there. A line Fonrex does not have is left out, never set to zero, with these exceptions:
  - short-term investments that are not published count as zero in the net debt, as in Fonrex's own ratios;
  - `Preferred Stock`, and `Minority Interest` when not published, are written as **0**, the years named in `warnings`. Fonrex's own enterprise value and P/B leave the preferred stock out and add minority interests only when published; FinanceToolkit computes neither ratio without these lines. For an issuer with preferred shares, or unpublished minority interests, those figures are off by them.
- **Periods.** The columns are the fiscal year ends. FinanceToolkit labels each with the calendar year most of the fiscal year falls in, and values its market ratios at the price of that calendar year end; Fonrex uses the price of the fiscal year end. For an issuer whose fiscal year does not end in December, the valuation ratios differ. `toolkit_kwargs()` sets `start_date` to the start of the earliest fiscal year read (FinanceToolkit keeps five years by default).
- **Currencies.** Prices quoted in pence (`GBX`), `ZAC` or `ILA` are divided into the major unit. Prices and statements in two currencies are not converted, and a warning says so.
- **A ticker the instance has nothing of.** A ticker without stored statements (`/statements` answers 404) is left out; a ticker without stored prices gets empty prices (NaN) rather than none, because FinanceToolkit downloads the prices of every ticker from Yahoo when one is missing. `warnings` says which.

## What still reaches the network

`toolkit_kwargs()` passes `api_key=""`, `use_cached_data=False` and `benchmark_ticker=None`: FinanceToolkit has no Financial Modeling Prep plan, writes no cache and downloads no benchmark, and creating the `Toolkit` asks nothing.

But the first figure that reads the prices (a market capitalization, a P/E, an Altman Z, a risk or performance figure) makes FinanceToolkit **download the US Treasury yields from Yahoo Finance**, even with the prices supplied. Offline, the download fails quietly: the market figures are still computed, but the Sharpe ratio and the other figures on a risk-free rate are not (its message then says `'Adj Close' is missing`, which is not the cause). Whatever the listing's currency, that rate is the US one: `GET /risk/{ticker}` gives a Sharpe ratio on the short-term rate of the listing's own currency (see [Risk metrics](../api-reference/risk.md)).

## What FinanceToolkit cannot compute from these statements

FinanceToolkit logs that a line is missing and gives no figure, rather than a wrong one:

| FinanceToolkit figure | Line it needs | From Fonrex |
|---|---|---|
| Piotroski F-score | `Common Stock Issued` | `GET /scores/{ticker}` (share criterion on the share count) |
| Dividend yield | `Dividends` per share in the prices | `GET /ratios/{ticker}` (`dividend_yield`, from the cash flow statement) |
| Return on tangible assets, asset coverage | `Goodwill`, when the company publishes none | — |
| Cash tax rate, interest paid ratios, funds from operations to debt, operating profitability | `Income Taxes Paid`, `Interest Paid`, `Stock Based Compensation`, `Deferred Tax Liabilities`, `Prepaids` | — |

`collect_valuation_ratios()` fails as a whole on its dividend yield: call its ratios one by one (`toolkit.ratios.get_price_to_book_ratio()`, `get_enterprise_value()`, `get_ev_to_ebitda_ratio()`, `get_price_to_earnings_ratio()`).

## Differences from the figures of Fonrex

On the same statements, the shared figures match within 1e-12. The differences come from FinanceToolkit's conventions, not from the data: the share price of the calendar year end, the dividend yield, the net debt (Fonrex also subtracts the short-term investments), Piotroski's share criterion, and Ohlson's size term (Fonrex: in US dollars, deflated by the US GNP price-level index).

Read on an instance with FinanceToolkit 2.3.4 (December 2026): Apple's net margin, ROE, ROA, current ratio and debt to equity of fiscal years 2024 to 2026 were those of `GET /ratios/AAPL`; its P/E differed by the price date only (34.22 at the fiscal year end of 2025, 36.42 at the calendar year end).
