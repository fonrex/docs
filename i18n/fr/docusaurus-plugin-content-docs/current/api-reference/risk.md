---
id: "risk"
title: "Référence de l'API des mesures de risque"
sidebar_label: "Mesures de risque"
description: "Volatilité, drawdown, valeur à risque, Calmar, Sharpe et Sortino d'une cotation, mesurés sur ses prix journaliers stockés avec le taux court de sa devise"
---

# Référence de l'API des mesures de risque

`GET /risk/{ticker}` mesure le risque d'une cotation sur les prix journaliers stockés dans votre base : volatilité, drawdown maximal, valeur à risque et perte attendue au-delà (expected shortfall), Calmar, Sharpe et Sortino. Rien n'est demandé à une source de prix : ingérez d'abord les prix avec `POST /historical/ingest` (voir [Prix historiques](./historical.md)).

| Route | Rôle |
|---|---|
| `GET /risk/{ticker}` | Les mesures de risque d'une cotation sur ses dernières années de clôtures journalières |

Les mêmes mesures existent en [widget OpenBB](./openbb.md) (`fonrex_risk`) et en formule Google Sheets (`=FONREX_RISK()`, voir le [guide Google Sheets](../guides/google-sheets-connector.md)).

---

## <span className="api-method get">GET</span> `/risk/{ticker}`

| Paramètre | Type | Défaut | Description |
|---|---|---|---|
| `years` | entier | `3` | Années de clôtures journalières mesurées, avant la dernière clôture stockée (1 à 10) |
| `confidence` | nombre | `0.95` | Niveau de confiance de la valeur à risque (0,5 à 0,999) |
| `currency` | texte | — | Devise de la cotation à lire, quand le ticker en désigne plusieurs |
| `exchange` | texte | — | Place de la cotation à lire |
| `isin` | texte | — | Instrument de la cotation à lire, quand plusieurs partagent un ticker |
| `force_refresh` | booléen | `false` | Mesurer à nouveau au lieu de rendre la réponse en cache |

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

Les chiffres ci-dessus sont donnés à titre d'illustration.

### Ce qui est mesuré {#what-is-measured}

- **Chaque chiffre est un ratio** (`0.12` pour 12 %). **Les pertes sont négatives** : le drawdown, la VaR et la CVaR sont des rendements.
- **Les rendements** sont des rendements journaliers simples entre clôtures successives. Ils sont mesurés sur `adj_close` (dividendes compris) quand chaque barre de la fenêtre en a un ; sinon sur la clôture négociée `close` de chaque barre, avec un avertissement, pour que la fenêtre ne mélange jamais les deux bases.
- **Rendement annualisé** : géométrique, 252 jours de bourse par an. **Volatilité annualisée** : l'écart-type d'échantillon des rendements journaliers × √252.
- **Drawdown maximal** : la plus forte baisse depuis une clôture de sommet, avec les dates du sommet (`peak`), du creux (`trough`) et de la première clôture revenue au sommet (`recovery`, `null` si le cours n'est pas revenu).
- **VaR historique** : le quantile `1 − confidence` des rendements journaliers ; **CVaR historique** (expected shortfall) : la moyenne des rendements inférieurs ou égaux à ce quantile. Une VaR journalière à 95 % de `-0.023` signifie que 5 % des jours ont perdu 2,3 % ou plus.
- **VaR et CVaR gaussiennes** : les mêmes mesures sur une loi normale de même moyenne et même écart-type que les rendements.
- **Calmar** : le rendement annualisé divisé par la valeur absolue du drawdown maximal.
- **Sharpe** et **Sortino** : calculés sur le rendement de chaque jour au-delà du taux sans risque de ce jour (un taux annuel divisé par 252). Sortino divise par l'écart à la baisse sous le taux sans risque.
- Il faut au moins 61 clôtures journalières dans la fenêtre (60 rendements). Un chiffre impossible à mesurer (aucune variation, aucun drawdown, pas de taux sans risque) vaut `null`, jamais `NaN`.

### Le taux sans risque de Sharpe et Sortino {#the-risk-free-rate-of-sharpe-and-sortino}

Le taux est un **taux court dans la devise de la cotation**, lu jour par jour :

| Devise | Source | Fréquence | Un jour sans taux prend |
|---|---|---|---|
| USD | Courbe des taux au pair du Trésor américain, échéance 3 mois ([courbes du Trésor](./treasury-curves.md)) | Journalière | Le dernier jour précédent, au plus 7 jours avant |
| GBP | SONIA de la Banque d'Angleterre, moyenne mensuelle (depuis 1997) | Mensuelle | Le dernier mois stocké, au plus 3 mois avant |
| EUR, CHF, SEK, NOK, DKK, PLN, CZK, HUF, JPY, CAD, AUD… (24 devises) | OCDE, taux interbancaire à 3 mois de la zone de la devise (`EA20` pour l'euro) | Mensuelle | Le dernier mois stocké, au plus 3 mois avant |

- Une devise en sous-unité est lue dans son unité principale : `GBX` (pence) comme `GBP`.
- L'OCDE publie un mois environ six semaines après sa fin, d'où les 3 mois reportés. Son taux à 3 mois du Royaume-Uni s'est arrêté début 2026 : la livre utilise le SONIA.
- **Sans taux, aucun taux fixe n'est utilisé.** Une devise sans source (HKD, SGD…), ou un jour hors des limites ci-dessus, donne `sharpe_ratio` et `sortino_ratio` = `null` ; `risk_free_rate.reason` dit pourquoi et un avertissement est ajouté. Toutes les autres mesures sont calculées. `DCF_RISK_FREE_RATE` n'est jamais utilisé ici : un taux faux sur plusieurs années donnerait un ratio faux sans le dire.
- `risk_free_rate.mean` est le taux annuel moyen sur les jours mesurés ; `first_observation` et `last_observation` sont le premier et le dernier jour (USD) ou mois (OCDE, SONIA) de la source utilisée.

Les taux de l'OCDE et de la Banque d'Angleterre sont stockés dans `macro_observations` et relus quand ils ont plus de `OECD_REFRESH_HOURS` / `BOE_REFRESH_HOURS` heures (24 par défaut). Après une lecture ratée (refus, quota, pas de réponse), la source n'est pas redemandée pendant `OECD_RETRY_MINUTES` / `BOE_RETRY_MINUTES` minutes (15 par défaut) et les taux stockés sont utilisés. L'OCDE accepte environ 60 téléchargements par heure. Pour charger les taux à l'avance :

```bash
docker compose exec fonrex-api python scripts/load_short_rates.py                 # tout l'historique la première fois, puis les 24 derniers mois
docker compose exec fonrex-api python scripts/load_short_rates.py --source boe     # une seule source : oecd, oecd_10y, boe ou fred (l'indice des prix du score d'Ohlson)
docker compose exec fonrex-api python scripts/load_short_rates.py --force          # même lus récemment
```

### Cache et erreurs {#cache-and-errors}

- Une réponse est gardée **6 heures** en cache sous une clé qui contient chaque paramètre. Une ingestion du ticker supprime ses réponses en cache. Une réponse sans le taux d'une devise qui a une source (la source a échoué un moment) n'est pas mise en cache.
- `404` : aucune cotation pour le ticker, ou moins de 61 clôtures journalières stockées dans la fenêtre — le message dit combien sont stockées.
- `422` : une série impossible à mesurer (une clôture qui n'est pas positive).
- `503` : la base est indisponible ou pas à la dernière migration, ou le service de risque n'a pas démarré (pas de base, ou fournisseur OCDE ou Trésor indisponible).
