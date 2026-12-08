# Introduction

> Portefeuille de exemples de documentation logicielle rédigés en Markdown et MDX, comprenant des guides pour les développeurs, des références aux API écrites manuellement ainsi que de la documentation sur le produit Sweepy.

## Bienvenue dans mon portefeuille d’écriture technique

Ce portefeuille couvre des guides développeur, des références d’API et des études de cas répartis sur six projets. Chaque page dispose d’un fichier source Markdown ou MDX dans le dépôt pour comparer le rendu à la source.

## Navigation dans le portefeuille

Parcourez les exemples par type de document et domaine :

### Guides pour les développeurs et les systèmes
- [Installer et appliquer un thème à Google Chrome](/docs/google-chrome-theme-installation). Une étape par étape pour personnaliser votre navigateur, avec des onglets interactifs et un layout adaptatif.
- [Processus de travail entre Microsoft Word et GitHub Wiki avec Writage](/docs/word-github-wiki-writage). Un guide pour écrire du Markdown dans Word, puis mettre en ligne les modifications via GitHub Desktop.
- [Utiliser Postman pour se connecter à l’API de Stripe](/docs/stripe-api/using-postman). Un guide pour authentifier les utilisateurs et effectuer des demandes API avec Postman.
- [Créer un serveur de simulation (mock server) avec Postman](/docs/data-pipelines/creating-postman-mock-server). Un tutoriel pratique pour configurer des serveurs de simulation afin de tester des intégrations webhook et des schémas API.
- [L’application permet d’envoyer les journaux de trace des applications cloud dans un pipeline](/docs/data-pipelines/route-cloud-app-logs-guide). Une procédure opérationnelle pour l’ingestion et le filtrage des données de télémesure provenant des applications cloud.
- [Comment récupérer des données d’objet](/docs/typescript-tutorial/sui-data-fetcher). Un tutoriel expliquant comment effectuer des requêtes de lecture à l’aide du SDK Sui TypeScript.
- [Utilisation de l’opération d’écriture pour envoyer une transaction](/docs/typescript-tutorial/write-transaction-tutorial). Un guide pour les développeurs sur la signature et la diffusion de transactions programmables.

