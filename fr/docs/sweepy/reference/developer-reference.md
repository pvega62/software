# Référence pour les développeurs Sweepy

> Associez chaque étape du pipeline Sweepy au module qui l’exécute, puis examinez la liste des modules, leurs dépendances ainsi que les versions de Python supportées.

Sweepy fonctionne comme un petit projet Python doté d’un moteur simple et linéaire. Cette page établit une correspondance entre chaque étape du processus (pipeline) et le module qui l’exécute, afin que vous sachiez où effectuer les modifications nécessaires.

## Public cible

Lisez cette page si vous souhaitez modifier le code de Sweepy ou ajouter une source d’offres. Les personnes chargées de la revue peuvent s’en servir pour examiner une demande de fusion. Elle couvre uniquement les composants internes : modules, dépendances et versions de Python.

:::tip
Sautez cette page si vous souhaitez effectuer des opérations de nettoyage (sweep). Commencez par [Installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md).
:::

## Étapes et modules du pipeline

`swee.py` exécute cinq étapes dans l’ordre. Le terminal affiche chaque étape sous la forme de `[1/5]` à `[5/5]`.

| Étape | Module | Ce qu’il fait |
|:------|:-------|:-------------|
| 1. Chargement du profil | `engine/config.py` | Charge et valide votre profil. L’assistant présent dans ce même module s’occupe de l’édition de votre profil. |
| 1. Résolution de l’emplacement | `engine/countries.py`, `engine/locations.py` | Lire le pays à partir de `search.country` ou du nom de l’endroit, puis créer le filtre d’aire en fonction des lieux que vous avez définis, du rayon et du répertoire géographique. |
| 1. 1. Titres de planification | `engine/sectors.py`, `engine/locales.py` | Il transforme les données de type `search.sectors` en requêtes et en titres de reconnaissance, puis ajoute les titres locaux correspondant au pays du profil concerné. |
| 2. Découverte des rôles | `engine/discovery.py` | Exécute les moteurs activés et classe chaque plateforme. |
| 2. Lecture des forums d’employeurs | `engine/sources/` | Récupère les forums d’employeurs spécifiés, ou une liste de forums préétablie si `sources.seed_lists.enabled` est activée. |
| 2. Lire les tableaux nationaux | `engine/sources/locale_boards.py` | Le registre national des conseils d'administration : les règles nationales, la passerelle régionale, les analyseurs par conseil d'administration, et celui-là `LOCALE_SITES` table dans laquelle chaque lecteur s'inscrit. |
| 2. Rechercher des modérateurs de forum | `engine/site_search.py` | Transforme les titres des profils en `site:` les requêtes pour Brave, Tavily ou ton propre SearXNG, au rythme que tu as choisi et mises en cache pendant une journée. Il lit ses identifiants via `engine/secrets.py`. |
| 2. Lire les services basés sur des clés d'accès | `engine/adapters/keyed_api_adapter.py` | Interroger Adzuna, Jooble, USAJobs et Findwork à partir de leurs clés de variable d'environnement. |
| 2. Suppression des doublons | `swee.py` | Fusion des résultats en une seule carte par lien d’emploi. |
| 2. Filtrage par lieu | `engine/locations.py` | Applique le filtre par pays et le filtre par région. `unknown_location` détermine les lignes qui ne peuvent pas être lues. |
| 2. Récupérer les corps qui manquent | `engine/backfill.py` | Lit le texte de l'annonce pour les postes les plus recherchés qui sont arrivés sans texte, délimité par `backfill_limit`. Il récupère aussi les liens ATS des employeurs vers lesquels chaque page renvoie, pour la collecte des données du tenant. |
| 2. Signaler une carte défectueuse | `engine/board_health.py` | Consigne pendant sept jours un site ayant répondu 404 ou 410, et stocke les rendements de routage par site (`routing_yields.json`). Un 403, un 429 ou un délai d'expiration ne met jamais un site hors service. |
| 2. Routage des sites partagés | `engine/routing.py` | Attribue à chaque site partagé un propriétaire d'après les rendements appris et planifie des compléments limités lorsqu'un propriétaire ne renvoie rien ou reçoit un 429. |
| 2. Élargir les listes de forums | `engine/board_discovery.py` | Recherche des locataires potentiels dans l'index Wayback CDX, sur urlscan.io, sur la page des clients d'Ashby et parmi les noms d'employeurs enregistrés sur le disque. `swee.py --discover-boards` c'est lui qui s'en charge. |
| Filtrage par décalage horaire et informations d’identification | `engine/filters.py` | Une annonce n’est supprimée que si le profil spécifie les conditions requises ; elle est réintégrée si le filtre rendrait la liste vide. |
| 3. 3. Validation des URL | `engine/validator.py` | Il vérifie chaque lien en utilisant une requête de type « HTTP `HEAD` » et un plan de secours (fallback) de type « `GET` ». Il supprime ensuite les publications obsolètes ou inutiles. |
| 4. Évaluation des CV | `engine/scorer.py` | Extrait les termes présents dans les annonces et les CV, puis effectue une évaluation (`0.6 * job_cover + 0.4 * resume_cover`). Cette fonctionnalité met en évidence les annonces qui nécessitent des réponses écrites. |
| 5. Gestion du routage des pistes audio | `engine/enrich.py` | Sélectionne la piste présentant le plus grand nombre de chevauchements de termes et attribue la couleur de badge correspondante. |
| 5. Cartes d'enrichissement | `engine/enrich.py` | Crée des résumés de cartes, des lignes de rémunération et des textes de pourboire personnalisés. Ça convertit aussi un prix en devise étrangère dans la devise du profil grâce à `engine/currency.py`. |
| 5. PDF des cartes par défaut | `engine/report.py` | Affiche le format des cartes (six cartes par page par défaut) et retourne le nombre de pages. |
| 5. PDF de type tableau traditionnel | `engine/pdf_builder.py` | Affiche le format de tableau lorsque votre profil est configuré pour utiliser `report.style: legacy`. |
| 5. Exportation de données | `engine/exporter.py` | Écrit les 48 colonnes du fichier CSV, ainsi que le fichier résultant du format JSON, dans le même ordre. Les images PNG des pages sont rasterisées sur demande. |
| 5. Suivi des emplois | `engine/tracking.py` | Ajoute huit colonnes de suivi et lit les données exportées précédemment afin que les valeurs saisies soient conservées. |
| 5. Liens de recherche pré-remplis | `engine/handoff.py` | Crée des liens de recherche pré-remplis pour chaque canal bloqué. |
| 5. Nom du fichier de rapport | `engine/timefmt.py` | Applique la configuration `export.timezone` au nom du fichier de rapport. |

