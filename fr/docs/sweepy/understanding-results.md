# Comprendre vos résultats

> Apprenez à lire les rapports PDF, les pourcentages de correspondance, les badges liés aux annonces d’emploi et les données exportées en format CSV.

Vous avez effectué votre première recherche et généré vos fichiers de rapport quotidiens. Cette page vous guide à travers les données trouvées par Sweepy.

[Ouvrez le rapport d'exemple](https://github.com/pvega62/sweepy/blob/main/docs/sample_report.pdf) provenant de la recherche de Alex en tant que paralégal. Il affiche six résultats pour une seule catégorie de CV. Utilisez-le comme référence pour suivre les étapes.

## Lecture des rapports PDF

Ouvrez le fichier PDF dans votre dossier `results`. Sweepy crée un répertoire avec 6 éléments par page, classés par ordre décroissant du pourcentage de correspondance.

Chaque élément représente une offre d’emploi active. Voici un exemple de résultat issu de la recherche d’Alex en tant que paralégal :

```powershell title="Fiche de poste d'exemple"
┌────────────────────────────────────────────────────────────────────────┐
│  Rank: #1                                                              │
│  Match: 92% MATCH                                                      │
│  [SUBMIT: Alex_Rivera_Resume]                                          │
│  [STANDARD / QUICK APPLY]                                              │
│                                                                        │
│  Role: Entry-Level Legal Assistant - NY 2027                           │
│  Company: Milbank LLP                                                  │
│  Location: New York City Metropolitan Area                             │
│                                                                        │
│  Overview: Milbank hires entry-level legal assistants into a           │
│  single practice area, handling case files, document                   │
│  productions, docket monitoring, filings, and cite-checking.           │
│  Key Requirements: A four-year college degree required by the          │
│  time employment commences, plus Microsoft Office and Adobe            │
│  Acrobat proficiency.                                                  │
│  Application Tip: The only stated bar is a four-year degree by         │
│  the start date, and Alex earns one in May 2026.                       │
│                                                                        │
│  Comp & Benefits: $63K - $65K  |  Not disclosed                        │
│  Application Format: Standard Application                              │
│  Apply: [Apply on Linkedin Job Board]                                  │
└────────────────────────────────────────────────────────────────────────┘
```

[![En-tête du rapport concernant la recherche d'Alex sur les assistants juridiques, suivi de la première fiche correspondant à 92 %](./sample_report_header.png)](./sample_report_header.png « Ouvrir l'image en pleine résolution »)

### Score de correspondance
L’algorithme analyse la description de l’emploi et la compare avec le texte extrait de votre CV ou de votre fichier Word. Le chevauchement des exigences représente 60 % du score total, tandis que le chevauchement des mots-clés représente les 40 % restants :

- Le **chevauchement des exigences** mesure la partie de la description de l’emploi qui est déjà présente dans votre CV.
- La **coincidence de mots-clés** mesure le vocabulaire de votre CV qui est répété dans l’annonce d’emploi. Un score de **75 %** signifie que l’annonce et votre CV couvrent la plupart des mêmes termes importants pour les deux critères évalués. Un terme indiqué comme obligatoire pèse le double d’un terme non étiqueté, tandis qu’un terme préféré pèse la moitié.

Un score de **75 %** signifie que l’offre d’emploi et votre CV couvrent la plupart des mêmes critères évalués pour les deux indicateurs. Un critère indiqué comme obligatoire pèse le double d’un critère non spécifié, tandis qu’un critère souhaitable pèse la moitié.

Lorsqu’une recherche est effectuée, une étiquette « `75% KEYWORD OVERLAP` » est affichée à côté du score. Cette étiquette représente le score global, et non la part de 40 %. Un modèle connecté via le Model Context Protocol (MCP) peut définir son propre pourcentage ; dans ce cas, l’étiquette affichée est « `75% MATCH` ». La fiche d’exemple montre l’étiquette d’un agent. Le [guide de notation](https://pvega62.github.io/software/fr/docs/sweepy/guides/scoring-and-limits.md) explique la formule complète utilisée pour calculer le score.

`get_jobs` retourne le texte analysé de chaque section d’un CV présentée dans `resume_documents`. Le modèle lit ce fichier au lieu de votre liste de mots-clés, puis l’évalue selon la manière dont un système de suivi des candidats analyse ce contenu. Un terme situé à l’intérieur d’une table, d’un en-tête, d’une image ou d’une barre latérale pèse moins que le même terme dans une section standard.

:::tip
Le badge `keywords_weight` indique la section de votre CV vers laquelle l’annonce d’emploi a été dirigée par le système Sweepy. Si votre profil spécifie une section particulière, le système enverra l’annonce correspondante. Pour les profils contenant un seul CV, le nom du fichier CV sera utilisé comme nom de la section.
:::

### Les informations sur la rémunération et les avantages sont présentées sous une forme structurée : Sweepy récupère les données relatives aux salaires disponibles dans les annonces, et les plateformes comme Built In NYC fournissent des champs définis. Le site Workable ne transmet pas de données salariales directement ; dans ce cas, Sweepy utilise la première information fiable trouvée dans l’annonce
Le badge `[SUBMIT: <resume track>]` nomme le parcours de CV vers lequel Sweepy a redirigé l'offre d'emploi. Lorsque votre profil définit `resume.tracks`, le moteur envoie chaque publication vers le parcours qui partage le plus de termes avec elle. Le badge s'affiche dans la couleur de ce parcours. Un profil à un seul CV utilise le nom du fichier du CV comme nom de parcours.

### Rémunération et avantages
La section Rémunération affiche une plage formatée lorsque Sweepy trouve des données salariales. Les métadonnées de Greenhouse, les plages salariales de Lever et les échelons de rémunération d'Ashby fournissent des champs structurés. Le tableau de New York City, Built In NYC, indique la rémunération sur chaque publication, et Sweepy la lit. Workable n'envoie pas de données salariales, donc Sweepy extrait la première valeur fiable à partir du texte de la publication.

Les fiches indiquent l’unité de temps de travail utilisée : les postes à temps partiel sont désignés par « `$45 - $55 / hour` », ceux à temps plein par « `$8K - $10K / month` », et ceux annuels par « `$85K - $110K` ». La fonctionnalité « Sweepy » ignore les informations relatives aux bonus, aux participations au capital, aux tours de financement ou aux indemnités. Définissez dans votre profil que seules les informations structurées soient affichées (paramètre « `search.salary_from_description: false` »).

[![Cartes deux à quatre avec des scores de correspondance, un tarif horaire, une plage salariale, et une carte où Sweepy n'a pas trouvé de données salariales](./sample_report_cards.png)](./sample_report_cards.png "Ouvrir l'image en résolution complète")

Le filtre `search.min_salary` compare les salaires annuels. Sweepy convertit un taux horaire en fonction de 2 080 heures de travail par an, ainsi qu’un taux mensuel en fonction de 12 mois. Il supprime ensuite tous les postes dont le salaire annuel maximal est inférieur à `search.min_salary`.

Une carte dont le prix est indiqué dans une autre devise affiche aussi le montant dans ta devise, avec la date du taux de change :

```text title="Converted pay on a card"
Comp & Benefits: CA$95,000 - CA$110,000 / year  ≈ 70K - 81K USD / year @ 2026-12-08  |  Not disclosed
```

`report.currency_conversion` le contrôle. La devise par défaut est celle de ton pays de profil, et un profil qui écrit `target: "USD"` l'enregistre. La valeur convertie apparaît dans les fichiers CSV et JSON sous la forme `converted_currency`, `converted_min_amount`, `converted_max_amount`, `fx_rate`, `fx_as_of`, et `converted_comp`. Les taux proviennent du flux de données de référence de la Banque centrale européenne via `api.frankfurter.app`, qui ne nécessite pas de clé, et `data/fx/rates.json` C'est un instantané figé, donc un balayage hors ligne s'affiche quand même. Une paire sans cours conserve sa valeur d'origine au lieu d'en afficher une inventée.

Les avantages sont toujours affichés sous la forme `Not disclosed`, sans modèle. Un modèle connecté via MCP écrit les deux lignes via `submit_judgments` et peut fournir des données de paiement qui n’ont jamais été publiées par le conseil d’administration.

### Conseils d’application et guide pratique
Une suggestion pour chaque carte et le tableau de stratégie de clôture ont des objectifs différents : chaque carte affiche sa propre suggestion, et le rapport se termine par un tableau de stratégies.

Le conseil d’application est affiché sur chaque carte. L’évaluateur sélectionne les trois termes communs entre l’annonce et votre CV, puis les présente en une seule phrase. Si aucun terme ne correspond, la suggestion devient générale.

```text title="Lignes d'astuces d'application"
Highlight your Litigation Support, document management, court filings experience in your application.
Tailor your cover letter to the core responsibilities listed in the role.
```

Un modèle peut remplacer la ligne `submit_judgments` par le champ `alignment`.

Le guide pratique (Playbook) apparaît une fois par rapport, après la dernière carte de la page finale. Le titre est `APPLICATION STRATEGY // DUAL RESUME ROUTING & WORKFLOW PLAYBOOK`. Le tableau regroupe les rôles associés aux différentes plateformes et indique le nombre de rôles couverts par chaque CV.

[![La carte finale et le guide pratique d’application, listant six rôles par parcours de CV](./sample_report_playbook.png)](./sample_report_playbook.png "Ouvrez l’image à pleine résolution")

Via le MCP, un assistant peut remplacer ces informations par sa propre note stratégique. Transmettez ce texte à la fonctionnalité « `render_report` » sous forme de texte normal ; il sera affiché de manière similaire à ce que vous avez saisi. Les symboles & et < seront conservés tels quels, les sauts de ligne seront transformés en nouveaux paragraphes, et l’indication « `**bold**` » servira à mettre en évidence certains éléments. La fonctionnalité « Sweepy » enregistre cette note avec les données de la session de recherche. Les futures versions du rapport conserveront cette information.

Chaque fiche renvoie vers l'annonce elle-même. Un lecteur local te redirige vers la page « Carrières » de l'employeur, tandis qu'un agrégateur te redirige vers le site d'annonces d'origine. En cliquant sur `[Apply on <platform> Job Board]` ça ouvre cette page dans ton navigateur. Sweepy lit les offres d'emploi directement depuis dix plateformes d'employeurs, dont Greenhouse, Lever, Ashby, Workable, SmartRecruiters et Workday. Les 24 sites nationaux et les 18 sites Computrabajo fournissent leurs propres liens. Une offre que Sweepy n’a pas pu lire apparaît dans le bloc de transfert sous la forme d’un lien de recherche prérempli pour ce canal.

## Badges liés aux annonces d’emploi et parcours de CV

Sweepy analyse chaque annonce pour détecter les éléments nécessitant une réponse détaillée et ajoute un badge à chaque carte. Ce badge indique l’importance des efforts requis avant d’ouvrir le lien.

- Les **cartes Slate** correspondent aux candidatures standard ou aux demandes de postulation rapide. L’application demande l’envoi d’un CV et des informations de contact de base. La traitement de ces candidatures prend généralement quelques minutes.
- Les **cartes Amber** nécessitent des réponses écrites détaillées. L’application exige des exemples de portefeuille, une lettre de couverture ou des textes personnalisés sur l’entreprise.

:::tip[Stratégie de gestion du temps]
Utilisez les badges pour gérer votre rythme de travail : soumettez entre cinq et dix candidatures de type Slate pendant une pause de 15 minutes. Réservez les candidatures de type Amber pour des moments où vous disposez d’une heure entière pour rédiger des réponses adaptées.
:::

## Utilisation de l’exportation CSV

Outre le fichier PDF, l’application génère également un fichier CSV contenant des données brutes sous forme de tableau. Le format CSV permet un suivi efficace des candidatures

Le fichier PDF est conçu pour la lecture et l’ouverture en ligne, tandis que le fichier CSV facilite le suivi des candidatures dans des outils comme Microsoft Excel ou Google Sheets. Chaque ligne du fichier CSV contient les mêmes informations que les badges affichés sur l’interface, ainsi que des extraits des postulations (jusqu’à 1 000 caractères).

Le PDF convient à la lecture et à l'ouverture de liens. Le CSV prend en charge le suivi du pipeline. Chaque ligne contient 48 colonnes. Les champs de la carte, un extrait de la publication et les huit colonnes de suivi composent l'ensemble. `export.description_chars` fixe par défaut la longueur de l'extrait à 1 000 caractères et coupe au point de fin de phrase. Définissez-le sur `0` pour tout le corps du texte. L'extrait respecte la limite de 2 000 caractères d'une cellule Notion et se lit clairement dans Excel. Les colonnes `badge`, `match_score`, `min_amount`, `max_amount`, `currency`, `key_matches`, `missing_skills` et `playbook` répètent les valeurs que le PDF affiche sous forme de badges, de pourcentages, de plages salariales et de conseils de candidature.

### Couverture par format

Le balayage classe les postes une seule fois et écrit cette liste dans chaque fichier. Un poste conserve le même rang, score, intitulé, employeur et lien dans le PDF, le PNG, le CSV et le JSON. Le nombre diffère, car un PDF contenant 400 cartes est illisible.

Le guide, la ligne de commande et l'outil MCP `run_sweep` appellent tous le même pipeline, de sorte que les trois écrivent les mêmes fichiers.

- **Le CSV et le JSON listent chaque poste.** Les lignes restent dans l'ordre de rang, de 1 à N.
- **Le PDF et le PNG affichent les 24 meilleurs.** `report.max_cards` (24) et `report.max_postings` (300) limitent tous deux le nombre de pages, et la valeur positive la plus faible s'applique. Définissez l'un ou l'autre sur `0` pour supprimer cette limite.
- **Un PDF plafonné l'indique sur la première page.** Il affiche : « Ce PDF imprime les 24 meilleurs des 300 postes. Les fichiers CSV et JSON listent les 300 postes au total. » La ligne de couverture mentionne `24 of 300 Live Links` dans la même phrase.
- **Un balayage vide écrit néanmoins chaque fichier demandé.** Le PDF indique qu'aucun poste ne correspond, le CSV conserve sa ligne d'en-tête, et le JSON conserve le `[]`. Un balayage qui ne trouve rien de nouveau parce que vous avez déjà vu les postes se comporte de la même manière.

### Importation dans Notion : L’application Notion ajoute les lignes du fichier CSV à une base de données complète. Elle ne met jamais à jour les données existantes ; importez donc le fichier une seule fois pour suivre les modifications ultérieures depuis Notion
Le fichier CSV se termine par huit colonnes de suivi : `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact` et `notes`. Remplissez-les au fur et à mesure que votre processus avance. Faites un double-clic sur le fichier `.csv` pour l’ouvrir dans Excel, ou téléchargez-le dans Google Sheets.

Sweepy lit les données exportées précédemment pour le même profil et copie vos entrées dans le fichier le plus récent. Un rôle que vous avez marqué comme **Appliqué** lundi reste indiqué comme **Appliqué** vendredi. Les correspondances se font en fonction du lien de publication ; un lien remplacé conserve donc les mêmes informations relatives au rôle, à l’entreprise et à la localisation. Vous pouvez désactiver ces colonnes en utilisant `export.tracking: false` dans le profil, ou depuis les **Paramètres de nettoyage** (Sweep Settings).

### Lecture des salaires et des dates

- **`currency` nomme l'étiquette Sweepy stockée, et non la devise imprimée par le tableau.** Le parseur lit `$`, `€` et `£`, ainsi que USD, EUR, GBP, CAD et AUD. Toute autre devise bascule vers `USD`, de sorte qu'une carte en dirham ou en naira peut afficher `USD`.
- **Un point utilisé comme séparateur des milliers laisse un espace vide.** `45.000 €` est lu comme `45.0`, ce qui fait que l'intervalle se contracte et que `min_amount` reste vide. Les bulletins de paie allemands, néerlandais, italiens et portugais sont rédigés de cette manière.
- **L'horodatage du nom de fichier suit `export.timezone`.** `local` utilise l'horloge de la machine, `UTC` fixe le temps universel coordonné, et un nom IANA tel que `Europe/London` ou un décalage tel que `+01:00` marque les fichiers avec une autre zone horaire.

[Précautions relatives aux régions linguistiques](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) couvrent l'ensemble du routage en dehors des États-Unis.

### Importer dans Notion
Notion ajoute des lignes CSV à une base de données sur toute la page. Elle ne met jamais à jour les lignes existantes ; importez donc un seul fichier et suivez les modifications ultérieures au sein de Notion.

Pour importer le fichier CSV dans une base de données Notion :
1. Ouvrez votre espace de travail Notion.
2. Créez une page et sélectionnez **Tableau** ou **Panneau de contrôle** sous **Commencer**.
3. Ouvrez le menu `...` dans la base de données affichée en plein écran, choisissez **Fusionner avec un fichier CSV**, puis sélectionnez le fichier que vous avez généré.
4. Associez chaque colonne du fichier CSV à une propriété de Notion. Notion créera une propriété pour chaque en-tête ; les en-têtes qui correspondent à des propriétés existantes seront utilisés pour remplir ces nouvelles propriétés.

Notion ne peut pas créer de relations, de résumés ou de formules à partir d’un fichier CSV.

## Votre recherche quotidienne…

Vous avez installé Sweepy et configuré votre profil de recherche. Vous avez également lu vos premiers rapports de résultats.

Vous disposez maintenant de tout ce dont vous avez besoin pour automatiser votre recherche d’emploi. Exécutez la recherche chaque matin, puis postulez pour les candidatures qui vous intéressent le plus.

_Bonne chance._
