---
id: "openbb"
title: "API d'intégration OpenBB Workspace"
sidebar_label: "Intégration OpenBB"
description: "Les routes /openbb et les fichiers de découverte qui alimentent les widgets d'OpenBB Workspace"
---

# API d'intégration OpenBB Workspace

Les routes `/openbb` servent les widgets d'[OpenBB Workspace](https://openbb.co) depuis votre propre instance. Chaque route appelle la route Fonrex qu'elle adapte et remet en forme la réponse dans l'un des trois formats attendus par OpenBB :

- **metric** : une liste de tuiles `[{"label": "...", "value": ..., "delta": ...}]`
- **chart** : une figure Plotly `{"data": [...], "layout": {...}}`
- **table** : une liste plate de lignes `[{...}, {...}]` pour AgGrid

La mise en place est décrite dans le [guide OpenBB Workspace](../guides/openbb-workspace.md).

## Authentification

| Route | Clé |
|---|---|
| `GET /widgets.json`, `GET /apps.json` | Aucune : OpenBB les récupère avant qu'une clé soit configurée |
| `GET /openbb/...` | Obligatoire, dans l'en-tête `X-API-KEY` (ou `Authorization: Bearer`) |

Une clé en lecture seule (`FONREX_READ_ONLY_API_KEYS`) suffit pour tous les widgets. CORS accepte les origines de `OPENBB_ALLOWED_ORIGIN` (`https://pro.openbb.co` par défaut).

## Fichiers de découverte

- `GET /widgets.json` : les 32 widgets, avec pour chacun son nom, sa catégorie, son type, sa route et ses paramètres (`integrations/openbb/widgets.json`).
- `GET /apps.json` : deux tableaux de bord pré-assemblés, **Fonrex — EU Markets** et **Fonrex — Screener & Macro** (`integrations/openbb/apps.json`).

## Routes

| Widget | Type | Route | Adapte |
|---|---|---|---|
| `fonrex_quote` | metric | `GET /openbb/quote/{ticker}` | `/quote/{ticker}` |
| `fonrex_macro_rates` | metric | `GET /openbb/macro/rates` | `/macro/rates` |
| `fonrex_macro_indicators` | metric | `GET /openbb/macro/indicators` (`geo`, EA par défaut) | `/macro/indicators` |
| `fonrex_eod` | chart | `GET /openbb/eod/{ticker}` (`period` 1y par défaut) | `/eod/{ticker}` |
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
| `fonrex_sec_check` | table | `GET /openbb/sec/{ticker}/check` (`years` 3 par défaut) | `/sec/{ticker}/check` |
| `fonrex_esef_check` | table | `GET /openbb/esef/{ticker}/check` (`years` 3 par défaut) | `/esef/{ticker}/check` |
| `fonrex_etf_details` | table | `GET /openbb/etf/{isin}/details` | `/etf/{isin}/details` |
| `fonrex_index_constituents` | table | `GET /openbb/index/{index_name}/constituents` | `/index/{index_name}/constituents` |
| `fonrex_factor_exposure` | table | `GET /openbb/factors/exposure/{ticker}` | `/factors/exposure/{ticker}` |
| `fonrex_factor_returns` | chart | `GET /openbb/factors/{dataset}/chart` | `/factors/{dataset}` |
| `fonrex_risk` | table | `GET /openbb/risk/{ticker}` (`years` 3 et `confidence` 0.95 par défaut) | `/risk/{ticker}` |
| `fonrex_ratios` | table | `GET /openbb/ratios/{ticker}` (`years` 5 par défaut) | `/ratios/{ticker}` |
| `fonrex_scores` | table | `GET /openbb/scores/{ticker}` (`years` 5 par défaut) | `/scores/{ticker}` |
| `fonrex_macro_indicator_chart` | chart | `GET /openbb/macro/indicators/{indicator}/chart` (`geo` EA,DE,FR,IT,ES et 10 ans par défaut) | `/macro/indicators/{indicator}` |
| `fonrex_treasury_curve` | chart | `GET /openbb/macro/treasury/curve/chart` (`curve` nominal, `compare` 1M,1Y par défaut) | `/macro/treasury/curve` |
| `fonrex_treasury_spread` | chart | `GET /openbb/macro/treasury/series/chart` (`tenor` 10Y-2Y et 10 ans par défaut) | `/macro/treasury/series` |
| `fonrex_cot_positioning` | chart | `GET /openbb/cot/signals/chart` (`market` 13874A, `report` tff, les spéculateurs et 3 ans par défaut) | `/cot/signals` |
| `fonrex_cot_extremes` | table | `GET /openbb/cot/extremes` (`report` tff, ses marchés clés par défaut) | `/cot/extremes` |

