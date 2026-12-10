---
id: "ratios-scores"
title: "Ratios and Scores API Reference"
sidebar_label: "Ratios and Scores"
description: "Financial ratios, Piotroski, Altman, Beneish and Ohlson scores of a listing by fiscal year, and the statement lines they read, each with its source"
---

# Ratios and Scores API Reference

Three routes turn the annual statements stored in your database into the figures an investor reads first. Everything is computed in Fonrex, from the statements already stored: no route fetches a filing or asks a provider.

| Route | What it does |
|---|---|
| `GET /ratios/{ticker}` | Profitability, liquidity, efficiency, solvency and valuation ratios, by fiscal year |
| `GET /scores/{ticker}` | Piotroski F-score, Altman Z'' and original Z, Beneish M-score and Ohlson O-score, each with its components |
| `GET /statements/{ticker}` | The statement lines the ratios and scores read, each with its source, its concept and whether it is derived |

The ratios and scores are also available as [OpenBB widgets](./openbb.md) (`fonrex_ratios`, `fonrex_scores`) and as Google Sheets formulas (`=FONREX_RATIO()`, `=FONREX_SCORE()`, see the [Google Sheets guide](../guides/google-sheets-connector.md)). `/statements` feeds [FinanceToolkit](../guides/financetoolkit.md) in a notebook.

**Before the first call**, store the statements of the company: `GET /fundamental/deep?ticker=AAPL&refresh=true` (Yahoo), `POST /sec/AAPL/refresh` ([SEC filings](./sec-filings.md)) or `POST /esef/AIR.PA/refresh` ([ESEF filings](./esef-filings.md)). The valuation ratios also need the daily prices of the listing (`POST /historical/ingest`, see [Historical prices](./historical.md)), and Ohlson's size term the US price-level index (below).

---

## Common parameters

The three routes take the same parameters.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `years` | integer | `5` | Fiscal years given, most recent first (1 to 10) |
| `currency` | string | — | Currency of the listing to read, when the ticker names several |
| `exchange` | string | — | Exchange of the listing to read |
| `isin` | string | — | Instrument of the listing to read, when several share a ticker |
| `force_refresh` | boolean | `false` | `/ratios` and `/scores` only: compute again instead of returning the cached answer |

Every answer gives the `ticker`, the `listing` read, `years_asked`, `statements.filing` (`sec` or `esef` when a filing is stored, `null` otherwise), one entry per fiscal year in `years`, and the `warnings` of the whole answer. Each fiscal year gives its `period_end`, the `currency` of its statements, its `primary_source` (`sec`, `esef` or `yahoo`), `classified_balance_sheet` (`false` for a balance sheet without current and non-current totals: a bank, an insurer, a presentation by liquidity) and its own `warnings`.

## Where the lines come from

A fiscal year takes its lines from the **SEC filing**, else from the **ESEF filing** (never both), and a line the filing lacks from **Yahoo**, only for the same fiscal year (period ends within 7 days) and in the same currency. A figure whose lines come from two statement sources says so (`mixed_sources`).

