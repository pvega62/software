# Sources de scraping et prise en charge des plateformes

> Examinez les moteurs de recherche de Sweepy, les paramètres de la plateforme pour les recruteurs (employer-board), les listes de références optionnelles, ainsi que les coûts des demandes d’information.

Sweepy dispose de quatre moteurs intégrés, de trois moteurs optionnels, ainsi que de 79 plateformes de recrutement accessibles via un outil de sélection. Les utilisateurs employeurs peuvent accéder à des systèmes de suivi des candidats (ATS – Applicant Tracking Systems), ainsi qu’à des plateformes de recrutement telles que Built In NYC et Sweepy ; 21 autres plateformes nationales sont également prises en charge. Les données sont publiées sans nécessité de clé d’accès spécifique ( JSON), tandis que quatre agrégateurs proposent des listes de postes gratuites. Sweepy n’a pas besoin d’aucune liste d’employeurs préinstallée pour fonctionner : les identifiants des plateformes suffisent pour y accéder directement. L’option `sources.seed_lists.enabled` permet d’accéder à des listes de postes sélectionnées manuellement.

## Moteurs intégrés

| Engine | Ce qu’il lit | Clé requise | Demandes par balayage |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri, BDJobs | Aucun | Un lien par poste pour chaque plateforme |
| `ats` | Plateformes d’emploi, Computrabajo, plateformes nationales | Aucun | Une pour chaque plateforme ou employeur |
| `free_api` | Les flux publics qui retournent des données JSON | Aucun | Un flux par fois |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | Une clé gratuite par fournisseur | Une clé par poste pour chaque fournisseur |

`sources.enabled` liste les moteurs de recherche à exécuter. Lorsque vous l’omettez, Sweepy active JobSpy ainsi que tous les réseaux d’offres d’emploi nationaux correspondant au pays de recherche. Les lecteurs de systèmes de gestion des candidatures (ATS) des employeurs sont également activés si vous spécifiez ces réseaux ou choisissez des listes de recrutement sélectionnées.

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false
```

## Panneaux d’offres d’emploi

Les neuf lecteurs ATS ouvrent directement le système de recrutement, et chacun d’eux envoie une demande à un point de terminaison (endpoint) public ; aucun compte utilisateur, navigateur ni proxy n’intervient dans ce processus. Built In NYC, quant à lui, consulte directement les annonces publiées sur des plateformes de recrutement externes. Les listes de postes disponibles par défaut ne sont pas affichées ; pour les inclure, il suffit d’indiquer le nom de la plateforme d’emploi dans le profil ou d’utiliser le code `sources.seed_lists.enabled: true`.

| Lecteur | Clé de configuration | Liste de points de départ optionnelle | Point de terminaison | Comportement par pays |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs` | Lit d'abord l'annonce et récupère `/jobs/{id}` uniquement pour les titres correspondants |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | Les “seeds” non étiquetés répondent à chaque profil. |
| Levier | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | Les “seeds” non étiquetés répondent à chaque profil. |
| Facile à utiliser | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | Les réponses générées par le système répondent à chaque profil |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` les filtres avant la récupération du corps, et `sectors` réduit le nombre d'employeurs |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | Ne lit que les pays dont le nom est spécifié dans les données fournies. |
| Recruté(e) | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | Ne lit que les pays dont le nom est mentionné dans les données fournies. |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | Ne lit que les noms des pays correspondant aux « semences » fournies. |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | Une graine se termine par `US`, `CA` ou `ALL`. |
| Construit à New York | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | Exclusivement à New York |

Chaque lecteur prend en charge son propre indicateur `enabled`, des identifiants de sites facultatifs et un budget de détails :

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  seed_lists:
    enabled: false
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
    sectors: ["53"]       # affiche uniquement les employeurs classés dans le secteur 53
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### Listes de points de terminaison et étiquettes de pays

Les fichiers situés sous `data/sources/` contiennent des noms d’employeurs facultatifs et des chemins de catégories Built In NYC. Les listes cibles vides ne les chargent jamais, sauf si le profil définit `sources.seed_lists.enabled: true`. Les identifiants de sites explicites et les chemins de catégories Built In s’exécutent sans ce paramètre. La recherche étendue Greenhouse reste un choix explicite distinct : `discovery: broad` lit sa liste étendue intégrée.

Chaque ligne numérotée peut se terminer par une note de type `#`. Sweepy interprète cette note pour compter le nombre de publications associées à cette ligne, ainsi que le nom du pays (indiqué par deux lettres), et ignore le reste du contenu de la ligne.

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- Le commutateur « Seed-list » contrôle les options de remplacement (« fallbacks »). Si vous sélectionnez la valeur `sources.seed_lists.enabled: true`, vous pourrez consulter les listes d’employeurs ainsi que les catégories préétablies par Built In NYC. Si vous laissez cette option définie sur « false », seules les identifiants des comités (board IDs) et les chemins des catégories seront utilisés.
- Une liste nommée a la priorité. Lorsque le lecteur dispose d’identifiants (IDs), il les utilise au lieu de la liste régulière préparée à l’avance.
- Le système de gestion des données sélectionne les lignes appropriées. Un profil défini par la valeur `GB` lit à la fois les lignes désignées par la valeur `GB` et les lignes désignées par la valeur `ALL` ; par conséquent, une requête provenant de Londres ne consulte jamais les données stockées pour Berlin.
- Une ligne de Workday non étiquetée est représentée par `US`. Une ligne non étiquetée sur les neuf autres lecteurs s’applique à tous les profils.
- Les pools de données collectées n’ajoutent des éléments à la liste sélectionnée que si cette fonctionnalité est activée. L’option `merge_harvested` permet d’ajouter `{reader}_harvested.txt` entrées pour le pays spécifié dans le profil ; en revanche, une ligne correspondant à un pool de données non étiqueté est supprimée lorsque le profil définit un pays précis.
- **Workday a besoin d’une liste de candidats.** Comme il n’existe aucun répertoire public, `data/sources/workday_candidates.txt` contient les informations de 278 employeurs répartis dans 17 secteurs. `python tools/probe_workday_seeds.py --merge` vérifie l’existence réelle de chacun d’eux et compile la liste des entreprises qui ont répondu.

