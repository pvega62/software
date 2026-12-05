# Exécuter Sweepy depuis un assistant intelligent avec MCP

> Connectez le serveur MCP intégré de Sweepy à Antigravity, Claude Desktop ou VS Code et exécutez des recherches depuis une conversation.

Un assistant d’intelligence artificielle peut exécuter Sweepy à votre place. Vous décrivez le rôle que vous souhaitez qu’il joue, et l’assistant lance Sweepy à votre nom au lieu de vous demander de saisir des commandes dans la ligne de commande.

Cette connexion utilise le **Model Context Protocol (MCP)**. MCP est un langage commun qui relie un assistant IA aux outils installés sur votre ordinateur. Sweepy inclut un serveur MCP intégré dans `server.py`. Il fonctionne via le transport `stdio`, il communique donc localement avec votre client et n'ouvre pas de port réseau.

:::note
MCP est optionnel. Sweepy fonctionne pleinement à partir de commandes en terminal sans aucun assistant IA. Le serveur ajoute une couche conversationnelle par-dessus le même moteur. Il permet également à votre assistant d'évaluer chaque correspondance et d'enregistrer les raisons pour lesquelles le candidat convient.
:::

## Avant de vous connecter

- Terminer l’[installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md) afin que Python et les dépendances de Sweepy soient installés. Les paquets `mcp` et `anyio` sont fournis avec `requirements.txt`.
- Notez le chemin absolu de `server.py`. Vous devez coller ce chemin dans la configuration de votre client.
- Redémarrez votre client d’intelligence artificielle après avoir modifié sa configuration MCP.

## Outils disponibles

Sweepy expose dix-sept outils à votre assistant. Chacun renvoie un payload JSON. Chacun déclare quatre indications : en lecture seule, destructif, idempotent et monde ouvert.

| Outil | Fonction : Construire, valider et enregistrer un profil à partir d’un CV ou d’un résumé au format PDF. |
| :--- | :--- |
| `engine_catalog` | Signale chaque moteur, tableau et nombre de semences pour un lieu, ainsi que les tableaux nationaux qui le desservent. |
| `configure_engines` | Applique un choix de moteur et de tableau à un profil enregistré. |
| `create_profile` | Ajouter une URL de portefeuille, un fichier ou une liste d’éléments à un profil enregistré. |
| `profile_interview_questions` | Renvoie les questions du guide afin qu'un assistant puisse mener la même interview. |
| `create_profile_from_interview` | Construit un profil à partir des réponses à l'interview indexées par l'identifiant de la question. |
| `set_portfolio` | Exécuter en arrière-plan le processus en cinq étapes et stocker les résultats obtenus. |
| `run_sweep` | Attendre l’achèvement du processus et afficher son état d’avancement. |
| `get_sweep_status` | Retourner les résultats obtenus lors de la session actuelle, classés par score. |
| `get_jobs` | Remplacer les informations déterministes des résultats par les jugements de votre assistant. |
| `submit_judgments` | Ajouter les tâches vérifiées par votre assistant ailleurs dans le profil. |
| `import_jobs` | générer un fichier PDF contenant les résultats de la session actuelle. |
| `render_report` | Lire le dernier résultat obtenu depuis le disque. |
| `get_results` | Rétablir les fichiers PDF, PNG, CSV ou autres à partir des données existantes. |
| `export_report` | Effacer les informations rapportées pour un profil spécifique. |
| `clear_history` | Efface les publications signalées pour un profil donné. |
| `convert_document` | Convertit un document pris en charge en PDF. |
| `convert_docx` | Convertit un CV de type DOCX en PDF. |

Consultez la [référence des outils MCP](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-tool-reference.md). Elle liste tous les paramètres, valeurs par défaut, payloads et indications.

## Choisissez les moteurs de recherche d’emploi

L'assistant commence avec `engine_catalog`. Cet outil signale l'état d'installation, la disponibilité des identifiants, la couverture géographique, les nombres de semences pour le pays du profil, ainsi que les tableaux nationaux qui desservent le lieu. Il ne choisit pas. L'assistant pèse les éléments de preuve.

`configure_engines` écrit ensuite le choix dans un profil enregistré. Il prend en entrée `engines`, `boards` et `locale_sites`, et chaque adaptateur passe son contrôle préalable avant que le fichier ne soit modifié. Un `dry_run` signale le plan sans l'écrire.

Lorsque vous omettez `sources_config`, `create_profile` active les moteurs intégrés JobSpy et système de suivi des candidats (ATS), ainsi que les moteurs optionnels disposant d'une installation fonctionnelle et de valeurs par défaut valides. L'outil renvoie `enabled_engines` et `engines_not_enabled`, vous permettant ainsi de voir quels moteurs s'exécutent et lesquels nécessitent encore une configuration.

