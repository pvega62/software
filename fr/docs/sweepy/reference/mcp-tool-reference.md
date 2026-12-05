# Référence de l’outil Sweepy MCP

> Consultez les treize outils Sweepy MCP, y compris tous leurs paramètres, leurs valeurs par défaut, les données retournées par ces outils ainsi que des indications sur leur comportement.

Le serveur MCP (désigné par `server.py`) expose ces treize outils. La page [Intégration MCP](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-integration.md) explique la procédure d’enregistrement et les workflows courants. Cette page liste toutes les fonctionnalités des outils, ce qui vous permet de prévoir le résultat d’une appel avant que l’assistant ne l’exécute.

## Contenu de la réponse

Chaque outil renvoie une chaîne JSON dans un bloc de contenu texte. Les réponses réussies commencent par `"status": "ok"`. Les réponses en échec commencent par `"status": "error"` et incluent un `message` qui explique la cause. Un balayage en échec indique aussi `job_id` et `sweep_status: "failed"`.

Un assistant appelle un outil à l'aide d'une requête `tools/call`. Celle-ci lance un balayage impliquant une longue attente bloquante :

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

```json title="Réponse, tronquée"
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

Le contenu complet du payload indique également les valeurs `top_roles`, `job_ids`, `skipped_sources` et `debug_log`.

## Conseils sur le comportement

Sweepy définit quatre annotations MCP pour chaque outil. Un hôte compatible lit ces indications avant d’appeler l’outil.

| Indication | Signification |
|:-----|:--------|
| `readOnlyHint` | L’appel ne conserve pas les modifications apportées. |
| `destructiveHint` | Cette action peut supprimer ou modifier des fichiers, des profils, ainsi que l’historique des opérations effectuées. |
| `idempotentHint` | Répéter la même appel mène au même état final. |
| `openWorldHint` | L’appel dépasse les limites de la machine locale. |

| Outil | Lecture seule | Déstructif | Idempotent | Monde ouvert |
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

## Moteur et outils d'entretien

### `engine_catalog`

Rapporte les éléments justifiant le choix d'un moteur et d'un conseil. Il ne choisit pas.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | chaîne de caractères | `null` | Profil enregistré. Son lieu détermine le pays et l'État qui décident quels conseils nationaux peuvent le servir. |
| `location` | chaîne de caractères | `null` | Lieu servant de critère avant l'existence d'un profil, tel que `"Sydney, Australia"`. Prévaut sur la localisation d'un profil enregistré. |
| `country` | chaîne de caractères | `null` | Code ISO ou nom de pays, tel que `"GB"`. Prévaut sur `search.country`. |

Renvoie `engines` (conseils, capacités, état d'installation, erreurs de préflight), `locale_boards` (une ligne par conseil national avec `serves_country` et `serves_place`), `native_readers`, `profile` lorsque vous passez un chemin, et `guidance`.

Appelez-le avant `configure_engines` ou `create_profile`. OpenRoles rapporte `seeded_boards`, de sorte qu'un assistant n'a jamais à demander aux utilisateurs les identifiants courts des employeurs.

### `configure_engines`

Applique un choix d' moteur et de plateau à un profil enregistré. Les vérifications préalables des adaptateurs s'exécutent avant que Sweepy n'écrive le fichier.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | Obligatoire | Profil enregistré à modifier. |
| `engines` | string array | `null` | IDs d' moteurs à activer. Remplace `sources.enabled` ; tout moteur omis est désactivé. Laissez-le non défini pour réutiliser la liste actuelle. |
| `boards` | object | `null` | Sélections de plateau par moteur, telles que `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. Une liste de `"engine:board"` strings fonctionne également. |
| `locale_sites` | string array | `null` | IDs de plateaux nationaux à activer, tels que `["reed"]` ou `["ethical"]`. Chaque ID doit correspondre au pays du profil. |
| `sources_config` | object | `null` | Paramètres supplémentaires `sources` fusionnés en premier, tels que `{"keyed_api": {"providers": ["adzuna"]}}`. |
| `dry_run` | boolean | `false` | Valide le plan et le rapporte sans écrire le fichier. |

