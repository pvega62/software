# Sweepyの設定方法

> YAML形式の設定ファイルまたはインタラクティブな設定ウィザードを使用して、検索プロフィールを作成してください。

Sweepyのインストールは完了しました。次にプロフィールの作成が必要です。このガイドではそのプロフィールを作成し、初回の検索を開始します。

設定プロフィールでは、検索対象の場所、検索する求人のタイトル、およびそれらの求人を評価するための履歴書を指定します。

プロフィールとはYAML形式の小さなテキストファイルです。インデント、コロン、改行を使ってデータを整理します。コードを書く必要はありません。食料品リストが読めれば、このプロフィールも読めます。

## オプションA：インタラクティブな設定ウィザードを実行する

設定ウィザードは簡単な回答から機能するプロフィールを作成します。アンケートの前に検索画面を開き、設定ファイルを自動的に生成します。

以下のコマンドを実行してください：

```powershell title="ターミナル"
sweepy --setup
```

ウィザードはバナーを表示した後、検索画面を開きます。タイルの下にあるステータス行には読み込まれたプロフィールが表示されます（例：`Current profile: Alex Rivera  /  4 titles  /  Ready`）。まだ何も読み込まれていない場合は`Current profile: none loaded  /  build one to start`と表示されます。

ランチャーには6つのタイルが表示される。**Start Sweep**は読み込まれたプロファイルを実行する。**Load Profile**は保存された検索を開く。**Build Profile**は新しい検索を開始し、平易な言葉で質問を投げかける。**Sweep Settings**はランキング、カード、支払い通貨、履歴を制御する。 **Sweepyのツールボックス**には、プロファイルの編集、エンジンの管理、アグリゲーターの管理、API検索キー、コンソール出力の詳細、デバッグの切り替え、ヘルプ、最近のログ、ドキュメントの変換、およびアップデートが含まれている。**Sweepyを終了**すると、変更内容が保存され、ウィザードが閉じられる。

