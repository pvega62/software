# Découvrez Sweepy

> Découvrez comment Sweepy automatise votre recherche d’emploi sur 79 boards, 21 sites nationaux d’offres et 42 pays.

Sweepy automatise votre recherche d’emploi en collectant les offres disponibles et en analysant votre CV. Il évalue ensuite ces offres en fonction de vos compétences et génère un rapport quotidien des correspondances.

Sweepy s’adapte à vos besoins grâce à un fichier de configuration ; vous pouvez sélectionner des catégories telles que « Paralégal », « Analyste » ou « Coordinateur ».

## Connaissances de base avec Alex

Tout au long de ce guide, vous suivrez **Alex**, qui vient de se diplômer en sciences politiques et cherche des postes de « Paralégal » ou d’« Assistant juridique » à **New York City ». Alex n’a jamais utilisé de terminal, n’a jamais écrit de code et n’a même jamais vu de fichier de type YAML.

Ce guide vous accompagne, ainsi qu’Alex, depuis la mise en place jusqu’à une recherche d’emploi entièrement automatisée. Sweepy évalue les offres les mieux adaptées à votre profil et crée un répertoire PDF que vous pourrez utiliser quotidiennement.

:::note
Vous n’avez pas besoin d’expérience en programmation pour utiliser Sweepy ; ce guide explique chaque étape du processus.
:::

## fonctionnalités principales de Sweepy

Sweepy vous fournit tout ce dont vous avez besoin pour trouver plus rapidement votre prochain emploi.

- **Recherche multiplateforme** scanne quatre moteurs intégrés. Les lecteurs employeurs ouvrent des boards sur Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Workday, Personio, Recruitee, Rippling et Built In NYC. Les flux sans clé retournent JSON, quatre agrégateurs nécessitent une clé gratuite, et JobSpy lit LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri et BDJobs. Élargissez la liste avec trois moteurs optionnels.
- **Secteurs au lieu d'une liste de titres** sélectionne l'un des 23 grands groupes SOC. Un secteur fournit de 7 à 9 intitulés de recherche ainsi qu'une liste de reconnaissance plus large de 32 à 53 noms de postes. Il indique également les intitulés à exclure et les qualifications attendues par un champ.
- **Une recherche en dehors des États-Unis** couvre 42 pays dans neuf locales, 21 boards nationaux, 18 sites Computrabajo et 19 pays Adzuna. Sweepy redirige Indeed selon le pays et remplace par des intitulés d'offres locaux. Il filtre les annonces mentionnant un autre pays.
- **Évaluation intelligente des CV** : Sweepy lit votre fichier PDF ou Word de CV et extrait vos compétences. Il dirige chaque offre d’emploi vers la catégorie de CV correspondante, puis évalue votre profil en fonction de ces critères. Le système fonctionne sans clés API ni services payants.
- **Filtrage des liens cassés** : Sweepy vérifie chaque offre avant que vous ne la consultiez. Il supprime les offres dont le lien est indisponible (statut “perdu”, page 404 ou erreur de connexion). Les limites de fréquence d’utilisation, les blocages de bots et les erreurs de serveur font que ces offres sont marquées dans le rapport sous la forme `unverified`.
- **Rapports PDF quotidiens** : Les résultats sont compilés dans un fichier PDF. Chaque page contient par défaut six informations sur les offres d’emploi, avec des liens cliquables, des plafonds salariaux indiqués et des badges codés par couleur.
- **Feuille de suivi du pipeline** exporte un CSV comportant 41 colonnes, incluant tous les champs de carte ainsi qu'un extrait d'annonce de 1 000 caractères, accompagné d'un fichier JSON destiné à d'autres outils. Le CSV se termine par huit colonnes de suivi des offres. Elles couvrent la date de candidature, l'état, l'étape de l'entretien, le montant de l'offre, la date de l'offre, la date de relance, le contact et les notes. Sweepy conserve les valeurs que vous saisissez pour des balayages ultérieurs du même profil. Ouvrez le CSV dans Microsoft Excel, Google Sheets ou Notion. Le PDF propose une lecture classée avec des liens cliquables pour postuler. La feuille de calcul enregistre l'intégralité du pipeline, y compris les postes dépassant la limite de cartes du PDF.

