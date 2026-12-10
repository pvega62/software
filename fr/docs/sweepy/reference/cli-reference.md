# Référence de la ligne de commande

> Consultez toutes les commandes et les options de Sweepy, le pipeline de nettoyage en cinq étapes, la conversion des documents, les résultats des débogages ainsi que les exécutions planifiées.

Sweepy s’installe avec une seule commande : `sweepy`. Tapez-la et appuyez sur **Entrée**. Ajoutez des options si la commande nécessite plus de paramètres par défaut. Chaque profil, chaque opération de nettoyage et chaque rapport commence ici.

```powershell title="Terminal"
sweepy
```

Alex exécute `--run` chaque matin, et saisit `--logs` lorsqu'un exécution semble anormale.

:::note
Exécutez chaque commande depuis le dossier `sweepy`. Si vous avez fermé votre terminal depuis la dernière étape, rouvrez-le et exécutez d’abord `cd sweepy`.
:::

### Découverte du plateau de jeu

Aucun ATS ne publie d'annuaire des locataires ; ces indicateurs permettent donc d'enrichir les listes de sites à partir des données disponibles : les URL archivées des sites, urlscan.io et tous les locataires déjà confirmés lors d'un précédent balayage.

| Drapeau | À quoi ça sert ? |
|:-----|:-------------|
| `--discover-boards` | Il passe en revue les locataires potentiels et ajoute ceux qui sont actifs à la liste établie par la plateforme. |
| `--discover-boards --deep` | Ajoute la fonction « Wayback CDX walk » à cadence régulière, qui lit les URL archivées du forum à partir de plusieurs mois d'instantanés. |
| `--limit <n>` | Limite le nombre de noms d'employeurs pris en compte lors d'une recherche. |
| `--platforms <names>` | Limite l'exécution à certaines plateformes, comme `--platforms lever,greenhouse`. |
| `--recheck-boards` | Ça ne tient pas compte du registre des cartes inactives depuis sept jours, donc une carte enregistrée comme inactive est à nouveau testée lors de ce balayage. |

### API de recherche

| Drapeau | À quoi ça sert ? |
|:-----|:-------------|
| `--forget-search-key` | Supprime les identifiants de recherche du magasin de secrets de ton système d'exploitation, puis se ferme. |

## Référence des commandes

Exécutez `sweepy` sans aucune option pour ouvrir l’interface d’administration. Les tableaux ci-dessous regroupent toutes les options par tâche qu’elles effectuent.

:::tip[Forme de la commande]
Exécutez `pip install -e .` depuis le dossier `sweepy` ; les pages suivantes présentent la forme abrégée de cette commande. Si votre shell ne trouve pas `sweepy`, rouvrez le terminal ou exécutez plutôt `python swee.py`.
:::

### Nettoyages et profils

| Paramètre | Fonctionnalité associée |
|:-----|:-------------|
| `--run` | Effectue un nettoyage avec le dernier profil enregistré. |
| `--profile <path>` | Exécute une opération de balayage à partir d’un profil identifié par YAML. |
| `--setup` | Ouvre l’interface de recherche pour effectuer des recherches ou configurer des profils. |
| `--non-interactive` | Crée ou met à jour un profil en se basant sur des paramètres spécifiques (des “flags”), plutôt que sur des questions posées à l’utilisateur. Utilisez cette fonction en conjonction avec `--setup`. |

### Paramètres de surcharge pour une seule exécution

| Paramètre | Fonctionnalité associée |
|:-----|:-------------|
| `--no-dedupe` | Garde les publications dupliquées provenant de différents forums lors de la même opération de balayage. |
| `--include-seen` | Affiche également les publications issues d’une opération de balayage précédente. |
| `--include-dead` | Vérifie à nouveau les publications confirmées comme mortes au cours du dernier jour. |
| `--no-backfill` | Omet de récupérer le texte des publications pour les postes principaux qui sont arrivés sans texte. |
| `--reset-history` | Efface les publications qui ont déjà été prises en compte pour le profil en cours. |

### Services clés

| Paramètre | Fonctionnalité associée |
|:-----|:-------------|
| `--check-keys` | Affiche quels services clés ont leur variable d'environnement définie. |
| `--live` | Avec `--check-keys`, demande à chaque service prêt trois lignes réelles. |

### Documentation

