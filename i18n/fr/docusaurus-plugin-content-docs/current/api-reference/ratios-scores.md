---
id: "ratios-scores"
title: "Référence de l'API des ratios et scores"
sidebar_label: "Ratios et scores"
description: "Ratios financiers, scores de Piotroski, Altman, Beneish et Ohlson d'une cotation par exercice, et les lignes des états financiers qu'ils lisent, chacune avec sa source"
---

# Référence de l'API des ratios et scores

Trois routes transforment les états financiers annuels stockés dans votre base en chiffres qu'un investisseur lit en premier. Tout est calculé dans Fonrex, à partir des états déjà stockés : aucune route ne télécharge un dépôt ni n'interroge un fournisseur.

| Route | Rôle |
|---|---|
| `GET /ratios/{ticker}` | Ratios de rentabilité, de liquidité, d'efficacité, de solvabilité et de valorisation, par exercice |
| `GET /scores/{ticker}` | F-score de Piotroski, Z'' et Z original d'Altman, M-score de Beneish et O-score d'Ohlson, chacun avec ses composantes |
| `GET /statements/{ticker}` | Les lignes des états financiers que lisent les ratios et scores, chacune avec sa source, son concept et si elle est dérivée |

Les ratios et scores existent aussi en [widgets OpenBB](./openbb.md) (`fonrex_ratios`, `fonrex_scores`) et en formules Google Sheets (`=FONREX_RATIO()`, `=FONREX_SCORE()`, voir le [guide Google Sheets](../guides/google-sheets-connector.md)). `/statements` alimente [FinanceToolkit](../guides/financetoolkit.md) dans un notebook.

**Avant le premier appel**, stockez les états financiers de la société : `GET /fundamental/deep?ticker=AAPL&refresh=true` (Yahoo), `POST /sec/AAPL/refresh` ([dépôts SEC](./sec-filings.md)) ou `POST /esef/AIR.PA/refresh` ([rapports ESEF](./esef-filings.md)). Les ratios de valorisation ont aussi besoin des prix journaliers de la cotation (`POST /historical/ingest`, voir [Prix historiques](./historical.md)), et le terme de taille d'Ohlson de l'indice des prix américain (plus bas).

---

## Paramètres communs

Les trois routes prennent les mêmes paramètres.

| Paramètre | Type | Défaut | Description |
|---|---|---|---|
| `years` | entier | `5` | Exercices rendus, du plus récent au plus ancien (1 à 10) |
| `currency` | texte | — | Devise de la cotation à lire, quand le ticker en désigne plusieurs |
| `exchange` | texte | — | Place de la cotation à lire |
| `isin` | texte | — | Instrument de la cotation à lire, quand plusieurs partagent un ticker |
| `force_refresh` | booléen | `false` | `/ratios` et `/scores` seulement : calculer à nouveau au lieu de rendre la réponse en cache |

Chaque réponse donne le `ticker`, la cotation lue (`listing`), `years_asked`, `statements.filing` (`sec` ou `esef` quand un dépôt est stocké, `null` sinon), un élément par exercice dans `years`, et les `warnings` de toute la réponse. Chaque exercice donne sa fin (`period_end`), la devise (`currency`) de ses états, sa source principale (`primary_source` : `sec`, `esef` ou `yahoo`), `classified_balance_sheet` (`false` pour un bilan sans totaux courants et non courants : une banque, un assureur, une présentation par liquidité) et ses propres `warnings`.

## D'où viennent les lignes

Un exercice prend ses lignes dans le **dépôt SEC**, sinon dans le **rapport ESEF** (jamais les deux), et une ligne absente du dépôt chez **Yahoo**, seulement pour le même exercice (fins de période à 7 jours près) et dans la même devise. Un chiffre dont les lignes viennent de deux sources d'états financiers le dit (`mixed_sources`).

