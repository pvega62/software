# Référence sur l'outil Sweepy MCP

> Consultez les dix-huit outils Sweepy MCP, y compris tous les paramètres, valeurs par défaut, données de retour et conseils d'utilisation MCP.

Le serveur MCP présenté à la ligne `server.py` propose dix-huit outils. La page [Intégration MCP](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-integration.md) explique la procédure d’enregistrement ainsi que les workflows courants. Cette page liste toutes les fonctionnalités disponibles, ce qui vous permet de prévoir l’action effectuée par un assistant avant qu’il ne l’exécute.

## Contenu de la réponse

Chaque outil renvoie une chaîne JSON à l’intérieur d’un bloc de contenu texte. Les réponses positives commencent par `"status": "ok"`. Les réponses négatives commencent par `"status": "error"` et incluent une chaîne `message` qui explique la cause de l'échec. Un « sweep » ayant échoué renvoie également les chaînes `job_id` et `sweep_status: "failed"`.

Un assistant utilise une demande de type `tools/call` pour lancer un outil. Cet outil exécute une opération qui nécessite une attente prolongée et bloque l’interface utilisateur pendant son exécution.

```json title="Demande"
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "run_sweep",
    "arguments": {
      "profile_path": "profiles/alex_rivera_paralegal.yaml",
      "wait_seconds": 300
    }
  }
}
```

```json title="Réponse (tronquée)"
{
  "status": "ok",
  "sweep_status": "completed",
  "job_id": "b41e9c0d7a12",
  "discovered_count": 137,
  "new_count": 41,
  "previously_seen_count": 96,
  "active_count": 137,
  "top_match": {
    "title": "Senior Paralegal",
    "company": "Acme",
    "match_score": 92,
    "url": "https://example.com/jobs/4412"
  },
  "reports": {
    "pdf": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.pdf",
    "csv": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.csv"
  },
  "card_count": 24,
  "assessment_mode": "agent",
  "assessment_required": true,
  "elapsed_seconds": 214.6,
  "message": null
}
```

Le contenu complet du payload inclut également les éléments `top_roles`, `job_ids`, `skipped_sources` et `debug_log`.

## Outil API de recherche

### `site_search`

Exécute les commandes du profil au niveau du forum `site:` Recherche sur tous les serveurs ATS. C'est la solution idéale pour un balayage rapide : une annonce publiée sur un serveur de forum qui n'apparaît dans aucun annuaire est normalement invisible, mais une seule requête sur ce serveur permet de couvrir tous les locataires qui s'y trouvent.

| Paramètre | Type | Par défaut | Description |
|:----------|:-----|:--------|:------------|
| `titles` | chaîne de caractères | `""` | Titres séparés par des virgules. Si ce champ est vide, ce sont les titres du profil qui sont utilisés. |
| `location` | chaîne de caractères | `""` | Lieu à inclure dans la recherche. |
| `hosts` | chaîne de caractères | `""` | Hôtes séparés par des virgules : `greenhouse`, `lever`, `ashby`, `recruitee`, `personio`, `workday`, `rippling`. Vide-les toutes. |
| `limit` | entier | `50` | Nombre maximal de messages à afficher. |

Retours `postings`, `queries_spent`, `cache_hits`, `providers`, et `notes`. L'outil est en lecture seule : rien n'est enregistré dans la session tant que tu n'as pas transmis ce que tu as vérifié à `import_jobs`.

