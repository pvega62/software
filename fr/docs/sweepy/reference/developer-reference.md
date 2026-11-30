# Référence pour les développeurs de Sweepy

> Associez chaque étape du pipeline Sweepy au module qui l’exécute, puis consultez la liste des modules, leurs dépendances et les versions de Python supportées.

Sweepy fonctionne comme un petit projet Python doté d’un moteur simple. Cette page met en correspondance chaque étape du pipeline avec le module qui l’exécute, afin que vous sachiez où effectuer les modifications nécessaires.

## Public visé

Lisez cette page si vous prévoyez de modifier le code de Sweepy ou d’ajouter une nouvelle source de tâches. Les réviseurs peuvent s’en servir pour se familiariser avec les fonctionnalités du système. Cette page ne couvre que les aspects internes : modules, dépendances et versions de Python.

:::tip
Sautez cette page si vous souhaitez simplement exécuter des tâches de nettoyage (sweeps). Commencez par la section [Installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md).
:::

## Étapes et modules du pipeline

`swee.py` exécute cinq étapes dans l’ordre. Le terminal affiche chaque étape sous la forme de `[1/5]` à `[5/5]`.

| Étape | Module | Ce qu’il fait |
|:------|:-------|:-------------|
| 1. Chargement du profil | `engine/config.py` | Charge et valide votre profil. L’assistant présent dans le même module s’occupe de l’établissement de ce profil. |
| 2. Découverte des rôles | `engine/discovery.py` | Les flux d’agrégation de requêtes sont analysés par `python-jobspy` et chaque plateforme est classée en fonction de ses caractéristiques. |
| 2. Découverte des offres d’emploi | `engine/sources/` | Récupère les informations concernant les offres Greenhouse, Ashby, Lever, Workable et Built In NYC depuis des points de terminaison publics. |
| 2. Déduplication des données | `swee.py` | Fusionne les résultats provenant de l’agrégateur et de la source en une seule carte par lien d’offre d’emploi. |
| 3. Validation des URL | `engine/validator.py` | Vérifie chaque lien à l'aide d'une requête HTTP `HEAD` et d'une requête `GET` de secours. Il supprime les publications obsolètes. |
| 4. Évaluation des offres en fonction du CV | `engine/scorer.py` | Extrait les termes présents dans l’annonce et le CV, puis évalue leur correspondance en termes de besoins et de mots-clés. Marque les annonces qui nécessitent des réponses écrites. |
| 5. Attribution d’une couleur de badge en fonction des correspondances | `engine/enrich.py` | Choisi le parcours d’emploi présentant le plus de correspondances entre les termes et attribue la couleur de badge appropriée. |
| 5. enrichissement des cartes d’information | `engine/enrich.py` | Crée des résumés pour chaque carte, ainsi que des informations sur la rémunération et des conseils personnalisés. |
| 5. Format PDF par défaut | `engine/report.py` | Affiche par défaut six cartes par page et retourne le nombre total de pages. |
| Tableau PDF obsolète | `engine/pdf_builder.py` | Affiche le formatage du tableau lorsque votre profil est configuré comme indiqué (`report.style: legacy`). |
| 5. Exportation des données | `engine/exporter.py` | Crée des fichiers CSV et JSON. Rasterise les images des pages sous format PNG sur demande. |
| 5. Suivi des offres d’emploi | `engine/tracking.py` | Ajoute des colonnes permettant de suivre l’avancement des candidatures et récupère les données exportées précédemment. |

`engine/session.py` Stocke les informations des cartes dans un système sécurisé (Model Context Protocol – MCP). Les cartes sont mémorisées dans un dictionnaire indexé par un hash unique de chaque lien d’offre d’emploi.

### Où effectuer une modification

| Vous souhaitez modifier | Commencer par |
|:-------------------|:---------|
| Une source d’offres d’emploi ou son point de terminaison | `engine/sources/`, ainsi qu’une liste de références dans `data/sources/` |
| Comment les matchs sont notés | `engine/scorer.py` |
| Ce que montre la carte | `engine/enrich.py`, puis `engine/report.py` |
| Paramètre de ligne de commande | `engine/validator.py` |
| Un argument de ligne de commande | `swee.py` |
| Un outil MCP | `server.py` |

:::tip
`server.py` importe les mêmes modules moteur que l’outil ligne de commande. Vérifiez le chemin MCP après tout changement de moteur, car une correction peut affecter les deux points d’entrée.
:::

## Référence des modules

### Points d'entrée

