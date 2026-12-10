---
id: "financetoolkit"
title: "用您的实例驱动 FinanceToolkit"
sidebar_label: "FinanceToolkit"
description: "在 notebook 中通过 HTTP API 和只读密钥，用您 Fonrex 实例的财务报表和价格为 FinanceToolkit 提供数据"
---

# 用您的实例驱动 FinanceToolkit

[FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) 根据财务报表和日线价格计算比率、模型和评分，这些数据通常从 Financial Modeling Prep 或 Yahoo Finance 下载。Fonrex 仓库中的一个小模块 `integrations/financetoolkit/fonrex_financetoolkit.py` 改为向它提供您实例中的数据：经 Fonrex 核对的财务报表（优先 SEC 或 ESEF 申报，其次是同一财年、同一货币的 Yahoo 数据）以及您已存储的价格。

该模块在 notebook 中运行，即 FinanceToolkit 运行的地方。它使用**只读密钥**读取您实例的 **HTTP API**，从不直接读取数据库（notebook 不在服务器上），并且只调用不写入任何数据的路由。该模块和 FinanceToolkit 都不在 API 镜像中：FinanceToolkit 不是 Fonrex 的依赖。

:::tip Fonrex 也计算同样的数字
`GET /ratios/{ticker}` 和 `GET /scores/{ticker}` 给出在 Fonrex 中计算的比率以及 Piotroski、Altman、Beneish 和 Ohlson 评分，并附有每个 `null` 的来源和原因（见[比率与评分](../api-reference/ratios-scores.md)）。如需 FinanceToolkit 的其他模型，或想在其数据框中工作，再使用 FinanceToolkit。
:::

## 准备

在 notebook 的环境中：

```bash
pip install financetoolkit httpx pandas
```

将 Fonrex 仓库中的 `integrations/financetoolkit/fonrex_financetoolkit.py` 复制到 notebook 旁边。它只需要 pandas，HTTP 客户端由您传入。然后为 notebook 提供一个只读密钥（`.env` 中的 `FONREX_READ_ONLY_API_KEYS`，见[配置](../getting-started/configuration.md)）。

该模块读取已存储的价格，不会下载任何价格。请先用完全访问密钥导入每个上市品种的日线价格：

```bash
curl -X POST -H "Authorization: Bearer <full-access key>" \
  "http://localhost:5000/historical/ingest?ticker=AAPL&resolution=1D"
```

## 使用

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

与 Fonrex 的路由一样，`listings` 用于在多个品种共用一个代码时选择其中一个：`fetch_inputs(client, ["AIR"], listings={"AIR": {"exchange": "XPAR"}})`。

**使用这些数字之前，请先阅读 `inputs.warnings`。** 它会列出 Fonrex 推导而非从申报中读取的科目（税前利润、总债务、负债合计……）、读取概念与上一年不同的科目、多年间更换货币的报表、银行或保险公司、货币不同的上市品种与报表，以及写为 0 的科目（见下文）。

## 模块读取的内容

