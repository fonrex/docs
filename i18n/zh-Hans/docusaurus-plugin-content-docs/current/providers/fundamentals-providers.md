---
id: "fundamentals-providers"
title: "基本面数据提供方列表"
sidebar_label: "基本面数据提供方"
description: "/fundamental 查询的数据提供方以及专用数据提供方"
---

# 基本面数据提供方列表

## `/fundamental` 的数据提供方

这些名称是响应中的键，也是 `provider` 参数接受的值（不区分大小写）。

| 数据提供方 | 来源 | 搜索依据 | 区域 |
|---|---|---|---|
| `YahooFinance` | Yahoo Finance（`yfinance` 库） | 该上市品种的已验证代码 | 全球 |
| `ZoneBourse` | zonebourse.com | ISIN | 欧洲 |
| `Boursorama` | boursorama.com | ISIN | 法国 / 欧洲 |
| `Fortuneo` | fortuneo.fr | ISIN | 法国 |
| `BourseDirect` | boursedirect.fr | ISIN | 法国 |
| `InvestirLesEchos` | investir.lesechos.fr | ISIN | 法国 |
| `GoogleFinance` | google.com/finance | 带上市品种交易所的 ticker（`EPA:AIR`），或通过网站搜索解析的 ISIN | 全球 |
| `Msn` | MSN Finance JSON 服务（Bing 自动建议和 `QuoteSummary`） | Ticker | 全球 |
| `MorningStar` | Morningstar JSON 服务（筛选器和 `sal-service`） | ISIN，或后缀所指交易所上的 ticker | 全球 |
| `Investing` | investing.com | ISIN | 全球 |
| `Barrons` | barrons.com | Ticker | 美国 |
| `wallStreetJournal` | wsj.com | ISIN | 美国 |
| `Marketwatch` | marketwatch.com | ISIN | 美国 |
| `Gurufocus` | gurufocus.com | 带交易所后缀的 ticker（`AIR.PA`），否则为 ISIN | 全球 |

该上市品种的活动映射（先 `provider_url`，后 `provider_ticker`）优先于 ISIN 或 ticker；当请求指定 ISIN 时，MSN 会收到由该 ISIN 解析出的 ticker。每个数据提供方都返回一个 `FinancialMetrics` 对象（市盈率、EPS、股息收益率、利润率、营收、净利润、ESG 评分、Gurufocus 评分…）。有些数据提供方发布的是显示用的百分数：它们在 `monitoring/units.py` 中声明，并在验证之前进行转换。

在生成的文档中，Yahoo 的响应和已存储的深度基本面数据优先；抓取类数据提供方（Google Finance、Barron's、MarketWatch、WSJ、Investing.com）仅在追踪市盈率（trailing P/E）、EPS 和股息收益率缺失时进行补充。每个数据提供方的响应都可以通过 `fmt=raw` 获取。

可选设置，仅在网站更换其公开密钥时需要：`BARRONS_TOKEN`、`MARKETWATCH_TOKEN`、`WSJ_TOKEN`、`MSN_FINANCE_API_KEY`、`MORNINGSTAR_SAL_API_KEY`、`MORNINGSTAR_SAL_REALTIME_TOKEN`；`ZONEBOURSE_USER_AGENT` 和 `INVESTING_USER_AGENT` 替换这两个网站使用的 `User-Agent`。请参阅[配置](../getting-started/configuration.md)。

### 部分数据提供方读取的内容 {#what-some-providers-read}

