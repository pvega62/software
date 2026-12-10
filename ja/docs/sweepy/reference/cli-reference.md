# コマンドラインリファレンス

> Sweepyのすべてのコマンドやフラグ、5段階のスウィープパイプライン、ドキュメント変換処理、デバッグ出力、スケジュールされた実行内容を確認できます。

Sweepyは`sweepy`という1つのコマンドでインストールできます。このコマンドを入力して**Enter**キーを押します。コマンドにデフォルト設定以上のオプションが必要な場合はフラグを追加してください。すべてのプロファイル、スウィープ処理、レポートはここから開始されます。

```powershell title="ターミナル"
sweepy
```

Alexは毎朝`--run`を実行し、実行結果がおかしそうなときには`--logs`を使います。

:::note
すべてのコマンドは`sweepy`フォルダ内から実行してください。前回の操作以降にターミナルを閉じた場合は、ターミナルを再起動してから`cd sweepy`を実行してください。
:::

### ボードの発見

ATSでテナント名簿を公開しているものは存在しないため、これらのフラグは、アーカイブされた掲示板のURL、urlscan.io、および以前の調査ですでに確認済みのすべてのテナントといった、現存する証拠をもとに掲示板リストを拡充する。

| 旗 | 機能 |
|:-----|:-------------|
| `--discover-boards` | 入居希望者を調査し、審査を通過した者をプラットフォームの「発見済みリスト」に追加する。 |
| `--discover-boards --deep` | 「Wayback CDX」のペース調整されたウォーク機能を追加した。これは、数ヶ月にわたるスナップショットからアーカイブされた掲示板のURLを読み込むものだ。 |
| `--limit <n>` | 1回のディスカバリー実行で対象とする雇用主名の数を制限する。 |
| `--platforms <names>` | 実行を、次のような指定されたプラットフォームに制限する。`--platforms lever,greenhouse`. |
| `--recheck-boards` | 7日間のデッドレジストリを無視するため、デッドと記録されたボードは、このスウィープで再度プローブされる。 |

### 検索API

| 旗 | 機能 |
|:-----|:-------------|
| `--forget-search-key` | オペレーティングシステムのシークレットストアから検索用認証情報を削除し、終了する。 |

## コマンドリファレンス

フラグを指定しないで`sweepy`を実行するとランチパッドが開きます。以下の表は各フラグが実行する処理を分類しています。

:::tip[コマンドの形式]
`sweepy`フォルダ内で`pip install -e .`を実行してください。このコマンドは自動的に必要な情報を表示します。もしシェルで`sweepy`が見つからない場合は、ターミナルを再起動するか`python swee.py`を代わりに実行してください。
:::

### スウィープ処理とプロファイル

| フラグ | 機能 |
|:-----|:-------------|
| `--run` | 最後に保存したプロファイルでスウィープ処理を実行する。 |
| `--profile <path>` | YAML プロファイルからスウィープ処理を実行します。|
| `--setup` | 検索やプロファイル設定のための検索ラウンチパッドを開きます。|
| `--non-interactive` | プロンプトではなくフラグに基づいてプロファイルを作成または更新します。`--setup` と組み合わせて使用してください。|

### 一回限りのオーバーライド設定

| フラグ | 機能 |
|:-----|:-------------|
| `--no-dedupe` | 同じボード内の重複する投稿を一回のスウィープ処理で区別します。|
| `--include-seen` | 以前のスウィープ処理で報告された投稿も含めて表示します。|
| `--include-dead` | 過去1日間で死亡が確認された投稿を再確認します。 |
| `--no-backfill` | 投稿テキストが存在しない状態で届いたトップロールについては、投稿テキストの取得をスキップします。 |
| `--reset-history` | プロファイルに既に報告された投稿を忘れます。|

### キー付きサービス

| フラグ | 機能 |
|:-----|:-------------|
| `--check-keys` | 環境変数が設定されているキー付きサービスを出力します。 |
| `--live` | `--check-keys`と共に、各準備完了済みサービスに対して3件の実データ行を要求する。|

### ドキュメント関連

| フラグ | 機能 |
|:-----|:-------------|
| `--docx <path>` | DOCX ファイルを PDF に変換した後、終了します。|
| `--convert <path>` | サポートされているドキュメントをソースファイルと共に PDF に変換した後、終了します。|

