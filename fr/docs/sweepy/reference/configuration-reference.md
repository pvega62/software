# Référence de la configuration du profil

> Consultez toutes les paramètres acceptés par un profil Sweepy, y compris les filtres de recherche, les sources d’offres d’emploi, le format des rapports et les formats d’exportation.

Cette page liste tous les paramètres acceptés par un profil Sweepy. Gardez-la ouverte pendant que vous modifiez votre profil. Pour une démarche guidée, consultez [Configuration de Sweepy](https://pvega62.github.io/software/fr/docs/sweepy/setup.md).

## Où se trouvent les profils ?

Commencez par le fichier `profiles/` ou par un modèle préétabli. Copiez un modèle, renommez-le, puis modifiez ses valeurs.

Un profil contient toute votre configuration. Créez autant de profils que vous le souhaitez (un pour chaque ville ou famille de rôles). Sweepy conserve l’état de vos recherches en dehors du profil, dans la mémoire cache, la base de données d’historique, ainsi que dans les dossiers `config.sample.yaml` et `profiles/paralegal_nyc.yaml`.

```powershell title="Terminal - terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

Utilisez des espaces pour l’indentation ; les tabulations ne sont pas acceptées. Une seule tabulation peut rendre tout le profil illisible.

```powershell title="Terminal - terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
Un profil contient toute votre configuration. Créez autant de profils que vous le souhaitez : un pour chaque ville ou famille de rôles. Sweepy conserve l’état des opérations de nettoyage en dehors du profil, dans la mémoire cache de découverte, la base de données d’historique, ainsi que dans les dossiers `logs/` et `results/`.
:::

:::caution
Utilisez des espaces pour l’indentation, jamais des tabulations. Le format YAML ne tolère pas les tabulations ; une seule tabulation erronée peut rendre tout le profil illisible.
:::

## Exemple de profil complet

L’exemple ci-dessous présente le profil complet d’Alex. Les lignes qui commencent par `#` sont des commentaires et Sweepy les ignore.

```yaml title="profiles/paralegal_nyc.yaml"
# ─────────────────────────────────────────────────
# Sweepy — Alex's Paralegal Profile (New York City)
# ─────────────────────────────────────────────────

# Your name. It appears in the PDF report header.
name: "Alex Rivera"

# Set true to write rotating debug logs under logs/.
debug: false

# ─── Job search ───────────────────────────────────
search:
  # Every title Sweepy searches at the same time.
  titles:
    - "Paralegal"
    - "Legal Assistant"
    - "Litigation Support Specialist"
    - "Legal Secretary"

  # Optional. A SOC sector adds its own titles and recognition list.
  # sectors: ["23"]

  # Your target market.
  location: "New York, NY"
  country: "US"             # optional, resolved from the place when omitted
  zip: "10029"              # postal code for the radius filter
  radius_miles: 20          # radius_km outside the United States
  # nationwide: false       # true ignores the location filter

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false
  include_remote: true

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

  # Request budgets. Titles beyond the cap still recognize board postings.
  max_queries: 12
  max_query_pairs: 12

  # Optional filters. English terms only, and a filter that would empty the
  # sweep backs out and says so.
  # shifts: [first, second]
  # schedules: [full-time]
  # credentials_required: [paralegal certificate]
  # credentials_excluded: [JD]

  # Titles that look close and are a different job.
  # exclude_titles: ["attorney", "counsel"]

  # Unreadable locations: keep drops nothing, drop removes the posting.
  unknown_location: keep

  # Text backfill for the top roles that arrive without a body.
  backfill: true
  backfill_limit: 40

# ─── Resume ───────────────────────────────────────
resume:
  # Path to a PDF or DOCX resume. Forward slashes work on Windows.
  path: "Alex_Rivera_Resume.pdf"

  # Terms that carry the most weight when Sweepy scores a posting.
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"

  # 1.0 is standard. Raise it to reward exact skill matches.
  keywords_weight: 1.5

  # Interchangeable terms. Sweepy matches every member of a group either way.
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]

  # Optional: one resume per role family. Sweepy picks the best fit for each posting.
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]

# ─── Platforms ────────────────────────────────────
# Legacy switches. Both `platforms.<reader>` and `sources.<reader>.enabled`
# must be true, so either one turns the reader off.
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  smartrecruiters: true
  workday: true
  personio: true
  recruitee: true
  rippling: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "Dice"
      domain: "dice.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
  # Optional. Omit it and Sweepy runs JobSpy plus the native ATS readers.
  enabled: [jobspy, ats, keyed_api]

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Leave a list empty to fall back to the seed lists in data/sources/.
  ashby:
    orgs:
      - "crosby"
      - "normlaw"
      - "hargrove-firm"
      - "lawhive"
  workable:
    slugs:
      - "shegerianand-associates-1"
      - "harper-james"
      - "legalvision"
  builtinnyc:
    enabled: true
    categories:
      - "jobs/legal"
      - "jobs/legal/search/paralegal"

  # Keyed aggregators read their keys from the environment, never this file.
  keyed_api:
    enabled: true
    providers: [adzuna, usajobs]
    results_per_title: 25

# ─── Cache and history ────────────────────────────
cache:
  enabled: true
  ttl_seconds: 3600       # reuse discovery results for an hour

history:
  enabled: true
  retention_days: 4       # hide a reported posting for four days
  match: "url+role"       # "url" matches only an identical posting address
  path: null              # null uses ~/.sweepy/history.db

orchestrator:
  timeout_per_source_seconds: 180
  circuit_breaker:
    failure_threshold: 5
    cooldown_seconds: 30

# ─── Report layout ────────────────────────────────
report:
  style: "cards"          # "cards" (default) or "legacy"
  cards_per_page: 6       # cards on each PDF page
  max_cards: 24           # 0 or less shows every match; the smaller cap wins
  max_postings: 300       # ceiling on the scored list before the PDF cap
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments
  handoff: true           # one search link per blocked channel

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## Chaque paramètre de configuration

Sweepy recourt aux valeurs par défaut ci-dessous pour tout paramètre que vous omettez. Un balayage utile nécessite une source de titre et un lieu : `search.titles` ou `search.sectors`, ainsi que `search.location`, `search.locations` ou `search.nationwide`. `resume.path` est facultatif lorsque `must_have_skills` fournit les termes d'évaluation.

| Section | Clé | Obligatoire | Par défaut | Description |
|:--------|:----|:--------:|:-------:|:------------|
| Niveau supérieur | `name` | Non | `"Job Seeker"` | Votre nom. Apparaît dans le en-tête du rapport PDF. |
| Niveau supérieur | `debug` | Non | `false` | Sélectionnez `true` pour enregistrer des journaux de débogage rotatifs dans `logs/`. |
| `search` | `titles` | Oui* | `[]` | Intitulés de postes ciblés. Sweepy recherche tous les intitulés en même temps. Nécessaire sauf si `sectors` remplit la liste. |
| `search` | `sectors` | Non | `[]` | Codes de secteur de la Classification standard des professions (SOC). Voir [Secteurs professionnels](https://pvega62.github.io/software/fr/docs/sweepy/reference/sectors.md). |
| `search` | `sector` | Non | `""` | Abréviation à un seul secteur pour `sectors`. |
| `search` | `title_aliases` | Non | `{}` | Une carte d'un intitulé vers les mots qui lui correspondent également. Les alias deviennent aussi des requêtes. |
| `search` | `exclude_titles` | Non | `[]` | Intitulés proches mais correspondant à un poste différent. Une exclusion s'applique uniquement lorsqu'aucun secteur sélectionné ne souhaite cet intitulé. |
| `search` | `location` | Oui* | `""` | Votre marché, rédigé sous la forme de `"City, State"` ou `"City, Country"`. Nécessaire sauf si `locations` ou `nationwide` couvre la recherche. |
| `search` | `locations` | Non | `[]` | Plus d'un lieu où conserver. Remplace `location` pour le filtrage. |
| `search` | `primary_location` | Non | `""` | Le seul lieu où les moteurs de requête effectuent la recherche. Recourt à `location`, puis à la première entrée de `locations`, puis à `zip`. |
| `search` | `country` | Non | `""` | Code à deux lettres ou nom de pays. Définit l'index Indeed et Adzuna, les lignes de départ, la langue des intitulés et le filtre par pays. |
| `search` | `zip` | Non | `""` | Code postal pour le filtre de rayon. Le relevé inclut le tableau des États-Unis. Créez un autre pays avec `python tools/fetch_geo_data.py --postal <CC>`. Un code manquant dans le tableau fait recours à la ville. |
| `search` | `radius_miles` | Non | `0` | Rayon en miles. `0` passe outre l'expansion. |
| `search` | `radius_km` | Non | `0` | Rayon en kilomètres. |
| `search` | `radius_unit` | Non | pays | `mi` ou `km`. Remplace l'unité implicite par la clé. |
| `search` | `nationwide` | Non | pas de lieu | `true` ignore le filtre de localisation. Par défaut, `true` uniquement lorsque le profil laisse le champ vide. |
| `search` | `remote_only` | Non | `false` | Sélectionnez `true` pour ne conserver que les postes à distance. |
| `search` | `include_remote` | Non | `true` | Définir `false` pour exclure les rôles distants. |
| `search` | `include_hybrid` | Non | `true` | Sélectionnez `false` pour exclure les postes hybrides. |
| `search` | `min_salary` | Non | `0` | Plancher du salaire annuel, lu dans la devise du pays du profil. `0` désactive le filtre. |
| `search` | `salary_from_description` | Non | `true` | Lire les fourchettes salariales depuis le texte de l'offre lorsqu'une plateforme ne publie pas de salaires structurés. |
| `search` | `shifts` | Non | `[]` | Conserver ces postes. Termes anglais tels que `first`, `second`, `third`, `night`, `rotating`. |
| `search` | `schedules` | Non | `[]` | Conserver ces plannings. `full-time`, `part-time`, `weekend`, `seasonal`. |
| `search` | `credentials_required` | Non | `[]` | Conserver les offres mentionnant l'un de ces termes. |
| `search` | `credentials_excluded` | Non | `[]` | Exclure les offres mentionnant l'un de ces termes. |
| `search` | `max_queries` | Non | `12` | Titres envoyés par localisation. Les titres au-delà du plafond reconnaissent tout de même les offres de la plateforme. |
| `search` | `max_query_pairs` | Non | `12` | Plafond sur les titres multipliés par les localisations. |
| `search` | `max_locale_queries` | Non | `4` | Titres en langue locale envoyés par balayage. `0` envoie chacun d'eux. |
| `search` | `unknown_location` | Non | `"keep"` | `keep` conserve une publication comportant un emplacement illisible. `drop` la supprime. |
| `search` | `locale` | Non | pays | Langue du titre. Remplace la correspondance par pays. |
| `search` | `backfill` | Non | `true` | Récupérer le texte de la publication pour les meilleurs postes arrivés sans corps. |
| `search` | `backfill_limit` | Non | `40` | Postes récupérés par balayage lors du remplissage différé. |
| `resume` | `path` | Non | `""` | Chemin vers votre fichier PDF ou Word de CV (DOCX). Laissez-le vide pour évaluer avec `must_have_skills`. |
| `resume` | `must_have_skills` | Non | `[]` | Les termes qui reçoivent le poids de notation le plus élevé. |
| `resume` | `keywords_weight` | Non | `1.0` | Facteur multiplicateur pour les correspondances de compétences ; des valeurs plus élevées récompensent les chevauchements. |
| `resume` | `synonyms` | Non | `[]` | Groupes de termes interchangeables. Voir [Synonymes de CV](#resume-synonyms). |
| `resume` | `tracks` | Non | `[]` | Un CV par famille de postes. Voir [Traces de CV](#resume-tracks). |
| `resume.tracks[]` | `name` | Oui | n/a | Étiquette affichée sur le rapport et dans l’icône de la trace. |
| `resume.tracks[]` | `path` | Oui | n/a | Chemin vers le PDF du CV de cette trace ou le fichier DOCX. |
| `resume.tracks[]` | `color` | Non | `#1D4ED8` | Couleur du badge sous forme de code hexadécimal ou de nom de couleur tel que `navy`. |
| `resume.tracks[]` | `route_keywords` | Non | `[]` | Mots-clés qui associent un poste à cette trace. |
| `platforms` | `greenhouse` | Non | `true` | Exécuter des recherches Greenhouse. |
| `platforms` | `ashby` | Non | `true` | Exécuter des recherches Ashby. |
| `platforms` | `lever` | Non | `true` | Effectuer des recherches avec Lever. |
| `platforms` | `workable` | Non | `true` | Effectuer des recherches avec Workable. |
| `platforms` | `smartrecruiters` | Non | `true` | Exécuter des recherches SmartRecruiters. |
| `platforms` | `workday` | Non | `true` | Exécuter des recherches Workday. |
| `platforms` | `personio` | Non | `true` | Exécuter des recherches Personio. |
| `platforms` | `recruitee` | Non | `true` | Exécuter les recherches Recruitee. |
| `platforms` | `rippling` | Non | `true` | Exécuter les recherches Rippling. |
| `platforms` | `aggregators` | Non | `false` | Exécutez des agrégateurs de données gratuits tels que Remotive et Adzuna. |
| `platforms` | `custom` | Non | `[]` | Domaines pour les systèmes de suivi des candidats (ATS). Chaque entrée nécessite les informations `name`, `domain` et `enabled`. |
| `sources` | `enabled` | Non | `["jobspy", "ats"]` | Moteurs à exécuter. Ajoutez `hirehunt`, `openroles`, `jobdrop`, `free_api` ou `keyed_api` après avoir installé ou configuré chacun d'eux. Voir [Sources et plateformes](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.linkedin` | Non | `true` | Interroger LinkedIn via `python-jobspy`. |
| `sources` | `jobspy.indeed` | Non | `true` | Interroger Indeed via `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | Non | `true` | Interroger Glassdoor via `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | Non | `true` | Interroger ZipRecruiter via `python-jobspy`. |
| `sources` | `jobspy.sites` | Non | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | Les tableaux JobSpy sous forme de liste. Prévaut sur les booléens au style `jobspy.linkedin`. |
| `sources` | `jobspy.fetch_descriptions` | Non | `true` | Récupérer le texte complet de la publication pour l’évaluation. Définir `false` pour des analyses plus rapides avec des scores plus faibles. |
| `sources` | `jobspy.proxies` | Non | `[]` | Cibles proxy définies selon la syntaxe de `user:pass@host:port`. Les informations de connexion au proxy restent sur votre ordinateur. |
| `sources` | `jobspy.user_agent` | Non | `null` | Agent utilisateur pour les demandes JobSpy. Omettez-le pour utiliser la valeur Chrome intégrée. |
| `sources` | `greenhouse.enabled` | Non | `true` | Activer ou désactiver le point de terminaison Greenhouse. |
| `sources` | `greenhouse.boards` | Non | `[]` | Jetons du tableau Greenhouse. La valeur vide utilise par défaut `data/sources/greenhouse_boards.txt`. |
| `sources` | `greenhouse.discovery` | Non | `"standard"` | `broad` ajoute les 619 slug inclus dans n'importe quels noms `boards`. |
| `sources` | `greenhouse.concurrency` | Non | `1` | Les tableaux sont lus en une seule fois. Le mode Large utilise par défaut `20`. |
| `sources` | `ashby.enabled` | Non | `true` | Activez ou désactivez le point de terminaison de la source Ashby. |
| `sources` | `ashby.orgs` | Non | `[]` | Identifiants courts des organisations Ashby. À vide, retour à `data/sources/ashby_orgs.txt`. |
| `sources` | `lever.enabled` | Non | `true` | Activez ou désactivez la source Lever. |
| `sources` | `lever.companies` | Non | `[]` | Tokens de gestion de la société Lever. En l’absence de tokens, utilisez la valeur par défaut `data/sources/lever_companies.txt`. |
| `sources` | `workable.enabled` | Non | `true` | Activer ou désactiver la source utilisable. |
| `sources` | `workable.slugs` | Non | `[]` | Identifiants d’utilisateur pour les comptes. En l’absence de valeur, utiliser automatiquement `data/sources/workable_slugs.txt`. |
| `sources` | `smartrecruiters.enabled` | Non | `true` | Activez ou désactivez le point de terminaison de la source SmartRecruiters. |
| `sources` | `smartrecruiters.slugs` | Non | `[]` | Identifiants d'entreprise. À vide, retour à `data/sources/smartrecruiters_slugs.txt`. |
| `sources` | `smartrecruiters.country` | Non | `""` | Filtre par code pays ISO à deux lettres appliqué avant que le lecteur ne récupère le corps d'une publication. |
| `sources` | `smartrecruiters.max_details` | Non | `40` | Récupération du corps pour chaque employeur après la correspondance du titre. |
| `sources` | `workday.enabled` | Non | `true` | Activez ou désactivez le point de terminaison de la source Workday. |
| `sources` | `workday.boards` | Non | `[]` | Entrées `{tenant}.{host}/{site}`. À vide, retour aux 36 semences vérifiées. |
| `sources` | `workday.pages` | Non | `3` | 20 publications par page sont lues pour chaque tableau. |
| `sources` | `workday.search` | Non | `true` | Demandez à chaque tableau un titre, ce qui permet d'accéder à une publication située loin dans la liste. |
| `sources` | `workday.max_searches` | Non | `6` | Titres demandés par tableau. |
| `sources` | `workday.max_details` | Non | `15` | Corps des publications récupérés par balayage. |
| `sources` | `workday.max_boards` | Non | `40` | Tableaux lus en mode semence, du plus grand au plus petit. |
| `sources` | `workday.states` | Non | `[]` | Filtre d'état. La valeur vide est dérivée de `search.location`. |
| `sources` | `personio.enabled` | Non | `true` | Activer ou désactiver le point de terminaison Personio. Ne lit que les pays nommés dans ses semences. |
| `sources` | `personio.tenants` | Non | `[]` | Sous-domaines de `{tenant}.jobs.personio.de`. |
| `sources` | `recruitee.enabled` | Non | `true` | Activer ou désactiver le point de terminaison Recruitee. |
| `sources` | `recruitee.tenants` | Non | `[]` | Sous-domaines de `{tenant}.recruitee.com`. |
| `sources` | `rippling.enabled` | Non | `true` | Activer ou désactiver le point de terminaison Rippling. |
| `sources` | `rippling.boards` | Non | `[]` | Identifiants uniques des tableaux à `api.rippling.com/platform/api/ats/v1/board/{board}/jobs`. |
| `sources` | `builtinnyc.enabled` | Non | `true` | Activer ou désactiver la source “Built In NYC”. |
| `sources` | `builtinnyc.categories` | Non | `[]` | Chemins de catégorie Built In NYC tels que `jobs/legal`. La valeur vide bascule sur `data/sources/builtin_categories.txt`. |
| `sources` | `builtinnyc.detail_pages` | Non | `false` | Lire le texte intégral de chaque publication depuis sa page de détail. Built In bloque ces pages après quelques demandes. |
| `sources` | `computrabajo.enabled` | Non | `true` | Activer ou désactiver le point de terminaison Computrabajo. Il ne lit que les 18 pays disposant d'un site. |
| `sources` | `computrabajo.queries` | Non | `[]` | Titres demandés au conseil. La valeur vide utilise les titres espagnols du secteur. |
| `sources` | `computrabajo.max_searches` | Non | `6` | Titres demandés par balayage. |
| `sources` | `computrabajo.max_details` | Non | `16` | Pages de publication lues par balayage. |
| `sources` | `locale_boards.enabled` | Non | `false` | Activer les 21 conseils nationaux. La porte du pays sélectionne le conseil qui correspond à votre recherche. |
| `sources` | `locale_boards.sites` | Non | `[]` | Restreindre aux conseils que vous nommez. La valeur vide utilise tous les conseils pour le pays du profil. |
| `sources` | `locale_boards.queries` | Non | `[]` | Titres demandés à chaque conseil. La valeur vide utilise les titres locaux du secteur. |
| `sources` | `locale_boards.max_searches` | Non | `6` | Titres demandés à chaque conseil par balayage. |
| `sources` | `locale_boards.max_details` | Non | `8` | Pages de publication lues par balayage. |
| `sources` | `free_api.enabled` | Non | `false` | Activer les six flux sans clé. |
| `sources` | `free_api.providers` | Non | `[]` | Flux à lire : `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`. Sweepy n'en lit aucun tant que vous n'en nommez pas un. |
| `sources` | `free_api.max_age_days` | Non | `0` | Éliminer les publications plus anciennes que celle-ci. `0` conserve toutes les publications. |
| `sources` | `keyed_api.enabled` | Non | `false` | Activer les quatre agrégateurs avec clé. |
| `sources` | `keyed_api.providers` | Non | `[]` | Agrégateurs à lire : `adzuna`, `jooble`, `usajobs`, `findwork`. Aucun ne s'exécute tant que vous ne le nommez pas. |
| `sources` | `keyed_api.results_per_title` | Non | `25` | Lignes demandées par titre. |
| `cache` | `enabled` | Non | `true` | Réutiliser les résultats des recherches entre plusieurs analyses. |
| `cache` | `ttl_seconds` | Non | `3600` | “Sweepy” réutilise les résultats mis en cache lors des nouvelles requêtes. |
| `cache` | `path` | Non | `null` | Emplacement de la base de données de cache. `null` utilise `~/.sweepy/cache.db`, et `SWEEPY_CACHE_PATH` surclasse les deux. |
| `history` | `enabled` | Non | `true` | Cacher les publications qui ont déjà été signalées par Sweepy. |
| `history` | `retention_days` | Non | `4` | Les jours pendant lesquels Sweepy cache une publication signalée avant qu’elle ne puisse réapparaître. |
| `history` | `match` | Non | `"url+role"` | `url` ne correspond qu’à une adresse de publication identique. `url+role` correspond également au même titre, à la même entreprise et à la même localisation sur un autre tableau. |
| `history` | `path` | Non | `null` | Emplacement de la base de données d’historique. `null` utilise `~/.sweepy/history.db`, et `SWEEPY_HISTORY_PATH` surclasse les deux. |
| `orchestrator` | `timeout_per_source_seconds` | Non | `180` | Le nombre de secondes pendant lesquelles une source peut fonctionner avant que Sweepy ne l’arrête. |
| `orchestrator` | `circuit_breaker.failure_threshold` | Non | `5` | Échecs consécutifs avant que Sweepy n’ignore cette source. |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | Non | `30` | Le nombre de secondes pendant lesquelles Sweepy attend avant de réessayer avec cette source. |
| `report` | `style` | Non | `"cards"` | Format de la rapportation : `cards` ou `legacy`. |
| `report` | `cards_per_page` | Non | `6` | Nombre de cartes affichées sur chaque page PDF. |
| `report` | `max_cards` | Non | `24` | Nombre maximal de cartes. `0` ou moins affiche chaque correspondance. La plus petite valeur entre `max_cards` et `max_postings` détermine le nombre de pages. |
| `report` | `max_postings` | Non | `300` | Plafond de la liste notée qui aboutit au PDF. Le CSV et JSON conservent chaque ligne. |
| `report` | `destinations` | Non | `[]` | Dossiers supplémentaires qui reçoivent une copie des fichiers PDF et PNG. |
Les blocs | `report` | `assessment` | No | `"agent"` | `agent` bloquent la création d’un rapport tant qu’au moins une des cartes contient une même expression-clé. Le bloc | `keyword` permet la création de rapports sans aucune évaluation par un agent.
| `report` | `handoff` | Non | `true` | Ajouter un lien de recherche prérempli par canal bloqué au PDF. |
| `report` | `handoff_titles` | Non | `2` | Titres inscrits dans chaque lien de transfert. |
| `export` | `format` | Non | `"pdf,csv"` | N'importe quelle combinaison de `pdf`, `csv`, `json` et `png`, séparés par des virgules. |
| `export` | `output_dir` | Non | `"results"` | Dossier pour vos fichiers de rapport. Sweepy le crée s'il manque. |
| `export` | `tracking` | Non | `true` | Ajouter les colonnes de suivi des offres au CSV : `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact` et `notes`. Sweepy conserve les valeurs que vous saisissez pour les balayages ultérieurs du même profil. Définissez `false` uniquement pour les données brutes. |
| `export` | `description_chars` | Non | `0` | Caractères du texte de publication enregistrés dans le CSV et JSON. `0` enregistre toute la publication. Un nombre positif coupe à une frontière de phrase. |
| `export` | `timezone` | Non | `"local"` | Horloge située après la date et l'heure dans chaque nom de fichier de rapport. `local` suit l'horloge de la machine, `UTC` fixe l'heure universelle coordonnée, un nom d'IANA tel que `America/New_York` suit cette zone, et un décalage tel que `-05:00` fonctionne sans base de données de fuseaux horaires. Sous Windows, les noms d'IANA nécessitent le paquet d'`tzdata`, que Sweepy installe avec ses exigences. |

:::tip
Les détails sur les sources et la prise en charge des plateformes figurent dans [Sources et plateformes](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md). Les règles de contrôle présentes là expliquent comment `platforms.*` et `sources.*` fonctionnent ensemble. Les blocs optionnels `hirehunt`, `openroles` et `jobdrop` relèvent également de `sources`, et la [référence des commandes](https://pvega62.github.io/software/fr/docs/sweepy/reference/cli-reference.md) énumère les options qui définissent leurs clés.
:::

## Traces de résumés

Ces paramètres déterminent si un balayage lit un marché local ou celui des États-Unis. [Précautions relatives à la localisation](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) couvrent les modifications en dehors des États-Unis, et ce tableau couvre les mécanismes.

| Paramètre | Ce qu'il décide | Remarques |
|:--------|:----------------|:------|
| `country` | Itinéraire, portail, semences et langue du titre | Accepte `GB` ou `United Kingdom`. Résolu à partir de `location` lorsqu'il est omis. |
| `locations` | Chaque lieu retenu par le filtre de zone | Remplace `location` pour le filtrage. Les moteurs de requête ont toujours besoin d'une réponse, fournie par `primary_location`. |
| `radius_km` / `radius_miles` | Rayon autour d'une ville ou d'un code postal | Un code postal nécessite sa table de pays. Une ville avec `radius_km` utilise la liste de villes intégrée. |
| `radius_unit` | `mi` ou `km` | Remplace l'unité implicite par le nom de la clé. |
| `nationwide` | Si le filtre de zone s'exécute ou non | `true` l'ignore. La valeur par défaut est `true` uniquement lorsque le profil laisse ce champ vide. |
| `sectors` | Liste des titres et liste de reconnaissance | [Secteurs professionnels](https://pvega62.github.io/software/fr/docs/sweepy/reference/sectors.md) énumère les 23 secteurs. |
| `locale` | Langue du titre | Un code sans bloc de secteur, comme `it`, conserve les formes canoniques en anglais. |

Les mêmes limites s'appliquent dans chaque marché. Le parseur de rémunération reconnaît trois symboles et cinq codes, et tout le reste bascule sur `USD`. Les filtres de décalage, d'horaire et de crédentiel correspondent uniquement aux termes anglais. Ces deux limites figurent dans [Précautions relatives à la localisation](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md).

## Les “traces” (tracks) sont des résumés de performance nommés ; utilisez-les lorsque vous souhaitez évaluer deux rôles ou titres différents \{#resume-tracks\}

Chaque entrée dans un fichier de rapport contient quatre champs :

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]
```

Chaque entrée dans le profil comprend quatre champs.

- La piste est identifiée par la étiquette **`name`**. Le rapport affiche cette étiquette ; écrivez donc une ou deux mots pour la décrire.
- **`path`** fait référence au PDF du CV de cette piste ou au fichier **DOCX** correspondant.
- **`color`** définit la couleur de l’icône. Utilisez un code hexadécimal comme **`#1D4ED8`**, ou un nom de couleur comme **`navy`**.
- **`route_keywords`** indique les publications que Sweepy associe à cette catégorie.

Sweepy réoriente chaque publication en fonction du chevauchement des mots-clés. Il compte les correspondances de mots entiers entre le titre et la description de la publication ainsi que les termes spécifiés dans `route_keywords` pour chaque catégorie. La publication est attribuée à la catégorie ayant le plus grand nombre de correspondances. En cas d’égalité, Sweepy utilise la première catégorie de la liste.

:::tip
Les valeurs de `route_keywords` ne sont pas modifiables ; elles définissent les critères de correspondance utilisés par Sweepy pour l’assignation des publications.
:::

Si vous omettez `tracks`, Sweppy utilisera automatiquement `resume.path` comme catégorie par défaut.

## Synonymes pour “Résumé” \{#resume-synonyms\}

`resume.synonyms` contient des groupes de mots ayant le même sens. Sweepy traite tous les mots d’un groupe de manière égale lors de la recherche de correspondances. Pour plus de détails sur la syntaxe, consultez [Ajout de termes spécifiques à un secteur](https://pvega62.github.io/software/fr/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms).

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

Un groupe doit contenir au moins deux termes ; sinon, Sweepy l’ignorera. La recherche prend en compte la casse et les formes singulière et plurielle des mots. Les phrases complètes sont également prises en compte. Si vous souhaitez que les deux termes soient comptés séparément, listez-les dans `legal research` et `legal researcher`.

Par exemple, si Alex mentionne `e-discovery` dans son CV, une publication contenant `electronic discovery` sera associée à cette catégorie, car ces deux termes appartiennent au même groupe.

:::tip
Ajoutez un nouveau groupe chaque fois que vous constatez une duplication de termes similaires. Copiez le texte exact de la publication dans le groupe correspondant.
:::

## Erreurs courantes de formatage

La plupart des problèmes de fonctionnement des profils proviennent de quelques erreurs récurrentes.

**Les chemins sous Windows nécessitent des barres obliques ou des doubles barres obliques.** La notation `C:\Users\Alex` interprète une seule barre oblique comme un caractère d’échappement ; cela peut provoquer des problèmes lors de l’ouverture du fichier.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
La présence d’une seule barre oblique dans un chemin empêche Sweepy de lire votre profil correctement. Le guide d’installation utilise des barres obliques ; conservez donc ce format lorsque vous modifiez le fichier manuellement.
:::

**Les commentaires commencent par `#`.** Sweepy ignore tout ce qui suit `#` dans la même ligne. Utilisez les commentaires pour expliquer pourquoi une valeur est importante, comme le fait l’exemple de profil fourni.

**L’indentation définit la structure du fichier.** Indentez chaque niveau de texte de deux espaces. L’utilisation d’un tabuleau (tab) à n’importe quel endroit dans le fichier peut entraîner des problèmes avec la syntaxe.