- **MorningStar** 从不读取 global.morningstar.com 的行情页面（该页面由 JavaScript 填充，会对脚本返回 AWS WAF 挑战）。Morningstar 的筛选器把 ISIN，或不带 Yahoo 后缀的 ticker，转换为股票标识符（`0P0000OQN8`）：只接受 ISIN 或 ticker 与请求一致、且位于后缀所指交易所的股票（`AIR.PA` 是巴黎，绝不是纽约的 AAR Corp）。随后并行读取三个服务：概览（价格、市值、成交量、市销率、市净率、市盈率、股息率、星级）、公司简介（行业板块、行业、员工人数）和交易信息（贝塔、股本、卖空）。仅对付费用户开放的数据会被排除。站点的公开密钥已内置；只有当 Morningstar 更换它们时（HTTP 401/403），才需用 `MORNINGSTAR_SAL_API_KEY` 和 `MORNINGSTAR_SAL_REALTIME_TOKEN` 替换。
- **Gurufocus** 读取股票的摘要页面（`/stock/TSLA/summary`、`/stock/XPAR:AIR/summary`）：GF Score（`/100`）、Piotroski F-Score（`/9`）、Beneish M-Score、Altman Z-Score、ROIC、市盈率、净利润率和营业利润率、负债权益比、过去十二个月的 EPS 和营收。每个数值都来自标签链接到其术语的那一行，绝不取页面上的第一个数字；各项评分和 ROIC 会按取值范围校验。当 GF Score 徽章在浏览器中渲染时，从服务器写入的页面状态中读取该股票本身的分数，绝不取同类公司的分数。
- **MSN** 从不读取 msn.com 的行情页面（这是一个 JavaScript 应用，其 HTML 不包含任何基本面数据）。Bing 自动建议将 ticker 转换为该上市品种的 MSN 标识符，然后 `QuoteSummary` 服务给出行情（价格、估值、收益率、区间、市值）和关键指标（EPS、派息率、利润率、回报率、负债、最近的营收和净利润）。其收益率、派息率、净利率和回报率为百分比，在校验前会被换算。该服务的公开密钥已内置；如果 MSN 返回 HTTP 401，可用 `MSN_FINANCE_API_KEY` 替换。
- **Barron's、MarketWatch 和 WSJ** 通过其网站的搜索服务查找金融工具并读取其页面；当页面缺少数据时，会请求网站自身使用的 JSON 行情服务（Dylan）。这些服务的公开 `entitlementToken` 从网站页面或脚本中读取，被网站拒绝（过期）时会重新读取。MarketWatch 只保留 ISIN 与所请求的 ISIN 完全一致的响应。Barron's 和 MarketWatch 还给出分析师评级、分析师人数和情绪标签；MarketWatch 列出竞争对手；WSJ 列出内部人交易，当 SEC 没有数据时（非美国股票）由 `/fundamental` 使用。
- **Google Finance** 原样保留 `代码:交易所` 形式的 ticker（`AIR:EPA`），能读取 Google 的所有交易所代码，并通过网站的搜索服务解析 ISIN。
- **ZoneBourse** 读取通过其搜索找到的行情页面（先按 ISIN，否则按 ticker 与该行的代码、国家和货币匹配）：名称、ISIN、行业、最新价格和货币、分析师一致评级、分析师人数和目标价、员工人数、MSCI ESG 评级、市值、企业价值、EV/营收、自由流通比例、营收、净利润和净负债。市盈率、营收、净利润、净负债和 EV/营收为当前财年的预估值。当页面属于另一个上市品种时（货币不是 ticker 后缀所指交易所的货币），价格、货币和目标价会被舍弃，公司的数据保留。
- **Investing** 通过网站的搜索服务查找股票页面（先按 ISIN，并选择 ticker 后缀所指交易所的上市品种；否则按 ticker；不带后缀的 ticker 优先选择美国上市品种），并且只读取 `www.investing.com` 或 `fr.investing.com` 的股票页面；显示其他 ISIN 的页面不返回任何数据。它读取英文（`www.investing.com`）或法文（`fr.investing.com`，小数点为逗号）的股票页面：价格、涨跌、货币，以及关键数据（市盈率、EPS、股息、市值、营收、净利润、EBITDA、市净率、ROA、ROE、毛利率、贝塔、52 周区间），还有行业、板块和员工人数。

## 专用数据提供方

| 数据提供方 | 来源 | 路由 |
|---|---|---|
| `SECEdgar` | SEC EDGAR，Form 4 | `/insider-transactions/{ticker}`，以及美国股票在 `/fundamental` 中的 `InsiderTransactions` 部分 |
| `JustETF` | justetf.com | `/etf/{isin}/details` |
| `IndexConstituents` | Wikipedia | `/index/{index_name}/constituents` |
| `OpenFIGI` | openfigi.com | 已加载，目前没有任何路由使用 |
| `Treasury` | home.treasury.gov，每日平价收益率曲线 | `/macro/treasury/curve`、`/macro/treasury/series`，以及 FRED 不提供时 DCF 的美国无风险利率 |
| `OECD` | sdmx.oecd.org，所有国家的月度 3 个月银行间利率和 10 年期政府债券收益率（免费，无需密钥） | `/risk/{ticker}` 中美元和英镑以外货币的无风险利率，以及没有其他来源的货币在 DCF 中的 10 年期利率 |
| `BankOfEngland` | 英格兰银行数据库，SONIA 月均值（免费，无需密钥） | `/risk/{ticker}` 中英镑的无风险利率（OECD 已于 2026 年停止其英国 3 个月利率） |
| `FRED` | fred.stlouisfed.org，图表 CSV 下载：美国 GNP 年度价格水平指数（`A001RD3A086NBEA`，自 1929 年起；免费，无需密钥） | `/scores/{ticker}` 中 Ohlson O-score 的规模项 |
| `CFTC` | cftc.gov，每周交易商持仓报告（Legacy、TFF、Disaggregated） | `/cot/markets`、`/cot/positions`、`/cot/signals`、`/cot/extremes` |
| `ESEF` | filings.xbrl.org（欧洲上市公司的 ESEF 年度报告）和 GLEIF（ISIN 对应的 LEI） | `/esef/{ticker}/statements`、`/esef/{ticker}/check`、`/esef/{ticker}/filings` |

## 健康状况

每个基本面数据提供方每天都会由 [canary 监控](../monitoring/canary-monitor.md)检查；`GET /health/providers` 显示检查结果。启动时无法导入的数据提供方会列在 `GET /health` 的 `providers.unavailable` 中。