## Comment cela fonctionne

Une campagne de recrutement réussie suit cinq étapes.

1. **Chargez votre profil.** Sweepy lit votre fichier de configuration, qui contient vos titres de poste, votre lieu de travail et l’emplacement de votre CV.
2. **Découvrez les postes disponibles.** Sweepy parcourt les plateformes de recrutement et les flux d’offres d’emploi pour trouver des annonces correspondantes.
3. **Valider les liens.** Sweepy vérifie chaque lien et supprime les annonces retournant un statut « gone », une page soft-404 ou une erreur de connexion. Les annonces comportant des liens non vérifiables restent dans l'exécution, marquées `unverified`.
4. **Évaluation des correspondances.** Sweepy analyse votre fichier de CV en PDF ou Word et calcule un pourcentage de correspondance pondéré pour chaque poste.
5. **Générer des rapports.** Sweepy compile les résultats sous forme de fichiers PDF et CSV, ou les exporte sous format JSON.

**Diagramme**

```mermaid
flowchart TD
    A["Charger le profil<br/>titres d'emploi, localisation, chemin du CV"] --> B["Découvrir les postes<br/>plateformes de recrutement et flux d'offres"]
    B --> C["Valider les liens"]
    C -->|introuvable, soft-404 ou erreur| D["Supprimer la publication"]
    C -->|accessible| E["Conserver la publication"]
    C -->|limite de débit, blocage par bot, 5xx| F["Conserver la publication, marquée comme non vérifiée"]
    E --> G["Noter les correspondances<br/>mots-clés du CV par rapport à la publication"]
    F --> G
    G --> H["Générer des rapports<br/>PDF, CSV, JSON"]
```

**ASCII**

```text title="ASCII diagramme"
 [Load profile]
   job titles, location, resume path
        |
        v
 [Discover roles]
   hiring platforms and job feeds
        |
        v
 [Validate links]
        |
        +--> gone, soft-404, or error ---- drop posting
        |
        +--> reachable ------------------- keep posting
        |
        +--> rate limit, bot block, 5xx -- keep it, marked unverified
        |
        v
 [Score matches]
   resume keywords against the posting
        |
        v
 [Generate reports]
   PDF, CSV, JSON
```

## Limitations

Par conception, Sweepy couvre uniquement une partie limitée du marché du travail. Il est associé à un modèle linguistique via le serveur [Model Context Protocol (MCP)](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-integration.md), qui gère les paramètres par défaut. Lorsque les résultats fournis par l’outil Solo et ceux du serveur MCP sont identiques, cette limitation affecte les deux versions de Sweepy.

