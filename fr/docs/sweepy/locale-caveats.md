# « Pouvons-nous faire confiance aux résultats obtenus avec Sweepy en dehors des États-Unis ? »

> Ciblez Londres, Lagos ou San Francisco de Macoris, puis examinez ce que le système omet de prendre en compte, interprète mal ou ne reçoit pas du tout avant de faire confiance à un résultat.

Sweepy peut être utilisé n’importe où dans le monde. Cette page explique les paramètres qui permettent d’utiliser Sweepy pour un marché local, ainsi que les limites concernant la fiabilité des données obtenues.

Le guide d’Alex reste à New York. Lisez cette page lorsque votre recherche se déroule à Londres, Berlin, Lagos, São Paulo ou n’importe où ailleurs en dehors des États-Unis.

## Liste de contrôle avant votre première tâche à l’étranger

Consultez la [référence de configuration](https://pvega62.github.io/software/fr/docs/sweepy/reference/configuration-reference.md) pour chaque valeur par défaut ainsi que pour chaque type de données.

| Paramètre | Exemple | Ce que cela change |
|:--------|:--------|:----------------|
| `search.country` | `"GB"` | Le site Indeed, les lignes de départ, le paramètre de pays et la langue du titre. |
| `search.location` | `"London, UK"` | Permet de déterminer la ville et le pays lorsque `country` n’est pas spécifié. |
| `search.radius_km` | `40` | Distance. La fonction de paiement inclut un tableau des frais de livraison spécifiques aux États-Unis uniquement. |
| `search.min_salary` | `45000` | Le sol, indiqué dans la monnaie du pays du profil. |
| `search.locale` | `"en-GB"` | Titres de poste locaux, ou leurs équivalents en anglais canoniques |
| `sources.locale_boards.enabled` | `true` | Le conseil national de ce pays, activé par défaut |
| `export.timezone` | `"Europe/London"` | L’heure indiquée dans les noms des fichiers de rapport |

Un profil court qui définit les sept éléments suivants :

```yaml title="profiles/london.yaml"
name: "Martha Jones"
search:
  titles: ["Account Executive", "Sales Manager"]
  country: GB
  location: "London, UK"
  radius_km: 40
  min_salary: 45000
  locale: "en-GB"
  sectors: ["41"]
sources:
  locale_boards:
    enabled: true
export:
  timezone: "Europe/London"
```

## Routage par pays

Une offre indiquant un pays autre que le vôtre ne correspondra jamais, quel que soit le lieu de travail. Un profil new-yorkais ne recevra plus les offres `Toronto, Canada (Remote)` et `Remote - EMEA`.

- Les éléments de preuve permettent de clarifier un nom ambigu. Les termes `Berlin, CT`, `Hamburg, PA` et `Toronto, OH` restent en anglais. Les termes `Berlin, Germany` et `Toronto, Canada` sont traduits en français.
- Un pays vide ne permet pas l’accès au système. La mention « `location: London` » correspond aussi bien à Londres, en Ontario, qu’à Londres, en Angleterre ; par conséquent, Sweepy conserve toutes les annonces et effectue les recherches sur le site Indeed américain. Indiquez « `London, UK` » ou configurez « `country: GB` » pour corriger ce problème. Le journal d’activité affichera alors les modifications apportées.
- **`unknown_location` détermine ce qui est illisible.** **`keep`**, la valeur par défaut, conserve les annonces que Sweepy ne peut pas analyser. **`drop`** les supprime.
- Un nom de pays peut être utilisé à la place d’un code. `country: "United Kingdom"` mène à `GB`.

## Couverture du conseil d’administration par pays

| Source | S'étendre au-delà des États-Unis |
|:-------|:-------------------------------|
| En effet, grâce à JobSpy | Un site consacré à 71 des 252 pays |
| Glassdoor, ZipRecruiter | Rien qu'aux États-Unis. Une campagne à l'étranger ne concerne ni l'un ni l'autre |
| Adzuna | 19 pays sous un seul identifiant gratuit |
| USAJobs | Rien qu'aux États-Unis |
| Jooble, Findwork | N'importe quel pays |
| Lecteurs ATS natifs | Des listes d'employeurs spécifiques, ou des graines optionnelles associées à un pays, lorsque `sources.seed_lists.enabled` c'est vrai |
| Computrabajo | 18 pays d'Amérique latine |
| Conseils nationaux | 24 conseils d'administration répartis sur 16 marchés, dont deux conseils d'État australiens et un conseil provincial canadien |

Un pays qui n’a pas de connexion avec les plateformes Indeed, Glassdoor ou ZipRecruiter se prive donc de l’accès à ces services. Ce rapport enregistre l’écart dans les données de marché (indiqué par la valeur `skipped_sources`), au lieu de signaler un marché « vide » (c’est-à-dire sans aucune transaction). La République dominicaine, le Laos, le Mali et la Russie ne disposent pas de site Indeed, tout comme 177 autres pays.

En dehors de ses 19 pays couverts, Sweepy ignore Adzuna et enregistre la valeur `no site for NG`. Il ne recourt pas à l’index américain en cas d’erreur.

## Monnaie

Les lectures de Sweepy `search.min_salary` dans la devise de ton pays. Le seuil n'est jamais converti, car un tarif forfaitaire perd de sa pertinence et masque alors les vraies offres d'emploi. Une annonce dont le prix est affiché dans une autre devise franchit le seuil sans être modifiée.

Une fiche t'indique toujours à combien ça correspond en argent réel. `report.currency_conversion` affiche le montant converti à côté de celui de l'écriture, avec la date du taux de change, et l'enregistre dans les fichiers CSV et JSON sous la forme `converted_min_amount`, `fx_rate`, et `fx_as_of`. La conversion, c'est juste une couche d'affichage : ça ne change jamais `min_amount`, `max_amount`, ou `currency`, et il ne rate jamais une publication. Les taux proviennent du flux de référence de la Banque centrale européenne via `api.frankfurter.app`, qui ne nécessite pas de clé, et `data/fx/rates.json` C'est un instantané dédié à une exécution hors ligne. Définis `enabled: false` pour l'éteindre.

Le parseur de salaires accepte moins de formats que les plateformes d’emploi.

| Texte posté | Ce que Sweepy stocke |
|---|---|
| `$85,000 - $110,000 a year` | `85000 USD` / `110000 USD` |
| `€45,000 - €55,000 a year` | `45000 EUR` / `55000 EUR` |
| `£45,000 - £55,000 a year` | `45000 GBP` / `55000 GBP` |
| `AED 18,000 - 25,000 per month` | `18000 USD` / `25000 USD` |
| `KES 560,000 - 720,000 per year` | `560000 USD` / `720000 USD` |
| `S$ 5,000 - 7,000 per month` | `5000 USD` / `7000 USD` |
| `R 45 000 - R 60 000 per month` | Aucun salaire du tout |
| `R$ 8.000 - R$ 12.000 por mes` | Aucun salaire du tout |
| `45.000 € - 55.000 €` | Aucun salaire du tout |

Le parseur lit trois symboles et cinq codes : `$`, `€`, `£`, USD, EUR, GBP, CAD, et AUD. Tout le reste est interprété comme `USD` ; les textes illisibles sont ignorés et laissés vides.

L’utilisation d’un point comme séparateur des milliers entraîne un problème : le symbole `45.000 €` est interprété comme un nombre flottant (`45.0`), ce qui provoque la fusion des valeurs et fait que Sweepy stocke une valeur vide. Les annonces publiées en allemand, néerlandais, italien et portugais utilisent cette convention ; ces quatre marchés présentent donc le plus souvent une colonne vide. Une somme en euros écrite avec des virgules fonctionne correctement.

Que faire jusqu’à ce que le parseur soit mis à jour ou amélioré ?

- Lisez la colonne `currency` avant de faire confiance à une information concernant le prix du sol. Une carte émise à Dubaï ou à Lagos peut indiquer la valeur `USD`, alors que le panneau affiche en réalité le montant en dirhams ou en naira.
- Considérer un champ vide `min_amount` sur une fiche nationale comme une erreur de traitement des données, et non comme l’absence d’une information relative au salaire.
- Retirez les placeholders `min_salary` dans les sections relatives aux marchés du dollar, de l’euro et de la livre sterling, et classez les éléments en fonction de leur score.

## Langage

Les titres des postes de travail dans un pays sont rédigés dans la langue nationale de ce pays. Sweepy associe 42 pays à neuf langues locales :

| Région linguistique | Pays | Exemple de titre |
|---|---|---|
| `en-GB` | 4 | `staff nurse`, `warehouse operative` |
| `en-CA` | 1 | `registered practical nurse` |
| `es` | 19 | `ejecutivo de ventas`, `enfermero` |
| `fr` | 6 | `chargé de clientèle` |
| `pt` | 5 | `assistente administrativo` |
| `de` | 3 | `Sachbearbeiter` |
| `it` | 2 | Aucun bloc local disponible pour l’instant. |
| `sv` | 1 | `lagermedarbetare` |
| `nl` | 1 | `magazijnmedewerker` |

Les blocs locaux couvrent 17 secteurs en `en-GB` et trois en `en-CA`, aux indices 25, 31 et 53. L’espagnol en compte cinq, aux indices 15, 29, 41, 43 et 53. Le français, l’allemand, le portugais, le suédois et le néerlandais en couvrent quatre chacun, aux indices 15, 41, 43 et 53. L’italien n’en compte aucun.

- Un titre local nécessite l’envoi d’une demande. Chaque bloc sépare les titres de type `search` des titres de type `match` (qui contribuent à accroître la notoriété du produit sans nécessiter l’envoi d’une demande supplémentaire). La valeur par défaut de la variable `search.max_locale_queries` est de quatre demandes par bloc ; la valeur de la variable `0` correspond à l’envoi de tous les titres locaux. Le profil de vente de Madrid demande alors quatre titres en espagnol et reconnaît le reste des titres disponibles.
- **`search.locale` prend le dessus sur les paramètres liés au pays.** Un profil pour Madrid qui définit la valeur `en-GB` conserve les valeurs par défaut en anglais.
- **Cartes italiennes, mais sans blocs de données.** Définissez la valeur `locale: "it"` lorsque la liste des fichiers correspond aux titres italiens ; jusqu’alors, la liste en anglais est affichée.

Les filtres restent en anglais. `shifts`, `schedules`, `credentials_required` et `credentials_excluded` recherchent des mots anglais. Ainsi, `jornada completa` ne correspond jamais à `full-time`, et `turno de noche` ne correspond pas à `night`. Hors des marchés anglophones, laissez ces quatre champs vides ou indiquez les termes employés dans les offres locales.

Un CV rédigé en anglais obtient un faible score dans une annonce publiée dans une langue locale. La correspondance des mots clés est prise en compte lors de l’évaluation ; une annonce en espagnol ne présente que peu de points communs avec un CV en anglais. Dans ce cas, le score peut être interprété comme un indicateur de positionnement dans les résultats de recherche.

## Distances et noms de lieux

- **`radius_km` permet d’accéder à l’ensemble des données disponibles dans le répertoire.** `data/geo/cities.csv` énumère 34 255 villes comptant au moins 15 000 habitants, réparties dans 244 pays ; cette liste est incluse dans le processus de commande.
- Une petite ville ne peut pas être identifiée avec précision. GeoNames ne couvre que les localités de moins de 15 000 habitants ; donc, utilisez le nom de la ville la plus proche et élargissez le rayon de recherche.
- L’unité de mesure dépend du pays. Un profil pour les États-Unis utilise par défaut les miles, tandis que pour tous les autres pays, les kilomètres sont utilisés par défaut. La valeur `search.radius_unit` annule ces paramètres préétablis.
- Un code postal nécessite une table correspondante pour le pays concerné, qui doit être créée une seule fois. La fonction de paiement inclut la table des États-Unis. Exécutez `python tools/fetch_geo_data.py --postal GB` pour la Grande-Bretagne ou `--postal DE` pour l’Allemagne. L’opération de traitement des données lit ensuite `data/geo/postal/GB.csv` sans modification du profil utilisé. Si un code postal manque dans cette table, ou si un pays n’est pas représenté dans la table, l’algorithme recourt à une zone de recherche autour de la ville plutôt que d’ignorer complètement cette région.
- Une ville nommée délimite le territoire d’un pays. La mention « `locations: ["Hong Kong"]` » inclut Hong Kong et Kowloon, mais exclut Londres et New York.
- Les accents sont conservés lors de la traduction. `São Paulo` correspond à `Sao Paulo`, et `Köln` correspond à `Koln`. Un nom traduit doit respecter la forme indiquée dans les fichiers de référence linguistique ; par exemple, `Munich` est la bonne forme, tandis que `München` ne l’est pas.

## Temps

La valeur «`export.timezone`» définit le format des noms de fichiers de rapport. La valeur par défaut est «`local`» ; d’autres options possibles sont «`UTC`», une zone horaire (par exemple «`Europe/Berlin`»), ou un décalage horaire (par exemple «`+01:00`»). Toute valeur incorrecte entraîne l’échec du processus de récupération des données avant même son démarrage.

Sweepy ne tient pas compte des jours fériés publics, des week-ends locaux ni des heures d’ouverture des entreprises. Une requête effectuée à 03:00 heure locale interroge les mêmes plateformes.

## Curiosités des conseils nationaux

| Tableau de bord | Marché | Curiosité / Particularité |
|---|---|---|
| `reed` | Grande-Bretagne | 27 cartes par page indiquant l’échelle de salaire et la ville correspondante. |
| `ba` | Allemagne | Cette section liste les offres d’emploi signalées par les employeurs à l’agence. Le contenu principal provient d’une seconde demande. |
| `jobtech` | Suède | L’API de recherche publique qui inclut les champs structurés « type de paiement » et « ville ». |
| `mcf` | Singapour | La législation singapourienne exige un salaire structuré. Chaque réponse a une taille maximale de 253 Ko et peut prendre jusqu’à 13 secondes à être affichée. |
| `bayt` | Émirats arabes unis | 30 cartes par page, 22 secondes pour une réponse. Le tableau déclare un temps d’attente de 45 secondes. |
| `jobbank`, `talentca` | Canada | Conseils fédéraux et commerciaux ; 25 et 20 cartes par page |
| `elempleo`, `empregos` | Colombie, Brésil | 20 cartes par page, chacune indiquant l’employeur. |
| `mjm:ng`, `mjm:ke`, `mjm:za` | Nigeria, Kenya, Afrique du Sud | Un lecteur sur trois appareils ; les prix sont exprimés en naira, shillings et rand. |
| `cj`, `tnj` | Afrique du Sud, Tunisie | Plages de sable blanc et cartes en français |
| `jbm:gh`, `jbm:ng`, `jwk` | Ghana, Nigeria, Kenya | La ligne des badges liste la ville, le type d’emploi et le salaire. |
| `jobswa`, `qldjob` | Australie-Occidentale, Queensland | Les conseils d’administration des États. Une recherche en dehors de ces États les ignore. |
| `ethical`, `nzgovt` | Australie, Nouvelle-Zélande | Conseils nationaux pour les secteurs non lucratifs et publics |
| `eluta`, `alberta` | Canada, Alberta | Eluta affiche un tarif horaire sous la forme `/hr` et un chiffre annuel sans suffixe, donc la valeur correspond à l'unité. L'Alberta, c'est le conseil provincial : il ne rend des comptes qu'à `AB`, et ça n'indique aucun employeur parce que c'est la province qui est l'employeur |
| `bandana` | États-Unis | Un index « local-first » qui répond à un cadre de sélection, et non à un nom de lieu. Ses lignes ne comportent pas de titre, donc chaque requête lit jusqu'à douze pages de posting. S'il ne parvient pas à localiser une ville, il ne renvoie rien, plutôt que des résultats américains provenant de n'importe où. |

Les éléments `jobswa` et `ethical` correspondent chacun à un mot. Tous deux déclarent l’existence de l’élément `head_word: true` ; par conséquent, une recherche effectuée avec `Shop Assistant` cherche l’élément `shop` et conserve le résultat obtenu. Un profil qui définit l’élément `sources.locale_boards.queries` annule cette règle et envoie exactement ce qui y a été saisi.

Les champs `jobswa`, `mcf` et `bayt` rejettent une demande simple. Le champ `jobswa` envoie cinq champs cachés et retourne un flux de données sous forme de « Turbo Stream ». Le processus associé au champ `mcf` nécessite un temps d’attente prolongé (long timeout), tandis que le processus associé au champ `bayt` prend 45 secondes pour s’exécuter. Chaque composant du système gère son propre cas de manière indépendante ; lorsqu’un problème survient, un message d’erreur spécifique est affiché à la place d’une information vide.

## Ce que Sweepy ne peut pas faire à l’étranger

- **Aucun filtre relatif à la nécessité de visas ou d’autorisations de travail.** Sweepy se contente de lire le contenu de l’annonce et ne connaît pas votre droit de travailler dans le pays concerné.
- **Aucune conversion de monnaie n’est effectuée.** Une valeur minimale est appliquée à une monnaie spécifique, tandis que les plages de valeurs pour une autre monnaie ne sont pas prises en compte dans la comparaison.
- **Pas de conversion de devise pour le prix plancher.** Une carte affiche ton montant à côté de celui de l'annonce, mais `min_salary` Ça compare toujours les chiffres dans une devise, et une fourchette dans une autre n'est pas prise en compte dans la comparaison.
- **Aucune équivalence entre les identifiants d’accès.** Le symbole `credentials_required` correspond aux mots, et non aux licences. Le symbole `C+E` ne correspond pas à `CDL-A`.
- **Aucun panneau d’information derrière un “mur de bots”.** SEEK, CareerOne, I Work for New South Wales, NEOGOV, hh.ru, Wuzzuf… et les autres sont délibérément exclus de cette liste.

## Lisez le journal d’activité après la première exécution

Le journal d’activité affiche l’une de ces lignes lorsque le routage change :

```text title="Les lignes de journal qui mentionnent une décision relative à une localisation (locale decision)."
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
Country: undetermined, so Indeed is asked for the United States.
Locale board Jobs WA covers Western Australia only; this search is in Sydney, Australia, so the board is skipped.
Titles go to the boards in English: no local titles for Japan (JP) yet. Write the words you want with search.title_aliases.
```

- La première ligne présente les plateformes de recrutement disponibles sur le marché. Une configuration implicite du système ATS permet l’utilisation des plateformes nationales adaptées au pays de recherche. Un profil contenant une liste explicite de critères de sélection (indiqués par `sources.enabled`) permet de restreindre les résultats en utilisant les options `sources.locale_boards` et `sites`.
- Le deuxième élément indique que le système de journalisation n’a jamais trouvé de pays correspondant aux données fournies. Indiquez donc le pays en précisant l’endroit où il se trouve.
- Le terme « third » indique qu’un conseil d’État couvre un autre État ; le logiciel Sweepy ignore ce conseil d’État.
- Le quatrième élément indique que le langage associé au titre n’a pas encore de texte défini. Les titres sont envoyés en anglais.

Ensuite, consultez les [sources et plateformes de Sweepy](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md) pour obtenir la liste complète des services proposés, ou les [informations sur le calcul des scores et les limites applicables](https://pvega62.github.io/software/fr/docs/sweepy/guides/scoring-and-limits.md) pour comprendre ce qu’un pourcentage représente.