| Paramètre | Fonctionnalité associée |
|:-----|:-------------|
| `--docx <path>` | Convertit un fichier identifié par DOCX en format PDF, puis quitte l’application. |
| `--convert <path>` | Convertit un document compatible en format PDF à côté du fichier source, puis quitte l’application. |

### moteurs de recherche d’emploi

| Paramètre | Fonctionnalité associée |
|:-----|:-------------|
| `--list-engines` | Liste tous les moteurs de recherche, les plateformes qu’ils consultent et leur état d’installation. |
| `--install-engines [names]` | Télécharge tous les moteurs disponibles (ou seulement ceux que vous spécifiez). |
| `--allow-engine-conflicts` | Installe un moteur dont le paramètre d’installation (« pin ») entre en conflit avec un moteur déjà installé ; ignore ce paramètre. Associez cette action à `--install-engines`. |

### Mises à jour et versions

| Paramètre | Fonctionnalité associée |
|:-----|:-------------|
| `--update` | Télécharge la dernière version du logiciel Sweepy et réinstalle toutes ses dépendances. |
| `--check-update` | Indique s’il existe une version plus récente de Sweepy. |
| `--version` | Affiche la version du logiciel ainsi que ses dépendances. |

### Gestion des journaux d’activité

| Paramètre | Fonctionnalité associée |
|:-----|:-------------|
| `--debug` | Active le journal de débogage sous `logs/`. |
| `--log-dir <dir>` | Déplace le dossier contenant les journaux de débogage. |
| `--logs` | Affiche les entrées les plus récentes du journal de débogage. |
| `-q`, `--quiet` | Affiche uniquement les en-têtes d'étape et le bloc de fermeture. C'est pareil que `log.console: quiet`. |
| `--verbose-sources` | Affiche une ligne par source, carte et URL. C'est pareil que `log.console: verbose`. |

### Valeurs de configuration pour l’installation “headless”

Ces flags remplissent un profil lorsque vous ajoutez `--setup --non-interactive`. Un nouveau profil nécessite `--name`, `--titles` ou `--sector`, `--location`, et `--resume`. Un `--profile` existant peut fournir l'un quelconque d'entre eux.

| Paramètre | Fonctionnalité associée |
|:-----|:-------------|
| `--sources <names>` | Active ces moteurs (séparés par des virgules). |
| `--jobspy-sites <sites>` | Définit les tableaux JobSpy, séparés par des virgules. |
| `--hirehunt-sources <sources>` | Configure les sources d’information HireHunt (séparées par des virgules). |
| `--jobdrop-sites <sites>` | Configure les tableaux JobDrop (séparés par des virgules). |
| `--openroles-companies <slugs>` | Définit les noms d’entreprise pour OpenRoles (séparés par des virgules). |
| `--timeout <seconds>` | Définit le délai d’attente par source. |
| `--cache-ttl <seconds>` | Définit la durée de vie du cache de découverte. |
| `--no-cache` | Désactive le cache de découverte. |
| `--history-days <days>` | Définit le nombre de jours avant que une publication signalée ne puisse réapparaître. |
| `--no-history` | Signale chaque publication à chaque exécution. |
| `--job-tracking` / `--no-job-tracking` | Active ou désactive les colonnes de suivi des tâches CSV. |
| `--name <name>` | Définit le nom du profil. |
| `--titles <titles>` | Définit les titres cibles, séparés par des virgules. |
| `--sector <codes>` | Définit les codes de secteur, séparés par des virgules, ou `all` pour l'ensemble du catalogue. |
| `--location <location>` | Définit l’emplacement cible. |
| `--locations <places>` | Conserve plus d'un lieu, séparés par des virgules. Remplace `--location` pour le filtrage. |
| `--zip <code>` | Définit un code postal pour une recherche par rayon. Le relevé inclut le tableau des États-Unis. Construisez un autre pays avec `--postal <CC>` sur `tools/fetch_geo_data.py`. |
| `--radius <distance>` | Définit le rayon autour de `--zip` ou `--location`. Miles aux États-Unis, kilomètres ailleurs. |
| `--radius-unit {mi,km}` | Définit l'unité pour `--radius`. |
| `--nationwide` / `--no-nationwide` | Ignore le filtre de localisation et conserve chaque publication. |
| `--resume <path>` | Définit le chemin du CV. |
| `--portfolio <value>` | Ajoute un portefeuille à partir duquel extraire des éléments ; accepte une URL, un fichier PDF local, du texte ou un fichier Markdown. Répétez cette instruction pour plusieurs sources, et ajoutez le préfixe `TRACK=` pour associer chaque valeur à une seule piste de suivi de CV. |
| `--portfolio-track <track>` | Définit la piste de résumé pour les valeurs de `--portfolio` sans préfixe `TRACK=`. |

