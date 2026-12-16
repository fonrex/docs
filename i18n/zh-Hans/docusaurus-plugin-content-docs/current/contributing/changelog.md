---
id: "changelog"
title: "Fonrex 版本更新日志"
sidebar_label: "更新日志"
description: "项目历史、功能新增、Schema 迁移和版本更新"
---

# Fonrex 版本更新日志

## 下一版本 {#next-release}

### 价格 {#prices}
- **`close` 重新成为成交收盘价**，仅针对拆股调整；**`adj_close`** 针对拆股和分红调整。此前两者保存的都是经分红调整的价格。
- **每个序列使用同一种调整。** 以前，上次采集之后发生的拆股或分红会在已存储 K 线与新 K 线的衔接处留下一个虚假的收益率（约为负的股息率，四拆一之后为 -75 %）。现在采集过程会将最后几根已存储的 K 线与来源进行比较，若不一致则重新获取整个序列。迁移 016 新增 `price_series_adjustments`；之前存储的序列会在下一次采集时被重新获取（使用 `scripts/ingest_all.py --force` 可一次性全部执行）。
- `GET /eod/{ticker}`、`GET /ticker/{symbol}/history` 和 `POST /historical/ingest` 新增 **`isin` 参数**：当多个金融工具共用同一 ticker 时用于指定金融工具。响应会给出实际读取的 `listing`。

### 欧元利率与估值货币 {#euro-rates-and-currency-of-the-valuation}
- **DCF 使用财务报表货币的无风险利率贴现**：USD 为 FRED，EUR 为欧洲央行的欧元区 AAA 利率，其他货币为 `DCF_RISK_FREE_RATE`。欧元公司不再使用美国利率贴现。响应提供 `price_currency`、`warnings` 和 `wacc.risk_free_rate_currency`。
- **价格为其他货币时不给出上涨空间**，而不是给出错误的值；以便士计价的价格会换算为英镑。每个模型现在都给出自己的 `upside_pct`（此前始终为 0）。
- **`GET /macro/rates?currency=`**：在 FRED 利率之外提供 ECB 利率（AAA 10 年期、存款便利利率、CISS）；每个利率注明其 `source`、`currency` 和 `freshness`。OpenBB 宏观组件为每个序列显示一张卡片。
- 补全会记录**财务报表货币**（迁移 018），并以秒读取 Yahoo 的日期（迁移 019：不再出现 1970-01-01）。
- **`AIR.PA` 是 Airbus，绝不是 AAR Corp**：去掉后缀查找的代码只指向后缀所代表交易所的上市品种。`/fundamental/deep` 的缓存按金融工具保存。

### Fama/French 因子 {#famafrench-factors}
- Kenneth French Data Library 的**因子收益**：美国、欧洲和发达市场，3 因子、5 因子和动量，月度和日度，以美元计（`GET /factors`、`GET /factors/{dataset}`、`POST /factors/refresh`、`scripts/load_factors.py`；迁移 020）。
- **上市品种的因子暴露**：`GET /factors/exposure/{ticker}` 将其超额收益对所在地区的因子进行回归（`ff3`、`ff5`、`carhart`）：贝塔、t 统计量、年化阿尔法、R²。
- 自 1999 年起按日的欧元**欧洲央行汇率**，用于以美元比较以其他货币计价的上市品种（`fx_rates`、`scripts/load_fx_rates.py`；迁移 021）。
- DCF 中**基于因子的股权成本**：在 `POST /dcf/{ticker}` 中设置 `wacc_params.cost_of_equity_model` = `ff3`、`ff5` 或 `carhart`。默认仍为 CAPM。
- 两个 **OpenBB 小组件**：因子暴露和因子收益，位于 EU Markets 应用新的 *Factors* 标签页。

