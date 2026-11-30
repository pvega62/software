# Exécuter Sweepy depuis un assistant intelligent avec MCP

> Connectez le serveur MCP intégré à Sweepy à Antigravity, Claude Desktop ou VS Code, puis lancez des analyses depuis une conversation.

Un assistant d’intelligence artificielle peut exécuter Sweepy à votre place. Vous décrivez le rôle que vous souhaitez qu’il joue, et l’assistant lance Sweepy à votre nom au lieu de vous demander de saisir des commandes dans la ligne de commande.

Cette connexion utilise le **Model Context Protocol (MCP)**. Le MCP est un langage commun qui relie un assistant IA aux outils installés sur votre ordinateur. Sweepy intègre un serveur MCP dans le fichier `server.py`. Il fonctionne via le transport `stdio` ; il communique donc localement avec votre client et n'ouvre pas de port réseau.

:::note
L’utilisation de MCP est optionnelle. Sweepy fonctionne entièrement à partir de commandes en ligne, sans l’aide d’aucun assistant intelligent. Le serveur ajoute une couche de conversation au-dessus du même moteur, ainsi que le jugement et l’intelligence du modèle aux opérations de notation et de filtrage déjà effectuées par Sweepy.
:::

## Avant de vous connecter

- Terminer l’[installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md) afin que Python et les dépendances de Sweepy soient installés. Les paquets `mcp` et `anyio` sont fournis avec `requirements.txt`.
- Notez le chemin absolu de `server.py`. Vous devez coller ce chemin dans la configuration de votre client.
- Redémarrez votre client d’intelligence artificielle après avoir modifié sa configuration MCP.

## Outils disponibles

Sweepy met treize outils à la disposition de votre assistant. Chacun d'entre eux renvoie une charge utile au format JSON et indique s'il s'agit d'une opération en lecture seule, destructive, idempotente ou à monde ouvert.

| Outil | Fonction : Construire, valider et enregistrer un profil à partir d’un CV ou d’un résumé au format PDF. |
| :--- | :--- |
| `create_profile` | Ajouter une URL de portefeuille, un fichier ou une liste d’éléments à un profil enregistré. |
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

La [référence à l’outil MCP](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-tool-reference.md) fournit plus de détails : elle énumère chaque paramètre, la valeur par défaut, le contenu à transmettre et des indications sur le comportement de l’outil.

## Choisissez les moteurs de recherche d’emploi

Si vous n'indiquez pas `sources_config`, `create_profile` active la fonctionnalité JobSpy intégrée et
Moteurs ATS. Il permet également d'utiliser des moteurs en option qui disposent d'une installation opérationnelle et
valeurs par défaut valides. L'outil renvoie `enabled_engines` et `engines_not_enabled`,
vous pourrez ainsi voir quels moteurs fonctionnent et lesquels doivent encore être configurés.

OpenRoles ne recherche que dans les listes d’entreprises que vous avez spécifiées. Ajoutez les noms abrégés des entreprises avant de lancer la recherche.
Vous devez l’activer. Apify peut entraîner des frais. Activez-le si vous le souhaitez.
Sweepy n’installe pas automatiquement les paquets optionnels. Vous n’avez donc pas besoin de les installer vous-même.
Sélectionnez les moteurs de recherche pour chaque requête. Ne choisissez-les explicitement que lorsque c’est nécessaire.
Paramètres de configuration, consentement pour l’utilisation d’un service payant, ou contraintes de recherche.

Entrez « `sources_config` » lorsque vous sélectionnez explicitement les moteurs de recherche. Sweepy conserve cette sélection et n’ajoute pas d’autres moteurs.
Ces paramètres permettent de choisir deux moteurs de recherche.

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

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

Un balayage en direct peut continuer à s'exécuter après l'expiration du délai d'attente du client. Lorsque `run_sweep` renvoie `sweep_status: "running"`, appelez `get_sweep_status` en lui passant l'`job_id` renvoyé jusqu'à ce qu'il indique `completed`. Poursuivez ensuite avec `get_jobs`.

:::tip
Un rapport fonctionnel ne nécessite pas obligatoirement l’utilisation d’un modèle linguistique préentraîné (LLM) : l’outil « `run_sweep` » génère seul le rapport sous forme de PDF à partir des informations déterministes fournies.
:::

Chaque élément du rapport affiche l’une des deux étiquettes de notation :

- `NN% KEYWORD OVERLAP` provient du moteur déterministe. Il compare le texte de votre CV avec chaque offre d’emploi.
- `NN% MATCH` provient de votre assistant. Il apparaît lorsque vous appelez `submit_judgments` avec une valeur de `match_pct`.

