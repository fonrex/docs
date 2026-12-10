---
id: "changelog"
title: "Journal des versions de Fonrex"
sidebar_label: "Journal des modifications"
description: "Historique du projet, ajouts de fonctionnalités, migrations de schéma et mises à jour de version"
---

# Journal des versions de Fonrex

## Prochaine version {#next-release}

### Prix {#prices}
- **`close` est de nouveau la clôture négociée**, ajustée des splits seulement ; **`adj_close`** est ajusté des splits et des dividendes. Avant, les deux contenaient le prix ajusté des dividendes.
- **Un seul ajustement par série.** Un split ou un dividende après la dernière ingestion laissait un faux rendement là où les barres enregistrées et les nouvelles se rejoignaient (environ moins le rendement du dividende, -75 % après un split de 4 pour 1). L'ingestion compare maintenant les dernières barres enregistrées avec la source et récupère de nouveau toute la série quand elles diffèrent. La migration 016 ajoute `price_series_adjustments` ; les séries enregistrées avant sont récupérées de nouveau à leur prochaine ingestion (`scripts/ingest_all.py --force` pour toutes d'un coup).
- **Paramètre `isin`** sur `GET /eod/{ticker}`, `GET /ticker/{symbol}/history` et `POST /historical/ingest` : désigne l'instrument quand plusieurs partagent un ticker. Les réponses donnent la `listing` qu'elles ont lue.

### Taux en euros et devise de la valorisation {#euro-rates-and-currency-of-the-valuation}
- **Le DCF actualise avec le taux sans risque de la devise des états financiers** : FRED pour l'USD, le taux AAA de la zone euro de la BCE pour l'EUR, `DCF_RISK_FREE_RATE` sinon. Une société en euros n'est plus actualisée avec le taux américain. La réponse donne `price_currency`, `warnings` et `wacc.risk_free_rate_currency`.
- **Un cours dans une autre devise ne donne aucun potentiel** au lieu d'un potentiel faux ; un cours en pence est converti en livres. Chaque modèle donne maintenant son propre `upside_pct` (il valait toujours 0).
- **`GET /macro/rates?currency=`** : les taux de la BCE (AAA 10 ans, taux de dépôt, CISS) à côté du taux FRED ; chaque taux indique sa `source`, sa `currency` et sa `freshness`. Le widget macro d'OpenBB affiche une carte par série.
- L'enrichissement enregistre la **devise des états financiers** (migration 018) et lit les dates de Yahoo en secondes (migration 019 : plus de 1970-01-01).
- **`AIR.PA` est Airbus, jamais AAR Corp** : un ticker cherché sans son suffixe ne désigne qu'une cotation sur la place du suffixe. Le cache de `/fundamental/deep` est tenu par instrument.

### Facteurs Fama/French {#famafrench-factors}
- **Rendements des facteurs** de la Kenneth French Data Library : États-Unis, Europe et marchés développés, 3 facteurs, 5 facteurs et momentum, mensuels et journaliers, en dollars US (`GET /factors`, `GET /factors/{dataset}`, `POST /factors/refresh`, `scripts/load_factors.py` ; migration 020).
- **Exposition d'une cotation aux facteurs** : `GET /factors/exposure/{ticker}` régresse ses rendements excédentaires sur les facteurs de sa région (`ff3`, `ff5`, `carhart`) : bêtas, t-stats, alpha annualisé, R².
- **Cours de change de la BCE** de l'euro, jour par jour depuis 1999, pour comparer en dollars une cotation dans une autre devise (`fx_rates`, `scripts/load_fx_rates.py` ; migration 021).
- **Coût des fonds propres à partir des facteurs** dans le DCF : `wacc_params.cost_of_equity_model` = `ff3`, `ff5` ou `carhart` sur `POST /dcf/{ticker}`. Le CAPM reste le défaut.
- Deux **widgets OpenBB** : exposition aux facteurs et rendements des facteurs, dans un nouvel onglet *Factors* de l'app EU Markets.

