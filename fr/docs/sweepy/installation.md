# Installation de Sweepy

> Installez Python et Git, clonez le répertoire, puis configurez Sweepy sur votre ordinateur.

Dans cette vidéo-tutoriel, vous allez installer Sweepy sur votre ordinateur. Vous aurez besoin de trois outils au préalable :

1. **Python** : il permet d’exécuter l’application.
2. **Git** : il télécharge le code de l’application depuis Internet.
3. **pip** : il installe les bibliothèques supplémentaires nécessaires à l’application. Les installations officielles pour Windows et macOS incluent pip ; les distributions Linux l’intègrent via leur gestionnaire de paquets système.

:::note
Ce guide vous guide pas à pas, même si vous n’avez jamais utilisé de terminal auparavant. Si vous disposez déjà de Python 3.10+ et de Git installés, passez directement à [Étape 3](#step-3-download-sweepy).
:::

## Étape 1 : Ouvrez votre terminal

Un terminal, également appelé « écran de commande », est une fenêtre texte dans laquelle vous saisissez des commandes. Vous y donnez des instructions à votre ordinateur au lieu de sélectionner des icônes.

**Windows**

Appuyez sur la touche **Windows**, saisissez **PowerShell**, puis sélectionnez **Windows PowerShell*.

```powershell title="Terminal"
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

PS C:\Users\YourName>
```

**macOS**

Appuyez sur **Commande + Espacement**, saisissez **Terminal**, puis appuyez sur **Entrée**.

```bash title="Terminal"
Last login: Mon Oct 19 14:40:23 on ttys000
yourname@MacBook-Pro ~ %
```

**Linux**

Appuyez sur **Ctrl + Alt + T** pour ouvrir une fenêtre de terminal sur la plupart des distributions Linux.

```bash title="Terminal"
yourname@ubuntu:~$
```

La ligne de commande se termine par un curseur qui clignote ; ce curseur indique que votre terminal est prêt à recevoir des commandes.

## Étape 2 : Vérifier et installer Python

Sweepy nécessite **Python 3.10 ou une version plus récente**. Vérifiez si vous l’avez déjà.

Sautez cette étape si vous avez Python 3.10 ou une version ultérieure.

```powershell title="Terminal"
python --version
```

Sur macOS et Linux, la commande est `python3 --version`.

Si vous voyez `Python 3.10.x` ou une version supérieure, vous disposez déjà de Python. Passez à [Étape 3](#step-3-download-sweepy).

Si vous voyez un message d’erreur tel que `'python' is not recognized` ou une version inférieure à 3.10, suivez les étapes d’installation indiquées ci-dessous.

**Windows**

1. Visitez la [page de téléchargement de Python pour Windows](https://www.python.org/downloads/windows/).
2. 3. Exécutez le fichier téléchargé.
3. Cette étape est cruciale. Sur la première page de l’installateur, cochez la case d’option intitulée “Ajouter python.exe à l’ PATH”. Cela permettra à Python d’être accessible depuis votre terminal.
4. **Cette étape est cruciale.** Sur la première écran de l’installateur, cochez la case d’option intitulée **“Ajouter python.exe à PATH”** en bas de l’écran. Cette action permettra d’ajouter Python dans votre environnement de travail (représenté par PATH), afin que le terminal puisse l’y trouver et l’utiliser.
5. Choisissez **Installer maintenant** et attendez la fin de l’installation.

Confirmez ensuite l’installation dans une nouvelle fenêtre de terminal.

```powershell title="Terminal"
PS C:\Users\YourName> python --version
Python 3.13.1
```

:::caution
Si vous sautez l’étape « Ajouter python.exe à PATH », votre terminal ne reconnaîtra pas la commande `python`. Désinstallez Python, puis réinstallez-le en cochant la case correspondante.
:::

**macOS**

1. Visitez la [page de téléchargement de Python pour macOS](https://www.python.org/downloads/macos/).
2. Téléchargez l’installer universel pour macOS 64 bits le plus récent.
3. Ouvrez le fichier `.pkg` téléchargé et suivez les instructions d’installation.

Confirmez ensuite l’installation dans une nouvelle fenêtre de terminal.

```bash title="Terminal"
yourname@MacBook-Pro ~ % python3 --version
Python 3.13.1
```

**Linux**

Exécutez ces deux commandes dans votre terminal.

```bash title="Terminal"
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

:::tip
Sur Fedora ou Red Hat Enterprise Linux, remplacez `apt` par `dnf` : `sudo dnf install python3 python3-pip`.
:::

Confirmez ensuite l’installation dans une nouvelle fenêtre de terminal.

```bash title="Terminal"
yourname@ubuntu:~$ python3 --version
Python 3.12.3
```

Les étapes pour Windows, macOS et Linux se terminent par la même vérification. Fermez votre terminal, ouvrez-le à nouveau et exécutez la commande de version. Un numéro de version supérieur ou égal à 3.10 signifie que Python est prêt à l’usage.

## Étape 3 : Télécharger Sweepy \{#step-3-download-sweepy\}

:::note[Télécharger les fichiers source de Sweepy]
Choisissez une méthode : utilisez **Git**, décrit ci-dessous, ou téléchargez un fichier ZIP depuis la [page de version de Sweepy](https://github.com/pvega62/sweepy/releases).

Git copie les fichiers du projet sur votre ordinateur et enregistre leur historique. Cet historique permet à Sweepy de se mettre à jour automatiquement. Les étapes suivantes utilisent Git.

- **Copier avec Git.** Exécutez `sweepy --update` ou l’outil d’actualisation de la boîte à outils pour obtenir chaque nouvelle version.
- **Copier avec un fichier ZIP.** Téléchargez le fichier ZIP, dézippez-le, puis exécutez à nouveau `pip install -e .` pour chaque nouvelle version. Les mises à jour automatiques ne sont pas activées, car un fichier ZIP ne contient pas d’historique Git à récupérer.
- **Nom du dossier.** Git crée un dossier appelé `sweepy` ; le fichier ZIP est décompressé dans un dossier tel que `sweepy-main` ; ajustez donc la commande `cd` plus tard dans cette étape.

Si vous souhaitez seulement jeter un coup d’œil au contenu du fichier ZIP, choisissez cette option. Si vous comptez continuer à utiliser Sweepy, optez pour Git.

En cas d’erreur, [ouvrez un problème](https://github.com/pvega62/sweepy/issues) et collez la commande que vous avez exécutée.
:::

Vérifiez d’abord si Git est déjà installé.

```powershell title="Terminal"
git --version
```

Si vous voyez un numéro de version comme `git version 2.45.1`, vous disposez de Git.

Si vous rencontrez une erreur, installez Git :

**Windows**

1. Visitez [git-scm.com/download/win](https://git-scm.com/download/win).
2. Téléchargez et exécutez l’installeur.
3. Acceptez toutes les paramètres par défaut et sélectionnez **Installer**.
4. Fermez et rouvrez votre terminal, puis confirmez.

```powershell title="Terminal"
PS C:\Users\YourName> git --version
git version 2.45.1
```

**macOS**

Exécutez cette commande ; macOS vous proposera d’installer les outils de ligne de commande d’Xcode, qui incluent Git.

```bash title="Terminal"
yourname@MacBook-Pro ~ % git --version
xcode-select: note: install requested for command line developer tools
```

Suivez les instructions affichées à l’écran pour effectuer l’installation, puis exécutez à nouveau `git --version`. Le numéro de version indique que Git est prêt à être utilisé.

**Linux**

```bash title="Terminal"
yourname@ubuntu:~$ sudo apt install git
```

Confirmez ensuite les étapes de l’installation.

```bash title="Terminal"
yourname@ubuntu:~$ git --version
git version 2.45.1
```

Téléchargez maintenant Sweepy en exécutant la commande appropriée.

```powershell title="Terminal"
git clone https://github.com/pvega62/sweepy.git
```

Une nouvelle folder nommée `sweepy` sera créée sur votre ordinateur ; naviguez à l’intérieur de celle-ci.

```powershell title="Terminal"
cd sweepy
```

:::tip
Git placera cette folder dans le répertoire vers lequel pointait votre terminal au moment de l’exécution de la commande. Sur Windows, une nouvelle fenêtre PowerShell s’ouvrira dans la folder `C:\Users\YourName\`.
:::

## Étape 4 : Installation des dépendances

Sweepy nécessite plusieurs bibliothèques supplémentaires pour fonctionner correctement :

- **pymupdf :** lit et extrait le texte de votre CV sous format PDF.
- **python-docx** : lit et convertit les CV (résumés de carrière) au format `.docx`.
- **python-jobspy** : Extrait des offres d’emploi de manière sécurisée sans nécessiter de clé API.
- **beautifulsoup4 :** analyse HTML provenant des lecteurs de l'employeur et du conseil national.
- **reportlab** : Genère un rapport PDF avec des liens cliquables.
- **requests** : Envoie des demandes web pour vérifier si les URL sont toujours actives.
- **pyyaml** et **questionary** : Gèrent l’assistant de configuration interactif ; **prompt-toolkit** fournit les contrôles de clavier nécessaires.
- **pandas** : Structure les données extraites et crée des fichiers CSV.
- **tzdata :** fournit la base de données de fuseaux horaires IANA sous Windows, de sorte que `export.timezone` accepte un nom tel que `Europe/London`.
- **mcp** et **anyio** : Exécutent le serveur du Model Context Protocol, qui permet à Sweepy de se connecter à un assistant intelligent.

Le déploiement inclut également le bundle de géographie et les fichiers de secteur en tant que données, et non en tant que paquets. `data/geo/` contient quatre fichiers pour 34 255 villes, 252 pays et les tables ZIP des États-Unis, et `data/sectors/` contient les 23 fichiers de secteur. Le déploiement représente près de 6 Mo de géographie et environ 3,2 Mo pour `cities.csv` seul. Les tables postales pour d'autres pays sont optionnelles. Construisez-en une avec `python tools/fetch_geo_data.py --postal <CC>`, qui écrit `data/geo/postal/<CC>.csv` en dehors de git.

:::caution[Python 3.13]
Si vous utilisez **Python 3.13**, installez d’abord les [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) et sélectionnez le profil de travail **“Développement desktop avec C++”**. Python 3.13 est assez récent pour que certains paquets, comme `pymupdf`, nécessitent la compilation à partir du code source et ces outils. Omettez cette étape pour Python 3.12 ou des versions antérieures.

Les tests automatisés de Sweepy couvrent les versions Python 3.10 à 3.12 ; ces versions représentent la solution la plus stable.
:::

Installez tous les paquets à l'aide d'une seule commande :

```powershell title="Terminal"
pip install -e .
```

Cette commande installe toutes les dépendances et enregistre une commande de type `sweepy` dans votre dossier Python Scripts. Réouvrez votre terminal pour que PATH prenne en compte le nouveau dossier. À partir de là, exécutez `sweepy --run` au lieu de `python swee.py --run`. Vous pouvez exécuter l’une ou l’autre commande depuis votre dossier `sweepy`.

Le texte s’affiche au fur et à mesure que Python télécharge et installe chaque paquet. Lorsque le curseur réapparaît, l’installation est terminée.

:::tip
Avez-vous reçu une erreur “Commande non trouvée” pour `pip` ? Essayez plutôt `pip3 install -e .`. Sur certains systèmes, Python 3 utilise `pip3` comme nom de commande.
:::

## Vérifiez votre installation

Exécutez ce contrôle rapide pour confirmer que tout a été installé correctement.

```powershell title="Terminal"
sweepy --version
```

Si votre shell ne trouve pas `sweepy`, réouvrez le terminal ou essayez plutôt `python swee.py --version`. Vous verrez un message d’information.

```text title="Sortie du terminal"
Sweepy v4.0.0
Python 3.13.5 | pymupdf 1.28.2 | reportlab 5.0.1
Ready to sweep.
```

Si ce message s’affiche, Sweepy est prêt à être utilisé. Les nombres affichés peuvent varier selon votre machine ; Sweepy affiche la version actuelle depuis son fichier `VERSION` et `pip` installe les paquets adaptés à votre version de Python.

La deuxième ligne indique les versions de `pymupdf` et `reportlab`.

Ensuite, **[configurez votre profil de recherche d'emploi personnalisé](https://pvega62.github.io/software/fr/docs/sweepy/setup.md).**
