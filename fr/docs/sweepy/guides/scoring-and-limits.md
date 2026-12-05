# Comment Sweepy évalue votre CV et ses limites

> Découvrez comment Sweepy transforme votre CV et une offre d’emploi en un pourcentage de correspondance, ce que ce chiffre ne peut pas mesurer, et comment améliorer ce score.

Le pourcentage affiché sur chaque carte représente un seul aspect : la quantité de vocabulaire commun entre votre CV et l’offre d’emploi. Sweepy compte les termes partagés sans les interpréter. Ce système permet une évaluation rapide, fiable et répétable. Cependant, il existe une limite maximale à ce score.

## Comment Sweepy calcule le pourcentage

Sweepy lit votre CV une seule fois, puis le compare avec chaque offre d’emploi qu’il a validée.

Le score combine deux mesures qui se chevauchent :

- **Chevauchement des exigences :** quelle partie du texte de l’annonce est déjà présente dans votre CV ?
- **Chevauchement de mots-clés :** la proportion du vocabulaire de votre CV qui est répétée dans l’annonce d’emploi.

Le chevauchement des exigences représente 60 % de la note finale, car c’est ce qui définit le sens de la correspondance entre les candidats et les offres d’emploi.

Lorsque les exigences sont en chevauchement, la documentation définit une pondération pour chaque terme.

- Les **termes obligatoires** pèsent le double des termes non étiquetés.
- Les **termes préférés** pèsent la moitié moins que les autres.
- Les **termes non étiquetés** utilisent le poids de base.

Sweepy combine ces deux critères en une seule valeur, puis la multiplie par votre réglage de paramètre `keywords_weight` et limite le résultat à 100. L’assistant affiche alors la valeur `1.5` ; la carte des **Réglages de balayage** (Sweep Settings) permet de modifier ce résultat. Un profil qui omet ce paramètre obtient un score de `1.0`.

- Augmentez la valeur de `keywords_weight` pour récompenser les cas d’overlap.
- Diminuez cette part de la note vers la valeur « `1.0` » lorsque vos résultats sont proches du sommet de l’échelle.

:::note
Votre liste de termes basée sur `resume.must_have_skills` est incluse en premier dans la base de mots-clés, au niveau le plus élevé. Ces termes influencent tous les posts que vous réalisez ; si un post ne contient pas de termes lisibles, le score se base uniquement sur l’overlap des mots-clés.
:::

Chaque carte indique également les termes correspondants à chaque score. Sweepy affiche jusqu’à six termes correspondants et jusqu’à trois termes manquants par tâche.

## Étiquettes des cartes

Chaque carte affiche le score accompagné d’une étiquette qui indique la personne ayant généré ce score.

- La valeur `KEYWORD OVERLAP` représente le comptage effectué par Sweepy selon ses propres critères (overlap des exigences et des mots-clés) ; cette étiquette apparaît sur toutes les cartes issues d’un balayage standard.
- La valeur `MATCH` désigne les cas où un modèle a analysé le post via un client MCP et a défini son propre pourcentage.

Une carte avec la valeur `MATCH` reflète l’appréciation personnelle de l’analyste ; une carte avec la valeur `KEYWORD OVERLAP` reflète les mots partagés par plusieurs analystes. Les deux types de cartes organisent votre liste de termes, mais seul le premier type peut avoir un impact réel sur le score final.

## À quoi prêter attention

Le système de notation déterministe sacrifie la compréhension au profit de la rapidité. Les jugements personnels ne sont pas pris en compte dans le calcul des scores.

- **Paraphrasez.** Un poste peut indiquer `guides for developers` tandis qu’un CV peut indiquer `API documentation` ; une correspondance mot pour mot entraîne un score nul.
- **Ancienneté et portée des responsabilités.** Les éléments `Led` et `supported` sont extraits de la même manière. Les années d’expérience, la taille de l’équipe et les responsabilités budgétaires n’influent pas sur le score.
- **Transfert de compétences entre domaines.** Les compétences issues d’un autre domaine ne sont comptabilisées qu’une seule fois si votre CV mentionne également cet élément. `lesson planning` ne correspond à aucun poste tant que votre CV ne précise pas également `instructional design`.
- **Direction de carrière et résultats obtenus.** Une ligne présentant 30 % de points communs peut correspondre mieux qu’une ligne avec 60 % de points communs mais moins de vocabulaire partagé. Le score ne reflète pas vos objectifs professionnels.
- **Langue.** La superposition des mots-clés compare les mots. Un CV en anglais obtient un score proche de zéro face à une offre en espagnol, en allemand ou en portugais. Un balayage dans la langue locale classe par rémunération et ordre du conseil d'administration plutôt que par score.

Interprétez le pourcentage comme un indicateur de priorité : il vous indique quels postes méritent votre attention.

## Sans modèle vs. Avec un modèle d’apprentissage automatique