### Indicateurs Eurostat
- **Inflation, chômage, croissance du PIB et enquêtes de conjoncture** de la zone euro et de chaque pays de l'UE, depuis Eurostat (gratuit, sans clé) : `GET /macro/indicators` (dernières valeurs avec la variation sur la période précédente), `GET /macro/indicators/{indicator}` (séries de 10 pays au plus), `POST /macro/indicators/refresh`. Voir [Indicateurs macro](../api-reference/macro-indicators.md).
- Conservés période par période dans `macro_observations` (migration 022) ; une révision d'Eurostat, comme le chiffre définitif après une estimation flash de l'inflation, remplace la valeur de sa période. Nouveaux réglages `EUROSTAT_REFRESH_HOURS` et `EUROSTAT_API_URL`.
- Deux **widgets OpenBB** : les indicateurs d'un pays en cartes, et un indicateur de plusieurs pays en graphique, dans l'onglet *Macro Context* de l'app Screener & Macro.

### Dépôts SEC (XBRL) {#sec-filings-xbrl}
- **Les états annuels déposés auprès de la SEC**, lus dans les faits XBRL d'EDGAR (gratuit, sans clé) : `GET /sec/{ticker}/statements` donne chaque chiffre avec son concept XBRL et un lien vers son dépôt. Rapports 10-K, 20-F et 40-F seulement ; un retraitement remplace la valeur qu'il corrige. Voir [Dépôts SEC](../api-reference/sec-filings.md).
- **Les états Yahoo vérifiés par rapport à la SEC** : `GET /sec/{ticker}/check` donne, année par année, `match`, `mismatch`, `missing_yahoo` ou `missing_sec` pour chaque chiffre que les deux sources définissent de la même façon. `POST /sec/{ticker}/refresh` relit une société tout de suite.
- **Le CIK n'est jamais deviné à partir d'un ticker** : seule une cotation américaine de l'instrument est recherchée, et le nom à la SEC doit correspondre. `AIR.PA` (Airbus) n'est jamais confondu avec `AIR` (AAR Corp).
- Faits gardés dans `xbrl_facts` et `sec_company_loads` (migration 023). Nouveaux réglages `SEC_XBRL_REFRESH_HOURS` et `SEC_CHECK_TOLERANCE` ; un avertissement au démarrage tant que `SEC_EDGAR_EMAIL` est l'adresse de l'exemple.
- Un **widget OpenBB** : *Fonrex SEC Check*, la vérification en tableau, les écarts en premier.

### Courbes de taux du Trésor américain {#us-treasury-yield-curves}
- **Les courbes de taux quotidiennes du Trésor américain**, fichiers gratuits sans clé : la courbe nominale depuis 1990 (1 mois à 30 ans) et la courbe réelle (TIPS) depuis 2003 (5 à 30 ans). Voir [Courbes de taux du Trésor](../api-reference/treasury-curves.md).
- `GET /macro/treasury/curve` donne la courbe d'un jour avec le **point mort d'inflation** et des comparaisons avec d'autres jours (`compare=1M`, `1Y` ou une date) ; `GET /macro/treasury/series` les maturités et les **écarts** (`10Y-2Y`) dans le temps ; `POST /macro/treasury/refresh` et `scripts/load_treasury_curve.py` lisent des années à la demande.
- Conservées jour par jour dans `yield_curve_points` (migration 024) : une année n'est lue que si une requête en a besoin, une année passée lue après sa fin plus jamais, l'année en cours après `TREASURY_REFRESH_HOURS` (nouveau réglage, 12 par défaut).
- **Le taux sans risque américain du DCF sans clé FRED** : quand FRED ne donne pas de taux, le taux à 10 ans de la courbe du Trésor est utilisé (`treasury_live`, `treasury_cached`, `treasury_stale`) au lieu de `DCF_RISK_FREE_RATE`.
- Deux **widgets OpenBB** (26 au total) : la courbe du jour avec celles d'il y a 1 mois et 1 an, et l'écart 10 ans moins 2 ans, dans l'onglet *Macro Context* de l'app Screener & Macro.

