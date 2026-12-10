# Lancez Sweepy depuis un assistant IA avec MCP

> Connectez le serveur MCP intégré à Sweepy à Antigravity, Claude Desktop ou VS Code et lancez des « sweeps » à partir d'une conversation.

Un assistant d’intelligence artificielle peut exécuter Sweepy à votre place. Vous décrivez le rôle que vous souhaitez, et l’assistant lance Sweepy pour vous au lieu de vous demander de saisir des commandes dans le terminal.

Cette connexion utilise le **Model Context Protocol (MCP)**. Le MCP est un langage commun qui permet de relier un assistant d’intelligence artificielle aux outils installés sur votre ordinateur. Sweepy intègre un serveur MCP intégré (dénoté par `server.py`). Il fonctionne via le protocole de transport `stdio`, ce qui permet à l’assistant de communiquer localement avec vos applications sans ouvrir de port réseau.

:::note
L’utilisation de MCP est optionnelle. Sweepy fonctionne entièrement à partir de commandes en ligne, sans l’aide d’aucun assistant intelligent. Le serveur ajoute une couche de conversation sur le même moteur et permet également à votre assistant d’évaluer chaque candidat ainsi que d’enregistrer les raisons pour lesquelles celui-ci convient.
:::

## Avant de vous connecter

- Terminer l’[installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md) afin que Python et les dépendances de Sweepy soient installés. Les paquets `mcp` et `anyio` sont fournis avec `requirements.txt`.
- Notez le chemin absolu de `server.py`. Vous devez coller ce chemin dans la configuration de votre client.
- Redémarrez votre client d’intelligence artificielle après avoir modifié sa configuration MCP.

## Outils disponibles

Sweepy met à disposition dix-huit outils à votre assistant. Chacun d’eux retourne un contenu sous forme de données représentées par le symbole JSON. Chaque outil indique également quatre caractéristiques : lecture seule (read-only), modification possible (destructive), capacité à être exécuté plusieurs fois sans effet différent (idempotent) et compatibilité avec des environnements ouverts (open-world).

| Outil | Ce qu’il fait |
| :--- | :--- |
| `engine_catalog` | Affiche le nombre d’engins, de plateformes et de données pour chaque lieu, ainsi que les plateformes nationales qui les gèrent. |
| `configure_engines` | Applique le choix d'un moteur et d'une plateforme à un profil enregistré. |
| `create_profile` | Construit, valide et enregistre un profil provenant d’un fichier PDF ou d’un CV (YAML). |
| `profile_interview_questions` | Affiche les questions posées par l’assistant afin que celui-ci puisse mener le même entretien. |
| `create_profile_from_interview` | Construit un profil à partir des réponses aux entretiens, classées par identifiant de question. |
| `set_portfolio` | Permet d’ajouter un lien vers un portefeuille, un fichier ou une liste d’éléments à un profil enregistré. |
| `run_sweep` | Exécute la pipeline en cinq étapes en arrière-plan et stocke les informations correspondantes. |
| `get_sweep_status` | Attends une opération de balayage en cours et en rapporte l’avancement. |
| `get_jobs` | Affiche les cartes conservées dans la session actuelle, classées par score. |
| `submit_judgments` | Remplace les champs déterministes d’une carte par l’appréciation de votre assistant. |
| `import_jobs` | Affiche les offres d’emploi que votre assistant a vérifiées ailleurs. |
| `site_search` | Exécute la recherche `site:` sur les plateformes d’accueil des ATS et renvoie les offres qu’elle trouve. |
| `render_report` | Affiche les fichiers PDF liés à la session en cours. |
| `get_results` | Lise le résultat le plus récent de la vérification des données depuis le disque. |
| `export_report` | Réconstruit des fichiers PDF, PNG, CSV ou JSON à partir d’une analyse préexistante. |
| `clear_history` | Oublie les annonces signalées pour un profil. |
| `convert_document` | Convertit un document pris en charge en PDF. |
| `convert_docx` | Convertit un CV (résumé) en format PDF. |

Consultez la [référence de l’outil MCP](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-tool-reference.md). Elle liste tous les paramètres, leurs valeurs par défaut, le contenu des données transmises (payload) ainsi que des conseils d’utilisation.

## Choisissez des moteurs de recherche d'emploi

L'assistant démarre avec `engine_catalog`. Cet outil fournit des informations sur l'état de l'installation, la disponibilité des identifiants, la couverture géographique, le nombre de données de départ pour le pays du profil, ainsi que les sites d'offres d'emploi nationaux disponibles dans ce pays. Il n'effectue pas de sélection. L'assistant évalue les informations fournies.

`configure_engines` enregistre le choix effectué dans un profil déjà existant. Il récupère les valeurs `engines`, `boards` et `locale_sites`, et chaque adaptateur effectue sa vérification préalable avant que le fichier ne soit modifié. Une notification `dry_run` est affichée pour indiquer le plan d’action sans que le fichier ne soit réellement modifié.