### 求人サイト

| フラグ | 機能 |
|:-----|:-------------|
| `--list-engines` | すべての求人サイトを一覧表示し、それぞれが読み取る求人情報源やインストール状況を示す。 |
| `--install-engines [names]` | オプションで指定した求人サイトのデータをダウンロードする。 |
| `--allow-engine-conflicts` | 既にインストールされている求人サイトと競合するデータがある場合はそのサイトのインストールを中止し、`--install-engines`と組み合わせて処理する。 |

### アップデートとバージョン管理

| フラグ | 機能 |
|:-----|:-------------|
| `--update` | 最新のSweepyコードを取得し、依存関係を再インストールする。 |
| `--check-update` | 新しいSweepyバージョンが存在するかどうかを確認する。 |
| `--version` | 求人サイトのバージョン情報およびその依存関係を表示する。 |

### ロギング

| フラグ | 機能 |
|:-----|:-------------|
| `--debug` | `logs/` の下でデバッグログの記録を有効にする。|
| `--log-dir <dir>` | デバッグログフォルダーの場所を変更する。|
| `--logs` | 最新のデバッグログエントリを表示する。|
| `-q`,`--quiet` | ステージヘッダーと終了ブロックのみを表示する。以下と同じである。`log.console: quiet`. |
| `--verbose-sources` | ソース、ボード、URLごとに1行ずつ出力する。以下と同じである。`log.console: verbose`. |

### ヘッドレス設定値

これらのフラグは、`--setup --non-interactive`を追加するときにプロファイルを埋めます。新しいプロファイルには`--name`、`--titles`または`--sector`、`--location`、および`--resume`が必要です。既存の`--profile`は、それらのいずれかを提供できます。

| フラグ | 機能 |
|:-----|:-------------|
| `--sources <names>` | これらのエンジンを有効にする（カンマで区切る）。|
| `--jobspy-sites <sites>` | JobSpyボードをカンマ区切りで設定します。 |
| `--hirehunt-sources <sources>` | HireHunt のソースを設定する（カンマで区切る）。|
| `--jobdrop-sites <sites>` | JobDrop のボードを設定する（カンマで区切る）。|
| `--openroles-companies <slugs>` | OpenRoles の会社名を設定する（カンマで区切る）。|
| `--timeout <seconds>` | 各ソースのタイムアウトを設定します。|
| `--cache-ttl <seconds>` | ディスカバリーキャッシュの有効期間を設定します。|
| `--no-cache` | ディスカバリーキャッシュを無効にします。|
| `--history-days <days>` | 报告された投稿が再び表示されるまでの日数を設定します。|
| `--no-history` | 実行ごとにすべての投稿を報告します。|
| `--job-tracking` / `--no-job-tracking` | CSVジョブ追跡用の列をオン/オフに切り替えます。|
| `--name <name>` | プロフィールの名前を設定します。|
| `--titles <titles>` | 目標となるタイトルをカンマで区切って設定します。|
| `--sector <codes>` | セクターコードをカンマ区切りで設定するか、カタログ全体に対して`all`を設定します。 |
| `--location <location>` | 目標となる場所を設定します。|
| `--locations <places>` | 複数の場所をカンマ区切りで保持する。フィルタリングにおいては`--location`を上書きする。 |
| `--zip <code>` | 半径検索の郵便番号を設定します。チェックアウトには米国テーブルが含まれます。`tools/fetch_geo_data.py`上の`--postal <CC>`で別の国を作成してください。 |
| `--radius <distance>` | `--zip`または`--location`の周囲半径を設定します。米国ではマイル、その他の地域ではキロメートルです。 |
| `--radius-unit {mi,km}` | `--radius`の単位を設定します。 |
| `--nationwide` / `--no-nationwide` | 場所フィルターを無視し、すべての投稿を保持します。 |
| `--resume <path>` | レザーブレットのパスを設定します。|
| `--portfolio <value>` | スウェープ処理で使用するポートフォリオを追加します。URL、ローカルのPDFファイル、Markdownファイル、またはテキストファイルを指定できます。複数のソースに対してはこの処理を繰り返し、値の前に`TRACK=`を付けて特定のレザーブレットトラックに関連付けます。|
| `--portfolio-track <track>` | `TRACK=`プレフィックスがない`--portfolio`値の履歴トラックを設定します。 |

