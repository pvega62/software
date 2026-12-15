# Configuration de Sweepy

> Configurez votre profil de recherche en utilisant un fichier de configuration YAML ou l’assistant d’installation interactif.

Vous avez installé Sweepy. Il vous faut maintenant un profil. Ce guide vous aide à créer ce profil et à lancer votre première opération de collecte de données.

Un profil de configuration définit votre lieu de recherche, les titres d’emploi à rechercher ainsi que le CV utilisé pour évaluer ces offres d’emploi.

Un profil est un petit fichier texte au format YAML. Il organise les données à l’aide d’indentations, de points-virgules et de sauts de ligne. Vous n’avez pas besoin d’écrire de code : si vous pouvez lire une liste de courses, vous pouvez lire ce fichier.

## Option A : Exécuter l’assistant d’installation interactif

L’assistant d’installation crée un profil fonctionnel à partir des réponses fournies. Il ouvre l’interface de recherche avant de présenter le questionnaire et génère le fichier de configuration pour vous.

Exécutez cette commande :

```powershell title="Terminal"
sweepy --setup
```

Le sorcier affiche d’abord son bannier, puis la plateforme de lancement (launchpad). La ligne d’état située en dessous des éléments visuels (tiles) indique le profil chargé ; par exemple, elle peut afficher « `Current profile: Alex Rivera  /  4 titles  /  Ready` ». Si aucun profil n’a encore été chargé, la ligne d’état affiche « `Current profile: none loaded  /  build one to start` ».

Le tableau de bord affiche six vignettes. **Lancer Sweep** exécute le profil chargé. **Charger un profil** ouvre une recherche enregistrée. **Créer un profil** lance une nouvelle recherche et te pose des questions en langage courant. **Paramètres Sweep** permet de gérer le classement, les cartes, la devise de paiement et l'historique. **La boîte à outils de Sweepy** regroupe la modification des profils, la gestion du moteur, la gestion des agrégateurs, la clé de recherche API, les détails de sortie de la console, l'activation/désactivation du débogage, l'aide, les journaux récents, la conversion de documents et les mises à jour. **Quitter Sweepy** enregistre tes modifications et ferme l'assistant.

