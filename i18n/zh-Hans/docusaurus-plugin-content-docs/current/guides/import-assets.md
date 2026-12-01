---
id: "import-assets"
title: "资产 CSV 导入流程指南"
sidebar_label: "导入资产"
description: "使用 import_assets.py 从 CSV 文件导入金融工具和上市品种"
---

# 资产 CSV 导入流程指南

`import_assets.py` 将金融工具及其上市品种（listing）从 CSV 文件加载到目录中。它是幂等的：同一个文件导入两次只会更新行，而不会产生重复。

## CSV 格式

```csv
name,ticker,isin,productType,currency
Airbus SE,AIR.PA,NL0000235190,STOCK,EUR
Apple Inc,AAPL,US0378331005,STOCK,USD
Apple Inc,APC.DE,US0378331005,STOCK,EUR
iShares Core MSCI World UCITS ETF,EUNL.DE,IE00B4L5Y983,ETF,EUR
```

| 列 | 规则 |
|---|---|
| `name` | 不能为空 |
| `ticker` | 最多 20 个字符 |
| `isin` | 12 个字符，`[A-Z]{2}[A-Z0-9]{10}` |
| `productType` | `STOCK` 或 `ETF` |
| `currency` | 3 个大写字母 |

行按 `(isin, ticker, currency)` 去重。上市品种的交易所根据 ticker 后缀推断（`AIR.PA` → `XPAR`，`BMW.DE` → `XETR`）；没有后缀的 ticker 不会被分配交易所。

镜像中附带两个目录文件：`data/etf.csv` 和 `data/stocks.csv`。

## 导入会写入什么

```
CSV file
  │ parse_csv(): validation, deduplication
  ▼
AssetImporter.run()  — batches of 200 rows
  ├─ one row of assets per ISIN
  ├─ one row of asset_listings per (instrument, ticker, exchange, currency)
  └─ default mappings: YahooFinance and GoogleFinance
```

- 金融工具的第一个上市品种是其**主**上市品种；如果尚无主上市品种，则以 USD、GBP、JPY、CHF、CAD 或 AUD 计价的上市品种成为主上市品种。之前批次或之前导入已存储的上市品种也会被计入：一个金融工具**最多只有一个主上市品种**，由唯一索引 `uq_asset_listings_one_primary` 保证（迁移 029）。
- 交易所已知的行（来自文件或 ticker 后缀）只匹配该交易所的上市品种。**没有交易所**的行会匹配同一金融工具、ticker 和货币的上市品种，不论其交易所，优先匹配主上市品种，其次是最早的：补充信息流程会填充导入上市品种的空交易所，再次导入文件不应再创建第二个。
- 导入过程**不发起任何网络请求**。它写入的 Yahoo Finance 映射就是文件中的 ticker，未经验证：该上市品种的首次数据导入或基本面请求会将其替换为根据 ISIN 和货币验证过的 Yahoo 代码。

## 命令

```bash
# One file
docker compose exec fonrex-api python import_assets.py --file data/etf.csv

# Simulation, nothing written
docker compose exec fonrex-api python import_assets.py --file data/etf.csv --dry-run

# Every CSV file of a directory
docker compose exec fonrex-api python import_assets.py --dir data/isin_data

# Without --file or --dir: data/etf.csv and data/stocks.csv
docker compose exec fonrex-api python import_assets.py
```

选项：`--batch-size`（每个事务的行数，200）、`--verbose`。

简单文件名会先在 `data/isin_data/` 中查找，然后在应用程序文件夹中查找；相对路径或绝对路径则按原样使用。

## 通过 Yahoo Finance 补充信息

深度补充（资料、关键指标、财务报表、盈利、分析师评级）是一个单独的步骤：

```bash
# One instrument
docker compose exec fonrex-api python import_assets.py --enrich-only --isin US0378331005

# The instruments of a file
docker compose exec fonrex-api python import_assets.py --enrich-only --file data/etf.csv --limit 100
```

`--enrich-only` 需要配合 `--isin` 或 `--file` 使用。向 Yahoo 查询时使用为主上市品种验证过的代码；没有已验证代码的金融工具会被跳过，日志会说明原因。资料步骤会填写金融工具的空字段（行业板块、细分行业、简介、网站…），以及该代码所验证的上市品种中为空的交易所和货币；已有的值保持不变。`GET /fundamental/deep?ticker=...&refresh=true` 可通过 API 对单个金融工具执行相同操作。

`make db-seed` 导入默认目录并补充信息（`scripts/seed_database.py --enrich`）。

## 删除重复的 ISIN

在 ISIN 唯一性规则出现之前创建的数据库可能包含重复的 ISIN。`scripts/clean_isin_duplicates.py` 会将它们合并到最早的那一行：

```bash
docker compose exec fonrex-api python scripts/clean_isin_duplicates.py --diagnose-only   # read only
docker compose exec fonrex-api python scripts/clean_isin_duplicates.py --dry-run         # run, then roll back
docker compose exec fonrex-api python scripts/clean_isin_duplicates.py --create-index    # clean + unique index
```

## 删除重复的上市品种 {#removing-listing-duplicates}

在上述规则之前，补充信息之后再次导入文件，会在已补充的上市品种旁边再创建一个（交易所为空的）上市品种。`scripts/clean_listing_duplicates.py` 会删除这些重复项并保留最早的那个：

```bash
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --dry-run   # 执行后回滚
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py             # 清理
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --isin US0378331005 --dry-run
```

- 没有价格的重复项会连同其映射一起删除。
- 不使用 `--move-prices` 时，有价格的重复项会在报告中列出并保留。每次删除前都会重新检查价格，因此脚本可以在调度器导入数据时运行。
- 如果被删除的重复项是主上市品种，则保留的上市品种成为主上市品种。

### 移动重复项的价格 {#moving-the-prices-of-a-duplicate}

重复项有价格，通常是因为早期的导入也把它标记成了主上市品种：这些价格属于同一金融工具、与保留的上市品种货币相同。`--move-prices` 会把它们交给保留的上市品种，然后删除重复项。运行期间请暂停调度器，并先预演一次：报告会给出每个上市品种被移动和被丢弃的 K 线数。

```bash
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --move-prices --dry-run
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --move-prices
```

- 重复项的每个序列（周期）单独检查。当保留的上市品种在该周期有 K 线时，两个序列在共同的交易日上必须一致（收盘价相差在 1 % 以内；只有一方缺少收盘价也算差异），并且至少要比较五个交易日——对于五根或更少 K 线的重复序列，比较数量为两个序列中较短者所含的数量。
- 当保留的上市品种在该周期没有任何 K 线时，无法比较：只有当保留的上市品种最终拥有可信的 Yahoo 代码（它自己的，或由重复项移交的）时，该序列才会被移动，以便下一次导入重新完整获取它。
- 全部或全不：只要有一个序列不通过，就不会移动任何数据，重复项会连同每个周期的比较结果一起报告。它可能包含另一个金融工具的价格：请手动检查。
- 否则，保留的上市品种缺少的 K 线会被移动；在共同的交易日上，保留原有的 K 线，只从重复项中补充其缺少的字段（成交量、复权收盘价…）。收到 K 线的序列会在下一次导入时重新完整获取，统一复权基准。周线和月线聚合会在被移动 K 线的时间范围内刷新。
- 当保留的上市品种没有可信的 Yahoo 代码时，重复项的可信 Yahoo 代码（已验证或手动设置）会移交给它；其他映射随重复项一起删除。

## 下一步

采集已导入上市品种的价格，请参阅[采集历史数据](ingest-historical-data.md)。