Renvoie `profile_path`, `enabled_engines`, `boards_in_use`, `locale_boards`, `engines_not_enabled`, le bloc `sources` écrit, et `dry_run`.

### `profile_interview_questions`

Renvoie les questions du guide pas à pas, dans l'ordre, afin qu'un assistant puisse exécuter la même interview dans le chat.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | Profil enregistré dont les réponses servent de base à tous les paramètres par défaut. |

Renvoie `questions`, chacun avec `id`, `label`, `writes_to`, `answer_type`, `hint`, `required`, `default` et `choices`. Sweepy nécessite uniquement `name`, `titles`, `location` et `resume_path`. La question optionnelle `zip` affine la zone avec un code postal. La question `radius` qui suit mesure à partir de ce code ou de la ville située dans `location`. Un balayage métro fonctionne avec la seule ville. Un code postal en dehors des États-Unis requiert sa table de pays, construite une fois avec `python tools/fetch_geo_data.py --postal <CC>`. En l'absence de cette table, le rayon passe par défaut à la ville.

### `create_profile_from_interview`

Construit un profil à partir des réponses aux entretiens indexées par l'identifiant de question. Le fichier utilise la même structure que celle sauvegardée par l'assistant.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `answers` | objet | Obligatoire | Identifiant de question à répondre, tel que `{"name": "Alice", "titles": ["UX Writer"], "location": "New York, NY", "zip": "10032", "radius": "25 mi", "resume_path": "C:/cv/alice.pdf"}`. |
| `profile_path` | chaîne de caractères | `null` | Profil sauvegardé à mettre à jour. Ses réponses complètent chaque question que l'appelant omet. |
| `output_filename` | chaîne de caractères | `null` | Chemin personnalisé YAML. Par défaut, il s'agit du profil sauvegardé, ou de `profiles/{name}_{title}.yaml` pour un nouveau profil. |

Renvoie `profile_path`, `enabled_engines`, `engines_not_enabled`, `resume_tracks`, les documents de CV et l'état du portefeuille.

## Outils de profilage et de diffusion des données

### `create_profile`