`get_jobs` retourne `resume_documents`, le texte analysé de chaque section de votre CV, affiché à côté des informations correspondantes. Votre assistant évalue ce texte selon la manière dont le système d’automatisation de recrutement (ATS) l’interprète, puis enregistre les éléments que le système d’analyse pourrait manquer dans `concerns`.

## Vérifier et compléter les résultats de l’analyse

Considérer chaque résultat de l’analyse comme un ensemble de données de départ, puis vérifier chaque correspondance avec les critères spécifiés dans l’annonce de poste.
Après l’exécution de `run_sweep`, examiner `skipped_sources` et signaler tout échec dans la récupération des informations.
Revoir les postes proposés avec `get_jobs`, puis comparer chaque offre avec vos préférences déclarées dans votre CV avant que votre assistant ne formule son jugement.
vos préférences exprimées avant que votre assistant ne rende un avis de LLM.

Si votre assistant dispose d'outils Web ou de recherche, demandez-lui de vérifier les offres d'emploi intéressantes sur
Le vérificateur d’URL de Sweepy conserve certains liens en tant qu’invalides si l’accès y est bloqué par l’hôte du site.
manquantes, ajouter les offres d'emploi vérifiées et non dupliquées via `import_jobs`, et inclure
Les rôles mentionnés dans le rapport, identifiés par `render_report`. Votre assistant ne doit pas les inventer.
Ne pas publier de postes ou ne pas compléter les détails des offres d’emploi par des suppositions.

Le vérificateur d’URL de Sweepy conserve certains URL comme non vérifiés lorsque l’hôte bloque l’accès.
limite le nombre de requêtes ou expire. Un code d'erreur 403 ou 429 ne signifie pas nécessairement que la publication a expiré. Vérifiez
Si votre assistant ne dispose pas d’outil de recherche, ou si les sources restent inaccessibles, considérez les résultats comme non vérifiés.
Evitez de répéter une recherche avec les mêmes paramètres après une erreur.
précisez que les résultats peuvent être incomplets. Évitez de répéter un balayage avec

## Vous pouvez ensuite effectuer des requêtes telles que

Ajoutez « Sweepy » au fichier de configuration MCP de votre client, nommé « `mcp_config.json` » ou « `claude_desktop_config.json` » selon le client.

paramètres inchangés après une erreur.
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

Remplacez `/path/to/sweepy` par le chemin absolu vers le dossier contenant Sweepy, puis redémarrez le client. Une fois l’enregistrement effectué, vous pourrez demander l’exécution de tâches similaires.

- Créer un profil sur Sweepy pour Alex en quête d’emplois de rédacteur technique à distance à New York. Le CV se trouve à `path/to/resume.pdf`.
- « Exécutez une recherche avec le profil “writer” et affichez les 5 résultats les plus pertinents. »
- « Regénérer le PDF à partir de la dernière analyse effectuée par Pedro_writer et l’enregistrer sur le Bureau. »
- « Convertir `path/to/notes.md` en PDF à côté du fichier d’origine. »

:::caution[Écrire en dehors du dossier Sweepy]
Par défaut, chaque outil de saisie reste dans le dossier « Sweepy ». Une tentative d’enregistrement sur le bureau échoue tant que la variable d’environnement `SWEEPY_ALLOW_EXTERNAL_WRITES` n’est pas définie comme `1`.
:::

## Connexion à VS Code

VS Code se connecte aux serveurs MCP sans extension supplémentaire :

1. Ouvrez la palette de commandes et exécutez la commande `MCP: Add Server`.
2. Sélectionnez **Commande (stdio)**, puis saisissez `python` comme commande. Ajoutez le chemin absolu vers `server.py` en tant qu'argument.
3. Nommez le serveur utilisé (`sweepy`), puis sélectionnez la destination de la configuration.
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

## Installez la compétence „/sweepy“

Sweepy propose une compétence (« skill ») dénommée `/sweepy` pour les outils en ligne de commande tels que Copilot CLI, Claude Code et Antigravity, qui permettent de lire ces compétences. Copiez le dossier contenant cette compétence dans le répertoire des compétences de votre outil.

```bash title="Terminal"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

Enregistrez le serveur MCP mentionné dans la section précédente, puis redémarrez votre outil. Les documents décrivent trois flux de travail principaux :

- **Lancez une nouvelle collecte** en appelant la fonction `create_profile`, puis `run_sweep`.
- **Voir les résultats d’une extraction de données** en appelant `get_results` pour les résultats principaux et les scripts d’exécution, ou `get_jobs` pour l’ensemble des informations disponibles.
- **Éxporter les résultats dans un fichier CSV** en appelant `export_report` avec `formats=["csv"]`.

Cette fonctionnalité prend également en charge les cas où des outils en ligne de commande ne disposent pas du support MCP.

```bash title="Terminal"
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