Il faut une clé de recherche dans le magasin de secrets du système d'exploitation, configurée via `Sweepy's Toolbox → Set up API search`. Sans ça, l'outil renvoie `configured: false` et indique la solution de secours au lieu de renvoyer une erreur, donc signale ça au lieu de le considérer comme une erreur. Sweepy stocke la clé avec DPAPI sous Windows, Keychain sous macOS et Secret Service sous Linux, et ne l'écrit jamais dans un profil. `SWEEPY_BRAVE_KEY`, `SWEEPY_TAVILY_KEY`, ou `SWEEPY_SEARXNG_URL` dans l'environnement ont la priorité sur le magasin.

L'outil appelle le fournisseur par les noms de profil, et `providers` Dans la réponse, on voit qui a répondu. Un SearXNG auto-hébergé n'a pas besoin de clé : le profil garde son URL de base, donc `configured` c'est vrai pour ce fournisseur quand il n'y a rien dans le magasin de secrets.

Rapport `queries_spent` Quand tu communiques le résultat : une clé Brave te donne droit à 20 $ de crédit mensuel, une clé Tavily à 1 000 crédits sans carte, et un SearXNG auto-hébergé te donne accès à des réponses gratuites.

## Conseils sur le comportement

Sweepy indique quatre annotations MCP pour chaque outil. Un hôte compatible lit ces informations avant d’appeler l’outil correspondant.

| Suggestion | Signification |
|:-----|:--------|
| `readOnlyHint` | L’appel ne persiste pas ; les modifications sont appliquées immédiatement. |
| `destructiveHint` | L’appel peut supprimer ou modifier des fichiers, des profils ou l’historique des communications. |
| `idempotentHint` | Répéter la même appel mène au même état final. |
| `openWorldHint` | L’appel dépasse les limites de l’ordinateur local. |

| Outil | Lecture seule | Destructif | Idempotent | Monde ouvert |
|:-----|:----------|:------------|:-----------|:-----------|
| `engine_catalog` | Oui | Non | Oui | Non |
| `configure_engines` | Non | Oui | Oui | Non |
| `create_profile` | Non | Oui | Oui | Non |
| `profile_interview_questions` | Oui | Non | Oui | Non |
| `create_profile_from_interview` | Non | Oui | Oui | Non |
| `set_portfolio` | Non | Oui | Oui | Non |
| `run_sweep` | Non | Oui | Non | Oui |
| `get_sweep_status` | Non | Non | Oui | Non |
| `get_jobs` | Non | Non | Oui | Non |
| `submit_judgments` | Non | Oui | Oui | Non |
| `import_jobs` | Non | Oui | Oui | Oui |
| `render_report` | Non | Oui | Oui | Non |
| `get_results` | Oui | Non | Oui | Non |
| `export_report` | Non | Oui | Oui | Non |
| `clear_history` | Non | Oui | Oui | Non |
| `convert_document` | Non | Oui | Oui | Non |
| `convert_docx` | Non | Oui | Oui | Non |

## Outils d’engine et d’interview

### `engine_catalog`

Rend compte des critères à prendre en compte pour choisir un engine et une plateforme d’interview. Cette fonction ne fait pas le choix elle-même.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `profile_path` | Chaîne de caractères | `null` | Profil enregistré ; cet élément détermine le pays et l’État qui définissent les plateformes nationales compatibles avec ce profil. |
| `location` | Chaîne de caractères | `null` | Endroit où le jugement doit être effectué avant l’existence d’un profil, par exemple `"Sydney, Australia"`. Prend le dessus sur l’emplacement d’un profil déjà enregistré. |
| `country` | string | `null` | Code ISO ou nom du pays, par exemple `"GB"`. Léger avantage sur `search.country`. |

Retourne : `engines` (listes des plateformes, fonctionnalités, état d’installation, erreurs de préparation), `locale_boards` (une ligne par plateforme nationale avec les informations `serves_country` et `serves_place`), `native_readers` (nombre de données disponibles pour le pays), `profile` lorsque vous fournissez un chemin d’accès), et `guidance`.
Chaque `locale_boards` row propose également `currency`, `market`, `search`, et `regions`, pour que tu puisses voir ce que couvre une carte avant de la choisir. `regions` Voilà comment un conseil provincial définit son champ d'action : `alberta` réponses uniquement pour `AB`, et `jobswa` uniquement pour `WA`. Le `site_search` Ce bloc indique si des identifiants de recherche sont configurés pour le fournisseur du profil, de quel fournisseur il s'agit, et la fréquence utilisée par le profil.

Appelé avant `configure_engines` ou `create_profile`. La fonction OpenRoles affiche les informations `seeded_boards` de manière optionnelle ; le profil ne les lit que si `sources.seed_lists.enabled` est vrai. Dans le cas contraire, l’utilisateur doit saisir les noms des entreprises concernées.

### `configure_engines`

Applique le choix d’engine et de plateforme à un profil enregistré. Les vérifications préalables des adaptateurs sont effectuées avant que Sweepy n’écrive le fichier.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `profile_path` | Chaîne de caractères | Obligatoire | Profil à modifier. |
| `engines` | tableau de chaînes de caractères | `null` | Identifiants des moteurs à activer. Remplace `sources.enabled` ; tout moteur omis sera désactivé. Laissez cette valeur non définie pour réutiliser la liste actuelle. |
| `boards` | Objet | `null` | Les choix effectués par moteur (per-engine), comme `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. Une liste de chaînes de caractères (`"engine:board"`) est également possible. |
| `locale_sites` | tableau de chaînes de caractères | `null` | Identifiants des comités nationaux à activer, tels que `["reed"]` ou `["ethical"]`. Chaque identifiant doit correspondre au pays du profil concerné. |
| `sources_config` | Objet | `null` | Paramètres supplémentaires `sources` à fusionner en premier ; par exemple, les informations `{"keyed_api": {"providers": ["adzuna"]}}`. |
| `dry_run` | booléen | `false` | Vérifie la validité du plan et en rapporte les résultats sans écrire le fichier. |

Retourne `profile_path`, `enabled_engines`, `boards_in_use`, `locale_boards`, `engines_not_enabled`, le bloc écrit `sources`, et `dry_run`.

### `profile_interview_questions`

Retourne les questions du guide, dans l’ordre, afin qu’un assistant puisse reproduire le même entretien en chat.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `profile_path` | Chaîne de caractères | `null` | Profil enregistré dont les réponses servent de référence pour toutes les valeurs par défaut. |