Workday échange des demandes d’assurance couverture (requests for coverage).

| Paramètre | Valeur par défaut | Ce que cela change |
|:--------|:--------|:----------------|
| `boards` | `[]` | La fonction “Empty” ne lit aucune liste d’employeurs à moins que les listes de référence (“seed lists”) ne soient activées ; en mode “seed” activé, jusqu’à 36 listes vérifiées sont lues, en commençant par les plus importantes. |
| `pages` | 3 | 20 annonces par page, soit 60 lignes par tableau. |
| `search` | `true` | Demande au conseil d’administration un titre ; ce dernier trouve la réponse dans une publication située plusieurs centaines de lignes plus bas. |
| `max_searches` | 6 | Titres demandés par conseil d’administration |
| `max_details` | 15 | Nombre de corps de message récupérés à chaque balayage. |
| `max_boards` | 40 | Les panneaux sont lus en mode « seed ». |
| `states` | `[]` | La valeur « Empty » est dérivée de la valeur contenue dans `search.location`. |

### Computrabajo

Un site par pays d’Amérique latine, soit un total de 18 sites. Le lecteur génère le sous-domaine en fonction du pays indiqué dans le profil. Le profil de Londres est exclu de cette règle. Chaque fiche présente l’employeur, la ville et le salaire. Chaque page d’annonce publie une entrée de type `schema.org` contenant le texte complet de l’annonce d’emploi.

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## Conseils nationaux

24 lecteurs couvrent 16 marchés. Chaque tableau ne concerne que son propre marché. Une configuration ATS implicite active les tableaux disponibles pour le pays de recherche. Si tu configures `sources.enabled` toi-même, n'oublie pas d'inclure `ats` et définis `sources.locale_boards.enabled: true` pour consulter les tableaux nationaux.

