# Référence pour les développeurs de Sweepy

> Associez chaque étape du pipeline Sweepy au module qui l’exécute, puis consultez la liste des modules, leurs dépendances et les versions de Python supportées.

Sweepy fonctionne comme un petit projet Python doté d’un moteur simple. Cette page met en correspondance chaque étape du pipeline avec le module qui l’exécute, afin que vous sachiez où effectuer les modifications nécessaires.

## Cible du document

Lisez cette page si vous prévoyez de modifier le code de Sweepy ou d’ajouter une nouvelle source de données. Les réviseurs peuvent s’en servir pour guider les demandes de modification. Ce document ne couvre que les aspects internes du système : modules, dépendances et versions de Python

Lisez cette page si vous prévoyez de modifier le code de Sweepy ou d’ajouter une nouvelle source de tâches. Les réviseurs peuvent s’en servir pour se familiariser avec les fonctionnalités du système. Cette page ne couvre que les aspects internes : modules, dépendances et versions de Python.

:::tip
Sautez cette page si vous souhaitez simplement exécuter des tâches de nettoyage (sweeps). Commencez par la section [Installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md).
:::

## Tableau des étapes et modules

`swee.py` exécute cinq étapes dans l’ordre. Le terminal affiche chaque étape sous la forme de `[1/5]` à `[5/5]`.

| Étape | Module | Ce qu’il fait |
|:------|:-------|:-------------|
| 1. Chargement du profil | `engine/config.py` | Charge et valide votre profil. L’assistant présent dans le même module s’occupe de l’établissement de ce profil. |
| 1. Résolution du lieu | `engine/countries.py`, `engine/locations.py` | Lit le pays depuis `search.country` ou le nom du lieu, puis construit le filtre de zone à partir des lieux que vous définissez, du rayon et du gazettier. |
| 1. Planification des titres | `engine/sectors.py`, `engine/locales.py` | Convertit `search.sectors` en requêtes et en titres de reconnaissance, puis ajoute les titres locaux pour le pays du profil. |
| 2. Découverte des rôles | `engine/discovery.py` | Exécute les moteurs activés et classe chaque plateforme. |
| 2. Lecture des panneaux employeurs | `engine/sources/` | Récupère les dix lecteurs d'employeurs depuis leurs points de terminaison publics et applique les étiquettes de pays présentes dans les fichiers de semence. |
| 2. Lecture des panneaux nationaux | `engine/sources/locale_boards.py` | Lit les 21 panneaux nationaux, un site par marché. Le bloc est désactivé par défaut. |
| 2. Lecture des services clés | `engine/adapters/keyed_api_adapter.py` | Interroge Adzuna, Jooble, USAJobs et Findwork à l'aide de leurs clés de variable d'environnement. |
| 2. Déduplication | `swee.py` | Fusionne les résultats en une seule fiche par lien d'emploi. |
| 2. Filtrage par lieu | `engine/locations.py` | Applique la porte du pays et le filtre de zone. `unknown_location` détermine les lignes illisibles. |
| 2. Récupération des contenus manquants | `engine/backfill.py` | Lit le texte de publication pour les meilleurs rôles qui sont arrivés sans contenu, limité par `backfill_limit`. |
| 2. Filtrage par poste et par qualification | `engine/filters.py` | Supprime une publication uniquement lorsque le profil définit ces termes, et s'abstient de supprimer lorsqu'un tel filtrage viderait le balayage. |
| 3. Validation des URL | `engine/validator.py` | Vérifie chaque lien au moyen d'une demande HTTP `HEAD` et d'une solution de repli `GET`. Il élimine les publications inactives. |
| 4. Évaluation par rapport au CV | `engine/scorer.py` | Extraie les termes de la publication et du CV, puis attribue un score à `0.6 * job_cover + 0.4 * resume_cover`. Il étiquette les publications qui exigent des réponses écrites. |
| 5. Attribution d’une couleur de badge en fonction des correspondances | `engine/enrich.py` | Choisi le parcours d’emploi présentant le plus de correspondances entre les termes et attribue la couleur de badge appropriée. |
| 5. enrichissement des cartes d’information | `engine/enrich.py` | Crée des résumés pour chaque carte, ainsi que des informations sur la rémunération et des conseils personnalisés. |
| 5. Format PDF par défaut | `engine/report.py` | Affiche par défaut six cartes par page et retourne le nombre total de pages. |
| 5. PDF de tableau hérité | `engine/pdf_builder.py` | Affiche la mise en page du tableau lorsque votre profil définit `report.style: legacy`. |
| 5. Exportations de données | `engine/exporter.py` | Écrit les 41 colonnes CSV et le fichier JSON provenant de la même liste de cartes classées, dans le même ordre. Il rasterise les images de pages PNG sur demande. |
| 5. Suivi des offres d'emploi | `engine/tracking.py` | Ajoute les huit colonnes de suivi et lit les exportations antérieures afin que les valeurs saisies réapparaissent. |
| 5. Liens de transfert | `engine/handoff.py` | Génère un lien de recherche prérempli par canal bloqué. |
| 5. Horloge du rapport | `engine/timefmt.py` | Applique `export.timezone` au tampon du nom de fichier du rapport. |