### Eurostat 指标
- 来自 Eurostat（免费，无需密钥）的欧元区及各欧盟国家的**通胀、失业、GDP 增长和商业调查**：`GET /macro/indicators`（最新值及相对上一期间的变化）、`GET /macro/indicators/{indicator}`（最多 10 个国家的序列）、`POST /macro/indicators/refresh`。参见[宏观指标](../api-reference/macro-indicators.md)。
- 按期间保存在 `macro_observations` 中（迁移 022）；Eurostat 的修订（例如通胀快速估计之后的最终数据）会替换该期间的值。新增设置 `EUROSTAT_REFRESH_HOURS` 和 `EUROSTAT_API_URL`。
- 两个 **OpenBB 小组件**：以卡片显示一个国家的指标，以图表显示多个国家的同一指标，位于 Screener & Macro 应用的 *Macro Context* 标签页。

### SEC 申报（XBRL） {#sec-filings-xbrl}
- **向 SEC 提交的年度报表**，从 EDGAR 的 XBRL 事实中读取（免费，无需密钥）：`GET /sec/{ticker}/statements` 给出每个数字及其 XBRL 概念和申报文件链接。只取 10-K、20-F 和 40-F 报告；重述会替换其更正的值。参见 [SEC 申报](../api-reference/sec-filings.md)。
- **用 SEC 核对 Yahoo 的报表**：`GET /sec/{ticker}/check` 逐年给出两个来源定义相同的每个数字的状态：`match`、`mismatch`、`missing_yahoo` 或 `missing_sec`。`POST /sec/{ticker}/refresh` 立即重新读取一家公司。
- **从不根据代码猜测 CIK**：只查找金融工具的美国上市品种，且 SEC 上的名称必须一致。`AIR.PA`（空客）绝不会与 `AIR`（AAR Corp）混淆。
- 事实保存在 `xbrl_facts` 和 `sec_company_loads` 中（迁移 023）。新增设置 `SEC_XBRL_REFRESH_HOURS` 和 `SEC_CHECK_TOLERANCE`；只要 `SEC_EDGAR_EMAIL` 仍是示例地址，启动时就会记录警告。
- 一个 **OpenBB 小组件**：*Fonrex SEC Check*，以表格显示核对结果，差异排在前面。

### 美国国债收益率曲线 {#us-treasury-yield-curves}
- **美国财政部的每日收益率曲线**，免费文件，无需密钥：名义曲线自 1990 年起（1 个月到 30 年），实际曲线（TIPS）自 2003 年起（5 到 30 年）。参见[美国国债收益率曲线](../api-reference/treasury-curves.md)。
- `GET /macro/treasury/curve` 给出某一天的曲线，附**盈亏平衡通胀率**以及与其他日期的比较（`compare=1M`、`1Y` 或日期）；`GET /macro/treasury/series` 给出各期限和**利差**（`10Y-2Y`）的走势；`POST /macro/treasury/refresh` 和 `scripts/load_treasury_curve.py` 按需读取年份。
- 按天保存在 `yield_curve_points` 中（迁移 024）：只有请求需要时才读取某一年，年末之后读取过的过去年份不再读取，当年在 `TREASURY_REFRESH_HOURS` 后重新读取（新增设置，默认 12）。
- **没有 FRED 密钥时 DCF 的美国无风险利率**：FRED 不提供利率时，使用美国国债曲线的 10 年期利率（`treasury_live`、`treasury_cached`、`treasury_stale`），而不是 `DCF_RISK_FREE_RATE`。
- 两个 **OpenBB 小组件**（共 26 个）：当天的曲线及 1 个月前和 1 年前的曲线，以及 10 年期减 2 年期利差，位于 Screener & Macro 应用的 *Macro Context* 标签页。