### Commitments of Traders de la CFTC {#cftc-commitments-of-traders}
- **Les rapports hebdomadaires Commitments of Traders de la CFTC**, fichiers gratuits sans clé : Legacy depuis 1986, Traders in Financial Futures et Disaggregated depuis juin 2006, contrats à terme seuls. Les positions des spéculateurs (non-commerciaux, leveraged funds, managed money) et de tous les autres types d'intervenants sur les marchés à terme américains : indices boursiers, taux, devises, matières premières. Voir [Commitments of Traders](../api-reference/cot.md).
- `GET /cot/markets` liste les marchés par code CFTC ; `GET /cot/positions` donne tous les types d'intervenants d'un marché ; `GET /cot/signals` la **position nette**, sa part de l'open interest, sa variation et le **COT index** (0 à 100 sur une fenêtre de semaines) ; `GET /cot/extremes` les positionnements les plus extrêmes des marchés clés ; `POST /cot/refresh` et `scripts/load_cot.py` lisent des années à la demande.
- Chaque date de rapport est accompagnée de son **jour de publication estimé** (le vendredi qui suit), pour des backtests sans anticipation.
- Gardés semaine par semaine dans `cot_weeks` et `cot_positions` (migration 025) : une année n'est lue que quand une requête en a besoin, les années jusqu'en 2016 une seule fois, l'année en cours après `COT_REFRESH_HOURS` (nouveau réglage, 24 par défaut).
- Deux **widgets OpenBB** (28 en tout) : le positionnement d'un marché avec son COT index, et les positionnements les plus extrêmes des marchés clés, dans l'onglet *Macro Context* de l'application Screener & Macro.

### Rapports ESEF (rapports annuels européens) {#esef-filings-european-annual-reports}
- **Les états annuels des sociétés cotées européennes**, lus dans leurs rapports ESEF sur filings.xbrl.org (XBRL International, gratuit, sans clé) : `GET /esef/{ticker}/statements` donne chaque chiffre avec son concept IFRS et un lien vers le rapport dans la visionneuse. Voir [Rapports ESEF](../api-reference/esef-filings.md).
- **Les états Yahoo vérifiés par rapport au rapport annuel** : `GET /esef/{ticker}/check`, avec les règles de la vérification SEC (`match`, `mismatch`, `missing_yahoo`, `missing_esef`). `GET /esef/{ticker}/filings` liste les rapports et ce que leur lecture a trouvé ; `POST /esef/{ticker}/refresh` relit une société tout de suite.
- **La société est trouvée par l'ISIN, jamais par le ticker** : GLEIF donne le LEI de l'ISIN, et son nom doit correspondre au nom de l'instrument, formes juridiques mises de côté.
- **Un rapport par période** (une langue, la dernière version), lu une seule fois ; la période de chaque chiffre vient du chiffre lui-même, jamais de l'index (un exercice clos en juin listé au 31 décembre). TotalEnergies publie en dollars américains, et ses chiffres sont en dollars.
- Gardés dans `esef_filings`, `esef_facts` et `esef_entity_loads` (migration 026) ; nouveau réglage `ESEF_REFRESH_HOURS` ; `scripts/load_esef.py` lit les rapports de toutes les actions du catalogue. La correspondance IFRS connaît désormais `RevenueFromContractsWithCustomers`, ainsi que le `ProfitLoss` et l'`Equity` d'un groupe sans intérêts minoritaires.
- Un **widget OpenBB** (29 en tout) : *Fonrex ESEF Check*, la vérification sous forme de tableau, les écarts en premier.
- filings.xbrl.org indique que son index n'est pas complet : aucun rapport de société allemande n'y figure.
- Les migrations 027 et 028 élargissent `esef_facts.taxonomy`, `concept` et `unit` (en `text`) : une société nomme librement les concepts et unités de son extension, et certains noms dépassent 255 caractères.

