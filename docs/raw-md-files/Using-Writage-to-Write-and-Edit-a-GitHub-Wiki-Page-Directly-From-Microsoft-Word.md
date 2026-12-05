---
title: Microsoft Word to GitHub wiki workflow with Writage
slug: word-github-wiki-writage
sidebar_position: 9
id: word-github-wiki-writage
description: A step-by-step guide to writing, editing, and publishing GitHub wiki pages directly from Microsoft Word using Writage and GitHub Desktop.
---

## Introduction

This guide explains how to write and edit GitHub wiki pages in Microsoft Word with the Writage add-in. Use this workflow when you prefer Word's editing tools and want GitHub to track every revision of a page.

Writage adds Markdown support to Microsoft Word. You can open, edit, and save Markdown files inside Word. Each Markdown file you push to the wiki repository becomes a page on the wiki, and the filename sets the page name.

## Prerequisites

- [The Writage add-in for Microsoft Word](https://www.writage.com/)

  :::note
  Writage includes a 14-day free trial. After that, you must buy a license.
  :::

- [Microsoft Word desktop app version 2010 or later](https://www.microsoft.com/en-us/microsoft-365/download-office)
- [GitHub Desktop](https://desktop.github.com/download/)
- A GitHub repository with an initialized wiki

## Instructions

:::note
The steps use Windows shortcuts. On macOS, press **Cmd** where the steps say **Ctrl**.
:::

### Setting up Writage

1. Run the Writage installer and follow the prompts.

   <div className="doc-img-container" style={{maxWidth: '420px'}}>

   [![Writage installer with the default installation options](./media/03702a00abd3b4f99eac060250660755.png)](./media/03702a00abd3b4f99eac060250660755.png "Click to view full resolution")

   </div>

2. Open Microsoft Word and confirm the **Writage** tab appears on the ribbon.

### Writage in Microsoft Word

Once you install the add-in, Word treats Markdown files like any other document. You can open an existing Markdown file, or create a new one.

1. Select **File** > **Save As**.
2. Select **Markdown** in the file format list.
3. Name the file after the wiki page you want to create.

<div className="doc-img-container" style={{maxWidth: '100%'}}>

[![Writage tab on the Word ribbon with Markdown styles](./media/a4801fe46abc5fe89b6e2fde34fae4ff.png)](./media/a4801fe46abc5fe89b6e2fde34fae4ff.png "Click to view full resolution")

</div>

### Cloning a GitHub wiki to GitHub Desktop

GitHub Desktop doesn't clone wikis with the repository. Clone the wiki yourself.

1. Open the wiki in your browser, then copy the address from the **Clone this wiki locally** section.

   <div className="doc-img-container" style={{maxWidth: '720px'}}>

   [![GitHub wiki page with the wiki clone address](./media/image-1.png)](./media/image-1.png "Click to view full resolution")

   </div>

2. In GitHub Desktop, press **Ctrl**+**Shift**+**O** to open the **Clone a repository** dialog.
3. Paste the wiki address, then select **Clone**.

   <div className="doc-img-container" style={{maxWidth: '480px'}}>

   [![GitHub Desktop Clone a repository dialog with the address field](./media/d122bfeed3d1e921e4c42291d537a828.png)](./media/d122bfeed3d1e921e4c42291d537a828.png "Click to view full resolution")

   </div>

### Pushing a Markdown document to a GitHub wiki

Push the file to the wiki repository. You skip GitHub's web editor, so you never copy and reformat the page.

1. Save the Markdown file into the local folder where you cloned the wiki repository.
2. Open GitHub Desktop and select the wiki repository.
3. Enter a concise commit summary, then select **Commit to main**. If the wiki uses a different default branch, the button shows that branch name.

   :::note
   Write a summary that explains the change, so others don't need to open the file.
   :::

   <div className="doc-img-container" style={{maxWidth: '240px'}}>

   [![GitHub Desktop commit summary field and commit button](./media/caffdbb3233d43fbc83f51e5f63d99c9.png)](./media/caffdbb3233d43fbc83f51e5f63d99c9.png "Click to view full resolution")

   </div>

4. Press **Ctrl**+**P**, or select **Push origin**, to push the changes.
5. Open the wiki in your browser to verify the new page.

Repeat these steps for each new document or each edit to an existing page.

### Converting a Markdown document into a PDF file

1. Open the Markdown document in Word.
2. Select **File** > **Save As**.
3. Select **PDF** in the file format list.
4. Choose a destination folder, then select **Save**.