| | Sans LLM | Avec LLM sur MCP |
| :--- | :--- | :--- |
| **Contenu du poste** | `run_sweep` seul | `run_sweep → get_jobs → submit_judgments → render_report` |
| **Nombre de correspondances** | Chevauchement de vocabulaire | Jugement du modèle à partir du CV analysé, ou valeur du chevauchement lorsque le modèle ne trouve aucune correspondance |
| **Légende de la carte** | `NN% KEYWORD OVERLAP` | `NN% MATCH` |
| **Résumé, exigences, alignement** | Extraité du texte de l’annonce | Rédigé par le modèle |
| **Rémunération et avantages** | La rémunération provient d’abord des postes de direction structurés, puis du texte de l’annonce d’emploi. Les taux horaires et mensuels conservent leur unité de mesure. Les avantages sont toujours indiqués (`Not disclosed`). | Le modèle génère les deux sections (rémunération et avantages) à partir du texte de l’annonce d’emploi. |
| **Coût** | Gratuit, hors ligne, répétable | Requiert un client MCP et des jetons de modèle |
| **Meilleur pour** | Trier des centaines de publications en même temps | Lire en détail 10 à 20 publications sélectionnées |

Chaque méthode couvre des aspects que l’autre manque : le système de classement analyse un grand nombre d’annonces, tandis que le modèle lit les annonces sélectionnées de la même manière qu’un humain.

## Résumé analysé par le modèle

`get_jobs` remet à votre assistant le texte analysé du CV dans `resume_documents`, à côté des cartes. Il rapporte également `resume_default_path` et `resume_guidance`. L'assistant juge ensuite ce fichier, et non votre liste `must_have_skills`.

Demandez deux lectures, car elles permettent de repérer des lacunes différentes. Un recruteur prend en compte les compétences transférables, l’étendue des responsabilités, l’ancienneté, le domaine d’activité et les résultats, tandis qu’un analyseur se concentre sur les titres de section, les polices standard et la mise en page en une seule colonne.

Le logiciel d’analyse des CV fournit des résultats qui peuvent surprendre les utilisateurs. Un design à deux colonnes peut afficher la liste de vos compétences dans une barre latérale. L’outil d’extraction du contenu du CV peut également inclure cette information après la section sur votre formation, ou l’omettre complètement. Le modèle d’évaluation analyse ces données dans le même ordre et attribue des notes plus basses ; les modifications apportées sont enregistrées dans `concerns`.

Associez le suiveur à la publication lorsque le lien d'application l'affiche. Un portail Workday et un portail Greenhouse analysent les CV différemment, et une ligne `concerns` peut indiquer lequel perd du texte.

## Comment réduire l’écart

Suivez cette liste pas à pas. Chaque étape réduit la distance entre les deux modes considérés.

1. **Déclarez les synonymes de votre champ.** Ajoutez des équivalences à `resume.synonyms`, comme `docs-as-code` et `documentation as code`. Cet étape augmente considérablement la précision des correspondances trouvées par le système.
2. **Gérez soigneusement les termes `must_have_skills`.** Ces termes sont classés au niveau le plus élevé dans le pool de mots-clés, ce qui influe sur la notation de chaque candidature.
3. **Répartissez les CV par cible.** attribuez à chaque terme `resume.tracks[]` son propre terme `path` correspondant. Sweepy évalue ensuite le CV en fonction de la famille de postes pour laquelle il a été rédigé.
4. **Ajustez `keywords_weight`.** La carte « Paramètres de balayage » applique un nouveau poids à chaque carte lors du prochain balayage.
5. **Lisez les listes de correspondances affichées sur chaque carte.** Le terme `missing_skills` indique les mots à inclure dans votre lettre de recommandation ; la liste des termes correspondants montre comment commencer cette lettre.
6. **Connectez-vous à un client MCP et lancez le processus hybride** : demandez au modèle d’analyser vos meilleures candidatures ainsi que votre CV analysé, puis configurez les paramètres (« `match_pct` » à « `submit_judgments` ») ; ces informations seront ensuite réaffichées sous forme de nouvelles cartes (« `NN% MATCH` »). Pour plus d’informations, consultez la section [Intégration avec MCP](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-integration.md).
7. **Évaluez manuellement des exemples de candidatures.** Notez vous-même si une candidature est forte, partielle ou faible (de 20 à 30 points). Comparez votre jugement avec celui de Sweepy. Si les deux systèmes ne sont pas d’accord pour certains postes, ajoutez les concepts manquants à `resume.synonyms` ou `must_have_skills`.

:::tip
Exécutez les deux modes d’analyse du CV. Laissez `run_sweep` classer tous les candidats, puis envoyez les 10 meilleurs candidats à votre client MCP pour un second avis. Vous conservez ainsi une vision globale des candidats et bénéficiez d’une évaluation complète. Seul le tableau des candidats sélectionnés consomme des ressources du modèle d’évaluation.
:::
