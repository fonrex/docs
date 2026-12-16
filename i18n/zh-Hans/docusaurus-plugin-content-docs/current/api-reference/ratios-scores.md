---
id: "ratios-scores"
title: "比率与评分 API 参考"
sidebar_label: "比率与评分"
description: "按财年计算的上市品种财务比率，Piotroski、Altman、Beneish 和 Ohlson 评分，以及它们读取的财务报表科目及其来源"
---

# 比率与评分 API 参考

三个路由把数据库中已存储的年度财务报表转化为投资者最先查看的数字。全部计算都在 Fonrex 内完成，基于已存储的报表：任何路由都不会下载申报文件，也不会请求数据提供方。

| 路由 | 作用 |
|---|---|
| `GET /ratios/{ticker}` | 按财年计算的盈利能力、流动性、营运效率、偿债能力和估值比率 |
| `GET /scores/{ticker}` | Piotroski F-score、Altman Z'' 与原始 Z、Beneish M-score 和 Ohlson O-score，各自附带其组成项 |
| `GET /statements/{ticker}` | 比率与评分读取的报表科目，每个科目附带来源、概念以及是否为推导值 |

比率与评分同样可以作为 [OpenBB 组件](./openbb.md)（`fonrex_ratios`、`fonrex_scores`）和 Google Sheets 公式（`=FONREX_RATIO()`、`=FONREX_SCORE()`，见 [Google Sheets 指南](../guides/google-sheets-connector.md)）使用。`/statements` 为 notebook 中的 [FinanceToolkit](../guides/financetoolkit.md) 提供数据。

**首次调用之前**，请先存储公司的财务报表：`GET /fundamental/deep?ticker=AAPL&refresh=true`（Yahoo）、`POST /sec/AAPL/refresh`（[SEC 申报](./sec-filings.md)）或 `POST /esef/AIR.PA/refresh`（[ESEF 报告](./esef-filings.md)）。估值比率还需要该上市品种的日线价格（`POST /historical/ingest`，见[历史价格](./historical.md)），Ohlson 的规模项还需要美国价格水平指数（见下文）。

---

## 公共参数

三个路由接受相同的参数。

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `years` | 整数 | `5` | 返回的财年数，最近的在前（1 到 10） |
| `currency` | 字符串 | — | 当代码对应多个上市品种时，要读取的上市品种的货币 |
| `exchange` | 字符串 | — | 要读取的上市品种的交易所 |
| `isin` | 字符串 | — | 当多个品种共用一个代码时，要读取的上市品种的证券 |
| `force_refresh` | 布尔值 | `false` | 仅限 `/ratios` 和 `/scores`：重新计算，而不是返回缓存的结果 |

每个响应给出 `ticker`、所读取的上市品种 `listing`、`years_asked`、`statements.filing`（存有申报时为 `sec` 或 `esef`，否则为 `null`）、`years` 中每个财年一项，以及整个响应的 `warnings`。每个财年给出其 `period_end`、报表货币 `currency`、主要来源 `primary_source`（`sec`、`esef` 或 `yahoo`）、`classified_balance_sheet`（资产负债表没有流动与非流动合计时为 `false`：银行、保险公司、按流动性列报的公司）以及自身的 `warnings`。

## 科目从何而来

一个财年的科目取自 **SEC 申报**，否则取自 **ESEF 报告**（二者不会同时使用）；申报中缺少的科目取自 **Yahoo**，但仅限同一财年（期末相差不超过 7 天）且货币相同。若一个数字的科目来自两个报表来源，会予以说明（`mixed_sources`）。

- **符号。** 资本支出、已付股息、股票回购、利息费用以及折旧与摊销一律按**正数金额**处理，不论来源中的符号如何；所得税保留其符号。
- **对所有来源采用相同算法**，从不读取 Yahoo 的对应列：EBITDA（营业利润 + 折旧与摊销）、自由现金流（经营现金流 − 资本支出）、EBIT（即营业利润）、营业成本（营业收入 − 毛利）、营运资本、净负债（总债务 − 现金 − 短期投资）。
- **推导科目。** 没有任何来源公布的科目可以由同一来源的科目计算得出，并会在 `derived_inputs` 中列出：税前利润（净利润 + 所得税）、负债合计（负债和权益总计 − 权益，含少数股东权益）、申报中的总债务（借款 + 租赁负债）、销售及管理费用（销售费用 + 管理费用，绝不只用管理费用）。若 Yahoo 对同一财年给出了该科目，则优先采用。
- **未公布。** 未公布的短期投资在净负债中按零计，并附警告。其他缺失的科目会使数字为 `null`，原因为 `line_not_published`，缺失科目列在 `missing` 中。
- **概念变化。** 若某科目读取的 XBRL 概念与上一年不同（空客自 2024 年起的不动产、厂房及设备净额包含使用权资产），会在警告中说明。基于该科目的 Beneish 指数为 `null`（`concept_changed`）。

## 约定

