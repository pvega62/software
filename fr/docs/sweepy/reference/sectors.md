# Secteurs professionnels

> Choisissez un grand groupe de la Classification standard des occupations (SOC) au lieu de rédiger une liste de titres, et consultez les requêtes, les noms de postes et les filtres fournis par chaque secteur.

Un secteur est un fichier dans `data/sectors/`, structuré selon un grand groupe de la Classification standard des occupations (SOC). Nommer un secteur remplace une liste de titres rédigée manuellement par une liste curatée. Le fichier fournit les requêtes de recherche et les noms de postes permettant d'identifier une offre, ainsi que les titres à exclure. Il énumère également les certifications attendues par un champ et les variantes en langue locale.

Sweepy comprend 23 secteurs : 190 requêtes de recherche et 1 005 noms de postes reconnus.

## Champs du fichier de secteur

| Champ | Ce qu'il devient | Exemple |
|:------|:----------------|:--------------------|
| `titles` | Les requêtes envoyées à une plateforme | `warehouse manager`, `logistics manager`, `fleet manager` |
| `aliases` | Noms de postes supplémentaires limités à un titre canonique | `warehouse manager` correspond également à `distribution supervisor`, `fulfillment manager` |
| `exclude_titles` | Titres proches mais correspondant à un emploi différent | `product manager`, `project manager`, `case manager` |
| `locales` | Titres de recherche et de correspondance en langue locale | `es`: `jefe de almacén` |
| `credentials` | Mots de certification attendus par un champ | `forklift certification`, `OSHA 30`, `CDL-A` |
| `shifts` | Décalage des mots utilisés par un champ | `1st shift`, `overnight`, `rotating shift` |
| `coverage` | Volume des recrutements sur le web ouvert | `high` |
| `notes` | Un paragraphe sur ce à quoi s'attendre | Les agences de recrutement et les 3PL publient via SmartRecruiters et Workable |

Les alias restent dans leur propre titre. Un alias d'entrepôt ne peut pas élargir une recherche en soins infirmiers. Sweepy stocke les alias dans un tableau associatif dont la clé est le titre canonique.

## Le catalogue

| Code | Secteur | Couverture | Requêtes | Reconnus | Blocs locaux |
|:-----|:-------|:---------|--------:|-----------:|:-------------|
| `11` | Gestion | élevée | 8 | 42 | aucun |
| `13` | Opérations commerciales et financières | élevée | 9 | 51 | `en-GB` |
| `15` | Informatique et mathématiques | élevée | 9 | 53 | `de`, `es`, `fr`, `nl`, `pt`, `sv` |
| `17` | Architecture et ingénierie | moyenne | 9 | 46 | aucun |
| `19` | Sciences de la vie, physiques et sociales | moyenne | 9 | 47 | aucun |
| `21` | Services communautaires et sociaux | moyenne | 8 | 49 | `en-GB` |
| `23` | Juridique | faible | 7 | 32 | `en-GB` |
| `25` | Instruction éducative et bibliothèque | moyen | 9 | 47 | `en-CA`, `en-GB` |
| `27` | Arts, design, divertissement, sports et médias | élevé | 9 | 53 | aucun |
| `29` | Professionnels de la santé et technique | élevé | 9 | 52 | `en-GB`, `es` |
| `31` | Soutien aux soins de santé | élevé | 8 | 44 | `en-CA`, `en-GB` |
| `33` | Service de protection | moyen | 8 | 41 | `en-GB` |
| `35` | Préparation et service des aliments associés | élevé | 9 | 47 | `en-GB` |
| `37` | Nettoyage et entretien des bâtiments et des espaces extérieurs | moyen | 8 | 38 | `en-GB` |
| `39` | Soins personnels et services associés | moyen | 9 | 43 | `en-GB` |
| `41` | Ventes et activités connexes | élevé | 8 | 45 | `de`, `en-GB`, `es`, `fr`, `nl`, `pt`, `sv` |
| `43` | Soutien administratif et de bureau | élevé | 8 | 45 | `de`, `en-GB`, `es`, `fr`, `nl`, `pt`, `sv` |
| `45` | Agriculture, pêche et sylviculture | faible | 8 | 39 | `en-GB` |
| `47` | Construction et extraction | faible | 9 | 46 | `en-GB` |
| `49` | Installation, maintenance et réparation | moyen | 8 | 42 | `en-GB` |
| `51` | Production | moyen | 8 | 46 | `en-GB` |
| `53` | Transport et manutention des matériaux | élevé | 7 | 37 | `de`, `en-CA`, `en-GB`, `es`, `fr`, `nl`, `pt`, `sv` |
| `55` | Spécifique militaire | faible | 6 | 32 | aucun |