### CFTC 交易商持仓报告 {#cftc-commitments-of-traders}
- **CFTC 每周发布的交易商持仓报告**，免费文件，无需密钥：Legacy 自 1986 年起，Traders in Financial Futures 和 Disaggregated 自 2006 年 6 月起，仅期货。美国期货市场（股指、利率、货币、大宗商品）中投机者（非商业交易商、杠杆基金、管理资金）以及其他各类交易商的持仓。参见[交易商持仓报告（COT）](../api-reference/cot.md)。
- `GET /cot/markets` 按 CFTC 代码列出市场；`GET /cot/positions` 给出某一市场的各类交易商；`GET /cot/signals` 给出**净持仓**、其占未平仓合约的比例、变化以及 **COT 指数**（在若干周的窗口内从 0 到 100）；`GET /cot/extremes` 给出重点市场中最极端的头寸；`POST /cot/refresh` 和 `scripts/load_cot.py` 按需读取年份。
- 每个报告日期都附有其**估计发布日期**（之后的周五），便于进行无前视偏差的回测。
- 按周保存在 `cot_weeks` 和 `cot_positions` 中（迁移 025）：只有在请求需要时才读取某一年，2016 年及以前的年份只读取一次，当年在 `COT_REFRESH_HOURS`（新设置，默认 24）之后重新读取。
- 两个 **OpenBB 小组件**（共 28 个）：某一市场的头寸及其 COT 指数，以及重点市场中最极端的头寸，位于 Screener & Macro 应用的 *Macro Context* 标签页。

### ESEF 报告（欧洲年度报告） {#esef-filings-european-annual-reports}
- **欧洲上市公司的年度报表**，从 filings.xbrl.org 上的 ESEF 报告中读取（XBRL International，免费，无需密钥）：`GET /esef/{ticker}/statements` 给出每个数字及其 IFRS 概念，以及在查看器中打开报告的链接。参见 [ESEF 报告](../api-reference/esef-filings.md)。
- **用年度报告核对 Yahoo 的报表**：`GET /esef/{ticker}/check`，规则与 SEC 核对相同（`match`、`mismatch`、`missing_yahoo`、`missing_esef`）。`GET /esef/{ticker}/filings` 列出报告及其读取结果；`POST /esef/{ticker}/refresh` 立即重新读取一家公司。
- **按 ISIN 查找公司，从不使用代码**：GLEIF 给出 ISIN 对应的 LEI，其名称必须与金融工具的名称一致，法律形式不计在内。
- **每个期间一份报告**（一种语言，最新版本），只读取一次；每个数字的期间来自数字本身，从不来自索引（列在 12 月 31 日的 6 月财年）。TotalEnergies 以美元报告，其数字以美元表示。
- 保存在 `esef_filings`、`esef_facts` 和 `esef_entity_loads` 中（迁移 026）；新设置 `ESEF_REFRESH_HOURS`；`scripts/load_esef.py` 读取目录中所有股票的报告。IFRS 映射现在支持 `RevenueFromContractsWithCustomers`，以及没有少数股东权益的集团的 `ProfitLoss` 和 `Equity`。
- 一个 **OpenBB 小组件**（共 29 个）：*Fonrex ESEF Check*，以表格形式显示核对结果，差距排在最前。
- filings.xbrl.org 表示其索引并不完整：找不到任何德国公司的报告。
- 迁移 027 和 028 放宽了 `esef_facts.taxonomy`、`concept` 和 `unit`（改为 `text`）：公司可以自由命名其扩展中的概念和单位，部分名称超过 255 个字符。