- **Signes.** Les investissements (capex), dividendes versés, rachats d'actions, charges d'intérêts et dotations aux amortissements sont pris en **montants positifs**, quel que soit le signe de la source ; l'impôt garde son signe.
- **Calculés de la même façon pour toutes les sources**, jamais lus dans les colonnes de Yahoo : EBITDA (résultat opérationnel + amortissements), flux de trésorerie disponible (flux opérationnel − capex), EBIT (le résultat opérationnel), coût des ventes (chiffre d'affaires − marge brute), besoin en fonds de roulement, dette nette (dette totale − trésorerie − placements à court terme).
- **Lignes dérivées.** Une ligne qu'aucune source ne publie peut être calculée à partir des lignes d'une seule source, et elle est alors nommée dans `derived_inputs` : le résultat avant impôt (résultat net + impôt), le total du passif (capitaux propres et passif − capitaux propres, intérêts minoritaires compris), la dette totale d'un dépôt (emprunts + dettes locatives), les frais commerciaux et administratifs (frais commerciaux + frais administratifs, jamais les frais administratifs seuls). Une ligne que Yahoo donne pour le même exercice passe d'abord.
- **Non publiées.** Les placements à court terme non publiés comptent pour zéro dans la dette nette, avec un avertissement. Toute autre ligne manquante laisse le chiffre à `null` avec `line_not_published` et la ligne dans `missing`.
- **Concept changé.** Une ligne lue dans un autre concept XBRL que l'année précédente (les immobilisations corporelles nettes d'Airbus avec ses droits d'utilisation à partir de 2024) est signalée par un avertissement. Un indice de Beneish sur cette ligne vaut `null` (`concept_changed`).

## Conventions

- **Soldes.** Un flux rapporté à un solde (ROA, ROE, ROIC, rotations, DSO, DIO, DPO) prend la **moyenne des soldes d'ouverture et de clôture** : le premier exercice stocké n'en a donc pas (`no_previous_year`). La liquidité, la solvabilité et la valorisation prennent le solde de clôture. Une année compte 365 jours. États annuels seulement.
- **Valeur de marché.** La clôture négociée (non ajustée des dividendes) de la dernière séance à la fin de l'exercice ou avant, 7 jours au plus, dans l'unité principale de sa devise (pence convertis en livres), convertie dans la devise des états au taux BCE du jour, multipliée par le nombre moyen pondéré d'actions **dilué** de l'exercice (le nombre de base, signalé, quand le dilué n'est pas publié). Les exercices précédant un saut du nombre d'actions d'un facteur 1,8 ou plus n'ont pas de chiffre de marché (`share_split_suspected`) : les clôtures sont ajustées des divisions ultérieures, les actions des anciens dépôts ne le sont pas.
- **Unités.** Chaque chiffre est un nombre avec son unité (`unit`) : `ratio` (`0.12` pour 12 %), `times`, `days`, `amount` (dans la devise des états), `score`, `probability`, `index` ou `flag` (1 ou 0).
- **Jamais `NaN`, jamais une valeur par défaut.** Un chiffre qui ne peut pas être mesuré vaut `null`, avec sa raison (`reason`).

### Raisons d'un `null`

| Raison | Signification |
|---|---|
| `unclassified_balance_sheet` | Pas de totaux courants et non courants (banque, assureur, présentation par liquidité) |
| `line_not_published` | Une ligne dont la formule a besoin n'est dans aucune source de l'exercice ; les lignes sont dans `missing` |
| `concept_changed` | Une ligne est lue dans un autre concept que l'année précédente |
| `no_previous_year` | Un solde moyen ou une variation demande l'exercice précédent, qui n'est pas stocké |
| `zero_denominator` | Le dénominateur est nul |
| `non_positive_income_before_tax` | Un taux d'impôt d'un exercice en perte (ou à zéro) avant impôt |
| `non_positive_amount` | Le logarithme d'un montant qui n'est pas positif |
| `no_price` | Pas de clôture négociée dans les 7 jours avant la fin de l'exercice |
| `no_fx_rate` | Pas de taux BCE pour convertir le prix ou les montants |
| `share_split_suspected` | Le nombre d'actions saute comme lors d'une division |
| `no_shares` | Pas de nombre d'actions pour l'exercice |
| `financial_company` | Un score estimé sur des sociétés non financières, demandé pour une banque ou un assureur |
| `missing_components` | Un score dont toutes les composantes ne sont pas mesurées |
| `currency_mismatch` | Des données dans deux devises qui ne peuvent pas être converties |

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

Les chiffres ci-dessus sont des exemples et chaque famille est réduite à un ou deux ratios : chaque ratio du tableau ci-dessous figure dans la réponse, à `null` avec sa raison quand il ne peut pas être mesuré. `market` donne le prix de fin d'exercice dans la devise de la cotation, `fx_rate` le nombre d'unités de la devise des états pour une unité de celle de la cotation, et `reason` quand il n'y a pas de chiffre de marché.

| Famille | Clé | Formule | Unité |
|---|---|---|---|
| `profitability` | `gross_margin`, `operating_margin`, `ebitda_margin`, `net_margin` | marge brute, résultat opérationnel, EBITDA, résultat net / chiffre d'affaires | ratio |
| | `roa`, `roe` | résultat net / actif total moyen, capitaux propres moyens | ratio |
| | `roic` | résultat opérationnel × (1 − t) / (capitaux propres moyens + dette totale moyenne), `t` le taux d'impôt effectif borné à [0, 1], 0 pour une perte avant impôt | ratio |
| | `effective_tax_rate` | impôt / résultat avant impôt | ratio |
| `liquidity` | `current_ratio`, `quick_ratio`, `cash_ratio` | actif courant ; trésorerie + placements à court terme + créances ; trésorerie + placements à court terme — sur le passif courant | times |
| | `operating_cash_flow_ratio` | flux de trésorerie opérationnel / passif courant | times |
| `efficiency` | `asset_turnover`, `fixed_asset_turnover` | chiffre d'affaires / actif total moyen, immobilisations corporelles nettes moyennes | times |
| | `dso`, `dio`, `dpo` | créances moyennes / chiffre d'affaires, stocks moyens et dettes fournisseurs moyennes / coût des ventes, × 365 | days |
| | `cash_conversion_cycle` | DSO + DIO − DPO | days |
| `solvency` | `debt_to_equity`, `debt_to_assets` | dette totale / capitaux propres, actif total | times |
| | `net_debt_to_ebitda` | dette nette / EBITDA | times |
| | `interest_coverage` | résultat opérationnel / charges d'intérêts | times |
| `valuation` | `market_cap` | prix × taux de change × actions | amount |
| | `pe` | prix / (résultat net / actions), gardé quand il est négatif | times |
| | `pb`, `ps` | capitalisation / capitaux propres, chiffre d'affaires | times |
| | `enterprise_value` | capitalisation + dette totale (+ intérêts minoritaires quand ils sont publiés) − trésorerie − placements à court terme | amount |
| | `ev_ebitda`, `ev_sales` | valeur d'entreprise / EBITDA, chiffre d'affaires | times |
| | `fcf_yield`, `dividend_yield` | flux de trésorerie disponible, dividendes versés / capitalisation | ratio |

Les ratios de liquidité valent `null` pour un bilan non classé. Le rendement du dividende est lu dans le tableau des flux de trésorerie : aucun dividende par action n'est stocké.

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

Les chiffres ci-dessus sont des exemples et les composantes sont réduites : chaque score donne toutes ses composantes, chacune avec sa valeur, son unité et sa raison. Un score n'est donné **que si toutes ses composantes sont mesurées** ; sinon il vaut `null` avec `missing_components`, et ses composantes disent laquelle manque et pourquoi. **Aucun score ne s'applique à une banque ou un assureur** (`financial_company`, reconnu au secteur « Financial Services » de Yahoo) ni à un bilan non classé.

| Score | Composantes | Lecture |
|---|---|---|
| `piotroski` — F-score de Piotroski (2000), 0 à 9, sur trois exercices | `roa_positive`, `operating_cash_flow_positive`, `roa_improved`, `accruals`, `leverage_decreased`, `current_ratio_improved`, `no_share_issuance`, `gross_margin_improved`, `asset_turnover_improved` (1 ou 0) | Plus il est haut, plus la société est solide |
| `altman_z_double_prime` — Z'' d'Altman, Hartzell et Peck (1995) | `working_capital_to_assets`, `retained_earnings_to_assets`, `ebit_to_assets`, `book_equity_to_liabilities` | `distress` sous 1,10, `grey`, `safe` à partir de 2,60 |
| `altman_z_original` — Z d'Altman (1968), sur la valeur de marché des capitaux propres | les trois premières, `market_equity_to_liabilities`, `sales_to_assets` | `distress` sous 1,81, `grey`, `safe` à partir de 2,99 |
| `beneish` — M-score de Beneish (1999), huit indices sur deux exercices | `dsri`, `gmi`, `aqi`, `sgi`, `depi`, `sgai`, `lvgi`, `tata` | `likely_manipulator` au-dessus de −1,78 |
| `ohlson` — O-score d'Ohlson (1980) et sa probabilité | `size`, `tlta`, `wcta`, `clca`, `oeneg`, `nita`, `futl`, `intwo`, `chin` | `likely_bankrupt` au-dessus d'une probabilité de 0,038 |

Ce que Fonrex a choisi, là où les articles laissent un choix ou demandent une ligne qui n'est pas publiée :

- **Piotroski.** Le ROA et la rotation de l'actif sont mesurés sur l'actif total en début d'exercice, le levier sur l'actif total moyen, et le résultat net tient lieu de résultat avant éléments exceptionnels. Le critère des actions vaut 1 quand le **nombre moyen pondéré d'actions de base n'a pas augmenté** : aucune ligne publiée ne distingue une augmentation de capital des actions des plans salariés (mesuré sur les déposants SEC de plus de 10 milliards de dollars), donc une petite dilution due aux plans d'actions vaut 0.
- **Altman.** Les deux scores sont donnés, sans deviner le secteur : le Z'' (capitaux propres comptables, sans terme de chiffre d'affaires) s'applique à toute société non financière, le Z original a été estimé sur des industriels cotés américains et demande un cours. L'EBIT est le résultat opérationnel.
- **Beneish.** DEPI lit les dotations aux amortissements (l'amortissement seul n'est pas conservé à part), TATA les accruals totaux du tableau des flux (résultat net − flux opérationnel). Un indice dont la ligne est lue dans un autre concept que l'année précédente vaut `null` (`concept_changed`) : le changement de périmètre se lirait comme un changement de l'activité.
- **Ohlson.** Le terme de taille est, comme l'écrit Ohlson, le logarithme de l'actif total **en dollars américains** (converti au taux BCE de fin d'exercice) divisé par l'**indice des prix du PNB américain** de l'année précédant la date du bilan, base 100 en 1968. L'indice est lu chez FRED (série `A001RD3A086NBEA`, gratuit, sans clé) et stocké dans `macro_observations` ; `GET /scores` le relit quand il date de plus de `FRED_REFRESH_HOURS`. Quand l'année n'est pas encore publiée (le BEA la publie environ neuf mois après sa fin), l'année précédente est prise et les notes le disent. **Sans l'indice**, l'actif total est pris non déflaté : le score se place alors environ 2,7 sous l'échelle d'Ohlson et il est donné **sans zone**, les notes disant pourquoi. Pour charger l'indice à l'avance :

```bash
docker compose exec fonrex-api python scripts/load_short_rates.py --source fred
```

---

## <span className="api-method get">GET</span> `/statements/{ticker}`

Les lignes que lisent les ratios et scores, exercice par exercice : pour un notebook, un tableur, ou pour vérifier un ratio à la main. Le [guide FinanceToolkit](../guides/financetoolkit.md) construit ses données à partir de cette route.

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

Les chiffres ci-dessus sont des exemples et `lines` est réduit. Une ligne absente de `lines` n'est publiée par aucune source de l'exercice. `concept` est le concept XBRL lu (pour une ligne dérivée, les concepts ou lignes dont elle est calculée ; `null` pour une ligne Yahoo) ; `concept_changes` donne, pour chaque ligne lue dans un autre concept que l'année précédente, le concept précédent (`previous`) et l'actuel (`current`). `financial_company` vaut `true` pour une banque ou un assureur.

---

## Cache et erreurs

- `/ratios` et `/scores` sont gardés en cache **24 heures** sous une clé qui contient chaque paramètre ; une ingestion du ticker les supprime, une lecture de la SEC ou de l'ESEF non (utilisez `force_refresh=true`). Une réponse dont les chiffres de marché manquent d'un taux de change, ou dont le score d'Ohlson manque de l'indice des prix, n'est pas mise en cache.
- `/statements` **n'est pas mis en cache** : rien ne supprimerait une réponse en cache quand les états sont enrichis à nouveau.
- `404` : aucune cotation pour le ticker, ou aucun état financier annuel stocké — le message donne les appels qui les stockent.
- `503` : la base de données est indisponible ou pas à la dernière migration.

## Comparaison avec FinanceToolkit

Sur les mêmes états financiers figés, les chiffres concordent avec ceux de [FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) 2.3.4 à 1e-12 près. FinanceToolkit n'est pas une dépendance de Fonrex : ses chiffres ont été écrits une fois dans les tests. Les différences sont voulues, chacune couverte par un test : le cours de fin d'exercice (FinanceToolkit : de fin d'année civile), le rendement du dividende tiré du tableau des flux, la dette nette déduction faite des placements à court terme, le critère des actions de Piotroski, et la taille d'Ohlson en dollars américains déflatée par l'indice des prix du PNB.