| Clé | Tableau | Marché | Périmètre |
|:----|:------|:------- |:------|
| `reed` | Reed | Grande-Bretagne | Pays |
| `ba` | Agence d’emploi pour la recherche d’emploi | Allemagne | Pays |
| `jobtech` | Arbetsformedlingen | Suède | Pays |
| `mcf` | MyCareersFuture | Singapour | Pays |
| `bayt` | Bayt | Émirats arabes unis | Pays |
| `jobbank` | Job Bank Canada | Canada | Pays |
| `talentca` | Talent.com Canada | Canada | Pays |
| `eluta` | Eluta | Canada | Pays |
| `alberta` | Alberta Job Postings | Alberta | Province : `AB` seulement |
| `bandana` | Bandana | États-Unis | Pays, et il faut une ville qui puisse être identifiée |
| `elempleo` | Elempleo | Colombie | Pays |
| `empregos` | Empregos.com.br | Brésil | Pays |
| `mjm:ng` | MyJobMag | Nigeria | Pays |
| `mjm:ke` | MyJobMag | Kenya | Pays |
| `mjm:za` | MyJobMag | Afrique du Sud | Pays |
| `jbm:ng` | Jobberman | Nigeria | Pays |
| `jbm:gh` | Jobberman | Ghana | Pays |
| `jwk` | Jobweb Kenya | Kenya | Pays |
| `cj` | CareerJunction | Afrique du Sud | Pays |
| `tnj` | Tanitjobs | Tunisie | Pays |
| `jobswa` | Emplois en Australie-Occidentale | Australie-Occidentale | Région : `WA` seulement |
| `qldjob` | SmartJobs Queensland | Queensland | Région : `QLD` seulement |
| `ethical` | Emplois éthiques | Australie | Pays |
| `nzgovt` | Emplois du gouvernement néo-zélandais | Nouvelle-Zélande | Pays |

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

Tant que le bloc est désactivé, le journal d’activité indique le serveur qui dessert votre marché :

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

Le guide liste tous les organismes nationaux de recrutement pour le pays du profil, chacun étiqueté avec sa région. Un profil basé à Sydney verra par exemple les offres d’emploi proposées par Jobs WA (État de Washington), Ethical Jobs et SmartJobs Queensland (État du Queensland). Lors de la recherche, le système ne prend en compte que l’organisme de recrutement qui couvre la ville concernée ; par conséquent, seules les offres proposées par Ethical Jobs seront affichées, tandis que les offres des deux autres organismes seront ignorées.

![Le groupe national de The Wizard pour l’Australie, qui liste les offres d’emploi de l’État du Washington (WA) avec l’étiquette « WA », les offres éthiques avec l’étiquette « AU », et les offres d’emploi de l’État du Queensland avec l’étiquette « QLD »](../screenshots/sweepy-13-national-boards.png)

Les éléments `mcf`, `bayt`, `nzgovt` et `jobswa` nécessitent un traitement spécial ; chaque lecteur interprète ces éléments selon ses propres règles. Les éléments `mcf`, `bayt` et `nzgovt` prolongent la durée d’attente (timeout). L’élément `jobswa` affiche cinq champs cachés et fournit des réponses via un flux de données rapide (Turbo Stream). Un tableau qui retourne un résultat de vérification par bot génère une erreur spécifique au lieu de signaler un marché vide. Les [précautions relatives aux paramètres régionaux](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) décrivent les particularités de chaque tableau.

Particularités de l'analyseur et du transport propres à chaque site :

- **`eluta`** affiche `/hr` pour les taux horaires et omet l'unité des salaires annuels. Le lecteur déduit l'unité de l'ordre de grandeur. Le serveur refuse aussi la suite de chiffrement DHE par défaut de Python. Sweepy monte un contexte TLS sans DHE plutôt que d'abaisser le niveau de sécurité.
- **`alberta`** omet le champ employeur car la province est l'employeur. Il déclare `regions: ("AB",)`. Un profil Toronto l'ignore, tout comme Jobs WA pour Sydney.
- **`bandana`** interroge par boîte englobante géographique et omet les titres des lignes de recherche. Le lecteur géocode le centre d'une ville américaine et parcourt jusqu'à douze pages d'offres pour extraire les titres. Les villes non localisées ou hors États-Unis renvoient zéro ligne.

## Feuilles de données gratuites

Ces points de terminaison (endpoints) publient le contenu JSON sans aucune clé associée.

| Fournisseur | Plateforme |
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