- **余额。** 流量与余额之比（ROA、ROE、ROIC、周转率、DSO、DIO、DPO）采用**期初与期末余额的平均值**，因此存储的第一个财年没有这些比率（`no_previous_year`）。流动性、偿债能力和估值采用期末余额。一年按 365 天计。仅限年度报表。
- **市值。** 财年结束日当天或之前最后一个交易日的成交收盘价（未按股息调整），最多往前 7 天，以其货币的主单位计（便士换算为英镑），按当日 ECB 汇率换算为报表货币，再乘以该财年的**稀释**加权平均股数（未公布稀释股数时使用基本股数，并予以说明）。股数跳升 1.8 倍或以上之前的财年没有市场数据（`share_split_suspected`）：收盘价已按之后的拆股调整，而旧申报中的股数没有。
- **单位。** 每个数字都带有 `unit`：`ratio`（12 % 为 `0.12`）、`times`、`days`、`amount`（报表货币）、`score`、`probability`、`index` 或 `flag`（1 或 0）。
- **绝不返回 `NaN`，也绝不使用默认值。** 无法计算的数字为 `null`，并给出 `reason`。

### `null` 的原因

| 原因 | 含义 |
|---|---|
| `unclassified_balance_sheet` | 没有流动与非流动合计（银行、保险公司、按流动性列报） |
| `line_not_published` | 公式所需的科目不在该财年的任何来源中；缺失科目列在 `missing` 中 |
| `concept_changed` | 某科目读取的概念与上一年不同 |
| `no_previous_year` | 平均余额或变化需要上一财年，但未存储 |
| `zero_denominator` | 分母为零 |
| `non_positive_income_before_tax` | 税前亏损（或为零）年度的税率 |
| `non_positive_amount` | 对非正金额取对数 |
| `no_price` | 财年结束前 7 天内没有成交收盘价 |
| `no_fx_rate` | 没有用于换算价格或金额的 ECB 汇率 |
| `share_split_suspected` | 股数出现类似拆股的跳变 |
| `no_shares` | 该财年没有股数 |
| `financial_company` | 基于非金融公司估计的评分被用于银行或保险公司 |
| `missing_components` | 评分的组成项未全部算出 |
| `currency_mismatch` | 输入数据为两种无法换算的货币 |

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

以上数字仅为示例，每个类别只保留了一两个比率：下表中的每个比率都会出现在响应中，无法计算时为 `null` 并附原因。`market` 给出以上市品种货币计的财年末价格，`fx_rate` 为一单位上市品种货币对应的报表货币单位数，没有市场数据时给出 `reason`。

| 类别 | 键 | 公式 | 单位 |
|---|---|---|---|
| `profitability` | `gross_margin`、`operating_margin`、`ebitda_margin`、`net_margin` | 毛利、营业利润、EBITDA、净利润 / 营业收入 | ratio |
| | `roa`、`roe` | 净利润 / 平均总资产、平均权益 | ratio |
| | `roic` | 营业利润 × (1 − t) / (平均权益 + 平均总债务)，`t` 为限定在 [0, 1] 的实际税率，税前亏损时为 0 | ratio |
| | `effective_tax_rate` | 所得税 / 税前利润 | ratio |
| `liquidity` | `current_ratio`、`quick_ratio`、`cash_ratio` | 流动资产；现金 + 短期投资 + 应收账款；现金 + 短期投资——除以流动负债 | times |
| | `operating_cash_flow_ratio` | 经营现金流 / 流动负债 | times |
| `efficiency` | `asset_turnover`、`fixed_asset_turnover` | 营业收入 / 平均总资产、平均不动产厂房设备净额 | times |
| | `dso`、`dio`、`dpo` | 平均应收账款 / 营业收入，平均存货和平均应付账款 / 营业成本，× 365 | days |
| | `cash_conversion_cycle` | DSO + DIO − DPO | days |
| `solvency` | `debt_to_equity`、`debt_to_assets` | 总债务 / 权益、总资产 | times |
| | `net_debt_to_ebitda` | 净负债 / EBITDA | times |
| | `interest_coverage` | 营业利润 / 利息费用 | times |
| `valuation` | `market_cap` | 价格 × 汇率 × 股数 | amount |
| | `pe` | 价格 / (净利润 / 股数)，为负时保留 | times |
| | `pb`、`ps` | 市值 / 权益、营业收入 | times |
| | `enterprise_value` | 市值 + 总债务（+ 已公布的少数股东权益）− 现金 − 短期投资 | amount |
| | `ev_ebitda`、`ev_sales` | 企业价值 / EBITDA、营业收入 | times |
| | `fcf_yield`、`dividend_yield` | 自由现金流、已付股息 / 市值 | ratio |

对于未分类的资产负债表，流动性比率为 `null`。股息率取自现金流量表：系统不存储每股股息。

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

以上数字仅为示例，组成项有所删减：每个评分都会给出全部组成项，各自附带数值、单位和原因。**只有当所有组成项都算出时**才给出评分；否则评分为 `null`，原因为 `missing_components`，组成项会说明缺少哪一项及原因。**所有评分都不适用于银行或保险公司**（`financial_company`，依据 Yahoo 的 "Financial Services" 行业判断），也不适用于未分类的资产负债表。

