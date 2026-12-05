# Formatage de votre CV pour des correspondances plus précises

> Formatez votre CV de manière à ce que Sweepy et les systèmes de suivi des candidats puissent lire toutes les compétences que vous y avez listées.

Sweepy évalue le contenu de votre fichier de CV. Lorsqu’il ouvre le fichier, il extrait le texte et le compare avec les offres d’emploi. Le formatage de votre CV détermine la quantité de texte que l’algorithme prend en compte.

Une deuxième colonne, une case de texte ou une page scannée peuvent cacher toute votre liste de compétences aux yeux de l’algorithme. Un simple ajustement de formatage peut améliorer vos résultats sans modifier le moindre détail de votre expérience professionnelle.

:::note
Cette page explique comment Sweepy lit votre CV. Pour connaître la formule d’évaluation et le format du rapport, consultez [Comprendre vos résultats](https://pvega62.github.io/software/fr/docs/sweepy/understanding-results.md).
:::

## Ce que Sweepy peut lire

Sweepy lit les fichiers PDF et Word à l’adresse `resume.path`. Indiquez l’emplacement du fichier Word à l’adresse `.docx`, et Sweepy lit directement ses paragraphes et ses tableaux. Il n’est pas nécessaire de convertir le CV en format Word au préalable. Conservez l’option `.docx` si votre éditeur propose les deux formats. Un convertisseur tiers peut réorganiser le contenu des fichiers, et Sweepy lira alors le nouveau ordre des éléments.

Lorsque vous avez besoin d’une copie sous forme PDF, utilisez le convertisseur intégré à Sweepy : il génère un fichier PDF simple et bien structuré à partir des mêmes paragraphes et tableaux. L’extraction des données conserve les mêmes mots que dans les fichiers sources. Pour plus d’informations, consultez [Convertir n’importe quel document avec `--convert`](https://pvega62.github.io/software/fr/docs/sweepy/reference/cli-reference.md#convert-any-document-with---convert).

Ces problèmes empêchent l’extraction des données.

- Les fichiers qui ne sont ni PDF ni de type DOCX ne seront pas pris en compte par Sweepy. Seul un fichier PDF ou de type DOCX permettra à Sweepy d’analyser son contenu. Les fichiers de types `.pages`, `.odt`, `.doc` ou `.txt` n’apporteront aucune information utile à l’outil. Le convertisseur de Sweepy gère les fichiers de types `.txt` et `.md`, ainsi que les fichiers de type `.doc` via Microsoft Word. Pour exporter un fichier de type `.pages` ou `.odt`, utilisez d’abord l’application officielle de Sweepy.
- **Pages scannées sans couche de texte.** Une scanne donne à Sweepy une image des mots, mais pas les mots eux-mêmes. Sweepy ne détecte aucune couche de texte, donc la note obtenue est fixée à `must_have_skills`.
- **PDFs protégés par mot de passe.** Sweepy ne peut pas ouvrir les fichiers chiffrés. Supprimez le mot de passe avant de sauvegarder le fichier.
- **Fichiers manquants ou endommagés.** Un chemin incorrect génère une alerte et l’extraction est ignorée. Seul le paramètre `must_have_skills` est alors pris en compte pour calculer la note.

:::caution
Si Sweepy ne peut pas lire votre CV et que vous laissez le champ `must_have_skills` vide, chaque poste obtient une note de 75 %. Ce chiffre n’a aucune signification réelle, car il s’applique à tous les postes listés dans le rapport.
:::

:::tip
Effectuez une reconnaissance optique de caractères (OCR) sur l’image scannéeée avant de l’envoyer à Sweepy. L’OCR ajoute une couche de texte lisible, permettant à l’outil de comprendre le contenu du fichier. La plupart des applications de scan et des éditeurs de PDF proposent cette fonctionnalité.
:::

### Testez l’opération de copier-coller. Ouvrez votre CV, sélectionnez tout le texte, puis collez-le dans un éditeur de texte simple. Le texte brut révèle l’ordre des éléments extraits, ce qui peut être masqué par certains formats de présentation

Sur Windows, ouvrez le PDF avec Edge, Chrome ou Acrobat. Appuyez sur Ctrl+A puis Ctrl+C, puis collez le contenu dans Notepad.

:::tip[Raccourcis de copie par plateforme]
- **Sur macOS**, ouvrez le PDF avec Preview et appuyez sur **⌘+A**, puis **⌘+C*. Activez le mode texte simple en utilisant **⇧+⌘+T** avant de coller.
- **Sur Linux**, ouvrez le PDF avec Evince ou Okular, puis appuyez sur **Ctrl+A** suivi de **Ctrl+C** ; collez le texte dans un éditeur comme gedit ou Kate.
- Sur un clavier macOS, **⌘** correspond à la touche Command et **⇧** à la touche Shift.

Si le texte collé est désordonné, vide ou incompréhensible, Sweepy interprète le fichier de la même manière. Vérifiez la qualité du fichier avant de l’analyser.
:::

Formatages problématiques. Certains formats de texte peuvent empêcher Sweepy de fonctionner correctement.

## Un formatage qui perturbe la lisibilité du texte

Les outils d’extraction de texte lisent le contenu de la page horizontalement. Les changements de mise en page modifient l’ordre des données retournées. Les systèmes de suivi des candidats utilisent le même type d’extraction.

| Formatage | Ce que Sweepy lit… |
|:-----------|:-----------------|
| **Deux ou plusieurs colonnes** | Les colonnes peuvent se mélanger et perturber l’ordre du texte, car l’outil lit horizontalement. |
| **Tableaux, boîtes de texte et barres latérales** | Le contenu peut être affiché de manière désordonnée ou fusionner avec des éléments voisins. |
| **Images, icônes et graphiques** | L’extraction ignore tout ce qui est représenté sous forme d’image, y compris les barres indicatrices de compétences et les logos. |
| **En-têtes et pieds de page** | De nombreux logiciels d’analyse ignorent ces zones ; conservez votre nom et vos coordonnées dans le corps du texte. |
| **Ces sauts de ligne composés d’un trait d’union** | Un terme coupé sur deux lignes (`e-` puis `discovery`) fait échouer la correspondance du terme entier. |
| **Ligatures et polices décoratives** | Les ligatures `fi` et `fl`, ainsi que les glyphes inhabituels, peuvent être interprétés comme du “bruit” (des données inutiles) lors de l’analyse des données. |
| **Emojis et symboles de liste personnalisés** | Ils peuvent être ignorés ou déformés ; utilisez plutôt un simple trait d’union ou des symboles de liste standards. |

## Ce que préfèrent les systèmes de suivi des candidats

Les systèmes de suivi des candidats (ATS – Application Tracking Systems) analysent des centaines de CV en utilisant le même type de traitement que Sweepy. Ils fournissent ainsi une seule colonne contenant du texte net et utile.

- **Une seule colonne, de haut en bas.** Oubliez le design à deux colonnes avec une barre latérale.
- **Titres de sections simples.** Utilisez les balises `Experience`, `Education` et `Skills`. Évitez les tableaux et les icônes dans les titres.
- **Seulement du texte pur.** Aucun titre basé sur une image, aucun logo, aucune barre indiquant des compétences.
- **Fonctions standard.** Utilisez les polices Arial, Calibri, Helvetica ou Times New Roman à une taille de 10–12 points.
- **Listes à puces simples et dates cohérentes.** Utilisez un seul format de date pour tout le document (par exemple, `Jan 2024 – Present`).
- **Ordre rétrochronologique.** La plupart des recruteurs et des analyseurs de données s’y attendent.
- **Informations de contact dans le corps du texte.** Les analyseurs ATS suppriment souvent les en-têtes et les pieds de page.
- **Exportez depuis votre traitement de texte.** Enregistrez un fichier PDF depuis votre logiciel de rédaction, et conservez le symbole `.docx` au cas où un portail en aurait besoin.
- **Reproduire littéralement le libellé de l’offre d’emploi.** Si une annonce indique « `e-discovery` » ou « `docs-as-code` », utilisez ce terme exact afin que les critères de recherche correspondent correctement.

:::tip
Conservez un seul CV complet pour la plupart des candidatures. Sweepy peut envoyer un fichier différent pour chaque poste, car c’est `tracks[].route_keywords` qui sélectionne le CV à joindre. Cette configuration n’affecte en aucun cas le résultat de la correspondance entre le CV et le poste.
:::

### Évaluation du modèle sur le texte extrait

Par l’intermédiaire du Model Context Protocol (MCP), votre assistant reçoit le texte extrait de chaque section d’un CV (désignée par `resume_documents`). Ce texte est évalué selon la manière dont le système de traitement des candidatures (ATS – Application Tracking System) l’analyse. Un terme présent dans une table, un en-tête, un pied de page, une image ou une barre latérale pèse moins que le même terme dans une section `Experience` ou `Skills`.

Un modèle peut également enregistrer des erreurs (des “pertes” dans son fonctionnement). On peut observer une ligne du type « `concerns` », par exemple : “Les compétences affichées dans la barre latérale ne peuvent pas être interprétées correctement” lorsque le layout de l’interface cache certaines informations. Appliquez la même solution pour les noms des tables de formatage : utilisez une seule colonne contenant du texte réel.

## Les mots-clés proviennent de `must_have_skills`

Sweepy évalue chaque poste en fonction de deux critères d’overlap :

| Couverture des exigences | Poids | Ce que cela mesure |
|:--------|:-------|:-----------------|
| Couverture des compétences requises | 60 % | La proportion des compétences requises présentes déjà dans votre CV |
| Couverture des mots-clés | 40 % | La proportion du vocabulaire de votre CV qui est répété dans le poste |

Le poste définit la signification de cette correspondance ; donc la couverture des compétences requises représente 60 % de la note totale. Les compétences obligatoires pèsent le double des termes non étiquetés. Les compétences souhaitées pèsent la moitié.

Votre liste de compétences combine les termes de `must_have_skills` avec une courte liste préétablie de termes techniques et juridiques courants. Le profil d’Alex liste les mêmes compétences.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "Alex_Rivera_Resume.pdf"
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"
```

Sweepy construit cette liste à partir de vos compétences essentielles et de votre CV, et l’ordonne par ordre de force :

1. Votre liste de compétences de `must_have_skills`.
2. La section “Compétences” de votre CV.
3. La liste préétablie, pour les éléments également présents dans votre CV.
4. Vos termes les plus fréquents.
5. Les phrases qui sont déjà contenues dans un niveau de classification plus élevé doivent être écrites en majuscules.

Les 60 termes les plus importants sont conservés dans leur ordre initial. Les termes utilisés dans les annonces suivent la même règle ; leur nombre est limité à 25 et proviennent du bloc des exigences ou des qualifications de l’annonce.

:::tip
Considérez la liste `must_have_skills` comme la liste officielle des termes à inclure.

- Incluez toutes les compétences, outils et plateformes mentionnées dans votre CV, tels que `Westlaw`, `Relativity`, `case management`, etc.
- Les termes utilisés dans votre secteur d'activité, même si votre CV les formule différemment, tels que `e-discovery` ou `litigation support`.
- Copiez exactement le texte des annonces lorsque c’est nécessaire pour une correspondance précise.
:::

:::caution
Chaque terme compte dans le calcul du taux de chevauchement des mots-clés. Même une longue liste n’abaissera pas trop la note pour les postes qui n’en comprennent que peu ; limitez-la aux termes que vous possédez réellement.
:::

## Ajout de termes spécifiques à votre secteur d’activité \{#adding-industry-specific-terms\}

Le système de recherche prend en compte la casse et les formes plurielles. Sweepy dispose d’une liste d’alias préétablie pour les acronymes techniques courants, par exemple :

- `API` / `application programming interface`
- `UX` / `user experience`
- `WCAG` / `web content accessibility guidelines`

Ajoutez « `resume.synonyms` » pour couvrir le reste du vocabulaire de votre champ.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

Sweepy considère chaque terme d’un groupe comme interchangeable : une publication qui contient « `electronic discovery` » correspond à un CV qui contient « `e-discovery` », et vice versa.

- Un groupe doit contenir au moins deux termes ; Sweepy ignore les groupes avec un seul terme.
- Pour que la correspondance soit validée, toute la phrase doit être identique. Indiquez « `legal research` » et « `legal researcher` » comme des termes distincts si vous souhaitez que les deux soient pris en compte.

Les documents de [référence de configuration](https://pvega62.github.io/software/fr/docs/sweepy/reference/configuration-reference.md#resume-synonyms) décrivent ces paramètres champ par champ.

## Comment fonctionnent les classements

Le pourcentage de correspondance mesure le vocabulaire commun. Un rôle qui convient dans le contexte peut néanmoins obtenir un faible score ; un fort niveau de chevauchement attire l’attention sur une publication. C’est à vous de décider s’il faut l’examiner plus en détail.

## Rédigez le CV dans la langue du marché

Une recherche à Madrid, Berlin ou São Paulo renvoie des offres rédigées en espagnol, en allemand ou en portugais. Sweepy peut envoyer les intitulés d'emploi locaux, mais le scoring compare toujours les mots. Un CV en anglais n'a presque rien en commun avec une offre en espagnol. Chaque fiche obtient un score proche de zéro.

Ces parcours réduisent l'écart :

- **Ajoutez un parcours par langue.** Donnez à `resume.tracks[]` un CV en espagnol ou en allemand avec son propre `route_keywords`, et Sweepy dirige chaque offre vers le CV rédigé pour elle.
- **Copiez les mots de l'offre dans `resume.synonyms`.** Écrire `jefe de almacén` à côté de `warehouse manager` permet à un seul groupe de couvrir les deux langues.
- **Classez par rémunération et ordre du tableau.** Supprimez `min_salary` et lisez le CSV dans l'ordre du tableau lorsque le balayage dans une langue locale est la seule option.

[Précautions relatives aux locales](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) énumère les règles de routage et les limites du parseur applicables en dehors des États-Unis.

:::tip[Connecter Sweepy à l’IA]
Sweepy compare les termes sans jamais deviner l’intention de l’auteur. [Connectez un grand modèle linguistique (LLM) via le Model Context Protocol (MCP)](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-integration.md) si vous souhaitez que Sweepy utilise le contexte et un raisonnement avancé dans ses résultats.
:::