Ce bloc est désactivé par défaut car chaque source de données publie des informations sur une courte période de temps ; une seule demande est envoyée par source et par cycle de collecte de données, et les sources qui cessent de répondre sont ignorées.

## Agrégateurs utilisant des clés d’accès \{#keyed-aggregators\}

Adzuna, Jooble, USAJobs et Findwork fournissent chacun une clé d’accès gratuite. Chaque clé provient d’une variable d’environnement, ce qui permet de garder les informations d’identification hors du fichier partagé.

| Fournisseur | Variables | S’applique à |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19 pays, chacun avec son propre index |
| `jooble` | `JOOBLE_API_KEY` | N’importe quel pays |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | Recrutements fédéraux aux États-Unis |
| `findwork` | `FINDWORK_API_TOKEN` | N’importe quel pays |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

Si un fournisseur est activé sans sa clé d’accès, la collecte de données s’arrête avant la première demande ; la variable correspondante est affichée. `sweepy --check-keys` affiche les clés disponibles dans votre environnement, tandis que `sweepy --check-keys --live` demande à chaque service de fournir trois enregistrements réels.

Adzuna consulte l’index pour déterminer le pays associé au profil ; si le pays n’est pas parmi les 19 pris en charge, Adzuna est ignoré et la variable `no site for NG` est enregistrée. Il n’est pas recoursé à l’index américain.

## Moteurs d’agrégation des données

`jobspy` lit huit fichiers (ou « panneaux ») jusqu’au fichier `python-jobspy`.

| Plateforme | Portée géographique |
|:------|:------|
| LinkedIn | Monde entier |
| Indeed | Un site de recrutement pour 71 des 252 pays |
| Glassdoor | Seulement aux États-Unis |
| ZipRecruiter | Seulement aux États-Unis |
| Google Jobs | Si le pays associé au profil dispose d’un site de recrutement propre. |
| Bayt | Moyen-Orient |
| Naukri | Inde |
| BDJobs | Bangladesh |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  routing:
    enabled: true
  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: false
```

Définir `sources.routing.enabled: true` attribue à chaque site partagé un propriétaire unique entre `jobspy` et `jobdrop`, en utilisant les rendements appris dans `data/sources/routing_yields.json`. Lorsqu'un propriétaire ne renvoie rien ou rencontre le code HTTP `429`, Sweepy complète ce site sur le site frère. Chaque complément est plafonné à 3 titres et 30 secondes par titre, et ignore les sites frères ayant déjà rencontré `429` lors de la même passe.

### Moteurs optionnels \{#optional-engines\}

Les moteurs optionnels s’installent seuls. Chacun ajoute de nouvelles fonctionnalités sans remplacer celles déjà présentes dans le système.

| Engine | Boards | Avant d’installer |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn, Indeed, Naukri, Shine, Internshala, Unstop, Google Careers, Amazon, Meta, Apple, Netflix, Microsoft | Aucun |
| `openroles` | Les plateformes Greenhouse, Lever, Ashby et Workday… n’importe laquelle vous souhaitez | Une liste (A `companies`) |
| `jobdrop` | 33 plateformes d’emploi, dont Google, Wellfound, iCIMS, Dice et USAJobs | `--allow-engine-conflicts`, ainsi que JobSpy. |

```powershell title="Terminal"
sweepy --install-engines all
```

L’ensemble `all` ignore l’opération JobDrop, qui bloque l’accès à la ressource `curl-cffi<0.8` ; en revanche, JobSpy a besoin de l’accès à la ressource `curl_cffi>=0.16.2`. Installez donc uniquement JobSpy.

```powershell title="Terminal"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

L’option **Télécharger les moteurs de traitement des demandes** du guide d’installation effectue les mêmes installations. Ensuite, lisez la description du moteur sous `sources.enabled` et configurez ses options :

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## Règles de contrôle d’accès

Un lecteur s’exécute lorsque les deux interrupteurs sont activés.

1. `sources.enabled` nomme son moteur ; si le profil omet ce renseignement, Sweepy exécute alors `jobspy` ainsi que `ats`.
2. Si `sources.<reader>.enabled` est vrai et que `platforms.<reader>` est vrai, alors les deux sont vrais.