Le widget macro prend un paramètre `currency` (`USD`, `EUR`, ou vide pour les deux) et affiche une carte par série : le taux américain à 10 ans, le taux AAA de la zone euro à 10 ans, le taux de dépôt de la BCE et l'indice de stress CISS.

Chaque route accepte les paramètres de la route qu'elle adapte (voir la page de référence API correspondante), avec quelques différences : `/openbb/fundamental` n'a pas de `fmt` ; `/openbb/technical/{ticker}/multi` n'a pas de `include_ohlcv` et utilise `sma_20,ema_50,rsi_14` par défaut ; `/openbb/technical/{ticker}/chart` utilise `sma_20,rsi_14` par défaut ; `/openbb/news/feed` renvoie 20 articles par défaut.

Le widget d'exposition aux facteurs prend `model` (`ff3`, `ff5`, `carhart`), `frequency` et `window`. Ses lignes donnent l'alpha annualisé, un bêta par facteur avec son erreur type et son t-stat, le R², le R² ajusté, la volatilité résiduelle annualisée et les périodes, puis la devise d'origine des prix convertis et les avertissements. Le widget des rendements des facteurs trace les rendements cumulés de chaque facteur d'un jeu de données (sans `RF`), en dollars US, sur les 10 dernières années sauf si `start` est donné. Voir [Facteurs Fama/French](./factors.md).

Le widget de risque prend `years` (1 à 10) et `confidence` (95 % ou 99 %). Ses lignes donnent la période et le nombre de rendements, le rendement et la volatilité annualisés, le drawdown maximal avec son sommet, son creux et son retour, les VaR et CVaR historiques et gaussiennes, Calmar, Sharpe et Sortino, et le taux sans risque utilisé avec sa source — ou pourquoi il n'y en a pas. Les rendements, pertes et taux sont affichés en pourcentages. Voir [Mesures de risque](./risk.md).

Le widget des ratios donne une colonne par exercice (`years`, 1 à 10), du plus récent au plus ancien : marges, ROA, ROE, ROIC, taux d'impôt effectif, liquidité, rotations et délais, solvabilité, et valorisation au cours de chaque fin d'exercice. Les ratios sont affichés en pourcentages, les délais à une décimale ; la note du dernier exercice dit pourquoi un ratio est vide, lesquelles de ses lignes sont dérivées, ou que deux sources s'y rencontrent. Le widget des scores donne le F-score de Piotroski, le Z'' et le Z original d'Altman, le M-score de Beneish et l'O-score d'Ohlson par exercice, chacun suivi de ses composantes, avec la zone (ou la probabilité d'Ohlson) et pourquoi un score est vide. Voir [Ratios et scores](./ratios-scores.md).

`GET /openbb/quote/{ticker}` ne démarre jamais de flux temps réel : la cotation est en temps réel une fois le ticker abonné avec `POST /realtime/subscribe`, et c'est le prix différé de Yahoo Finance sinon.

## Exemple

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

Cet exemple est une cotation différée de Yahoo Finance. Les tuiles sans valeur (pas de clôture précédente, pas de volume…) sont omises.
