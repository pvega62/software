# Référence de configuration du profil

> Consultez tous les paramètres pris en charge par un profil Sweepy, notamment les filtres de recherche, les pistes de CV, les sources d'offres d'emploi, la mise en page des rapports et les formats d'exportation.

Cette page répertorie tous les paramètres acceptés par un profil Sweepy. Gardez-la ouverte pendant que vous modifiez votre profil. Pour un guide pas à pas, consultez plutôt [Configurer Sweepy](https://pvega62.github.io/software/fr/docs/sweepy/setup.md).

## Où se trouvent les profils

Sweepy lit les profils depuis le dossier `profiles/` situé dans votre répertoire Sweepy. Chaque profil est au format texte brut organisé à l’aide d’indentations et de points-virgules. Ouvrez-le avec Notepad, VS Code ou tout autre éditeur de texte que vous possédez.

Commencez par `config.sample.yaml` ou par une valeur prédéfinie telle que `profiles/paralegal_nyc.yaml`. Copiez un modèle, renommez-le, puis modifiez les valeurs qui y sont contenues.

```powershell title="Terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

Ensuite, dirigez une commande de balayage (sweep) vers ce fichier :

```powershell title="Terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
Un profil contient toute votre configuration. Créez un profil pour chaque ville ou famille de rôles. Sweepy conserve l’état des opérations de balayage en dehors du profil, dans la mémoire cache de découverte, la base de données d’historique, ainsi que dans les dossiers `logs/` et `results/`.
:::

:::caution
Utilisez des espaces pour l’indentation ; les tabulations ne sont pas acceptées. La présence d’une seule tabulation peut rendre tout le profil illisible.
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
  # Optional. Without this list, Sweepy enables JobSpy and supported national
  # boards for the profile country. Employer ATS readers need named boards or
  # the optional seed lists below.
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Name employer boards directly. Empty lists stay empty unless seed_lists.enabled is true.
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
  currency_conversion:
    enabled: true         # affiche le montant dans ta devise à côté de la publication
    target: ""            # « blank » suit le pays du profil ; ou « USD », « CAD »

# ─── API de recherche facultative ──────────────────────────
site_search:
  enabled: true           # s'il n'y a pas de clé enregistrée, la couche ne fait rien
  provider: "brave"       # "brave", "tavily", or "searxng"
  base_url: ""            # obligatoire uniquement pour la recherche
  cadence: "weekly"       # "every_sweep", "weekly", or "custom"
  rotate_days: 7          # utilisé uniquement lorsque la cadence est « personnalisée »
  queries_per_sweep: 0    # 0, ça veut dire un passage complet pour la cadence choisie
  cache_hours: 24

# ─── Sortie console ───────────────────────────────
log:
  console: "grouped"      # "grouped", "verbose", or "quiet"

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## Chaque paramètre de configuration

Pour toute configuration que vous ne spécifiez pas, les valeurs par défaut sont réutilisées. Une fonctionnalité de type « sweep » efficace nécessite une source de titre ainsi qu’un emplacement pour l’affichage des résultats : les options `search.titles` ou `search.sectors`, ainsi que `search.location`, `search.locations` ou `search.nationwide`. L’option `resume.path` est facultative si l’option `must_have_skills` fournit déjà les critères de notation.

| Section | Clé | Obligatoire | Par défaut | Description |
|:--------|:----|:--------:|:-------:|:------------|
| Niveau supérieur | `name` | Non | `"Job Seeker"` | Votre nom. Apparaît dans l’en-tête du rapport PDF. |
| Niveau supérieur | `debug` | Non | `false` | Définir `true` pour enregistrer des journaux de débogage rotatifs dans `logs/`. |
| `search` | `titles` | Oui* | `[]` | Les titres de poste que vous ciblez. Sweepy recherche tous ces titres en même temps. C’est obligatoire à moins que `sectors` ne remplisse la liste. |
| `search` | `sectors` | Non | `[]` | Codes de secteur de la Classification Professionnelle Standard (Standard Occupational Classification – SOC). Voir [Secteurs d’emploi](https://pvega62.github.io/software/fr/docs/sweepy/reference/sectors.md). |
| `search` | `sector` | Non | `""` | Abréviation pour « single-sector » dans le contexte de `sectors`. |
| `search` | `title_aliases` | Non | `{}` | Une correspondance entre un titre et les mots qui lui correspondent également. Les alias sont également considérés comme des requêtes. |
| `search` | `exclude_titles` | Non | `[]` | Des titres qui se ressemblent mais correspondent à des postes différents. Une exclusion s’applique uniquement lorsque aucun secteur sélectionné ne souhaite ce titre. |
| `search` | `location` | Oui* | `""` | Votre marché, défini comme `"City, State"` ou `"City, Country"`. Obligatoire sauf si `locations` ou `nationwide` couvre déjà la recherche. |
| `search` | `locations` | Non | `[]` | Plus d’un endroit pour le stocker. Remplace `location` pour le filtrage. |
| `search` | `primary_location` | Non | `""` | Le seul endroit où les moteurs de requête effectuent leurs recherches. Si cela échoue, ils passent à `location`, puis à la première entrée de `locations`, et enfin à `zip`. |
| `search` | `country` | Non | `""` | Code à deux lettres ou nom de pays. Permet de définir les index d’Indeed et d’Adzuna, des lignes de référence optionnelles, la langue du titre, ainsi que le pays concerné. |
| `search` | `zip` | Non | `""` | Code postal pour le filtre de rayon. La fonction de paiement inclut la table des États-Unis. Créez une autre table pour un autre pays en utilisant `python tools/fetch_geo_data.py --postal <CC>`. Si le code postal n’est pas présent dans la table, la ville correspondante est utilisée par défaut. |
| `search` | `radius_miles` | Non | `0` | Rayon en miles. `0` saute l’étape d’expansion. |
| `search` | `radius_km` | Non | `0` | Rayon en kilomètres. |
| `search` | `radius_unit` | Non | Pays | `mi` ou `km`. Annule l’unité implicite par la clé. |
| `search` | `nationwide` | Non | Aucun endroit spécifié. | `true` ignore le filtre de localisation. La valeur par défaut est `true`, sauf si le profil ne contient aucune information sur l’endroit. |
| `search` | `remote_only` | Non | `false` | Définir `true` pour ne conserver que les postes à distance. |
| `search` | `include_remote` | Non | `true` | Définissez « Set `false` » pour supprimer les rôles distants. |
| `search` | `include_hybrid` | Non | `true` | Définissez que le groupe `false` ne jouera plus de rôles hybrides. |
| `search` | `min_salary` | Non | `0` | Plafond salarial annuel, indiqué dans la monnaie du pays du profil. | `0` Désactive le filtre.
| `search` | `salary_from_description` | Non | `true` | Les plafonds salariaux sont indiqués dans le texte de l’annonce lorsque le poste ne fournit pas d’informations structurées sur les rémunérations. |
| `search` | `shifts` | Non | `[]` | Conserver ces horaires de travail. Termes anglais tels que `first`, `second`, `third`, `night`, `rotating` doivent être conservés tels quels. |
| `search` | `schedules` | Non | `[]` | Conservez ces horaires. | `full-time`, `part-time`, `weekend`, `seasonal`.
| `search` | `credentials_required` | Non | `[]` | Conserver les annonces qui mentionnent l’un de ces termes. |
| `search` | `credentials_excluded` | Non | `[]` | Supprimer les annonces qui mentionnent l’un de ces termes. |
| `search` | `max_queries` | Non | `12` | Les titres envoyés par lieu. Les titres dépassant la limite sont toujours reconnus par le système. |
| `search` | `max_query_pairs` | Non | `12` | Plafond sur le nombre de titres par emplacement. |
| `search` | `max_locale_queries` | Non | `4` | Les titres en langue locale sont envoyés lors de chaque balayage. | `0` Envoie tous les titres.
La ligne « | `search` | `unknown_location` | Non | `"keep"` | `keep` » conserve une publication dont le contenu est illisible. La ligne « | `drop` » la supprime.
| `search` | `locale` | Non | Pays | Langue du titre. Annule la correspondance par pays. |
| `search` | `backfill` | Non | `true` | Récupérer le texte de la publication pour les postes les plus populaires qui n’ont pas de contenu. |
| `search` | `backfill_limit` | Non | `40` | Rôles récupérés lors de chaque balayage pour le remplacement des données manquantes. |
| `resume` | `path` | Non | `""` | Chemin vers votre fichier PDF ou Word contenant votre CV (DOCX). Laissez-le vide pour obtenir un meilleur score à la case `must_have_skills`. |
| `resume` | `must_have_skills` | Non | `[]` | Les termes qui reçoivent le poids de notation le plus élevé. |
| `resume` | `keywords_weight` | Non | `1.0` | Multiplie les résultats en cas de correspondance des compétences. Les valeurs plus élevées récompensent les cas d’superposition des compétences. |
| `resume` | `synonyms` | Non | `[]` | Groupes de termes interchangeables. Voir [Synonymes de CV](#resume-synonyms). |
| `resume` | `tracks` | Non | `[]` | Un CV par famille de postes. Voir [Historique des CVs](#resume-tracks). |
| `resume.tracks[]` | `name` | Oui | n/a | L’étiquette est affichée sur le bulletin scolaire et dans l’insigne de suivi des progrès. |
| `resume.tracks[]` | `path` | Oui | n/a | Chemin vers le PDF du CV de cette personne, ou le fichier DOCX. |
| `resume.tracks[]` | `color` | Non | `#1D4ED8` | La couleur du badge doit être indiquée sous forme de code hexadécimal ou de nom de couleur, par exemple `navy`. |
| `resume.tracks[]` | `route_keywords` | Non | `[]` | Mots-clés qui attribuent une publication à cette catégorie. |
| `platforms` | `greenhouse` | Non | `true` | Exécuter des recherches dans Greenhouse. |
| `platforms` | `ashby` | Non | `true` | Exécuter les recherches Ashby. |
| `platforms` | `lever` | Non | `true` | Exécuter des recherches Lever. |
| `platforms` | `workable` | Non | `true` | Exécuter des recherches fonctionnelles. |
| `platforms` | `smartrecruiters` | Non | `true` | Exécute les recherches SmartRecruiters. |
| `platforms` | `workday` | Non | `true` | Exécuter des recherches sur Workday. |
| `platforms` | `personio` | Non | `true` | Exécute les recherches Personio. |
| `platforms` | `recruitee` | Non | `true` | Lancer des recherches de candidats. |
| `platforms` | `rippling` | Non | `true` | Exécute des recherches de type “Rippling”. |
| `platforms` | `aggregators` | Non | `false` | Exécutez des agrégateurs de données gratuits tels que Remotive et Adzuna. |
| `platforms` | `custom` | Non | `[]` | Systèmes de suivi des candidats supplémentaires (ATS – Applicant Tracking Systems). Chaque entrée comprend les éléments `name`, `domain` et `enabled`. |
| `sources` | `enabled` | Non | `["jobspy", "ats"]` | Les moteurs à mettre en œuvre. Ajoutez `hirehunt`, `openroles`, `jobdrop`, `free_api` ou `keyed_api` après avoir installé ou configuré chacun d’entre eux. Voir [Sources et plateformes](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.linkedin` | Non | `true` | Effectuer une requête sur LinkedIn via `python-jobspy`. |
| `sources` | `jobspy.indeed` | Non | `true` | Effectuer une requête sur Indeed via `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | Non | `true` | Effectuer une requête sur Glassdoor via `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | Non | `true` | Effectuer une requête à ZipRecruiter via `python-jobspy`. |
| `sources` | `jobspy.sites` | Non | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpy affiche les données sous forme de liste. Cela a la priorité par rapport aux valeurs booléennes définies par le style `jobspy.linkedin`. |
| `sources` | `jobspy.fetch_descriptions` | Non | `true` | Récupère le texte complet de l'offre dans JobSpy. Sweepy désactive cette option au moment de l'exécution de `search.backfill`. |
| `sources` | `routing.enabled` | Non | `false` | Oriente chaque site partagé vers un seul moteur (`jobspy` ou `jobdrop`) selon les rendements appris et complète les sites vides ou bridés par un `429`. |
| `sources` | `jobspy.proxies` | Non | `[]` | Les cibles des proxy sont écrites sous la forme de `user:pass@host:port`. Les informations d’authentification du proxy restent sur votre ordinateur. |
| `sources` | `jobspy.user_agent` | Non | `null` | Agent utilisateur pour les demandes JobSpy. Oubliez cette information pour utiliser la valeur prédefinie par Chrome. |
| `sources` | `greenhouse.enabled` | Non | `true` | Activer ou désactiver la source du système Greenhouse. |
| `sources` | `seed_lists.enabled` | Non | `false` | Affichez des listes d’employeurs sélectionnés ainsi que les catégories “Built In NYC” lorsque le lecteur n’a pas de critères spécifiques. |
| `sources` | `greenhouse.boards` | Non | `[]` | Tokens du tableau Greenhouse. Les lectures vides ne retiennent aucun tableau, sauf si les listes de départ sont activées. |
| `sources` | `greenhouse.discovery` | No | `"standard"` | `broad` ajoute les 619 « slugs » regroupés à tout ce que désigne `boards`. |
| `sources` | `greenhouse.concurrency` | Non | `1` | Les tableaux sont affichés simultanément. Le mode par défaut est `20`. |
| `sources` | `ashby.enabled` | Non | `true` | Activer ou désactiver la source Ashby. |
| `sources` | `ashby.orgs` | Non | `[]` | Les noms d’organisation d’Ashby ne sont pas affichés. Les lectures vides ne montrent aucun tableau, sauf si les listes de départ sont activées. |
| `sources` | `lever.enabled` | Non | `true` | Activer ou désactiver la source de contrôle (Gate the Lever). |
| `sources` | `lever.companies` | Non | `[]` | Utiliser les jetons de l’entreprise. Les lectures vides ne prennent en charge aucun tableau, sauf si les listes de départ sont activées. |
| `sources` | `workable.enabled` | Non | `true` | Activer ou désactiver la source utilisable. |
| `sources` | `workable.slugs` | Non | `[]` | Les noms d’identifiants d’utilisateur doivent être fonctionnels. Les lectures vides ne affichent aucun tableau à moins que les listes de données de départ ne soient activées. |
| `sources` | `smartrecruiters.enabled` | Non | `true` | Activer ou désactiver la source SmartRecruiters. |
| `sources` | `smartrecruiters.slugs` | Non | `[]` | Identifiants d’entreprise. La lecture est vide sauf si les listes de référence sont activées. |
| `sources` | `smartrecruiters.country` | Non | `""` | Un filtre par code pays ISO à deux lettres est appliqué avant que le lecteur ne récupère le contenu de l’annonce. |
| `sources` | `smartrecruiters.max_details` | Non | `40` | Le corps du contenu est récupéré pour chaque employeur après correspondance du titre. |
| `sources` | `workday.enabled` | Non | `true` | Activer ou désactiver l’accès à la source de Workday. |
| `sources` | `workday.boards` | Non | `[]` | `{tenant}.{host}/{site}` Entrées. La lecture est vide sauf si les listes de départ sont activées. |
| `sources` | `workday.pages` | Non | `3` | Les pages affichent 20 annonces par tableau. |
| `sources` | `workday.search` | Non | `true` | Demandez à chaque conseil d’administration de fournir un titre ; ce titre apparaîtra en bas de la liste. |
| `sources` | `workday.max_searches` | Non | `6` | Titres demandés par conseil d’administration. |
| `sources` | `workday.max_details` | Non | `15` | Nombre de corps de publication récupérés par balayage. |
| `sources` | `workday.max_boards` | Non | `40` | Les tableaux sont affichés en mode « seed ». |
| `sources` | `workday.states` | Non | `[]` | Filtre d’état. La valeur vide est dérivée de `search.location`. |
| `sources` | `personio.enabled` | Non | `true` | Activer ou désactiver la source Personio. Ne lit que les noms des pays associés à ces sources. |
| `sources` | `personio.tenants` | Non | `[]` | Sous-domaines de `{tenant}.jobs.personio.de`. La lecture ne retourne aucun résultat si les listes de référence ne sont pas activées. |
| `sources` | `recruitee.enabled` | Non | `true` | Activer ou désactiver la source des candidats. |
| `sources` | `recruitee.tenants` | Non | `[]` | Sous-domaines de `{tenant}.recruitee.com`. La lecture ne retourne aucun résultat si les listes de référence ne sont pas activées. |
| `sources` | `rippling.enabled` | Non | `true` | Activer ou désactiver la source de données “Rippling”. |
| `sources` | `rippling.boards` | Non | `[]` | Le programme « Board Slugs » effectue des analyses sur l’élément `api.rippling.com/platform/api/ats/v1/board/{board}/jobs`. Les lectures se révèlent inutiles si aucune liste de candidats n’est activée. |
| `sources` | `builtinnyc.enabled` | Non | `false` | Activer la source « Built In » réservée uniquement à New York. |
| `sources` | `builtinnyc.categories` | Non | `[]` | Les chemins de catégorie « Built In NYC », tels que `jobs/legal`. Les utilisations vides ne font appel qu’à des catégories prédéfinies lorsque les listes de référence sont activées. |
| `sources` | `builtinnyc.detail_pages` | Non | `false` | Lisez le texte complet de chaque publication depuis sa page détaillée. Built In met à l’épreuve ces pages après quelques demandes. |
| `sources` | `computrabajo.enabled` | Non | `false` | Activer Computrabajo pour les 18 pays d’Amérique latine qu’il dessert. |
| `sources` | `computrabajo.queries` | Non | `[]` | Titres demandés au conseil d’administration. Les cas vides utilisent les titres espagnols du secteur. |
| `sources` | `computrabajo.max_searches` | Non | `6` | Titres demandés par balayage. |
| `sources` | `computrabajo.max_details` | Non | `16` | Nombre de pages consultées lors d’une balayée. |
| `sources` | `locale_boards.enabled` | Non | `false` | Activer le conseil national qui dessert votre pays. Les nouveaux profils ATS implicites sélectionnent automatiquement un conseil disponible. |
| `sources` | `locale_boards.sites` | Non | `[]` | Restreindre les résultats aux tableaux que vous avez spécifiés. La case “Vide” sert à utiliser tous les tableaux pour le pays du profil. |
| `sources` | `locale_boards.queries` | Non | `[]` | Titres demandés pour chaque conseil d’administration. La case vide utilise les titres locaux du secteur. |
| `sources` | `locale_boards.max_searches` | Non | `6` | Titres demandés à chaque conseil lors de chaque étude. |
| `sources` | `locale_boards.max_details` | Non | `8` | Nombre de pages consultées lors d’une balayée. |
| `sources` | `free_api.enabled` | Non | `false` | Activer les six sources d’informations sans clé. |
| `sources` | `free_api.providers` | Non | `[]` | Les sources à lire : `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`. Sweepy ne lit aucune d’entre elles tant que vous n’en avez pas spécifiée une. |
| `sources` | `free_api.max_age_days` | Non | `0` | Supprimer les annonces plus anciennes que celle-ci. | `0` Conserver toutes les annonces.
| `sources` | `keyed_api.enabled` | Non | `false` | Activer les quatre agrégateurs à clés. |
| `sources` | `keyed_api.providers` | Non | `[]` | Agrégateurs à utiliser : `adzuna`, `jooble`, `usajobs`, `findwork`. Aucun ne fonctionne tant que vous n’avez pas spécifié leur nom. |
| `sources` | `keyed_api.results_per_title` | Non | `25` | Nombre de lignes demandées par titre. |
| `cache` | `enabled` | Non | `true` | Réutiliser les résultats de la recherche entre plusieurs analyses successives. |
| `cache` | `ttl_seconds` | Non | `3600` | Sweepy réutilise un résultat mis en cache. |
| `cache` | `path` | Non | `null` | Emplacement de la base de données en mémoire cache. `null` utilise `~/.sweepy/cache.db`. et `SWEEPY_CACHE_PATH` annule les deux. |
| `history` | `enabled` | Non | `true` | Cacher les annonces qui ont déjà été signalées lors des précédentes analyses. |
| `history` | `retention_days` | Non | `4` | Sweepy cache les annonces signalées avant qu’elles ne puissent réapparaître. |
| `history` | `match` | No | `"url+role"` | `url` ne correspond qu’à une adresse de publication identique. `url+role` correspond également au même titre, à la même entreprise et à la même localisation, mais sur un autre forum. |
| `history` | `path` | Non | `null` | Emplacement de la base de données historiques. `null` utilise `~/.sweepy/history.db`. et `SWEEPY_HISTORY_PATH` annule les deux. |
| `orchestrator` | `timeout_per_source_seconds` | Non | `180` | Une seconde peut s’écouler avant que Sweepy ne l’arrête. |
| `orchestrator` | `parallel_engines` | Non | `true` | Exécute la découverte ATS native et les moteurs optionnels en parallèle. |
| `orchestrator` | `engine_stagger_seconds` | Non | `3` | Délai avant le démarrage des moteurs optionnels en parallèle de la découverte native. |
| `orchestrator` | `circuit_breaker.failure_threshold` | Non | `5` | Si les échecs se produisent à plusieurs reprises consécutives, Sweepy ignore cette source. |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | Non | `30` | Le temps en secondes que Sweepy attend avant de réessayer une source qui a été ignorée. |
| `report` | `style` | Non | `"cards"` | Layout du rapport : `cards` ou `legacy`. |
| `report` | `cards_per_page` | Non | `6` | Des cartes sont placées sur chaque page PDF. |
| `report` | `max_cards` | Non | `24` | Le nombre maximal de cartes affichées est défini par la valeur de `0`. Toutes les correspondances sont visibles si cette valeur est atteinte ou inférieure. Le nombre de pages est déterminé par le plus petit des valeurs de `max_cards` et `max_postings`. |
| `report` | `max_postings` | Non | `300` | Plafond pour la liste des éléments qui sont inclus dans le fichier PDF. Les fichiers CSV et JSON contiennent toutes les lignes. |
| `report` | `destinations` | Non | `[]` | Dossiers supplémentaires qui reçoivent une copie des fichiers PDF et PNG. |
| `report` | `assessment` | No | `"agent"` | `agent` bloque la publication d’un rapport tant qu’au moins une carte contient des mots-clés en commun avec une autre carte. `keyword` autorise la publication de rapports sans que les agents n’aient à émettre de jugement. |
| `report` | `handoff` | Non | `true` | Ajoutez un lien de recherche prérempli pour chaque canal bloqué dans le PDF. |
| `report` | `handoff_titles` | Non | `2` | Les titres sont inscrits dans chaque lien de transfert. |
| `export` | `format` | Non | `"pdf,csv"` | N'importe quelle combinaison de `pdf`, `csv`, `json` et `png`, séparées par des virgules. |
| `export` | `output_dir` | Non | `"results"` | Fichier d’archive pour vos rapports. Sweepy le crée automatiquement s’il n’existe pas. |
| `export` | `tracking` | Non | `true` | Ajoutez les colonnes de suivi des emplois au fichier CSV : `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact` et `notes`. Sweepy conserve les valeurs que vous saisissez pour les futures analyses du même profil. Définissez `false` pour les données brutes uniquement. |
| `export` | `description_chars` | Non | `0` | Les caractères du texte publié sont enregistrés dans le fichier CSV (à l’index JSON) ; `0` enregistre l’intégralité de la publication. Un nombre positif indique la position d’une fin de phrase. |
| `export` | `timezone` | Non | `"local"` | L’heure affichée dans chaque fichier de rapport est en retard par rapport à l’heure réelle. La lettre `local` indique le modèle d’appareil utilisé ; `UTC` correspond à l’heure universelle coordonnée (Coordinated Universal Time). Le nom du fichier (représenté par `America/New_York`) correspond à la zone horaire concernée, tandis que l’offset (représenté par `-05:00`) permet de fonctionner sans recourir à une base de données de zones horaires. Sur Windows, les noms des fichiers nécessitent l’utilisation du paquet `tzdata`, qui est installé par Sweepy avec ses dépendances. |
| `report` | `currency_conversion.enabled` | Non | `true` | Affiche le montant du salaire indiqué dans l'annonce dans ta propre devise, à côté du montant indiqué dans l'annonce. |
| `report` | `currency_conversion.target` | Non | `""` | Code de devise pour le montant converti. Si tu laisses ce champ vide, c'est la devise du pays du profil qui est utilisée ; si le pays n'apparaît pas dans le tableau, la couche est désactivée. |
| `site_search` | `enabled` | Non | `true` | Active la portée « board » `site:` Continue la recherche. S'il n'y a pas de clé enregistrée, la couche ne fait rien. |
| `site_search` | `provider` | Non | `"brave"` | `brave`, `tavily`, ou `searxng`. |
| `site_search` | `base_url` | Non | `""` | Ton adresse SearXNG. Obligatoire uniquement pour `searxng`, qui ne nécessite aucune clé : l'URL fait office d'identifiant, elle reste donc dans le profil, tandis qu'une clé Brave ou Tavily est stockée dans le coffre-fort. |
| `site_search` | `cadence` | Non | `"weekly"` | À quelle fréquence la rotation avance-t-elle ? : `every_sweep`, `weekly`, ou `custom`. |
| `site_search` | `rotate_days` | Non | `7` | Nombre de jours entre chaque étape de rotation. Utilisé uniquement lorsque `cadence` c'est `custom`. |
| `site_search` | `queries_per_sweep` | Non | `0` | Limite du nombre de requêtes par balayage, `0` à `200`. `0` ça veut dire un passage complet à la cadence choisie, et un « cap » indique les paires qu'il a sautées. |
| `site_search` | `cache_hours` | Non | `24` | Le nombre d'heures pendant lesquelles une réponse à une recherche est réutilisée, `0` à `168`. |
| `log` | `console` | Non | `"grouped"` | `grouped` affiche les en-têtes d'étape et une ligne par groupe de sources vides, `verbose` affiche une ligne par source, carte et URL, et `quiet` affiche uniquement les en-têtes d'étape et le bloc de fermeture. |

:::tip
Les détails concernant les sources et les plateformes prises en charge figurent dans [Sources et plateformes](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md). Les règles de déclenchement qui y sont décrites expliquent comment `platforms.*` et `sources.*` fonctionnent ensemble. Les blocs optionnels `hirehunt`, `openroles` et `jobdrop` se trouvent également sous `sources`, et la [référence des commandes](https://pvega62.github.io/software/fr/docs/sweepy/reference/cli-reference.md) répertorie les indicateurs qui définissent leurs clés.
:::

## Paramètres internationaux

Ces paramètres définissent si une analyse couvre le marché local ou celui des États-Unis. Les [précautions relatives aux régions linguistiques](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) expliquent les différences à prendre en compte en dehors des États-Unis, et ce tableau décrit les modalités de fonctionnement de l’analyse.

| Paramètre d’installation | Ce qu’il définit | Remarques |
|:--------|:----------------|:------|
| `country` | Langue de la route, du portail, des données de démarrage et du titre | Accepte les valeurs `GB` ou `United Kingdom`. La valeur est déterminée à partir de `location` si cette dernière est omise. |
| `locations` | Chaque fois que le filtre par zone est utilisé, il prend le dessus sur le filtre défini par |`location`. Les moteurs de requête ont néanmoins besoin d’une réponse, qui est fournie par |`primary_location`.
| `radius_km` / `radius_miles` | Distance autour d’une ville ou d’un code postal | Un code postal nécessite une table correspondant au pays dans laquelle il est inscrit. Une ville identifiée par le numéro `radius_km` utilise la liste des villes préétablie. |
| `radius_unit` | `mi` ou `km` | Annule l’unité implicite par le nom de la clé. |
| `nationwide` | Vérifie si le filtre par zone est activé ou non. | `true` l’ignore complètement. La valeur par défaut est `true`, sauf lorsque la case correspondante dans le profil est laissée vide. |
| `sectors` | Liste des titres et liste des reconnaissances | Les [secteurs d’emploi](https://pvega62.github.io/software/fr/docs/sweepy/reference/sectors.md) énumèrent les 23 secteurs concernés. |
| `locale` | Langue du titre | Un code qui ne contient pas de bloc dédié à un secteur particulier, comme `it`, conserve les conventions anglaises. |

Les mêmes limites s’appliquent à tous les marchés. Le logiciel de traitement des salaires reconnaît trois symboles et cinq codes ; tout le reste est traité comme un élément non reconnu (indiqué par `USD`). Les filtres relatives aux horaires de travail (shift) et aux informations d’identification correspondent uniquement aux termes anglais. Ces limites sont détaillées dans la section [Précautions relatives aux paramètres régionaux](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md).

## Suivi des CV \{#resume-tracks\}

Une « piste » (track) est un CV personnalisé. Utilisez les pistes lorsque vous ciblez deux postes ou fonctions différentes et que vous souhaitez que chaque candidature soit évaluée en fonction du document correspondant.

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

Chaque entrée comporte quatre champs :

- La balise **`name`** identifie la piste concernée. Le rapport affiche cette étiquette ; écrivez donc une ou deux mots pour la décrire.
- **`path`** fait référence au PDF du CV de cette personne, ou au fichier correspondant à la référence **DOCX**.
- **`color`** définit la couleur de l’icône. Utilisez un code hexadécimal comme **`#1D4ED8`**, ou un nom de couleur comme **`navy`**.
- **`route_keywords`** détermine les annonces que Sweepy attribue à cette catégorie.

Sweepy classe chaque publication en fonction du chevauchement des mots-clés. Il compare les titres et les descriptions des publications avec les valeurs contenues dans `route_keywords` de chaque piste (track). Sweepy attribue la publication à la piste qui présente le plus grand nombre de correspondances. En cas d’égalité, il utilise la première piste de la liste.

:::tip
`route_keywords` Envoyer un CV, et le pourcentage de correspondance entre le CV et les offres n’est jamais modifié. Ajoutez les expressions réellement utilisées par chaque famille de postes dans leurs annonces.
:::

Omettre `tracks` ; Sweepy utilise `resume.path` comme une piste implicite.

## Synonymes pour « CV » \{#resume-synonyms\}

Les symboles `resume.synonyms` désignent des groupes de mots ayant le même sens. Dans Sweepy, chaque mot d’un groupe est considéré comme équivalent aux autres. La correspondance se fait donc dans les deux sens. Pour un guide complet sur la mise en forme, consultez la section [Ajout de termes spécifiques à un secteur](https://pvega62.github.io/software/fr/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms).

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

Un groupe doit contenir au moins deux éléments ; sinon, Sweepy l’ignorera. La correspondance entre les éléments se fait sans tenir compte de la casse et prend en charge les formes singulières et plurielles régulières. Le moteur de recherche reconnaît également des phrases entières. Par conséquent, si vous souhaitez que les éléments `legal research` et `legal researcher` soient pris en compte séparément, veuillez les lister comme tels.

Alex a écrit « `e-discovery` » dans son CV. Une annonce qui mentionne « `electronic discovery` » correspond maintenant à cette information, car ces deux termes appartiennent au même groupe.

:::tip
Créez un groupe chaque fois que vous constatez qu’un même terme est manqué deux fois dans le texte. Copiez l’expression exacte de l’annonce dans ce groupe, à côté de votre propre traduction.
:::

## Erreurs courantes de formatage

La plupart des profils non conformes sont dus à quelques erreurs courantes.

**Les chemins sous Windows nécessitent des barres obliques ou des doubles barres obliques.** La barre oblique simple est interprétée comme un caractère d’échappement ; un chemin du type `C:\Users\Alex` peut provoquer des problèmes lors de l’ouverture du fichier.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
L’existence d’une seule barre oblique inverse dans un chemin empêche Sweepy de lire correctement votre profil. Le guide d’installation utilise des barres obliques directes ; conservez donc ce format lorsque vous modifiez le fichier manuellement.
:::

**Les commentaires commencent par `#`.** Sweepy ignore tout ce qui suit `#` dans la même ligne. Utilisez les commentaires pour expliquer pourquoi une valeur est importante (comme dans l’exemple de profil).

**L’indentation définit la structure du fichier.** Indentez chaque niveau de texte de deux espaces. L’utilisation d’un tabuleau (tab) à n’importe quel endroit dans le fichier peut entraîner des problèmes avec les balises de commentaire.