Lorsque vous omettez `sources_config`, `create_profile` active le gestionnaire de demandes (JobSpy) ainsi que l’engine associé au système de recrutement (ATS – Application Tracking System), sans toutefois activer les listes de candidats fournies par l’employeur. Sweepy ajoute également des plateformes nationales adaptées au pays du profil du candidat. Il permet également d’activer des engines optionnels qui sont correctement installés et disposent de valeurs par défaut valables. L’outil affiche alors `enabled_engines` et `engines_not_enabled`, afin que vous puissiez voir quels engines sont en cours d’utilisation et lesquels nécessitent encore des paramétrages.

OpenRoles nécessite les noms d’entreprise. Définissez `sources.seed_lists.enabled: true` pour être inclus dans la liste des employeurs sélectionnés ; sinon, indiquez directement les noms des entreprises. `engine_catalog` affiche des informations optionnelles `seeded_boards`, mais Sweepy ne les lit pas à moins que vous n’ayez choisi cette option. Sweepy n’installe pas automatiquement les paquets optionnels. Sélectionnez explicitement les moteurs requis en cas de besoin de configuration, de données d’authentification ou de critères de recherche.

Entrez « `sources_config` » lorsque vous sélectionnez explicitement des moteurs. Sweepy conserve cette sélection et n’ajoute pas d’autres moteurs. L’entrée « JSON » sélectionne deux moteurs.

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

## Effectuer une recherche en dehors des États-Unis

L’assistant transmet l’information concernant le lieu, et Sweepy en déduit le pays correspondant.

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

Le lieu établit trois règles :

- Un conseil national doit en assurer la direction. `locale_sites` est accepté pour le cas de la Grande-Bretagne ; `reed` est également accepté, mais `mcf` est rejeté pour le cas d’une recherche à Londres, car ce conseil est en fait rattaché à Singapour.
- **`search.country` prend le pas sur les autres options.** Un profil qui spécifie `GB` conserve cette route, même lorsque la chaîne de localisation est ambiguë.
- **La langue des titres suit le pays.** Une recherche dans un secteur espagnol enverra les titres en espagnol à l’intérieur du budget indiqué par `max_locale_queries`.

Le logiciel de traitement des données salariales ainsi que les filtres exclusivement en anglais limitent les recherches dans d’autres marchés. Les [précautions relatives aux paramètres régionaux](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) détaillent toutes ces différences.

## Flux d’outils ponctuels et hybrides

Sweepy fonctionne selon deux modes d’opération. Choisissez celui qui correspond au degré de liberté que vous souhaitez donner à l’assistant pour prendre des décisions.

**Flux d’une seule fois.** Votre assistant configure et exécute tout, puis l’outil évalue chaque rôle en fonction du nombre de mots-clés communs dans les CV.

```text
create_profile -> run_sweep -> get_results -> export_report (optional)
```

**Flux hybride à état persistant.** Votre assistant examine chaque élément de la liste et formule son propre jugement avant que le rapport ne soit affiché.

```text
run_sweep -> get_jobs -> submit_judgments -> render_report
```

Une opération de balayage en temps réel peut continuer à s’exécuter même après une expiration du délai de réponse du client. Lorsque `run_sweep` retourne la valeur `sweep_status: "running"`, appelez `get_sweep_status` avec la valeur `job_id` obtenue, et poursuivez l’exécution jusqu’à ce que `completed` soit signalé. Ensuite, reprenez avec `get_jobs`.

:::tip
Vous n’avez pas besoin d’un grand modèle linguistique (LLM) pour rédiger un rapport fonctionnel. L’outil `run_sweep` suffit à générer les fichiers PDF contenant toutes les informations nécessaires, à partir de champs déterministes, ce qui correspond exactement aux résultats obtenus par une commande en ligne.
:::

Chaque carte affiche l’une des deux étiquettes de score suivantes :

- `NN% KEYWORD OVERLAP` provient du moteur déterministe. Il compare le texte de votre CV avec chaque offre d’emploi.
- `NN% MATCH` provient de votre assistant. Il apparaît lorsque vous appelez `submit_judgments` avec une valeur de `match_pct`.

`get_jobs` retourne `resume_documents`, le texte analysé de chaque section d’un CV, affiché à côté des informations correspondantes. Votre assistant évalue ce texte selon la manière dont le système de traitement des candidatures (ATS – Application Tracking System) l’interprète, puis enregistre les éléments que ce système pourrait manquer dans `concerns`.

## Vérifier et compléter les résultats de la vérification

Traitez chaque résultat de la vérification comme un ensemble de données de départ, puis vérifiez chaque correspondance par rapport à l’offre d’emploi en question. Après `run_sweep`, examinez les informations contenues dans `skipped_sources` et signalez les échecs liés aux sources des données. Revoyez les postes disponibles avec `get_jobs`, puis comparez chaque offre avec votre CV ainsi que vos préférences déclarées avant que votre assistant ne soumette son jugement basé sur l’outil LLM.

