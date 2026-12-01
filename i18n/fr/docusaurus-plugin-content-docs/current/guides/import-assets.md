---
id: "import-assets"
title: "Guide du pipeline d'import CSV d'actifs"
sidebar_label: "Importer des actifs"
description: "Importer des instruments et des cotations depuis des fichiers CSV avec import_assets.py"
---

# Guide du pipeline d'import CSV d'actifs

`import_assets.py` charge des instruments et leurs cotations depuis des fichiers CSV dans le catalogue. Il est idempotent : importer deux fois un fichier met à jour les lignes au lieu de les dupliquer.

## Format CSV

```csv
name,ticker,isin,productType,currency
Airbus SE,AIR.PA,NL0000235190,STOCK,EUR
Apple Inc,AAPL,US0378331005,STOCK,USD
Apple Inc,APC.DE,US0378331005,STOCK,EUR
iShares Core MSCI World UCITS ETF,EUNL.DE,IE00B4L5Y983,ETF,EUR
```

| Colonne | Règle |
|---|---|
| `name` | Non vide |
| `ticker` | 20 caractères au maximum |
| `isin` | 12 caractères, `[A-Z]{2}[A-Z0-9]{10}` |
| `productType` | `STOCK` ou `ETF` |
| `currency` | 3 lettres majuscules |

Les lignes sont dédupliquées sur `(isin, ticker, currency)`. La place de marché d'une cotation est déduite du suffixe du ticker (`AIR.PA` → `XPAR`, `BMW.DE` → `XETR`) ; un ticker sans suffixe n'a pas de place de marché.

L'image fournit deux catalogues : `data/etf.csv` et `data/stocks.csv`.

## Ce que l'import écrit

```
CSV file
  │ parse_csv(): validation, deduplication
  ▼
AssetImporter.run()  — batches of 200 rows
  ├─ one row of assets per ISIN
  ├─ one row of asset_listings per (instrument, ticker, exchange, currency)
  └─ default mappings: YahooFinance and GoogleFinance
```

- La première cotation d'un instrument est sa cotation **principale** ; tant qu'aucune n'est principale, une cotation en USD, GBP, JPY, CHF, CAD ou AUD le devient. Les cotations déjà enregistrées par un lot ou un import précédent comptent : un instrument a **au plus une cotation principale**, garanti par l'index unique `uq_asset_listings_one_primary` (migration 029).
- Une ligne dont la place est connue (par le fichier ou le suffixe du ticker) correspond à la cotation de cette place uniquement. Une ligne **sans place** correspond à la cotation du même instrument, ticker et devise quelle que soit sa place, la principale d'abord, puis la plus ancienne : l'enrichissement remplit la place vide d'une cotation importée, et réimporter le fichier ne doit pas en créer une seconde.
- L'import n'effectue **aucun appel réseau**. La correspondance Yahoo Finance qu'il écrit est le ticker du fichier, non vérifié : la première ingestion ou la première requête de données fondamentales sur la cotation la remplace par le symbole Yahoo vérifié à partir de l'ISIN et de la devise.

## Commandes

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

Options : `--batch-size` (lignes par transaction, 200), `--verbose`.

Un simple nom de fichier est recherché dans `data/isin_data/`, puis dans le dossier de l'application ; un chemin relatif ou absolu est utilisé tel quel.

## Enrichissement depuis Yahoo Finance

L'enrichissement détaillé (profil, chiffres clés, états financiers, résultats, recommandations des analystes) est une étape distincte :

```bash
# One instrument
docker compose exec fonrex-api python import_assets.py --enrich-only --isin US0378331005

# The instruments of a file
docker compose exec fonrex-api python import_assets.py --enrich-only --file data/etf.csv --limit 100
```

