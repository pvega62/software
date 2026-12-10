# Découvrez Sweepy

> Effectuez des recherches parmi les sources d'offres d'emploi prises en charge, tous métiers et tous pays confondus, avec des limites claires quant à la couverture du marché.

Sweepy automatise votre recherche d’emploi sur de nombreuses plateformes de recrutement. Une seule commande rassemble les offres d’emploi disponibles et lit votre CV. Sweepy évalue ensuite chaque offre en fonction de vos compétences et rédige un rapport quotidien des correspondances possibles.

Sweepy accepte les titres d’emploi issus de son catalogue composé de 23 catégories différentes. L’outil recherche les informations disponibles dans votre pays, et la couverture du marché du travail varie en fonction de la source et du marché concerné. Sweepy ne garantit pas une couverture complète du marché du travail.

## Connaître Alex

Tout au long de ce guide, vous suivrez **Alex**. Alex vient de obtenir son diplôme en Sciences Politiques et cherche des emplois de **paralégal** et d’**assistant juridique** à **New York City**. Alex n’a jamais utilisé de terminal, n’a jamais écrit de code, et n’a même jamais vu de fichier commençant par YAML.

Ce guide vous accompagne, vous et Alex, depuis la configuration jusqu’à un « sweep » d’offres d’emploi entièrement automatisé. Sweepy identifie les postes les plus pertinents par rapport à un véritable CV et crée un répertoire PDF que vous pouvez utiliser au quotidien.

:::note
Vous n’avez pas besoin d’aucune expérience en programmation pour utiliser Sweepy. Ce guide explique chaque étape depuis le début.
:::

## Fonctionnalités

Sweepy vous offre tout ce dont vous avez besoin pour trouver votre prochain emploi plus rapidement :

