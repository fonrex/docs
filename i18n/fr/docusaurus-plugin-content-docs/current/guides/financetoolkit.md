---
id: "financetoolkit"
title: "FinanceToolkit depuis votre instance"
sidebar_label: "FinanceToolkit"
description: "Alimenter FinanceToolkit dans un notebook avec les états financiers et les prix de votre instance Fonrex, lus par l'API HTTP avec une clé en lecture seule"
---

# FinanceToolkit depuis votre instance

[FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) calcule des ratios, des modèles et des scores à partir d'états financiers et de prix journaliers, qu'il télécharge d'habitude chez Financial Modeling Prep ou Yahoo Finance. Un petit module du dépôt Fonrex, `integrations/financetoolkit/fonrex_financetoolkit.py`, lui donne à la place les données de votre instance : les états financiers vérifiés par Fonrex (le dépôt SEC ou ESEF d'abord, puis Yahoo pour le même exercice et la même devise) et vos prix stockés.

Le module tourne dans un notebook, partout où tourne FinanceToolkit. Il lit l'**API HTTP** de votre instance avec une **clé en lecture seule**, jamais la base de données (le notebook n'est pas sur le serveur), et n'appelle que des routes qui n'écrivent rien. Ni le module ni FinanceToolkit ne sont dans l'image de l'API : FinanceToolkit n'est pas une dépendance de Fonrex.

:::tip Fonrex calcule les mêmes chiffres
`GET /ratios/{ticker}` et `GET /scores/{ticker}` donnent les ratios et les scores de Piotroski, Altman, Beneish et Ohlson calculés dans Fonrex, avec la source et la raison de chaque `null` (voir [Ratios et scores](../api-reference/ratios-scores.md)). Utilisez FinanceToolkit pour ses autres modèles, ou pour travailler dans ses tableaux.
:::

## Mise en place

Dans l'environnement du notebook :

```bash
pip install financetoolkit httpx pandas
```

Copiez `integrations/financetoolkit/fonrex_financetoolkit.py` du dépôt Fonrex à côté du notebook. Il n'a besoin que de pandas, et vous lui passez le client HTTP. Donnez ensuite au notebook une clé en lecture seule (`FONREX_READ_ONLY_API_KEYS` dans `.env`, voir [Configuration](../getting-started/configuration.md)).

Le module lit les prix déjà stockés et n'en télécharge aucun. Ingérez d'abord les prix journaliers de chaque cotation, avec une clé à accès complet :

```bash
curl -X POST -H "Authorization: Bearer <full-access key>" \
  "http://localhost:5000/historical/ingest?ticker=AAPL&resolution=1D"
```

## Utilisation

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

`listings` choisit une cotation d'un ticker partagé par plusieurs, comme le font les routes de Fonrex : `fetch_inputs(client, ["AIR"], listings={"AIR": {"exchange": "XPAR"}})`.

**Lisez `inputs.warnings` avant d'utiliser les chiffres.** Ils nomment les lignes que Fonrex a dérivées plutôt que lues dans un dépôt (résultat avant impôt, dette totale, total du passif…), les lignes lues dans un autre concept que l'année précédente, des états qui changent de devise au fil des ans, une banque ou un assureur, une cotation et des états dans deux devises, et les lignes écrites à 0 (plus bas).

## Ce que lit le module

