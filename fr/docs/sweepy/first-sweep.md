# Lancer votre première recherche d’emploi automatisée

> Lancez votre première recherche d’emploi automatisée et observez comment Sweepy découvre, vérifie et évalue les offres en temps réel.

Vous avez créé votre profil de configuration. Dans ce tutoriel, vous lancerez votre première recherche d’emploi et ouvrirez les rapports générés par Sweepy.

## Lancer la recherche

1. Ouvrez votre terminal dans le dossier contenant votre clone de Sweepy (`sweepy`). Si vous avez fermé le terminal depuis l’étape précédente, rouvrez-le et revenez à l’option `sweepy`.

    ```powershell title="Terminal"
    cd sweepy
    ```

2. Exécutez l’application avec votre profil personnalisé.

    ```powershell title="Terminal"
    sweepy --profile profiles/paralegal_nyc.yaml
    ```

Sweepy inclut automatiquement le fichier `paralegal_nyc.yaml` dans le dossier `profiles` ; cette version abrégée est également utilisable.

```powershell title="Terminal"
sweepy --run
```

Le fichier `--run` réutilise le dernier profil que vous avez sauvegardé.

:::tip
Si vous avez créé votre profil à l’aide de l’assistant, Sweepy l’a enregistré sous le nom `profiles/alex_rivera_paralegal.yaml`. Ce nom combine votre prénom et votre premier titre de poste. Utilisez ce chemin pour accéder au profil.
:::

## Comprendre les résultats affichés dans le terminal

Sweepy affiche des messages indiquant l’avancement de la recherche en temps réel. Il n’est pas nécessaire d’interagir avec le terminal ; il suffit de suivre l’évolution des opérations.

L’affichage du terminal ci-dessous provient de l’analyse effectuée par Alex en tant que paralégal. Considérez-le comme un exemple ; les nombres exacts, les noms de fichiers et les résultats peuvent varier à chaque exécution.

```text title="Sortie du terminal"
================================================================================
Sweepy v4.0.0
Profile: Alex Rivera — Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary (New York, NY)
Execution method: cli
================================================================================

[1/5] Loading profile...
  * Profile loaded: profiles/paralegal_nyc.yaml
  * Search titles: Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary
  * Location: New York, NY (including remote)

[2/5] Discovering roles...
  * Cross-board duplicate checking: enabled
  -> Searching Greenhouse............... Found 0 postings
  -> Searching Ashby.................... Found 1 postings
  -> Searching Lever.................... Found 0 postings
  -> Searching Workable................. Found 1 postings
  -> Searching SmartRecruiters.......... Found 0 postings
  -> Searching Workday.................. Found 12 postings
  -> Searching Glassdoor................ Found 30 postings
  -> Searching Indeed................... Found 20 postings
  -> Searching LinkedIn................. Found 66 postings
  -> Searching Built In NYC............. Found 19 postings
  * Total discovered: 137 postings
  Coverage gaps (excluded from the counts above):
    [x] zip_recruiter: bot check, so the board answered nothing
  -> Dropped 8 postings outside the area filter

[3/5] Validating URLs...
  -> Checking all 137 links for active status...
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301949473
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301526719
  ...
  * 137 active postings remain (90 unverified)

[4/5] Scoring against resume...
  -> Parsing resume: Alex_Rivera_Resume.pdf
  -> Extracted 46 keywords: Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research, Litigation Support, relativity, document management...
  -> Scoring 137 roles against keywords...
  * Scored all 137 roles (range: 3% — 92%)

[5/5] Generating reports...
  -> Building PDF: 4 pages (24 roles)
  * PDF saved: results\paralegal_nyc_2026-10-21-010656.pdf
  -> Building CSV: 137 rows, 48 columns
  * Tracking: ready to fill in Excel, Sheets, or Notion
  * CSV saved: results\paralegal_nyc_2026-10-21-010656.csv

================================================================================
Sweep Complete!
  Active roles found: 137
  Top match: Litigation Paralegal at Hoagland Longo Moran Dunst Doukas (92%)
  Reports saved to: results
================================================================================
```

Une telle analyse prend quelques minutes, en fonction de la vitesse de votre connexion Internet, de l’état de la mémoire cache et du nombre de plateformes examinées.

Le journal affiche trois lignes qui modifient un résultat :

