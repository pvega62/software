# Extraction de données depuis des sources et prise en charge des plateformes

> Examinez chaque source lue par Sweepy, le paramètre qui l’active, le fichier de départ associé, ainsi que le coût en demandes de chacune.

Sweepy dispose de quatre moteurs intégrés, de trois moteurs optionnels et de 79 tableaux derrière le sélecteur. Les lecteurs employeurs ouvrent des systèmes de suivi des candidats (ATS) et Built In NYC, tandis que 21 lecteurs couvrent les sites d'offres d'emploi nationaux. Les flux sans clé publient JSON, et quatre agrégateurs nécessitent une clé gratuite. Cette page documente chaque source ainsi que le paramètre qui l'active.

## Moteurs intégrés

| Moteur | Ce qu'il lit | Clé requise | Demandes par balayage |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri, BDJobs | Aucune | Une par titre par tableau |
| `ats` | Tableaux employeurs, Computrabajo, tableaux nationaux | Aucune | Une par tableau ou employeur |
| `free_api` | Flux publics qui retournent JSON | Aucune | Une par flux |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | Une clé gratuite par fournisseur | Une par titre par fournisseur |

`sources.enabled` liste les moteurs à exécuter. Omettez la clé et Sweepy exécute `jobspy` ainsi que les lecteurs ATS natifs :

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
```

## Tableaux employeurs

Les neuf lecteurs ATS ouvrent directement un système de carrières, et chacun d'eux appelle un point de terminaison public, de sorte qu'aucun compte, navigateur ni proxy n'intervient dans la demande. Built In NYC lit plutôt une plateforme d'offres d'emploi publique.

| Lecteur | Clé de configuration | Fichier de semences | Point de terminaison | Comportement par pays |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs?content=true` | Les semences non étiquetées répondent à chaque profil |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | Les semences non étiquetées répondent à chaque profil |
| Lever | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | Les semences non étiquetées répondent à chaque profil |
| Workable | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | Les semences non étiquetées répondent à chaque profil |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` filtres avant le chargement du corps |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | Lit uniquement les pays nommés dans ses semences |
| Recruitee | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | Lit uniquement les pays nommés dans ses semences |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | Lit uniquement les pays nommés dans ses semences |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | Une semence se termine par `US`, `CA` ou `ALL` |
| Built In NYC | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | New York uniquement |

Chaque lecteur prend son propre drapeau `enabled`, une liste de semences et un budget de détails :

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  greenhouse:
    enabled: true
    boards: ["databricks", "gitlab", "cloudflare"]
    discovery: standard   # broad adds 619 bundled slugs
    concurrency: 1
  smartrecruiters:
    enabled: true
    slugs: ["SGS", "Aramark"]
    country: us
    max_details: 40
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### Comment fonctionnent les semences et les étiquettes de pays

Chaque ligne de semence peut se terminer par une note `#`. Sweepy lit la note pour le nombre de publications ayant validé la ligne ainsi que pour un pays de deux lettres en fin de ligne, et ignore le reste.

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **Une liste vide utilise par défaut le fichier de semences curaté.** `boards: []` lit le fichier. Une liste nommée le remplace.
- **Le filtre de pays sélectionne les lignes.** Un profil `GB` lit les lignes `GB` ainsi que les lignes `ALL`, de sorte qu'un balayage à Londres ne consulte jamais un tableau de Berlin.
- **Une ligne Workday non étiquetée est interprétée comme `US`.** Une ligne non étiquetée sur les neuf autres lecteurs s'applique à chaque profil.
- **Les pools récoltés élargissent la liste curatée.** `merge_harvested` ajoute des entrées `{reader}_harvested.txt` pour le pays du profil. Il supprime une ligne de pool non étiquetée lorsque le profil définit un pays, car un tableau inconnu entraîne une demande que le filtre de zone rejette ensuite.
- **Workday a besoin d'une liste de candidats.** Comme aucun annuaire public n'existe, `data/sources/workday_candidates.txt` regroupe 278 employeurs répartis sur 17 secteurs. `python tools/probe_workday_seeds.py --merge` vérifie chacun d'eux en direct et enregistre les tableaux qui ont répondu.