Total : 23 secteurs, 190 requêtes, 1 005 noms de rôles reconnus après suppression des doublons intersectoriels. La colonne Reconnus totalise 1 017 car douze doublons se résorbent au niveau du catalogue. La couverture `high` s'applique à dix secteurs, `medium` à neuf, et `low` à quatre.

## De la sélection du secteur aux requêtes

Un secteur fournit deux listes de titres, et chaque liste remplit une fonction différente :

- **Les requêtes coûtent des demandes.** Un moteur de requêtes envoie une demande par titre, par localisation, par tableau.
- **Les noms de rôles reconnus sont gratuits.** Chaque lecteur de tableau renvoie ses publications, et la liste de reconnaissance détermine lesquelles obtiennent un score.

Le secteur 53 montre l'écart : 7 requêtes et 37 noms de rôles reconnus. Sweepy demande sept mots et correspond tout de même à une publication intitulée `distribution supervisor`.

Le budget de requêtes réduit la première liste, jamais la seconde :

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`search.max_queries` vaut par défaut 12 et `search.max_query_pairs` vaut par défaut 12, ce qui limite les titres multipliés par les localisations. Les 23 secteurs réunis atteignent le plafond, de sorte qu'un balayage sélectionnant tout envoie 12 requêtes et reconnaît 1 005 noms de rôle.

## Empilement des secteurs

`search.sectors` prend une liste, de sorte que les champs associés s'empilent :

```yaml title="profiles/warehouse_ops.yaml"
search:
  sectors: ["53", "51"]
```

L'empilement suit deux règles :

- **Les doublons sont fusionnés.** Un titre apparaissant dans deux secteurs devient une seule requête.
- **Sweepy supprime une exclusion lorsque un autre secteur sélectionné liste ce titre.** Le secteur 53 exclut `case manager` en tant qu'emploi différent, tandis que le secteur 21 le souhaite. La sélection des deux conserve les gestionnaires de dossiers en travail social, car `_prune_excludes` supprime une exclusion lorsqu'un titre souhaité correspond à celui-ci.

Le même élagage s'applique à `search.exclude_titles`, de sorte qu'une exclusion manuscrite ne peut pas supprimer le titre propre à un secteur.

## Titres locaux

Un bloc de localisation stocke deux listes par titre canonique :

| Clé | Ce qu'elle fait |
|:----|:-------------|
| `search` | Le titre local devient une requête, dans le budget de `max_locale_queries` |
| `match` | Le titre local rejoind la liste de reconnaissance, sans requête propre |

Le pays du profil sélectionne le bloc, et `search.locale` le remplace. Un profil commercial `GB` envoie `sales assistant`, `sales advisor` et `sales executive` comme requêtes et atteint 46 intitulés reconnus. Un profil `ES` reconnaît 54 intitulés et met en file sept requêtes en espagnol, dont quatre correspondent au `max_locale_queries` par défaut.

L'italien correspond à deux pays, et aucun secteur ne dispose encore d'un bloc italien. Un profil italien exécute les canons anglais. [Précautions relatives aux locales](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) couvrent le reste du routage.

## Identifiants et postes

Un secteur énumère les mots identifiant et poste utilisés par un champ. Les filtres proviennent des listes `shifts`, `credentials_required` et `credentials_excluded` propres au profil :

```yaml title="profiles/warehouse_ops.yaml"
search:
  sectors: ["53"]
  shifts: [first, second]
  credentials_excluded: [CDL-A]
```