Lorsque votre assistant dispose d’outils web ou de recherche, demandez-lui de vérifier les postes d’emploi prometteurs sur les pages de carrière des employeurs ou dans leurs systèmes de gestion des candidatures (ATS – Application Tracking Systems). Il peut également rechercher des postes pertinents que Sweepy n’a pas détectés. Ajoutez ces annonces vérifiées et non dupliquées à l’aide de `import_jobs`, puis incluez-les dans le rapport avec `render_report`. Votre assistant ne doit pas inventer de postes d’emploi ni compléter les informations manquantes par des suppositions.

Le vérificateur d’URL de Sweepy conserve certains liens comme non vérifiés lorsque l’hôte bloque l’accès, que les demandes sont soumises à des limites de fréquence ou qu’elles expirent. Un code d’erreur 403 ou 429 ne prouve pas nécessairement que l’information est obsolète. Confirmez l’authenticité de l’annonce auprès d’une source fiable de l’employeur si possible ; sinon, considérez-la comme non vérifiée. Si votre assistant ne dispose pas d’outils de recherche ou si les sources restent inaccessibles, indiquez clairement que les résultats peuvent être incomplets. Évitez de répéter la vérification avec les mêmes paramètres après une erreur.

## Connexion à Antigravity ou Claude Desktop

Ajoutez « Sweepy » au fichier de configuration MCP de votre client, dont le nom est « `mcp_config.json` » ou « `claude_desktop_config.json` » selon le client.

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

Remplacez `/path/to/sweepy` par le chemin absolu de votre dossier Sweepy, puis redémarrez le client. Une fois inscrit, vous pourrez demander des tâches de la manière suivante :

- Créer un profil sur Sweepy pour Alex qui recherche des postes de paralégal et d’assistant juridique à New York. Le CV se trouve à `path/to/resume.pdf`.
- « Exécutez une recherche en utilisant le profil du parajuriste et affichez les 5 meilleurs résultats. »
- « Regénérer le PDF à partir de la dernière opération de collecte de données (indiquée par `alex_rivera_paralegal`) et en sauvegarder une copie dans le dossier `results/`. »
- « Convertir `path/to/notes.md` en PDF à côté du fichier d’origine. »

:::caution[Écriture en dehors du dossier Sweepy]
Par défaut, chaque outil d’écriture reste dans le dossier « Sweepy ». Une tentative d’enregistrement sur le Bureau échoue tant que la variable d’environnement `SWEEPY_ALLOW_EXTERNAL_WRITES` n’est pas définie comme `1`.
:::

## Connexion à VS Code

VS Code se connecte aux serveurs MCP sans aucune extension supplémentaire.

1. Ouvrez la palette de commandes et exécutez `MCP: Add Server`.
2. Choisissez **Command (stdio)**, puis saisissez `python` comme commande. Ajoutez le chemin absolu vers `server.py` en tant qu’argument.
3. Nommez le serveur `sweepy`, puis sélectionnez la destination de configuration.
4. Vérifiez que les outils Sweepy apparaissent dans le panneau de chat, puis appelez-les depuis là.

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

## Installez la compétence « /sweepy »

Sweepy propose une compétence (skill) dénommée `/sweepy` pour les outils en ligne de commande tels que Copilot CLI, Claude Code et Antigravity, qui permettent de gérer des informations relatives aux compétences des utilisateurs. Copiez le dossier fourni dans le répertoire des compétences (skills) de votre outil.

```bash title="Terminal"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

Enregistrez le serveur MCP décrit dans la section précédente, puis redémarquez votre outil. La documentation décrit trois flux de travail principaux :

- **Démarrez une nouvelle extraction de données** en appelant `create_profile`, puis `run_sweep`.
- **Affichez les résultats de l’ extraction** en appelant `get_results` pour les résultats principaux et les scripts d’extraction, ou `get_jobs` pour l’ensemble des informations.
- **Exportez les résultats dans un fichier CSV** en appelant `export_report` avec `formats=["csv"]`.

La documentation couvre également les cas où des outils en ligne de commande ne prennent pas en charge MCP :

```bash title="Terminal"
sweepy --setup                         # interactive profile wizard
sweepy --profile profiles/your_profile.yaml
sweepy --docx resume.docx              # convert a DOCX resume to PDF
sweepy --convert notes.md              # convert any supported document to PDF
```

## Configurez tout en utilisant une seule commande

Copiez cette commande et collez-la dans n’importe quelle session en ligne de commande ou dans une conversation d’IDE.

```text
Set up Sweepy on this machine. Complete these steps in order:

1. Clone or download the Sweepy repository.
2. Run `pip install -r requirements.txt` in the repository root.
3. Register `server.py` in the MCP configuration as a stdio server. Use the command `python` and args pointing at `server.py`.
4. Copy the `skills/sweepy` folder into the CLI's skills directory.
```

## Découvrez d’autres modèles de commandes

Le fichier [AGENTS.md](https://github.com/pvega62/sweepy/blob/main/AGENTS.md) du répertoire décrit l’ordre d’utilisation des outils, les instructions pour chaque outil et les modèles de commandes. Lisez-le si vous souhaitez une automatisation plus avancée que celle proposée sur cette page.