### Fournisseurs scrapés
- **MorningStar** ne lit plus la page de cours (un défi AWS WAF pour un script) : le screener de Morningstar transforme l'ISIN, ou le ticker sans suffixe sur la place indiquée par le suffixe, en identifiant de la cotation, puis trois services JSON donnent la vue d'ensemble, le profil de la société et les informations de négociation. Une action sans mapping est de nouveau trouvée. Nouveaux réglages facultatifs `MORNINGSTAR_SAL_API_KEY` et `MORNINGSTAR_SAL_REALTIME_TOKEN`, seulement si Morningstar change ses clés publiques. Il renvoie un `FinancialMetrics` comme les autres fournisseurs.
- **Gurufocus** lit la page de synthèse d'une action (`/stock/TSLA/summary`) : GF Score, Piotroski F-Score, Beneish M-Score, Altman Z-Score, ROIC, PE, marges, dette sur capitaux propres, BPA et chiffre d'affaires, chacun pris dans sa ligne libellée et contrôlé par une plage de valeurs. Sa recherche passe Cloudflare, la place du suffixe est conservée, et le GF Score est lu dans l'état de la page rendu par le serveur quand son badge est dessiné dans le navigateur.
- **ZoneBourse** lit le consensus des analystes et l'objectif de cours (milliers conservés), la note ESG MSCI, l'effectif, et les tableaux de valorisation et financiers (estimations de l'exercice en cours).
- **Investing** lit le site français (`fr.investing.com`) comme l'anglais, et les chiffres clés écrits en paires `<dt>`/`<dd>`, quoi qui les sépare.
- **MSN** lit le service JSON `QuoteSummary` de MSN Finance (la page de cours ne contient aucun fondamental) : cotation, valorisation, rendement, marges, rentabilités, dette, chiffre d'affaires et résultat net. Nouveau réglage facultatif `MSN_FINANCE_API_KEY`.
- **Barron's, MarketWatch et WSJ** se rabattent sur le service JSON de cotation de leur site (Dylan) quand des chiffres manquent sur la page ; un `entitlementToken` refusé est remplacé par un jeton relu sur le site. Barron's et MarketWatch donnent la recommandation des analystes, leur nombre et un libellé de sentiment (`AnalystCount` et `Sentiment` dans `AnalystRatings` de `/fundamental`) ; MarketWatch liste les concurrents (nouvelle section `Competitors`) et ne garde qu'une réponse sur l'ISIN demandé ; les transactions d'initiés du WSJ remplissent `InsiderTransactions` quand la SEC n'en a pas.
- **Google Finance** garde les tickers `SYMBOLE:PLACE` et résout un ISIN par la recherche du site. **Investing** et **ZoneBourse** trouvent la page avec le service de recherche de leur site, choisissent la cotation de la place du suffixe du ticker et ne lisent que leurs propres pages ; nouveaux réglages facultatifs `INVESTING_USER_AGENT` et `ZONEBOURSE_USER_AGENT`.
- `/fundamental` remplit l'ISIN, le pays et le CIK de `General` depuis SEC EDGAR, puis les fournisseurs, et donne `IPODate` comme une date UTC.
- **Les actualités Yahoo** fonctionnent à nouveau avec yfinance 1.8.0 (Yahoo a retiré le point d'accès de la 1.7) : tous les articles étaient écartés auparavant.

### Import des actifs
- **Réimporter un fichier ne duplique plus les cotations.** L'enrichissement remplit la place vide d'une cotation importée ; une ligne sans place correspond désormais à la cotation du même instrument, ticker et devise, quelle que soit sa place. `scripts/clean_listing_duplicates.py` (`--dry-run`, `--isin`) supprime les doublons créés par les anciens imports. Voir [Importer des actifs](../guides/import-assets.md#removing-listing-duplicates).
- **Une seule cotation principale par instrument.** L'import tient compte des cotations enregistrées par un lot ou un import précédent. La migration 029 retire la marque des cotations principales en trop (une active est gardée avant une inactive, puis la plus ancienne) et ajoute l'index unique partiel `uq_asset_listings_one_primary`.
- **`scripts/clean_listing_duplicates.py --move-prices`** donne les prix d'un doublon à la cotation gardée quand les deux séries concordent, puis le supprime. Voir [Import des actifs](../guides/import-assets.md#moving-the-prices-of-a-duplicate).

### Exploitation et documentation
- **PostgreSQL externe** : l'entrypoint attend l'hôte et le port de `DATABASE_URL` au lieu de toujours `db:5432`. Voir [Déploiement Docker](../deployment/docker.md#external-database).
- **Swagger UI** (`/docs`) a un bouton *Authorize* : le document OpenAPI déclare les schémas `X-API-KEY` et Bearer, les chemins publics n'en demandent aucun. Le contrôle de la clé est inchangé.
- **L'historique des résultats** est de nouveau enregistré : l'enrichissement ne lisait aucune ligne de ce que renvoie yfinance et `earnings_history` restait vide. `period_end` et `surprise` sont maintenant remplis.
- **`fmt=eodhd`** est décrit comme un format compatible avec le format de fondamentaux d'EODHD : Fonrex n'est pas affilié à EODHD et ne l'appelle jamais.

### Mesures de risque {#risk-metrics}
- **`GET /risk/{ticker}`** : volatilité, drawdown maximal avec ses dates, VaR et CVaR historiques et gaussiennes, Calmar, Sharpe et Sortino d'une cotation, sur ses 1 à 10 dernières années de clôtures journalières stockées. Voir [Mesures de risque](../api-reference/risk.md).
- **Le taux sans risque de la devise de la cotation**, jour par jour : le taux à 3 mois du Trésor pour l'USD, le SONIA mensuel de la Banque d'Angleterre pour la GBP, le taux à 3 mois de l'OCDE pour 24 autres devises. Sans taux, Sharpe et Sortino sont laissés de côté et la réponse dit pourquoi : aucun taux fixe n'est utilisé.
- Nouveaux fournisseurs **OCDE** et **Banque d'Angleterre** (23 fournisseurs) ; taux gardés dans `macro_observations` ; nouveaux réglages `OECD_REFRESH_HOURS`, `OECD_RETRY_MINUTES`, `BOE_REFRESH_HOURS`, `BOE_RETRY_MINUTES` ; `scripts/load_short_rates.py`.
- Un **widget OpenBB** (30 en tout) : *Fonrex Risk*, dans l'onglet *Factors* de l'app EU Markets. Une formule **Google Sheets** : `=FONREX_RISK(ticker, metric, years)`.

### Le taux à 10 ans de chaque devise dans le DCF {#the-10-year-rate-of-every-currency-in-the-dcf}
- **Le DCF actualise chaque valorisation au taux à 10 ans de sa devise** : la BCE pour l'euro, FRED ou le Trésor pour le dollar, puis le rendement mensuel à 10 ans de l'OCDE pour celles-ci et les autres devises qu'elle couvre (l'Allemagne pour l'euro). Nouvelles valeurs de `risk_free_rate_source` : `oecd_live`, `oecd_cached`, `oecd_stale`.
- `DCF_RISK_FREE_RATE` n'est utilisé que sans aucune source, avec un avertissement qui dit pourquoi ; une telle valorisation n'est pas mise en cache quand sa devise a une source.

### États financiers et enrichissement {#financial-statements-and-enrichment}
- **Cinq nouvelles lignes** dans `financial_statements` (migration 030) : `total_current_assets`, `total_current_liabilities`, `ppe_net`, `accounts_payable`, `income_before_tax`, remplies par l'enrichissement depuis Yahoo ; les dépôts SEC et ESEF associent les mêmes lignes. `scripts/load_sec.py` (nouveau) lit les dépôts SEC du catalogue — `--force` une fois après la mise à jour ; `scripts/statements_coverage.py` indique quelles lignes chaque source remplit.
- **Un rafraîchissement n'efface plus les chiffres stockés** : seules les lignes que Yahoo donne sont écrites, et une période vide ne crée pas de ligne. Une étape SQL ponctuelle supprime les lignes vides créées par les anciennes versions : voir [Modèle de données](../architecture/data-model.md#after-the-upgrade-to-migration-030).
- **Les recommandations d'analystes** stockent les objectifs moyen et médian (le cours de l'action était stocké comme moyenne), le nombre d'analystes et les votes du mois en cours ; une valeur inconnue vaut `NULL`, pas 0.
- **L'enrichissement stocke le profil** de l'instrument (secteur, industrie, résumé, site web), y compris avec `import_assets.py --enrich-only`. Le secteur et l'industrie de Yahoo ne sont plus copiés dans les colonnes `gic_*`. Les informations de Yahoo sont lues une seule fois par enrichissement.

### Ratios et scores {#ratios-and-scores}
- **`GET /ratios/{ticker}`** : les ratios financiers d'une cotation par exercice — rentabilité, liquidité, efficacité, solvabilité, et valorisation au cours de chaque fin d'exercice. **`GET /scores/{ticker}`** : le F-score de Piotroski, le Z'' et le Z original d'Altman, le M-score de Beneish et l'O-score d'Ohlson, chacun avec ses composantes. Voir [Ratios et scores](../api-reference/ratios-scores.md).
- **Le dépôt d'abord** : un exercice lit le dépôt SEC ou ESEF, puis Yahoo pour le même exercice et la même devise seulement. Chaque chiffre nomme ses sources, les lignes dérivées (résultat avant impôt, total du passif, dette totale, frais commerciaux et administratifs d'un dépôt) et dit quand deux sources s'y rencontrent ; un chiffre qui ne peut pas être mesuré vaut `null` avec une raison d'une liste fermée. Calculé dans Fonrex (`Decimal`), sans nouvelle dépendance.
- **Le terme de taille d'Ohlson comme Ohlson le définit** : l'actif total en dollars américains divisé par l'indice des prix du PNB américain (base 100 en 1968), lu chez FRED sans clé. Nouveau fournisseur **FRED**, nouveaux paramètres `FRED_REFRESH_HOURS` et `FRED_RETRY_MINUTES`, `scripts/load_short_rates.py --source fred`.
- **Les états de la SEC lisent plus de lignes** : les concepts US GAAP plus étroits des dettes fournisseurs, créances, dettes financières et rachats, et les parties de la dette, des locations, du passif et des frais commerciaux et administratifs qu'un dépôt publie. Relisez les sociétés une fois avec `scripts/load_sec.py --force`.
- Deux **widgets OpenBB** (32 en tout) : *Fonrex Ratios* et *Fonrex Scores*, dans l'onglet *Factors* de l'application EU Markets. Deux formules **Google Sheets** : `=FONREX_RATIO(ticker, ratio, year)` et `=FONREX_SCORE(ticker, score, year)`.

### FinanceToolkit {#financetoolkit}
- **`GET /statements/{ticker}`** : les lignes des états financiers que lisent les ratios et scores, chacune avec sa source, son concept et son indicateur de dérivation, les concepts changés depuis l'exercice précédent, et si la société est une banque ou un assureur. Pas mis en cache.
- **FinanceToolkit alimenté par votre instance** : `integrations/financetoolkit/fonrex_financetoolkit.py` construit les données du `Toolkit` de FinanceToolkit à partir de `/statements` et des prix stockés, avec une clé en lecture seule. FinanceToolkit n'est pas une dépendance de Fonrex. Voir le [guide FinanceToolkit](../guides/financetoolkit.md).

### Développement {#development}
- `make fast` : lint, typage (mypy en mode strict sur les frontières typées), migrations et tests des garde-fous. `make ci` lance de lui-même les tests TimescaleDB quand Docker tourne. `make clean` fonctionne avec le `find` de GNU.
- Cinq nouvelles règles dans `AGENTS.md` (20 à 24) : les garde-fous ne se relâchent jamais, les couches attrapent ce qu'elles attendent, une seule frontière de threads, pas d'appels obsolètes, Alembic est la seule autorité du schéma. Voir [Règles d'architecture](architecture-rules.md).

## Octobre 2026 — Sécurité par défaut, prix par cotation, données fournisseurs vérifiées

Fusionné sur `main` le 8 octobre 2026 (pull request #15).

### ⚠️ Changements incompatibles
- **Une clé d'API est exigée par défaut.** Toutes les routes sauf `/health`, la documentation, `/widgets.json`, `/apps.json` et `/static` répondent `401` tant que `FONREX_API_KEY` n'est pas défini. `FONREX_AUTH_REQUIRED=false` n'ouvre qu'une instance sans aucune clé configurée. Nouvelles **clés en lecture seule** (`FONREX_READ_ONLY_API_KEYS`) pour les clients extérieurs à la machine.
- **`GET /quote` et `GET /openbb/quote` ne démarrent plus de flux temps réel.** Utilisez `POST /realtime/subscribe` ; `subscribe_if_missing=true` reste disponible sur `/quote` pour les clés à accès complet.
- **Les prix sont enregistrés par cotation** (migration 014) : `prices_eod` a pour clé `(asset_listing_id, resolution, time)` et est daté par séance. La migration convertit les lignes existantes ; faites une sauvegarde avant la mise à jour.
- **Les rendements du dividende sont des ratios** partout, y compris les valeurs enregistrées (migration 015).

### Sécurité et exploitation
- Docker Compose charge `.env` et remplace les adresses des services ; PostgreSQL et Redis publiés sur `127.0.0.1` uniquement ; volume de la base monté sur le bon répertoire de données.
- Journal d'utilisation écrit par lots en arrière-plan, sans l'IP de l'appelant par défaut (`USAGE_LOG_IP`), purgé après `USAGE_LOG_RETENTION_DAYS`.
- `POST /database/cleanup` borné (`days_to_keep` ≥ 30) avec un `dry_run`.
- Les entrées du cache Redis sont uniquement en JSON.

### Qualité des données
- Les prix et les fondamentaux d'une cotation sont récupérés avec un **symbole Yahoo vérifié** à partir de l'ISIN et de la devise de la cotation ; une cotation qui n'en a pas n'est pas ingérée, et la réponse en indique la raison.
- Les fournisseurs lisent les chiffres que leurs pages affichent réellement (`financials/numbers.py`) ; les pourcentages sont normalisés avant validation ; une réponse portant sur un autre ISIN est rejetée.
- `/fundamental` construit chaque chiffre à partir de Yahoo, puis des chiffres enregistrés, puis des fournisseurs scrapés, et nomme la source dans une section `Sources`.
- Les états financiers sont lus par exercice (DCF, ratios de solvabilité).
- Chaque paramètre de requête fait partie de sa clé de cache (fondamentaux, actualités, transactions d'initiés, indicateurs techniques par cotation).
- Le taux sans risque enregistré est rafraîchi depuis FRED ; chaque tick temps réel atteint chaque client WebSocket une seule fois.
- La migration 014 attend la fin des jobs TimescaleDB en cours au lieu de provoquer un interblocage avec eux.

### Qualité
- Dépendances verrouillées et vérifiées par hash ; un seuil de couverture par module (70 % au global) ; tests de base de données sur TimescaleDB dans la CI ; garde-fous qui maintiennent `ARCHITECTURE.md` et `AGENTS.md` en phase avec le code.


## v1.6.0 (2026-09)

### Fonctionnalités majeures
- **Intégration OpenBB Workspace** : routeur adaptateur backend natif (`/openbb`) prenant en charge 19 widgets interactifs et 2 tableaux de bord applicatifs pré-assemblés (`Fonrex — EU Markets` & `Fonrex — Screener & Macro`).
- **Authentification par double en-tête** : ajout de la prise en charge de l'en-tête personnalisé natif d'OpenBB `X-API-KEY` en plus de la validation standard du jeton `Authorization: Bearer` (`auth/dependencies.py`).
- **Adaptateurs Plotly & AgGrid** : transformations de données standardisées pour les figures Plotly (graphiques en chandeliers, superpositions d'indicateurs techniques) et les tableaux AgGrid (fondamentaux approfondis, matrice de sensibilité DCF, actualités, composition des indices).

### 🐛 Corrections de bugs & améliorations
- **Journalisation sur volume Docker** : résolution des problèmes de permissions de volume sur les environnements hôtes grâce à l'étape de préparation `mkdir -p logs`, et ajout de guides de dépannage des permissions.
- **Mises à jour du DCF & des fournisseurs** : amélioration de la mise en cache et de la normalisation des données pour les modèles de valorisation DCF et les fournisseurs de composition des indices.

## v2.0.0 (2026-08)


### Fonctionnalités majeures
- **Documentation Docusaurus v3** : structure complète de documentation technique générée sous `documentation/`.
- **Surveillance de la santé des fournisseurs (phase 12)** : mise en œuvre de `ValidationLayer`, `CanaryMonitor`, de l'hypertable TimescaleDB `provider_health_log`, de l'agrégation quotidienne du consensus et de 7 endpoints REST de santé (`/health/*`).
- **Moteur de valorisation & DCF (phase 11)** : intégration des modèles de valeur intrinsèque FCF, EPS et DDM avec calcul dynamique du WACC et matrices de sensibilité (`/dcf/*`).
- **Agrégateur d'actualités (phase 10)** : moteur de scraping multi-fournisseurs (`NewsService`) sur 7 sources avec dédoublonnage `ON CONFLICT (url)` et cache Redis (`/news/*`).
- **Architecture des actifs par ISIN (phase 9)** : refonte du schéma de base des actifs en `assets`, `asset_listings` et `asset_mappings` avec un index unique partiel sur l'ISIN.

### 🐛 Corrections de bugs & refactorisation
- Nettoyage de l'ancien code (`eod/`, `record/`, `seed_assets.py` supprimés).
- Outil autonome de dédoublonnage des ISIN `scripts/clean_isin_duplicates.py`.
- Frontières de concurrence par pool de threads via `concurrency.py`.