`--enrich-only` a besoin de `--isin` ou de `--file`. Yahoo est interrogé avec le symbole vérifié de la cotation principale ; un instrument sans symbole vérifié est ignoré et le journal en indique la raison. L'étape de profil remplit les champs vides de l'instrument (secteur, industrie, résumé, site web…) et la place et la devise vides de la cotation pour laquelle le symbole a été vérifié ; les valeurs existantes sont gardées. `GET /fundamental/deep?ticker=...&refresh=true` fait de même pour un instrument via l'API.

`make db-seed` importe le catalogue par défaut et l'enrichit (`scripts/seed_database.py --enrich`).

## Supprimer les doublons d'ISIN

Les bases de données créées avant la règle d'unicité des ISIN peuvent contenir deux fois le même ISIN. `scripts/clean_isin_duplicates.py` les fusionne sur la ligne la plus ancienne :

```bash
docker compose exec fonrex-api python scripts/clean_isin_duplicates.py --diagnose-only   # read only
docker compose exec fonrex-api python scripts/clean_isin_duplicates.py --dry-run         # run, then roll back
docker compose exec fonrex-api python scripts/clean_isin_duplicates.py --create-index    # clean + unique index
```

## Supprimer les doublons de cotations {#removing-listing-duplicates}

Avant la règle ci-dessus, réimporter un fichier après son enrichissement créait une seconde cotation (place vide) à côté de la cotation enrichie. `scripts/clean_listing_duplicates.py` les supprime et garde la plus ancienne :

```bash
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --dry-run   # exécute, puis annule
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py             # nettoyage
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --isin US0378331005 --dry-run
```

- Un doublon sans prix est supprimé, avec ses mappings.
- Sans `--move-prices`, un doublon qui a des prix est signalé et conservé. Les prix sont revérifiés juste avant chaque suppression : le script peut tourner pendant que le planificateur ingère.
- Quand le doublon supprimé était la cotation principale, la cotation gardée devient principale.

### Déplacer les prix d'un doublon {#moving-the-prices-of-a-duplicate}

Un doublon a en général des prix parce qu'un ancien import l'a lui aussi marqué comme cotation principale : ce sont les prix du même instrument, dans la même devise que la cotation gardée. `--move-prices` les donne à la cotation gardée, puis supprime le doublon. Mettez le planificateur en pause pendant l'exécution, et faites d'abord une répétition : le rapport donne les barres déplacées et écartées par cotation.

```bash
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --move-prices --dry-run
docker compose exec fonrex-api python scripts/clean_listing_duplicates.py --move-prices
```

- Chaque série (résolution) du doublon est vérifiée séparément. Quand la cotation gardée a des barres à cette résolution, les deux séries doivent concorder sur les séances communes (clôture à 1 % près ; une clôture absente d'un seul côté est une différence), et au moins cinq séances doivent être comparées — pour une série du doublon de cinq barres ou moins, autant que la plus courte des deux séries en contient.
- Quand la cotation gardée n'a aucune barre à cette résolution, rien ne peut être comparé : la série n'est déplacée que si la cotation gardée finit avec un symbole Yahoo de confiance (le sien, ou celui transmis par le doublon), pour que la prochaine ingestion la récupère à nouveau en entier.
- Tout ou rien : si une série échoue, rien n'est déplacé et le doublon est signalé avec la comparaison de chaque résolution. Il peut contenir les prix d'un autre instrument : vérifiez-le à la main.
- Sinon, les barres qui manquent à la cotation gardée sont déplacées ; sur une séance commune, la barre gardée reste, et seuls les champs qui lui manquent (volume, clôture ajustée…) sont pris au doublon. Une série qui reçoit des barres est récupérée à nouveau en entier à sa prochaine ingestion, sur une seule base d'ajustement. Les agrégats hebdomadaires et mensuels sont rafraîchis sur la période des barres déplacées.
- Un symbole Yahoo de confiance du doublon (vérifié, ou saisi à la main) passe à la cotation gardée quand celle-ci n'en a pas ; ses autres mappings sont supprimés avec lui.

## Étape suivante

Ingérez les prix des cotations importées : voir [Ingérer des données historiques](ingest-historical-data.md).