- **`Country: US`** nomme l'itinéraire choisi par Sweepy. Un pays vide est interprété comme `undetermined`, et Sweepy demande les États-Unis à Indeed.
- **`Location filter`** affiche le rayon, le code postal et le nombre d'endroits proches ajoutés par le gazetteer.
- **`Coverage gaps`** nomme chaque source qui n'a fourni aucune réponse. Un tableau situé derrière une vérification par bot apparaît ici au lieu de disparaître dans le total global.

### Étapes de l’analyse

| Étape | Ce qui se passe | À quoi devez-vous prêter attention |
|:------|:-------------|:------------------|
| **Lecture des paramètres** | Lecture du fichier de configuration YAML | Vérification que vos titres et votre localisation correspondent à ceux définis dans votre profil |
| **Recherche** | Envoi de demandes de recherche à chaque système d’archivage des candidats | Affichage du nombre d’annonces retournées par chaque plateforme |
| **Validation** | Vérifie chaque lien, puis supprime les publications obsolètes | Conserve les publications non vérifiables et les marque avec `unverified` |
| **Évaluation des compétences** | Extrait les termes de votre CV et évalue chaque rôle | Affiche le nombre de occurrences de ces termes ainsi que leur note globale |
| **Génération** | Crée le répertoire des cartes PDF, l’exportation en CSV et tout autre format activé | Affiche les chemins de fichier où l’engine enregistre vos rapports |

:::note
Sweepy supprime une annonce lorsque la plateforme retourne une erreur 404 (erronée ou temporaire), ou lorsque la connexion échoue.
Les limites de fréquence, les blocages par bot, les erreurs de serveur ou les temps d’attente n’apportent aucune information utile sur l’annonce elle-même.
Dans ces cas, des codes d’erreur tels que 401, 403, 408, 425, 429, 500, 502, 503 ou 504 sont retournés, ou aucune réponse n’est obtenue.
Sweepy conserve les publications effectuées au cours d’une session de recherche et les marque avec le symbole `unverified`.
:::

## Localisez vos fichiers

Une fois la recherche terminée, ouvrez le dossier `results` dans l’installation de Sweepy.

```powershell title="Terminal"
Get-ChildItem results
```

Ce dossier contient des fichiers portant la date et l’heure de la recherche ; les noms de ces fichiers indiquent également le temps écoulé depuis le début de la session (mesuré sur une horloge de 24 heures), selon l’heure régionale définie par `export.timezone` (par défaut, celle de votre ordinateur).

```text title="Sortie du terminal"
    Directory: C:\Users\Alex\sweepy\results

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          10/21/2026 1:06 AM          19065 paralegal_nyc_2026-10-21-010656.pdf
-a---          10/21/2026 1:06 AM         215694 paralegal_nyc_2026-10-21-010656.csv
```

:::tip[Ouverture rapide sous Windows]
Faites un double-clic sur le fichier PDF dans l’Explorateur de fichiers, ou exécutez cette commande dans votre terminal pour l’ouvrir immédiatement.

```powershell title="Terminal"
start results\paralegal_nyc_2026-10-21-010656.pdf
```
:::

## Exécution quotidienne des recherches

Sweepy prend en charge les recherches quotidiennes : exécutez la même commande chaque matin pour détecter de nouvelles publications.

```powershell title="Terminal"
sweepy --run
```

Chaque nouvelle publication est marquée dans le nom du fichier avec la date et l’heure correspondantes, afin que les résultats précédents ne soient pas supprimés. Si aucune nouvelle publication n’apparaît, Sweepy affiche le message `No new postings since your last sweep` et laisse le dossier `results` intact. Avec le temps, le dossier `results` rassemble ainsi l’historique complet de vos recherches d’emploi.

:::tip[Automatiser les recherches quotidiennes]
Sous Windows, vous pouvez créer une tâche planifiée pour lancer le balayage chaque matin à 8 h 00. Sous macOS/Linux, utilisez une tâche `cron`. La [référence de la ligne de commande](https://pvega62.github.io/software/fr/docs/sweepy/reference/cli-reference.md#schedule-daily-runs) couvre les deux approches.
:::

Vous avez terminé votre première recherche automatisée. Ouvrez maintenant le fichier PDF pour consulter les résultats et les indicateurs visuels associés.

**[Ouvrez votre rapport de résultats](https://pvega62.github.io/software/fr/docs/sweepy/understanding-results.md).**