Sweepy traite d'abord `--logs`, `--version`, `--update`, `--check-update`, `--check-keys`, `--list-engines` et `--install-engines`, puis convertit les documents. `--setup` suit, et un balayage s'exécute en dernier. Exécutez une tâche par commande.

## Exécutez votre dernier profil en utilisant `--run`

Sauvez un profil une seule fois, puis effectuez l’opération de nettoyage avec une seule commande courte. Sweepy conserve le dernier profil sauvé dans la variable `profiles/.last_profile` et l’utilise à nouveau.

```powershell title="Terminal"
sweepy --run
```

La commande sélectionne le profil selon l’ordre suivant :

1. Si aucun de ces profils n’existe, Sweepy génère une erreur et vous renvoie vers la valeur par défaut (`profiles/.last_profile`).
2. Créez un nouveau profil en utilisant `profiles/` :
3. `profiles/custom_profile.yaml`, puis `profiles/paralegal_nyc.yaml`, puis `config.sample.yaml`.

Lorsque aucun de ces éléments n’existe, Sweepy génère une erreur et vous dirige vers `--setup`.

## Créez un profil avec `--setup`

Le guide d’utilisation ouvre l’interface de recherche et crée pour vous un profil identifié par le code YAML.

```powershell title="Terminal"
sweepy --setup
```

| Carreau du lanceur (Launchpad) | Ce qu’il fait |
|:---------------|:-------------|
| Début du balayage | Lancement d’un balayage avec le profil que vous avez ouvert. La ligne d’état vous avertit tant que vous n’avez pas ouvert un autre profil. |
| Charger un profil | Permet de sélectionner un profil enregistré à utiliser pour la prochaine analyse. |
| Boîte à outils de Sweepy | Ouvre les options listées ci-dessous. |
| Créer un profil | Pose des questions en français simple, puis enregistre un nouveau profil. |
| Paramètres de balayage | Modifie le poids des mots-clés, les limites de cartes, le style du rapport, le comportement de l'historique et les colonnes de suivi des tâches dans le CSV. |
| Quitter Sweepy | Enregistre vos modifications et retourne à l’interpréteur de commandes. |

**Boîte à outils de Sweepy** contient dix entrées :

| Option de la boîte à outils | Fonctionnalité associée. |
|:--------------|:-------------|
| Modifier un profil existant | Charge un profil à partir de `profiles/` et vous permet de le modifier, y compris d’activer ou de désactiver les colonnes de suivi des tâches. |
| Gérer les moteurs de traitement des tâches | Activer ou désactiver les moteurs et modifier leurs paramètres. |
| Téléchargez les moteurs de traitement des données | Les moteurs optionnels sont installés après votre confirmation. |
| Ajouter ou modifier des agrégateurs | Activer/désactiver les flux d’informations et gérer les agrégateurs personnalisés. |
| Activer/désactiver l’enregistrement des informations de débogage | Modifie la valeur de `debug` du profil. |
| Afficher de l’aide | Affiche des instructions pour l’assistant. |
| Afficher les journaux d’erreur récents | Affiche les dernières entrées du journal d’erreur. |
| Convertir un document en PDF (bonus) | Convertit un fichier de type DOCX, DOC, TXT, MD ou PDF et le renvoie dans l’outil. |
| Mettre à jour Sweepy | Télécharge le code le plus récent et réinstalle les dépendances. |
| Quitter | Ferme l’assistant depuis l’outil. |