OpenRoles ne recherche que les boards d'entreprise que vous listezi. Lorsque vous n'en nommez aucune, `engine_catalog` rapporte le `seeded_boards` qu'il lirait. Sweepy n'installe pas automatiquement les paquets optionnels. Choisissez explicitement les moteurs uniquement lorsqu'un d'eux nécessite une configuration, un identifiant d'accès ou une contrainte de recherche.

Transmettez `sources_config` lorsque vous choisissez explicitement les moteurs. Sweepy conserve cette sélection au lieu d'ajouter d'autres moteurs. Ce JSON sélectionne deux moteurs :

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

## Exécuter une recherche en dehors des États-Unis

L'assistant transmet le lieu, et Sweepy en déduit le pays :

```json
{
  "name": "Alice Chen",
  "titles": ["Account Executive"],
  "location": "London, United Kingdom",
  "resume_path": "C:/cv/alice.pdf",
  "engines": ["jobspy", "ats", "keyed_api"],
  "locale_sites": ["reed"]
}
```

Le lieu définit trois règles :

- **Un board national doit le desservir.** `locale_sites` accepte `reed` pour la Grande-Bretagne et refuse `mcf` pour une recherche à Londres, car ce board dessert Singapour.
- **`search.country` prend le pas sur le lieu.** Un profil qui nomme `GB` conserve cette route même lorsque la chaîne de localisation est ambiguë.
- **La langue des titres suit le pays.** Une recherche dans un secteur espagnol envoie les titres en espagnol dans le budget du `max_locale_queries`.

Le parseur de rémunération et les filtres exclusivement en anglais limitent les recherches dans d'autres marchés. [Précautions relatives aux locales](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) énumèrent chaque différence.

## Modes d’utilisation : une seule utilisation ou mode hybride

Sweepy fonctionne selon deux modes : soit votre assistant configure et exécute tout seul le processus, soit il évalue chaque élément du rapport avant sa présentation.

**Mode une seule utilisation :** Votre assistant configure et lance l’ensemble du processus ; le moteur de recherche évalue les résultats en fonction de la correspondance des mots-clés de votre CV avec ceux des annonces.

```text
create_profile -> run_sweep -> get_results -> export_report (optional)
```

**Mode hybride :** Votre assistant examine chaque élément du rapport et formule son propre jugement avant sa visualisation.

```text
run_sweep -> get_jobs -> submit_judgments -> render_report
```

Un balayage en direct peut continuer après une expiration du délai d'attente du client. Lorsque `run_sweep` renvoie `sweep_status: "running"`, appelez `get_sweep_status` avec le `job_id` retourné jusqu'à ce qu'il rapporte `completed`. Puis continuez avec `get_jobs`.

:::tip
Vous n'avez pas besoin d'un grand modèle linguistique (LLM) pour obtenir un rapport fonctionnel. L'outil `run_sweep` seul génère le PDF complet des cartes à partir de champs déterministes, ce qui correspond à ce qu'un balayage en terminal produit.
:::

Chaque élément du rapport affiche l’une des deux étiquettes de notation :

- `NN% KEYWORD OVERLAP` provient du moteur déterministe. Il compare le texte de votre CV avec chaque offre d’emploi.
- `NN% MATCH` provient de votre assistant. Il apparaît lorsque vous appelez `submit_judgments` avec une valeur de `match_pct`.

`get_jobs` retourne `resume_documents`, le texte analysé de chaque section de votre CV, affiché à côté des informations correspondantes. Votre assistant évalue ce texte selon la manière dont le système d’automatisation de recrutement (ATS) l’interprète, puis enregistre les éléments que le système d’analyse pourrait manquer dans `concerns`.

## Vérifier et compléter les résultats de l’analyse

Traitez chaque résultat de balayage comme un ensemble de départ, puis vérifiez chaque correspondance par rapport à l'offre d'emploi. Après `run_sweep`, examinez `skipped_sources` et signalez les échecs de source. Examinez les postes avec `get_jobs`, puis comparez chaque offre d'emploi à votre CV et à vos préférences déclarées avant que votre assistant ne soumette un jugement basé sur un LLM.

Lorsque votre assistant dispose d'outils web ou de recherche, demandez-lui de vérifier les offres prometteuses sur les pages carrières des employeurs ou dans leur ATS. Il peut également rechercher des offres pertinentes que Sweepy a manquées. Ajoutez les annonces vérifiées et non dupliquées via `import_jobs`, puis incluez-les dans le rapport avec `render_report`. Votre assistant ne doit pas inventer d'annonces ni remplir les détails manquants d'un poste par des suppositions.

Le vérificateur d'URL de Sweepy conserve certaines URLs comme non vérifiées lorsque l'hôte bloque l'accès, limite le nombre de requêtes ou provoque une expiration du temps d'attente. Un 403 ou un 429 ne prouve pas qu'une annonce a expiré. Confirmez l'annonce sur une source d'employeur accessible lorsque cela est possible, ou traitez-la comme non vérifiée. Si votre assistant n'a pas d'outil de recherche, ou si les sources restent inaccessibles, indiquez que les résultats peuvent être incomplets. Évitez de répéter un balayage avec les mêmes paramètres après une erreur.