| Route | Pour quoi |
|---|---|
| `GET /statements/{ticker}?years=…` | Les lignes annuelles que lisent les ratios et scores de Fonrex, chacune avec sa source ([référence](../api-reference/ratios-scores.md#get-statementsticker)) |
| `GET /ticker/{symbol}/history?interval=1D` | Les prix journaliers stockés pour la cotation |

Il n'appelle jamais `GET /eod/{ticker}` : cette route ingère une cotation dont elle ne détient rien, ce qui est une écriture et une requête à un fournisseur, même avec une clé en lecture seule.

## Conventions

- **Noms.** Chaque ligne est écrite sous les noms normalisés de FinanceToolkit (`total_equity` devient à la fois `Total Shareholder Equity` et `Total Equity`) : aucun `format_location` n'est nécessaire. La table complète est `LINE_NAMES` dans le module.
- **Signes.** Les investissements, dividendes versés et rachats d'actions sont négatifs, comme dans les états que télécharge FinanceToolkit. Les charges d'intérêts et les amortissements restent positifs. Fonrex lui-même les sert tous en montants positifs.
- **Lignes calculées.** Le coût des ventes, l'EBIT, l'EBITDA, le flux de trésorerie disponible, la dette nette, la trésorerie et placements à court terme, le goodwill et les incorporels sont calculés comme dans Fonrex, et seulement quand toutes les lignes nécessaires sont là. Une ligne que Fonrex n'a pas est laissée de côté, jamais mise à zéro, sauf :
  - les placements à court terme non publiés comptent pour zéro dans la dette nette, comme dans les ratios de Fonrex ;
  - `Preferred Stock`, et `Minority Interest` quand ils ne sont pas publiés, sont écrits à **0**, les exercices nommés dans `warnings`. La valeur d'entreprise et le P/B de Fonrex laissent de côté les actions de préférence et n'ajoutent les intérêts minoritaires que s'ils sont publiés ; FinanceToolkit ne calcule aucun de ces ratios sans ces lignes. Pour un émetteur avec des actions de préférence, ou des intérêts minoritaires non publiés, ces chiffres en sont faussés d'autant.
- **Périodes.** Les colonnes sont les fins d'exercice. FinanceToolkit étiquette chacune avec l'année civile où tombe l'essentiel de l'exercice, et valorise ses ratios de marché au cours de fin de cette année civile ; Fonrex prend le cours de fin d'exercice. Pour un émetteur dont l'exercice ne finit pas en décembre, les ratios de valorisation diffèrent. `toolkit_kwargs()` fixe `start_date` au début du plus ancien exercice lu (FinanceToolkit garde cinq ans par défaut).
- **Devises.** Les prix cotés en pence (`GBX`), `ZAC` ou `ILA` sont convertis dans l'unité principale. Des prix et des états dans deux devises ne sont pas convertis, et un avertissement le dit.
- **Un ticker dont l'instance n'a rien.** Un ticker sans états stockés (`/statements` répond 404) est laissé de côté ; un ticker sans prix stockés reçoit des prix vides (NaN) plutôt qu'aucun, car FinanceToolkit télécharge chez Yahoo les prix de tous les tickers quand un seul manque. `warnings` dit lesquels.

## Ce qui passe encore par le réseau

`toolkit_kwargs()` passe `api_key=""`, `use_cached_data=False` et `benchmark_ticker=None` : FinanceToolkit n'a pas d'abonnement Financial Modeling Prep, n'écrit pas de cache et ne télécharge pas d'indice de référence, et la création du `Toolkit` ne demande rien.

Mais le premier chiffre qui lit les prix (une capitalisation, un P/E, un Z d'Altman, un chiffre de risque ou de performance) fait **télécharger à FinanceToolkit les taux du Trésor américain chez Yahoo Finance**, même avec les prix fournis. Hors ligne, le téléchargement échoue sans bruit : les chiffres de marché sont calculés, mais pas le ratio de Sharpe ni les autres chiffres sur un taux sans risque (son message dit alors `'Adj Close' is missing`, ce qui n'est pas la cause). Quelle que soit la devise de la cotation, ce taux est le taux américain : `GET /risk/{ticker}` donne un ratio de Sharpe sur le taux court de la devise de la cotation (voir [Mesures de risque](../api-reference/risk.md)).

## Ce que FinanceToolkit ne peut pas calculer avec ces états

FinanceToolkit signale qu'une ligne manque et ne donne pas de chiffre, plutôt qu'un chiffre faux :

| Chiffre de FinanceToolkit | Ligne qu'il demande | Chez Fonrex |
|---|---|---|
| F-score de Piotroski | `Common Stock Issued` | `GET /scores/{ticker}` (critère des actions sur le nombre d'actions) |
| Rendement du dividende | `Dividends` par action dans les prix | `GET /ratios/{ticker}` (`dividend_yield`, tiré du tableau des flux) |
| Rentabilité des actifs corporels, couverture des actifs | `Goodwill`, quand la société n'en publie pas | — |
| Taux d'impôt décaissé, ratios d'intérêts payés, fonds issus des opérations sur dette, rentabilité opérationnelle | `Income Taxes Paid`, `Interest Paid`, `Stock Based Compensation`, `Deferred Tax Liabilities`, `Prepaids` | — |

`collect_valuation_ratios()` échoue en entier sur son rendement du dividende : appelez ses ratios un par un (`toolkit.ratios.get_price_to_book_ratio()`, `get_enterprise_value()`, `get_ev_to_ebitda_ratio()`, `get_price_to_earnings_ratio()`).

## Différences avec les chiffres de Fonrex

Sur les mêmes états, les chiffres communs concordent à 1e-12 près. Les différences viennent des conventions de FinanceToolkit, pas des données : le cours de fin d'année civile, le rendement du dividende, la dette nette (Fonrex déduit aussi les placements à court terme), le critère des actions de Piotroski, et le terme de taille d'Ohlson (Fonrex : en dollars américains, déflaté par l'indice des prix du PNB américain).

Lu sur une instance avec FinanceToolkit 2.3.4 (décembre 2026) : la marge nette, le ROE, le ROA, le ratio de liquidité générale et la dette sur capitaux propres d'Apple pour les exercices 2024 à 2026 étaient ceux de `GET /ratios/AAPL` ; son P/E ne différait que par la date du cours (34,22 à la fin de l'exercice 2025, 36,42 à la fin de l'année civile).