Les données `questions`, `id`, `label`, `writes_to`, `answer_type`, `hint`, `required`, `default` et `choices` sont retournées. Sweepy n’a besoin que des données `name`, `titles`, `location` et `resume_path`. La question optionnelle `zip` précise la zone en indiquant le code postal. La question `radius` calcule les distances à partir de ce code ou de la ville mentionnée dans `location`. L’opération de nettoyage (sweep) fonctionne uniquement avec la ville ; si le code postal se trouve hors des États-Unis, il est nécessaire d’utiliser la table correspondante au pays, créée avec `python tools/fetch_geo_data.py --postal <CC>`. En l’absence de cette table, le rayon de recherche est défini par la ville elle-même.

### `create_profile_from_interview`

Construit un profil à partir des réponses aux entretiens, classées par identifiant de question. Le fichier utilise la même structure que celle utilisée par l’assistant pour enregistrer les données.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `answers` | Objet | Obligatoire | Identifiant de la question à répondre, par exemple `{"name": "Alice", "titles": ["UX Writer"], "location": "New York, NY", "zip": "10032", "radius": "25 mi", "resume_path": "C:/cv/alice.pdf"}`. |
| `profile_path` | Chaîne de caractères | `null` | Profil enregistré à mettre à jour. Ses réponses complètent toutes les questions que l’appelant a omises. |
| `output_filename` | Chaîne de caractères | `null` | Chemin personnalisé. Par défaut, l’utilisateur est redirigé vers son profil enregistré ; pour un nouvel utilisateur, le chemin `profiles/{name}_{title}.yaml` est utilisé. |

Retourne `profile_path`, `enabled_engines`, `engines_not_enabled`, `resume_tracks`, les documents de CV ainsi que l’état du portefeuille professionnel.

## Outils de profilage et de nettoyage

### `create_profile`

