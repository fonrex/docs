---
id: "data-model"
title: "Modèle de données & référence du schéma"
sidebar_label: "Modèle de données"
description: "Instruments, cotations et correspondances fournisseurs, prix par cotation sur TimescaleDB, tables de fondamentaux et de surveillance"
---

# Modèle de données & référence du schéma

L'identité d'un instrument a trois niveaux :

- `assets` : l'instrument, un par ISIN ;
- `asset_listings` : où il est coté (ticker, place, devise) ;
- `asset_mappings` : l'identifiant de l'instrument ou d'une cotation chez un fournisseur donné (symbole Yahoo, URL de page…).

Un même ISIN est coté sous plusieurs tickers et devises ; un même ticker peut désigner des instruments différents sur des marchés différents ; et les fournisseurs n'acceptent pas les mêmes identifiants. `models.py` fait référence pour chaque colonne.

```mermaid
erDiagram
    ASSETS ||--o{ ASSET_LISTINGS : "is quoted as"
    ASSETS ||--o{ ASSET_MAPPINGS : "global mappings"
    ASSET_LISTINGS |o--o{ ASSET_MAPPINGS : "listing mappings"
    ASSET_LISTINGS ||--o{ PRICES_EOD : "price series"
    ASSETS ||--o{ PRICES_INTRADAY : "1-minute candles"
    ASSETS ||--o| FUNDAMENTALS_HIGHLIGHTS : "highlights"
    ASSETS ||--o{ FINANCIAL_STATEMENTS : "statements"
    ASSETS ||--o{ EARNINGS_HISTORY : "EPS history"
    ASSETS ||--o| ANALYST_RATINGS : "ratings"
    ASSETS |o--o{ NEWS_ARTICLES : "news"

    ASSETS {
        int id PK
        string isin "unique when not null"
        string name
        string sector
        string industry
        string quote_type
    }
    ASSET_LISTINGS {
        int id PK
        int asset_id FK
        string ticker
        string exchange
        string currency
        bool is_primary
        bool is_active
    }
    ASSET_MAPPINGS {
        int id PK
        int asset_id FK
        int asset_listing_id FK "nullable"
        string provider_name
        string provider_ticker
        string provider_url
        string source
    }
    PRICES_EOD {
        int asset_listing_id PK
        string resolution PK "1D 1W 1M"
        timestamptz time PK "session date, midnight UTC"
        int asset_id
        float open
        float high
        float low
        float close
        float adj_close
        bigint volume
    }
```

## Identité

| Table | Règle |
|---|---|
| `assets` | Une ligne par ISIN : index unique partiel `uq_assets_isin_not_null` (`WHERE isin IS NOT NULL`) |
| `asset_listings` | Unique sur `(asset_id, ticker, exchange, currency)` (`uq_asset_listing_identity`) ; `is_primary` marque la cotation par défaut, au plus une par instrument (`uq_asset_listings_one_primary`, index unique partiel) |
| `asset_mappings` | Unique sur `(asset_listing_id, provider_name)`. Une correspondance sans cotation s'applique à toutes les cotations de l'instrument. `source` indique d'où vient l'identifiant : `csv_import`, `manual`, `isin_search`, `ticker_check`, `symbol_not_found`. Le CIK de la SEC est une correspondance de l'instrument (fournisseur `SEC`, sans cotation), tout comme le LEI de ses rapports ESEF (fournisseur `LEI`, source `isin_check`) |

`assets.gic_sector`, `gic_group`, `gic_industry` et `gic_sub_industry` restent vides tant qu'il n'existe pas de vraie source GICS : Yahoo ne publie pas de GICS, et son secteur et son industrie vont dans `assets.sector` et `assets.industry`. Les versions précédentes les copiaient dans `gic_sector` et `gic_industry` ; ces valeurs ne sont pas effacées.

La correspondance Yahoo Finance d'une cotation contient son **symbole vérifié** (trouvé à partir de l'ISIN et contrôlé par rapport à la devise de la cotation) ou, avec `source = 'manual'`, un symbole que vous avez saisi à la main.

## Prix

| Table | Description |
|---|---|
| `prices_eod` | Hypertable TimescaleDB. Clé `(asset_listing_id, resolution, time)` : une série par cotation et par résolution. `time` est la date de la séance à minuit UTC. `open`, `high`, `low`, `close` sont les prix négociés ajustés des splits ; `adj_close` est aussi ajusté des dividendes. Les chunks de plus de 14 jours sont compressés (segmentés par cotation et résolution) |
| `price_series_adjustments` | Une ligne par série (cotation et résolution) : comment ses barres sont ajustées (`scheme`) et quand elle a été récupérée d'un seul tenant pour la dernière fois (`fetched_at`). Une série sans ligne est récupérée de nouveau en entier à sa prochaine ingestion |
| `prices_weekly`, `prices_monthly` | Agrégats continus des barres journalières, par cotation, rafraîchis chaque jour ; utilisés lorsqu'aucune ligne `1W`/`1M` n'est enregistrée pour la cotation |
| `prices_intraday` | Hypertable des bougies d'une minute issues du flux temps réel, par instrument, chunks d'un jour, purgée après 30 jours |
| `realtime_subscriptions` | Tickers diffusés, restaurés au démarrage |
| `ingest_log` | Une ligne par ingestion : statut, source, lignes, plage, durée, erreur |