Sweepyは`--logs`、`--version`、`--update`、`--check-update`、`--check-keys`、`--list-engines`、`--install-engines`を先に処理し、その後ドキュメントを変換します。`--setup`が続き、最後にスイープが実行されます。コマンドごとに1つのジョブを実行してください。

## 最後に`--run`を使用してプロファイルを実行してください。

プロファイルを1回保存したら、1つの短いコマンドでスウィープ処理を実行します。Sweepyは最後に保存したプロファイルを`profiles/.last_profile`に保存し、それを再利用します。

```powershell title="ターミナル"
sweepy --run
```

コマンドは以下の順序でプロファイルを検索します：

1. `profiles/.last_profile`内のパス
2. `profiles/`内の最新のプロファイル
3. `profiles/custom_profile.yaml`、`profiles/paralegal_nyc.yaml`、`config.sample.yaml`の順

これらのいずれも存在しない場合、Sweepyはエラーを報告し、`--setup`を参照するように指示します。

## `--setup`を使用してプロファイルを作成してください。

ウィザードが検索ランチパッドを開き、YAMLプロファイルを自動的に作成します。

```powershell title="ターミナル"
sweepy --setup
```

| ランチパッドのタイル | 機能 |
|:---------------|:-------------|
| スウィープの開始 | 開いたプロファイルを使用してスウィープ処理を実行します。ステータスラインには警告が表示されますが、プロファイルを開くまで続きます。 |
| プロファイルの読み込み | 次回のスウィープ処理で使用する保存済みプロファイルを選択できます。|
| スウィーピーのツールボックス | 下記にリストされているツールボックスの項目を開きます。|
| プロファイルの作成 | 平易な英語で質問をし、新しいプロファイルを保存します。|
| スウィープ設定 | キーワードの重み、カードの制限、レポートのスタイル、履歴の表示方法、およびCSV内のジョブ追跡用の列を変更できます。|
| スウィーピーの終了 | 変更内容を保存し、シェルに戻ります。|

**Sweepyのツールボックス**には10件の項目が含まれています：

| ツールボックスの項目 | 各機能の詳細|
|:--------------|:-------------|
| 既存プロファイルの編集 | `profiles/`からプロファイルを読み込み、ジョブ追跡用の列の表示/非表示を含めて編集できます。|
| ジョブエンジンの管理 | エンジンのオン/オフの切り替えや設定の編集ができます。|
| ジョブエンジンのダウンロード | 確認後にオプションのエンジンをインストールできます。|
| アグリゲーターの追加/編集 | フィードの表示/非表示の切り替えやカスタムアグリゲーターの管理ができます。|
| デバッグログの表示/非表示 | プロファイル内の`debug`の値を切り替えます。|
| ヘルプを表示 | ウィザードの使用方法に関するガイダンスを表示します。|
| 最新のログを表示 | 最新のデバッグログを表示します。|
| ドキュメントをPDFに変換（ボーナス機能） | DOCX、DOC、TXT、MD、またはPDFファイルをPDFに変換し、ツールボックスに戻します。|
| Sweepyを更新 | 最新のコードを取得し、依存関係を再インストールします。|
| 終了 | ツールボックスからウィザードを閉じます。|