| Module | Purpose |
|:-------|:--------|
| `swee.py` | Principal orchestrateur et point d’entrée en ligne de commande (command-line) pour le pipeline à cinq étapes, représenté par la commande `argparse`. |
| `server.py` | Le protocole Model Context Protocol (`stdio`) permet aux serveurs d’exposer les outils du moteur de traitement de données aux assistants intelligents. La fonction `get_jobs` retourne le texte du CV analysé, afin que l’assistant puisse évaluer le document, et non simplement la liste des mots-clés du profil de la personne concernée. |

### Modules du moteur

| Module | Purpose |
|:-------|:--------|
| `engine/config.py` | Guide interactif, ainsi que fonctionnalités de chargement et de validation des données. |
| `engine/discovery.py` | Orchestration des outils de scraping pour la récupération des données de `python-jobspy`, ainsi que pour la détection des systèmes de suivi des candidats (Applicant Tracking Systems – ATS) et l’élimination des doublons. |
| `engine/validator.py` | Vérification de la disponibilité des liens, avec détection des erreurs 404. Les liens non vérifiables sont conservés lors de l’exécution du processus. |
| `engine/scorer.py` | Extraction des informations du CV, correspondance par pourcentage, étiquetage des éléments, et notation de chaque section du CV. |
| `engine/enrich.py` | Enrichissement des informations présentées dans les cartes visuelles, calcul des compensations, routage des données vers les bonnes sections, et fourniture de conseils personnalisés. |
| `engine/session.py` | Stockage des données dans un format sécurisé, permettant une gestion fiable des flux de données dynamiques (MCP – Managed Content Process). |
| `engine/report.py` | Format PDF par défaut pour l'affichage des informations dans les cartes visuelles. |
| `engine/pdf_builder.py` | PDF de mise en page de tableur obsolète pour `report.style: legacy`. |
| `engine/exporter.py` | Exportation des données sous formats CSV et JSON, ainsi que conversion des rapports PDF en images bitmap (PNG). |
| `engine/tracking.py` | Colonnes de suivi et données issues des exportations précédentes. |
| `engine/docx.py` | Conversion en PDF avec les fichiers `python-docx` et `reportlab`, avec une option de repli vers Microsoft Word. |
| `engine/documents.py` | Envoi des documents à l’outil `--convert` ainsi qu’au convertisseur MCP, couvrant les formats DOC, texte, Markdown et PDF. |
| `engine/logging.py` | Journalisation des informations de débogage pour `logs/`. |
| `engine/cache.py` | Cache de données extraites de la base SQLite, organisée par requête et paramètres de l’engine, avec une durée de validité d’une heure. |
| `engine/circuit_breaker.py` | Comptage des erreurs successives et des interruptions des opérations pendant la période de refroidissement (cooldown). |
| `engine/engine_defaults.py` | Listes de sites et paramètres d’engine partagés, maintenus sans nécessité d’importation pour éviter les boucles de traitement. |
| `engine/engines.py` | Registre d’adaptateurs et outils d’installation pour les engines optionnels tels que hirehunt, openroles, apify et jobdrop. |
| `engine/history.py` | Enregistrement permanent des annonces déjà signalées ; un balayage quotidien ne révèle que les annonces nouvelles. |
| `engine/normalize.py` | Normalisation des données brutes provenant des engines dans les colonnes de publication partagées. |
| `engine/salary.py` | Extraction des informations salariales du texte des annonces lorsque celles-ci ne sont pas structurées. |
| `engine/sweep_config.py` | Application des paramètres par défaut de l’engine aux réglages des profils utilisateurs. |
| `engine/updater.py` | Vérification des mises à jour basées sur Git et réinstallation des dépendances pour le processus de récupération des données („checkout“). |

### Sources déterministes

| Module | Purpose |
|:-------|:--------|
| `engine/sources/__init__.py` | Exportation des données et chargement de la liste des ressources nécessaires depuis `data/sources/`. |
| `engine/sources/_common.py` | Fonctions d’aide communes pour les en-têtes des données, préfiltrage des titres, et conversion des données en texte depuis HTML. |
| `engine/sources/greenhouse.py` | Extracteur d’offres d’emploi depuis le site „Greenhouse“. |
| `engine/sources/ashby.py` | Extracteur d’offres d’emploi depuis le site „Ashby“. |
| `engine/sources/lever.py` | Extracteur d’annonces depuis le site „Lever“. |
| `engine/sources/workable.py` | Extracteur d’API pour les widgets fonctionnels. |
| `engine/sources/builtinnyc.py` | Scraper de catégories intégré au système (“Built In NYC”). |

### Adaptateurs de moteur