Vous pouvez relancer l’assistant à tout moment pour créer un nouveau profil ou modifier un profil existant. Vos profils précédents ne seront jamais supprimés. La page [Configuration de Sweepy](https://pvega62.github.io/software/fr/docs/sweepy/setup.md) vous guide pas à pas dans chaque étape.

### Convertir un document en PDF (bonus)

**L’outil de Sweepy** permet de convertir un document même en l’absence de profil. Choisissez **Convertir un document en PDF (bonus)**, puis indiquez le chemin du fichier à convertir.

| Entrée | Ce que fait Sweepy |
|:------|:-----------------|
| `.docx` | Réécrit le texte en utilisant les bibliothèques python-docx et reportlab, puis utilise Microsoft Word pour la mise en forme finale. |
| `.doc` | Effectue la conversion via Microsoft Word, qui nécessite la bibliothèque `docx2pdf`. |
| `.txt`, `.md` | Affiche le texte avec des titres et des listes à puces. |
| `.pdf` | Fait passer le fichier ou le copie dans le chemin de sortie que vous avez spécifié. |

Sweepy affiche une alerte en cas d’erreur de chemin et réouvre l’interface d’interaction utilisateur. Une erreur de frappe vous ramène à l’écran d’aide (l’« assistant »).

### Accédez directement à un profil

Ajoutez `--profile` pour ouvrir un profil afin de le modifier sans utiliser l’interface d’assistant.

```powershell title="Terminal"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

L’assistant préremplit l’écran d’examen avec les valeurs actuelles du fichier sélectionné.

### Créez un profil sans aucune instruction supplémentaire

Si vous avez besoin de la même configuration sur toutes les machines, utilisez un script ; ajoutez `--setup --non-interactive` et spécifiez chaque valeur comme paramètre.

```powershell title="Terminal"
sweepy --setup --non-interactive `
  --name "Alex Rivera" `
  --titles "Paralegal,Legal Assistant" `
  --location "New York, NY" `
  --resume C:\Users\Alex\sweepy\Alex_Rivera_Resume.pdf `
  --sources jobspy,openroles `
  --openroles-companies figma,stripe,notion `
  --timeout 120 --no-cache
```

Sweepy vérifie chaque moteur activé avant d'écrire le fichier. Une valeur manquante, comme les slugs d'entreprise OpenRoles, affiche `Error:` et se termine avec le code `1`.

Sans `--profile`, Sweepy construit le nom de fichier à partir de votre nom et de votre premier titre, de sorte que le profil d'Alex est enregistré sous `profiles/alex_rivera_paralegal.yaml`. Ajoutez plutôt `--profile <path>` pour mettre à jour un fichier existant.

### Créez un profil pour un autre pays

Un secteur, un pays, un rayon et un fuseau horaire suffisent pour une recherche en dehors des États-Unis :

```powershell title="Terminal"
sweepy --setup --non-interactive `
  --name "London Sales" `
  --sector 41 `
  --location "London, UK" `
  --radius 40 --radius-unit km `
  --sources jobspy,ats,keyed_api `
  --profile profiles/london.yaml
```

`--sector` remplit la liste des titres, le portail pays lit `GB` depuis l'endroit, et `--radius-unit km` définit les kilomètres. La page [Précautions relatives à la localisation](https://pvega62.github.io/software/fr/docs/sweepy/locale-caveats.md) énumère les paramètres dont un profil étranger a encore besoin, et [Secteurs](https://pvega62.github.io/software/fr/docs/sweepy/reference/sectors.md) explique ce que couvre chaque code.

## Vérifiez vos clés avec `--check-keys`

Adzuna, Jooble, USAJobs et Findwork lisent leurs clés dans des variables d'environnement. Affichez l'état de chacune :

```powershell title="Terminal"
sweepy --check-keys
```

Ajoutez `--live` pour demander à chaque service prêt trois lignes réelles :

```powershell title="Terminal"
sweepy --check-keys --live
```

`--live` prouve que la clé fonctionne avec l'API en direct. Elle consomme une demande par service prêt, et un fournisseur sans sa clé est signalé comme sauté plutôt que comme ayant fait échouer la commande. [Sources et plateformes](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md#keyed-aggregators) énumère les variables.

## Mise à jour de Sweepy

Téléchargez le code le plus récent et réinstallez les dépendances nécessaires.

```powershell title="Terminal"
sweepy --update
```

Sweepy récupère le fichier distant désigné par `origin`, met à jour la branche courante et exécute la commande `python -m pip install -r requirements.txt`. Il refuse d’effectuer la mise à jour si des modifications non committées sont présentes dans les fichiers locaux ; privilégiez donc la vérification en lecture seule pour savoir si une mise à jour est disponible.

```powershell title="Terminal"
sweepy --check-update
```

**Mettre à jour Sweepy** depuis l’**outil de gestion de Sweepy** effectue la même opération.

## Listez et installez les moteurs

Listez chaque moteur, les plateformes qu’il lit, ainsi que son état d’installation.

```powershell title="Terminal"
sweepy --list-engines
```

Téléchargez les moteurs optionnels.

```powershell title="Terminal"
sweepy --install-engines all
```

L'ensemble `all` saute JobDrop tant que JobSpy détient son pin conflictuel. Installez JobDrop séparément avec `--allow-engine-conflicts` :

```powershell title="Terminal"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

L'installation d'un moteur le laisse désactivé. Ajoutez-le à `sources.enabled` dans un profil ou passez `--sources` lors d'une configuration headless. La commande se termine avec le code `1` si l'installation échoue. [Moteurs optionnels](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md#optional-engines) traite chaque moteur.

## Exécutez une recherche avec `--profile`

Conservez un profil pour chaque ville ou type de rôle, puis pointez `--profile` vers le profil approprié ; Sweepy s’occupe du reste.

```powershell title="Terminal"
sweepy --profile profiles/paralegal_nyc.yaml
```

Remplacez par votre propre nom de fichier. Privilégiez `--run` lorsque vous souhaitez que Sweepy réutilise le dernier profil que vous avez enregistré.

:::tip
Conservez un profil pour chaque ville ou type de rôle ; modifiez le nom du fichier pour changer de recherche.
:::

## Surveillez le déroulement d’une recherche

`--run` et `--profile` acceptent cinq substitutions. Chacune s'applique à cette commande et laisse le profil inchangé.

```powershell title="Terminal"
sweepy --run --no-dedupe
sweepy --run --include-seen
sweepy --run --include-dead
sweepy --run --no-backfill
sweepy --run --reset-history
```

- **`--no-dedupe`** conserve l'annonce de chaque tableau lorsque deux tableaux publient le même poste.
- **`--include-seen`** signale les publications déjà couvertes par un balayage antérieur. Un balayage ne signale que les nouvelles publications, et `history.retention_days` fixe cette fenêtre à quatre jours par défaut.
- **`--include-dead`** vérifie à nouveau les publications confirmées comme mortes au cours du dernier jour.
- **`--no-backfill`** saute la récupération du texte d'annonce pour les postes principaux arrivés sans corps.
- **`--reset-history`** efface l'historique stocké, puis effectue le balayage. Exécutez-le seul pour effacer l'historique et quitter sans balayage.

## Qu’est-ce qui se passe pendant une opération de collecte de données (« sweep ») ?

Chaque exécution suit les mêmes cinq étapes, dans le même ordre.

| Étape | Ce qui se passe |
|:------|:-------------|
| 1. Chargement du profil | Lit votre fichier YAML et vérifie les paramètres. Il résout également le pays et la locale, puis planifie les titres de secteur. |
| 2. Découverte | Exécute les moteurs activés et collecte les annonces. Le filtre par pays et le filtre par zone s'appliquent à chaque résultat. |
| 3. Validation | Les liens inactifs et les redirigements de type 404 sont supprimés ; les éléments que la vérification ne peut pas confirmer restent dans le processus. |
| 4. Analyse des données | Le CV ou le fichier DOCX est analysé pour détecter les doublons de termes, puis un conseil d’application (Application Tip) est généré pour chaque poste. |
| 5. Génération | Crée les fichiers PDF, CSV et JSON datés, ainsi que les liens de transfert. Ajoutez `png` à vos formats d'exportation pour les images de page. |

Le terminal affiche l’avancement de chaque étape (de `[1/5]` à `[5/5]`) pendant l’exécution. L’action [Lancer votre première opération de collecte de données](https://pvega62.github.io/software/fr/docs/sweepy/first-sweep.md) montre le résultat complet.

### Ce que décide l'étape 2

La découverte effectue quatre vérifications avant le début du scoring :

1. **Le filtre par pays** écarte une annonce mentionnant un autre pays, de sorte qu'un profil de New York cesse de recevoir `Toronto, Canada (Remote)`.
2. **Le filtre par zone** conserve les lieux que vous avez définis, le rayon et l'État. Un code postal est étendu à partir de sa table de pays ; `radius_km` s'étend via le gazetteer, qui liste des lieux dans des pays sans table de codes postaux.
3. **Le planificateur de locale** remplace par des titres locaux ceux du pays du profil, dans le cadre du budget `max_locale_queries`.
4. **Les filtres de poste et de crédentiel** écartent une annonce uniquement lorsque le profil définit ces termes, et la réintègrent si le filtre viderait le balayage.

Le journal affiche une ligne par décision, de sorte qu'une première exécution sur un nouveau marché prend une minute à lire.

## Convertir un fichier DOCX en PDF à partir d’un fichier `--docx` ?

Donnez le fichier `--docx` à Sweepy ; celui-ci le convertit en PDF et quitte l’application.

```powershell title="Terminal"
sweepy --docx path/to/resume.docx
```

Sweepy vous demande ensuite où stocker le fichier PDF résultant.

```text title="sortie du terminal"
Where should the PDF go? (leave blank to save next to the DOCX):
```

Appuyez sur **Entrée** avec une réponse vide ; le fichier PDF sera alors créé et placé à côté de la ligne DOCX, sous le même nom de base. Si vous souhaitez l’enregistrer ailleurs, entrez un chemin complet. Dans tous les cas, Sweepy affichera la ligne `PDF saved:` ainsi que l’emplacement final du fichier PDF.

:::note
Sweepy réconstructuit d’abord le PDF à partir du contenu de la ligne DOCX. Si votre ordinateur dispose de Microsoft Word, il utilisera également la ligne `docx2pdf` pour une meilleure correspondance visuelle.
:::

## Convertissez tout document désigné par la ligne `--convert` \{#convert-any-document-with---convert\}

La commande `--convert` s’exécute sans aucune demande d’information de la part de l’utilisateur et enregistre le PDF à côté du fichier d’origine. Elle peut être utilisée pour des fichiers désignés par les lignes `.docx`, `.doc`, `.txt`, `.md` ou `.pdf`.

```powershell title="Terminal"
sweepy --convert path/to/resume.docx
```

```text title="sortie du terminal"
PDF saved: C:\Users\Alex\sweepy\resume.pdf
```

La sortie conserve le nom d'origine et remplace l'extension, de sorte que `notes.md` devient `notes.pdf` dans le même dossier. Une source `.pdf` est déjà en place, donc Sweepy affiche `This file is already a PDF:` et laisse le fichier en place.

| Entrée | Ce que fait Sweepy |
|:------|:-----------------|
| `.docx` | Réécrit le texte en utilisant les bibliothèques python-docx et reportlab, puis utilise Microsoft Word pour la mise en forme finale. |
| `.doc` | Effectue la conversion via Microsoft Word, qui nécessite la bibliothèque `docx2pdf`. |
| `.txt`, `.md` | Affiche le texte avec des titres et des listes à puces. |
| `.pdf` | Ne modifie pas le fichier et affiche son emplacement. |

Un fichier manquant ou non pris en charge affiche `Error:` et se termine avec le code `1`. Cela rend la commande sûre à l'intérieur des scripts et des tâches planifiées.

Une fois le PDF existant, pointez `resume.path` dans votre profil vers celui-ci et exécutez un [Première recherche d’emploi automatisée](https://pvega62.github.io/software/fr/docs/sweepy/first-sweep.md).

## Vérifiez votre version avec `--version`

Utilisez cette commande pour confirmer que le moteur et ses bibliothèques sont installés.

```powershell title="Terminal"
sweepy --version
```

```text title="sortie du terminal"
Sweepy v4.0.0
Python 3.13.5 | pymupdf 1.28.2 | reportlab 5.0.1
Ready to sweep.
```

Si `pymupdf` ou `reportlab` affiche `MISSING`, réinstallez vos dépendances. [L’installation](https://pvega62.github.io/software/fr/docs/sweepy/installation.md) décrit cette étape.

## Activez le journal de débogage

Les journaux de débogage enregistrent les actions de l’engine, étape par étape. Activez-les à l’aide d’un flag, d’une configuration de profil ou d’une variable d’environnement.

| Méthode | Où l’avez-vous définie | Période de validité |
|:-------|:-----------------|:------------------|
| Flag `--debug` | Ajoutez-le à votre commande dans le terminal. | Valable uniquement pour cette exécution. |
| `debug: true` | Ajoutez-le à votre profil YAML. | Valable pour toutes les exécutions jusqu’à ce que vous le supprimiez. |
| `SWEEPY_DEBUG=1` | Définissez-le comme une variable d’environnement. | Valable pour toutes les exécutions jusqu’à la fermeture du terminal. |

Ajoutez ce flag à n’importe quelle commande de nettoyage (sweep).

```powershell title="Terminal"
sweepy --debug --profile profiles/paralegal_nyc.yaml
```

Ou activez le journal de débogage de manière permanente dans votre profil.

```yaml title="profiles/paralegal_nyc.yaml"
# Write a rotating debug log under logs/ on every run.
debug: true
```

Ou définissez plutôt la variable d’environnement.

```powershell title="Terminal"
$env:SWEEPY_DEBUG = "1"
sweepy --profile profiles/paralegal_nyc.yaml
```

Sur macOS ou Linux, remplacez la première ligne par `export SWEEPY_DEBUG=1`.

Sweepy enregistre les journaux d’activité dans le répertoire contenant l’application (`logs/`). Pour les envoyer ailleurs, utilisez `--log-dir`.

```powershell title="Terminal"
sweepy --debug --log-dir C:\Users\Alex\sweepy-logs --profile profiles/paralegal_nyc.yaml
```

Pour lire les dernières entrées sans ouvrir de fichier, exécutez la commande correspondante.

```powershell title="Terminal"
sweepy --logs
```

:::note
La commande `--logs` affiche `No debug logs found. Run Sweepy with --debug to enable logging.` jusqu'à ce qu'un journal de débogage existe.
:::

## Planification des exécutions quotidiennes \{#schedule-daily-runs\}

Les équipes de recrutement publient de nouveaux postes toute la semaine. Exécutez la même commande chaque matin, et vous repérez ces publications tôt.

```powershell title="Terminal"
sweepy --profile profiles/paralegal_nyc.yaml
```

Sweepy écrit les fichiers de rapport lorsque l'exécution trouve de nouvelles publications. Sweepy insère le profil, la date et l'heure dans chaque nom de fichier de rapport, comme dans `paralegal_nyc_2026-10-08-081500.pdf` et `paralegal_nyc_2026-10-08-081500.csv`. Un sweep exécuté via MCP ajoute `mcp` au nom, comme dans `paralegal_nyc_mcp_2026-10-08-081500.pdf`, afin de pouvoir distinguer les deux chemins.

La date et l'heure proviennent de l'horloge située dans `export.timezone`, qui utilise par défaut `local`. Définissez-la sur `UTC`, un nom IANA tel que `America/New_York`, ou un décalage tel que `-05:00` pour marquer les fichiers avec une autre zone. Ce marquage empêche qu'une exécution ne recouvre une autre, de sorte que `results` conserve un historique complet de vos recherches.

Les sweeps ne rapportent que les nouvelles publications, et Sweepy mémorise chaque publication qu'il signale pendant quatre jours par défaut. Lorsqu'aucune nouveauté n'apparaît le matin, l'exécution affiche `No new postings since your last sweep` et n'écrit pas de fichiers de rapport. Il en va de même lorsque tous les liens découverts ont expiré.

### Planification sur Windows

1. Ouvrez **Task Scheduler** depuis le menu Démarrer.
2. Choisisz « Créer une tâche de base » (Create Basic Task) et donnez-lui un nom du type `Sweepy morning sweep`.
3. Choisisz l’option « Daily », puis sélectionnez une heure de début, par exemple 8:00 AM.
4. Pour l’action, choisissez **Lancer un programme**.
5. Définissez **Programme/Script** comme votre exécutable Python. Exécutez `(Get-Command python).Source` dans PowerShell pour afficher ce chemin.
6. Définissez **Ajouter des arguments** comme le chemin complet de `swee.py` ainsi que le profil `"C:\Users\Alex\sweepy\swee.py" --profile profiles\paralegal_nyc.yaml`.
7. Définissez **Start in** sur votre dossier `sweepy`. Le moteur trouve `profiles` et écrit `results` à partir de ce dossier.

### Planification sur macOS et Linux

1. Ouvrez votre fichier crontab avec `crontab -e`.
2. Ajoutez une ligne qui exécutera la tâche à 8h00 du matin, selon l’heure de votre région.

```bash title="Terminal"
0 8 * * * cd /path/to/sweepy && python3 swee.py --profile profiles/paralegal_nyc.yaml
```

La partie `cd` est importante. Le moteur lit `profiles` et écrit `results` par rapport au dossier depuis lequel vous le lancez. Utilisez le `python3` qui a installé les paquets de Sweepy. Testez-le avec `python3 -c "import swee"`.

:::caution
Une exécution planifiée se déroule hors fenêtre de terminal ; les paramètres de session précédentes ne s’appliquent donc pas. Exécutez la commande manuellement une première fois pour vérifier son fonctionnement avant de la programmer.
:::