いつでもウィザードを再実行して新しいプロファイルを作成したり、既存のプロファイルを編集したりできます。古いプロファイルは削除されません。[Sweepyの設定](https://pvega62.github.io/software/ja/docs/sweepy/setup.md)ページでは各手順が説明されています。

### ドキュメントをPDFに変換（ボーナス機能）

**Sweepyのツールボックス**はプロファイルがなくてもドキュメントを変換できます。「ドキュメントをPDFに変換（ボーナス）」を選択し、Sweepyにファイルパスを指定してください。

| 入力 | Sweepyが実行する処理内容です。|
|:------|:-----------------|
| `.docx` | python-docxおよびreportlabを使用してテキストを再構築し、必要に応じてMicrosoft Wordを使用します。|
| `.doc` | Microsoft Wordを通じてテキストをレンダリングします。これには`docx2pdf`パッケージが必要です。|
| `.txt`, `.md` |見出しや箇条書きを含めてテキストをレンダリングします。|
| `.pdf` | ファイルを通過させたり、指定した出力パスにコピーしたりします。 |

誤ったパスが指定された場合、Sweepyは警告を表示してプロンプトを再開します。入力ミスがあるとウィザード画面に戻ります。

### 直接プロフィールにジャンプする

`--profile` を追加すると、ランチパッドを使わずにプロフィールを開いて編集できます。

```powershell title="ターミナル"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

ウィザードはそのファイルの現在の設定値をレビュー画面に表示します。

### プロンプトなしでプロフィールを作成する

すべてのマシンで同じ設定が必要な場合は、スクリプトを使用してプロフィールを作成します。`--setup --non-interactive` を追加し、各設定値をフラグとして渡します。

```powershell title="ターミナル"
sweepy --setup --non-interactive `
  --name "Alex Rivera" `
  --titles "Paralegal,Legal Assistant" `
  --location "New York, NY" `
  --resume C:\Users\Alex\sweepy\Alex_Rivera_Resume.pdf `
  --sources jobspy,openroles `
  --openroles-companies figma,stripe,notion `
  --timeout 120 --no-cache
```

Sweepyはファイルを書き込む前に有効化された各エンジンを確認します。OpenRolesの企業スラッグなどの欠落値がある場合、`Error:`を出力し、コード`1`で終了します。

`--profile`がない場合、Sweepyはお客様の名前と最初の役職からファイル名を作成するため、Alexのプロフィールは`profiles/alex_rivera_paralegal.yaml`に保存されます。既存のファイルを更新するには代わりに`--profile <path>`を追加してください。

### 別の国のプロフィールを作成する

米国外で検索するには、セクター、国、半径、タイムゾーンがあれば十分です：

```powershell title="ターミナル"
sweepy --setup --non-interactive `
  --name "London Sales" `
  --sector 41 `
  --location "London, UK" `
  --radius 40 --radius-unit km `
  --sources jobspy,ats,keyed_api `
  --profile profiles/london.yaml
```

`--sector`がタイトルリストを埋め、国ゲートは場所から`GB`を読み取り、`--radius-unit km`がキロメートルを設定します。[ロケールに関する注意事項](https://pvega62.github.io/software/ja/docs/sweepy/locale-caveats.md)ページには、海外プロフィールに依然として必要な設定が一覧表示されており、[セクター](https://pvega62.github.io/software/ja/docs/sweepy/reference/sectors.md)では各コードが何をカバーするかが説明されています。

## `--check-keys`を使用してキーを確認してください

Adzuna、Jooble、USAJobs、Findworkは環境変数から自身のキーを読み取ります。それぞれの状態を出力してください：

```powershell title="ターミナル"
sweepy --check-keys
```

`--live`を追加し、各準備完了済みサービスに対して実際の行を3件要求してください：

```powershell title="ターミナル"
sweepy --check-keys --live
```

`--live`はキーがライブAPIで動作することを検証します。準備完了済みサービスごとに1回のリクエストを消費し、キーを持たないプロバイダーはコマンド失敗ではなくスキップとして報告されます。[ソースとプラットフォーム](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md#keyed-aggregators)に変数が一覧表示されています。

## Sweepyのアップデート

最新のコードを取得し、依存関係を再インストールします。

```powershell title="ターミナル"
sweepy --update
```

Sweepyは遠隔リポジトリから`origin`を取得し、現在のブランチをファストフォワードして`python -m pip install -r requirements.txt`を実行します。追跡中のファイルに未コミットの変更がある場合は実行を拒否するため、ローカルでの編集内容は破棄されません。アップデートがあるかどうかを確認するには読み取り専用モードを使用してください。

```powershell title="ターミナル"
sweepy --check-update
```

**Sweepyのツールボックス**内の「**Sweepyを更新**」を実行すると、同じアップデートが行われます。

## エンジンの一覧とインストール

オプションのエンジンをダウンロードする：

```powershell title="ターミナル"
sweepy --list-engines
```

オプションのエンジンをダウンロードしてください：

```powershell title="ターミナル"
sweepy --install-engines all
```

`all`セットはJobSpyが競合するピンを保持している間、JobDropをスキップします。`--allow-engine-conflicts`を使用してJobDropを単独でインストールしてください：

```powershell title="ターミナル"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

エンジンをインストールすると無効な状態のまま残ります。プロファイル内で`sources.enabled`に追加するか、ヘッドレス設定中に`--sources`を渡してください。インストールに失敗すると、コマンドはコード`1`で終了します。[オプションのエンジン](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md#optional-engines)が各エンジンについて説明しています。

## `--profile`を使用してスイープを実行してください

都市または役職タイプごとに1つのプロファイルを保持し、その後`--profile`を目的のプロファイルに向けてください。残りはSweepyが処理します。

```powershell title="ターミナル"
sweepy --profile profiles/paralegal_nyc.yaml
```

自分のファイル名に置き換えてください。Sweepyに最後に保存したプロファイルを再利用させたい場合は`--run`を使用してください。

:::tip
各都市または役割タイプごとに1つのプロフィールを保存する。検索を切り替えるにはファイル名を変更する。
:::

## 1回の実行をオーバーライドする

`--run`および`--profile`は5つのオーバーライドを受け付けます。それぞれは該当するコマンドに適用され、プロファイルには影響しません。

```powershell title="ターミナル"
sweepy --run --no-dedupe
sweepy --run --include-seen
sweepy --run --include-dead
sweepy --run --no-backfill
sweepy --run --reset-history
```

- **`--no-dedupe`**は、2つのボードが同じ役職を投稿した場合でも、各ボードのリスティングをすべて保持します。
- **`--include-seen`**は、以前のスイープで既にカバー済みの投稿を報告します。スイープは新規投稿のみを報告し、`history.retention_days`はその期間をデフォルトで4日間に設定します。
- **`--include-dead`**は、過去1日間に死亡が確認された投稿を再確認します。
- **`--no-backfill`**は、本文なしで届いたトップ職種について、投稿テキストの取得をスキップします。
- **`--reset-history`**は保存済み履歴をクリアした後、スイープを実行します。履歴のみをクリアしてスイープなしで終了するには、単独で実行してください。

## スウィーピー（Sweepy）の実行中に何が起こるか

すべての実行は同じ5つのステージを同じ順序で進む。

| ステージ | 起こること |
|:------|:-------------|
| 1. プロファイル読み込み | あなたのYAMLファイルを読み取り、設定を確認します。また、国とロケールを解決し、その後セクタータイトルを計画します。 |
| 2. ディスカバリー | 有効化されたエンジンを実行し、投稿を収集します。国ゲートとエリアフィルターはすべての結果に適用されます。 |
| 3. 検証 | 無効なリンクや404エラーを除去する。検証できなかった投稿はそのまま処理を続ける。 |
| 4. スコアリング | 経歴書のPDFまたはDOCXファイルを解析し、求人内容との重複を確認した後、各職務に対して「応募ヒント」を作成する。 |
| 5. 生成 | 日付付きPDF、CSV、およびJSONファイル、さらにハンドオフリンクを作成します。ページ画像用にエクスポート形式に`png`を追加してください。 |

実行中、ターミナルには各ステージの進捗状況（`[1/5]`から`[5/5]`まで）が表示される。[初回のスウィーピー実行](https://pvega62.github.io/software/ja/docs/sweepy/first-sweep.md)では全出力が確認できる。

### ステージ2が決定する内容

ディスカバリーは、スコアリングが開始される前に4つのチェックを実行します：

1. **国ゲート**は、別の国名が記載された投稿を除外するため、ニューヨークのプロファイルは`Toronto, Canada (Remote)`の受信を停止します。
2. **エリアフィルター**は、あなたが設定した場所、半径、および州を保持します。郵便番号はその国のテーブルから拡張され、`radius_km`は郵便テーブルを持たない国の場所を一覧にする地名辞書を通じて拡張されます。
3. **ロケールプランナー**は、`max_locale_queries`の予算内で、プロファイルの国に対してローカルタイトルを差し替えます。
4. **シフトおよび資格フィルター**は、プロファイルが条件を設定した場合にのみ投稿を除外し、フィルターによってスイープが空になる場合は除外を解除します。

ログは各決定ごとに1行出力されるため、新しい市場での初回実行では読み取るのに1分かかります。

## DOCXファイルを`--docx`ファイルからPDFに変換する方法

`--docx`ファイルをWord形式に変換し、SweepyがそれをPDFに変換して保存した後、終了する。

```powershell title="ターミナル"
sweepy --docx path/to/resume.docx
```

その後、SweepyはPDFの保存先をユーザーに尋ねる。

```text title="ターミナル出力"
Where should the PDF go? (leave blank to save next to the DOCX):
```

空の答えを入力して**Enter**キーを押すと、PDFファイルがDOCXの横に同じ名前で保存されます。別の場所に保存したい場合は、完全なパスを入力してください。いずれの場合も、Sweepyは`PDF saved:`と最終的な保存先を表示します。

:::note
SweepyはまずDOCXのテキストからPDFを再生成します。マシンにMicrosoft Wordがインストールされている場合は、より見た目が一致するように`docx2pdf`を使用します。
:::

## `--convert`を含むすべてのドキュメントを変換します \{#convert-any-document-with---convert\}

`--convert`はプロンプトなしで実行され、PDFファイルを元のファイルの横に保存します。`.docx`、`.doc`、`.txt`、`.md`、`.pdf`のいずれかのファイルを指定してください。

```powershell title="ターミナル"
sweepy --convert path/to/resume.docx
```

```text title="ターミナル出力"
PDF saved: C:\Users\Alex\sweepy\resume.pdf
```

出力はソース名を保持し拡張子を入れ替えるため、`notes.md`は同じフォルダ内で`notes.pdf`になります。`.pdf`のソースはすでにその場所に存在するため、Sweepyは`This file is already a PDF:`を報告しファイルはそのまま残します。

| 入力 | Sweepyが実行する処理内容です。|
|:------|:-----------------|
| `.docx` | python-docxおよびreportlabを使用してテキストを再構築し、必要に応じてMicrosoft Wordを使用します。|
| `.doc` | Microsoft Wordを通じてテキストをレンダリングします。これには`docx2pdf`パッケージが必要です。|
| `.txt`, `.md` |見出しや箇条書きを含めてテキストをレンダリングします。|
| `.pdf` | ファイルをそのままにして、そのパスを報告する。 |

存在しないファイルまたはサポートされていないファイルは`Error:`を出力し、コード`1`で終了します。これにより、このコマンドはスクリプトやスケジュールジョブ内でも安全に使用できます。

PDFファイルが準備できたら、プロフィール内の`resume.path`をそのファイルに向けて設定し、[初回スウィープ](https://pvega62.github.io/software/ja/docs/sweepy/first-sweep.md)コマンドを実行してください。

## バージョンを確認するには`--version`を使用してください。

エンジンおよびそのライブラリがインストールされていることを確認するには、このコマンドを使用してください。

```powershell title="ターミナル"
sweepy --version
```

```text title="ターミナル出力"
Sweepy v4.0.0
Python 3.13.5 | pymupdf 1.28.2 | reportlab 5.0.1
Ready to sweep.
```

もし`pymupdf`または`reportlab`の出力が`MISSING`であれば、依存関係を再インストールしてください。[インストール方法](https://pvega62.github.io/software/ja/docs/sweepy/installation.md)にその手順が記載されています。

## デバッグログの有効化

デバッグログにはエンジンの動作内容がステップごとに記録されます。フラグ、プロファイル設定、または環境変数を使ってデバッグログを有効にできます。

| 方法 | 設定場所 | 有効期間 |
|:-------|:-----------------|:------------------|
| `--debug`フラグ | ターミナルコマンドに追加 | その実行回限り有効です。 |
| `debug: true` | YAMLプロファイルに追加 | フラグを削除するまで毎回実行時に有効です。 |
| `SWEEPY_DEBUG=1` | 環境変数として設定 | ターミナルを閉じるまで毎回実行時に有効です。 |

任意の処理にこのフラグを適用してください。

```powershell title="ターミナル"
sweepy --debug --profile profiles/paralegal_nyc.yaml
```

またはプロファイル内でデバッグログを常に有効にすることもできます。

```yaml title="profiles/paralegal_nyc.yaml"
# Write a rotating debug log under logs/ on every run.
debug: true
```

あるいは環境変数を設定する方法もあります。

```powershell title="ターミナル"
$env:SWEEPY_DEBUG = "1"
sweepy --profile profiles/paralegal_nyc.yaml
```

macOSやLinuxでは、最初の行を`export SWEEPY_DEBUG=1`に置き換えてください。

Sweepyはログをアプリケーションフォルダ内の`logs/`に書き込みます。別の場所に送信するには`--log-dir`を使用してください。

```powershell title="ターミナル"
sweepy --debug --log-dir C:\Users\Alex\sweepy-logs --profile profiles/paralegal_nyc.yaml
```

ファイルを開かずに最新のエントリを読むには、以下のコマンドを実行してください：

```powershell title="ターミナル"
sweepy --logs
```

:::note
`--logs`コマンドは、デバッグログが存在するまで`No debug logs found. Run Sweepy with --debug to enable logging.`を出力します。
:::

## 日次実行のスケジュール設定 \{#schedule-daily-runs\}

採用チームは週中を通じて新しい求人情報を公開します。毎朝同じコマンドを実行すると、これらの情報を早期に把握できます。

```powershell title="ターミナル"
sweepy --profile profiles/paralegal_nyc.yaml
```

実行時に新しい投稿が見つかると、Sweepyはレポートファイルを作成します。Sweepyはプロフィール、日付、時刻を各レポートファイル名に含めます。例は`paralegal_nyc_2026-10-08-081500.pdf`および`paralegal_nyc_2026-10-08-081500.csv`です。MCPを通じて実行されるスイープでは、`paralegal_nyc_mcp_2026-10-08-081500.pdf`のように名前に`mcp`が追加されるため、2つのパスを区別できます。

日付と時刻は`export.timezone`内の時計から取得され、デフォルトは`local`です。別のタイムゾーンでファイルにスタンプを付けるには、`UTC`、`America/New_York`のようなIANA形式の名前、または`-05:00`のようなオフセットに設定してください。このスタンプにより、1回の実行が別の実行を上書きするのを防ぎ、`results`に検索履歴全体が保持されます。

Sweepyは新しい求人情報のみをレポートし、デフォルトでは各求人情報を4日間記憶します。新しい情報が見つからない場合、`No new postings since your last sweep`が出力され、レポートファイルは作成されません。また、すべてのリンクが有効期限を過ぎた場合も同様です。

### Windowsでのスケジュール設定

1. スタートメニューから**タスクスケジューラー**を開きます。
2. **基本タスクの作成**を選択し、例えば`Sweepy morning sweep`といった名前を付けます。
3. **毎日**を選択し、開始時間（例：午前8時）を設定します。
4. アクションとして、「**プログラムの起動**」を選択してください。
5. **プログラム/スクリプト**には、使用するPython実行ファイルを指定してください。PowerShellで`(Get-Command python).Source`を実行すると、そのパスが表示されます。
6. **引数の追加**には、`swee.py`の完全なパスに`"C:\Users\Alex\sweepy\swee.py" --profile profiles\paralegal_nyc.yaml`を加えたものを指定してください。
7. **実行場所**には、`sweepy`があるフォルダーを指定してください。エンジンはそのフォルダーから`profiles`を見つけて`results`を書き出します。

### macOSおよびLinuxでのスケジュール設定

1. `crontab -e`を使ってcrontabを開いてください。
2. 毎日午前8時にスキャン処理を実行する行を追加してください（マシンが使用しているタイムゾーンに合わせて）。

```bash title="ターミナル"
0 8 * * * cd /path/to/sweepy && python3 swee.py --profile profiles/paralegal_nyc.yaml
```

`cd`の部分は重要です。エンジンは指定したフォルダーを基準に`profiles`を読み取り、`results`を書き出します。Sweepyのパッケージをインストールする際に使用した`python3`を使用してください。`python3 -c "import swee"`で動作を確認してください。

:::caution
スケジュールされた実行はターミナルウィンドウなしで開始されるため、以前のセッションで設定したシェル設定は適用されません。一度手動でコマンドを実行して動作を確認してからスケジュールしてください。
:::