Workday échange des demandes contre une couverture :

| Paramètre | Valeur par défaut | Ce que cela modifie |
|:--------|:--------|:----------------|
| `boards` | `[]` | La valeur vide lit les 36 semences vérifiées, en commençant par le plus grand tableau |
| `pages` | 3 | 20 publications par page, soit 60 lignes par tableau |
| `search` | `true` | Demande au tableau un titre, qui recherche les publications des centaines de lignes plus bas |
| `max_searches` | 6 | Titres demandés par tableau |
| `max_details` | 15 | Corps de publication récupérés par balayage |
| `max_boards` | 40 | Tableaux lus en mode seed |
| `states` | `[]` | Le mode vide dérive l'état à partir de `search.location` |

### Computrabajo

Un site par pays d'Amérique latine, soit 18 au total. Le lecteur construit le sous-domaine à partir du pays du profil. Un profil londonien le contourne. Chaque carte indique l'employeur, la ville et la rémunération. Chaque page de publication publie une `schema.org` JobPosting avec le corps complet.

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## Tableaux nationaux

21 lecteurs couvrent 15 pays. Chaque tableau ne répond que pour son propre marché, et tout le bloc est désactivé par défaut. Un profil américain le contourne.

| Clé | Tableau | Marché |
|:----|:------|:-------|
| `reed` | Reed | Grande-Bretagne |
| `ba` | Arbeitsagentur Jobsuche | Allemagne |
| `jobtech` | Arbetsformedlingen | Suède |
| `mcf` | MyCareersFuture | Singapour |
| `bayt` | Bayt | Émirats arabes unis |
| `jobbank` | Job Bank Canada | Canada |
| `talentca` | Talent.com Canada | Canada |
| `elempleo` | Elempleo | Colombie |
| `empregos` | Empregos.com.br | Brésil |
| `mjm:ng` | MyJobMag | Nigéria |
| `mjm:ke` | MyJobMag | Kenya |
| `mjm:za` | MyJobMag | Afrique du Sud |
| `jbm:ng` | Jobberman | Nigéria |
| `jbm:gh` | Jobberman | Ghana |
| `jwk` | Jobweb Kenya | Kenya |
| `cj` | CareerJunction | Afrique du Sud |
| `tnj` | Tanitjobs | Tunisie |
| `jobswa` | Jobs WA | Australie-Occidentale |
| `qldjob` | SmartJobs Queensland | Queensland |
| `ethical` | Ethical Jobs | Australie |
| `nzgovt` | NZ Government Jobs | Nouvelle-Zélande |

```yaml title="profiles/london.yaml"
sources:
  locale_boards:
    enabled: true
    sites: []          # empty uses every board for the profile country
    queries: []        # empty uses the sector's local titles
    max_searches: 6
    max_details: 8
    detail_pages: true
```

Tant que le bloc est désactivé, le journal signale le tableau qui dessert votre marché :

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

L'assistant répertorie tous les tableaux nationaux du pays du profil, chacun avec son étiquette de région. Un profil de Sydney voit Jobs WA (WA), Ethical Jobs (AU) et SmartJobs Queensland (QLD). Au moment de la recherche, le filtre de région ne lit que le tableau qui couvre la ville : Ethical Jobs s'exécute, et le journal signale que les deux tableaux d'État sont ignorés.

