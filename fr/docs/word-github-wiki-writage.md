# Workflow de Microsoft Word vers un wiki GitHub avec Writage

> Un guide pas à pas pour rédiger, éditer et publier des pages wiki GitHub directement depuis Microsoft Word avec Writage et GitHub Desktop.

## Introduction

Ce guide explique comment rédiger et éditer des pages wiki GitHub dans Microsoft Word à l'aide du complément Writage. Utilisez ce workflow si vous préférez les outils d'édition de Word et souhaitez que GitHub suive chaque révision d'une page.

Writage ajoute la prise en charge de Markdown à Microsoft Word. Vous pouvez ouvrir, éditer et enregistrer des fichiers Markdown dans Word. Chaque fichier Markdown poussé vers le dépôt wiki devient une page du wiki, et le nom du fichier définit le nom de la page.

## Étape 1 : Configurer le projet

- [Le complément Writage pour Microsoft Word](https://www.writage.com/)

  :::note
  Writage comprend un essai gratuit de 14 jours. Passé ce délai, vous devez acheter une licence.
  :::

- [Microsoft Word pour ordinateur de bureau, version 2010 ou ultérieure](https://www.microsoft.com/en-us/microsoft-365/download-office)
- [GitHub Desktop](https://desktop.github.com/download/)
- Un dépôt GitHub avec un wiki initialisé

## Instructions

:::note
Les étapes utilisent les raccourcis Windows. Sur macOS, appuyez sur **Cmd** là où les étapes indiquent **Ctrl**.
:::

### Configuration de Writage

1. Lancez le programme d'installation de Writage et suivez les invites.

   [![Programme d'installation de Writage avec les options par défaut](./media/03702a00abd3b4f99eac060250660755.png)](./media/03702a00abd3b4f99eac060250660755.png "Cliquez pour voir en pleine résolution")

2. Ouvrez Microsoft Word et vérifiez que l'onglet **Writage** apparaît dans le ruban.

### Writage dans Microsoft Word

Une fois le complément installé, Word traite les fichiers Markdown comme n'importe quel autre document. Vous pouvez ouvrir un fichier Markdown existant ou en créer un nouveau.

1. Sélectionnez **Fichier** > **Enregistrer sous**.
2. Sélectionnez **Markdown** dans la liste des formats de fichier.
3. Nommez le fichier d'après la page wiki à créer.

[![Onglet Writage dans le ruban Word avec les styles Markdown](./media/a4801fe46abc5fe89b6e2fde34fae4ff.png)](./media/a4801fe46abc5fe89b6e2fde34fae4ff.png "Cliquez pour voir en pleine résolution")

### Cloner un wiki GitHub dans GitHub Desktop

GitHub Desktop ne clone pas les wikis avec le dépôt. Clonez le wiki vous-même.

1. Ouvrez le wiki dans votre navigateur, puis copiez l'adresse de la section **Cloner ce wiki localement**.

   [![Page wiki GitHub avec l'adresse de clonage du wiki](./media/image-1.png)](./media/image-1.png "Cliquez pour voir en pleine résolution")

2. Dans GitHub Desktop, appuyez sur **Ctrl**+**Maj**+**O** pour ouvrir la boîte de dialogue **Clone a repository**.
3. Collez l'adresse du wiki, puis sélectionnez **Clone**.

   [![Boîte de dialogue Clone a repository de GitHub Desktop avec le champ d'adresse](./media/d122bfeed3d1e921e4c42291d537a828.png)](./media/d122bfeed3d1e921e4c42291d537a828.png "Cliquez pour voir en pleine résolution")

### Pousser un document Markdown vers un wiki GitHub

Poussez le fichier vers le dépôt wiki. Vous évitez ainsi l'éditeur web de GitHub et ne recopiez ni ne reformatez la page.

1. Enregistrez le fichier Markdown dans le dossier local où vous avez cloné le dépôt wiki.
2. Ouvrez GitHub Desktop et sélectionnez le dépôt wiki.
3. Saisissez un résumé de commit concis, puis sélectionnez **Commit to main**. Si le wiki utilise une autre branche par défaut, le bouton affiche le nom de cette branche.

   :::note
   Rédigez un résumé qui explique la modification, pour que les autres n'aient pas besoin d'ouvrir le fichier.
   :::

   [![Champ de résumé de commit et bouton de validation dans GitHub Desktop](./media/caffdbb3233d43fbc83f51e5f63d99c9.png)](./media/caffdbb3233d43fbc83f51e5f63d99c9.png "Cliquez pour voir en pleine résolution")

4. Appuyez sur **Ctrl**+**P**, ou sélectionnez **Push origin**, pour pousser les modifications.
5. Ouvrez le wiki dans votre navigateur pour vérifier la nouvelle page.

Répétez ces étapes pour chaque nouveau document ou chaque modification d'une page existante.

### Conversion d'un document Markdown en fichier PDF

1. Ouvrez le document Markdown dans Word.
2. Sélectionnez **Fichier** > **Enregistrer sous**.
3. Sélectionnez **PDF** dans la liste des formats de fichier.
4. Choisissez un dossier de destination, puis sélectionnez **Enregistrer**.
