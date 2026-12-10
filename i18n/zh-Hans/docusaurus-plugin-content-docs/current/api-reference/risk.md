---
id: "risk"
title: "风险指标 API 参考"
sidebar_label: "风险指标"
description: "基于已存储的日线价格及其货币的短期利率，计算上市品种的波动率、回撤、风险价值、Calmar、Sharpe 和 Sortino"
---

# 风险指标 API 参考

`GET /risk/{ticker}` 基于数据库中已存储的日线价格衡量一个上市品种的风险：波动率、最大回撤、风险价值（VaR）和预期损失（CVaR）、Calmar、Sharpe 和 Sortino。不会向任何价格来源请求数据：请先用 `POST /historical/ingest` 导入价格（见[历史价格](./historical.md)）。

| 路由 | 作用 |
|---|---|
| `GET /risk/{ticker}` | 一个上市品种最近若干年日线收盘价的风险指标 |

同样的指标也可以作为 [OpenBB 组件](./openbb.md)（`fonrex_risk`）和 Google Sheets 公式（`=FONREX_RISK()`，见 [Google Sheets 指南](../guides/google-sheets-connector.md)）使用。

---

## <span className="api-method get">GET</span> `/risk/{ticker}`

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `years` | 整数 | `3` | 计算所用的日线收盘年数，从最后一个已存储收盘价往前算（1 到 10） |
| `confidence` | 数字 | `0.95` | 风险价值的置信水平（0.5 到 0.999） |
| `currency` | 字符串 | — | 当一个代码对应多个上市品种时，要读取的上市品种的货币 |
| `exchange` | 字符串 | — | 要读取的上市品种的交易所 |
| `isin` | 字符串 | — | 当多个金融工具共用一个代码时，要读取的金融工具 |
| `force_refresh` | 布尔值 | `false` | 重新计算，而不是返回缓存中的结果 |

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

以上数字仅为示例。

### 计算内容 {#what-is-measured}

- **所有数字都是比率**（12 % 写作 `0.12`）。**损失为负数**：回撤、VaR 和 CVaR 都是收益率。
- **收益率**是相邻收盘价之间的简单日收益率。当窗口内每根 K 线都有 `adj_close`（含股息）时，使用 `adj_close`；否则使用每根 K 线的成交收盘价 `close`，并给出警告，确保窗口内不会混用两种基准。
- **年化收益率**：几何平均，每年 252 个交易日。**年化波动率**：日收益率的样本标准差 × √252。
- **最大回撤**：从某个高点收盘价起的最大跌幅，并给出高点（`peak`）、低点（`trough`）以及首次回到高点的日期（`recovery`，价格尚未恢复时为 `null`）。
- **历史 VaR**：日收益率的 `1 − confidence` 分位数；**历史 CVaR**（预期损失）：小于或等于该分位数的收益率的平均值。95 % 的日 VaR 为 `-0.023` 表示 5 % 的交易日亏损 2.3 % 或更多。
- **高斯 VaR 和 CVaR**：在与收益率均值和标准差相同的正态分布上计算的同样指标。
- **Calmar**：年化收益率除以最大回撤的绝对值。
- **Sharpe** 和 **Sortino**：基于每天相对当天无风险利率的超额收益计算（年利率除以 252）。Sortino 除以低于无风险利率的下行偏差。
- 窗口内至少需要 61 个日线收盘价（60 个收益率）。无法计算的数字（没有波动、没有回撤、没有无风险利率）为 `null`，绝不会是 `NaN`。

### Sharpe 和 Sortino 的无风险利率 {#the-risk-free-rate-of-sharpe-and-sortino}

该利率是**上市品种所用货币的短期利率**，逐日读取：

| 货币 | 来源 | 频率 | 没有利率的一天取 |
|---|---|---|---|
| USD | 美国财政部平价收益率曲线，3 个月期限（[美国国债收益率曲线](./treasury-curves.md)） | 每日 | 之前最近一天的利率，最多 7 天前 |
| GBP | 英格兰银行 SONIA 月均值（自 1997 年起） | 每月 | 最近一个已存储月份，最多 3 个月前 |
| EUR、CHF、SEK、NOK、DKK、PLN、CZK、HUF、JPY、CAD、AUD…（24 种货币） | OECD，该货币所在区域的 3 个月银行间利率（欧元为 `EA20`） | 每月 | 最近一个已存储月份，最多 3 个月前 |

- 以辅币计价的货币按其主币读取：`GBX`（便士）按 `GBP` 读取。
- OECD 在月末约六周后才公布当月数据，因此最多沿用 3 个月。它的英国 3 个月利率已于 2026 年初停止：英镑使用 SONIA。
- **没有利率时，不使用任何固定利率。** 没有来源的货币（HKD、SGD…），或超出上述范围的日子，`sharpe_ratio` 和 `sortino_ratio` 为 `null`；`risk_free_rate.reason` 说明原因，并会添加一条警告。其他指标照常计算。这里绝不使用 `DCF_RISK_FREE_RATE`：在数年里使用错误的利率，会在不提示的情况下得出错误的比率。
- `risk_free_rate.mean` 是所计算各天的平均年利率；`first_observation` 和 `last_observation` 是所用来源的第一天和最后一天（USD）或第一个和最后一个月份（OECD、SONIA）。

OECD 和英格兰银行的利率存储在 `macro_observations` 中，当超过 `OECD_REFRESH_HOURS` / `BOE_REFRESH_HOURS` 小时（默认 24）时会重新读取。读取失败后（被拒绝、超出配额、无响应），在 `OECD_RETRY_MINUTES` / `BOE_RETRY_MINUTES` 分钟内（默认 15）不会再次请求该来源，并使用已存储的利率。OECD 每小时大约允许 60 次下载。提前加载利率：

```bash
docker compose exec fonrex-api python scripts/load_short_rates.py                 # 第一次读取全部历史，之后读取最近 24 个月
docker compose exec fonrex-api python scripts/load_short_rates.py --source boe     # 只读取一个来源：oecd、oecd_10y、boe 或 fred（Ohlson 评分的价格水平指数）
docker compose exec fonrex-api python scripts/load_short_rates.py --force          # 即使最近已读取
```

### 缓存和错误 {#cache-and-errors}

- 结果缓存 **6 小时**，缓存键包含每个参数。对该代码的一次价格导入会删除其缓存结果。对于有来源的货币，如果结果中没有其利率（来源暂时失败），则不缓存。
- `404`：该代码没有上市品种，或窗口内存储的日线收盘价少于 61 个——消息会说明已存储多少个。
- `422`：无法计算的序列（存在非正的收盘价）。
- `503`：数据库不可用或未处于最新迁移版本，或风险服务未启动（没有数据库，或 OECD 或美国财政部数据提供方不可用）。