## Fondamentaux

| Table | Description |
|---|---|
| `fundamentals_highlights` | Dernier instantané d'un instrument (valorisation, rentabilité, dividende, positions vendeuses, solvabilité). `dividend_yield` est un ratio |
| `financial_statements` | Une ligne par type d'état (compte de résultat, bilan, flux de trésorerie), période fiscale et fréquence. Un exercice correspond à trois lignes ; les calculs les regroupent avec `financials/fiscal_years.py`. `currency` est la devise des états donnée par Yahoo (`NULL` si inconnue) ; le DCF est fait dans cette devise. Les lignes dont les ratios ont besoin ont été ajoutées par la migration 030 : `total_current_assets`, `total_current_liabilities`, `ppe_net`, `accounts_payable` (bilan) et `income_before_tax` (compte de résultat) ; une banque ou un assureur laisse les lignes courantes à `NULL`. Un rafraîchissement n'écrit que les lignes qui ont une valeur : un chiffre que Yahoo ne donne plus reste, et une période sans aucune valeur ne crée pas de ligne. `short_term_investments` est vidé quand la trésorerie vient de la ligne qui contient déjà ces placements, pour qu'aucun ratio ne les compte deux fois |
| `xbrl_facts` | Faits des dépôts XBRL de la SEC, gardés à part de Yahoo : une valeur par `(cik, taxonomy, concept, unit, period_end, duration_days)`. `duration_days` vaut 0 pour un bilan à une date. Un retraitement remplace la valeur, et `accession`, `form` et `filed` nomment le dépôt d'où elle vient |
| `sec_company_loads` | Une ligne par société (CIK) : nom à la SEC, date de la dernière lecture de ses faits, dépôt le plus récent gardé, nombre de faits |
| `esef_filings` | Les rapports ESEF de l'index de filings.xbrl.org, une ligne par `fxo_id` : LEI de la société, période donnée par l'index (peut être fausse), pays, liens, nombre d'erreurs, et ce que la dernière lecture a trouvé : `read_status` (`read`, `refused` avec sa raison, `missing`), `report_end` (la vraie période, tirée des chiffres), nombre de valeurs, de ventilations écartées et de conflits écartés |
| `esef_facts` | Les totaux des rapports ESEF, gardés à part de Yahoo : une valeur par `(lei, taxonomy, concept, unit, period_end, duration_days)` ; `taxonomy` vaut `ifrs-full` ou le préfixe d'une extension de la société. Un retraitement remplace la valeur ; `fxo_id` nomme le rapport, et les valeurs partent avec lui |
| `esef_entity_loads` | Une ligne par société (LEI) : nom légal, date de la dernière lecture de ses rapports, nombre de rapports, dernière période lue, nombre de valeurs |
| `earnings_history`, `earnings_trend` | BPA réel contre estimé ; estimations des analystes pour `0q`, `+1q`, `0y`, `+1y` |
| `analyst_ratings` | Une ligne par instrument, réécrite à chaque enrichissement : objectifs de cours moyen, médian, bas et haut, nombre d'analystes, votes du mois en cours et leur consensus. Une valeur que la récupération ne donne pas vaut `NULL` (inconnue, pas zéro) |
| `esg_scores` | Scores E/S/G et 15 indicateurs de controverse |
| `outstanding_shares_history` | Historique du nombre d'actions |
| `etf_details`, `etf_holdings` | Lues pour les ETF mais pas écrites par l'application aujourd'hui |
| `fundamentals` | Table historique, plus écrite |

Ces tables sont écrites par l'enrichissement approfondi à partir de Yahoo Finance (`/fundamental/deep`, `import_assets.py --enrich-only`).

### Après la mise à jour vers la migration 030 {#after-the-upgrade-to-migration-030}

Les versions précédentes écrivaient chaque ligne d'un état à chaque rafraîchissement, `NULL` compris, et une période vide créait une ligne sans chiffre. Ces lignes peuvent être supprimées une fois, à la main (aucune migration ne le fait) : aucun lecteur n'en tire rien, et le prochain enrichissement recrée la ligne si Yahoo remplit la période. Comptez-les d'abord, puis supprimez-les dans une transaction et vérifiez que le nombre correspond :

```sql
-- Rows of financial_statements whose every figure column is NULL.
SELECT count(*)
FROM financial_statements AS fs
WHERE NOT EXISTS (
    SELECT 1
    FROM jsonb_each(
        to_jsonb(fs) - ARRAY['id', 'asset_id', 'statement_type', 'period_type',
                             'period_end', 'fetched_at', 'currency']
    ) AS figure(name, value)
    WHERE figure.value <> 'null'::jsonb
);

BEGIN;
DELETE FROM financial_statements AS fs
WHERE NOT EXISTS (
    SELECT 1
    FROM jsonb_each(
        to_jsonb(fs) - ARRAY['id', 'asset_id', 'statement_type', 'period_type',
                             'period_end', 'fetched_at', 'currency']
    ) AS figure(name, value)
    WHERE figure.value <> 'null'::jsonb
);
COMMIT;  -- or ROLLBACK if the count differs
```