| 路由 | 用途 |
|---|---|
| `GET /statements/{ticker}?years=…` | Fonrex 比率与评分读取的年度科目，每个科目附带来源（[参考](../api-reference/ratios-scores.md#get-statementsticker)） |
| `GET /ticker/{symbol}/history?interval=1D` | 该上市品种已存储的日线价格 |

它从不调用 `GET /eod/{ticker}`：该路由会导入一个尚无数据的上市品种，即使使用只读密钥，也会写入数据并请求数据提供方。

## 约定

- **名称。** 每个科目都按 FinanceToolkit 的标准化名称写入（`total_equity` 同时写为 `Total Shareholder Equity` 和 `Total Equity`），因此不需要 `format_location`。完整映射见模块中的 `LINE_NAMES`。
- **符号。** 资本支出、已付股息和股票回购为负数，与 FinanceToolkit 下载的报表一致。利息费用和折旧与摊销保持为正。Fonrex 本身将它们全部作为正数金额提供。
- **计算科目。** 营业成本、EBIT、EBITDA、自由现金流、净负债、现金及短期投资、商誉及无形资产按 Fonrex 的方式计算，且仅在所需科目齐全时计算。Fonrex 没有的科目会被省略，绝不置零，以下情况除外：
  - 未公布的短期投资在净负债中按零计，与 Fonrex 自身的比率一致；
  - `Preferred Stock`，以及未公布时的 `Minority Interest`，写为 **0**，相关年份列在 `warnings` 中。Fonrex 自身的企业价值和 P/B 不计优先股，且仅在少数股东权益已公布时才将其计入；没有这些科目，FinanceToolkit 无法计算这两个比率。对于有优先股或未公布少数股东权益的发行人，这些数字会因此产生偏差。
- **期间。** 各列为财年结束日。FinanceToolkit 用财年大部分时间所在的自然年标注每一列，并以该自然年末的价格计算市场比率；Fonrex 使用财年末价格。对于财年不在 12 月结束的发行人，估值比率会有所不同。`toolkit_kwargs()` 将 `start_date` 设为所读取的最早财年的开始日期（FinanceToolkit 默认只保留五年）。
- **货币。** 以便士（`GBX`）、`ZAC` 或 `ILA` 报价的价格会换算为主单位。价格和报表货币不同时不做换算，并会给出警告。
- **实例中没有数据的代码。** 没有已存储报表的代码（`/statements` 返回 404）会被省略；没有已存储价格的代码会得到空价格（NaN）而不是没有价格，因为只要缺少一个代码，FinanceToolkit 就会从 Yahoo 下载所有代码的价格。`warnings` 会说明是哪些代码。

## 仍会访问网络的部分

`toolkit_kwargs()` 传入 `api_key=""`、`use_cached_data=False` 和 `benchmark_ticker=None`：FinanceToolkit 没有 Financial Modeling Prep 订阅，不写缓存，也不下载基准指数，创建 `Toolkit` 时不会发出任何请求。

但第一个读取价格的数字（市值、P/E、Altman Z、风险或业绩指标）会使 FinanceToolkit **从 Yahoo Finance 下载美国国债收益率**，即使已提供价格。离线时该下载会静默失败：市场数字仍会计算，但 Sharpe 比率以及其他基于无风险利率的数字不会计算（此时它的消息为 `'Adj Close' is missing`，但这并不是原因）。无论上市品种的货币是什么，该利率都是美国利率：`GET /risk/{ticker}` 则基于上市品种自身货币的短期利率给出 Sharpe 比率（见[风险指标](../api-reference/risk.md)）。

## FinanceToolkit 无法基于这些报表计算的内容

FinanceToolkit 会记录缺少某个科目，并不给出数字，而不是给出错误的数字：

| FinanceToolkit 指标 | 所需科目 | Fonrex 中的对应 |
|---|---|---|
| Piotroski F-score | `Common Stock Issued` | `GET /scores/{ticker}`（股份标准基于股数） |
| 股息率 | 价格中的每股 `Dividends` | `GET /ratios/{ticker}`（`dividend_yield`，取自现金流量表） |
| 有形资产回报率、资产覆盖率 | `Goodwill`（公司未公布时） | — |
| 现金税率、已付利息比率、经营资金对债务比、经营盈利能力 | `Income Taxes Paid`、`Interest Paid`、`Stock Based Compensation`、`Deferred Tax Liabilities`、`Prepaids` | — |

`collect_valuation_ratios()` 会因股息率而整体失败：请逐个调用其比率（`toolkit.ratios.get_price_to_book_ratio()`、`get_enterprise_value()`、`get_ev_to_ebitda_ratio()`、`get_price_to_earnings_ratio()`）。

## 与 Fonrex 数字的差异

在相同的报表上，共有的数字误差在 1e-12 以内。差异来自 FinanceToolkit 的约定，而非数据：自然年末股价、股息率、净负债（Fonrex 还会扣除短期投资）、Piotroski 的股份标准，以及 Ohlson 的规模项（Fonrex：以美元计，并用美国 GNP 价格水平指数平减）。

在一个实例上用 FinanceToolkit 2.3.4 读取（2026 年 12 月）：苹果 2024 到 2026 财年的净利率、ROE、ROA、流动比率和负债权益比与 `GET /ratios/AAPL` 一致；其 P/E 仅因价格日期不同而有差异（2025 财年末为 34.22，自然年末为 36.42）。