Vérifie la compatibilité de chaque moteur activé, puis crée le fichier de profil YAML.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `name` | Chaîne de caractères | Obligatoire | Nom complet inscrit dans le profil. |
| `titles` | tableau de chaînes de caractères | Obligatoire | Titres de poste cibles, tels que `["Paralegal", "Legal Assistant"]`. |
| `location` | Chaîne de caractères | Obligatoire | Emplacement cible, par exemple `"New York, NY"`. |
| `resume_path` | Chaîne de caractères | Obligatoire | Chemin vers un fichier PDF ou un CV en format DOCX. |
| `resume_tracks` | Un tableau d’objets | `null` | Une entrée par piste de CV ; chaque entrée contient une description de la piste (`name`) et un CV optionnel (`path`). Sweepy évalue chaque publication en fonction de la piste vers laquelle elle est dirigée. |
| `portfolios` | Un tableau d’objets | `null` | Des entrées dans un portefeuille, chacune comprenant éventuellement une `track`, une `url` ou une `path`, ainsi qu’une liste optionnelle `pieces`. |
| `pieces_per_card` | Entier | `3` | Les éléments du portefeuille listés sur chaque carte (de 1 à 10). |
| `remote_only` | booléen | `false` | Restreint les résultats aux postes entièrement télétravaillables (à 100 %). |
| `include_hybrid` | booléen | `true` | Garde les rôles hybrides dans les résultats. |
| `min_salary` | Entier | `0` | Salaire de base annuel minimum. Zéro signifie qu’il n’y a pas de minimum. |
| `must_have_skills` | tableau de chaînes de caractères | `null` | Termes liés aux compétences qui améliorent la correspondance. |
| `synonyms` | Un ensemble d’ensembles | `null` | Des groupes de termes interchangeables, tels que `[["docs-as-code", "documentation as code"]]`. |
| `boards` | Objet | `null` | Sélections effectuées par chaque moteur (dans le format retourné par l’outil de sélection), par exemple `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. Une liste de chaînes de caractères de type `"engine:board"` est également acceptée. |
| `engines` | tableau de chaînes de caractères | `null` | Identifiants de moteur à activer, tels que `["jobspy", "ats", "keyed_api"]`. Remplace `sources.enabled`. |
| `locale_sites` | tableau de chaînes de caractères | `null` | Identifiants des comités nationaux à activer, tels que `["reed"]`. Chaque identifiant doit correspondre au pays du profil concerné. |
| `custom_platforms` | Un tableau d’objets | `null` | Des domaines supplémentaires, chacun contenant `name` et `domain`, comme par exemple `[{"name": "Dice", "domain": "dice.com"}]`. |
| `platforms` | Objet | `null` | Les commutateurs de plateforme ont été intégrés au bloc `platforms` du profil. |
| `sources_config` | Objet | `null` | La sélection du moteur a été intégrée dans le bloc `sources`. Chaque moteur est validé avant l’écriture des données. |
| `cache_config` | Objet | `null` | Paramètres de cache : `enabled` et `ttl_seconds`. |
| `orchestrator_config` | Objet | `null` | Paramètres de délai d’attente (timeout) et de disjoncteur. |
| `history_config` | Objet | `null` | Paramètres de configuration qui déterminent les annonces à ignorer lors du processus de balayage (cross-run settings). |
| `job_tracking` | booléen | `true` | Ajoutez les colonnes de suivi des emplois au fichier CSV et conservez les valeurs précédentes. |
| `export_formats` | tableau de chaînes de caractères | `["pdf", "csv", "json"]` | N'importe quelle combinaison de `pdf`, `csv` et `json`. |
| `output_dir` | Chaîne de caractères | `null` | Dossier contenant les fichiers liés à l’opération de nettoyage. La valeur par défaut est `results`. |
| `timezone` | Chaîne de caractères | `null` | Indique l’heure sous forme d’un nom ou d’un décalage temporel (type `±HH:MM`). La valeur par défaut correspond à l’heure de la zone horaire de l’ordinateur. |
| `report_config` | Objet | `null` | `style`, `cards_per_page`, `max_cards` et `max_postings`. « `0` pour `max_cards` » signifie « illimité ». |
| `assessment` | Chaîne de caractères | `"agent"` | Porte de contrôle des rapports. La case `agent` bloque la publication d’un rapport tant que au moins une carte contient une correspondance de mots-clés. La case `keyword` autorise la publication de rapports contenant uniquement des mots-clés. |
| `output_filename` | chaîne de caractères | `null` | Chemin personnalisé. La valeur par défaut est `profiles/{name}_{title}.yaml`. Sweepy convertit en minuscules les deux parties du chemin et remplace chaque caractère non alphanumérique par `_`. |

`orchestrator_config` prend l’objet `timeout_per_source_seconds` ainsi que les objets `circuit_breaker` et `failure_threshold`, et les combine avec `cooldown_seconds`.

`history_config` prend en entrée `enabled`, `retention_days`, `match` et `path`. La valeur par défaut pour `retention_days` est `4` ; `match` accepte les valeurs `url` ou `url+role` ; la valeur par défaut pour `path` est `~/.sweepy/history.db`.

`portfolios` accepte un URL en ligne, un fichier PDF local, du texte, un fichier au format Markdown, ou une liste d’éléments. Nommez un dossier `track` pour conserver un portefeuille distinct par projet, puis transmettez les éléments sélectionnés à `submit_judgments` sous la forme spécifiée par `portfolio_highlight`. Utilisez [`set_portfolio`](#set_portfolio) pour modifier le portefeuille d’un profil déjà existant.

Retourne `profile_path`, `enabled_engines`, `engines_not_enabled`, ainsi que `resume_documents` pour le nouveau profil. Chaque entrée de CV indique son `path` et les trajectoires qui l’utilisent, sans le texte analysé.

### `set_portfolio` \{#set_portfolio\}

Ajoute ou remplace les portefeuilles soumis par un profil enregistré. Appelé après que l’utilisateur a sélectionné un portefeuille.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `profile_path` | Chaîne de caractères | Obligatoire | Chemin vers un fichier de profil existant YAML. |
| `portfolios` | Ensemble d’objets | `null` | Entrées à ajouter. Une entrée sans `track` s’applique à toutes les pistes. Transmettez une liste vide avec `replace` pour supprimer tous les portefeuilles. |
| `replace` | booléen | `false` | Efface les portefeuilles enregistrés avant d’y ajouter ces nouveaux portefeuilles. `false` conserve les entrées déjà enregistrées pour chaque piste ; les nouvelles entrées n’y sont pas répertoriées. |
| `pieces_per_card` | Entier | `3` | Les éléments du portefeuille affichés par carte (de 1 à 10). Laissez cette valeur non définie pour conserver la valeur enregistrée. |

Il est possible de passer par les valeurs `portfolios`, `pieces_per_card`, ou les deux. Une entrée peut inclure éventuellement une liste `track`, une liste `url` ou une liste `path`, ainsi qu’une liste `pieces` contenant des éléments de type `{title, url, tags}`.

Retourne les valeurs `profile_path`, `resume_tracks`, `portfolio_configured`, `portfolio_sources`, `portfolio_pieces_per_card` et `portfolio_guidance`. Lorsque le profil ne possède pas de portefeuille, la valeur `portfolio_guidance` indique ce qu’il faut demander à l’utilisateur.

### `run_sweep`

Démarre le pipeline en cinq étapes et retourne des scores déterministes basés sur les chevauchements de mots-clés. Il n’invoque pas l’intelligence artificielle pour effectuer de jugement.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `profile_path` | Chaîne de caractères | `null` | Chemin vers le profil YAML. Lorsque cette information est omise, Sweepy utilise le dernier profil enregistré, puis le profil le plus récent présent dans la liste `profiles/`, et enfin le premier profil conventionnel sur le disque : `profiles/custom_profile.yaml`, `profiles/paralegal_nyc.yaml` ou `config.sample.yaml`. |
| `deduplicate` | booléen | `true` | Fusionne les URL répétées ainsi que les annonces correspondantes provenant de différents forums pour cette session. |
| `include_seen` | booléen | `false` | Affiche les annonces issues des précédentes analyses et met à jour leur historique. |
| `include_dead` | booléen | `false` | Vérifie à nouveau les annonces considérées comme “mortes” au cours de la dernière journée. |
| `wait_seconds` | Entier | `45` | Délai d’attente le plus long avant que l’appel ne retourne des informations sur son avancement. La valeur est limitée à la plage de 0 à 600. |
| `timestamp` | Chaîne de caractères | `null` | L’heure locale de l’utilisateur pour les noms des fichiers de rapport, selon le format `YYYY-MM-DD-HHMMSS` ou ISO 8601. L’assistant utilise l’heure déjà connue à partir de la conversation pour étiqueter chaque rapport avec l’heure de l’utilisateur, et non celle du serveur. |

Une opération de nettoyage en temps réel dure souvent plus longtemps que le délai d’attente défini par le client. Le pipeline gère cette différence en s’exécutant sur un thread en arrière-plan. Une appel qui retourne la valeur `sweep_status: "running"` contient également la valeur `job_id` ; transmettez cette identité à la fonction `get_sweep_status` jusqu’à ce que l’état de l’opération soit mis à jour (indiqué par la valeur `completed`).

Une seconde appel avec le même profil et les mêmes paramètres s’ajoute à la tâche en cours plutôt que de lancer une nouvelle tâche. Le processus serveur doit rester en marche. Les identifiants des tâches de nettoyage sont stockés en mémoire en temps réel ; un redémarrage les efface.

Retourne l’un des trois types de données (payloads).

- Lancement : `sweep_status`, `job_id`, `progress` avec `step`, `total` et `label`, ainsi que `elapsed_seconds`, `debug_log` et `message`.
- Achèvés : `sweep_status`, `job_id`, `discovered_count`, `new_count`, `previously_seen_count`, `active_count`, `top_match`, `top_roles`, `reports`, `job_ids`, `card_count`, `assessed_count`, `assessment_mode`, `assessment_required`, `skipped_sources`, `elapsed_seconds`, `debug_log` et `message`. La ligne `top_roles` contient les cinq premiers rôles.
- Échec : `status: "error"`, `message`, `job_id` et `sweep_status: "failed"`.

Si le chemin du profil est manquant ou illisible, la tâche ne peut pas commencer. Cette erreur n’est pas marquée par le symbole `job_id`.

Lorsque chaque publication découverte est une répétition, `previously_seen_count` affiche le total et `active_count` affiche zéro. Appelez `run_sweep` avec `include_seen` réglé sur `true` pour les examiner.

Une opération de nettoyage („sweep“) effectuée par un outil MCP écrit les mêmes noms d’artefacts que ceux spécifiés sur la ligne de commande, et ajoute un marqueur `mcp`, comme dans les fichiers `results/alex_rivera_paralegal_mcp_2026-10-27-223115.pdf`, `.csv` et `.json` correspondants. Une interface en ligne de commande (CLI) ou un assistant („wizard“) écrit le nom des artefacts sans ce marqueur, afin que le dossier indique clairement le chemin qui a généré chaque rapport. Le paramètre `timestamp` est utilisé pour marquer les fichiers avec la date et l’heure de l’utilisateur. Sans ce paramètre, l’outil Sweepy récupère l’heure à partir des informations du profil de l’utilisateur (définies par le marqueur `export.timezone`).

Le guide d’utilisation, l’interface en ligne de commande (CLI) et `run_sweep` appellent tous `run_sweep_pipeline`, ce qui leur permet d’écrire dans les mêmes fichiers à partir d’une même liste triée. Le fichier PDF s’arrête à la ligne `report_limit` et indique le nombre total de postes disponibles sur la première page. Les fichiers CSV et JSON conservent chaque poste dans le même ordre. Même en l’absence de correspondance, chaque format demandé est généré.

### `get_sweep_status`

Attente le résultat d’une opération démarrée par le code `run_sweep` et rapporte son état d’avancement.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `job_id` | Chaîne de caractères | `null` | Identifiant de la tâche provenant de `run_sweep`. La valeur par défaut est celle de la dernière tâche effectuée. |
| `wait_seconds` | Entier | `45` | Délai d’attente le plus long avant que l’appel ne retourne des informations sur son avancement. La valeur est limitée à la plage de 0 à 600. |

Chaque réponse reprend les champs du résultat `run_sweep` correspondant. Si `job_id` manque ou n’est pas reconnu, l’outil signale une erreur et indique `run_sweep`.

Une opération de nettoyage terminée charge également ses données dans la session en cours ; par conséquent, les éléments `get_jobs`, `submit_judgments` et `render_report` s’exécutent lorsque l’état est indiqué comme `completed`.

### `get_jobs`

Retourne les enregistrements de cartes stockés dans la session actuelle, classés par chevauchement de mots-clés ou score de correspondance des demandes soumises.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `profile_stem` | Chaîne de caractères | `null` | Identifiant de profil utilisé pour charger une session enregistrée, tel que `alex_rivera_paralegal`. |
| `results_dir` | Chaîne de caractères | `"results"` | Fichier qui contient `report_session.json`. |
| `limit` | Entier | `null` | Nombre de cartes à retourner. Omettre cette valeur pour retourner toutes les cartes. Sweepy impose un minimum d’une carte à afficher. |
| `needs_description` | boolean | `null` | `true` ne retourne que les cartes qui ne contiennent aucun texte (aucun « corps de publication »). `false` ne retourne que les cartes qui contiennent un texte (un « corps de publication »). |

Les valeurs `count`, `session_count`, `needs_description_count` et `jobs` ainsi que les documents de résumé du profil actif sont retournés. Pendant l’exécution d’une opération de balayage (sweep), le contenu transmis ajoute les valeurs `sweep_status`, `running_job_id`, `progress` et `message`, qui indiquent que ces cartes existaient déjà avant cette opération de balayage.
Une carte dont le prix est indiqué dans une devise autre que celle du profil comporte également `converted_currency`, `converted_min_amount`, `converted_max_amount`, `converted_period`, `fx_rate`, `fx_as_of`, et `converted_comp`. `min_amount`, `max_amount`, et `currency` restent exactement comme ils ont été affichés, donc la valeur convertie est un calque d'affichage et jamais un filtre.

#### Documents de résumé

`resume_documents` liste une seule entrée pour chaque fichier de CV. Chaque entrée indique : `path`, le nombre de programmes qui utilisent ce fichier ; `tracks`, les informations contenues dans ce fichier ; et `text`, le contenu du document analysé. Les traçables (tracks) qui partagent un même fichier ne sont représentés qu’une seule fois, afin que Sweepy ne répète jamais le même texte. Le contenu du fichier transmis (payload) contient également des informations supplémentaires : `resume_default_path`, `resume_configured` et `resume_guidance`.

Votre assistant évalue ce texte. Le profil utilise `must_have_skills` et `synonyms` uniquement pour la comparaison déterministe des mots-clés. Les utiliser pour noter le CV reviendrait à évaluer le YAML plutôt que la personne candidate.

L’assistant lit le CV comme le ferait une personne chargée du recrutement. Il évalue les compétences transférables, le périmètre, l’ancienneté, le domaine, les outils et les résultats associés à chaque puce. Il note ensuite le CV selon la façon dont le système de suivi des candidatures (ATS) interprète le texte de l’offre :

- Un terme présent dans une section standard `Experience` ou `Skills` est considéré comme une preuve.
- Le même terme à l’intérieur d’une table, d’un en-tête, d’un pied de page, d’une image ou d’une barre latérale à deux colonnes ne doit jamais être destiné à être lu directement par une personne ; par conséquent, il a moins d’importance.
- L’assistant indique la famille du système de recrutement (ATS) lorsque le lien d’application s’affiche, par exemple Workday, Greenhouse, Lever, Ashby, iCIMS, Taleo, Workable ou SmartRecruiters.
- Tout ce que le parseur omettrait d’interpréter est indiqué sous `concerns` sur cette carte.

Un fichier manquant ou illisible retourne la valeur `text` et aucun message d’erreur. Le chemin du fichier est tout de même affiché, permettant ainsi à l’assistant de signaler le problème.

### `submit_judgments`

Intégrez l’évaluation d’un assistant dans une seule carte ou dans un lot complet de cartes. Seuls les champs non nuls sont modifiés.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `job_id` | Chaîne de caractères | `null` | Identifiant de la carte stable provenant de `run_sweep` ou `get_jobs`. Obligatoire sauf si vous spécifiez `judgments`. |
| `match_pct` | Entier | `null` | Pourcentage de correspondance allant de 0 à 100. Lisez d’abord la valeur de `resume_documents`, puis évaluez le fichier analysé selon la méthode utilisée par le système ATS du poste. La fourniture de cette valeur modifie l’étiquette affichée sur la carte pour la mettre en valeur avec `MATCH`. |
| `resume_track` | Chaîne de caractères | `null` | Chemin du CV à afficher sur la carte. |
| `resume_color` | Chaîne de caractères | `null` | Couleur de l’ badge correspondant à cette piste. |
| `domain` | Chaîne de caractères | `null` | Domaine de rôle affiché sur la carte. |
| `summary` | Chaîne de caractères | `null` | Texte résumé de la carte. |
| `requirements` | Chaîne de caractères | `null` | Texte des exigences. |
| `alignment` | Chaîne de caractères | `null` | Il s’agit d’un élément qui permet de lier les preuves présentées dans le CV au poste pour lequel on postule. |
| `concerns` | Chaîne de caractères | `null` | Ce qui nuit au candidat : exigences non remplies, incompatibilités avec le domaine d’activité, attentes divergentes sur place, salaire inférieur au minimum prévu, ou des informations incompréhensibles pour les systèmes de traitement des données. |
| `has_extended_response` | booléen | `null` | Indique qu’un poste de travail nécessite des réponses écrites. |
| `app_format` | Chaîne de caractères | `null` | Format d’application, tel qu’un portail ou un e-mail. |
| `comp` | Chaîne de caractères | `null` | Ligne relative à la rémunération. |
| `benefits` | Chaîne de caractères | `null` | Ligne des avantages. |
| `page_theme` | Chaîne de caractères | `null` | Surcharge du thème des cartes. |
| `portfolio_fit` | Entier | `null` | Score du portefeuille allant de 0 à 100. La carte l'affiche sous la forme de `PORTFOLIO FIT`. |
| `portfolio_highlight` | Chaîne de caractères | `null` | Indique les éléments à envoyer avec cette application. Une carte sans cette information liste les éléments enregistrés dans le profil. |
| `description` | Chaîne de caractères | `null` | Contenu de la publication lu à partir de l’URL de la carte qui n’a pas pu être analysée par le système de traitement des données. |
| `judgments` | Tableau | `null` | Liste d’objets de jugement, chacun accompagné d’un champ supplémentaire (`job_id`). Ne le combinez pas avec `job_id`. |

Évaluez le document, pas le profil. La valeur « `get_jobs` » retourne le texte du CV après analyse ; les valeurs « `resume_documents` », « `must_have_skills` » et « `synonyms` » ne fournissent que les informations issues de la première étape d’analyse (déterministe). Enregistrez tout ce qui pourrait être perdu lors de l’analyse (par exemple, les compétences présentées dans un élément graphique situé sur le côté de l’écran), dans la variable « `concerns` ».

La fonction retourne la carte fusionnée sous la forme de `job`. Une commande en lot retourne les cartes `applied`, `jobs` et `rejected` ; la variable `rejected` contient les noms de toutes les entrées dont l’identifiant manque dans la session.

### `import_jobs`

Ajoute des rôles identifiés et vérifiés par des recherches indépendantes. Sweepy ne les confirme pas par défaut.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `jobs_json` | Chaîne de caractères | Obligatoire | JSON | Tableau de données contenant les informations sur les rôles.
| `validate` | Booleen | `false` | Vérifie chaque URL avant l’importation. |

Retourne les valeurs `imported` et `skipped`. Une réponse liée à une limite de fréquence d’utilisation ou à une protection anti-bot est considérée comme non vérifiée ; elle ne prouve donc pas que la publication en question est obsolète.

### `render_report`

Affiche les informations sur les rôles sous forme de fichiers PDF depuis la session en cours.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `profile_stem` | Chaîne de caractères | `null` | Identifiant du profil utilisé pour charger une session enregistrée. |
| `results_dir` | Chaîne de caractères | `"results"` | Dossier contenant le fichier de sortie par défaut et les sessions enregistrées. |
| `output_filename` | chaîne de caractères | `null` | Chemin vers le fichier PDF spécifique. Ce chemin doit se trouver à l’intérieur du espace de travail. Une valeur vide affiche `{profile_stem}_mcp_{YYYY-MM-DD-HHMMSS}.pdf` dans `results_dir`. Ce nom correspond aux noms des fichiers spécifiés dans la ligne de commande et inclut un marquage `mcp`. |
| `playbook` | Chaîne de caractères | `""` | Note stratégique en texte simple. Des échappes spectaculaires `&` ainsi que des parenthèses angulaires… et cela affiche `**bold**` en caractères gras. Les nouvelles lignes deviennent des sauts de ligne. La fonction « Sweepy » permet de sauvegarder le texte associé à une session ; une nouvelle appelée ultérieure utilisera alors automatiquement le texte déjà enregistré. Une valeur vide, ne contenant aucun texte enregistré, génère un playbook déterministe (c’est-à-dire un playbook dont les actions sont prédéfinies et invariables). |
| `timestamp` | Chaîne de caractères | `null` | L’heure locale de l’utilisateur pour le nom de fichier par défaut, selon la convention `YYYY-MM-DD-HHMMSS` ou le format ISO 8601. Cette valeur s’applique uniquement lorsque `output_filename` est vide. |

Retourne les valeurs `pdf_report`, `pages`, `card_count`, `pdf_cards`, `pdf_limit` et `playbook_saved`. La ligne `card_count` compte le nombre total de cartes présentes dans la session. La ligne `pdf_cards` dénombre le nombre de cartes imprimées depuis le fichier PDF, et la ligne `pdf_limit` rapporte les informations provenant du fichier `report_limit`.

Les profils sont par défaut désignés par `report.assessment: "agent"`, ce qui bloque l’affichage des informations tant qu’au moins une carte contient des mots-clés communs avec un autre profil. L’erreur indique les valeurs `unassessed_job_ids` et `unassessed_titles` afin que l’assistant sache comment procéder. Définissez `report.assessment: "keyword"` pour autoriser les rapports mixtes, ou `SWEEPY_REQUIRE_JUDGMENTS=1` pour appliquer cette règle à tous les profils, ou encore `export_report` pour appliquer cette règle à certains profils spécifiques.

## Outils de résultats et d’historique

### `get_results`

Lise les dernières données collectées depuis le disque. Les opérations de recherche et de calcul ne sont jamais réexécutées.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `profile_stem` | Chaîne de caractères | `null` | Identifiant du profil utilisé pour filtrer les fichiers de résultat. Omettre ce paramètre pour lire le fichier le plus récent. |
| `results_dir` | Chaîne de caractères | `"results"` | Dossier contenant les fichiers de résultat. |
| `limit` | Entier | `10` | Nombre de rôles à afficher. |

Retourne `result_file`, `pdf_report`, `csv_report`, `total_roles` et `top_roles`. Chaque rôle contient `title`, `company`, `location`, `match_score`, `match_kind`, `resume_track`, `domain`, `url` et `playbook`.

Les scores étiquetés « `KEYWORD OVERLAP` » correspondent à des valeurs déterministes obtenues lors de la première analyse. Utilisez les paramètres `get_jobs` et `submit_judgments` avant de présenter les résultats.

### `export_report`

Réconstruit les fichiers de rapport à partir d’une analyse préexistante (JSON).

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `json_source` | Chaîne de caractères | `null` | Chemin vers l’outil de nettoyage JSON. Il a la priorité sur `profile_stem`. |
| `profile_stem` | Chaîne de caractères | `null` | Identifiant de profil utilisé pour trouver le dernier élément correspondant. |
| `results_dir` | Chaîne de caractères | `"results"` | Dossier contenant les fichiers de résultat. |
| `formats` | tableau de chaînes de caractères | `["pdf"]` | Formats de sortie : `pdf`, `png`, `csv` ou `json`. |
| `candidate_name` | Chaîne de caractères | `"Job Seeker"` | Nom dans l’en-tête du PDF. |
| `output_dir` | Chaîne de caractères | `null` | Dossier de sortie. Par défaut, il s’agit du dossier contenant le fichier source JSON. |
| `job_tracking` | booléen | `null` | Ajoutez les colonnes de suivi des emplois à l’exportation CSV. Laissez-les non définies pour suivre la configuration du profil (`export.tracking`). |

Les valeurs `source_file`, `roles_exported`, `pdf_cards`, `pdf_limit`, `generated` et `errors` sont retournées. L’objet `generated` contient les valeurs `pdf`, `pdf_pages`, `png`, `csv`, `csv_rows` et `json` lorsque la demande inclut ces formats. La fonction `pdf_cards` compte le nombre de cartes imprimées dans le PDF, et `pdf_limit` renomme les fichiers générés à partir de `report_limit`. Une demande en format PNG affiche d’abord le contenu du PDF. La sortie de la fonction JSON est écrite dans le fichier `{stem}_export.json`, afin de ne pas écraser le fichier source qui l’a fourni. L’outil lit ensuite le contenu du fichier `profiles/<stem>.yaml`. Le PDF contient le même en-tête que celui du fichier source, ainsi que des informations relatives au portfolio et aux limites de pagination ; un fichier en format CSV conserve toutes les lignes du fichier source.

### `clear_history`

Oublie les annonces signalées, afin que la prochaine vérification puisse les signaler à nouveau.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `profile_path` | Chaîne de caractères | `null` | Chemin vers le profil YAML. |
| `profile_stem` | Chaîne de caractères | `null` | Identifiant de profil, par exemple `alex_rivera_paralegal`. |

Retourne les valeurs `scope`, `cleared` et `remaining`. Les historiques sont spécifiques à chaque profil. Ne pas utiliser d’argument après une opération de nettoyage (sweep) pour éviter de supprimer le profil concerné. Dans ce cas, l’état du profil est lu depuis le serveur en cours d’exécution ; il faut donc passer l’argument `profile_path` ou `profile_stem` lors du redémarrage.

## Outils de conversion de documents

### `convert_document`

Convertit les valeurs `.docx`, `.doc`, `.txt`, `.md` ou `.pdf` en PDF. Les fichiers sources au format PDF sont transmis tels quels. Les fichiers anciens au format `.doc` nécessitent l’utilisation de Microsoft Word.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `document_path` | Chaîne de caractères | Obligatoire | Chemin vers le fichier à convertir. |
| `pdf_path` | Chaîne de caractères | `null` | Chemin de sortie. Par défaut, il s’agit du dossier source. |

Retourne `pdf_path` et `source_path`.

### `convert_docx`

Convertit un CV représenté par le code DOCX en fichier PDF à l’aide des codes `python-docx` et `reportlab`. Si Microsoft Word est disponible, la conversion se fait automatiquement via la méthode `docx2pdf`.

| Paramètre          | Type            | Valeur par défaut    | Description                        |
|:----------|:-----|:--------|:------------|
| `docx_path`             | Chaîne de caractères    | Obligatoire     | Chemin vers le fichier `.docx`                   |
| `pdf_path` | Chaîne de caractères | `null` | Chemin de sortie. Par défaut, il s’agit du dossier DOCX. |

Retourne la valeur `pdf_path`.

## Écriture des chemins

Les outils utilisés pour effectuer la conversion stockent leur résultat dans le dossier Sweepy. Toute conversion effectuée hors de ce dossier échoue, sauf si le paramètre `SWEEPY_ALLOW_EXTERNAL_WRITES` est réglé sur `1`. Les chemins fournis peuvent être n’importe lesquels, tant que le processus peut les ouvrir.