- **Le secteur propose, le profil décide.** Le secteur 53 énumère six mots poste et six mots identifiant, et Sweepy applique un filtre lorsque le profil en définit un.
- **Un filtre qui viderait le balayage est annulé et l'indique.** L'exécution se poursuit avec le filtre désactivé.
- **Les filtres sont en anglais.** `jornada completa` ne correspond pas à `full-time`, il faut donc laisser les filtres vides en dehors d'un marché anglophone.

## Couverture

L'étiquette `coverage` mesure la proportion des recrutements d'un champ qui apparaissent sur un point de terminaison ouvert :

| Étiquette | Signification | Secteurs |
|:------|:--------|:--------|
| `high` | La plupart des postes sont publiés sur une plateforme lue par Sweepy | 11, 13, 15, 27, 29, 31, 35, 41, 43, 53 |
| `medium` | Les postes de supervision et de bureau sont publiés. Le travail à l'heure n'est souvent pas publié | 17, 19, 21, 25, 33, 37, 39, 49, 51 |
| `low` | La plupart des recrutements se font via des recommandations, des syndicats ou un processus papier | 23, 45, 47, 55 |

Un secteur `low` renvoie encore des offres d'emploi. Il en renvoie moins, et un résultat discret dit davantage sur le domaine que sur la recherche. Le travail juridique et les postes militaires obtiennent `low` car les entreprises recrutent par réseau et les forces armées recrutent via leur propre canal.

## Le configurer

Définissez un secteur dans le profil :

```yaml title="profiles/paralegal_nyc.yaml"
search:
  sectors: ["23"]
  titles: ["paralegal", "legal assistant"]   # optional, stacks on top
  location: "New York, NY"
  max_queries: 12
```

Ou écrasez un profil depuis la ligne de commande :

```powershell title="Terminal - terminal"
sweepy --sector 53 --location "Newark, NJ" --radius 25 --radius-unit mi
sweepy --sector 41,43 --locations "London, UK" --nationwide
```

`--sector` accepte un seul code, une liste séparée par des virgules, ou `all`. L'assistant de configuration collecte plutôt des intitulés ; ajoutez donc `sectors` au profil qu'il écrit lorsque vous souhaitez le catalogue.

## Générer un profil à partir d'un secteur

`tools/make_sector_profile.py` lit un fichier de secteur et vérifie les panneaux employeurs que vous indiquez. Il écrit ensuite un profil ayant la même structure que `profiles/warehouse_ops.yaml` :

```powershell title="Terminal - terminal"
python tools/make_sector_profile.py --sector 29 --name "Healthcare" `
  --location "New York, NY" --zip 10029 --radius 20 `
  --companies "Mount Sinai" "Northwell Health" --out profiles/healthcare.yaml
```

| Drapeau | Ce qu'il fait |
|:-----|:-------------|
| `--sector` | Un seul code ou une liste séparée par des virgules |
| `--companies` | Noms d'employeurs sondés sur chaque point de terminaison de panneau public, en parallèle |
| `--workers` | Sondages en parallèle, 8 par défaut |
| `--verify` | Lit une page en direct et rapporte des comptes |
| `--out` | Écrit le profil. L'affiche s'il est omis |

Une entreprise sans conseil d'administration confirmé est placée sur une liste non vérifiée et reste exclue du fichier. Un profil ne contient jamais de supposition.

## Limites

- **Un secteur constitue un point de départ.** Ajoutez `titles` pour les termes de niche utilisés par votre marché, car un secteur couvre un groupe SOC entier.
- **Les étiquettes de couverture ne mesurent pas votre adéquation.** Un secteur `high` renvoie davantage de publications, pas de meilleures. Le scoring détermine l'adéquation.
- **Aucun secteur ne remplace un CV.** Le pourcentage de correspondance provient toujours de la superposition des mots-clés, et un secteur définit quelles publications entrent dans la comparaison.
- **Les blocs locaux sont en retard par rapport au catalogue.** L'italien n'en possède aucun, même si deux pays lui correspondent.