### 网页抓取数据提供方
- **MorningStar** 不再读取行情页面（该页面会对脚本返回 AWS WAF 挑战）：Morningstar 的筛选器把 ISIN，或去掉后缀、限定在后缀所指交易所的 ticker，转换为上市品种的标识符，然后由三个 JSON 服务提供概览、公司简介和交易信息。没有映射的股票也能重新找到。新增可选配置 `MORNINGSTAR_SAL_API_KEY` 和 `MORNINGSTAR_SAL_REALTIME_TOKEN`，仅在 Morningstar 更换其公开密钥时需要。它与其他数据提供方一样返回 `FinancialMetrics`。
- **Gurufocus** 读取股票的摘要页面（`/stock/TSLA/summary`）：GF Score、Piotroski F-Score、Beneish M-Score、Altman Z-Score、ROIC、市盈率、利润率、负债权益比、EPS 和营收，每个数值都取自其带标签的行，并按取值范围校验。其搜索可以通过 Cloudflare，保留后缀所指的交易所；当 GF Score 徽章在浏览器中渲染时，从服务器渲染的页面状态中读取该分数。
- **ZoneBourse** 读取分析师一致评级和目标价（保留千位）、MSCI ESG 评级、员工人数，以及估值和财务表格（当前财年的预估值）。
- **Investing** 既读取英文站点，也读取法文站点（`fr.investing.com`），并读取以 `<dt>`/`<dd>` 成对书写的关键数据，无论两者之间隔着什么。
- **MSN** 读取 MSN Finance 的 JSON 服务 `QuoteSummary`（行情页面不含任何基本面数据）：行情、估值、收益率、利润率、回报率、负债、营收和净利润。新增可选设置 `MSN_FINANCE_API_KEY`。
- **Barron's、MarketWatch 和 WSJ** 在页面缺少数据时，改用其网站的 JSON 行情服务（Dylan）；被拒绝的 `entitlementToken` 会被从网站重新读取的 token 替换。Barron's 和 MarketWatch 给出分析师评级、分析师人数和情绪标签（`/fundamental` 的 `AnalystRatings` 中的 `AnalystCount` 和 `Sentiment`）；MarketWatch 列出竞争对手（新增 `Competitors` 部分），并且只保留关于所请求 ISIN 的响应；当 SEC 没有数据时，WSJ 的内部人交易会填入 `InsiderTransactions`。
- **Google Finance** 保留 `代码:交易所` 形式的 ticker，并通过网站搜索解析 ISIN。**Investing** 和 **ZoneBourse** 通过其网站的搜索服务查找页面，选择 ticker 后缀所指交易所的上市品种，并且只读取自己网站的页面；新增可选设置 `INVESTING_USER_AGENT` 和 `ZONEBOURSE_USER_AGENT`。
- `/fundamental` 从 SEC EDGAR、然后从各数据提供方填写 `General` 的 ISIN、国家和 CIK，并以 UTC 日期给出 `IPODate`。
- **Yahoo 新闻**在 yfinance 1.8.0 下恢复正常（Yahoo 撤下了 1.7 使用的接口）：此前所有文章都被丢弃。

