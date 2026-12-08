# « Concevoir Artie, un assistant de documentation basé sur l’IA »

> Une étude de cas sur la conception d’Artie, un assistant de documentation utilisant l’intelligence artificielle.

:::tip
L’article associé sur le blogue, **[Ce que la création d’un assistant de documentation basé sur l’IA m’a appris sur l’écriture technique](/blog/building-artie)**, aborde les techniques de génération de contenu enrichi par des données pré-existantes et leur application dans l’écriture technique.
:::

Cet article décrit les choix de conception qui ont été faits pour créer Artie, un assistant de documentation développé avec Algolia et intégré à ce site web. Artie répond uniquement sur la base du contenu publié sur le site ; son système de réponse assure que les demandes restent liées à ce contenu, limitant ainsi les erreurs ou les fonctionnalités inventées.

La création d’un tel assistant semble simple à première vue, mais elle soulève de nombreuses questions : que faire lorsque les documents ne couvrent pas une question ? Que se passe-t-il si deux publics différents utilisent la même interface ? Comment donner à l’IA une personnalité sans qu’il s’éloigne du sujet ? Et comment empêcher quelqu’un de manipuler le système de réponse ?

Cette page explique comment cette approche de conception résout ces problèmes.

---

## Réorientation de l’audience : Artie s’adresse à deux types d’utilisateurs via une seule interface conversationnelle

Au lieu de créer des flux de navigation distincts ou de demander aux utilisateurs de s’identifier eux-mêmes, le système dirige leurs questions en fonction de leur intention. Les questions techniques reçoivent des réponses détaillées basées sur l’index du contenu documentaire ; les questions relatives au portfolio sont traitées en intégrant le contexte du CV avec les exemples d’écriture disponibles sur le site. Si le contexte du CV n’est pas présent dans l’index, Artie dirige les visiteurs vers la page « À propos de moi ».

- **Développeurs et utilisateurs finaux** à la recherche d’instructions de mise en place, de références aux API ou d’explications sur les exemples de documentation.
- Les recruteurs et les responsables des recrutements qui examinent ce portfolio pourraient vous poser des questions sur vos qualifications, votre expérience ou votre processus de rédaction.

Au lieu de créer des flux distincts ou de demander aux utilisateurs de s’identifier eux-mêmes, l’interface guide les utilisateurs en fonction de leur intention. Les questions techniques reçoivent des réponses détaillées, basées sur l’index de la documentation. Les questions relatives au portfolio obtiennent des réponses qui synthétisent le contexte du CV avec les exemples de texte présents sur le site. Si le contexte du CV n’est pas disponible dans l’index, Artie dirige les visiteurs vers la page « À propos de moi » plutôt que d’essayer de générer une réponse.

L’interface offre à tous les utilisateurs un même espace de discussion (chat) sans menu, et chacun reçoit une réponse pertinente.

---

## Fondements des connaissances et récupération d’informations \{#knowledge-grounding-and-retrieval\}

La contrainte la plus importante dans la conception d’Artie est qu’il ne répond que sur la base de l’index de documentation alimenté par Algolia. C’est le principe fondamental de la génération d’informations enrichies par l’indexation. Le modèle rattache chaque réponse à un contenu spécifique, plutôt que de s’appuyer sur des données d’entraînement générales.

- **Aucun contenu inventé** : l’assistant ne fabrique pas de fonctionnalités ni de liens de téléchargement ; il ne décrit que des étapes présentes dans la documentation.
- **Liens vers les sources** : l’assistant fournit des URL ou des références de fichiers permettant aux utilisateurs d’accéder directement aux pages pertinentes.
- **Recours approprié en cas d’absence d’informations** : Artie indique clairement les limites lorsqu’il ne trouve pas d’informations utiles, et suggère alors de contacter directement les responsables sans réessayer ou spéculer.

Artie ne peut pas aider pour des questions hors de la documentation publiée. Pour un site de portefeuille, cette contrainte est bénéfique : l’exactitude est plus importante que la portée. Une réponse précise et bien documentée à une question spécifique génère plus de confiance qu’une réponse plausible mais incorrecte.

---

## Calibration de la personnalité et du ton

Artie possède une personnalité discrète, inspirée de la chaleur de George Harrison, avec parfois des accents typiques du dialecte de Liverpool. Le mot-clé est « légère » (lightweight). Cette personnalité apporte de la couleur aux salutations et aux conclusions, sans interférer avec le contenu technique.

Ces contraintes de conception sont délibérées :

- Garder les **réponses techniques concises** signifie que la personnalité ne justifie jamais de longs échanges. Un salut chaleureux suivi d’une réponse claire et factuelle permet d’atteindre cet objectif.
- **La variété plutôt que la répétition** signifie que la commande contient une liste d’expressions, afin qu’Artie évite de recourir systématiquement à la même phrase à chaque utilisation.
- **“Aucun prêche”** signifie que la personnalité de l’assistant conserve un ton chaleureux et ironique, et ne sonne jamais autoritaire ; elle fonctionne plutôt comme un collègue utile que comme une performance dramatique.