## Vous pouvez ensuite effectuer des requêtes telles que

Ajoutez « Sweepy » au fichier de configuration MCP de votre client, nommé « `mcp_config.json` » ou « `claude_desktop_config.json` » selon le client.

```json title="mcp_config.json"
{
  "mcpServers": {
    "sweepy": {
      "command": "python",
      "args": [
        "/path/to/sweepy/server.py"
      ]
    }
  }
}
```

Remplacez `/path/to/sweepy` par le chemin absolu vers votre dossier Sweepy, puis redémarrez le client. Une fois enregistré, vous pouvez demander du travail de la manière suivante :

- *"Créez un profil Sweepy pour Alex cherchant des postes de parajuriste et d'assistant juridique à New York. Le CV se trouve à `path/to/resume.pdf`."*
- *"Exécutez un balayage avec le profil de parajuriste et affichez les 5 meilleures correspondances."*
- *"Générez à nouveau le PDF issu du dernier balayage `alex_rivera_paralegal` et enregistrez une copie dans le dossier `results/`."*
- « Convertir `path/to/notes.md` en PDF à côté du fichier d’origine. »

:::caution[Écrire en dehors du dossier Sweepy]
Par défaut, chaque outil de saisie reste dans le dossier « Sweepy ». Une tentative d’enregistrement sur le bureau échoue tant que la variable d’environnement `SWEEPY_ALLOW_EXTERNAL_WRITES` n’est pas définie comme `1`.
:::

## Connexion à VS Code

VS Code se connecte aux serveurs MCP sans extension supplémentaire :

1. Ouvrez le menu Command Palette et exécutez `MCP: Add Server`.
2. Pour un fichier spécifique à un espace de travail, ajoutez `python` à votre projet. Le format VS Code utilise un objet de niveau supérieur nommé `server.py`.
3. Nommez le serveur `sweepy`, puis choisissez la destination de configuration.
4. Enregistrez le serveur MCP défini précédemment, puis redémarrez votre outil. Cette compétence gère trois flux de traitement principaux :

Pour un fichier dédié à un espace de travail (workspace), ajoutez `.vscode/mcp.json` à votre projet. Le format VS Code utilise un objet de niveau supérieur (`servers`).

```json title=".vscode/mcp.json"
{
  "servers": {
    "sweepy": {
      "type": "stdio",
      "command": "python",
      "args": [
        "/path/to/sweepy/server.py"
      ]
    }
  }
}
```

## Installez la compétence /sweepy

Sweepy propose une compétence (« skill ») dénommée `/sweepy` pour les outils en ligne de commande tels que Copilot CLI, Claude Code et Antigravity, qui permettent de lire ces compétences. Copiez le dossier contenant cette compétence dans le répertoire des compétences de votre outil.

```bash title="Terminal - terminal"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

Enregistrez le serveur MCP mentionné dans la section précédente, puis redémarrez votre outil. Les documents décrivent trois flux de travail principaux :

- Pour lancer une nouvelle opération de scraping, appelez d’abord `create_profile`, puis `run_sweep`.
- **Voir les résultats d’une extraction de données** en appelant `get_results` pour les résultats principaux et les scripts d’exécution, ou `get_jobs` pour l’ensemble des informations disponibles.
- **Éxporter les résultats dans un fichier CSV** en appelant `export_report` avec `formats=["csv"]`.

Cette fonctionnalité prend également en charge les cas où des outils en ligne de commande ne disposent pas du support MCP.

```bash title="Terminal - terminal"
sweepy --setup                         # interactive profile wizard
sweepy --profile profiles/your_profile.yaml
sweepy --docx resume.docx              # convert a DOCX resume to PDF
sweepy --convert notes.md              # convert any supported document to PDF
```

## Régler tout cela avec une seule commande

Copiez cette commande et collez-la dans n’importe quelle session en ligne de commande ou dans la conversation d’un environnement de développement intégré (IDE).

```text
Set up Sweepy on this machine. Complete these steps in order:

1. Clone or download the Sweepy repository.
2. Run `pip install -r requirements.txt` in the repository root.
3. Register `server.py` in the MCP configuration as a stdio server. Use the command `python` and args pointing at `server.py`.
4. Copy the `skills/sweepy` folder into the CLI's skills directory.
```

## Découvrez d’autres modèles de commandes

Le fichier [AGENTS.md](https://github.com/pvega62/sweepy/blob/main/AGENTS.md) du répertoire contient des informations sur l’ordre d’exécution des outils, des instructions détaillées pour chaque outil ainsi que des modèles de commandes. Lisez-le si vous souhaitez une automatisation plus avancée que celle proposée sur cette page.
