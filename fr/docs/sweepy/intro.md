# Découvrez Sweepy

> Apprenez comment Sweepy automatise votre recherche d’emploi sur Greenhouse, Ashby, Lever, Workable et bien d’autres plateformes.

Sweepy automatise votre recherche d’emploi en collectant les offres disponibles et en analysant votre CV. Il évalue ensuite ces offres en fonction de vos compétences et génère un rapport quotidien des correspondances.

Sweepy s’adapte à vos besoins grâce à un fichier de configuration ; vous pouvez sélectionner des catégories telles que « Paralégal », « Analyste » ou « Coordinateur ».

## Connaissances de base avec Alex

Tout au long de ce guide, vous suivrez **Alex**, qui vient de se diplômer en sciences politiques et cherche des postes de « Paralégal » ou d’« Assistant juridique » à **New York City ». Alex n’a jamais utilisé de terminal, n’a jamais écrit de code et n’a même jamais vu de fichier de type YAML.

Ce guide vous accompagne, ainsi qu’Alex, depuis la mise en place jusqu’à une recherche d’emploi entièrement automatisée. Sweepy évalue les offres les mieux adaptées à votre profil et crée un répertoire PDF que vous pourrez utiliser quotidiennement.

:::note
Vous n’avez pas besoin d’expérience en programmation pour utiliser Sweepy ; ce guide explique chaque étape du processus.
:::

## Fonctionnalités

Sweepy vous fournit tout ce dont vous avez besoin pour trouver plus rapidement votre prochain emploi.

- La fonction de recherche multiplateforme permet de parcourir les systèmes de suivi des candidats Greenhouse, Ashby, Lever et Workable, qui hébergent des annonces d’emploi publiques. Elle lit également les annonces disponibles sur le site Built In NYC, ainsi que sur LinkedIn, Indeed, Glassdoor et ZipRecruiter une fois ces sources activées.
- **Évaluation intelligente des CV** : Sweepy lit votre fichier PDF ou Word de CV et extrait vos compétences. Il dirige chaque offre d’emploi vers la catégorie de CV correspondante, puis évalue votre profil en fonction de ces critères. Le système fonctionne sans clés API ni services payants.
- **Filtrage des liens cassés** : Sweepy vérifie chaque offre avant que vous ne la consultiez. Il supprime les offres dont le lien est indisponible (statut “perdu”, page 404 ou erreur de connexion). Les limites de fréquence d’utilisation, les blocages de bots et les erreurs de serveur font que ces offres sont marquées dans le rapport sous la forme `unverified`.
- **Rapports PDF quotidiens** : Les résultats sont compilés dans un fichier PDF. Chaque page contient par défaut six informations sur les offres d’emploi, avec des liens cliquables, des plafonds salariaux indiqués et des badges codés par couleur.
- **Feuille de calcul pour le suivi du processus** : Un fichier CSV est généré, contenant tous les champs des offres ainsi qu’un extrait de 1 000 caractères de chaque offre, accompagné d’un fichier JSON destiné à d’autres outils. Ce fichier CSV inclut des colonnes pour suivre l’avancement de l’offre (date de soumission, état, étape de l’interview, montant de l’offre, date de l’offre, date de suivi, contact et notes). Sweepy conserve les informations que vous saisissez pour les futures analyses du même profil. Le fichier CSV peut être ouvert avec Microsoft Excel, Google Sheets ou Notion ; le fichier PDF fournit une vue agréable des offres avec des liens pour postuler. La feuille de calcul enregistre l’ensemble du processus, y compris les informations dépassant le nombre maximal de lignes autorisé par le format PDF.

## Comment cela fonctionne

Une campagne de recrutement réussie suit cinq étapes.

1. **Chargez votre profil.** Sweepy lit votre fichier de configuration, qui contient vos titres de poste, votre lieu de travail et l’emplacement de votre CV.
2. **Découvrez les postes disponibles.** Sweepy parcourt les plateformes de recrutement et les flux d’offres d’emploi pour trouver des annonces correspondantes.
3. **Valider les liens.** Sweepy vérifie chaque lien et supprime les publications qui renvoient un statut d’inaccessibilité (page 404 ou erreur de connexion). Les publications contenant des liens non vérifiables restent dans le processus de traitement, mais sont marquées comme telles. 0.
4. **Évaluation des correspondances.** Sweepy analyse votre fichier de CV en PDF ou Word et calcule un pourcentage de correspondance pondéré pour chaque poste.
5. **Générer des rapports.** Sweepy compile les résultats sous forme de fichiers PDF et CSV, ou les exporte sous format JSON.

**Diagram**

```mermaid
flowchart TD
    A["Charger le profil<br/>intitulés de poste, lieu, chemin du CV"] --> B["Découvrir les offres<br/>plateformes de recrutement et flux d'offres"]
    B --> C["Valider les liens"]
    C -->|disparue, soft-404 ou erreur| D["Supprimer l'offre"]
    C -->|accessible| E["Conserver l'offre"]
    C -->|limite de débit, blocage robot, 5xx| F["Conserver l'offre, marquée non vérifiée"]
    E --> G["Évaluer les correspondances<br/>mots-clés du CV face à l'offre"]
    F --> G
    G --> H["Générer les rapports<br/>PDF, CSV, JSON"]
```