Les deux options par défaut sont activées (valeur “true”), mais elles n’affectent pas le choix des employeurs. La case `sources.seed_lists.enabled` permet de contrôler les listes d’employeurs proposées. Le bloc `platforms` est toujours présent pour les profils créés avant que la fonctionnalité `sources` ne soit développée ; les nouveaux profils doivent utiliser l’option `sources`.

« Built In NYC » et « Glassdoor » rompent ce schéma.

- Le terme “Built In NYC” ne contient pas de clé (`platforms.builtinnyc`), donc c’est la valeur `sources.builtinnyc.enabled` qui est utilisée seule pour sa traduction.
- **Glassdoor** utilise l’URL spécifiée par `python-jobspy` et respecte les instructions définies par `sources.jobspy.glassdoor`. La clé `platforms.glassdoor` n’existe pas.

## Plateformes personnalisées

Pour enregistrer un poste de travail sur Sweepy, il n’existe pas de fonctionnalité de lecture pour les adresses se trouvant sous la barre de saisie `platforms.custom`. L’outil compare chaque lien de poste de travail découvert avec vos domaines et envoie les résultats correspondants dans son propre répertoire de rapports.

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

| Champs | Obligatoires | Fonction du champ |
|:------|:--------:|:-------------|
| `name` | **Oui** | L’étiquette “Sweepy” apparaît dans les rapports. |
| `domain` | **Oui** | Le domaine ou le chemin comparé à chaque lien de poste |
| `enabled` | Non | `false` : L’entrée est conservée et le match est ignoré. |

## Coût de la demande

Chaque vérification (sweep) coûte une demande (request) par conseil d’administration (board) ou employeur, ainsi qu’une autre demande pour chaque poste (title) dans le moteur de recherche (query engine). Le budget est établi en fonction de cette répartition.

- `max_queries` (12) Titres en majuscules par localisation.
- `max_query_pairs` (12) indique le nombre total de titres et de localisations du produit.
- `max_searches` (6) Titres en majuscules pour chaque conseil national et pour chaque conseil Workday.
- `max_details` : Le nombre de données récupérées par lecteur.

Une sélection couvrant 23 secteurs envoie environ 190 offres d’emploi. La requête spécifiant un budget précis envoie seulement 12 offres ; les 178 autres restent visibles par les utilisateurs du système, et chaque demande coûte le même montant pour l’employeur, quel que soit le poste proposé. C’est ce qu’indique le journal des transactions.

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` définit la durée d’attente entre les demandes (requests) et la valeur par défaut est de 0,2 seconde. Si vous utilisez des listes de référence (seed lists), les traitements des listes plus courtes se terminent plus rapidement.

## Compatibilité des plateformes

Sweepy interprète les valeurs HTML et JSON sans utiliser de navigateur dépourvu d’interface graphique (headless browser).

| Type de plateforme | Exemples | Compatibilité | Mises en garde |
|:--------------|:---------|:--------------|:--------|
| **Systèmes de gestion des candidatures (ATS) JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **Entièrement pris en charge** | Une seule charge utile fournit le titre et le lieu. Ashby, Lever, Workable, Personio et Recruitee renvoient aussi le corps. Greenhouse récupère `/jobs/{id}` pour les titres correspondants. SmartRecruiters et Workday récupèrent les corps séparément, limités par `max_details`. Rippling note selon le titre jusqu'à ce que le backfill lise la page |
| **Affiché par le serveur** | Built In NYC, Reed, Bayt, CareerJunction | **Prisé** | Le corps d’une annonce peut nécessiter une seconde demande, délimitée par `max_details` |
| **Portails protégés par authentification** | Intranets d’entreprise | **Non pris en charge** | Ces portails nécessitent des cookies de session ou des informations d’authentification SSO. |
| **Boards protégés par des bots** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **Refusé** | Une erreur spécifique remplace le résultat vide, et ces plateformes sont délibérément exclues de la liste. |

Un tableau qui ne contient aucun élément d’affichage (« reader ») apparaît tout de même dans un rapport lorsque l’agrégateur le prend en compte. Enregistrez son nom de domaine sous `platforms.custom` afin de rediriger ces informations vers leur propre dossier.