`engine/session.py` Stocke les informations des cartes dans un système sécurisé (Model Context Protocol – MCP). Les cartes sont mémorisées dans un dictionnaire indexé par un hash unique de chaque lien d’offre d’emploi.

### Où effectuer des modifications ?

| Vous souhaitez modifier | Commencer par |
|:-------------------|:---------|
| Une source d'offres d'emploi ou son point de terminaison | `engine/sources/`, ainsi qu'une liste de départ dans `data/sources/` |
| Un nouveau conseil national | `engine/sources/locale_boards.py` et `LOCALE_SITES` |
| Acheminement par pays ou nom de lieu | `engine/countries.py` et `engine/locations.py` |
| Un secteur, un alias ou une exclusion | `data/sectors/` et `engine/sectors.py` |
| Intitulés d'emplois locaux | `data/sectors/*.yaml`, puis `engine/locales.py` |
| Un poste ou un terme de qualification | `engine/filters.py` |
| Comment les correspondances sont notées | `engine/scorer.py` |
| Ce qu'affiche une carte | `engine/enrich.py`, puis `engine/report.py` |
| Comment les liens sont vérifiés | `engine/validator.py` |
| Une option en ligne de commande | `swee.py` |
| Un outil MCP | `server.py` |

:::tip
`server.py` importe les mêmes modules moteur que l’outil ligne de commande. Vérifiez le chemin MCP après tout changement de moteur, car une correction peut affecter les deux points d’entrée.
:::

## Référence au module

### Points d’entrée

| Module | But |
|:-------|:--------|
| `swee.py` | Principal orchestrateur et point d’entrée en ligne de commande (command-line) pour le pipeline à cinq étapes, représenté par la commande `argparse`. |
| `server.py` | Le protocole Model Context Protocol (`stdio`) permet aux serveurs d’exposer les outils du moteur de traitement de données aux assistants intelligents. La fonction `get_jobs` retourne le texte du CV analysé, afin que l’assistant puisse évaluer le document, et non simplement la liste des mots-clés du profil de la personne concernée. |

### Modules du moteur

