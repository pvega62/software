# Writageを使用したMicrosoft WordからGitHub Wikiへのワークフロー

> WritageとGitHub Desktopを使用して、Microsoft Wordから直接GitHub Wikiページを作成、編集、公開するためのステップバイステップガイド。

## はじめに

このガイドでは、Writageアドインを使用してMicrosoft WordでGitHub Wikiページを作成・編集する方法を説明します。Wordの編集機能を好み、GitHubでページの変更履歴を管理したい場合にこのワークフローを使用してください。

WritageはMicrosoft WordにMarkdownサポートを追加します。Word内でMarkdownファイルを開き、編集し、保存できます。WikiリポジトリにプッシュしたMarkdownファイルはそれぞれWikiのページになり、ファイル名がページ名になります。

## 前提条件

- [Microsoft Word用Writageアドイン](https://www.writage.com/)

  :::note
Writageには14日間の無料トライアルが含まれます。その後、ライセンスを購入する必要があります。
  :::

- [Microsoft Wordデスクトップアプリバージョン2010以降](https://www.microsoft.com/en-us/microsoft-365/download-office)
- [GitHub Desktop](https://desktop.github.com/download/)
- 初期化済みのWikiを備えたGitHubリポジトリ

## 手順

:::note
手順はWindowsのショートカットを使用します。macOSでは、**Ctrl**と記載された箇所で**Cmd**を押します。
:::

### Writageのセットアップ

1. Writageインストーラーを実行し、画面の指示に従います。

   [![既定のインストールオプションが表示されたWritageインストーラー](./media/03702a00abd3b4f99eac060250660755.png)](./media/03702a00abd3b4f99eac060250660755.png "クリックして高解像度で表示")

2. Microsoft Wordを開き、リボンに **[Writage]** タブが表示されることを確認します。

### Microsoft WordでのWritageの利用

アドインをインストールすると、WordはMarkdownファイルを他の文書と同じように扱います。既存のMarkdownファイルを開くことも、新規に作成することもできます。

1. **[ファイル]** > **[名前を付けて保存]** を選択します。
2. ファイル形式の一覧で **[Markdown]** を選択します。
3. 作成するWikiページの名前に合わせてファイル名を付けます。

[![Markdownスタイルが表示されたWordリボンのWritageタブ](./media/a4801fe46abc5fe89b6e2fde34fae4ff.png)](./media/a4801fe46abc5fe89b6e2fde34fae4ff.png "クリックして高解像度で表示")

### GitHub WikiをGitHub Desktopにクローンする

GitHub Desktopはリポジトリと一緒にWikiをクローンしません。Wikiを別途クローンします。

1. ブラウザでそのWikiを開き、**「このWikiをローカルにクローンする」**というセクションからアドレスをコピーしてください。

   [![Wikiのクローンアドレスが表示されたGitHub Wikiページ](./media/image-1.png)](./media/image-1.png "クリックして高解像度で表示")

2. GitHub Desktopで **Ctrl**+**Shift**+**O** を押し、**[Clone a repository]** ダイアログを開きます。
3. Wikiのアドレスを貼り付け、**[Clone]** を選択します。

   [![アドレス入力欄が表示されたGitHub Desktopのクローンダイアログ](./media/d122bfeed3d1e921e4c42291d537a828.png)](./media/d122bfeed3d1e921e4c42291d537a828.png "クリックして高解像度で表示")

### Markdown文書をGitHub Wikiにプッシュする

ファイルをWikiリポジトリにプッシュします。GitHubのWebエディターを使わずに済むため、ページをコピーして整形し直す必要はありません。

1. WikiリポジトリをクローンしたローカルフォルダーにMarkdownファイルを保存します。
2. GitHub Desktopを開き、Wikiリポジトリを選択します。
3. 簡潔なコミットサマリーを入力し、**[Commit to main]** を選択します。Wikiが別の既定ブランチを使用している場合は、そのブランチ名がボタンに表示されます。

   :::note
   変更内容が伝わるサマリーを書いてください。他の共同作業者がファイルを開かなくても内容を理解できます。
   :::

   [![コミットサマリー欄とコミットボタンが表示されたGitHub Desktop](./media/caffdbb3233d43fbc83f51e5f63d99c9.png)](./media/caffdbb3233d43fbc83f51e5f63d99c9.png "クリックして高解像度で表示")

4. **Ctrl**+**P** を押すか、**[Push origin]** を選択して変更をプッシュします。
5. ブラウザーでWikiを開き、新しいページを確認します。

新しい文書を作成するたび、または既存のページを編集するたびに、これらの手順を繰り返します。

### Markdown文書をPDFファイルに変換する

1. WordでMarkdown文書を開きます。
2. **[ファイル]** > **[名前を付けて保存]** を選択します。
3. ファイル形式の一覧で **[PDF]** を選択します。
4. 保存先フォルダーを選択し、**[保存]** を選択します。
