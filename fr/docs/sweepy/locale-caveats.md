# Peut-on faire confiance à un résultat Sweepy en dehors des États-Unis ?

> Dirigez une analyse vers Londres, Lagos ou San Francisco de Macoris, puis examinez ce que le moteur omet, interprète incorrectement ou ne reçoit jamais avant de faire confiance à un résultat.

Sweepy lit un lieu n'importe où dans le monde. Cette page couvre les paramètres qui dirigent une analyse vers un marché local, ainsi que les limites qui définissent ce en quoi vous pouvez avoir confiance.

Le guide d'Alex reste à New York. Lisez cette page lorsque votre recherche se situe à Londres, Berlin, Lagos, São Paulo ou n'importe où ailleurs en dehors des États-Unis.

## Liste de contrôle avant votre première analyse à l'étranger

Consultez chaque valeur par défaut et chaque type dans la [référence de configuration](https://pvega62.github.io/software/fr/docs/sweepy/reference/configuration-reference.md).

| Paramètre | Exemple | Ce qu'il modifie |
|:--------|:--------|:----------------|
| `search.country` | `"GB"` | Le site Indeed, les lignes de départ, le filtre pays et la langue du titre |
| `search.location` | `"London, UK"` | Résout la ville et le pays lorsque `country` est exclu |
| `search.radius_km` | `40` | Distance. Le calcul inclut un tableau postal uniquement pour les États-Unis |
| `search.min_salary` | `45000` | Le montant, lu dans la monnaie du pays du profil |
| `search.locale` | `"en-GB"` | Intitulés d'emplois locaux, ou les formes canoniques en anglais |
| `sources.locale_boards.enabled` | `true` | Le conseil national de ce pays, désactivé par défaut |
| `export.timezone` | `"Europe/London"` | L'horodatage dans les noms de fichiers de rapport |

Un court profil qui définit les sept éléments :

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

## Affectation par pays

Une publication listant un pays autre que le vôtre ne correspond jamais, quel que soit son lieu de travail. Un profil New York cesse de recevoir `Toronto, Canada (Remote)` et `Remote - EMEA`.

- **Les preuves tranchent un nom ambigu.** `Berlin, CT`, `Hamburg, PA` et `Toronto, OH` restent américains. `Berlin, Germany` et `Toronto, Canada` résolvent à l'étranger.
- **Un pays laissé vide laisse le portail désactivé.** `location: London` correspond à London, Ontario aussi souvent qu'à London, Angleterre, de sorte que Sweepy conserve chaque publication et interroge le site Indeed américain. Écrivez `London, UK` ou définissez `country: GB`, et le journal affiche cette correction.
- **`unknown_location` tranche sur l'indéchiffrable.** `keep`, la valeur par défaut, conserve une publication dont le lieu ne peut pas être analysé par Sweepy. `drop` la rejette.
- **Un nom de pays remplace un code.** `country: "United Kingdom"` atteint `GB`.

## Couverture des conseils par pays

| Source | Portée hors des États-Unis |
|:-------|:-------------------------------|
| Indeed, via JobSpy | Un site par pays pour 71 des 252 pays |
| Glassdoor, ZipRecruiter | Seuls les États-Unis. Un balayage à l'étranger omet les deux |
| Adzuna | 19 pays sous une seule identité gratuite |
| USAJobs | Seuls les États-Unis |
| Jooble, Findwork | Tout pays |
| Lecteurs ATS natifs | 36 graines vérifiées Workday, ainsi que des graines étiquetées par pays sur les neuf autres lecteurs |
| Computrabajo | 18 pays d'Amérique latine |
| Bourses nationales | 21 bourses dans 15 pays, dont deux bourses d'État australiennes |

Un pays sans voie Indeed perd Indeed, Glassdoor et ZipRecruiter. Le balayage enregistre le manque dans `skipped_sources` au lieu de signaler un marché vide. La République dominicaine, le Laos, le Mali et la Russie n'ont pas de site Indeed, tout comme 177 autres.

En dehors de ses 19 pays, Sweepy omet Adzuna et enregistre `no site for NG`. Il ne passe pas au index américain.

## Monnaie

Sweepy lit `search.min_salary` dans la monnaie de votre pays. Sweepy n'inclut pas les taux de change, car un taux agrégé devient obsolète puis masque les vraies offres d'emploi. Une publication tarifée dans une autre monnaie franchit le seuil sans modification.

Le parseur de rémunération accepte moins de formats que les tableaux :

| Texte de publication | Ce que Sweepy stocke |
|---|---|
| `$85,000 - $110,000 a year` | `85000 USD` / `110000 USD` |
| `€45,000 - €55,000 a year` | `45000 EUR` / `55000 EUR` |
| `£45,000 - £55,000 a year` | `45000 GBP` / `55000 GBP` |
| `AED 18,000 - 25,000 per month` | `18000 USD` / `25000 USD` |
| `KES 560,000 - 720,000 per year` | `560000 USD` / `720000 USD` |
| `S$ 5,000 - 7,000 per month` | `5000 USD` / `7000 USD` |
| `R 45 000 - R 60 000 per month` | aucune rémunération du tout |
| `R$ 8.000 - R$ 12.000 por mes` | aucune rémunération du tout |
| `45.000 € - 55.000 €` | aucune rémunération du tout |

Le parseur lit trois symboles et cinq codes : `$`, `€`, `£`, USD, EUR, GBP, CAD, et AUD. Tout le reste bascule sur `USD`, et un texte illisible laisse un espace vide.

Un point comme séparateur des milliers le rend invalide. `45.000 €` est lu comme le flottant `45.0`, la plage se contracte donc et Sweepy stocke une valeur vide. Les publications en allemand, néerlandais, italien et portugais indiquent le salaire de cette manière. Ces quatre marchés affichent le plus souvent une colonne vide. Un montant en euros avec des virgules fonctionne.

Que faire jusqu'à ce que le parseur s'élargisse :

- Lire la colonne `currency` avant de faire confiance à un plafond. Une fiche Dubaï ou Lagos peut indiquer `USD` lorsque le tableau a imprimé des dirhams ou des nairas.
- Considérer une valeur vide `min_amount` sur un tableau national comme une erreur de parsing, et non comme un salaire manquant.
- Supprimer `min_salary` en dehors des marchés du dollar, de l'euro et de la livre, et classer par score à la place.

## Langue

Les intitulés d'emplois d'un pays arrivent dans leurs propres termes. Sweepy mappe 42 pays sur neuf localisations :

| Localisation | Pays | Exemple d'intitulé |
|---|---|---|
| `en-GB` | 4 | `staff nurse`, `warehouse operative` |
| `en-CA` | 1 | `registered practical nurse` |
| `es` | 19 | `ejecutivo de ventas`, `enfermero` |
| `fr` | 6 | `chargé de clientèle` |
| `pt` | 5 | `assistente administrativo` |
| `de` | 3 | `Sachbearbeiter` |
| `it` | 2 | Pas de bloc local pour l'instant |
| `sv` | 1 | `lagermedarbetare` |
| `nl` | 1 | `magazijnmedewerker` |

Les blocs locaux couvrent 17 secteurs dans `en-GB` et trois dans `en-CA`, aux positions 25, 31 et 53. L'espagnol en couvre cinq, aux positions 15, 29, 41, 43 et 53. Le français, l'allemand, le portugais, le suédois et le néerlandais en couvrent chacun quatre, aux positions 15, 41, 43 et 53. L'italien n'en a aucun.

- **Un titre local coûte une demande.** Chaque bloc sépare les titres de `search`, qui deviennent des demandes, des titres de `match`, qui élargissent la reconnaissance sans consommer de demande. `search.max_locale_queries` limite par défaut les demandes à quatre, et `0` envoie chaque titre local. Un profil commercial de Madrid demande alors quatre titres espagnols et reconnaît le reste.
- **`search.locale` remplace le pays.** Un profil de Madrid qui définit `en-GB` conserve les canons anglais.
- **L'italien cartographie mais n'a pas de blocs.** Définissez `locale: "it"` une fois que la liste des fichiers de secteur contient les titres italiens. Jusque-là, la liste anglaise s'exécute.

Les filtres restent en anglais. `shifts`, `schedules`, `credentials_required` et `credentials_excluded` correspondent aux mots anglais, donc `jornada completa` ne correspond jamais à `full-time` et `turno de noche` ne correspond jamais à `night`. Laissez les quatre vides en dehors d'un marché anglophone, ou saisissez les termes réellement utilisés dans les publications locales.

Un CV rédigé en anglais obtient un faible score sur une publication dans une langue locale. La superposition des mots-clés compare les mots, et une publication en espagnol partage peu de mots avec un CV en anglais. Interprétez ce score comme un signal de classement dans ce cas.

## Distance et noms de lieux

- **`radius_km` s'étend à travers le gazettier.** `data/geo/cities.csv` liste 34 255 villes de 15 000 habitants et plus réparties dans 244 pays, et le processus de validation l'inclut.
- **Une petite ville peut ne pas être résolue.** GeoNames s'arrête à 15 000 habitants ; désignez donc la ville la plus proche et élargissez le rayon.
- **L'unité suit le pays.** Un profil des États-Unis utilise par défaut les miles, et tous les autres pays utilisent par défaut les kilomètres. `search.radius_unit` remplace l'un ou l'autre de ces paramètres par défaut.
- **Un code postal nécessite sa table de pays, construite une seule fois.** Le processus de validation inclut la table des États-Unis. Exécutez `python tools/fetch_geo_data.py --postal GB` pour la Grande-Bretagne ou `--postal DE` pour l'Allemagne. L'analyse lit ensuite `data/geo/postal/GB.csv` sans modification du profil. Un code manquant dans cette table, ou un pays sans table, bascule vers un rayon autour de la ville au lieu d'éliminer la zone.
- **Une ville nommée limite le pays.** `locations: ["Hong Kong"]` conserve Hong Kong et Kowloon, et exclut Londres et New York.
- **Les accents se regroupent.** `São Paulo` correspond à `Sao Paulo`, et `Köln` correspond à `Koln`. Un nom traduit doit adopter la forme présente dans les fichiers du gazettier : `Munich` résout, `München` non.

## Temps

`export.timezone` configure l'horodatage sur les noms de fichiers de rapport. Il accepte `local` par défaut, `UTC`, une zone IANA telle que `Europe/Berlin`, ou un décalage tel que `+01:00`. Une valeur invalide entraîne un échec avant le début du scraping.

Sweepy ne modélise pas les jours fériés publics, les week-ends locaux ni les heures d'ouverture. Une analyse à 03:00, heure locale, interroge les mêmes plateformes.

## Particularités des plateformes nationales

| Plateforme | Marché | Particularité |
|---|---|---|
| `reed` | Grande-Bretagne | 27 cartes par page avec l'intervalle de paiement et la ville |
| `ba` | Allemagne | Dresse la liste des offres d'emploi signalées par les employeurs à l'agence. Le corps provient d'une seconde demande |
| `jobtech` | Suède | L'API de recherche publique avec le type de rémunération et la ville en tant que champs structurés |
| `mcf` | Singapour | La loi singapourienne exige une rémunération structurée. Chaque réponse fait 253 Ko et peut prendre 13 secondes |
| `bayt` | Émirats arabes unis | 30 cartes par page, 22 secondes par réponse. Le tableau déclare un délai d'attente de 45 secondes |
| `jobbank`, `talentca` | Canada | Conseils fédéraux et commerciaux avec 25 et 20 cartes par page |
| `elempleo`, `empregos` | Colombie, Brésil | 20 cartes par page, chacune indiquant l'employeur |
| `mjm:ng`, `mjm:ke`, `mjm:za` | Nigéria, Kenya, Afrique du Sud | Un lecteur sur trois hôtes, tarifé en nairas, shillings et rands |
| `cj`, `tnj` | Afrique du Sud, Tunisie | Plages de rands et cartes en langue française |
| `jbm:gh`, `jbm:ng`, `jwk` | Ghana, Nigéria, Kenya | La ligne des badges énumère la ville, le type d'emploi et la rémunération |
| `jobswa`, `qldjob` | Australie-Occidentale, Queensland | Tableaux d'État. Une recherche hors de cet État les ignore |
| `ethical`, `nzgovt` | Australie, Nouvelle-Zélande | Conseils nationaux pour les secteurs à but non lucratif et public |

`jobswa` et `ethical` correspondent mot par mot. Tous deux déclarent `head_word: true`, donc une recherche `Shop Assistant` demande `shop` et conserve le résultat. Un profil qui définit `sources.locale_boards.queries` annule cela et envoie exactement ce qu'il a écrit.

`jobswa`, `mcf` et `bayt` rejettent une demande brute. `jobswa` envoie cinq champs cachés et renvoie un flux Turbo. `mcf` nécessite un délai d'attente long, et `bayt` nécessite 45 secondes. Chaque lecteur gère son propre cas, et une plateforme qui renvoie une vérification de bot soulève une erreur nommée au lieu de signaler un marché vide.

## Ce que Sweepy ne peut pas faire à l'étranger

- **Aucun filtre de visa ou d'autorisation de travail.** Sweepy lit ce que dit l'offre d'emploi et ne connaît pas votre droit de travailler.
- **Aucune conversion de devise.** Un plafond s'applique à une devise, et une fourchette dans une autre reste hors de la comparaison.
- **Aucun classement en langue locale.** Un CV en anglais obtient un faible score sur une offre d'emploi dans une autre langue.
- **Aucune équivalence de diplômes.** `credentials_required` compare les mots, pas les licences. `C+E` ne correspond pas à `CDL-A`.
- **Aucune plateforme derrière un mur de bots.** SEEK, CareerOne, I Work for New South Wales, NEOGOV, hh.ru, Wuzzuf et le reste restent exclus par conception.

## Lire le journal après le premier exécution

Le journal affiche l'une de ces lignes lorsque le routage change :

```text title="Journaliser les lignes qui nomment une décision de locale"
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
Country: undetermined, so Indeed is asked for the United States.
Locale board Jobs WA covers Western Australia only; this search is in Sydney, Australia, so the board is skipped.
Titles go to the boards in English: no local titles for Japan (JP) yet. Write the words you want with search.title_aliases.
```

- La première ligne indique la plateforme dont dispose votre marché tant que le bloc est désactivé.
- La deuxième signifie que le journal n'a jamais trouvé de pays. Écrire le pays avec l'endroit.
- La troisième signifie qu'une plateforme d'un État couvre un autre État. Sweepy ignore cette plateforme.
- Le quatrième signifie que la langue du titre ne contient pas encore de mots. Le balayage envoie les titres en anglais.

Ensuite, consultez [Les sources et plateformes de Sweepy](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md) pour obtenir la liste complète des tableaux, ou [Notation et limites](https://pvega62.github.io/software/fr/docs/sweepy/guides/scoring-and-limits.md) pour savoir ce qu'une proportion mesure.
