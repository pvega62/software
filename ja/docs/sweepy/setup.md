# Sweepyのセットアップ

> YAML形式の設定ファイルまたはインタラクティブなセットアップウィザードを使用して、検索プロフィールを設定してください。

Sweepyのインストールが完了しました！次にプロフィールを作成する必要があります。このガイドではそのプロフィールを作成し、初回の検索を開始します。

設定プロフィールでは、検索対象の場所、検索する職種名、およびそれらの職種を評価するための履歴書を指定します。

プロフィールとはYAML形式の小さなテキストファイルです。インデント、コロン、改行を使ってデータを整理します。コードを書く必要はありません。食料品リストが読めれば、YAMLも読めます。

## オプション A：対話型のセットアップウィザードを実行する

セットアップウィザードは、入力した情報から実用的なプロフィールを自動生成します。アンケートの前に検索画面を開き、設定ファイルも自動的に作成します。

次のコマンドを実行してください：

```powershell title="Terminal"
sweepy --setup
```

ウィザードはバナーを表示した後、検索画面を開きます。タイルの下にあるステータスラインには読み込まれたプロフィールが表示されます（例：`Current profile: Alex Rivera  /  4 titles  /  Ready`）。まだ何も読み込まれていない場合は`Current profile: none loaded  /  build one to start`が表示されます。

検索画面には6つのタイルが表示されます。**Start Sweep**をクリックすると読み込まれたプロフィールで検索が開始されます。**Load Profile**をクリックすると保存された検索条件が再利用されます。**Build Profile**をクリックすると新しい検索が開始され、平易な英語で質問がされます。**Sweep Settings**ではランキングや表示内容、履歴の設定が可能です。**Sweepy's Toolbox**ではプロフィールの編集、エンジンの管理、アグリゲータの管理、デバッグ機能のオン/オフ、ヘルプ、最近のログの確認、ドキュメントの変換、アップデートなどが行えます。**Exit Sweepy**をクリックすると変更内容が保存され、ウィザードが閉じます。