La [référence à la commande](https://pvega62.github.io/software/fr/docs/sweepy/reference/cli-reference.md) énumère les options (ou « flags ») associées à chaque entrée.

Voici la sortie du terminal issue de la première session de l'assistant d'Alex, qui suit le chemin **Créer un profil (Build Profile)** :

```powershell title="Launchpad"
╭────────────────────────────────────────────────────────────────────────────╮
│  SWEEPY  /  SEARCH LAUNCHPAD                                               │
├────────────────────────────────────────────────────────────────────────────┤
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 01  START SWEEP                │   │ 04  BUILD PROFILE              │   │
│  │ Run your job search now        │   │ Set up your job search         │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 02  LOAD PROFILE               │   │ 05  SWEEP SETTINGS             │   │
│  │ Open a search you saved        │   │ Ranking, cards, tracking       │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 03  SWEEPY'S TOOLBOX           │   │ 06  EXIT SWEEPY                │   │
│  │ Edit profile, logs, help       │   │ Save changes and close         │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
├────────────────────────────────────────────────────────────────────────────┤
│  Current profile: none loaded  /  build one to start                       │
│  ↑ ↓ ← → navigate   Enter select   Esc exit                                │
╰────────────────────────────────────────────────────────────────────────────╯
```
```powershell title="Questions de profil"
Selected: 04  BUILD PROFILE

What is your name? Alex Rivera
What job titles are you looking for?
  (Separate multiple titles with a comma)
  > Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary

Where do you want to work? (City, Country, or City, State): New York, NY

ZIP or postal code for your search area? (Leave blank to skip): 10032

How far from 10032 should the search reach, in miles? (Leave blank to search the city alone): 25

Do you want to see remote-only roles? (yes/no): no

Do you want to include hybrid roles? (yes/no): yes

What is the path to your resume PDF?
  Hint: In File Explorer, select the file and press Ctrl+Shift+C (Windows 11); on older Windows, Shift+right-click and pick Copy as path.
  > Alex_Rivera_Resume.pdf

What is your minimum target salary? (Leave blank to skip): 65000

Which boards do you want to search? Employer boards, national boards, and downloaded engines are grouped.
  ── jobspy · built in ──
  ● LinkedIn  [jobspy · built in]
  ● Indeed  [jobspy · built in]
  ● Glassdoor  [jobspy · built in]
  ● ZipRecruiter  [jobspy · built in]
  ○ Google Jobs  [jobspy · built in]
  ○ Bayt  [jobspy · built in]
  ○ Naukri  [jobspy · built in]
  ○ BDJobs  [jobspy · built in]
  ── ats · built in ──
  ● Greenhouse  [ats · built in]
  ● Ashby  [ats · built in]
  ● Lever  [ats · built in]
  ● Workable  [ats · built in]
  ● Workday  [ats · built in]
  ● SmartRecruiters  [ats · built in]
  ● Personio  [ats · built in]
  ● Recruitee  [ats · built in]
  ● Rippling  [ats · built in]
  ● Built In NYC  [ats · built in]
  ● Computrabajo  [ats · built in]
  ○ Locale boards  [ats · built in]
  ── free_api · built in ──
  ○ Remotive  [free_api · built in]
  ○ RemoteOK  [free_api · built in]
  ○ Arbeitnow  [free_api · built in]
  ○ Jobicy  [free_api · built in]
  ○ Himalayas  [free_api · built in]
  ○ Working Nomads  [free_api · built in]
  ── keyed_api · built in ──
  ○ Adzuna  [keyed_api · built in]
  ○ Jooble  [keyed_api · built in]
  ○ USAJobs  [keyed_api · built in]
  ○ Findwork  [keyed_api · built in]

Do you want to add custom platforms or ATS domains? (yes/no): yes

Enter custom platform names and domains (format: Name:domain.com, comma-separated):
  e.g. SmartRecruiters:smartrecruiters.com, Breezy HR:breezy.hr
  > SmartRecruiters:smartrecruiters.com, Breezy HR:breezy.hr

Enter must-have skills or keywords to prioritize (comma-separated, leave blank to extract from resume): Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research

What export formats do you want?
  [x] PDF Report
  [x] CSV Spreadsheet
  [ ] JSON Data

Add job-tracking columns to the CSV? (date applied, status, interview stage, offer, follow-up date, contact, notes): (yes/no): yes

Do you want to configure multiple resume tracks (e.g. Tech Writer vs UX Writer)? (yes/no): no

Do you have a portfolio, writing samples, or case studies to submit with applications? (yes/no): no

Enable debug logging? (Logs are saved under logs/ in the application directory): (yes/no): no

What would you like to do?
  1. Submit profile
  2. Edit an answer
  3. Toggle job tracking columns
  4. Manage job engines
  5. Adjust engine performance
  6. Download job engines
  7. Convert a document to PDF (bonus)
  8. Show help
  9. Show recent logs
  10. Start over
```

La liste des boîtes de sélection (boards) que Sweepy peut parcourir est affichée, classées par le moteur qui les lit respectivement. Chaque groupe correspond à un moteur optionnel, en plus des quatre moteurs intégrés.

![Panneau de sélection du Wizard qui affiche les groupes jobspy, ats, free_api et keyed_api, avec les flux jobspy et les lecteurs ats cochés par défaut](./screenshots/sweepy-12-board-picker.png)

:::tip
Réexécutez `sweepy --setup` à tout moment pour créer un nouveau profil ou modifier un profil existant. L’assistant enregistre les modifications dans le fichier correspondant et ne modifie pas vos autres profils.

Pour sauter l’étape de lancement et modifier directement un profil enregistré, utilisez le flag `--profile` :

```powershell title="Terminal"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## Option B : Modifier le fichier de configuration manuellement

Pour saisir vos paramètres directement, copiez le modèle fourni et ouvrez-le dans un éditeur de texte simple comme Notepad ou VS Code. Évitez les logiciels de traitement de texte, qui remplaçent les guillemets droits par des guillemets courbes et altèrent la forme des placeholders tels que YAML.

**Windows**

```powershell title="Terminal"
copy config.sample.yaml profiles\alex_rivera_paralegal.yaml
notepad profiles\alex_rivera_paralegal.yaml
```

**macOS / Linux**

```bash title="Terminal"
cp config.sample.yaml profiles/alex_rivera_paralegal.yaml
open profiles/alex_rivera_paralegal.yaml    # macOS
# or: nano profiles/alex_rivera_paralegal.yaml   # Linux
```

### Le profil d’Alex

Le guide d’utilisation écrit ce fichier dans le répertoire indiqué par `profiles/alex_rivera_paralegal.yaml`. Les lignes commençant par `#` sont des commentaires ; Sweepy les ignore. Sweepy remplit automatiquement les valeurs par défaut pour toutes les sections ou paramètres que vous n’avez pas spécifiés.

```yaml title="profiles/alex_rivera_paralegal.yaml"
# ─────────────────────────────────────────────────
# Sweepy — Alex's Paralegal Profile
# ─────────────────────────────────────────────────

# Your name (appears in the PDF report header)
name: "Alex Rivera"

# ─── Job Search Settings ──────────────────────────
search:
  # List every job title you want to find.
  # The engine searches for ALL of these titles simultaneously.
  titles:
    - "Paralegal"
    - "Legal Assistant"
    - "Litigation Support Specialist"
    - "Legal Secretary"

  # Your target city and state.
  location: "New York, NY"

  # Set to true to ONLY see remote roles.
  # Set to false to see remote, hybrid, and on-site roles.
  remote_only: false

  # Set to false to exclude hybrid positions.
  include_hybrid: true

  # Minimum annual salary filter (optional).
  # Leave as 0 or remove this line to skip salary filtering.
  min_salary: 65000

# ─── Resume Settings ─────────────────────────────
resume:
  # The full path to your resume PDF on your computer.
  # On Windows, use double backslashes (\\) or forward slashes (/).
  path: "Alex_Rivera_Resume.pdf"

  # Must-have skills to prioritize for the match percentage.
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"

  # How heavily to weigh keyword matches when scoring roles.
  # 1.0 = standard weight. Increase to 2.0 if you want
  # exact skill matches to dominate the score.
  keywords_weight: 1.5

# ─── Source Settings ──────────────────────────────
# The wizard writes `sources`, which names the engines and the boards.
sources:
  enabled: [jobspy, ats]
  seed_lists:
    enabled: false
  routing:
    enabled: true

  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    request_delay_seconds: 1
    fetch_descriptions: false

  greenhouse:
    enabled: true
    boards: []           # e.g. ["relativity", "rocketlawyer"]; empty requires seed_lists.enabled: true
  ashby:
    enabled: true
    orgs: []
  lever:
    enabled: true
    companies: []
  workable:
    enabled: true
    slugs: []
  smartrecruiters:
    enabled: true
    slugs: []
  workday:
    enabled: true
    boards: []           # empty reads the 36 verified seeds

# Optional: extra domains Sweepy has no reader for.
platforms:
  custom:
    - name: "Dice"
      domain: "dice.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Export Settings ──────────────────────────────
export:
  # Comma-separated list of output formats.
  # Options: pdf, csv, json
  format: "pdf,csv"

  # Where to save the output files.
  # The engine creates this folder if it does not exist.
  output_dir: "results"
```

:::caution
**Sur Windows :** utilisez des doubles barres obliques (`\\`) ou des barres obliques orientées vers la droite (`/`) dans les chemins (YAML). Une seule barre oblique (`\`) perturbe le formatage.

✅ Correct : `"C:\\Users\\Alex\\Documents\\resume.pdf"` ou `"C:/Users/Alex/Documents/resume.pdf"`

❌ Incorrect : `"C:\Users\Alex\Documents\resume.pdf"`
:::

## Utilisation des profils prédéfinis

Sweepy inclut des préconfigurations de profil prêtes à l’emploi dans le dossier `profiles/`. Ces huit préconfigurations couvrent des recherches courantes ; un modèle général permet de rechercher n’importe quelle carrière.

| Fichier | Trajectoire professionnelle | Ce que la préconfiguration recherche |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | Juridique | Paralégal, Assistant juridique, Spécialiste du soutien en contentieux, Secrétaire juridique |
| `frontend_developer.yaml` | Ingénierie logicielle | Développeur front-end, Développeur React, Ingénieur UI |
| `tech_writer.yaml` | Rédaction technique | 23 postes, allant du Rédacteur technique au Responsable de la localisation |
| `healthcare.yaml` | Santé | Secteur 29, avec neuf postes et 52 noms de rôles reconnus |
| `retail.yaml` | Commerce de détail | Secteur 41, avec huit postes et 45 noms de rôles reconnus |
| `warehouse_ops.yaml` | Logistique | Secteur 53, avec sept postes et 37 noms de rôles reconnus |
| `london.yaml` | Ventes au Royaume-Uni | Secteur 41, `London, UK`, avec les titres locaux britanniques |
| `k_jenkins_teacher.yaml` | Éducation | Professeur |
| `template_custom.yaml` | N’importe quelle carrière | Exemples de postes que vous pouvez modifier à votre guise. Chaque préconfiguration est accompagnée d’une note explicative. |

Pour utiliser une préconfiguration, indiquez son nom de fichier lors de l’exécution de la recherche.

```powershell title="Terminal"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
Vous pouvez créer autant de profils que vous le souhaitez. Conservez-en un différent pour chaque variante de poste ou ville ciblée. Changez entre eux instantanément en utilisant le flag `--profile`.
:::

## La boîte à outils de Sweepy

Deux paramètres de la boîte à outils permettent de régler la quantité de Sweepy utilisée et la quantité imprimée.

**Configurer la recherche via l'API** enregistre une clé de fournisseur de recherche pour que Sweepy puisse rechercher des offres d'emploi sur des sites d'offres d'emploi qui ne figurent dans aucun annuaire. L'assistant te demande le nom du fournisseur, récupère la clé via une invite cachée, effectue une requête en temps réel pour la valider, puis la stocke dans le magasin de secrets de ton système d'exploitation. La clé n'est jamais enregistrée dans ton profil. La dernière question concerne la fréquence, indiquée avec son coût :

```text
How often should each job board be checked?
  > Every sweep      all 7 boards each run   ~84 queries/sweep, ~2,520/month
    Weekly rotation  ~1 board each run       ~12 queries/sweep,   ~360/month
    Custom interval  every N days            shown once N is entered
```

Choisis la fréquence qui te convient. Une rotation hebdomadaire sur un profil quotidien permet de vérifier tous les forums en une semaine, ce qui couvre environ 1/7 des requêtes. `sweepy --forget-search-key` supprime la clé enregistrée.

**Détails de sortie du balayage** : ça permet de définir le niveau de détail du balayage à imprimer. `Grouped` écrit les en-têtes d'étape et une ligne pour les sources qui n'ont rien renvoyé, `Verbose` écrit une ligne par source, carte et lien, et `Quiet` n'écrit que les en-têtes d'étape et le bloc de fermeture. Le même choix est disponible à chaque exécution sous la forme `--verbose-sources` ou `-q`.

## Option C : Automatisation avec l’application Antigravity

Google Antigravity est une application de bureau gratuite conçue pour les agents IA. Elle se connecte à Sweepy via le Model Context Protocol (MCP). Cette configuration vous permet de rechercher des emplois depuis une conversation sans ouvrir de terminal.

### Pourquoi utiliser Sweepy via MCP ?

* **Analyse des qualifications.** Gemini lit l’intégralité des descriptions d’emploi et identifie les compétences manquantes, tandis qu’une recherche depuis un terminal ne prend en compte que les mots-clés exacts.
* **Utilisez votre quota Google préétabli.** La recherche s’effectue avec votre crédit standard sur votre compte Google, vous évitant ainsi les abonnements aux API de tiers.
* **Déclenchez des recherches depuis une conversation.** Décrivez les postes cibles dans une demande conversationnelle, et Antigravity génère le profil ainsi que le rapport PDF final.

### Comparaison des méthodes

| Fonctionnalité | Option A | Option B | Option C (Antigravity MCP) |
| :--- | :--- | :--- | :--- |
| **Interface** | Interfaçe CLI depuis un terminal | Éditeur de texte | Interface graphique de bureau |
| **Configuration du profil** | Questionnaire guidé | Édition manuelle des fichiers | Commande `/sweepy` |
| **Méthode de tri** | Correspondance des mots-clés | Correspondance des mots-clés | Correspondance sémantique des qualifications |
| **Coût des LLM externes** | Aucun | Aucun | Aucun |
| **Prérequis** | Environnement d'exécution Python | Environnement d'exécution Python | Environnement d'exécution Python + Bureau Antigravity |

### Préparation rapide

Pour installer Sweepy dans Antigravity, il faut deux éléments : le serveur MCP pour les outils de recherche et la fonctionnalité associée au raccourci `/sweepy`.

:::note[Téléchargement d’Antigravity]
Téléchargez la dernière version d’Antigravity depuis la page officielle [d’Antigravity](https://antigravity.google).
:::

#### Méthode 1 : Demander à l’agent

Ouvrez l’application Antigravity pour bureau, lancez une conversation et envoyez cette demande :

> > « Configurez Sweepy pour moi : enregistrez son serveur MCP local (en cours d’exécution sous le numéro `python <PATH_TO_SWEEPY>/server.py`), puis installez la compétence correspondante depuis la source `<PATH_TO_SWEEPY>/skills/sweepy`. »

Antigravity écrit la configuration et ajoute les fichiers de compétences à votre système.

#### Méthode 2 : Configuration manuelle

Suivez ces étapes pour configurer vous-même l'application :

1. **Ajouter le serveur MCP**
   - Dans l’application Antigravity Desktop, ouvrez **Paramètres** (icône de roue dentée) > **Serveurs MCP**.
   - Ajouter le serveur Sweepy :
     - **Nom** : `sweepy`
     - **Commande**: `python`
     - **Argumentations** : `["<PATH_TO_SWEEPY>/server.py"]`

2. **Installez cette compétence.** Le fichier correspondant à cette compétence active la raccourcière du menu `/sweepy`.
   - Ouvrez le dossier « Skills » de votre ordinateur :
     - **Windows** : Appuyez sur <kbd>Win</kbd>+<kbd>R</kbd>, puis saisissez `%USERPROFILE%\.gemini\config\skills`.
     - Sur **macOS**, dans le Finder, appuyez sur <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>, puis saisissez `~/.gemini/config/skills`.
   - Copiez le dossier `sweepy` directement depuis le dossier `sweepy/skills/sweepy` dans le dossier `skills`.
   - Redémarrez l’application Antigravity pour bureau.

3. **Effectuez votre recherche.** Sautez dans la chatbox et tapez `/sweepy`, ou demandez directement :
   > Créez un profil à partir de mon CV à l’adresse `C:/path/to/resume.pdf` en recherchant des postes de paralégal à distance, puis lancez ma première recherche.

Pour configurer d’autres clients tels que VS Code, consultez la [référence d’intégration MCP](https://pvega62.github.io/software/fr/docs/sweepy/reference/mcp-integration.md).

## Vérifiez où Sweepy recherche des emplois

Sweepy n’a pas besoin de fichiers de référence fournis par l’employeur. Un profil peut spécifier directement les identifiants des plateformes telles que Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Workday, Personio ou Rippling. Définissez la valeur de `sources.seed_lists.enabled: true` pour ajouter les listes de candidats sélectionnées optionnellement. Les nouveaux profils utilisent JobSpy ainsi que les plateformes nationales disponibles selon le pays de recherche.

Les moteurs de recherche optionnels nécessitent tous un téléchargement préalable. OpenRoles exige une liste d’entreprises avant leur utilisation ; JobDrop entre en conflit avec la dépendance de JobSpy. L’option **Télécharger les moteurs de recherche** du guide d’installation les installe automatiquement.

Un profil situé en dehors des États-Unis peut accéder à 24 sites nationaux, 18 sites Computrabajo et l'annuaire Adzuna couvrant 19 pays. Sweepy redirige chaque source uniquement vers les marchés qu'elle dessert. Tu peux activer Computrabajo ou les flux personnalisés quand ils correspondent à ta recherche.

La page [Sources et plateformes](https://pvega62.github.io/software/fr/docs/sweepy/reference/sources-and-platforms.md) décrit les moteurs de recherche disponibles, les fichiers de référence, les entrées personnalisées ainsi que les contraintes de compatibilité.

Votre profil est prêt ; il est temps de [lancer votre première recherche](https://pvega62.github.io/software/fr/docs/sweepy/first-sweep.md).