### Documentation sur Sweepy pour la recherche d’emploi
[Sweepy](https://github.com/pvega62/sweepy) interroge les systèmes de suivi des candidats et les sites d’offres d’emploi sur 79 plateformes réparties dans 42 pays, puis classe chaque offre par rapport à un CV. Ce projet Python open source comprend un ensemble de documentation de 16 pages. Cette documentation couvre l’installation, la configuration du profil, 23 secteurs d’activité et les exportations au format PDF ou CSV. Il décrit également un serveur MCP (Model Context Protocol) qui exécute des analyses à partir d’un assistant IA.

#### Débuter
- [Découvrez Sweepy](/docs/sweepy/intro). Explication de la fonctionnalité de Sweepy, des cinq étapes du processus de recherche et de la manière dont l’outil évalue les CV.
- [Installer Sweepy](/docs/sweepy/installation). Guide pas à pas pour installer Sweepy sur Windows, macOS et Linux, en utilisant Python et Git.
- [Configurer Sweepy](/docs/sweepy/setup). Création d’un profil de recherche à l’aide de l’assistant de configuration ou d’un fichier YAML.
- [Exécuter votre première recherche](/docs/sweepy/first-sweep). Guide pour effectuer votre première recherche, de la création du profil à la visualisation des résultats.

#### Lire les résultats
- [Comprendre vos résultats](/docs/sweepy/understanding-results). Explication de la structure des fichiers PDF, des pourcentages de correspondance, des indicateurs liés aux annonces d’emploi et des colonnes de suivi dans les fichiers CSV.
- [« Pouvons-nous faire confiance aux résultats fournis par Sweepy en dehors des États-Unis ? »](/docs/sweepy/locale-caveats) : Explique les paramètres du marché local et les limites de couverture qui restreignent une recherche à l’étranger.
- [Résumés et résultats de comparaison](/docs/category/resumes-and-match-scores) : Présente la mise en forme des résumés pour le logiciel de traitement, ainsi que le processus de calcul du pourcentage de correspondance entre les données du résumé et celles des offres d’emploi.
- [Comment Sweepy évalue un résumé](/docs/sweepy/guides/scoring-and-limits) : Explique le système de comparaison des mots utilisés dans le résumé et ce que le score obtenu ne peut pas mesurer.

#### Références et intégrations
- [Référence des commandes et des paramètres de configuration de Sweepy](/docs/category/command-and-configuration-reference) : Liste toutes les commandes disponibles, les paramètres de configuration, ainsi que les sources d’offres d’emploi prises en charge par le logiciel.
- [Secteurs professionnels](/docs/sweepy/reference/sectors) : Couvre les 23 fichiers sectoriels basés sur la classification SOC ainsi que les 190 requêtes et les 1 005 intitulés de poste qu’ils fournissent.
- [Intégration de Sweepy avec MCP](/docs/sweepy/reference/mcp-integration) : Permet de connecter le serveur intégré de Sweepy à des outils tels qu’Antigravity, Claude Desktop ou VS Code.
- [Référence des outils utilisés avec Sweepy MCP](/docs/sweepy/reference/mcp-tool-reference) : Documente les dix-sept outils compatibles, leurs paramètres et les données qu’ils retournent.

[L’index de la documentation de Sweepy](/docs/category/automated-job-search-with-sweepy) rassemble toutes les pages de documentation, y compris les instructions d’installation, des notes pour les développeurs, ainsi qu’un étude de cas sur l’expérience utilisateur.

### Références API
- [API de Stripe](/docs/category/stripe-api) : Documentation détaillée sur l’infrastructure de paiement ; une page pour chaque point de terminaison API, avec des sections distinctes sur les concepts et les démarrages rapides.
  - [APIs de gestion du solde](/docs/category/balance-apis)
  - [APIs relatives aux intentions de paiement](/docs/category/payment-intent-apis)
  - [APIs de remboursement](/docs/category/refund-apis)
- [API Blüdhaven Pets](/docs/platform-api/intro) : Gestion des animaux de compagnie d’entreprise, licences municipales et inventaire de vente au détail, documentée selon les spécifications d’un contrat OpenAPI 3.1.
  - [Référence interactive de l’API](/docs/platform-api/reference)
  - [Modèle de domaine](/docs/platform-api/domain-model)
  - [Authentification et autorisations](/docs/platform-api/authentication)
  - [Erreurs et détails des problèmes](/docs/platform-api/errors)
  - [Pagination](/docs/platform-api/pagination)
  - [Limites de fréquentation et mécanismes de redémarrage automatique](/docs/platform-api/rate-limits)
  - [Gestion des versions et politique de modification](/docs/platform-api/versioning)
  - [Webhooks et signatures](/docs/platform-api/webhooks)
  - [Demandes de test](/docs/platform-api/test-requests)
  - [Dépannage](/docs/platform-api/troubleshooting)
  - [Retention des animaux en attente d’adoption et gestion de la concurrence](/docs/platform-api/holds-and-concurrency)
  - [Frais et remboursements](/docs/platform-api/fees-and-refunds)
  - [Conformité et licences](/docs/platform-api/compliance-and-licensing)
- [API d’ingestion des logs de Datadog](/docs/data-pipelines/api-ingest-stream) : Référence pour l’envoi de données de télémesure par lots.
- Référence du SDK Sui TypeScript :
  - [`SuiClient.getObject`](/docs/typescript-tutorial/api-reference/api-get-object)
  - [`SuiClient.multiGetObjects`](/docs/typescript-tutorial/api-reference/api-get-multi-objects)
  - [`SuiClient.getOwnedObjects`](/docs/typescript-tutorial/api-reference/api-get-owned-objects)

### Documentation architecturale et conceptuelle
- [Flux d’événements et pipelines d’observabilité](/docs/stripe-api/intro) : Aperçu architectural du traitement des données en flux, de l’acheminement des requêtes et de la transformation des informations.
- [Concepts de l’API Stripe](/docs/category/concepts) : La manière dont l’argent s’écoule via Stripe, ainsi que le comportement commun de chaque point de terminaison (endpoint) : authentification, idempotence, erreurs, pagination, gestion des versions et mode de test.
- [Guide de démarrage rapide pour l’API Stripe](/docs/category/quickstart) : Des guides pas à pas qui permettent d’accepter des paiements par carte et d’exécuter l’ordre depuis un webhook vérifié.
- [Flux d’événements et pipelines d’observabilité](/docs/data-pipelines/concept-observability-pipelines) : Aperçu architectural du traitement des flux de données, de l’acheminement des données aux périphériques (edge routing) et de la transformation des données.
- [Observabilité parallèle pour le cloud et l’IA](/docs/data-pipelines/before-you-begin) : Guide architectural comparant les modèles de routage des journaux d’activité pour les systèmes d’entreprise.
- [Le SuiClient](/docs/typescript-tutorial/sui-client-concept) : Explication du fonctionnement des clients RPC distribués pour la gestion des requêtes d’état.

### Messages de commit et demandes de pull
- [Correction des problèmes liés aux transferts de données via le protocole protobuf pour les arrays organisés selon un ordre spécifique](/docs/cm-pr/numpy-f-ordered-arrays) : Message de commit et description de la demande de pull issues d’un exercice écrit, avec le patch fourni pour contextualiser les modifications.
- [Rendre ak.mean différentiable sous JAX](/docs/cm-pr/ak-mean-jax). Message de commit et description de la demande de retrait d'un exercice d'écriture à faire à la maison, avec le correctif fourni reproduit à titre de contexte.

### Cas d’étude
- [Conception d’Artie, un assistant de documentation basé sur l’IA](/docs/artie-case-study) : Étude d’ingénierie analysant les aspects liés à la conception des prompts, à la sécurité des modèles d’apprentissage automatique (LLM) et à l’architecture de récupération d’informations (RAG).
- [Quand 92 % signifie des choses différentes](/docs/sweepy/case-study) : Étude d’UX concernant l’utilisation des étiquettes de scores, des lignes d’état et des indications dans l’interface de terminal de Sweepy.

Pour consulter les sources Markdown brutes de ces documents, consultez le **[répertoire GitHub](https://github.com/pvega62/software/tree/main/docs/raw-md-files)**.

## Processus de création de documentation en tant que code
- Rédaction en Markdown et MDX à l’aide de VS Code et d’Antigravity.
- Vérification de la qualité du texte et de son style à l’aide de Vale.
- Internationalisation et traduction à l’aide de DeepL et Lara.
- Diagrammation de l’architecture du système à l’aide de Mermaid.
- Rédaction de la documentation produit pour un outil en ligne de commande et son serveur MCP à chaque version.
- Gestion du contrôle de version et révision collaborative du code avec Git et GitHub.
- Exploration et validation des API avec Postman et Swagger/OpenAPI.
- Édition des contrats OpenAPI 3.1 à l’aide de schémas partagés et de la technologie Scalar.
- Déploiement continu avec Docusaurus.

## Stack technique
- **Docusaurus**. Génère des sites statiques, des barres de navigation et des versions localisées.
- **VS Code** : C’est l’outil principal pour la rédaction de documents Markdown et MDX.
- **Postman**. Vérifie la validité des points de terminaison d’API et génère des exemples de demandes/réponses.
- **OpenAPI 3.1 et Scalar** : Définit le contrat de Blüdhaven Pets et le présente sous forme de référence interactive à trois panneaux.
- **Vale**. Vérifie la qualité de la prose technique pour respecter les directives de la documentation des développeurs de Google.
- **Git et GitHub**. Suivi des modifications effectuées sur les branches et déploiement du site.
- **Mermaid**. Affiche des diagrammes de flux et des schémas de pipelines de données.
- **Python et MCP**. Exécute l’engine Sweepy ainsi que le serveur d’outils qui le relie aux assistants intelligents.
- **DeepL et Lara**. Automatise la traduction de la documentation dans d’autres langues.

Chaque page dispose d’un fichier Markdown ou MDX dans le même répertoire. Comparez le résultat affiché avec le texte qui l’a généré.

> > Chaque exemple suit le même processus : recherche, rédaction, testation, révision et publication.