Vérifie chaque moteur activé, puis écrit le fichier de profil YAML.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `name` | Chaîne de caractères | Obligatoire | Nom complet à inclure dans le profil. |
| `titles` | tableau de chaînes de caractères | Obligatoire | Intitulés d'emplois cibles, tels que `["Paralegal", "Legal Assistant"]`. |
| `location` | Chaîne de caractères | Obligatoire | Lieu de travail cible, tels que `"New York, NY"`. |
| `resume_path` | Chaîne de caractères | Obligatoire | Chemin vers un CV en PDF ou un CV sous forme DOCX. |
| `resume_tracks` | Tableau d’objets | `null` | Une entrée pour chaque profil de candidat ; chaque profil contient une liste `name` et un CV optionnel `path`. Sweepy évalue chaque publication en fonction du profil auquel elle est destinée. |
| `portfolios` | Tableau d’objets | `null` | Entrées de portfolio ; chacune contient une liste `track`, une liste `url` ou `path`, ainsi qu’une liste `pieces` optionnelle. |
| `pieces_per_card` | Entier | `3` | Nombre d’éléments du portfolio affichés sur chaque carte (de 1 à 10). |
| `remote_only` | Booleen | `false` | Restreint les résultats aux postes entièrement télétravaillables. |
| `include_hybrid` | Booleen | `true` | Inclut les postes hybrides dans les résultats. |
| `min_salary` | Entier | `0` | Salaire de base annuel minimum. Zéro signifie qu’il n’y a pas de minimum. |
| `must_have_skills` | Tableau de chaînes de caractères | `null` | Termes de compétence qui améliorent la correspondance avec les critères de recherche. |
| `synonyms` | Tableau de tableaux | `null` | Groupes de termes interchangeables, tels que `[["docs-as-code", "documentation as code"]]`. |
| `boards` | objet | `null` | Sélections par moteur, au format retourné par le sélecteur de l'assistant, telles que `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. Une liste de `"engine:board"` chaînes de caractères fonctionne également. |
| `engines` | tableau de chaînes de caractères | `null` | Identifiants de moteurs à activer, tels que `["jobspy", "ats", "keyed_api"]`. Remplace `sources.enabled`. |
| `locale_sites` | tableau de chaînes de caractères | `null` | Identifiants de tableaux nationaux à activer, tels que `["reed"]`. Chaque identifiant doit correspondre au pays du profil. |
| `custom_platforms` | tableau d'objets | `null` | Domaines supplémentaires, chacun avec `name` et `domain`, tels que `[{"name": "Dice", "domain": "dice.com"}]`. |
| `platforms` | objet | `null` | Les commutateurs de plateforme sont fusionnés dans le bloc `platforms` du profil. |
| `sources_config` | Objet | `null` | La sélection de l’engine a été intégrée dans le bloc `sources`. Chaque engine est validée avant l’écriture des données. |
| `cache_config` | Objet | `null` | Paramètres de cache : `enabled` et `ttl_seconds`. |
| `orchestrator_config` | Objet | `null` | Paramètres de timeout et de disjoncteur de circuit. |
| `history_config` | Objet | `null` | Paramètres de contrôle qui déterminent les publications à ignorer lors du processus de nettoyage („sweep“). |
| `job_tracking` | booléen | `true` | Ajoute les colonnes de suivi des tâches au fichier CSV et conserve les valeurs précédentes. |
| `export_formats` | tableau de chaînes | `["pdf", "csv", "json"]` | N'importe quelle combinaison de `pdf`, `csv` et `json`. |
| `output_dir` | chaîne | `null` | Dossier pour les fichiers du balayage. Valeur par défaut : `results`. |
| `timezone` | chaîne | `null` | Horloge placée après les noms des rapports, sous forme de nom IANA ou d'offset `±HH:MM`. Valeur par défaut : la zone horaire de la machine. |
| `report_config` | objet | `null` | `style`, `cards_per_page`, `max_cards` et `max_postings`. `0` pour `max_cards` signifie illimité. |
| `assessment` | chaîne | `"agent"` | Porte de rapport. `agent` bloque un rapport tant qu'une carte présente seule une superposition de mots-clés. `keyword` autorise les rapports basés uniquement sur les mots-clés. |
| `output_filename` | chaîne de caractères | `null` | Chemin personnalisé pour le traitement des données. La valeur par défaut est `profiles/{name}_{title}.yaml` ; Sweepy convertit en minuscules les deux parties du chemin et remplace tous les caractères non alphanumériques par `_`. |

`orchestrator_config` Prend en entrée un objet `timeout_per_source_seconds` ainsi qu’un objet `circuit_breaker` contenant les paramètres `failure_threshold` et `cooldown_seconds`.

`history_config` prend en entrée `enabled`, `retention_days`, `match` et `path`. La valeur par défaut de `retention_days` est `4` ; `match` accepte les valeurs `url` ou `url+role` ; la valeur par défaut de `path` est `~/.sweepy/history.db`.