### 资产导入
- **再次导入文件不再产生重复的上市品种。** 补充信息流程会填充导入上市品种的空交易所；现在没有交易所的行会匹配同一金融工具、ticker 和货币的上市品种，不论其交易所。`scripts/clean_listing_duplicates.py`（`--dry-run`、`--isin`）会删除旧版导入产生的重复项。参见[导入资产](../guides/import-assets.md#removing-listing-duplicates)。
- **每个金融工具只有一个主上市品种。** 导入程序会考虑之前批次或之前导入已存储的上市品种。迁移 029 取消多余主上市品种的标记（优先保留活跃的，其次保留最早的），并添加部分唯一索引 `uq_asset_listings_one_primary`。
- **`scripts/clean_listing_duplicates.py --move-prices`** 在两个序列一致时，把重复项的价格交给保留的上市品种，然后删除重复项。请参阅[资产导入](../guides/import-assets.md#moving-the-prices-of-a-duplicate)。

### 运维与文档
- **外部 PostgreSQL**：entrypoint 等待 `DATABASE_URL` 的主机和端口，而不再总是等待 `db:5432`。参见 [Docker 部署](../deployment/docker.md#external-database)。
- **Swagger UI**（`/docs`）新增 *Authorize* 按钮：OpenAPI 文档声明了 `X-API-KEY` 和 Bearer 两种方案，公开路径不需要任何方案。密钥校验方式不变。
- **盈利历史**重新被存储：此前补充信息流程读不到 yfinance 返回的任何行，`earnings_history` 一直为空。现在会填写 `period_end` 和 `surprise`。
- **`fmt=eodhd`** 现在被描述为与 EODHD 基本面格式兼容的布局：Fonrex 与 EODHD 没有关联，也从不调用它。

### 风险指标 {#risk-metrics}
- **`GET /risk/{ticker}`**：基于上市品种最近 1 到 10 年已存储的日线收盘价，计算波动率、最大回撤及其日期、历史和高斯 VaR 与 CVaR、Calmar、Sharpe 和 Sortino。请参阅[风险指标](../api-reference/risk.md)。
- **上市品种货币的无风险利率**，逐日读取：USD 为美国财政部 3 个月利率，GBP 为英格兰银行月度 SONIA，其他 24 种货币为 OECD 的 3 个月利率。没有利率时，不计算 Sharpe 和 Sortino，结果会说明原因：不使用任何固定利率。
- 新增数据提供方 **OECD** 和**英格兰银行**（共 23 个数据提供方）；利率存储在 `macro_observations` 中；新增设置 `OECD_REFRESH_HOURS`、`OECD_RETRY_MINUTES`、`BOE_REFRESH_HOURS`、`BOE_RETRY_MINUTES`；`scripts/load_short_rates.py`。
- 一个 **OpenBB 组件**（共 30 个）：*Fonrex Risk*，位于 EU Markets 应用的 *Factors* 标签页。一个 **Google Sheets** 公式：`=FONREX_RISK(ticker, metric, years)`。

### DCF 使用各货币的 10 年期利率 {#the-10-year-rate-of-every-currency-in-the-dcf}
- **DCF 按每个估值所用货币的 10 年期利率贴现**：欧元为 ECB，美元为 FRED 或美国财政部，然后是 OECD 对这些货币及其覆盖的其他货币的月度 10 年期收益率（欧元取德国）。`risk_free_rate_source` 新增取值 `oecd_live`、`oecd_cached`、`oecd_stale`。
- 只有在没有任何来源时才使用 `DCF_RISK_FREE_RATE`，并给出说明原因的警告；如果其货币有来源，这样的估值不会被缓存。

### 财务报表与补全 {#financial-statements-and-enrichment}
- `financial_statements` 新增**五个科目**（迁移 030）：`total_current_assets`、`total_current_liabilities`、`ppe_net`、`accounts_payable`、`income_before_tax`，由基于 Yahoo 的补全填写；SEC 和 ESEF 申报文件映射相同的科目。`scripts/load_sec.py`（新增）读取目录中的 SEC 申报文件——升级后运行一次 `--force`；`scripts/statements_coverage.py` 报告每个来源填写了哪些科目。
- **刷新不再清除已存储的数据**：只写入 Yahoo 提供的科目，空的期间不会创建行。一次性的 SQL 步骤可删除旧版本创建的空行：请参阅[数据模型](../architecture/data-model.md#after-the-upgrade-to-migration-030)。
- **分析师评级**存储平均和中位目标价（此前把股价当作平均值存储）、分析师人数和当月的投票；未知值为 `NULL`，而不是 0。
- **补全会存储金融工具资料**（行业板块、细分行业、简介、网站），`import_assets.py --enrich-only` 也会。Yahoo 的行业板块和细分行业不再复制到 `gic_*` 列。每次补全只读取一次 Yahoo 的 info。

### 比率与评分 {#ratios-and-scores}
- **`GET /ratios/{ticker}`**：按财年计算的上市品种财务比率——盈利能力、流动性、营运效率、偿债能力，以及按每个财年末股价计算的估值。**`GET /scores/{ticker}`**：Piotroski F-score、Altman Z'' 与原始 Z、Beneish M-score 和 Ohlson O-score，各自附带组成项。请参阅[比率与评分](../api-reference/ratios-scores.md)。
- **优先采用申报**：一个财年先读取 SEC 或 ESEF 申报，仅对同一财年、同一货币才补充 Yahoo 数据。每个数字都注明来源和推导科目（税前利润、负债合计、申报中的总债务、销售及管理费用），并说明是否混合了两个来源；无法计算的数字为 `null`，原因取自一个封闭列表。在 Fonrex 中计算（`Decimal`），没有新增依赖。
- **按 Ohlson 的定义计算规模项**：以美元计的总资产除以美国 GNP 价格水平指数（1968 = 100），该指数无需密钥从 FRED 读取。新增数据提供方 **FRED**，新增设置 `FRED_REFRESH_HOURS` 和 `FRED_RETRY_MINUTES`，以及 `scripts/load_short_rates.py --source fred`。
- **SEC 报表读取更多科目**：应付账款、应收账款、债务和回购的更细分 US GAAP 概念，以及申报中公布的债务、租赁、负债和销售及管理费用的组成部分。请用 `scripts/load_sec.py --force` 重新读取一次公司数据。
- 两个 **OpenBB 组件**（共 32 个）：EU Markets 应用 *Factors* 标签页中的 *Fonrex Ratios* 和 *Fonrex Scores*。两个 **Google Sheets** 公式：`=FONREX_RATIO(ticker, ratio, year)` 和 `=FONREX_SCORE(ticker, score, year)`。

### FinanceToolkit {#financetoolkit}
- **`GET /statements/{ticker}`**：比率与评分读取的报表科目，每个科目附带来源、概念和推导标记，以及与上一年相比发生变化的概念，并说明公司是否为银行或保险公司。不缓存。
- **用您的实例驱动 FinanceToolkit**：`integrations/financetoolkit/fonrex_financetoolkit.py` 使用只读密钥，根据 `/statements` 和已存储的价格构建 FinanceToolkit `Toolkit` 的输入。FinanceToolkit 不是 Fonrex 的依赖。请参阅 [FinanceToolkit 指南](../guides/financetoolkit.md)。

### 开发 {#development}
- `make fast`：lint、类型检查（对类型化边界运行严格模式的 mypy）、迁移和守护测试。Docker 运行时，`make ci` 会自动运行 TimescaleDB 测试。`make clean` 可在 GNU `find` 下运行。
- `AGENTS.md` 新增五条规则（20 到 24）：守护只会收紧、各层只捕获预期的异常、唯一的线程边界、不使用已弃用的调用、Alembic 是唯一的模式权威。请参阅[架构规则](architecture-rules.md)。

## 2026 年 10 月——默认安全、按上市品种存储价格、经过验证的数据提供方数据

于 2026 年 10 月 8 日合并到 `main`（pull request #15）。

### ⚠️ 破坏性变更
- **默认需要 API 密钥。** 在设置 `FONREX_API_KEY` 之前，除 `/health`、文档、`/widgets.json`、`/apps.json` 和 `/static` 之外的所有路由都返回 `401`。`FONREX_AUTH_REQUIRED=false` 仅在未配置任何密钥的实例上开放访问。新增**只读密钥**（`FONREX_READ_ONLY_API_KEYS`），供本机以外的客户端使用。
- **`GET /quote` 和 `GET /openbb/quote` 不再启动实时数据流。** 请使用 `POST /realtime/subscribe`；对于完全访问密钥，`/quote` 上仍保留 `subscribe_if_missing=true`。
- **价格按上市品种存储**（迁移 014）：`prices_eod` 的键为 `(asset_listing_id, resolution, time)`，并按交易日标注日期。该迁移会转换现有数据行；升级前请先备份。
- **股息率在所有地方都以比率表示**，包括已存储的值（迁移 015）。

### 安全与运维
- Docker Compose 加载 `.env` 并覆盖服务地址；PostgreSQL 和 Redis 仅发布在 `127.0.0.1` 上；数据库卷挂载到正确的数据目录。
- 使用日志由后台批量写入，默认不记录调用方 IP（`USAGE_LOG_IP`），在 `USAGE_LOG_RETENTION_DAYS` 之后清除。
- `POST /database/cleanup` 设有边界（`days_to_keep` ≥ 30），并支持 `dry_run`。
- Redis 缓存条目仅使用 JSON。

### 数据质量
- 上市品种的价格和基本面数据使用根据 ISIN 和上市品种货币**验证过的 Yahoo 代码**获取；没有已验证代码的上市品种不会被采集，并在响应中说明原因。
- 数据提供方读取其页面上实际显示的数字（`financials/numbers.py`）；百分比在校验前进行规范化；关于另一个 ISIN 的响应会被拒绝。
- `/fundamental` 依次从 Yahoo、已存储的数据、抓取类数据提供方构建每项数据，并在 `Sources` 部分注明来源。
- 财务报表按财年读取（DCF、偿债能力比率）。
- 每个请求参数都纳入其缓存键（基本面、新闻、内部人交易、按上市品种计算的技术指标）。
- 已存储的无风险利率会从 FRED 刷新；每个实时 tick 只会送达每个 WebSocket 客户端一次。
- 迁移 014 会等待正在运行的 TimescaleDB 作业，而不是与之发生死锁。

### 质量
- 依赖锁定并带哈希校验；每个模块设有覆盖率下限（全局 70 %）；CI 中在 TimescaleDB 上运行数据库测试；设有守护测试，确保 `ARCHITECTURE.md` 和 `AGENTS.md` 与代码保持同步。


## v1.6.0 (2026-09)

### 主要功能
- **OpenBB Workspace 集成**：原生后端适配路由器（`/openbb`），支持 19 个交互式组件和 2 个预先组装好的应用仪表板（`Fonrex — EU Markets` 和 `Fonrex — Screener & Macro`）。
- **双请求头认证**：在标准的 `Authorization: Bearer` 令牌校验之外，新增对 OpenBB 原生 `X-API-KEY` 自定义请求头的支持（`auth/dependencies.py`）。
- **Plotly 与 AgGrid 适配器**：标准化了面向 Plotly 图形（K 线图、技术指标叠加）和 AgGrid 表格（深度基本面、DCF 敏感性矩阵、新闻、指数成分股）的数据转换。

### 🐛 Bug 修复与改进
- **Docker 卷日志**：通过确保执行 `mkdir -p logs` 设置步骤，解决了宿主机环境中的卷权限问题，并新增了权限问题排查指南。
- **DCF 与数据提供方更新**：改进了 DCF 估值模型和指数成分股数据提供方的缓存与数据规范化。

## v2.0.0 (2026-08)


### 主要功能
- **Docusaurus v3 文档套件**：在 `documentation/` 下生成了完整的技术文档结构。
- **数据提供方健康监控（Phase 12）**：实现了 `ValidationLayer`、`CanaryMonitor`、`provider_health_log` TimescaleDB 超表、每日一致性聚合，以及 7 个 REST 健康检查端点（`/health/*`）。
- **估值与 DCF 引擎（Phase 11）**：集成了 FCF、EPS 和 DDM 内在价值模型，支持动态 WACC 计算和敏感性矩阵（`/dcf/*`）。
- **新闻聚合器（Phase 10）**：覆盖 7 个来源的多数据提供方抓取引擎（`NewsService`），使用 `ON CONFLICT (url)` 去重并通过 Redis 缓存（`/news/*`）。
- **ISIN 资产架构（Phase 9）**：将资产数据库 Schema 重构为 `assets`、`asset_listings` 和 `asset_mappings`，并添加 ISIN 部分唯一索引。

### 🐛 Bug 修复与重构
- 清理旧版代码库（移除 `eod/`、`record/`、`seed_assets.py`）。
- 独立的 ISIN 去重工具 `scripts/clean_isin_duplicates.py`。
- 通过 `concurrency.py` 设定线程池执行器的并发边界。