| 评分 | 组成项 | 解读 |
|---|---|---|
| `piotroski`——Piotroski (2000) F-score，0 到 9，基于三个财年 | `roa_positive`、`operating_cash_flow_positive`、`roa_improved`、`accruals`、`leverage_decreased`、`current_ratio_improved`、`no_share_issuance`、`gross_margin_improved`、`asset_turnover_improved`（1 或 0） | 越高越稳健 |
| `altman_z_double_prime`——Altman、Hartzell 和 Peck (1995) Z'' | `working_capital_to_assets`、`retained_earnings_to_assets`、`ebit_to_assets`、`book_equity_to_liabilities` | 低于 1.10 为 `distress`，`grey`，2.60 及以上为 `safe` |
| `altman_z_original`——Altman (1968) Z，基于权益市值 | 前三项、`market_equity_to_liabilities`、`sales_to_assets` | 低于 1.81 为 `distress`，`grey`，2.99 及以上为 `safe` |
| `beneish`——Beneish (1999) M-score，基于两个财年的八个指数 | `dsri`、`gmi`、`aqi`、`sgi`、`depi`、`sgai`、`lvgi`、`tata` | 高于 −1.78 为 `likely_manipulator` |
| `ohlson`——Ohlson (1980) O-score 及其概率 | `size`、`tlta`、`wcta`、`clca`、`oeneg`、`nita`、`futl`、`intwo`、`chin` | 概率高于 0.038 为 `likely_bankrupt` |

在论文留有选择余地或需要未公布科目之处，Fonrex 的选择如下：

- **Piotroski。** ROA 和资产周转率以年初总资产计算，杠杆以平均总资产计算，并以净利润代替非经常性项目前利润。股份标准在**基本加权股数未增加**时记 1 分：没有任何公布科目能区分股权融资与员工持股计划发行的股份（基于资产超过 100 亿美元的 SEC 申报公司测算），因此股权激励带来的小幅稀释记 0 分。
- **Altman。** 两个评分都给出，不去猜测行业：Z''（账面权益，无销售项）适用于任何非金融公司；原始 Z 基于美国上市制造企业估计，需要股价。EBIT 即营业利润。
- **Beneish。** DEPI 使用折旧与摊销（折旧未单独保存），TATA 使用现金流量表的总应计（净利润 − 经营现金流）。若某指数所用科目的概念与上一年不同，则该指数为 `null`（`concept_changed`）：口径变化会被误读为业务变化。
- **Ohlson。** 规模项按 Ohlson 的定义，为**以美元计**的总资产（按财年末 ECB 汇率换算）除以资产负债表日前一年的**美国 GNP 价格水平指数**（1968 = 100）后的对数。该指数取自 FRED（序列 `A001RD3A086NBEA`，免费，无需密钥），存于 `macro_observations`；当其早于 `FRED_REFRESH_HOURS` 时，`GET /scores` 会重新读取。若该年份尚未公布（BEA 约在年末后九个月公布），则采用前一年，并在 notes 中说明。**没有该指数时**，总资产不做平减：评分会比 Ohlson 的尺度低约 2.7，并且**不给出区间**，notes 中会说明原因。预先加载该指数：

```bash
docker compose exec fonrex-api python scripts/load_short_rates.py --source fred
```

---

## <span className="api-method get">GET</span> `/statements/{ticker}`

比率与评分逐年读取的科目：可用于 notebook、电子表格，或手工核对某个比率。[FinanceToolkit 指南](../guides/financetoolkit.md)基于此路由构建其输入数据。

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

以上数字仅为示例，`lines` 有所删减。`lines` 中没有的科目表示该财年没有任何来源公布。`concept` 为读取的 XBRL 概念（推导科目则为计算所用的概念或科目；Yahoo 科目为 `null`）；`concept_changes` 针对每个读取概念与上一年不同的科目，给出之前的概念 `previous` 和当前的概念 `current`。银行或保险公司的 `financial_company` 为 `true`。

---

## 缓存与错误

- `/ratios` 和 `/scores` 以包含所有参数的键缓存 **24 小时**；导入该代码的价格会清除缓存，读取 SEC 或 ESEF 则不会（请使用 `force_refresh=true`）。市场数据缺少汇率，或 Ohlson 评分缺少价格水平指数的响应不会被缓存。
- `/statements` **不缓存**：报表重新补全时，没有任何机制会清除已缓存的响应。
- `404`：该代码没有上市品种，或没有存储年度财务报表——错误信息会给出存储报表的调用方式。
- `503`：数据库不可用或未处于最新迁移版本。

## 与 FinanceToolkit 的比较

在相同的固定报表上，这些数字与 [FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) 2.3.4 的结果误差在 1e-12 以内。FinanceToolkit 不是 Fonrex 的依赖：它的数字只在测试中写入过一次。差异是有意为之的，每一处都有测试覆盖：采用财年末股价（FinanceToolkit：自然年末）、股息率取自现金流量表、净负债扣除短期投资、Piotroski 的股份标准，以及以美元计并用 GNP 价格水平指数平减的 Ohlson 规模项。
