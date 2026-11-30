# Référence de la configuration du profil

> Consultez toutes les paramètres acceptés par un profil Sweepy, y compris les filtres de recherche, les sources d’offres d’emploi, le format des rapports et les formats d’exportation.

Cette page liste tous les paramètres acceptés par un profil Sweepy. Gardez-la ouverte pendant que vous modifiez votre profil. Pour une démarche guidée, consultez [Configuration de Sweepy](https://pvega62.github.io/software/fr/docs/sweepy/setup.md).

## Où se trouvent les profils ?

Commencez par le fichier `profiles/` ou par un modèle préétabli. Copiez un modèle, renommez-le, puis modifiez ses valeurs.

Un profil contient toute votre configuration. Créez autant de profils que vous le souhaitez (un pour chaque ville ou famille de rôles). Sweepy conserve l’état de vos recherches en dehors du profil, dans la mémoire cache, la base de données d’historique, ainsi que dans les dossiers `config.sample.yaml` et `profiles/paralegal_nyc.yaml`.

```powershell title="Terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

Utilisez des espaces pour l’indentation ; les tabulations ne sont pas acceptées. Une seule tabulation peut rendre tout le profil illisible.

```powershell title="Terminal"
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

  # Your target market.
  location: "New York, NY"

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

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
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "SmartRecruiters"
      domain: "smartrecruiters.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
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
  max_cards: 24           # 0 or less shows every match
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## Chaque paramètre de configuration

Sweepy utilise les valeurs par défaut pour les paramètres que vous n’avez pas spécifiés. Sweepy a néanmoins besoin des valeurs `search.titles`, `search.location` et `resume.path` pour retourner des résultats utiles.

| Section | Clé | Obligatoire | Par défaut | Description |
|:--------|:----|:--------:|:-------:|:------------|
| Niveau supérieur | `name` | Non | `"Job Seeker"` | Votre nom. Apparaît dans le en-tête du rapport PDF. |
| Niveau supérieur | `debug` | Non | `false` | Sélectionnez `true` pour enregistrer des journaux de débogage rotatifs dans `logs/`. |
| `search` | `titles` | Oui | `[]` | Les titres de poste ciblés. Sweepy recherche tous ces titres en même temps. |
| `search` | `location` | Oui | `""` | Votre marché cible, écrit sous la forme de `"City, State"`. |
| `search` | `remote_only` | Non | `false` | Sélectionnez `true` pour ne conserver que les postes à distance. |
| `search` | `include_hybrid` | Non | `true` | Sélectionnez `false` pour exclure les postes hybrides. |
| `search` | `min_salary` | Non | `0` | Plafond salarial annuel. La valeur `0` désactive ce filtre. |
| `search` | `salary_from_description` | Non | `true` | Lisez les fourchettes de salaires à partir du texte de l’annonce si celle-ci n’est pas structurée. Sélectionnez `false` pour utiliser uniquement les champs structurés. |
| `resume` | `path` | Oui | `""` | Chemin vers votre fichier de CV en PDF ou Word (DOCX). Sweepy lit le contenu pour l’évaluation, et l’outil MCP`get_jobs` transmet ce texte à votre assistant. |
| `resume` | `must_have_skills` | Non | `[]` | Les termes qui reçoivent le poids de notation le plus élevé. |
| `resume` | `keywords_weight` | Non | `1.0` | Facteur multiplicateur pour les correspondances de compétences ; des valeurs plus élevées récompensent les chevauchements. |
| `resume` | `synonyms` | Non | `[]` | Groupes de termes interchangeables. Voir [Synonymes de CV](#synonymes-pour-résumé). |
| `resume` | `tracks` | Non | `[]` | Un CV par famille de postes. Voir [Traces de CV](#traces-de-résumés). |
| `resume.tracks[]` | `name` | Oui | n/a | Étiquette affichée sur le rapport et dans l’icône de la trace. |
| `resume.tracks[]` | `path` | Oui | n/a | Chemin vers le PDF du CV de cette trace ou le fichier DOCX. |
| `resume.tracks[]` | `color` | Non | `#1D4ED8` | La couleur de l’insigne est indiquée sous forme de code hexadécimal ou de nom de couleur, par exemple `navy`. |
| `resume.tracks[]` | `route_keywords` | Non | `[]` | Mots-clés qui associent un poste à cette trace. |
| `platforms` | `greenhouse` | Non | `true` | Effectuer des recherches avec Greenhouse. |
| `platforms` | `ashby` | Non | `true` | Effectuer des recherches avec Ashby. |
| `platforms` | `lever` | Non | `true` | Effectuer des recherches avec Lever. |
| `platforms` | `workable` | Non | `true` | Effectuer des recherches avec Workable. |
| `platforms` | `aggregators` | Non | `false` | Exécutez des agrégateurs de données gratuits tels que Remotive et Adzuna. |
| `platforms` | `custom` | Non | `[]` | Domaines pour les systèmes de suivi des candidats (ATS). Chaque entrée nécessite les informations `name`, `domain` et `enabled`. |
| `sources` | `jobspy.linkedin` | Non | `true` | Effectuez des recherches sur LinkedIn via `python-jobspy`. |
| `sources` | `jobspy.indeed` | Non | `true` | Effectuez des recherches sur Indeed via `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | Non | `true` | Effectuez des recherches sur Glassdoor via `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | Non | `true` | Effectuez des recherches sur ZipRecruiter via `python-jobspy`. |
| `sources` | `greenhouse.enabled` | Non | `true` | Activez ou désactivez la source Greenhouse. |
| `sources` | `greenhouse.boards` | Non | `[]` | Tokens de gestion du système Greenhouse. En l’absence de tokens, utilisez la valeur par défaut `data/sources/greenhouse_boards.txt`. |
| `sources` | `ashby.enabled` | Non | `true` | Activez ou désactivez la source Ashby. |
| `sources` | `ashby.orgs` | Non | `[]` | Identifiants organisationnels liés à Ashby. En l’absence d’identifiants, utilisez la valeur par défaut `data/sources/ashby_orgs.txt`. |
| `sources` | `lever.enabled` | Non | `true` | Activez ou désactivez la source Lever. |
| `sources` | `lever.companies` | Non | `[]` | Tokens de gestion de la société Lever. En l’absence de tokens, utilisez la valeur par défaut `data/sources/lever_companies.txt`. |
| `sources` | `workable.enabled` | Non | `true` | Activer ou désactiver la source utilisable. |
| `sources` | `workable.slugs` | Non | `[]` | Identifiants d’utilisateur pour les comptes. En l’absence de valeur, utiliser automatiquement `data/sources/workable_slugs.txt`. |
| `sources` | `builtinnyc.enabled` | Non | `true` | Activer ou désactiver la source “Built In NYC”. |
| `sources` | `builtinnyc.categories` | Non | `[]` | Les chemins de catégorie intégrés à NYC, tels que `jobs/legal`. En l’absence de chemin spécifié, la valeur par défaut est `data/sources/builtin_categories.txt`. |
| `sources` | `builtinnyc.detail_pages` | Non | `false` | Lire le texte complet de chaque publication depuis sa page détaillée. “Built In” effectue plusieurs demandes successives pour ces pages ; “Sweepy” en récupère une seule à la fois et s’arrête dès la première réponse. Les informations sur l’entreprise, l’emplacement et le salaire sont toujours affichées. |
| `sources` | `enabled` | Non | `["jobspy", "ats"]` | Logiciels à utiliser. Ajoutez `hirehunt`, `openroles`, `jobdrop` ou `apify` après avoir installé chacun d’eux. Voir [Sources et plateformes](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.sites` | Non | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | Afficher les annonces sous forme de liste. Cette option a priorité par rapport aux valeurs booléennes définies dans `jobspy.linkedin`. |
| `sources` | `jobspy.fetch_descriptions` | Non | `true` | Récupérer le texte complet de la publication pour l’évaluation. Définir `false` pour des analyses plus rapides avec des scores plus faibles. |
| `sources` | `jobspy.proxies` | Non | `[]` | Cibles proxy définies selon la syntaxe de `user:pass@host:port`. Les informations de connexion au proxy restent sur votre ordinateur. |
| `sources` | `jobspy.user_agent` | Non | `null` | Agent utilisateur pour les demandes à “JobSpy”. Laissez cette valeur par défaut. |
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
| `report` | `max_cards` | Non | `24` | Le nombre maximal de cartes ; moins de `0` montre toutes les correspondances. |
| `report` | `destinations` | Non | `[]` | Dossiers supplémentaires qui reçoivent une copie des fichiers PDF et PNG. |
| `report` | `assessment` | Non | `"agent"` | `agent` bloquent la création d’un rapport tant qu’au moins une des cartes contient une même expression-clé. Le bloc `keyword` permet la création de rapports sans aucune évaluation par un agent. |
| `export` | `format` | Non | `"pdf,csv"` | Une combinaison de `pdf`, `csv`, `json` et `png`, séparées par des virgules. |
| `export` | `output_dir` | Non | `"results"` | Un dossier pour vos fichiers de rapport est créé automatiquement par Sweepy en cas d’absence. |
| `export` | `tracking` | Non | `true` | Ajoutez les colonnes nécessaires au suivi des tâches au fichier CSV (`date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact`, `notes`). Sweepy conserve les valeurs que vous saisissez pour les futures analyses du même profil. La case `false` est réservée aux données brutes uniquement. |
| `export` | `description_chars` | Non | `1000` | Les caractères du texte publié sont sauvegardés dans le fichier CSV et dans le dossier JSON. Sweepy coupe le texte à la fin de chaque phrase ; le fichier `0` conserve l’intégralité du contenu publié. |
| `export` | `timezone` | Non | `"local"` | L’heure affichée dans chaque fichier de rapport est en retard par rapport à l’heure réelle. `local` suit les paramètres de l’appareil ; `UTC` utilise l’heure universelle coordonnée (Coordinated Universal Time). Un nom de zone comme `America/New_York` est associé à cette heure, ainsi qu’un décalage horaire spécifié par `-05:00`, qui fonctionne sans recourir à une base de données horaires. Sur Windows, les noms des fichiers nécessitent l’utilisation du paquet `tzdata`, qui est installé par Sweepy avec ses dépendances. |

:::tip
Les détails sur les sources et le support des plateformes sont disponibles à [Sources et plateformes](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md). Les règles d’accès expliquent comment `platforms.*` et `sources.*` fonctionnent ensemble. Les blocs optionnels `hirehunt`, `openroles`, `jobdrop` et `apify` se trouvent également sous la section `sources`, et la [référence des commandes](https://pvega62.github.io/software/fr/docs/sweepy/reference/cli-reference.md) énumère les paramètres (« flags ») qui les configurent.
:::

## Traces de résumés

Une trace est un résumé nommé. Utilisez les traces lorsque vous visez deux rôles ou titres différents et souhaitez que chaque offre soit évaluée par rapport au bon document.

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

## Synonymes pour “Résumé”

`resume.synonyms` contient des groupes de mots ayant le même sens. Sweepy traite tous les mots d’un groupe de manière égale lors de la recherche de correspondances. Pour plus de détails sur la syntaxe, consultez [Ajout de termes spécifiques à un secteur](https://pvega62.github.io/software/fr/docs/sweepy/guides/resume-tips.md#ajout-de-termes-spécifiques-au-secteur).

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