`engine/session.py` Stocke les informations des cartes dans un système sécurisé (type Model Context Protocol – MCP), indexé par un hash unique de chaque lien d’emploi.

### Où effectuer des modifications…

| Vous souhaitez modifier quelque chose ? | Commencez ici. |
|:-------------------|:---------|
| La source de l’emploi ou son point de terminaison | `engine/sources/` ; les listes de référence (`data/sources/`) sont facultatives. |
| Un nouveau type de tableau national | `engine/sources/locale_boards.py` et `LOCALE_SITES` |
| L’orientation géographique ou le nom d’un lieu | `engine/countries.py` et `engine/locations.py` |
| Un secteur, un alias ou une exclusion | `data/sectors/` et `engine/sectors.py` |
| Les titres des emplois locaux | `data/sectors/*.yaml`, puis `engine/locales.py` |
| Des termes spécifiques liés aux emplois | `engine/filters.py` |
| Le critère de correspondance utilisé | `engine/scorer.py` |
| Ce qu'affiche chaque carte | `engine/enrich.py`, puis `engine/report.py` |
| La manière dont les liens sont vérifiés | `engine/validator.py` |
| Comment un identifiant de recherche est stocké | `engine/secrets.py` (le magasin) et `engine/site_search.py` (l'appel du fournisseur) |
| Le `site:` le texte de la requête ou les modérateurs du forum | `engine/site_search.py`, puis `engine/config.py` pour l'assistant |
| À quoi correspond un prix en devise étrangère ? | `engine/currency.py`; l'instantané est `data/fx/rates.json` |
| Quels forums sont considérés comme actifs ? | `engine/board_health.py`, `data/sources/<platform>_dead.txt` et `data/sources/routing_yields.json` |
| Un paramètre de ligne de commande | `swee.py` |
| Un outil MCP | `server.py` |

:::tip
`server.py` Importe les mêmes modules que l’outil de ligne de commande. Vérifiez le chemin d’accès à l’outil MCP après toute modification, car une correction peut affecter les deux points d’entrée.
:::

## Référence aux modules

### Points d’entrée

| Module | But |
|:-------|:--------|
| `swee.py` | Orchestrateur principal et point d’entrée depuis la ligne de commande (`argparse`) pour le pipeline à cinq étapes. |
| `server.py` | Protocole de contexte du modèle (Model Context Protocol) : serveur (`stdio`) qui expose les outils du moteur de traitement des données aux assistants intelligents (AI assistants). Le serveur (`get_jobs`) retourne le texte du CV analysé, afin que l’assistant puisse évaluer le document lui-même, et non simplement la liste des mots-clés présentes dans le profil de la personne concernée. |

### Modules du moteur

| Module | But |
|:-------|:--------|
| `engine/config.py` | Guide interactif, ainsi que processus de chargement et de validation des données (représenté par YAML). |
| `engine/discovery.py` | Orchestration des scrapers pour chaque moteur, détection des systèmes de suivi des candidats (ATS – Applicant Tracking Systems) et suppression des doublons. |
| `engine/validator.py` | Liens permettant de vérifier la disponibilité des services, avec détection des erreurs 404. Les liens non vérifiables restent actifs pendant l’exécution du processus. |
| `engine/scorer.py` | Extraction des données du CV, correspondance par pourcentage (`0.6 * job_cover + 0.4 * resume_cover`), étiquetage, et notation par piste. |
| `engine/enrich.py` | Enrichissement des informations sur les cartes (résumés, détails de compensation, itinéraires des demandes, conseils personnalisés). |
| `engine/session.py` | Magasin de cartes sécurisé pour plusieurs utilisateurs (thread-safe), doté d’IDs stables pour le flux de gestion des données (stateful MCP flow). |
| `engine/report.py` | Layout par défaut du fichier PDF, délimité par `report_limit`, qui représente la plus petite des valeurs de `max_postings` et `max_cards`. La ligne de journal des opérations de nettoyage ainsi que la porte d’évaluation MCP font appel à `report_limit`. |
| `engine/pdf_builder.py` | Format de tableau obsolète (Legacy) pour `report.style: legacy`. |
| `engine/exporter.py` | Exportations en format CSV et JSON, ainsi que conversion des fichiers PDF en format rasterisé (PNG). Le système classe les rôles une seule fois et transmet cette liste à chaque outil d’exportation ; même en l’absence de données utiles, chaque fichier demandé est tout de même créé. |
| `engine/tracking.py` | Colonnes de suivi et données issues des exportations précédentes. |
| `engine/docx.py` | Conversion de « DOCX » en format PDF à l’aide des valeurs « `python-docx` » et « `reportlab` », avec une solution de repli basée sur Microsoft Word. |
| `engine/documents.py` | Expédition des documents pour le convertisseur `--convert`, couvrant les formats DOC, texte, Markdown et PDF. |
| `engine/logging.py` | Activer les journaux de débogage par opt-in sous `logs/`. |
| `engine/cache.py` | Cache des données extraites par SQLite, organisée selon les requêtes effectuées et le type d’engine utilisé, avec une durée de validité d’une heure. |
| `engine/circuit_breaker.py` | Compte les erreurs sources consécutives et les pauses des appels pendant une période de refroidissement (cooldown). |
| `engine/engine_defaults.py` | Les listes de sites par défaut et les paramètres du moteur sont partagés, et leur importation est évitée pour prévenir tout cycle de dépendance. |
| `engine/engines.py` | Adapter le registre d’installation et installer les trois moteurs optionnels. |
| `engine/history.py` | Enregistrement permanent des annonces déjà signalées. Un balayage quotidien ne rapporte que les nouveaux postes. |
| `engine/normalize.py` | Normalise les lignes brutes provenant du moteur pour qu’elles correspondent aux colonnes communes utilisées pour la publication des données. |
| `engine/salary.py` | Extraction des informations salariales à partir du texte d’une publication lorsque le tableau ne contient pas de données structurées sur le salaire. |
| `engine/sweep_config.py` | Applique les paramètres par défaut de l’engine partagé aux réglages du profil. |
| `engine/updater.py` | Vérification des mises à jour basée sur Git et réinstallation des dépendances lors du déverrouillage du projet. |
| `engine/countries.py` | Registre des pays, ainsi que les routes relatives à Indeed et Adzuna, mappées selon le code ISO. |
| `engine/locations.py` | Gestion de la syntaxe, du dictionnaire des termes, de l’expansion des données selon un rayon donné, et du filtre de localisation. |
| `engine/locales.py` | La carte des localisations pour les 42 pays et les étiquettes des titres locaux. |
| `engine/sectors.py` | Catalogue des secteurs, mécanisme d’expansion des alias, fonction d’exclusion des données redondantes, et planificateur de requêtes. |
| `engine/filters.py` | Filtres de décalage (Shift), d’horaire et de crédences ; une fonction qui évite de retourner un résultat vide. |
| `engine/backfill.py` | Récupération du texte de publication pour les postes les plus populaires qui n’ont pas reçu de contenu. |
| `engine/harvest.py` | Pools de données collectées ainsi que leurs étiquettes de pays. |
| `engine/handoff.py` | Liens de recherche préremplis pour les chaînes que Sweepy ne peut pas lire. |
| `engine/fonts.py` | Résolution d’affichage du PDF, y compris les symboles hors de l’alphabet latin-1. |
| `engine/timefmt.py` | Résolution de l’heure zone pour les noms de fichiers de rapport. |
| `engine/portfolio.py` | Sources du portefeuille, extraction de données et recherche par piste. |
| `engine/resolve.py` | Outils d’alignement des titres et des noms d’entreprises partagés par les adaptateurs de lecture. |
| `engine/routing.py` | Attribution des sites, surcharges de rendement apprises et planification de compléments limités entre `jobspy` et `jobdrop`. |

### Sources déterministes

| Module | But |
|:-------|:--------|
| `engine/sources/__init__.py` | Le module « Fetcher » exporte les données et charge la liste des éléments à récupérer depuis `data/sources/`. |
| `engine/sources/_common.py` | Outils communs pour les en-têtes HTTP, le pré-filtrage des titres, et la conversion HTML en texte. |
| `engine/sources/greenhouse.py` | Module de récupération d’offres d’emploi sur le site Greenhouse. |
| `engine/sources/ashby.py` | Module de récupération d’offres d’emploi sur le site Ashby. |
| `engine/sources/lever.py` | Utiliser l’outil pour récupérer les annonces. |
| `engine/sources/workable.py` | Fetcheur d’API pour des widgets fonctionnels. |
| `engine/sources/smartrecruiters.py` | Agent de récupération d’annonces SmartRecruiters. |
| `engine/sources/workday.py` | Workday CXS fetcher, avec fonctionnalités de pagination, recherche par titre et chargement des données de départ (seed loader). |
| `engine/sources/personio.py` | Télécopieur de flux XML Personio. |
| `engine/sources/recruitee.py` | Utilitaire pour récupérer les offres d’emploi via l’API. |
| `engine/sources/rippling.py` | Fetcheur d’API pour le service Rippling Board. |
| `engine/sources/builtinnyc.py` | Scraper de la catégorie « Built In NYC ». |
| `engine/sources/computrabajo.py` | Outil Computrabajo permettant d’accéder à 18 sites d’emploi en Amérique latine. |
| `engine/sources/locale_boards.py` | Les 21 conseils nationaux, les règles du pays, et les analyseurs propres à chacun de ces conseils. |
| `engine/sources/world_boards.py` | D'autres forums nationaux et régionaux, chacun avec sa propre structure de pages. Dix-sept au total, dont Eluta, Alberta et Bandana. |
| `engine/sources/africa_boards.py` | MyJobMag est disponible sur trois hébergeurs : CareerJunction et Tanitjobs. |

### Adaptateurs de moteur

| Module | But |
|:-------|:--------|
| `engine/adapters/__init__.py` | Un registre qui associe chaque nom d’engine à son adaptateur. |
| `engine/adapters/base.py` | Classe de base `ScraperAdapter`, en-tête partagé `User-Agent` et aides à la définition de la structure des résultats. |
| `engine/adapters/jobspy_adapter.py` | Adaptateur d'agrégateur `python-jobspy` pour quatre sites, notamment LinkedIn, Indeed, Glassdoor et ZipRecruiter. |
| `engine/adapters/ats_adapter.py` | Adaptateur utilisé pour les dix lecteurs de données provenant des employeurs, situés dans `engine/sources/`. |
| `engine/adapters/free_api_adapter.py` | Adaptation pour les six sources de données sans clé. |
| `engine/adapters/keyed_api_adapter.py` | Adaptation pour Adzuna, Jooble, USAJobs et Findwork, avec la vérification préalable des variables d'environnement. |
| `engine/adapters/hirehunt_adapter.py` | Adaptateur facultatif d'un moteur de recherche d'emploi (hirehunt engine). |
| `engine/adapters/openroles_adapter.py` | Adaptateur du moteur openroles. |
| `engine/adapters/jobdrop_adapter.py` | Adaptateur facultatif du moteur Jobdrop. |

### Données, scripts et tests

| Chemin d’accès | But |
|:-----|:--------|
| `data/sources/*.txt` | Les listes de référence pour les forums, les entreprises, les organisations et les catégories. Chaque ligne peut se terminer par le nombre d’annonces publiées et une étiquette de pays. |
| `data/geo/` | `cities.csv`, `countries.json`, `us_zips.csv` et `us_cities.csv`. La procédure de paiement inclut les quatre fichiers requis. `tools/fetch_geo_data.py` rafraîchit ces informations. `--postal <CC>` écrit une table des codes postaux d’un pays dans le fichier `data/geo/postal/<CC>.csv`, en dehors du répertoire git. |
| `data/sectors/*.yaml` | 23 fichiers sectoriels : titres, pseudonymes, exclusions, titres locaux, informations d’identification et horaires de travail. |
| `tools/make_sector_profile.py` | Construit un profil en fonction d’un secteur et vérifie les plateformes d’emploi que vous avez spécifiées. |
| `tools/probe_workday_seeds.py` | Les sondes `workday_candidates.txt` interagissent avec les systèmes et enregistrent les réponses reçues. |
| `tools/probe_openroles_seeds.py` | Vérifie la liste des entreprises OpenRoles. |
| `tools/resolve_boards.py` | Convertit un nom d’entreprise en son identifiant correspondant dans le système ATS. |
| `tools/prune_ats_boards.py` | Supprime les lignes de code obsolètes qui ne répondent plus aux exigences du projet. |
| `tools/fetch_geo_data.py` | Télécharge et récompile les quatre fichiers mentionnés dans `data/geo/`, puis crée une table postale pour chaque pays à l’aide de `--postal <CC>`. |
| `scripts/make_sample.py` | Élément constitutif du rapport d’exemple stocké dans `docs/`. |
| `tests/` | Il s’agit de 56 fichiers Python (pytest) ; chacun concerne un domaine spécifique du projet (adaptateurs, configurations, pays, documents, moteurs de traitement, filtres, historique des données, paramètres régionaux, etc.). D’autres fichiers sont liés à l’enregistrement des données, à la génération de rapports, aux salaires, aux secteurs d’activité, aux serveurs, aux sessions d’utilisation, aux sources de données, au suivi des processus, aux mises à jour et aux vérifications des données. |

:::note
Ajoutez un fichier de test dédié chaque fois que vous modifiez les fichiers `discovery.py`, `exporter.py` ou `pdf_builder.py` ; placez ce fichier dans la catégorie `tests/`.
:::

## Dépendances

Les paquets nécessaires au fonctionnement du projet proviennent de `requirements.txt` ; les versions utilisées correspondent à celles indiquées dans ce fichier.

| Nom du paquet | Version | Fonction du paquet pour Sweepy |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | Crée le rapport PDF avec des liens cliquables. |
| `pymupdf` | 1.28.2 | Extrait le texte des CV sous format PDF et convertit les images en formats PNG. |
| `python-docx` | 1.2.0 | Il lit les CV au format `.docx` et reconstitue le texte DOCX au format PDF sans utiliser Word. |
| `requests` | 2.32.5 | Contacte les points de terminaison (endpoints) des systèmes ATS pour vérifier si les offres d’emploi sont actives. |
| `beautifulsoup4` | 4.15.0 | Interprète les données provenant des sources Greenhouse, Lever, Workable et Built In NYC. |
| `pyyaml` | 6.0.3 | Lit et écrit les profils des candidats. |
| `questionary` | 2.1.1 | Gère les questions posées par l’assistant interactif du logiciel. |
| `prompt-toolkit` | 3.0.53 | Gère les entrées de texte lors de l’utilisation de l’assistant interactif. |
| `python-jobspy` | 1.2.0 | Extraire des données de LinkedIn, Indeed, Glassdoor et ZipRecruiter sans utiliser de crédentiel API. |
| `pandas` | 2.2.3 | Structure les données pour l’exportation en CSV et JSON effectue l’exportation finale. |
| `mcp` | 1.30.0 | Exécute le serveur du protocole Model Context Protocol. |
| `anyio` | 4.12.1 | Exécute le transport asynchrone MCP. |
| `tzdata` | 2026.5 | Alimente la base de données de la zone IANA sous Windows ; par conséquent, `export.timezone` accepte un nom tel que `America/New_York`. |

`requirements.txt` Indique également la liste des paquets optionnels ; commentez la ligne `docx2pdf` si le logiciel Word doit être utilisé pour la génération du rapport PDF.

- `docx2pdf` : Convertit les données de DOCX en format PDF via Microsoft Word sur Windows. Ce processus est activé uniquement si Word est installé sur l’ordinateur.

:::note
La notation `mcp` est délibérément maintenue pour la version 1.x. Le SDK de la version 2.x ne prend en charge que le protocole en vigueur depuis le 28 juillet 2026. Un client qui tente d’accéder à la fonctionnalité `server/discover` et passe ensuite à la méthode de communication `initialize` reçoit une erreur de type `-32022`. VS Code Copilot suit cette logique de remplacement automatique.
:::

:::tip
`pandas` Le logiciel reste également délibérément à la version 2.x ; la version 3.x de Pandas nécessite Python 3.11 ou une version ultérieure, tandis que les outils de test continuent de tester Python 3.10.
:::

### Paquets de développement (`requirements-dev.txt`)

| Paket | Version | Fonctionnalité |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | Exécute l’ensemble des tests (`tests/`). |
| `pytest-cov` | 7.1.0 | Rapporte le taux de couverture des tests pour `swee.py`, `server.py` et `engine/scorer.py`. |
| `ruff` | 0.17.0 | Vérifie la qualité du code et organise les importations. |
| `tomli` | 2.2.1 | Matériel nécessaire `tomllib` pour les exécutions de tests Python 3.10. |

```bash title="**Terminal**"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## Exigences et versions de Python prises en charge

| Élément | Détail |
|:-----|:-------|
| Version minimale de Python | Sweepy nécessite Python 3.10 ou une version ultérieure ; tous les modules utilisent la syntaxe de Python 3.10. |
| Plage de test | Le flux de travail CI utilisé dans `.github/workflows/ci.yml` exécute les versions Python 3.10, 3.11 et 3.12 sous Ubuntu. |
| Cible de vérification (lint) | `pyproject.toml` : les caractères rugueux sont identifiés ; `target-version = "py310"` : ils ne le sont pas. Une construction disponible uniquement dans les versions plus récentes échoue à la vérification. |
| Longueur de la ligne | Ruff impose une limite de 100 caractères par ligne et ignore les placeholders `E501`. |
| Étapes de la gestion continue du développement (Continuous Integration – CI) | La tâche installe les deux fichiers de configuration requis, puis exécute l’opération `ruff check .` avant d’exécuter l’opération `pytest`. |

:::note
La notation `pyproject.toml` indique l’utilisation de la version `requires-python = ">=3.10"` ; par conséquent, pip refuse l’installation d’un interpréteur plus ancien lors du processus d’installation. La matrice de contrôle continu (CI – Continuous Integration) ainsi que l’objectif spécifié définissent la plage de versions à tester. Python 3.13 fonctionne bien en pratique, mais reste en dehors de cette plage.
:::

:::caution[Python 3.13]
Le paquet `pymupdf` peut être compilé à partir du code source si aucun fichier précompilé n’est disponible. Installez les [Outils de compilation C++ de Microsoft](https://visualstudio.microsoft.com/visual-cpp-build-tools/) et sélectionnez l’option **“Développement desktop avec C++”** avant d’installer les dépendances.
:::

## Structure du répertoire de sources

```text title="**Structure du répertoire**"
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

Lorsque vous modifiez les informations d’un outil dans `server.py`, mettez à jour la référence à cet outil dans le fichier [MCP](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-tool-reference.md) lors du même commit.