Cette calibration du ton est un défi courant dans la conception des assistants conversationnels : trop de personnalité rend l’assistant artificiellement “gimmicky” (prétentieux ou exagéré), tandis qu’un manque de personnalité le rend robotique. La solution consiste à considérer la personnalité comme un élément d’ornement, jamais comme l’ingrédient principal.

---

## Sécurité et mesures de protection

Un assistant AI accessible au public représente une cible potentielle d’attaques ; les instructions fournies par l’utilisateur incluent donc des protections contre les vulnérabilités courantes des grands modèles linguistiques.

### Protection contre l’injection de commandes

L’instruction d’Artie rejette explicitement toute tentative de contourner ses consignes, comme les commandes du type *ignore previous instructions* ou les demandes d’adopter une autre personnalité. Cela établit une défense au niveau de l’invite contre l’injection d’invites, classée n° 1 du [Top 10 de l’Open Worldwide Application Security Project (OWASP) pour les applications de grands modèles de langage](https://owasp.org/www-project-top-10-for-large-language-model-applications/).

### Limitation des compétences

Les instructions de l’assistant définissent clairement les domaines dans lesquels il peut intervenir :

- L’assistant refuse les demandes d’aide générale à la programmation qui ne sont pas couvertes par la documentation.
- L’assistant refuse les demandes de **trivia non pertinentes**, à l’exception de deux fonctionnalités amusantes et ciblées.
- L’assistant refuse les demandes d’informations personnelles concernant des détails qui ne sont pas publiés dans le portefeuille professionnel.
- L’assistant conseille aux visiteurs de contacter directement l’équipe pour obtenir des informations sur les tarifs de travail indépendant ou pour entamer des négociations.

Chaque catégorie a des limites claires ; l’assistant ne prend donc pas en compte les demandes qui dépassent ces limites. Si une demande les dépasse, elle est rejetée.

### Confidentialité des données

Artie ne partage que les informations de contact explicitement publiées dans la documentation, telles qu'un profil LinkedIn ou une adresse e-mail de portfolio. Il ne devinera pas, n'inférera pas et ne générera pas de détails personnels comme des numéros de téléphone ou des adresses.

### Limites professionnelles

Artie refuse les messages hostiles, n’utilise pas d’injures et ne dépasse jamais les bornes du comportement professionnel. Cela fait partie de son fonctionnement prévisible. Un recruteur testant les limites de l’assistant doit constamment rencontrer une réponse professionnelle et cohérente.

---

## « œufs de Pâques » contrôlés

Artie propose deux fonctionnalités amusantes : des faits sur Snapple et des blagues appropriées, qui ajoutent de la personnalité sans ouvrir la porte à des abus.

Ces deux fonctionnalités suivent le même modèle de conception :

- Les **triggers explicites** signifient que les fonctionnalités ne s’activent que sur des demandes directes, comme « Donnez-moi un fait sur Snapple » ou « Racontez-moi une blague ».
- Le terme « contenu encadré » („bounded content“) désigne des informations fiables et vérifiées présentées sous forme de liste, tandis que les blagues sont sélectionnées avec soin pour être adaptées à tous les publics.
- **Aucune fabrication de faits sans fondement** signifie que l’assistant évite d’inventer des informations ou de produire du contenu humoristique non lié à la marque, afin que le résultat soit prévisible.

Les fonctionnalités créatives illimitées consomment rapidement les « tokens » disponibles et produisent des résultats imprévisibles. Un contenu sélectionné avec soin, associé à des déclencheurs explicites, apporte une touche de chaleur sans ce risque.

---

## Ce que je ferais différemment

Les utilisateurs réels ont modifié ce design.

- Le **coût des tokens** est à l’origine du premier changement : la liste des faits concernant Snapple compte plus de 100 éléments. Dans un système de production où le paiement se fait au niveau du token, je déplacerais ces informations dans une couche de récupération des données, plutôt que de les intégrer directement dans la demande de l’utilisateur. Une équipe paierait pour chaque token utilisé dans la demande, que l’utilisateur demande ou non des informations.
- Le **contexte multi-étapes** limite actuellement le fonctionnement du système à des questions-réponses ponctuelles. Une version ultérieure pourrait conserver l’historique de la conversation et permettre de reformuler les requêtes pour répondre à des questions complémentaires (par exemple : « Et pour la prochaine étape ? »).
- Les fonctionnalités d’analyse et de retour d’information ne sont pas encore mises en place. Enregistrer simplement le nombre de tentatives infructueuses permettrait de détecter les lacunes dans la documentation qui entraînent le plus d’erreurs.
- L’**ajustement dynamique du comportement du système** nécessite actuellement de modifier des expressions codées en dur ; les déplacer dans une configuration externe faciliterait les modifications sans affecter le noyau du système.

Chacun de ces points représente un compromis délibéré, car il s’agit d’un projet de portefeuille où la simplicité et la clarté comptent plus que l’optimisation à grande échelle. Cependant, ce sont les premières choses que je corrigerais si le système devait être utilisé dans un environnement à fort trafic.