[コマンドリファレンス](https://pvega62.github.io/software/ja/docs/sweepy/reference/cli-reference.md)では、各エントリの後に記載されているフラグが一覧表示されています。

以下はAlexが初めてウィザードを使用した際の端末出力例です（**Build Profile**を選択した場合）：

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
```powershell title="プロフィール設問"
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

プロフィール作成時には、Sweepyが検索できるサービスの一覧が表示されます。これらのサービスは内蔵されている4つのエンジンごとにグループ分けされています。

![ウィザードで表示されるサービス一覧（jobspy、ats、free_api、keyed_api）。jobspyとatsのデータソースがデフォルトでチェックされている](./screenshots/sweepy-12-board-picker.png)

:::tip
新しいプロフィールを作成したり、既存のプロフィールを編集したりするにはいつでも`sweepy --setup`を実行してください。ウィザードは指定されたファイルにデータを保存し、他のプロフィールには影響しません。

ランチパッドをスキップして保存されたプロフィールを直接編集するには、`--profile`フラグを指定してください。

```powershell title="ターミナル"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## オプションB：設定ファイルを手動で編集する

設定内容を直接入力するには、サンプルテンプレートをコピーし、NotepadやVS Codeなどのテキストエディタで開いてください。ワードプロセッサは直引き引用符を曲引き引用符に置き換えたり、YAMLの形式を破壊したりするため使用しないでください。

**Windows**

```powershell title="ターミナル"
copy config.sample.yaml profiles\alex_rivera_paralegal.yaml
notepad profiles\alex_rivera_paralegal.yaml
```

**macOS / Linux**

```bash title="ターミナル"
cp config.sample.yaml profiles/alex_rivera_paralegal.yaml
open profiles/alex_rivera_paralegal.yaml    # macOS
# or: nano profiles/alex_rivera_paralegal.yaml   # Linux
```

### Alexのプロフィール例

ウィザードはこのファイルを`profiles/alex_rivera_paralegal.yaml`形式に保存します。`#`で始まる行はコメントであり、Sweepyはこれらを無視します。省略した設定項目についてはデフォルト値が自動的に設定されます。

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
**Windowsでは：**YAML内のパスにはダブルバックスラッシュ（`\\`）またはフォワードバックスラッシュ（`/`）を使用してください。シングルバックスラッシュ（`\`）はYAMLの形式を破壊します。

✅ 正しい記述：`"C:\\Users\\Alex\\Documents\\resume.pdf"`または`"C:/Users/Alex/Documents/resume.pdf"`

❌ 間違った記述：`"C:\Users\Alex\Documents\resume.pdf"`
:::

## プリセットプロフィールの使用

Sweepyには`profiles/`フォルダ内に、すぐに使用できるプロフィールプリセットが用意されています。これら8つのプリセットは一般的な検索内容をカバーしており、もう1つのテンプレートはあらゆる職種に対応しています。

| ファイル | キャリアパス | 検索対象 |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | 法務 | パラリーガル、法務アシスタント、訴訟支援スペシャリスト、法務秘書 |
| `frontend_developer.yaml` | ソフトウェアエンジニアリング | フロントエンドデベロッパー、Reactデベロッパー、UIエンジニア |
| `tech_writer.yaml` | テクニカルライティング | 「テクニカルライター」から「ローカライゼーションマネージャー」までの23の職位 |
| `healthcare.yaml` | ヘルスケア | セクター29：9つの職位と52の認定された役割名が存在 |
| `retail.yaml` | 小売業 | セクター41：8つの職位名および45の認定された役割名が存在 |
| `warehouse_ops.yaml` | ロジスティクス | セクター53：7つの職位タイトルと37の認定された役割名が存在 |
| `london.yaml` | 英国における販売状況 | セクター41、`London, UK`、英国の現地用語を使用 |
| `k_jenkins_teacher.yaml` | 教育 | 教師 |
| `template_custom.yaml` | どんな職業でも可 | 例として挙げられているタイトルは自由に置き換えてください。各設定にはコメントが付いています。|

プリセットを使用するには、スウィープ（sweep）を実行する際にそのファイル名を指定してください。

```powershell title="ターミナル"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
好きなだけプロフィールを作成できます。対象とする職務タイトルや都市ごとに異なるプロフィールを用意し、`--profile`フラグを使って瞬時に切り替えることができます。
:::

## スウィーピーのツールボックス

ツールボックス内の2つの項目は、Sweepyの消費量と印刷量を変更する。

**API検索の設定**では、検索プロバイダーのキーが保存される。これにより、Sweepyはどのディレクトリにも掲載されていない求人サイトのドメイン上の求人情報を検索できるようになる。 ウィザードはプロバイダーを尋ね、非表示のプロンプトでキーを入力させ、1回のライブクエリでその有効性を検証した後、初めてオペレーティングシステムのシークレットストアに保存する。キーがプロファイルに書き込まれることは決してない。最後の質問は検索頻度であり、そのコストと共に表示される：

```text
How often should each job board be checked?
  > Every sweep      all 7 boards each run   ~84 queries/sweep, ~2,520/month
    Weekly rotation  ~1 board each run       ~12 queries/sweep,   ~360/month
    Custom interval  every N days            shown once N is entered
```

予算に合わせて頻度を選ぼう。デイリープロファイルでの週次ローテーションでは、1週間以内にすべての掲示板を、クエリの約1/7分だけチェックする。`sweepy --forget-search-key` 保存されているキーを削除する。

**スイープ出力の詳細**では、スイープの印刷範囲を設定する。`Grouped` ステージヘッダーと、何も返さなかったソースについて1行を書き出し、`Verbose` ソース、ボード、リンクごとに1行ずつ書き出し、`Quiet` ステージヘッダーと終了ブロックのみを書き出す。実行ごとに、次のような選択肢が利用可能だ。`--verbose-sources` または`-q`.

## オプションC：Antigravityデスクトップアプリを使用して自動化する

Google AntigravityはAIエージェント向けの無料デスクトップアプリです。Model Context Protocol（MCP）を使用してSweepyに接続し、端末を開かずにチャット内で求人を検索することができます。

### なぜSweepyをMCPを通じて実行するのか？

* **資格を分析する。** Geminiは求人情報全体を読み取り、端末で実行したコマンドが正確に一致するキーワードを含むスキルを特定する。
* **付属のクォータを使用してください。** Antigravityでは標準的なGoogleアカウントの利用枠が消費されるため、サードパーティのAPIサブスクリプションは不要です。
* **チャットから検索を開始する。** 対象となる職務を会話形式のプロンプトで説明すると、Antigravityがプロフィールや最終的なPDFレポートを作成してくれる。

### メソッドの比較

| 機能 | オプションA（ウィザード） | オプションB（手動YAML） | オプションC（Antigravity MCP） |
| :--- | :--- | :--- | :--- |
| **インターフェース** | ターミナルCLI | テキストエディタ | デスクトップGUIチャットキャンバス |
| **プロフィール設定** | ガイド付きアンケート | 手動によるファイル編集 | プロンプトまたは`/sweepy`/コマンド |
| **スコアリング方法** | キーワードの重複度 | キーワードの重複度 | セマンティックな資格照合 |
| **外部LLMのコスト** | なし | なし | なし（Googleアカウントのクォータを使用） |
| **前提条件** | Pythonランタイム | Pythonランタイム | Pythonランタイム + Antigravityデスクトップ |

### クイックセットアップ

AntigravityでSweepyを設定するには2つの要素が必要です：検索ツール用のMCPサーバーと、`/sweepy`ショートカットを実行するためのスキルです。

:::note[Antigravityのダウンロード]
Antigravityの最新バージョンを公式[Antigravityページ](https://antigravity.google)からダウンロードしてください。
:::

#### 方法1：エージェントに依頼する

Antigravityデスクトップアプリを開き、チャットを開始し、以下のプロンプトを送信します：

> > 「私のためにSweepyを設定してください：`python <PATH_TO_SWEEPY>/server.py`で動作するローカルMCPサーバーを登録し、`<PATH_TO_SWEEPY>/skills/sweepy`からスキルをインストールしてください。」*

Antigravityが設定情報を書き出し、スキルファイルをシステムに追加します。

#### 方法2：手動設定

アプリを自分で設定するには以下の手順に従ってください：

1. **MCPサーバーを追加する**：
   - Antigravityデスクトップで**設定**（ギアアイコン）> **MCPサーバー**を開きます。
   - Sweepyサーバーを追加します：
     - **名前**：`sweepy`
     - **コマンド**：`python`
     - **引数**：`["<PATH_TO_SWEEPY>/server.py"]`

2. **スキルをインストールする**。スキルファイルにより`/sweepy`メニューショートカットが利用可能になります。
   - コンピュータのスキルフォルダを開きます：
     - **Windows**：<kbd>Win</kbd>+<kbd>R</kbd>を押し、`%USERPROFILE%\.gemini\config\skills`と入力します。
     - **macOS**：Finderで<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>を押し、`~/.gemini/config/skills`と入力します。
   - `sweepy`フォルダを`sweepy/skills/sweepy`からその`skills`ディレクトリに直接コピーします。
   - Antigravityデスクトップアプリを再起動します。

3. **検索を実行する**。チャットで`/sweepy`と入力するか、直接以下のように依頼します：
   > > 「`C:/path/to/resume.pdf`にある私の履歴書からプロフィールを作成し、リモートパラリーガルの求人を検索してください。」*

VS Codeなどの他のクライアントの設定方法については、[MCP統合リファレンス](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-integration.md)を参照してください。

## Sweepyが求人を探す場所を確認する

Sweepyでは雇用主側のシードファイルは不要です。プロフィールでは、Greenhouse、Ashby、Lever、Workable、SmartRecruiters、Workday、Personio、Rekrutee、RipplingといったボードIDを直接指定することができます。`sources.seed_lists.enabled: true`に値を設定すると、オプションとして提供されるキュレートされたリストが追加されます。新しいプロフィールでは、検索対象国に応じてJobSpyやその他のナショナルボードが使用されます。

オプションとして利用可能なエンジンには「Boards」があります。「HireHunt」、「OpenRoles」、および「JobDrop」はそれぞれダウンロードが必要です。「OpenRoles」を使用するには事前に企業リストが必要であり、「JobDrop」は「JobSpy」の依存関係と競合します。セットアップウィザードの「Job Enginesをダウンロード」オプションを使うとこれらのエンジンがインストールされます。

米国外のプロフィールでは、24の国内掲示板、18のComputrabajoサイト、および19カ国を対象としたAdzunaインデックスを利用できる。Sweepyは、各情報源を、そのサービス対象市場にのみ振り分ける。検索条件に合致する場合は、Computrabajoやキー指定フィードを有効にすることができる。

「[ソースとプラットフォーム](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md)」ページでは、オプションとなるエンジン、シードファイル、カスタムプラットフォームの情報、および互換性に関する注意事項が記載されています。

あなたのプロフィールが準備完了しました。[最初のスキャンを実行する](https://pvega62.github.io/software/ja/docs/sweepy/first-sweep.md)時が来ました。