- La **recherche multiplateforme** scanne quatre moteurs intégrés. JobSpy consulte les principaux sites d’offres d’emploi, tandis que les lecteurs nationaux couvrent les marchés pris en charge. Les lecteurs ATS des employeurs acceptent des listes d’offres spécifiques ou des listes sélectionnées manuellement. Les flux de données sans clé retournent le code JSON ; quatre agrégateurs nécessitent une clé gratuite, et trois autres moteurs proposent des sources supplémentaires.
- **Découverte de plateformes sans fichier de départ** : Sweepy élargit les listes d’employeurs à partir des preuves disponibles — les adresses de plateformes archivées par la Wayback Machine, [urlscan.io](https://urlscan.io), et chaque entreprise qu’une passe précédente a confirmée. Une plateforme qui répond 404 est notée sept jours puis ignorée : aucune passe ne resonde une plateforme morte.
- **Recherche sur les plateformes avec votre propre clé** : Sweepy interroge Brave, Tavily ou votre instance SearXNG pour les offres publiées sur les domaines des plateformes. La clé vit dans le coffre de secrets de votre système, jamais dans un profil. La fréquence vous appartient, et cette couche ne fait rien tant qu’aucune clé n’est ajoutée.
- **Secteurs plutôt qu’une liste de titres** : Ce choix correspond à l’un des 23 grands groupes du secteur de la sécurité informatique (SOC – Security Operations Center). Un secteur propose entre 7 et 9 titres de recherche ainsi qu’une liste plus exhaustive comprenant entre 32 et 53 noms de postes. Il indique également les titres à exclure et les qualifications requises par le poste.
- Une recherche en dehors des États-Unis couvre 42 pays dans neuf langues locales, 24 plateformes nationales, 18 sites de recrutement (Computrabajo) et 19 pays Adzuna. Sweepy dirige les recherches Indeed par pays et remplace les titres d’emploi par ceux utilisés localement. Elle filtre les annonces qui mentionnent un autre pays.
- **Évaluation intelligente des CV** : Ce système lit votre fichier PDF ou Word de CV et en extrait vos compétences. Sweepy dirige chaque candidature vers la catégorie de CV correspondante, puis évalue celle-ci en fonction de ces compétences. Le moteur fonctionne sans clés API ni services payants.
- **Filtrage des liens cassés** : Chaque publication est vérifiée avant d’être affichée. Sweepy supprime une publication si le lien renvoie un statut d’inaccessibilité. Les limites de fréquence, les blocages par bot et les erreurs serveur font que la publication reste dans votre rapport, marquée avec `unverified`.
- Les **rapports PDF quotidiens** compilent vos résultats dans un répertoire PDF à haute densité. Chaque page contient par défaut six informations, avec des liens cliquables, des plages salariales détaillées et des badges codés par couleur. Si l’offre paie dans une autre devise, la carte affiche aussi le montant dans la vôtre, avec la date du taux de change.
- Le **feuille de calcul pour le suivi du pipeline** exporte un fichier CSV contenant 48 colonnes, incluant tous les champs des informations sur chaque candidat ainsi qu’un extrait de la publication de l’offre d’emploi (d’une longueur de 1 000 caractères), accompagné d’un fichier JSON destiné à d’autres outils. Le fichier CSV se termine par huit colonnes permettant de suivre l’avancement du processus de recrutement : date de soumission, état de l’entretien, montant de l’offre, date de l’offre, date de suivi, contact et notes. Sweepy conserve les valeurs saisies pour faciliter les futures analyses du même profil. Ouvrez le fichier CSV avec Microsoft Excel, Google Sheets ou Notion. Le fichier PDF offre une lecture agréable, avec des liens permettant de postuler directement. La feuille de calcul enregistre l’ensemble du processus de recrutement, y compris les informations relatives aux postes qui dépassent le nombre de colonnes autorisé par le format PDF.

## Comment cela fonctionne

Un « sweep » réussi se déroule en cinq étapes :

1. **Chargez votre profil.** Sweepy lit votre fichier de configuration, qui contient vos titres de poste, votre lieu de résidence et le chemin vers votre CV.
2. **Découvrez les postes disponibles.** Sweepy parcourt les plateformes de recrutement et les flux d’offres d’emploi à la recherche de candidatures correspondantes.
3. **Valider les liens.** Sweepy vérifie chaque lien et supprime les annonces qui renvoient un statut d’inaccessibilité. Les annonces contenant des liens non vérifiables restent dans la liste, et sont marquées par `unverified`.
4. **Correspondance des compétences.** Sweepy analyse votre fichier de CV en PDF ou Word et calcule un pourcentage de correspondance pondérée pour chaque poste.
5. **Generer des rapports.** Sweepy compile les résultats sous forme de PDF et de fichiers CSV, ou les exporte sous forme de données au format JSON.

**Diagramme**

```mermaid
flowchart TD
    A["Charger le profil (<br/>), les titres des postes, l’emplacement et le chemin du CV."] --> B["Découvrir les plateformes d’emploi et les sources d’offres d’emploi (<br/>)."]
    B --> C["Valider les liens."]
    C -->|gone, soft-404, or error| D["Supprimer la publication."]
    C -->|La publication est accessible.| E["Continuer à publier."]
    C -->|Limite de fréquence de publication, blocage par bot, code d’erreur 5xx.| F["Continuer à publier, mais la publication est marquée comme non vérifiée."]
    E --> G["Évaluer les correspondances entre les mots-clés du CV et les offres d’emploi (<br/>)."]
    F --> G
    G --> H["Générer des rapports (format PDF, CSV)."]
```

**ASCII**

```text title="Diagramme ASCII"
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

Sweepy couvre délibérément une partie restreinte du marché du travail. Il est associé à un modèle linguistique via le serveur [Model Context Protocol (MCP)](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-integration.md), et ce modèle prend en charge les paramètres par défaut. Lorsque l’assistant “Solo” et les colonnes du serveur MCP affichent le même comportement, cette limitation concerne les deux versions de Sweepy.

| Limitation | Gestionnaire autonome | Avec le serveur MCP | Solution de contournement |
|---|---|---|---|
| Résultats du match | Nombre de mots-clés communs entre votre CV et l’annonce. La carte indique « `KEYWORD OVERLAP` ». | La valeur « `submit_judgments` » définit son propre pourcentage ; la carte affiche alors la valeur « `MATCH` ». Le modèle évalue le CV analysé de la même manière qu’un système de suivi des candidats l’analyserait. | Sélectionnez l’option « Raise `resume.keywords_weight` » depuis la carte des **Paramètres de balayage** (Sweep Settings). et ajoutez manuellement les groupes `resume.synonyms`. Le sorcier vous laisse les synonymes. |
| Salaires et avantages sociaux | Affiche la fourchette de rémunération indiquée, extraite des champs structurés du tableau ou du texte de l’annonce. Les avantages sont toujours indiqués sous la forme de « `Not disclosed` ». | `submit_judgments` peut prendre n’importe laquelle de ces deux valeurs. | Remplissez les colonnes `comp` et `benefits` dans votre fichier exporté au format CSV. |
| Étiquettes et format de l’application | Détermine si il s’agit d’Amber ou de Slate à partir d’une liste prédéfinie de mots-clés intégrée au moteur. | `submit_judgments` remplace les deux champs. | Vérifiez l’authenticité de la médaille en comparant ses informations avec celles de la publication en temps réel avant de la faire confiance. |
| Résumés, exigences et astuces pour la candidature | Extrait le texte de l’annonce et l’évalue en fonction de votre CV. | `submit_judgments` réécrit ces informations, et `render_report` permet d’utiliser un fichier de configuration personnalisé (playbook). | Modifiez les champs dans votre fichier CSV ou exportez-les via JSON. |
| Texte de résumé | Lit la partie texte des fichiers PDF et Word. Une analyse visuelle ne retourne aucun résultat. | Le modèle lit l’image scannée et en extrait les compétences. | Indiquez vos compétences dans `resume.must_have_skills`. Cette étape du guide est essentielle pour compléter votre profil. |
| Coverage | Il permet de lire les données provenant de dix sources fournies par des employeurs, de vingt-et-un organismes nationaux, de six systèmes de transmission de données sans clé, ainsi que de quatre agrégateurs nécessitant l’utilisation de clés, grâce à quatre moteurs intégrés. Des moteurs optionnels permettent d’ajouter 49 autres sources de données supplémentaires. | `import_jobs` ajoute des rôles provenant de n’importe où. | Ajoutez des lignes de semis à `data/sources/`, ou nommez les panneaux dans `sources.<reader>`. |
| Flux d’offres d’emploi | Désactivés jusqu’à ce que vous les activiez. Chaque flux retourne jusqu’à 25 annonces par poste pour les derniers 3 jours. | Même interrupteur. | Activer ou désactiver un site en utilisant `sources.jobspy`, par exemple `glassdoor`. |
| Payer dans une autre monnaie. | Les valeurs lues sont `$`, `€` et `£`, ainsi que les devises USD, EUR, GBP, CAD et AUD. Toutes les autres devises sont classées dans la catégorie `USD`. L’utilisation d’un point comme séparateur des milliers entraîne l’affichage d’un espace vide à la place de la valeur correspondante. | Même analyseur (parser). | Lisez la colonne `currency` avant de faire confiance à un sol ; sinon, utilisez la méthode `min_salary` et classez les options en fonction de leur score. |
| Titres et filtres dans une autre langue | Les titres locaux sont présentés sous forme de blocs sectoriels pour huit langues différentes. Les filtres « Shift », « Schedule » et « Credential » ne correspondent qu’aux termes en anglais. | Mêmes limites. | Ensemble `search.locale`, et écrivez les termes réellement utilisés dans les annonces locales. |
| Vérifications des liens | Une erreur de connexion empêche la publication de l’information. | Same. | Conservez l’exportation des données représentées par le symbole JSON, puis vérifiez à nouveau vos principaux objectifs sur le site web de l’entreprise. |
| Longueur du fichier PDF | Limite le nombre de cartes dans le fichier PDF à 24 et indique le nombre total de cartes sur la première page. | Même fonctionnalité. | Paramètre « `report.max_cards` » : une valeur de 0 supprime cette limite ; dans ce cas, le fichier CSV et les exportations avec le paramètre « JSON » affichent toutes les rôles présentes dans le fichier PDF. |
| Fragilité du scraper | La fonctionnalité cesse de fonctionner lorsque le fournisseur de services change ses conditions tarifaires ou renforce ses limites de débit (rate limits). | Same. | Exécutez les instructions `--debug` puis `--logs` pour lister les erreurs sources. Une erreur source n’arrête jamais le processus de balayage (de vérification). |

## Guide de planification du projet

Ce guide décrit six étapes à suivre.

1. **Installez** Sweepy sur votre ordinateur. Voir [Installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md).
2. Configurez un profil de recherche d’emploi personnalisé, à l’image de celui d’Alex, un parajuriste à New York. Voir [Configuration de Sweepy](https://pvega62.github.io/software/fr/docs/sweepy/setup.md).
3. **Exécutez** votre première opération de balayage automatisée et observez son fonctionnement. Consultez [Premier balayage](https://pvega62.github.io/software/fr/docs/sweepy/first-sweep.md).
4. Lisez votre rapport PDF personnalisé et comprenez les scores de correspondance, les badges ainsi que les stratégies d’application. Voir [Comprendre les résultats](https://pvega62.github.io/software/fr/docs/sweepy/understanding-results.md).
5. **Sélectionnez un domaine** dans le catalogue des 23 secteurs d’activité, et ignorez la liste des titres. Voir [Secteurs d’emploi](https://pvega62.github.io/software/fr/docs/sweepy/reference/sectors.md).
6. **Effectuez une recherche à l’étranger** en utilisant les paramètres adaptés aux marchés en dehors des États-Unis. Voir [Précautions relatives aux localisations](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md).

:::tip[Où vit Sweepy]
Sweepy est un logiciel open source. Consultez le [code source](https://github.com/pvega62/sweepy), signalez les problèmes techniques dans la section [Issues](https://github.com/pvega62/sweepy/issues), ou téléchargez un fichier ZIP depuis la section [Releases](https://github.com/pvega62/sweepy/releases). GitHub vous permet d’accéder à ces informations sans avoir de compte.
:::