Les chiffres qu'un rafraîchissement précédent a déjà remplacés par `NULL` ne peuvent pas être reconstruits depuis Yahoo ; ils ne peuvent revenir que d'une sauvegarde ou des dépôts SEC et ESEF (`xbrl_facts`, `esef_facts`). Les nouvelles lignes des dépôts SEC demandent de relire les sociétés : `scripts/load_sec.py --force` (`xbrl_facts` ne garde que les concepts que Fonrex associe). `scripts/statements_coverage.py` indique ensuite, par source (Yahoo, SEC, ESEF), la part des instruments dont le dernier exercice contient chaque ligne.

## Actualités, macro et utilisation

| Table | Description |
|---|---|
| `news_articles` | Unique sur `url` ; index pour le flux et les statistiques. Les anciens articles ne sont pas purgés automatiquement |
| `macro_rates_cache` | Séries lues sur FRED et à la BCE (`source`), unique sur `(series_id, observation_date)` |
| `macro_observations` | Indicateurs Eurostat, taux mensuels à 3 mois et rendements des obligations d'État à 10 ans de l'OCDE (source `oecd`, indicateurs `rate_3m` et `rate_10y`) le SONIA mensuel de la Banque d'Angleterre (source `boe`, indicateur `rate_on`, `geo` `GBR`) et l'indice annuel des prix du PNB américain de FRED (source `fred`, indicateur `gnp_deflator`, `geo` `USA`, fréquence `annual`, unité `index` ; le terme de taille du score d'Ohlson) : une valeur par `(source, indicator, geo, period)` ; une période est datée de son premier jour et une révision remplace sa valeur ; `status` garde le marqueur de la source (`e` pour une estimation) |
| `macro_series_loads` | Une ligne par série (indicateur et pays) : date de la dernière lecture, première et dernière période, dernière mise à jour annoncée par la source |
| `yield_curve_points` | Courbes de taux quotidiennes du Trésor américain (nominale depuis 1990, réelle depuis 2003) : un taux par `(source, curve, rate_date, tenor)`, en ratio (un taux réel peut être négatif) ; `tenor_months` trie une courbe ; une maturité non publiée un jour n'a pas de ligne |
| `yield_curve_loads` | Une ligne par année d'une courbe : date de la dernière lecture, nombre de jours, premier et dernier jour. Une année passée lue après sa fin n'est plus relue |
| `cot_weeks` | Commitments of Traders de la CFTC (`legacy` depuis 1986, `tff` et `disaggregated` depuis juin 2006) : une ligne par `(report, market_code, report_date)`, le marché étant son code CFTC (`13874A`), avec le nom du marché cette semaine-là, l'unité de ses contrats et son open interest |
| `cot_positions` | Les positions de chaque type d'intervenant sur une ligne, en contrats : `long`, `short`, et `spreading` pour les types qui en ont (une position non déclarable peut être négative dans l'historique Legacy) ; supprimées avec leur ligne |
| `cot_loads` | Une ligne par année d'un rapport : date de la dernière lecture, fichier qui la contenait, nombre de dates de rapport, première et dernière. Les années jusqu'en 2016 viennent d'un fichier historique par rapport |
| `usage_logs` | Une ligne par requête API, écrite par lots en arrière-plan ; l'IP n'est pas conservée sauf si `USAGE_LOG_IP` le demande ; purgée après `USAGE_LOG_RETENTION_DAYS` |

## Facteurs et taux de change {#factors-and-exchange-rates}

| Table | Description |
|---|---|
| `factor_returns` | Rendements de la Kenneth French Data Library, en ratios et en dollars US. Clé `(dataset, frequency, period_end, factor)` ; un fichier est remplacé en entier à chaque téléchargement |
| `factor_dataset_loads` | Une ligne par fichier (jeu de données et fréquence) : date du téléchargement, première et dernière période, nombre de périodes, `source_note` (par ex. `CRSP 202608`) |
| `fx_rates` | Cours de référence de la BCE : `per_eur` unités de `currency` pour un euro, clé `(currency, rate_date)` |
| `fx_rate_loads` | Une ligne par devise : date de la dernière demande, premier et dernier jour stockés |

Voir [Facteurs Fama/French](../api-reference/factors.md).

## Surveillance

| Table | Description |
|---|---|
| `provider_health_log` | Hypertable, une ligne par valeur vérifiée (`check_type` `canary`, `realtime` ou `consensus`), rétention de 30 jours |
| `provider_health_daily` | Agrégat quotidien par fournisseur, unique sur `(provider_name, date)` |
| `provider_alerts` | Alertes `canary_failed` et `high_outlier_rate`, actives ou résolues |
