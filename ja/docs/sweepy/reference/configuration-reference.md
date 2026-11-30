# プロファイル設定リファレンス

> Sweepyのプロファイルが受け入れるすべての設定項目を確認できます。検索フィルター、履歴トラック、求人情報源、レポートのレイアウト、エクスポート形式などが含まれます。

このページにはSweepyのプロファイルが受け入れるすべての設定項目が記載されています。プロファイルを編集している間はこのページを開いたままにしてください。ガイド付きの手順については[「Sweepyの設定方法」](https://pvega62.github.io/software/ja/docs/sweepy/setup.md)を参照してください。

## プロファイルの保存場所

`profiles/`から始めるか、YAMLのようなプリセットから始めてください。テンプレートをコピーし、名前を変更して値を編集してください。

`config.sample.yaml` または `profiles/paralegal_nyc.yaml` のようなプリセットから始めます。テンプレートをコピーし、名前を変更して値を編集します。

```powershell title="Terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

そのファイルをスウィーピー（Sweepy）の対象として指定します。

```powershell title="Terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
プロファイルにはすべての設定情報が保存されます。都市や役割ごとにプロファイルを作成できます。スウィーピーはプロファイル内のデータだけでなく、ディスカバリーキャッシュ、ヒストリーデータベース、および `logs/` および `results/` フォルダ内にもスキャン状態を保持します。
:::

:::caution
インデントにはスペースを使用し、タブは決して使わないでください。YAML はタブを受け付けず、タブが 1 つ混入するだけでプロファイル全体が読めなくなります。
:::

## 完整なプロフィール例

下記の例はAlexの完全なプロフィールを示しています。`#`で始まる行はコメントとして機能し、Sweepyはこれらを無視します：

```yaml title="profiles/paralegal_nyc.yaml"
# ─────────────────────────────────────────────────
# Sweepy — Alex's Paralegal Profile (New York City)
# ─────────────────────────────────────────────────

# Your name. It appears in the PDF report header.
name: "Alex Rivera"

# Set true to write rotating debug logs under logs/.
debug: false

# ─── Job search ───────────────────────────────────
search:
  # Every title Sweepy searches at the same time.
  titles:
    - "Paralegal"
    - "Legal Assistant"
    - "Litigation Support Specialist"
    - "Legal Secretary"

  # Your target market.
  location: "New York, NY"

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

# ─── Resume ───────────────────────────────────────
resume:
  # Path to a PDF or DOCX resume. Forward slashes work on Windows.
  path: "Alex_Rivera_Resume.pdf"

  # Terms that carry the most weight when Sweepy scores a posting.
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"

  # 1.0 is standard. Raise it to reward exact skill matches.
  keywords_weight: 1.5

  # Interchangeable terms. Sweepy matches every member of a group either way.
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]

  # Optional: one resume per role family. Sweepy picks the best fit for each posting.
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]

# ─── Platforms ────────────────────────────────────
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "SmartRecruiters"
      domain: "smartrecruiters.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Leave a list empty to fall back to the seed lists in data/sources/.
  ashby:
    orgs:
      - "crosby"
      - "normlaw"
      - "hargrove-firm"
      - "lawhive"
  workable:
    slugs:
      - "shegerianand-associates-1"
      - "harper-james"
      - "legalvision"
  builtinnyc:
    enabled: true
    categories:
      - "jobs/legal"
      - "jobs/legal/search/paralegal"

# ─── Cache and history ────────────────────────────
cache:
  enabled: true
  ttl_seconds: 3600       # reuse discovery results for an hour

history:
  enabled: true
  retention_days: 4       # hide a reported posting for four days
  match: "url+role"       # "url" matches only an identical posting address
  path: null              # null uses ~/.sweepy/history.db

orchestrator:
  timeout_per_source_seconds: 180
  circuit_breaker:
    failure_threshold: 5
    cooldown_seconds: 30

# ─── Report layout ────────────────────────────────
report:
  style: "cards"          # "cards" (default) or "legacy"
  cards_per_page: 6       # cards on each PDF page
  max_cards: 24           # 0 or less shows every match
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## すべての設定

省略した設定については、Sweepyはデフォルト値を使用します。有用な検索結果を得るためには、`search.titles`、`search.location`、`resume.path`が必要です。

| セクション | キー | 必須 | デフォルト | 説明 |
|:--------|:----|:--------:|:-------:|:------------|
| トップレベル | `name` | なし | `"Job Seeker"` | ご自身の名前。PDFレポートのヘッダーに表示されます。 |
| トップレベル | `debug` | なし | `false` | `true`を設定すると、`logs/`にローテーションするデバッグログが記録されます。 |
| `search` | `titles` | はい | `[]` | 対象とする職種のタイトル。Sweepyはすべてのタイトルを一度に検索します。 |
| `search` | `location` | はい | `""` | 市場（`"City, State"`として指定）。 |
| `search` | `remote_only` | なし | `false` | `true`を設定すると、リモートワークのみの求人を表示します。 |
| `search` | `include_hybrid` | なし | `true` | `false`を設定すると、ハイブリッドワークの求人を除外します。 |
| `search` | `min_salary` | なし | `0` | 年収の下限。`0`を設定するとこのフィルターが無効になります。 |
| `search` | `salary_from_description` | なし | `true` | 求人情報に構造化された給与情報がない場合、投稿テキストから給与範囲を読み取ります。`false`を設定すると構造化されたフィールドのみを使用します。 |
| `resume` | `path` | はい | `""` | 履歴書のPDFまたはWord（DOCX）ファイルのパス。Sweepyはそのテキストをスコアリングのために読み取り、MCP`get_jobs`ツールがそのテキストをアシスタントに送信します。 |
| `resume` | `must_have_skills` | 否 | `[]` | 最も高いスコアを得た用語。|
| `resume` | `keywords_weight` | 否 | `1.0` | スキルマッチングのための係数。値が高いほど重視される。|
| `resume` | `synonyms` | 否 | `[]` | 互換可能な用語のグループ。[履歴書の同義語](#履歴書用の同義語) を参照。|
| `resume` | `tracks` | 否 | `[]` | 1つの役割ファミリーにつき1枚の履歴書。[履歴書のトラック](#レザーブresumeトラック) を参照。|
| `resume.tracks[]` | `name` | はい | n/a | レポートカードおよびトラックバッジに表示されるラベル。|
| `resume.tracks[]` | `path` | はい | n/a | そのトラックの履歴書PDFまたはDOCXファイルへのパス。|
| `resume.tracks[]` | `color` | 否 | `#1D4ED8` | バッジの色（16進数コードまたは`navy`のような色名）。|
| `resume.tracks[]` | `route_keywords` | 否 | `[]` | このトラックに該当する求人を示すキーワード。|
| `platforms` | `greenhouse` | 否 | `true` | 「Greenhouse」検索を実行する。|
| `platforms` | `ashby` | 否 | `true` | 「Ashby」検索を実行する。|
| `platforms` | `lever` | 否 | `true` | 「Lever」検索を実行する。|
| `platforms` | `workable` | 否 | `true` | 「Workable」検索を実行する。|
| `platforms` | `aggregators` | いいえ | `false` | RemotiveやAdzunaなどの無料の求人情報収集サービスを実行します。|
| `platforms` | `custom` | いいえ | `[]` | 追加の応募者管理システム（ATS）用のドメイン。各エントリには`name`、`domain`、`enabled`が必要です。|
| `sources` | `jobspy.linkedin` | いいえ | `true` | `python-jobspy`を通じてLinkedInを検索します。|
| `sources` | `jobspy.indeed` | いいえ | `true` | `python-jobspy`を通じてIndeedを検索します。|
| `sources` | `jobspy.glassdoor` | いいえ | `true` | `python-jobspy`を通じてGlassdoorを検索します。|
| `sources` | `jobspy.zip_recruiter` | いいえ | `true` | `python-jobspy`を通じてZipRecruiterを検索します。|
| `sources` | `greenhouse.enabled` | いいえ | `true` | Greenhouseのソースを有効または無効にします。|
| `sources` | `greenhouse.boards` | いいえ | `[]` | Greenhouseのボードトークン。空の場合は`data/sources/greenhouse_boards.txt`に戻ります。|
| `sources` | `ashby.enabled` | いいえ | `true` | Ashbyのソースを有効または無効にします。|
| `sources` | `ashby.orgs` | いいえ | `[]` | Ashbyの組織名。空の場合は`data/sources/ashby_orgs.txt`に戻ります。|
| `sources` | `lever.enabled` | いいえ | `true` | Leverのソースを有効または無効にします。|
| `sources` | `lever.companies` | いいえ | `[]` | Leverの会社トークン。空の場合は`data/sources/lever_companies.txt`に戻ります。|
| `sources` | `workable.enabled` | 禁止 | `true` | 「Workable」なソースの表示/非表示を制御する。|
| `sources` | `workable.slugs` | 禁止 | `[]` | 「Workable」なアカウント名。空の場合は`data/sources/workable_slugs.txt`に切り替わる。|
| `sources` | `builtinnyc.enabled` | 禁止 | `true` | 「Built In NYC」ソースの表示/非表示を制御する。|
| `sources` | `builtinnyc.categories` | 禁止 | `[]` | 「Built In NYC」のカテゴリパス（例：`jobs/legal`）。空の場合は`data/sources/builtin_categories.txt`に切り替わる。|
| `sources` | `builtinnyc.detail_pages` | 禁止 | `false` | 各投稿の全文を詳細ページから読み取る。「Built In」機能は数回のリクエスト後にそのページを処理するため、Sweepyは一度に1件ずつデータを取得し、最初のチャレンジで処理を停止する。リストには会社名、所在地、報酬情報が表示される。|
| `sources` | `enabled` | 禁止 | `["jobspy", "ats"]` | 実行可能なエンジン。各エンジンをインストールした後に`hirehunt`、`openroles`、`jobdrop`、`apify`を追加する。[ソースとプラットフォーム](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md)を参照。|
| `sources` | `jobspy.sites` | 禁止 | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpyのボードをリスト形式で表示する。`jobspy.linkedin`スタイルの論理値よりも優先される。|
| `sources` | `jobspy.fetch_descriptions` | 禁止 | `true` | スコア付けのために投稿全文を取得する。`false`設定を使用するとスコアが低くても処理が速くなる。|
| `sources` | `jobspy.proxies` | 禁止 | `[]` | プロキシの設定は`user:pass@host:port`形式で記述する。プロキシの認証情報はユーザーのマシンに保存される。|
| `sources` | `jobspy.user_agent` | 禁止 | `null` | JobSpyのリクエストに使用するユーザーエージェント。省略するとブラウザのデフォルト値（Chrome）が使用される。|
| `cache` | `enabled` | 禁止 | `true` | スキャン処理間で検出結果を再利用する。|
| `cache` | `ttl_seconds` | 禁止 | `3600` | Sweepyはキャッシュされた結果を再利用する。 |
| `cache` | `path` | いいえ | `null` | キャッシュデータベースの場所。`null` は `~/.sweepy/cache.db` を使用し、`SWEEPY_CACHE_PATH` は両方を上書きします。 |
| `history` | `enabled` | いいえ | `true` | 以前にスウィーピー（Sweepy）によって報告された投稿を非表示にします。|
| `history` | `retention_days` | いいえ | `4` | スウィーピーが報告された投稿を再表示する前に、一定日数間その投稿を隠します。|
| `history` | `match` | いいえ | `"url+role"` | `url` は完全に同一の投稿アドレスのみをマッチングします。`url+role` は同じタイトル、会社、および別の掲示板での所在地もマッチング対象とします。 |
| `history` | `path` | いいえ | `null` | ヒストリーデータベースの場所。`null` は `~/.sweepy/history.db` を使用し、`SWEEPY_HISTORY_PATH` は両方を上書きします。 |
| `orchestrator` | `timeout_per_source_seconds` | いいえ | `180` | スウィーピーが処理を停止するまでに、1つのソースが実行できる秒数。|
| `orchestrator` | `circuit_breaker.failure_threshold` | いいえ | `5` | スウィーピーがそのソースをスキップする前に連続して失敗が発生した場合。|
| `orchestrator` | `circuit_breaker.cooldown_seconds` | いいえ | `30` | スウィーピーがスキップしたソースを再試行する前に待機する秒数。|
| `report` | `style` | いいえ | `"cards"` | 報告のレイアウト：`cards` または `legacy`。|
| `report` | `cards_per_page` | いいえ | `6` | 各PDFページに表示されるカードの数。|
| `report` | `max_cards` | いいえ | `24` | 最も多いカード数。`0` 以下の結果が表示されます。 |
| `report` | `destinations` | いいえ | `[]` | PDFファイルとPNGファイルのコピーが送信される追加フォルダ。|
| `report` | `assessment` | 「No」 | `"agent"` | 「`agent`」は、いずれかのカードにキーワードの重複がある場合にレポートの表示をブロックします。｜「`keyword`」はエージェントの判断なしでレポートの表示を許可します。|
| `export` | `format` | 「No」 | `"pdf,csv"` | 「`pdf`」、「`csv`」、「`json`」、「`png`」の組み合わせで、カンマで区切られています。|
| `export` | `output_dir` | 「No」 | `"results"` | レポートファイル用のフォルダーです。「Sweepy」が必要に応じて自動的に作成します。|
| `export` | `tracking` | 「No」 | `true` | CSVにジョブ追跡用の列（`date_applied`、`status`、`interview_stage`、`offer_amount`、`offer_date`、`follow_up_date`、`contact`、`notes`）を追加します。「Sweepy」は同じプロフィールの後続の処理で入力した値を保持します。「`false`」は生データ専用に設定されます。|
| `export` | `description_chars` | 「No」 | `1000` | CSVおよび「JSON」に保存された投稿テキストの文字列です。「Sweepy」は文の境界でテキストを分割します。「`0`」は投稿全体を保存します。|
| `export` | `timezone` | いいえ | `"local"` | 各レポート ファイル名の日時に使用するタイムゾーンです。`local` はマシン本体に従い、`UTC` は協定世界時に固定し、`America/New_York` などの IANA 名はそのゾーンに従います。`-05:00` などのオフセットはタイムゾーン データベースなしでも動作します。Windows では、IANA 名に `tzdata` パッケージが必要ですが、Sweepy が要件パッケージとともにインストールします。 |

:::tip
ソースおよびプラットフォームサポートの詳細については「[ソースとプラットフォーム](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md)」に記載されています。そこにあるガーティングルール（gating rules）により、`platforms.*`および`sources.*`がどのように連携して動作するかが説明されています。オプションの`hirehunt`、`openroles`、`jobdrop`、`apify`ブロックも`sources`の下にあり、「[コマンドリファレンス](https://pvega62.github.io/software/ja/docs/sweepy/reference/cli-reference.md)」にはこれらの設定値を設定するためのフラグが一覧表示されています。
:::

## レザーブ（Resume）トラック

「トラック」とは名前付けられた履歴書のことです。異なる役割/タイトルを対象とし、各投稿を正しいドキュメントに基づいて評価したい場合に使用します。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]
```

各エントリには4つのフィールドがあります：

- **`name`**：トラックのラベルです。レポートカードにこのラベルが表示されるため、1〜2語で表現してください。
- **`path`** はそのトラックの履歴書 PDF または DOCX ファイルを指します。
- **`color`** はバッジの色を設定します。`#1D4ED8` のような16進数コード、または `navy` のような色名を使用してください。
- **`route_keywords`** は、Sweepyがどのトラックに投稿を割り当てるかを決定します。

Sweepyは投稿のタイトルや説明と各トラックの `route_keywords` との間で単語全体の一致を調べ、一致数が最も多いトラックに投稿を割り当てます。複数のトラックで一致数が同じ場合は、リスト内で最初に記載されているトラックが選ばれます。

:::tip
`route_keywords` は投稿を履歴書に振り分けますが、マッチ率を変えることはありません。各職種が実際に投稿で使うフレーズを追加してください。
:::

`tracks` を省略すると、Sweepyは `resume.path` をデフォルトのトラックとして使用します。

## 履歴書用の同義語

`resume.synonyms` は同じ意味を持つ単語群を表します。グループ内の各単語は同等と見なされ、どちらの順番でもマッチングが行われます。[業界固有の用語の追加方法](https://pvega62.github.io/software/ja/docs/sweepy/guides/resume-tips.md#業界固有の用語の追加) を参照してください。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

グループには少なくとも2つの単語が必要です。大文字/小文字は区別されず、単数形/複数形も問題ありません。フレーズ全体もマッチング対象となるため、両方をカウントしたい場合は `legal research` と `legal researcher` を別々の項目としてリストアップしてください。

Alexは履歴書に `e-discovery` を記載しています。`electronic discovery` と記載された投稿もマッチするようになります（両方が同じグループに属するからです）。

:::tip
同じフレーズが2回以上登場する場合は、そのフレーズを新しいグループに追加してください。投稿の正確な文言を自分の用語の横にコピーしてください。
:::

## 一般的な書式ミス

多くの不具合はいくつかの共通のエラーに起因しています。

**Windowsのパスにはフロントスラッシュ（/）またはダブルバックスラッシュ（\\）が必要です。** YAMLではバックスラッシュがエスケープ文字として解釈されます。`C:\Users\Alex`のようなパスはファイルを破損させる可能性があります。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
パス内にバックスラッシュが1つでも含まれていると、Sweepyはプロフィールデータを正しく読み取れません。セットアップウィザードが自動的にフロントスラッシュを生成するので、手動で編集する際も同じ形式を使用してください。
:::

**コメントは`#`で始まります。** Sweepyはその行の`#`以降の内容を無視します。例のプロフィールデータのように、値がなぜ重要かを説明するためにコメントを利用してください。

**インデントが構造を決定します。** 各レベルは2つのスペースでインデントしてください。ファイル内のどこかにタブ（Tab）を使用するとYAMLの意味が変わってしまいます。