![Le groupe de tableaux nationaux de l'assistant pour l'Australie, répertoriant Jobs WA avec l'étiquette WA, Ethical Jobs avec l'étiquette AU, et SmartJobs Queensland avec l'étiquette QLD](../screenshots/sweepy-13-national-boards.png)

`mcf`, `bayt`, `nzgovt` et `jobswa` nécessitent un traitement spécial, et chaque lecteur gère son propre cas. `mcf`, `bayt` et `nzgovt` prolongent le délai d'attente, et `jobswa` publie cinq champs cachés et répond avec un Flux Turbo. Un tableau qui renvoie une vérification de bot soulève une erreur nommée plutôt que de signaler un marché vide. [Précautions relatives aux régions](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) énumère les particularités propres à chaque tableau.

## Flux gratuits

Ces points de terminaison publient JSON sans clé :

| Fournisseur | Tableau |
|:---------|:------|
| `remotive` | Remotive |
| `remoteok` | RemoteOK |
| `arbeitnow` | Arbeitnow |
| `jobicy` | Jobicy |
| `himalayas` | Himalayas |
| `working_nomads` | Working Nomads |

```yaml title="profiles/remote.yaml"
sources:
  free_api:
    enabled: true
    providers: [jobicy, remoteok, working_nomads]
    max_age_days: 0    # 0 keeps every posting
```

Le bloc est désactivé par défaut car chaque flux publie une courte fenêtre de dates. Une demande par flux par balayage, et un flux qui cesse de répondre enregistre un saut.

## Agrégateurs avec clé \{#keyed-aggregators\}

Adzuna, Jooble, USAJobs et Findwork délivrent chacun une clé gratuite. Chaque clé provient d'une variable d'environnement plutôt que du profil, ce qui évite que les identifiants ne se retrouvent dans un fichier partagé.

| Fournisseur | Variables | S'applique à |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19 pays, chacun disposant de son propre index |
| `jooble` | `JOOBLE_API_KEY` | Tout pays |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | Recrutement fédéral des États-Unis |
| `findwork` | `FINDWORK_API_TOKEN` | Tout pays |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

Un fournisseur que vous activez sans sa clé interrompt le balayage avant la première demande et nomme la variable. `sweepy --check-keys` affiche les clés présentes dans votre environnement, et `sweepy --check-keys --live` demande à chaque service trois lignes réelles.

Adzuna interroge l'index pour le pays du profil. En dehors de ses 19 pays, le lecteur passe outre Adzuna et enregistre `no site for NG`. Il ne bascule pas vers l'index américain.

## Moteurs d'agrégation

`jobspy` lit huit plateformes via `python-jobspy` :

| Plateforme | Portée |
|:------|:------|
| LinkedIn | Monde entier |
| Indeed | Un site par pays pour 71 des 252 pays |
| Glassdoor | Uniquement aux États-Unis |
| ZipRecruiter | États-Unis uniquement |
| Google Jobs | Là où le pays du profil dispose d'un site |
| Bayt | Moyen-Orient |
| Naukri | Inde |
| BDJobs | Bangladesh |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: true
```

### Moteurs optionnels \{#optional-engines\}

Les moteurs optionnels s'installent indépendamment. Chacun ajoute des boards au lieu de remplacer un moteur intégré :

| Moteur | Boards | Avant l'installation |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn, Indeed, Naukri, Shine, Internshala, Unstop, Google Careers, Amazon, Meta, Apple, Netflix, Microsoft | Aucun |
| `openroles` | Boards Greenhouse, Lever, Ashby et Workday que vous nommez | Une `companies` liste |
| `jobdrop` | 33 boards, dont Google, Wellfound, iCIMS, Dice et USAJobs | `--allow-engine-conflicts` en plus de JobSpy |

```powershell title="Terminal - terminal"
sweepy --install-engines all
```

L'ensemble `all` omet JobDrop, qui fixe `curl-cffi<0.8` tandis que JobSpy nécessite `curl_cffi>=0.16.2`. Installez-le seul :

```powershell title="Terminal - terminal"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

L'option **Télécharger les moteurs de tâches** du guide de configuration exécute les mêmes installations. Ensuite, répertoriez le moteur sous `sources.enabled` et définissez ses options :

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## Règles de contrôle d'accès

Un lecteur s'exécute lorsque les deux commutateurs sont activés :

1. `sources.enabled` nomme son moteur, ou le profil omet la clé et Sweepy exécute `jobspy` ainsi que `ats`.
2. `sources.<reader>.enabled` est vrai et `platforms.<reader>` est vrai, dans la mesure où les deux existent.

Les deux ont pour valeur par défaut true. Le bloc `platforms` subsiste pour les profils écrits avant que `sources` n'ait enrichi ses graines, et les nouveaux profils devraient écrire `sources`.

Built In NYC et Glassdoor rompent ce schéma :

- **Built In NYC** ne possède aucune clé `platforms.builtinnyc`, donc `sources.builtinnyc.enabled` décide seul.
- **Glassdoor** parcourt `python-jobspy` et respecte `sources.jobspy.glassdoor`. Aucune clé `platforms.glassdoor` n'existe.

## Plateformes personnalisées

Enregistrez une board pour laquelle Sweepy ne dispose pas de lecteur sous `platforms.custom`. Le moteur compare chaque lien d'emploi qu'il découvre avec vos domaines et envoie une correspondance vers son propre répertoire de rapports.

```yaml title="profiles/paralegal_nyc.yaml"
platforms:
  custom:
    - name: "LawCrossing"
      domain: "lawcrossing.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true
```

| Champ | Obligatoire | Ce qu'il fait |
|:------|:--------:|:-------------|
| `name` | **Oui** | L'étiquette Sweepy affichée dans les rapports |
| `domain` | **Oui** | Le domaine ou le chemin comparé à chaque lien de poste |
| `enabled` | Non | `false` conserve l'entrée et saute la correspondance |

## Coût de la demande

Un balayage entraîne une demande par tableau ou employeur, plus une par titre sur un moteur de requête. Chaque budget découle de cette répartition :

- `max_queries` (12) limite les titres par localisation.
- `max_query_pairs` (12) limite le produit des titres et des localisations.
- `max_searches` (6) limite les titres par tableau national et par tableau Workday.
- `max_details` limite les récupérations du corps par lecteur.

Une sélection de 23 secteurs envoie environ 190 titres. Le budget de requête envoie 12 et les 178 autres reconnaissent encore des annonces provenant des lecteurs de tableau, ce qui coûte une demande par employeur quel que soit le titre. Le journal l'indique :

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` définit l'intervalle de pause entre les demandes et vaut par défaut 0,2 seconde. Les listes de départ plus petites s'achèvent plus rapidement ; éliminez donc d'abord celles-ci lorsque le balayage semble lent.

## Compatibilité avec la plateforme

Sweepy lit HTML et JSON sans navigateur headless.

| Type de plateforme | Exemples | Compatibilité | Précautions |
|:--------------|:---------|:--------------|:--------|
| **ATS public JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **Entièrement pris en charge** | Un seul payload fournit le titre et le lieu. Greenhouse, Ashby, Lever, Workable, Personio et Recruitee retournent également le corps. SmartRecruiters et Workday le récupèrent séparément, limité par `max_details`. Rippling évalue sur le titre jusqu'à ce qu'un backfill lise la page |
| **Serveur-rendered HTML** | Built In NYC, Reed, Bayt, CareerJunction | **Pris en charge** | Le corps d'une publication peut nécessiter une deuxième demande, limitée par `max_details` |
| **Portails protégés par authentification** | Handshake, intranets d'entreprise | **Non pris en charge** | Ces portails nécessitent des cookies de session ou des identifiants SSO |
| **Bacs à offres protégés par bot** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **Refusé** | Une erreur nommée remplace un résultat vide, et le bac reste hors de portée par conception |

Un bac sans lecteur apparaît néanmoins dans un rapport lorsque l'agrégateur l'inclut. Enregistrez son domaine sous `platforms.custom` pour acheminer ces publications vers leur propre répertoire.