`portfolios` accepte un URL en ligne, un fichier PDF local, du texte, un fichier au format Markdown, ou une liste d’éléments à inclure dans le portfolio. Nommez un dossier (`track`) pour conserver un portfolio distinct par projet, puis transmettez les éléments sélectionnés à `submit_judgments` selon la méthode indiquée (`portfolio_highlight`). Utilisez [`set_portfolio`](#set_portfolio) pour modifier le portfolio d’un profil existant.

Retourne `profile_path`, `enabled_engines`, `engines_not_enabled`, ainsi que `resume_documents` pour le nouveau profil. Chaque entrée de CV indique son `path` et les pistes (tracks) qui l’utilisent, sans le texte analysé (parsed text).

### `set_portfolio` \{#set_portfolio\}

Paramètre Type Valeur par défaut Description

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | Chaîne de caractères | Obligatoire | Chemin vers un fichier de profil existant YAML. |
| `portfolios` | Une liste d’objets | `null` | Les éléments à ajouter. Un élément sans `track` s’applique à toutes les pistes. Transmettez une liste vide avec `replace` pour supprimer tous les portefeuilles. |
| `replace` | booléen | `false` | Efface les portefeuilles enregistrés avant d’ajouter les nouveaux éléments. | `false` Conserve les entrées déjà présentes pour chaque piste qui n’est pas mentionnée dans les nouvelles entrées.
| `pieces_per_card` | Entier | `3` | Les éléments du portefeuille sont listés par carte (de 1 à 10). Laissez cette valeur non définie pour conserver la valeur enregistrée. |

Retourne les valeurs `portfolios`, `pieces_per_card`, `track`, `url`, `path` et `pieces`. Si le profil n’a pas de portfolio, `{title, url, tags}` indique ce qu’il faut demander à l’utilisateur.

Retourne `profile_path`, `resume_tracks`, `portfolio_configured`, `portfolio_sources`, `portfolio_pieces_per_card` et `portfolio_guidance`. Lorsque le profil ne possède pas de portefeuille, `portfolio_guidance` indique ce qu’il faut demander à l’utilisateur.

### `run_sweep`

Chemin vers le profil à utiliser ; si omis, Sweepy utilise le dernier profil enregistré, puis le profil le plus récent, ou le premier profil disponible sur le disque.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | Chaîne de caractères | `null` | Chemin vers le profil YAML. Lorsque cette information est omise, Sweepy utilise le dernier profil enregistré, puis le profil le plus récent indiqué à `profiles/`, et enfin le premier profil conventionnel présent sur le disque (`profiles/custom_profile.yaml`, `profiles/paralegal_nyc.yaml` ou `config.sample.yaml`). |
| `deduplicate` | booléen | `true` | Fusionne les URL répétées ainsi que les publications correspondantes provenant de différents forums pour cette session. |
| `include_seen` | booléen | `false` | Affiche les publications issues des balayages précédents et actualise leur historique. |
| `include_dead` | booléen | `false` | Vérifie à nouveau les publications confirmées comme mortes au cours du dernier jour. |
| `wait_seconds` | Entier | `45` | Délai d’attente le plus long avant que la fonction ne retourne des informations sur son avancement. La valeur est limitée à la plage de 0 à 600. |
| `timestamp` | Chaîne de caractères | `null` | L’heure locale de l’utilisateur pour les noms des rapports, selon le format `YYYY-MM-DD-HHMMSS` ou ISO 8601. L’assistant utilise l’heure déjà connue à partir de la conversation pour étiqueter chaque rapport avec l’heure de l’utilisateur, et non celle du serveur. |

Une opération de nettoyage en temps réel dure souvent plus longtemps que le délai d’attente défini par le client. Le pipeline gère cette différence en s’exécutant sur un thread en arrière-plan. Une appel qui retourne la valeur `sweep_status: "running"` contient également la valeur `job_id` ; transmettez cette identité à la fonction `get_sweep_status` jusqu’à ce que l’état de l’opération soit mis à jour (indiqué par la valeur `completed`).

Une seconde appelation avec le même profil et les mêmes paramètres s’ajoute à la tâche en cours plutôt que de lancer une nouvelle tâche. Le processus serveur doit rester en marche. Les identifiants des tâches de nettoyage sont stockés en mémoire ; un redémarrage les efface.

La réponse contient l’un des trois types de données suivants :

- Lancement : `sweep_status`, `job_id`, `progress` avec `step`, `total` et `label`, ainsi que `elapsed_seconds`, `debug_log` et `message`.
- Achèvement des tâches : `sweep_status`, `job_id`, `discovered_count`, `new_count`, `previously_seen_count`, `active_count`, `top_match`, `top_roles`, `reports`, `job_ids`, `card_count`, `assessed_count`, `assessment_mode`, `assessment_required`, `skipped_sources`, `elapsed_seconds`, `debug_log` et `message`. La ligne `top_roles` contient les cinq premiers rôles.
- Échec : `status: "error"`, `message`, `job_id` et `sweep_status: "failed"`.

La fonction attend la fin de l’opération de nettoyage initiée par la valeur `job_id` et en rapporte l’avancement.

Lorsque chaque publication découverte est une répétition, `previously_seen_count` affiche le total et `active_count` affiche zéro. Appelez `run_sweep` avec `include_seen` réglé sur `true` pour les examiner.

Un balayage MCP écrit les mêmes noms d'artefacts que la ligne de commande et ajoute un marqueur `mcp`, comme dans `results/alex_rivera_paralegal_mcp_2026-10-27-223115.pdf` ainsi que dans ses fichiers `.csv` et `.json` correspondants. Une exécution en CLI ou via l'assistant écrit le nom sans le marqueur, afin que le dossier indique quel chemin a généré chaque rapport. Transmettez `timestamp` pour estampiller les fichiers avec la date et l'heure propres à l'utilisateur. Sans cela, Sweepy lit l'horloge depuis le `export.timezone` du profil.

L'assistant, la CLI et `run_sweep` appellent tous `run_sweep_pipeline`, de sorte qu'ils écrivent les mêmes fichiers à partir d'une même liste classée. Le PDF est plafonné à `report_limit` et indique le total complet à la première page. Le CSV et JSON conservent chaque rôle dans le même ordre. Un balayage sans correspondances écrit néanmoins chaque format demandé.

### `get_sweep_status`

Attente le résultat de la tâche déclenchée par `run_sweep` et en rapporte l’avancement.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `job_id` | Chaîne de caractères | `null` | Identifiant de la tâche provenant de `run_sweep`. La valeur par défaut est celle de la tâche la plus récente. |
| `wait_seconds` | Entier | `45` | Délai d’attente le plus long avant que la fonction ne retourne des informations sur son avancement. La valeur est limitée à la plage de 0 à 600. |

Chaque réponse contient les mêmes champs que le résultat correspondant (`run_sweep`). L’absence ou l’inconnu de certaines informations (`job_id`) provoque une erreur qui renvoie à la raison de l’échec (`run_sweep`).

Une opération de balayage terminée charge également ses données dans la session en cours ; par conséquent, les éléments `get_jobs`, `submit_judgments` et `render_report` fonctionnent dès que l’état est indiqué comme « `completed` ».

### `get_jobs`

Retourne les enregistrements de cartes conservés dans la session actuelle, classés par chevauchement des mots-clés ou score de correspondance des soumissions.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `profile_stem` | Chaîne de caractères | `null` | Identifiant de profil utilisé pour charger une session enregistrée, tel que `pedro_writer`. |
| `results_dir` | Chaîne de caractères | `"results"` | Fichier qui contient `report_session.json`. |
| `limit` | Entier | `null` | Nombre de cartes à retourner. Omettre cette valeur pour retourner toutes les cartes. Sweepy impose un minimum d’une carte à être retournée. |
| `needs_description` | boolean | `null` | `true` ne retourne que les cartes qui ne contiennent aucun corps de publication. `false` ne retourne que les cartes qui contiennent un corps de publication. |

Retourne les valeurs `count`, `session_count`, `needs_description_count`, `jobs`, ainsi que les documents de résumé (resume) du profil actif. Pendant l’exécution d’une opération de balayage (sweep), le contenu transmis inclut également les valeurs `sweep_status`, `running_job_id`, `progress` et `message`, qui indiquent que ces informations datent d’une opération de balayage antérieure.

#### Documents de résumé

`resume_documents` liste une entrée par fichier de CV. Chaque entrée indique `path`, les `tracks` qui utilisent ce fichier, et `text`, le document analysé. Les tracks qui partagent un fichier partagent une entrée, donc Sweepy ne répète jamais le texte. La charge utile indique aussi `resume_default_path`, `resume_configured` et `resume_guidance`.

Votre assistant évalue ce texte. Les informations contenues dans les sections `must_have_skills` et `synonyms` du profil servent uniquement à déterminer si le candidat répond aux critères requis. La note obtenue à partir de ces informations mesure la pertinence du profil, et non celle du candidat lui-même.

L’assistant lit le fichier exactement comme le ferait un recruteur : il prend en compte les compétences transférables, l’expérience, le domaine d’activité, les outils utilisés, ainsi que les résultats obtenus par le candidat. Ensuite, il attribue une note au fichier selon la manière dont le système de suivi des candidats (ATS – Applicant Tracking System) de l’entreprise l’interprète.

- Un terme présent dans une section standard `Experience` ou `Skills` est considéré comme une preuve.
- Le même terme situé à l’intérieur d’une table, d’un en-tête, d’un pied de page, d’une image ou d’une barre latérale à deux colonnes n’est pas pris en compte, car il est moins significatif.
- L'assistant indique la famille ATS lorsque le lien de candidature la révèle, par exemple Workday, Greenhouse, Lever, Ashby, iCIMS, Taleo, Workable ou SmartRecruiters.
- Tout ce que le parseur omettrait d’interpréter est indiqué dans `concerns` sur cette carte.

Un fichier manquant ou illisible renvoie la valeur `text` et aucun message d’erreur n’est affiché. Le chemin du fichier est tout de même affiché, permettant ainsi à l’assistant de signaler le problème.

### `submit_judgments`

Intégrez l’évaluation d’un assistant dans une seule carte ou dans un lot entier de cartes. Seuls les champs non nuls sont modifiés.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `job_id` | Chaîne de caractères | `null` | Identifiant de la carte stable provenant de `run_sweep` ou `get_jobs`. Obligatoire sauf si vous spécifiez `judgments`. |
| `match_pct` | Entier | `null` | Pourcentage de correspondance allant de 0 à 100. Lisez d’abord la valeur de `resume_documents`, puis évaluez le fichier analysé selon la méthode utilisée par ATS. La fourniture de cette valeur modifie l’étiquette de la carte pour la mettre en valeur avec `MATCH`. |
| `resume_track` | Chaîne de caractères | `null` | Piste de résumé à afficher sur la carte. |
| `resume_color` | Chaîne de caractères | `null` | Couleur de l’ badge associée à cette piste. |
| `domain` | Chaîne de caractères | `null` | Domaine de rôle affiché sur la carte. |
| `summary` | Chaîne de caractères | `null` | Texte résumant la carte. |
| `requirements` | Chaîne de caractères | `null` | Texte des exigences. |
| `alignment` | Chaine de caractères | `null` | Il s’agit d’un élément qui relie les preuves présentées dans le CV au poste pour lequel on postule. |
| `concerns` | Chaine de caractères | `null` | Ce qui nuit au candidat : exigences non remplies, lacunes dans l’expérience professionnelle, incompatibilité avec le domaine, attentes sur place, salaire inférieur au minimum prévu, ou des informations qui ne pourraient pas être traitées par les outils d’analyse (par exemple, du contenu non structuré). |
| `has_extended_response` | booléen | `null` | Marque un post qui nécessite des réponses écrites. |
| `app_format` | Chaîne de caractères | `null` | Format d’application, tel qu’un portail ou un e-mail. |
| `comp` | Chaîne de caractères | `null` | Ligne relative à la compensation. |
| `benefits` | Chaîne de caractères | `null` | Ligne des avantages. |
| `page_theme` | Chaîne de caractères | `null` | Surcharge du thème des cartes. |
| `portfolio_fit` | Entier | `null` | Score du portefeuille allant de 0 à 100. La carte l'affiche sous la forme de `PORTFOLIO FIT`. |
| `portfolio_highlight` | Chaîne de caractères | `null` | Nomme les éléments à envoyer avec cette application. Une carte sans nom affiche les éléments enregistrés dans le profil. |
| `description` | Chaîne de caractères | `null` | Contenu du corps de la publication, lu à partir de l’URL de la carte (qui n’a pas pu être analysée par Sweepy). |
| `judgments` | Tableau | `null` | Liste d’objets de jugement, chacun comprenant un champ `job_id` ainsi que d’autres champs supplémentaires. Ne les combinez pas avec `job_id`. |

Évaluez le document, pas le profil. `get_jobs` retourne le texte du CV analysé (parseé) dans `resume_documents`, tandis que `must_have_skills` et `synonyms` ne fournissent que les informations obtenues par une approche déterministe. Notez tout ce qu’un analyseur pourrait manquer de capturer, comme les compétences présentées dans un élément graphique de type sidebar (`concerns`).

La fonction retourne la carte fusionnée sous la forme de `job`. Une commande en lot retourne `applied`, `jobs` et `rejected` ; `rejected` désigne toute entrée dont l’identifiant (id) manque dans la session.

### `import_jobs`

Ajoutez les rôles identifiés par des recherches indépendantes et vérifiées. Sweepy ne les confirme pas par défaut.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `jobs_json` | Chaîne de caractères | Obligatoire | Tableau contenant les enregistrements des cartes à analyser. |
| `validate` | booléen | `false` | Exécute chaque URL via le vérificateur de liens avant l’importation. |

Retournez les informations de `imported` et `skipped`. Les réponses liées aux limites de fréquence d’utilisation ou aux protections anti-bot sont considérées comme non vérifiées.

### `render_report`

génère les cartes sous forme de fichiers PDF pour la session en cours.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `profile_stem` | Chaîne de caractères | `null` | Identifiant de profil utilisé pour charger une session enregistrée. |
| `results_dir` | Chaîne de caractères | `"results"` | Dossier contenant le résultat par défaut et la session enregistrée. |
| `output_filename` | Chaîne de caractères | `null` | Chemin vers le fichier PDF spécifique. Ce chemin doit se trouver à l’intérieur du espace de travail. Une valeur vide affiche « `{profile_stem}_mcp_{YYYY-MM-DD-HHMMSS}.pdf` » dans « `results_dir` ». Ce nom correspond aux noms des fichiers spécifiés dans la ligne de commande et inclut un marquage « `mcp` ». |
| `playbook` | Chaîne de caractères | `""` | Note de stratégie en texte brut. Les caractères « `&` » et les crochets angulaires sont rendus en gras (`**bold**`). Les sauts de ligne sont conservés lors de la conversion. La fonction « Sweepy » enregistre le texte avec la session ; une nouvelle invocation reutilise donc automatiquement le texte déjà sauvegardé. Une valeur vide entraîne la création d’un playbook prédéfini (déterministe). |
| `timestamp` | Chaîne de caractères | `null` | L’heure locale de l’utilisateur pour le nom de fichier par défaut, selon la convention `YYYY-MM-DD-HHMMSS` ou le format ISO 8601. Cette valeur s’applique uniquement lorsque `output_filename` est vide. |

Renvoie `pdf_report`, `pages`, `card_count`, `pdf_cards`, `pdf_limit` et `playbook_saved`. `card_count` compte chaque carte de la session. `pdf_cards` compte les cartes imprimées par le PDF, et `pdf_limit` rapporte le nombre de pages issues de `report_limit`.

Les profils sont par défaut définis comme `report.assessment: "agent"`, ce qui bloque l’affichage des informations tant qu’au moins une carte contient des mots-clés communs avec un autre profil. Les erreurs sont listées sous les codes `unassessed_job_ids` et `unassessed_titles` afin que l’assistant sache comment les gérer. Définissez `report.assessment: "keyword"` pour autoriser la présence de rapports mixtes, ou utilisez `SWEEPY_REQUIRE_JUDGMENTS=1` pour appliquer cette règle à tous les profils, ou encore `export_report` pour modifier d’autres paramètres associés.

## Outils de résultats et d’historique

### `get_results`

Lisez les dernières données collectées depuis le disque. Les analyses et les évaluations ne sont jamais réexécutées.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `profile_stem` | Chaîne de caractères | `null` | Identifiant de profil permettant de filtrer les fichiers de résultat. Omettre cet identifiant pour lire le fichier de résultat le plus récent. |
| `results_dir` | string | `"results"` | Répertoire contenant les fichiers de résultat. |
| `limit` | Entier | `10` | Nombre de postes de haut niveau à retourner. Limité à la plage de 1 à 100. |

La fonction retourne `result_file`, `pdf_report`, `csv_report`, `total_roles` et `top_roles`. Chaque rôle contient `title`, `company`, `location`, `match_score`, `match_kind`, `resume_track`, `domain`, `url` et `playbook`.

Les scores étiquetés `KEYWORD OVERLAP` sont des valeurs déterministes obtenues lors du premier examen des données. Utilisez `get_jobs` et `submit_judgments` avant de présenter ces résultats comme correspondances.

### `export_report`

Reconstruit les fichiers de rapport à partir d’une analyse préexistante (JSON).

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `json_source` | string | `null` | Chemin vers l’analyse (JSON). Prend la priorité sur `profile_stem`. |
| `profile_stem` | string | `null` | Identifiant de profil utilisé pour trouver la dernière correspondance (JSON). |
| `results_dir` | string | `"results"` | Répertoire contenant les fichiers de résultat. |
| `formats` | string[] | `["pdf"]` | Formats de sortie : `pdf`, `png`, `csv` ou `json`. |
| `candidate_name` | string | `"Job Seeker"` | Nom affiché dans l’en-tête du fichier PDF. |
| `output_dir` | string | `null` | Répertoire de sortie. Par défaut, c’est le répertoire contenant le fichier source (JSON). |
| `job_tracking` | booléen | `null` | Ajoutez les colonnes de suivi des tâches à l’exportation en CSV. Laissez-les non définies pour suivre la configuration spécifiée par le profil (`export.tracking`). |

Renvoie `source_file`, `roles_exported`, `pdf_cards`, `pdf_limit`, `generated` et `errors`. L'objet `generated` contient `pdf`, `pdf_pages`, `png`, `csv`, `csv_rows` et `json` lorsque la demande inclut ces formats. `pdf_cards` compte les cartes imprimées par le PDF et `pdf_limit` nomme le nombre de pages issues de `report_limit`. Une demande PNG rend d'abord le PDF. La sortie JSON écrit `{stem}_export.json`, de sorte qu'elle ne remplace jamais le fichier de balayage qui l'alimente. L'outil lit `profiles/<stem>.yaml`. Le PDF répète la page de titre du balayage, l'acheminement du portfolio et le plafond. Un PDF plafonné indique sa propre limite à la première page, et le CSV conserve chaque ligne.

### `clear_history`

Efface les données déjà analysées afin que la prochaine analyse puisse les recenser à nouveau.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | Chemin vers le profil (YAML). |
| `profile_stem` | Chaîne de caractères | `null` | Identifiant de profil, par exemple `pedro_writer`. |

La fonction retourne `scope`, `cleared` et `remaining`. Les historiques des analyses sont liés au profil spécifié. Appeler l’outil sans paramètres après une analyse pour effacer les données de ce profil. Dans ce cas, les données sont récupérées depuis le serveur en cours d’exécution ; passez donc `profile_path` ou `profile_stem` après un redémarrage.

## Outils de conversion de documents

### `convert_document`

Convertit `.docx`, `.doc`, `.txt`, `.md` ou `.pdf` en format PDF. Les fichiers sources en format PDF ne sont pas modifiés. Les fichiers obsolètes (`.doc`) nécessitent Microsoft Word.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `document_path` | Chaîne de caractères | Obligatoire | Chemin du fichier à convertir. |
| `pdf_path` | Chaîne de caractères | `null` | Chemin de sortie. La valeur par défaut est le dossier source. |

Retourne `pdf_path` et `source_path`.

### `convert_docx`

Convertit un CV représenté par le symbole DOCX en fichier PDF à l’aide des données fournies par les symboles `python-docx` et `reportlab`. Si Microsoft Word est disponible, la conversion se fait automatiquement via cette application. Dans le cas contraire, la méthode `docx2pdf` est utilisée.

| Paramètre | Type | Valeur par défaut | Description |
|:----------|:-----|:--------|:------------|
| `docx_path` | chaîne de caractères | Obligatoire | Chemin d'accès au fichier `.docx`. |
| `pdf_path` | Chaîne de caractères | `null` | Chemin de sortie. Par défaut, il s’agit du dossier DOCX. |

Renvoie `pdf_path`.

## Écrire les chemins d'accès

Les outils qui génèrent des fichiers de sortie les stockent dans le dossier « Sweepy ». Toute tentative d’écriture en dehors de ce dossier échoue, sauf si la valeur de `SWEEPY_ALLOW_EXTERNAL_WRITES` est modifiée en `1`. Les fichiers sources peuvent être situés sur n’importe quel chemin accessible par le processus.