- **Signs.** Capex, dividends paid, share repurchases, interest expense and D&A are taken as **positive amounts**, whatever the sign of the source; the tax keeps its sign.
- **Computed the same way for every source**, never read from Yahoo's columns: EBITDA (operating income + D&A), free cash flow (operating cash flow − capex), EBIT (the operating income), cost of revenue (revenue − gross profit), working capital, net debt (total debt − cash − short-term investments).
- **Derived lines.** A line no source publishes may be computed from the lines of one source, and is then named in `derived_inputs`: the income before tax (net income + tax), the total liabilities (equity and liabilities − equity, minority interests included), the total debt of a filing (borrowings + lease liabilities), the SG&A (selling + administrative expenses, never the administrative expenses alone). A line Yahoo gives for the same year is taken first.
- **Not published.** Short-term investments not published count as zero in the net debt, with a warning. Any other missing line leaves the figure `null` with `line_not_published` and the line in `missing`.
- **Concept changed.** A line read from another XBRL concept than the year before (Airbus's net PP&E with its right-of-use assets from 2024) is named in a warning. A Beneish index on that line is `null` (`concept_changed`).

## Conventions

- **Balances.** A flow over a balance (ROA, ROE, ROIC, turnovers, DSO, DIO, DPO) takes the **mean of the opening and closing balances**, so the first year stored has none (`no_previous_year`). Liquidity, solvency and valuation take the closing balance. A year has 365 days. Annual statements only.
- **Market value.** The traded close (not adjusted for dividends) of the last session at or before the fiscal year end, 7 days at most, in the major unit of its currency (pence divided into pounds), converted to the currency of the statements at the ECB rate of that day, times the **diluted** weighted average number of shares of the year (the basic one, said, when the diluted is not published). The years before a jump of the share count by 1.8 times or more get no market figure (`share_split_suspected`): the closes are adjusted for later splits, the shares of old filings are not.
- **Units.** Every figure is a number with its `unit`: `ratio` (`0.12` for 12 %), `times`, `days`, `amount` (in the currency of the statements), `score`, `probability`, `index` or `flag` (1 or 0).
- **Never `NaN`, never a default value.** A figure that cannot be measured is `null`, with its `reason`.

### Reasons of a `null`

| Reason | Meaning |
|---|---|
| `unclassified_balance_sheet` | No current and non-current totals (bank, insurer, presentation by liquidity) |
| `line_not_published` | A line the formula needs is in no source of the year; the lines are in `missing` |
| `concept_changed` | A line is read from another concept than the year before |
| `no_previous_year` | A mean balance or a change needs the fiscal year before, which is not stored |
| `zero_denominator` | The denominator is zero |
| `non_positive_income_before_tax` | A tax rate of a year with a loss (or nothing) before tax |
| `non_positive_amount` | A logarithm of an amount that is not positive |
| `no_price` | No traded close within 7 days before the fiscal year end |
| `no_fx_rate` | No ECB rate to convert the price or the amounts |
| `share_split_suspected` | The share count jumps as a split does |
| `no_shares` | No number of shares for the fiscal year |
| `financial_company` | A score estimated on non-financial companies, asked of a bank or an insurer |
| `missing_components` | A score whose components are not all measured |
| `currency_mismatch` | Inputs in two currencies that cannot be converted |

---

## <span className="api-method get">GET</span> `/ratios/{ticker}`

```bash
curl -s -H "X-API-KEY: $FONREX_API_KEY" "http://localhost:5000/ratios/AAPL?years=3"
```

```json
{
  "ticker": "AAPL",
  "listing": { "ticker": "AAPL", "isin": "US0378331005", "currency": "USD", "exchange": "XNAS" },
  "years_asked": 3,
  "statements": { "filing": "sec" },
  "years": [
    {
      "period_end": "2025-09-27",
      "currency": "USD",
      "primary_source": "sec",
      "classified_balance_sheet": true,
      "market": { "price": 255.46, "price_date": "2025-09-26", "fx_rate": 1.0, "shares": 15004697000, "shares_kind": "diluted", "reason": null },
      "profitability": {
        "net_margin": { "value": 0.2692, "unit": "ratio", "reason": null, "missing": [], "sources": ["sec"], "mixed_sources": false, "derived_inputs": [], "warnings": [] },
        "roe": { "value": 1.5191, "unit": "ratio", "reason": null, "missing": [], "sources": ["sec"], "mixed_sources": false, "derived_inputs": [], "warnings": [] }
      },
      "liquidity": { "current_ratio": { "value": 0.8933, "unit": "times", "reason": null, "missing": [], "sources": ["sec"], "mixed_sources": false, "derived_inputs": [], "warnings": [] } },
      "efficiency": { "dso": { "value": 35.1, "unit": "days", "reason": null, "missing": [], "sources": ["sec"], "mixed_sources": false, "derived_inputs": [], "warnings": [] } },
      "solvency": { "debt_to_equity": { "value": 1.3442, "unit": "times", "reason": null, "missing": [], "sources": ["sec"], "mixed_sources": false, "derived_inputs": ["total_debt"], "warnings": [] } },
      "valuation": { "pe": { "value": 34.22, "unit": "times", "reason": null, "missing": [], "sources": ["prices", "sec"], "mixed_sources": false, "derived_inputs": [], "warnings": [] } },
      "warnings": []
    }
  ],
  "warnings": []
}
```

The figures above are illustrative and each family is cut to one or two ratios: every ratio of the table below is in the answer, `null` with its reason when it cannot be measured. `market` gives the price of the fiscal year end in the currency of the listing, `fx_rate` the units of the statements' currency for one unit of the listing's, and `reason` when there is no market figure.

| Family | Key | Formula | Unit |
|---|---|---|---|
| `profitability` | `gross_margin`, `operating_margin`, `ebitda_margin`, `net_margin` | gross profit, operating income, EBITDA, net income / revenue | ratio |
| | `roa`, `roe` | net income / mean total assets, mean total equity | ratio |
| | `roic` | operating income × (1 − t) / (mean equity + mean total debt), `t` the effective tax rate bounded to [0, 1], 0 for a loss before tax | ratio |
| | `effective_tax_rate` | tax / income before tax | ratio |
| `liquidity` | `current_ratio`, `quick_ratio`, `cash_ratio` | current assets; cash + short-term investments + receivables; cash + short-term investments — over current liabilities | times |
| | `operating_cash_flow_ratio` | operating cash flow / current liabilities | times |
| `efficiency` | `asset_turnover`, `fixed_asset_turnover` | revenue / mean total assets, mean net PP&E | times |
| | `dso`, `dio`, `dpo` | mean receivables / revenue, mean inventory and mean payables / cost of revenue, × 365 | days |
| | `cash_conversion_cycle` | DSO + DIO − DPO | days |
| `solvency` | `debt_to_equity`, `debt_to_assets` | total debt / total equity, total assets | times |
| | `net_debt_to_ebitda` | net debt / EBITDA | times |
| | `interest_coverage` | operating income / interest expense | times |
| `valuation` | `market_cap` | price × exchange rate × shares | amount |
| | `pe` | price / (net income / shares), kept when negative | times |
| | `pb`, `ps` | market cap / total equity, revenue | times |
| | `enterprise_value` | market cap + total debt (+ minority interests when published) − cash − short-term investments | amount |
| | `ev_ebitda`, `ev_sales` | enterprise value / EBITDA, revenue | times |
| | `fcf_yield`, `dividend_yield` | free cash flow, dividends paid / market cap | ratio |

The liquidity ratios are `null` for an unclassified balance sheet. The dividend yield is read from the cash flow statement: no dividend per share is stored.

---

## <span className="api-method get">GET</span> `/scores/{ticker}`

```bash
curl -s -H "X-API-KEY: $FONREX_API_KEY" "http://localhost:5000/scores/AIR.PA?years=3"
```

```json
{
  "ticker": "AIR.PA",
  "listing": { "ticker": "AIR.PA", "isin": "NL0000235190", "currency": "EUR", "exchange": "XPAR" },
  "years_asked": 3,
  "statements": { "filing": "esef" },
  "years": [
    {
      "period_end": "2025-12-31",
      "currency": "EUR",
      "primary_source": "esef",
      "classified_balance_sheet": true,
      "piotroski": { "model": "piotroski_f_score", "value": 6.0, "reason": null, "zone": null, "probability": null, "components": { "roa_positive": { "value": 1.0, "unit": "flag", "reason": null, "missing": [], "sources": ["esef"], "mixed_sources": false, "derived_inputs": [], "warnings": [] } }, "notes": [] },
      "altman_z_double_prime": { "model": "z_double_prime", "value": 1.42, "reason": null, "zone": "grey", "probability": null, "components": {}, "notes": [] },
      "altman_z_original": { "model": "z_original", "value": 2.31, "reason": null, "zone": "grey", "probability": null, "components": {}, "notes": [] },
      "beneish": { "model": "beneish_m_score", "value": null, "reason": "missing_components", "zone": null, "probability": null, "components": { "depi": { "value": null, "unit": "index", "reason": "concept_changed", "missing": [], "sources": ["esef"], "mixed_sources": false, "derived_inputs": [], "warnings": [] } }, "notes": [] },
      "ohlson": { "model": "ohlson_o_score", "value": -6.12, "reason": null, "zone": "unlikely_bankrupt", "probability": 0.0022, "components": {}, "notes": [] },
      "warnings": []
    }
  ],
  "warnings": []
}
```

The figures above are illustrative and the components are cut: every score gives all of its components, each with its value, unit and reason. A score is given **only when every component is measured**; otherwise it is `null` with `missing_components`, and its components say which one is missing and why. **None of the scores applies to a bank or an insurer** (`financial_company`, told by Yahoo's sector "Financial Services") or to an unclassified balance sheet.

| Score | Components | Reading |
|---|---|---|
| `piotroski` — Piotroski (2000) F-score, 0 to 9, on three fiscal years | `roa_positive`, `operating_cash_flow_positive`, `roa_improved`, `accruals`, `leverage_decreased`, `current_ratio_improved`, `no_share_issuance`, `gross_margin_improved`, `asset_turnover_improved` (1 or 0) | The higher, the stronger |
| `altman_z_double_prime` — Altman, Hartzell and Peck (1995) Z'' | `working_capital_to_assets`, `retained_earnings_to_assets`, `ebit_to_assets`, `book_equity_to_liabilities` | `distress` below 1.10, `grey`, `safe` from 2.60 |
| `altman_z_original` — Altman (1968) Z, on the market value of equity | the first three, `market_equity_to_liabilities`, `sales_to_assets` | `distress` below 1.81, `grey`, `safe` from 2.99 |
| `beneish` — Beneish (1999) M-score, eight indices on two years | `dsri`, `gmi`, `aqi`, `sgi`, `depi`, `sgai`, `lvgi`, `tata` | `likely_manipulator` above −1.78 |
| `ohlson` — Ohlson (1980) O-score and its probability | `size`, `tlta`, `wcta`, `clca`, `oeneg`, `nita`, `futl`, `intwo`, `chin` | `likely_bankrupt` above a 0.038 probability |

What Fonrex chose, where the papers leave a choice or need a line that is not published:

- **Piotroski.** ROA and asset turnover are measured on the total assets at the beginning of the year, leverage on the mean total assets, and the net income stands for the income before extraordinary items. The share criterion scores 1 when the **basic weighted number of shares did not rise**: no published line tells an equity offering from the shares of employee plans (measured on the SEC filers above 10 billion dollars), so a small dilution from share plans scores 0.
- **Altman.** Both scores are given, without guessing the industry: Z'' (book equity, no sales term) applies to any non-financial company, the original Z was estimated on US public manufacturers and needs a share price. EBIT is the operating income.
- **Beneish.** DEPI reads the D&A (the depreciation alone is not kept apart), TATA the total accruals from the cash flow statement (net income − operating cash flow). An index whose line is read from another concept than the year before is `null` (`concept_changed`): the change of scope would read as a change of the business.
- **Ohlson.** The size term is, as Ohlson writes, the log of the total assets **in US dollars** (converted at the ECB rate of the year end) over the **US GNP price-level index** of the year before the balance sheet date, 1968 = 100. The index is read from FRED (series `A001RD3A086NBEA`, free, no key) and stored in `macro_observations`; `GET /scores` reads it again when it is older than `FRED_REFRESH_HOURS`. When the year is not published yet (the BEA publishes it about nine months after its end), the year before is taken and the notes say so. **Without the index**, the total assets are taken undeflated: the score then sits about 2.7 below Ohlson's scale and is given **without zone**, the notes saying why. To load the index in advance:

```bash
docker compose exec fonrex-api python scripts/load_short_rates.py --source fred
```

---

## <span className="api-method get">GET</span> `/statements/{ticker}`

The lines the ratios and scores read, year by year: for a notebook, a spreadsheet, or to check a ratio by hand. The [FinanceToolkit guide](../guides/financetoolkit.md) builds its inputs from this route.

```bash
curl -s -H "X-API-KEY: $FONREX_API_KEY" "http://localhost:5000/statements/AIR.PA?years=2"
```

```json
{
  "ticker": "AIR.PA",
  "listing": { "ticker": "AIR.PA", "isin": "NL0000235190", "currency": "EUR", "exchange": "XPAR" },
  "years_asked": 2,
  "statements": { "filing": "esef" },
  "financial_company": false,
  "signs": "Payments and expenses (capex, dividends_paid, stock_repurchases, interest_expense, depreciation_amortization) are positive amounts; the tax keeps its sign.",
  "years": [
    {
      "period_end": "2025-12-31",
      "currency": "EUR",
      "primary_source": "esef",
      "classified_balance_sheet": true,
      "lines": {
        "income_before_tax": { "value": 6189000000.0, "source": "esef", "concept": "net_income + tax_provision", "derived": true },
        "ppe_net": { "value": 18913000000.0, "source": "esef", "concept": "PropertyPlantAndEquipmentIncludingRightofuseAssets", "derived": false },
        "revenue": { "value": 73420000000.0, "source": "esef", "concept": "Revenue", "derived": false }
      },
      "concept_changes": {},
      "warnings": []
    }
  ],
  "warnings": []
}
```

The figures above are illustrative and `lines` is cut. A line absent from `lines` is not published by any source of the year. `concept` is the XBRL concept read (for a derived line, the concepts or lines it is computed from; `null` for a Yahoo line); `concept_changes` gives, for each line read from another concept than the year before, the `previous` and `current` concept. `financial_company` is `true` for a bank or an insurer.

---

## Cache and errors

- `/ratios` and `/scores` are cached **24 hours** under a key holding every parameter; an ingestion of the ticker drops them, a reading of the SEC or of the ESEF does not (use `force_refresh=true`). An answer whose market figures lack an exchange rate, or whose Ohlson score lacks the price-level index, is not cached.
- `/statements` is **not cached**: nothing would drop a cached answer when the statements are enriched again.
- `404`: no listing for the ticker, or no annual statements stored — the message gives the calls that store them.
- `503`: the database is unavailable or not at the latest migration.

## Compared with FinanceToolkit

On the same fixed statements, the figures match those of [FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) 2.3.4 within 1e-12. FinanceToolkit is not a dependency of Fonrex: its figures were written once into the tests. The differences are deliberate, each covered by a test: the share price of the fiscal year end (FinanceToolkit: of the calendar year end), the dividend yield from the cash flow statement, the net debt net of short-term investments, Piotroski's share criterion, and Ohlson's size in US dollars deflated by the GNP price-level index.