[コマンドリファレンス](https://pvega62.github.io/software/ja/docs/sweepy/reference/cli-reference.md)には各コマンドの詳細な説明が記載されています。

これはAlexの最初のウィザードセッションからのターミナル出力です。このセッションでは**Build Profile**パスが使用されました。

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
```powershell title="Profile questions"
Selected: 04  BUILD PROFILE

What is your name? Alex Rivera
What job titles are you looking for?
  (Separate multiple titles with a comma)
  > Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary

Where do you want to work? (City, State): New York, NY

Do you want to see remote-only roles? (yes/no): no

Do you want to include hybrid roles? (yes/no): yes

What is the path to your resume PDF?
  Hint: In File Explorer, select the file and press Ctrl+Shift+C (Windows 11); on older Windows, Shift+right-click and pick Copy as path.
  > Alex_Rivera_Resume.pdf

What is your minimum target salary? (Leave blank to skip): 65000

Which boards do you want to search? Pick from any engine; downloaded engines are labeled.
  ── jobspy · built in ──
  [ ] LinkedIn  [jobspy · built in]
  [ ] Indeed  [jobspy · built in]
  [ ] Glassdoor  [jobspy · built in]
  [ ] ZipRecruiter  [jobspy · built in]
  ── ats · built in ──
  [x] Greenhouse  [ats · built in]
  [x] Ashby  [ats · built in]
  [x] Lever  [ats · built in]
  [x] Workable  [ats · built in]
  [x] Built In NYC  [ats · built in]
  ── hirehunt · needs download ──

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

:::tip
新しいプロファイルを作成したり、既存のプロファイルを編集したりするには、いつでも`sweepy --setup`を実行してください。ウィザードは指定されたファイルにデータを書き込み、他のプロファイルには影響しません。

ランチパッドをスキップして保存されたプロファイルを直接編集するには、`--profile`フラグを指定してください。

```powershell title="Terminal"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## 方法 B: 設定ファイルを手動で編集する

設定内容を直接入力するには、サンプルテンプレートをコピーしてNotepadやVS Codeなどのプレーンテキストエディタで開いてください。ワードプロセッサは直引き引用符を曲引き引用符に置き換えたり、YAMLの構文を破壊したりするため避けてください。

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

### アレックスのプロフィール

ウィザードはこのファイルを`profiles/alex_rivera_paralegal.yaml`に書き込みます。`#`で始まる行はコメントであり、Sweepyはこれらを無視します。省略したセクションや設定についてはSweepyがデフォルト値を自動的に設定します。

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

# ─── Platform Settings ────────────────────────────
# Set each platform to true or false to enable or disable it.
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  aggregators: false   # Free feeds like Remotive, Adzuna

  # Optional: custom ATS endpoints or company career domains
  custom:
    - name: "SmartRecruiters"
      domain: "smartrecruiters.com"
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
**Windows上では：**YAML内のパスにダブルバックスラッシュ（`\\`）またはフォワードバックスラッシュ（`/`）を使用してください。シングルバックスラッシュ（`\`）はYAMLのフォーマットを破壊します。

✅ 正解：`"C:\\Users\\Alex\\Documents\\resume.pdf"`または`"C:/Users/Alex/Documents/resume.pdf"`

❌ 間違い：`"C:\Users\Alex\Documents\resume.pdf"`
:::

## プリセットプロファイルの使用

Sweepyは`profiles/`フォルダに事前に用意されたプロファイルプリセットを含んでいます。これら4つのプロファイルはよく使われる検索機能をカバーしています。

| ファイル | キャリアパス | 検索した職種 |
|:-----|:------------|:----------------|
| `paralegal_nyc.yaml` | 法務 | パラリーガル、法務アシスタント、訴訟サポートスペシャリスト、法務秘書 |
| `frontend_developer.yaml` | ソフトウェアエンジニアリング | フロントエンド開発者、React開発者、UIエンジニア |
| `tech_writer.yaml` | テクニカルライティング | テクニカルライター、UXライター、コンテンツデザイナー |
| `template_custom.yaml` | その他の職種 | 例として挙げた職種名です。各設定にはコメントが付いています。 |

プリセットを使用するには、実行時にそのファイル名を指定してください。

```powershell title="Terminal"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
好きなだけプロフィールを作成できます。対象とする職種や都市ごとに異なるプロフィールを保存し、`--profile`フラグを使ってすぐに切り替えられます。
:::

## オプション C：Antigravity デスクトップアプリを使った自動化

Google AntigravityはAIエージェント向けの無料デスクトップアプリです。Model Context Protocol（MCP）を使用してSweepyに接続し、端末を開かずにチャット内で求人を検索できます。

### なぜMCP経由でSweepyを実行するのか？

* **資格を分析する。** Geminiは求人情報全体を読み取り、不足しているスキルを特定します。一方、端末からの検索では単語の一致のみが確認されます。
* **Googleアカウントの割り当てられたクォータを利用する。** Antigravity内で標準的なGoogleアカウントの使用量を消費するため、サードパーティのAPIサブスクリプションが不要になります。
* **チャットから検索を開始する。** 目標となるロールを会話形式のプロンプトで指定すると、Antigravityがプロフィールと最終的なPDFレポートを生成する。

### 手法の比較

| 機能 | オプションA（ウィザード） | オプションB（手動YAML） | オプションC（Antigravity MCP） |
| :--- | :--- | :--- | :--- |
| **インターフェース** | テルミナルCLI | テキストエディタ | デスクトップGUIチャットキャンバス |
| **プロフィール設定** | ガイド付きアンケート | 手動でのファイル編集 | プロンプトまたは`/sweepy`コマンド |
| **スコアリング方法** | キーワードの重複度 | キーワードの重複度 | セマンティックなマッチング |
| **外部LLMの使用料** | なし | なし | なし（Googleアカウントのクォータを使用） |
| **前提条件** | Pythonランタイム | Pythonランタイム | Pythonランタイム + Antigravityデスクトップアプリ |

### クイックセットアップ

AntigravityでSweepyを設定するには、検索ツール用のMCPサーバーと`/sweepy`ショートカット用のスキルの2つが必要です。

:::note[Antigravityのダウンロード]
最新版は、公式の[Antigravityページ](https://antigravity.google)からダウンロードしてください。
:::

#### 方法 1：エージェントに尋ねる

Antigravityデスクトップアプリを開き、チャットを開始し、以下のプロンプトを送信する：

> > 「Sweepyの設定をお手伝いします：`python <PATH_TO_SWEEPY>/server.py`でローカルのMCPサーバーを登録し、`<PATH_TO_SWEEPY>/skills/sweepy`からスキルをインストールしてください。」

Antigravityが設定情報を書き出し、スキルファイルをシステムに追加します。

#### 方法 2：手動での設定

以下の手順に従ってアプリを自分で設定してください：

1. **MCPサーバーの追加**：
   - Antigravityデスクトップで、**設定**（歯車アイコン）＞**MCPサーバー**を開きます。
   - Sweepyサーバーを追加する：
     - **名称**: `sweepy`
     - **コマンド**: `python`
     - **引数**: `["<PATH_TO_SWEEPY>/server.py"]`

2. **スキルのインストールを行ってください。** このスキルファイルにより、`/sweepy`メニューショートカットが利用可能になります。
   - コンピュータの「スキル」フォルダを開いてください。
     - **Windows**: <kbd>Win</kbd>+<kbd>R</kbd>を押し、その後`%USERPROFILE%\.gemini\config\skills`を入力してください。
     - **macOS**: Finderで<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>を押し、その後`~/.gemini/config/skills`を入力してください。
   - `sweepy`フォルダーを`sweepy/skills/sweepy`からその`skills`ディレクトリに直接コピーしてください。
   - Antigravityデスクトップアプリを再起動してください。

3. **検索を実行してください。** チャットに `/sweepy` と入力するか、直接次のように尋ねてください：
   > `C:/path/to/resume.pdf`にある私の履歴書からプロフィールを作成し、「リモートテクニカルライター」の職種を検索して、初回のスキャンを実行します。

VS Codeなどの他のクライアントを設定するには、[MCP統合リファレンス](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-integration.md)を参照してください。

## Sweepyが求人情報を検索する場所を確認する

デフォルトで4つの公開求人追跡システムをスキャンします。これらにはGreenhouse、Ashby、Lever、Workableが含まれます。また、ニューヨークの求人情報サイトであるBuilt In NYCもスキャン対象です。プロフィール設定により、LinkedIn、Indeed、Glassdoor、ZipRecruiterからのデータも`python-jobspy`を介して集約されます。

オプションのエンジンを追加すると、求人サイトが追加されます。 オプションには、HireHunt、OpenRoles、JobDrop、Apifyがあります。OpenRolesは実行前に企業リストが必要です。Apifyには`APIFY_TOKEN`が必要です。JobDropはJobSpyの依存関係ピンと競合します。セットアップウィザードの**「ジョブエンジンをダウンロード」**オプションを選択すると、これらがインストールされます。

「[ソースとプラットフォーム](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md)」ページでは、オプションとなるエンジン、シードファイル、カスタムプラットフォームの情報、および互換性に関する注意事項が紹介されています。

あなたのプロフィールが準備完了しました。[最初のスキャンを実行する](https://pvega62.github.io/software/ja/docs/sweepy/first-sweep.md)時です。