| Module | But |
|:-------|:--------|
| `engine/config.py` | Guide interactif, ainsi que fonctionnalités de chargement et de validation des données. |
| `engine/discovery.py` | Orchestration du scrapeur pour chaque moteur, détection d'un système de suivi des candidats (ATS) et suppression des doublons. |
| `engine/validator.py` | Vérification de la disponibilité des liens, avec détection des erreurs 404. Les liens non vérifiables sont conservés lors de l’exécution du processus. |
| `engine/scorer.py` | Extraction des termes du CV, correspondance par pourcentage (`0.6 * job_cover + 0.4 * resume_cover`), étiquetage et notation par voie. |
| `engine/enrich.py` | Enrichissement des informations présentées dans les cartes visuelles, calcul des compensations, routage des données vers les bonnes sections, et fourniture de conseils personnalisés. |
| `engine/session.py` | Stockage des données dans un format sécurisé, permettant une gestion fiable des flux de données dynamiques (MCP – Managed Content Process). |
| `engine/report.py` | PDF avec mise en page par carte par défaut, délimité par `report_limit`, le plus petit de `max_postings` et `max_cards`. La ligne de journal du balayage et la porte d'évaluation MCP appellent toutes deux `report_limit`. |
| `engine/pdf_builder.py` | PDF avec mise en page par tableau héritée pour `report.style: legacy`. |
| `engine/exporter.py` | Exportations CSV et JSON, ainsi que rasterisation PNG des PDF de rapport. Le balayage classe les postes une fois et transmet cette liste à chaque exportateur, et un balayage vide écrit néanmoins chaque fichier demandé. |
| `engine/tracking.py` | Colonnes de suivi et données issues des exportations précédentes. |
| `engine/docx.py` | Conversion en PDF avec les fichiers `python-docx` et `reportlab`, avec une option de repli vers Microsoft Word. |
| `engine/documents.py` | Envoi des documents à l’outil `--convert` ainsi qu’au convertisseur MCP, couvrant les formats DOC, texte, Markdown et PDF. |
| `engine/logging.py` | Journalisation des informations de débogage pour `logs/`. |
| `engine/cache.py` | Cache de données extraites de la base SQLite, organisée par requête et paramètres de l’engine, avec une durée de validité d’une heure. |
| `engine/circuit_breaker.py` | Comptage des erreurs successives et des interruptions des opérations pendant la période de refroidissement (cooldown). |
| `engine/engine_defaults.py` | Listes de sites et paramètres d’engine partagés, maintenus sans nécessité d’importation pour éviter les boucles de traitement. |
| `engine/engines.py` | Registre des adaptateurs et installateur pour les trois moteurs optionnels. |
| `engine/history.py` | Enregistrement permanent des annonces déjà signalées ; un balayage quotidien ne révèle que les annonces nouvelles. |
| `engine/normalize.py` | Normalisation des données brutes provenant des engines dans les colonnes de publication partagées. |
| `engine/salary.py` | Extraction des informations salariales du texte des annonces lorsque celles-ci ne sont pas structurées. |
| `engine/sweep_config.py` | Application des paramètres par défaut de l’engine aux réglages des profils utilisateurs. |
| `engine/updater.py` | Vérification des mises à jour basées sur Git et réinstallation des dépendances pour le processus de récupération des données („checkout“). |
| `engine/countries.py` | Registre des pays ainsi que les routes Indeed, Adzuna et locales cléées par code ISO. |
| `engine/locations.py` | Analyse des emplacements, le gazier, l'expansion du rayon et le filtre de localisation. |
| `engine/locales.py` | La carte locale des 42 pays et les étiquettes de titre locales. |
| `engine/sectors.py` | Catalogue de secteurs, expansion d'alias, élagage des exclusions et planificateur de requête. |
| `engine/filters.py` | Filtres de décalage, d'planification et de jeton d'accès, avec la protection qui annule un résultat vide. |
| `engine/backfill.py` | Récupération du texte de publication pour les meilleurs postes arrivés sans corps. |
| `engine/harvest.py` | Pools de tableaux récoltés et leurs étiquettes de pays. |
| `engine/handoff.py` | Liens de recherche préremplis pour les canaux que Sweepy ne peut pas lire. |
| `engine/fonts.py` | Résolution des polices pour le PDF, y compris les symboles hors Latin-1. |
| `engine/timefmt.py` | Résolution du fuseau horaire pour les noms de fichiers de rapport. |
| `engine/portfolio.py` | Sources de portfolio, extraction des pièces et recherche par piste. |
| `engine/resolve.py` | Outils d'appariement titre-entreprise partagés par les adaptateurs de lecteur. |

### Sources déterministes

| Module | But |
|:-------|:--------|
| `engine/sources/__init__.py` | Exportation des données et chargement de la liste des ressources nécessaires depuis `data/sources/`. |
| `engine/sources/_common.py` | Fonctions d’aide communes pour les en-têtes des données, préfiltrage des titres, et conversion des données en texte depuis HTML. |
| `engine/sources/greenhouse.py` | Récupérateur de tableau d'offres Greenhouse. |
| `engine/sources/ashby.py` | Récupérateur de tableau d'offres Ashby. |
| `engine/sources/lever.py` | Extracteur d’annonces depuis le site „Lever“. |
| `engine/sources/workable.py` | Extracteur d’API pour les widgets fonctionnels. |
| `engine/sources/smartrecruiters.py` | Récupérateur de publications SmartRecruiters. |
| `engine/sources/workday.py` | Récupérateur Workday CXS, avec pagination, recherche par titre et chargeur de graines. |
| `engine/sources/personio.py` | Récupérateur de flux XML Personio. |
| `engine/sources/recruitee.py` | Récupérateur de l'API des offres Recruitee. |
| `engine/sources/rippling.py` | Récupérateur de l'API du tableau Rippling. |
| `engine/sources/builtinnyc.py` | Scraper de catégories intégré au système (“Built In NYC”). |
| `engine/sources/computrabajo.py` | Récupérateur Computrabajo pour 18 sites d'Amérique latine. |
| `engine/sources/locale_boards.py` | Les 21 tableaux nationaux, les règles par pays et les analyseurs par tableau. |
| `engine/sources/world_boards.py` | Tableaux nationaux et régionaux supplémentaires, chacun avec sa propre structure de page. Quatorze au total. |
| `engine/sources/africa_boards.py` | MyJobMag sur trois hôtes, CareerJunction et Tanitjobs. |