**ASCII**

```text title="ASCII diagram"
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
| Comparaison des scores | Le système compte les mots-clés communs entre votre CV et l’offre d’emploi. La carte affiche « `KEYWORD OVERLAP` ». | « `submit_judgments` » définit son propre pourcentage ; la carte affiche alors « `MATCH` ». Le modèle évalue votre CV de la même manière qu’un système de suivi des candidats. | Augmentez le score en utilisant l’option « `resume.keywords_weight` » dans la section **Paramètres de balayage** (Sweep Settings), et ajoutez manuellement des groupes de mots-clés avec « `resume.synonyms` ». Le guide vous laisse le soin de gérer les synonymes. |
| Salaires et avantages | Affiche une fourchette de salaires déclarée, extraite des champs structurés du conseil d’administration ou du texte de l’annonce. Les avantages sont toujours indiqués sous la forme de `Not disclosed`. | La valeur correspondante est fournie par `submit_judgments`. | Remplissez les colonnes `comp` et `benefits` dans votre fichier CSV. |
| Bannières et format de l’application | L’application détermine si elle utilise une bannière de type “Amber” ou “Slate” en se basant sur une liste prédéfinie de mots-clés intégrés dans son moteur. | La valeur `submit_judgments` annule les valeurs des deux champs concernés. | Vérifiez la bannière avant de l’utiliser, en comparant son contenu avec celui de la publication en ligne. |
| Résumés, exigences et astuces d’application | Extrait le texte de la publication et l’évalue en fonction de votre CV. | `submit_judgments` réécrit ces informations, tandis que `render_report` accepte un fichier de configuration personnalisé (playbook). | Modifiez les champs dans votre fichier CSV ou exportez-les via JSON. |
| Résumer le texte | Lire la couche de texte des fichiers PDF et Word ; une analyse par scan ne retourne aucun résultat utilisable pour l’évaluation. | Le modèle lit l’image scannée à l’aide de ses capacités visuelles et en extrait les informations nécessaires. | Indiquez vos compétences dans `resume.must_have_skills`. La section sur les compétences essentielles du guide vous y aide. |
| Coverage | Les requêtes concernent 42 entreprises ainsi que 5 catégories spécifiques („Built In NYC“). | La fonction `import_jobs` ajoute des informations sur les rôles des personnes impliquées, provenant de n’importe quelle source. | Il est possible d’ajouter des cibles aux fonctions `sources.greenhouse.boards`, `sources.ashby.orgs`, `sources.lever.companies` ou `sources.workable.slugs`. |
| Sources d’informations sur les postes | Désactivées jusqu’à ce que vous les activiez. Chaque source retourne jusqu’à 25 annonces par poste pour les derniers 3 jours. | Même interrupteur. | Activer ou désactiver un site en utilisant `sources.jobspy`, par exemple `glassdoor`. |
| Vérification des liens | Une erreur de connexion peut entraîner la suppression d’une annonce. | Même principe. | Conservez l’exportation via JSON et vérifiez à nouveau vos cibles principales sur le site de l’entreprise. |
| Longueur du fichier PDF | Limitez la taille du fichier PDF à 24 pages. | Même principe. | Définissez la valeur dans `report.max_cards` ; une valeur de 0 supprime cette limite, et les fichiers CSV ainsi que les listes issues de JSON affichent alors toutes les annonces. |
| Fragilité du scraper | Le scraper cesse de fonctionner lorsque le site web modifie son formatage ou renforce ses restrictions de fréquentation. | Même comportement. | Exécutez d’abord `--debug`, puis `--logs` pour lister les erreurs sources. Une erreur source n’arrête jamais la procédure de recherche automatique. |

## Guide de planification des mises à jour

Ce guide vous guide à travers quatre étapes :

1. **Installez** Sweepy sur votre ordinateur. Voir [Installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md).
2. **Configurez** un profil de recherche d’emploi personnalisé, comme celui d’Alex, un paralégal à New York. Voir [Configuration de Sweepy](https://pvega62.github.io/software/fr/docs/sweepy/setup.md).
3. **Exécutez** votre première recherche d’emploi automatisée et observez son fonctionnement. Voir [Première recherche](https://pvega62.github.io/software/fr/docs/sweepy/first-sweep.md).
4. **Lisez** votre rapport PDF personnalisé et comprenez les résultats, les badges obtenus ainsi que les stratégies d’application. Voir [Interprétation des résultats](https://pvega62.github.io/software/fr/docs/sweepy/understanding-results.md).

:::tip[Où se trouve Sweepy]
Sweepy est open source. Consultez le [code source](https://github.com/pvega62/sweepy), signalez les problèmes rencontrés sur [Issues](https://github.com/pvega62/sweepy/issues), ou téléchargez un fichier ZIP depuis [Releases](https://github.com/pvega62/sweepy/releases). GitHub vous permet d’accéder à ces informations sans avoir de compte.
:::