| Limitation | Outil Solo | Avec le serveur MCP | Solution de contournement |
|---|---|---|---|
| Scores de correspondance | Compte les mots-clés communs entre votre CV et l'annonce. La carte affiche `KEYWORD OVERLAP`. | `submit_judgments` définit son propre pourcentage, et la carte affiche `MATCH`. Le modèle évalue le CV analysé de la même manière qu'un système de suivi des candidatures l'analyse. | Augmentez `resume.keywords_weight` depuis la tuile **Paramètres de balayage**, puis ajoutez manuellement `resume.synonyms` groupes. L'assistant vous laisse gérer les synonymes. |
| Rémunération et avantages | Affiche une fourchette salariale divulguée, lue dans des champs structurés des boards ou dans le texte de l'annonce. Les avantages affichent toujours `Not disclosed`. | `submit_judgments` fournit l'une ou l'autre valeur. | Remplissez les colonnes `comp` et `benefits` dans votre export CSV. |
| Badges et format d'application | Déduit Amber ou Slate à partir d'une liste fixe de mots-clés dans le moteur. | `submit_judgments` remplace les deux champs. | Vérifiez le badge auprès de l'annonce en direct avant de vous y fier. |
| Résumés, exigences et conseils de candidature | Extrait le texte de l'annonce et l'évalue par rapport à votre CV. | `submit_judgments` les réécrit, et `render_report` accepte un playbook personnalisé. | Modifiez les champs dans votre CSV ou votre export JSON. |
| Texte du CV | Lit la couche textuelle des fichiers PDF et Word. Un scan ne retourne rien à évaluer. | Le modèle lit le scan grâce à la vision et transmet les compétences. | Liste vos compétences dans `resume.must_have_skills`. L'étape des compétences indispensables de l'assistant couvre ce point. |
| Couverture | Lit dix lecteurs employeurs, 21 boards nationaux, six flux sans clé et quatre agrégateurs avec clé via quatre moteurs intégrés. Les moteurs optionnels ajoutent 49 boards supplémentaires. | `import_jobs` ajoute des postes provenant de n'importe où. | Ajoutez des lignes de semence dans `data/sources/`, ou nommez des boards dans `sources.<reader>`. |
| Flux d'offres d'emploi | Désactivés tant que vous ne les activez pas. Chaque flux renvoie jusqu'à 25 annonces par titre pour les 3 derniers jours. | Même interrupteur. | Activez ou désactivez un site sous `sources.jobspy`, comme `glassdoor`. |
| Paiement dans une autre devise | Lit `$`, `€` et `£`, ainsi que USD, EUR, GBP, CAD et AUD. Toute autre devise utilise par défaut `USD`, et un point utilisé comme séparateur des milliers laisse une case vide. | Même analyseur. | Lisez la colonne `currency` avant de faire confiance à un plafond, ou supprimez `min_salary` et classez par score. |
| Titres et filtres dans une autre langue | Les titres locaux arrivent via un bloc de secteur pour huit locales. Les filtres de décalage, d'horaires et de crédentiel correspondent uniquement aux termes anglais. | Mêmes limites. | Définissez `search.locale`, puis saisissez les termes réellement utilisés par les annonces locales. |
| Vérifications de lien | Une erreur de connexion supprime l'annonce. | Même procédure. | Conservez l'export JSON et vérifiez à nouveau vos principaux objectifs sur le site de l'entreprise. |
| Longueur du PDF | Limite le PDF à 24 cartes et indique le nombre total à la première page. | Même règle. | Définissez `report.max_cards`. Une valeur de 0 supprime cette limite, et vos exports CSV et JSON listent chaque poste. |
| Fragilité du scraper | Le scraper cesse de fonctionner lorsque le site web modifie son formatage ou renforce ses restrictions de fréquentation. | Même comportement. | Exécutez d’abord `--debug`, puis `--logs` pour lister les erreurs sources. Une erreur source n’arrête jamais la procédure de recherche automatique. |

## Guide de planification des mises à jour

Ce guide vous guide à travers quatre étapes :

1. **Installez** Sweepy sur votre ordinateur. Voir [Installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md).
2. **Configurez** un profil de recherche d’emploi personnalisé, comme celui d’Alex, un paralégal à New York. Voir [Configuration de Sweepy](https://pvega62.github.io/software/fr/docs/sweepy/setup.md).
3. **Exécutez** votre première recherche d’emploi automatisée et observez son fonctionnement. Voir [Première recherche](https://pvega62.github.io/software/fr/docs/sweepy/first-sweep.md).
4. **Lisez** votre rapport PDF personnalisé et comprenez les résultats, les badges obtenus ainsi que les stratégies d’application. Voir [Interprétation des résultats](https://pvega62.github.io/software/fr/docs/sweepy/understanding-results.md).
5. **Sélectionnez un champ** dans le catalogue de 23 secteurs, et passez outre la liste des titres. Voir [Secteurs d'emplois](https://pvega62.github.io/software/fr/docs/sweepy/reference/sectors.md).
6. **Recherche à l'étranger** avec les paramètres nécessaires à un marché en dehors des États-Unis. Voir [Précautions relatives aux locales](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md).

:::tip[Où se trouve Sweepy]
Sweepy est open source. Consultez le [code source](https://github.com/pvega62/sweepy), signalez les problèmes rencontrés sur [Issues](https://github.com/pvega62/sweepy/issues), ou téléchargez un fichier ZIP depuis [Releases](https://github.com/pvega62/sweepy/releases). GitHub vous permet d’accéder à ces informations sans avoir de compte.
:::