### Adaptateurs du moteur d’exécution

| Module | But |
|:-------|:--------|
| `engine/adapters/__init__.py` | Un registre qui associe chaque nom d’engine à son adaptateur. |
| `engine/adapters/base.py` | `ScraperAdapter` classe de base, `User-Agent` en-tête partagé et outils de mise en forme des résultats. |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` adaptateur agrégateur pour quatre tableaux, dont LinkedIn, Indeed, Glassdoor et ZipRecruiter. |
| `engine/adapters/ats_adapter.py` | Adaptateur sur les dix lecteurs d'employeurs présents dans `engine/sources/`. |
| `engine/adapters/free_api_adapter.py` | Adaptateur pour les six flux sans clé. |
| `engine/adapters/keyed_api_adapter.py` | Adaptateur pour Adzuna, Jooble, USAJobs et Findwork, avec le prévol de variable d'environnement. |
| `engine/adapters/hirehunt_adapter.py` | Un adaptateur optionnel pour le moteur Hirehunt. |
| `engine/adapters/openroles_adapter.py` | Un adaptateur optionnel pour le moteur Openroles. |
| `engine/adapters/jobdrop_adapter.py` | Un adaptateur optionnel pour le moteur Jobdrop. |

### Données, scripts et tests

| Chemin | But |
|:-----|:--------|
| `data/sources/*.txt` | Semer les listes pour les boards, entreprises, organisations et catégories. Chaque ligne peut se terminer par un comptage des offres et une étiquette de pays. |
| `data/geo/` | `cities.csv`, `countries.json`, `us_zips.csv`, et `us_cities.csv`. Le checkout inclut les quatre fichiers. `tools/fetch_geo_data.py` les met à jour. `--postal <CC>` écrit une table postale par pays dans `data/geo/postal/<CC>.csv`, en dehors de git. |
| `data/sectors/*.yaml` | 23 fichiers de secteur : titres, alias, exclusions, titres locaux, identifiants et horaires. |
| `tools/make_sector_profile.py` | Construit un profil à partir d'un secteur et vérifie les boards employeurs que vous indiquez. |
| `tools/probe_workday_seeds.py` | Sonde `workday_candidates.txt` et écrit les boards qui ont répondu. |
| `tools/probe_openroles_seeds.py` | Vérifie la liste d'entreprises OpenRoles. |
| `tools/resolve_boards.py` | Résout un nom d'entreprise vers sa board ATS. |
| `tools/prune_ats_boards.py` | Supprime les lignes de semis qui ne répondent plus. |
| `tools/fetch_geo_data.py` | Télécharge et reconstruit les quatre fichiers dans `data/geo/`, et construit une table postale par pays à la fois avec `--postal <CC>`. |
| `scripts/make_sample.py` | Un outil permettant de créer les rapports d’exemple stockés dans `docs/`. |
| `tests/` | 56 fichiers pytest, un par zone. Ils couvrent les adaptateurs, la config, les pays, les documents, docx, les moteurs, enrich, les filtres, l'historique, les locales et les boards locale. D'autres fichiers couvrent le journalisation, le rapport, le salaire, le scoreur, les secteurs, le serveur, la session, les sources, swee, le suivi, l'updater et le validateur. |

:::note
Ajoutez un fichier de test spécifique lorsque vous modifiez les éléments indiqués par `discovery.py`, `exporter.py` ou `pdf_builder.py`. Placez ce fichier dans la section `tests/`.
:::

## Dépendances

Les paquets nécessaires au fonctionnement de la suite pytest proviennent de la source `requirements.txt`. Les versions mentionnées correspondent à celles contenues dans ce fichier.

| Nom du paquet | Version | Fonctionnalité pour Sweepy |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | Crée des rapports PDF avec des liens cliquables. |
| `pymupdf` | 1.28.2 | Extrait du texte des CV et convertit les images en format PNG. |
| `python-docx` | 1.2.0 | Reads `.docx` Résume et reconstruit DOCX Convertir le texte en PDF sans utiliser Word. |
| `requests` | 2.32.5 | Contacte les points de terminaison des systèmes ATS et vérifie si chaque lien vers un poste est actif. |
| `beautifulsoup4` | 4.15.0 | Parse HTML depuis les sources Greenhouse, Lever, Workable et Built In NYC. |
| `pyyaml` | 6.0.3 | Lit et écrit les profils des candidats. |
| `questionary` | 2.1.1 | Gère les questions de l’assistant interactif. |
| `prompt-toolkit` | 3.0.53 | Gère l’entrée de texte interactive du guide d’utilisation. |
| `python-jobspy` | 1.2.0 | Récupère des données depuis LinkedIn, Indeed, Glassdoor et ZipRecruiter sans identifiants API. |
| `pandas` | 2.2.3 | Structure les annonces et génère les fichiers CSV ainsi que les exportations prévues par JSON. |
| `mcp` | 1.30.0 | Exécute le serveur du Model Context Protocol. |
| `anyio` | 4.12.1 | Gère le transfert asynchrone de données via le protocole MCP. |
| `tzdata` | 2026.5 | Fournit la base de données nécessaire à IANA sur Windows ; par conséquent, `export.timezone` peut accepter des noms de fichiers tels que `America/New_York`. |

`requirements.txt` | Liste également un paquet optionnel. Commentez la ligne `docx2pdf` si Word doit générer le fichier PDF.

- | `docx2pdf` | Convertit DOCX en PDF via Microsoft Word sur Windows. Sweepy l’appelle automatiquement si Word est installé sur l’ordinateur.

:::note
`mcp` reste délibérément sur 1.x. Le SDK 2.x ne prend en charge que l'ère du protocole 2026-07-28. Un client qui interroge `server/discover` puis bascule vers la séquence d'échange `initialize` reçoit une erreur `-32022`. VS Code Copilot suit ce mécanisme de basculement.
:::

:::tip
`pandas` | Le développement reste volontairement basé sur la version 2.x ; Pandas 3.x nécessite Python 3.11 ou une version ultérieure, tandis que les tests de continuité du développement (CI) utilisent encore Python 3.10.
:::

### Paquets de développement (`requirements-dev.txt`)

| Paket          | Version         | Ce qu’il fait        |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | Exécute l’ensemble de tests dans `tests/`. |
| `pytest-cov` | 7.1.0 | Rapporte le taux de couverture des tests pour `swee.py`, `server.py` et `engine/scorer.py`. |
| `ruff` | 0.17.0 | Vérifie la qualité du code et organise les importations. |
| `tomli` | 2.2.1 | Fournitures `tomllib` nécessaires aux exécutions de tests pour Python 3.10. |

```bash title="Terminal"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## Conditions d’utilisation et versions de Python supportées

| Élément | Détails |
|:-----|:-------|
| Version minimale de Python | Sweepy nécessite Python 3.10 ou une version ultérieure ; tous les modules utilisent la syntaxe de Python 3.10. |
| Plage de valeurs testées | Le flux de travail de CI présenté dans `.github/workflows/ci.yml` exécute Python 3.10, 3.11 et 3.12 sur Ubuntu. |
| Cible de vérification du code (Lint) | `pyproject.toml` définit les règles de validation (`target-version = "py310"`). Une construction réservée aux versions plus récentes échoue à la vérification du code. |
| Longueur des lignes | Le système ruff impose une limite de 100 caractères par ligne et ignore les spécifications de `E501`. |
| CI steps | L’application installe les deux fichiers requis et exécute `ruff check .` avant d’exécuter `pytest`. |

:::note
`pyproject.toml` déclare l’utilisation de `requires-python = ">=3.10"` ; par conséquent, pip refuse tout interpréteur plus ancien lors de l’installation. La matrice de contrôle continu (CI – Continuous Integration) et le critère de testation définissent la plage de versions valides. Python 3.13 fonctionne bien en pratique, mais reste en dehors de cette plage.
:::

:::caution[Python 3.13]
Le paquet `pymupdf` peut être compilé à partir du code source lorsqu’aucun fichier pré-compilé n’est disponible. Installez les [Outils de compilation C++ de Microsoft](https://visualstudio.microsoft.com/visual-cpp-build-tools/) et sélectionnez la tâche de travail **“Développement desktop avec C++”** avant d’installer les dépendances.
:::

## Structure du répertoire

```text title="Structure du dépôt"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Employer, Computrabajo, national, and world board readers
engine/adapters/     Engine adapters
data/sources/        Seed lists for each reader
data/geo/            Gazetteer, country registry, and postal tables
data/geo/postal/     Per-country postal tables, built by --postal <CC>
data/sectors/        Sector files: titles, aliases, local titles, filters
tools/               Seed probes, geo refresh, and sector profile builder
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

Lorsque vous modifiez une spécification d’outil dans `server.py`, mettez à jour la référence de cet outil ([Référence de l’outil MCP](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-tool-reference.md)) dans le même commit.