| Module | Purpose |
|:-------|:--------|
| `engine/adapters/__init__.py` | Un registre qui associe chaque nom d’engine à son adaptateur. |
| `engine/adapters/base.py` | La classe de base `ScraperAdapter`, le fichier d’en-tête commun `User-Agent`, et les outils pour la gestion de la forme du résultat. |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` Adaptateur d’agrégateurs de données pour LinkedIn, Indeed, Glassdoor et ZipRecruiter. |
| `engine/adapters/ats_adapter.py` | Adapter les mécanismes de récupération des données (fetchers) utilisés dans `engine/sources/` par rapport à ceux basés sur des approches déterministes. |
| `engine/adapters/hirehunt_adapter.py` | Un adaptateur optionnel pour le moteur Hirehunt. |
| `engine/adapters/openroles_adapter.py` | Un adaptateur optionnel pour le moteur Openroles. |
| `engine/adapters/apify_adapter.py` | Un adaptateur optionnel pour le moteur Apify. |
| `engine/adapters/jobdrop_adapter.py` | Un adaptateur optionnel pour le moteur Jobdrop. |

### Données, scripts et tests

| Path | Purpose |
|:-----|:--------|
| `data/sources/*.txt` | Des listes de référence pour les panneaux d’information, les entreprises, les organisations et les catégories. |
| `scripts/make_sample.py` | Un outil permettant de créer les rapports d’exemple stockés dans `docs/`. |
| `tests/` | Suite pytest comprenant un fichier par domaine : adaptateurs, configuration, documents, docx, moteurs, enrichissement, historique, journalisation et rapport. D'autres fichiers concernent les salaires, le système de notation, le serveur, les sessions, les sources, swee, le suivi, la mise à jour et la validation. |

:::note
Ajoutez un fichier de test spécifique lorsque vous modifiez les éléments indiqués par `discovery.py`, `exporter.py` ou `pdf_builder.py`. Placez ce fichier dans la section `tests/`.
:::

## Dépendances

Les paquets d'exécution proviennent du fichier `requirements.txt`. Les versions ci-dessous correspondent à ce fichier.

| Nom du paquet | Version | Fonctionnalité pour Sweepy |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | Crée des rapports PDF avec des liens cliquables. |
| `pymupdf` | 1.28.2 | Extrait du texte des CV et convertit les images en format PNG. |
| `python-docx` | 1.2.0 | Reads `.docx` Résume et reconstruit DOCX Convertir le texte en PDF sans utiliser Word. |
| `requests` | 2.32.5 | Contacte les points de terminaison des systèmes ATS et vérifie si chaque lien vers un poste est actif. |
| `beautifulsoup4` | 4.15.0 | Interprète les données provenant des sources Greenhouse, Lever, Workable et Built In NYC. |
| `pyyaml` | 6.0.3 | Lit et écrit les profils des candidats. |
| `questionary` | 2.1.1 | Gère les questions de l’assistant interactif. |
| `prompt-toolkit` | 3.0.53 | Gère l’entrée de texte interactive du guide d’utilisation. |
| `python-jobspy` | 1.2.0 | Extrait des données de LinkedIn, Indeed, Glassdoor et ZipRecruiter sans utiliser de crédentiel API. |
| `pandas` | 2.2.3 | Structure les annonces et génère les fichiers CSV ainsi que les exportations prévues par JSON. |
| `mcp` | 1.30.0 | Exécute le serveur du Model Context Protocol. |
| `anyio` | 4.12.1 | Gère le transfert asynchrone de données via le protocole MCP. |
| `tzdata` | 2026.5 | Fournit la base de données nécessaire à IANA sur Windows ; par conséquent, `export.timezone` peut accepter des noms de fichiers tels que `America/New_York`. |

`requirements.txt` | Liste également un paquet optionnel. Commentez la ligne `docx2pdf` si Word doit générer le fichier PDF.

- | `docx2pdf` | Convertit DOCX en PDF via Microsoft Word sur Windows. Sweepy l’appelle automatiquement si Word est installé sur l’ordinateur.

:::note
`mcp` reste volontairement en version 1.x. Le SDK 2.x ne prend en charge que l'ère de protocole du 28 juillet 2026. Un client qui interroge `server/discover` puis se rabat sur la procédure d'établissement de connexion `initialize` obtient une erreur `-32022`. VS Code Copilot suit cette procédure de secours.
:::

:::tip
`pandas` | Le développement reste volontairement basé sur la version 2.x ; Pandas 3.x nécessite Python 3.11 ou une version ultérieure, tandis que les tests de continuité du développement (CI) utilisent encore Python 3.10.
:::

### Packages de développement (`requirements-dev.txt`)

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

## Exigences et versions Python prises en charge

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

## Structure du dépôt

```text title="Repository layout"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Deterministic ATS fetchers
engine/adapters/     Aggregator and optional engine adapters
data/sources/        Seed lists for each fetcher
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

Lorsque vous modifiez une spécification d’outil dans `server.py`, mettez à jour la référence de cet outil ([MCP tool reference](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-tool-reference.md)) dans le même commit.
