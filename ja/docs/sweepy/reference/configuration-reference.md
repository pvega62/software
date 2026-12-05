# プロファイル設定リファレンス

> Sweepyのプロファイルが受け入れるすべての設定項目を確認できます。検索フィルター、履歴トラック、求人情報源、レポートのレイアウト、エクスポート形式などが含まれます。

このページにはSweepyのプロファイルが受け入れるすべての設定項目が記載されています。プロファイルを編集している間はこのページを開いたままにしてください。ガイド付きの手順については[「Sweepyの設定方法」](https://pvega62.github.io/software/ja/docs/sweepy/setup.md)を参照してください。

## プロファイルの保存場所

`profiles/`から始めるか、YAMLのようなプリセットから始めてください。テンプレートをコピーし、名前を変更して値を編集してください。

`config.sample.yaml` または `profiles/paralegal_nyc.yaml` のようなプリセットから始めます。テンプレートをコピーし、名前を変更して値を編集します。

```powershell title="ターミナル"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

そのファイルをスウィーピー（Sweepy）の対象として指定します。

```powershell title="ターミナル"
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

  # Optional. A SOC sector adds its own titles and recognition list.
  # sectors: ["23"]

  # Your target market.
  location: "New York, NY"
  country: "US"             # optional, resolved from the place when omitted
  zip: "10029"              # postal code for the radius filter
  radius_miles: 20          # radius_km outside the United States
  # nationwide: false       # true ignores the location filter

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false
  include_remote: true

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

  # Request budgets. Titles beyond the cap still recognize board postings.
  max_queries: 12
  max_query_pairs: 12

  # Optional filters. English terms only, and a filter that would empty the
  # sweep backs out and says so.
  # shifts: [first, second]
  # schedules: [full-time]
  # credentials_required: [paralegal certificate]
  # credentials_excluded: [JD]

  # Titles that look close and are a different job.
  # exclude_titles: ["attorney", "counsel"]

  # Unreadable locations: keep drops nothing, drop removes the posting.
  unknown_location: keep

  # Text backfill for the top roles that arrive without a body.
  backfill: true
  backfill_limit: 40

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
# Legacy switches. Both `platforms.<reader>` and `sources.<reader>.enabled`
# must be true, so either one turns the reader off.
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  smartrecruiters: true
  workday: true
  personio: true
  recruitee: true
  rippling: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "Dice"
      domain: "dice.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
  # Optional. Omit it and Sweepy runs JobSpy plus the native ATS readers.
  enabled: [jobspy, ats, keyed_api]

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

  # Keyed aggregators read their keys from the environment, never this file.
  keyed_api:
    enabled: true
    providers: [adzuna, usajobs]
    results_per_title: 25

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
  max_cards: 24           # 0 or less shows every match; the smaller cap wins
  max_postings: 300       # ceiling on the scored list before the PDF cap
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments
  handoff: true           # one search link per blocked channel

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## すべての設定

Sweepyは、省略した設定について以下のデフォルトにフォールバックします。有用なスウィープにはタイトルソースと場所が必要です：`search.titles`または`search.sectors`、さらに`search.location`、`search.locations`、または`search.nationwide`。`must_have_skills`がスコアリング項目を提供する場合、`resume.path`はオプションです。

| セクション | キー | 必須 | デフォルト | 説明 |
|:--------|:----|:--------:|:-------:|:------------|
| トップレベル | `name` | なし | `"Job Seeker"` | ご自身の名前。PDFレポートのヘッダーに表示されます。 |
| トップレベル | `debug` | なし | `false` | `true`を設定すると、`logs/`にローテーションするデバッグログが記録されます。 |
| `search` | `titles` | はい* | `[]` | 対象とする職種名。Sweepyはすべての職種名を一度に検索します。`sectors`でリストを埋めない限り必要です。 |
| `search` | `sectors` | いいえ | `[]` | 標準職業分類（SOC）部門コード。[職種セクター](https://pvega62.github.io/software/ja/docs/sweepy/reference/sectors.md)を参照してください。 |
| `search` | `sector` | いいえ | `""` | `sectors`の単一部門略称。 |
| `search` | `title_aliases` | いいえ | `{}` | ある職種名から、それにも一致する語へのマップ。エイリアスもクエリになります。 |
| `search` | `exclude_titles` | いいえ | `[]` | 外観が似ているが異なる職種の職種名。除外は、選択したセクターにその職種名を望むものがない場合にのみ適用されます。 |
| `search` | `location` | はい* | `""` | あなたの市場で、`"City, State"`または`"City, Country"`として記述されます。`locations`または`nationwide`が検索をカバーしない限り必要です。 |
| `search` | `locations` | いいえ | `[]` | 保存先が複数ある場合。フィルタリングでは`location`を上書きします。 |
| `search` | `primary_location` | いいえ | `""` | クエリエンジンが検索する唯一の場所。`location`にフォールバックし、次に`locations`内の最初のエントリ、その後`zip`にフォールバックします。 |
| `search` | `country` | いいえ | `""` | 2文字のコードまたは国名。IndeedおよびAdzunaインデックス、シード行、職種言語、および国ゲートを設定します。 |
| `search` | `zip` | いいえ | `""` | 半径フィルター用の郵便番号。チェックアウトには米国テーブルが含まれます。`python tools/fetch_geo_data.py --postal <CC>`で別の国を構築します。テーブルで見落とされたコードは市にフォールバックします。 |
| `search` | `radius_miles` | いいえ | `0` | マイル単位の半径。`0`は拡張をスキップします。 |
| `search` | `radius_km` | No | `0` | キロメートル単位の半径。 |
| `search` | `radius_unit` | No | country | `mi` or `km`. キーが示唆する単位を上書きする。 |
| `search` | `nationwide` | No | no place | `true` は場所フィルターを無視する。プロファイルで場所を空欄にした場合のみ、デフォルトで `true` となる。 |
| `search` | `remote_only` | なし | `false` | `true`を設定すると、リモートワークのみの求人を表示します。 |
| `search` | `include_remote` | No | `true` | `false` を設定してリモートロールを除外する。 |
| `search` | `include_hybrid` | なし | `true` | `false`を設定すると、ハイブリッドワークの求人を除外します。 |
| `search` | `min_salary` | No | `0` | プロファイル国の通貨で読み取られる年収下限。`0` はフィルターを無効にする。 |
| `search` | `salary_from_description` | No | `true` | 構造化された給与を掲載板が公開していない場合、投稿テキストから給与範囲を読み取る。 |
| `search` | `shifts` | いいえ | `[]` | これらのシフトを維持してください。`first`, `second`, `third`, `night`, `rotating`のような英語用語。|
| `search` | `schedules` | いいえ | `[]` | これらのスケジュールを維持してください。 `full-time`, `part-time`, `weekend`, `seasonal`. |
| `search` | `credentials_required` | No | `[]` | これらの用語のいずれかを名乗る投稿を保持する。 |
| `search` | `credentials_excluded` | No | `[]` | これらの用語のいずれかを名乗る投稿を除外する。 |
| `search` | `max_queries` | No | `12` | 場所ごとに送信するタイトル数。上限を超えるタイトルでも掲載板の投稿は認識される。 |
| `search` | `max_query_pairs` | No | `12` | タイトル数と場所数の上限。 |
| `search` | `max_locale_queries` | いいえ | `4` | スイープごとに送信されるローカル言語のタイトル。`0`はすべてを送信する。 |
| `search` | `unknown_location` | いいえ | `"keep"` | `keep`は読めない場所がある投稿を保持する。`drop`はそれを削除する。 |
| `search` | `locale` | いいえ | country | タイトル言語。countryマッピングを上書きする。 |
| `search` | `backfill` | いいえ | `true` | 本文なしで届いたトップ職種の投稿テキストを取得する。 |
| `search` | `backfill_limit` | いいえ | `40` | バックフィル中にスイープごとに取得される職種。 |
| `resume` | `path` | いいえ | `""` | あなたの履歴書PDFまたはWord（DOCX）ファイルへのパス。`must_have_skills`で採点するには空のままにしてください。 |
| `resume` | `must_have_skills` | 否 | `[]` | 最も高いスコアを得た用語。|
| `resume` | `keywords_weight` | 否 | `1.0` | スキルマッチングのための係数。値が高いほど重視される。|
| `resume` | `synonyms` | 否 | `[]` | 互換可能な用語のグループ。[履歴書の同義語](#resume-synonyms) を参照。|
| `resume` | `tracks` | 否 | `[]` | 1つの役割ファミリーにつき1枚の履歴書。[履歴書のトラック](#resume-tracks) を参照。|
| `resume.tracks[]` | `name` | はい | n/a | レポートカードおよびトラックバッジに表示されるラベル。|
| `resume.tracks[]` | `path` | はい | n/a | そのトラックの履歴書PDFまたはDOCXファイルへのパス。|
| `resume.tracks[]` | `color` | 否 | `#1D4ED8` | バッジの色（16進数コードまたは`navy`のような色名）。|
| `resume.tracks[]` | `route_keywords` | 否 | `[]` | このトラックに該当する求人を示すキーワード。|
| `platforms` | `greenhouse` | いいえ | `true` | Greenhouse検索を実行する。 |
| `platforms` | `ashby` | いいえ | `true` | Ashby検索を実行する。 |
| `platforms` | `lever` | 否 | `true` | 「Lever」検索を実行する。|
| `platforms` | `workable` | 否 | `true` | 「Workable」検索を実行する。|
| `platforms` | `smartrecruiters` | いいえ | `true` | SmartRecruiters検索を実行する。 |
| `platforms` | `workday` | いいえ | `true` | Workday検索を実行する。 |
| `platforms` | `personio` | いいえ | `true` | Personio検索を実行する。 |
| `platforms` | `recruitee` | いいえ | `true` | Recruitee検索を実行する。 |
| `platforms` | `rippling` | いいえ | `true` | Rippling検索を実行します。 |
| `platforms` | `aggregators` | いいえ | `false` | RemotiveやAdzunaなどの無料の求人情報収集サービスを実行します。|
| `platforms` | `custom` | いいえ | `[]` | 追加の応募者管理システム（ATS）用のドメイン。各エントリには`name`、`domain`、`enabled`が必要です。|
| `sources` | `enabled` | いいえ | `["jobspy", "ats"]` | 実行するエンジンです。各エンジンをインストールまたは設定した後、`hirehunt`、`openroles`、`jobdrop`、`free_api`、または`keyed_api`を追加してください。[ソースとプラットフォーム](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md)を参照してください。 |
| `sources` | `jobspy.linkedin` | いいえ | `true` | `python-jobspy`を通じてLinkedInをクエリします。 |
| `sources` | `jobspy.indeed` | いいえ | `true` | `python-jobspy`を通じてIndeedをクエリします。 |
| `sources` | `jobspy.glassdoor` | いいえ | `true` | `python-jobspy`を通じてGlassdoorをクエリします。 |
| `sources` | `jobspy.zip_recruiter` | いいえ | `true` | `python-jobspy`を通じてZipRecruiterをクエリします。 |
| `sources` | `jobspy.sites` | いいえ | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpyのボードはリストとして扱われます。`jobspy.linkedin`スタイルのブール値より優先されます。 |
| `sources` | `jobspy.fetch_descriptions` | 禁止 | `true` | スコア付けのために投稿全文を取得する。`false`設定を使用するとスコアが低くても処理が速くなる。|
| `sources` | `jobspy.proxies` | 禁止 | `[]` | プロキシの設定は`user:pass@host:port`形式で記述する。プロキシの認証情報はユーザーのマシンに保存される。|
| `sources` | `jobspy.user_agent` | いいえ | `null` | JobSpyリクエスト用のユーザーエージェントです。省略すると組み込みのChrome値が使用されます。 |
| `sources` | `greenhouse.enabled` | いいえ | `true` | Greenhouseソースのゲートをオン/オフします。 |
| `sources` | `greenhouse.boards` | いいえ | `[]` | Greenhouseボードトークンです。空の場合は`data/sources/greenhouse_boards.txt`にフォールバックします。 |
| `sources` | `greenhouse.discovery` | いいえ | `"standard"` | `broad`は、どの`boards`名前にも619個のバンドル済みスラッグを追加します。 |
| `sources` | `greenhouse.concurrency` | いいえ | `1` | ボードは一度に読み取られます。ブロードモードは`20`にデフォルトします。 |
| `sources` | `ashby.enabled` | いいえ | `true` | Ashbyソースのゲートをオンまたはオフにする。 |
| `sources` | `ashby.orgs` | いいえ | `[]` | Ashby組織スラッグ。空の場合は`data/sources/ashby_orgs.txt`にフォールバックする。 |
| `sources` | `lever.enabled` | いいえ | `true` | Leverのソースを有効または無効にします。|
| `sources` | `lever.companies` | いいえ | `[]` | Leverの会社トークン。空の場合は`data/sources/lever_companies.txt`に戻ります。|
| `sources` | `workable.enabled` | 禁止 | `true` | 「Workable」なソースの表示/非表示を制御する。|
| `sources` | `workable.slugs` | 禁止 | `[]` | 「Workable」なアカウント名。空の場合は`data/sources/workable_slugs.txt`に切り替わる。|
| `sources` | `smartrecruiters.enabled` | いいえ | `true` | SmartRecruitersソースのゲートをオンまたはオフにする。 |
| `sources` | `smartrecruiters.slugs` | いいえ | `[]` | 企業識別子。空の場合は`data/sources/smartrecruiters_slugs.txt`にフォールバックする。 |
| `sources` | `smartrecruiters.country` | いいえ | `""` | リーダーが投稿本文を取得する前に、2文字のISO国コードフィルターを適用する。 |
| `sources` | `smartrecruiters.max_details` | いいえ | `40` | タイトルマッチング後、雇用主ごとに本文を取得する。 |
| `sources` | `workday.enabled` | いいえ | `true` | Workdayソースのゲートをオンまたはオフにする。 |
| `sources` | `workday.boards` | いいえ | `[]` | `{tenant}.{host}/{site}`エントリ。空の場合は36の検証済みシードにフォールバックする。 |
| `sources` | `workday.pages` | いいえ | `3` | 各ボードで20件の投稿からなるページを読み取る。 |
| `sources` | `workday.search` | いいえ | `true` | 各ボードにタイトルを要求し、そのタイトルはリストのかなり下にある投稿に到達する。 |
| `sources` | `workday.max_searches` | いいえ | `6` | 各ボードで要求するタイトル数。 |
| `sources` | `workday.max_details` | いいえ | `15` | スイープごとに取得する投稿本文。 |
| `sources` | `workday.max_boards` | いいえ | `40` | ボードはシードモードで読み込まれ、最大のものから先に表示されます。 |
| `sources` | `workday.states` | いいえ | `[]` | ステートフィルター。空の場合は `search.location` から導出されます。 |
| `sources` | `personio.enabled` | いいえ | `true` | Personio ソースをオンまたはオフでゲートします。そのシードで指定された国のみを読み込みます。 |
| `sources` | `personio.tenants` | いいえ | `[]` | `{tenant}.jobs.personio.de` のサブドメイン。 |
| `sources` | `recruitee.enabled` | いいえ | `true` | Recruitee ソースをオンまたはオフでゲートします。 |
| `sources` | `recruitee.tenants` | いいえ | `[]` | `{tenant}.recruitee.com` のサブドメイン。 |
| `sources` | `rippling.enabled` | いいえ | `true` | Rippling ソースをオンまたはオフでゲートします。 |
| `sources` | `rippling.boards` | いいえ | `[]` | `api.rippling.com/platform/api/ats/v1/board/{board}/jobs` におけるボードスラッグ。 |
| `sources` | `builtinnyc.enabled` | 禁止 | `true` | 「Built In NYC」ソースの表示/非表示を制御する。|
| `sources` | `builtinnyc.categories` | 禁止 | `[]` | 「Built In NYC」のカテゴリパス（例：`jobs/legal`）。空の場合は`data/sources/builtin_categories.txt`に切り替わる。|
| `sources` | `builtinnyc.detail_pages` | いいえ | `false` | 各投稿の全文をその詳細ページから読み込みます。Built In は数回のリクエスト後にこれらのページに対してチャレンジを行います。 |
| `sources` | `computrabajo.enabled` | いいえ | `true` | Computrabajo ソースをオンまたはオフでゲートします。サイトを持つ18か国のみを読み込みます。 |
| `sources` | `computrabajo.queries` | いいえ | `[]` | ボードに求められるタイトル。空の場合はセクターのスペイン語タイトルが使用されます。 |
| `sources` | `computrabajo.max_searches` | いいえ | `6` | スウィープごとに求められるタイトル。 |
| `sources` | `computrabajo.max_details` | いいえ | `16` | スイープごとに読み取る投稿ページ数。 |
| `sources` | `locale_boards.enabled` | いいえ | `false` | 21の全国ボードを有効化します。カントリーゲートが、お客様の検索に対応するボードを選択します。 |
| `sources` | `locale_boards.sites` | いいえ | `[]` | 指定したボードに絞り込みます。空欄の場合は、プロフィール国のすべてのボードを使用します。 |
| `sources` | `locale_boards.queries` | いいえ | `[]` | 各ボードで要求されるタイトル。空欄の場合は、セクターのローカルタイトルを使用します。 |
| `sources` | `locale_boards.max_searches` | いいえ | `6` | スイープごとに各ボードで要求されるタイトル。 |
| `sources` | `locale_boards.max_details` | いいえ | `8` | スイープごとに読み取る投稿ページ数。 |
| `sources` | `free_api.enabled` | いいえ | `false` | 6つのキーレスフィードを有効化します。 |
| `sources` | `free_api.providers` | いいえ | `[]` | 読み取るフィード: `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`。いずれかを指定するまで、スイープではこれらのいずれも読み取りません。 |
| `sources` | `free_api.max_age_days` | いいえ | `0` | これより古い投稿を除外します。`0`はすべての投稿を保持します。 |
| `sources` | `keyed_api.enabled` | いいえ | `false` | 4つのキー付きアグリゲーターを有効化します。 |
| `sources` | `keyed_api.providers` | いいえ | `[]` | 読み取るアグリゲーター: `adzuna`, `jooble`, `usajobs`, `findwork`。指定するまで、いずれも実行されません。 |
| `sources` | `keyed_api.results_per_title` | いいえ | `25` | タイトルごとに要求される行数。 |
| `cache` | `enabled` | 禁止 | `true` | スキャン処理間で検出結果を再利用する。|
| `cache` | `ttl_seconds` | 禁止 | `3600` | Sweepyはキャッシュされた結果を再利用する。 |
| `cache` | `path` | いいえ | `null` | キャッシュデータベースの場所。`null`は`~/.sweepy/cache.db`を使用し、`SWEEPY_CACHE_PATH`が両方を上書きする。 |
| `history` | `enabled` | いいえ | `true` | 以前にスウィーピー（Sweepy）によって報告された投稿を非表示にします。|
| `history` | `retention_days` | いいえ | `4` | スウィーピーが報告された投稿を再表示する前に、一定日数間その投稿を隠します。|
| `history` | `match` | いいえ | `"url+role"` | `url`は同一の投稿アドレスにのみ一致する。`url+role`は別の掲示板における同じタイトル、会社、場所にも一致する。 |
| `history` | `path` | いいえ | `null` | ヒストリーデータベースの場所。`null`は`~/.sweepy/history.db`を使用し、`SWEEPY_HISTORY_PATH`が両方を上書きする。 |
| `orchestrator` | `timeout_per_source_seconds` | いいえ | `180` | スウィーピーが処理を停止するまでに、1つのソースが実行できる秒数。|
| `orchestrator` | `circuit_breaker.failure_threshold` | いいえ | `5` | スウィーピーがそのソースをスキップする前に連続して失敗が発生した場合。|
| `orchestrator` | `circuit_breaker.cooldown_seconds` | いいえ | `30` | スウィーピーがスキップしたソースを再試行する前に待機する秒数。|
| `report` | `style` | いいえ | `"cards"` | 報告のレイアウト：`cards` または `legacy`。|
| `report` | `cards_per_page` | いいえ | `6` | 各PDFページに表示されるカードの数。|
| `report` | `max_cards` | いいえ | `24` | カード数の最大値。`0`以下ではすべてのマッチが表示される。`max_cards`と`max_postings`のうち小さい方がページ数を決定する。 |
| `report` | `max_postings` | いいえ | `300` | PDFに到達するスコアリストの上限。CSVとJSONは各行を保持する。 |
| `report` | `destinations` | いいえ | `[]` | PDFファイルとPNGファイルのコピーが送信される追加フォルダ。|
| `report` | `assessment` | 「No」 | `"agent"` | 「`agent`」は、いずれかのカードにキーワードの重複がある場合にレポートの表示をブロックします。｜「`keyword`」はエージェントの判断なしでレポートの表示を許可します。|
| `report` | `handoff` | いいえ | `true` | ブロック済みチャネルごとに、PDFに事前入力済みの検索リンクを1つ追加する。 |
| `report` | `handoff_titles` | いいえ | `2` | 各ハンドオフリンクに記述されるタイトル。 |
| `export` | `format` | 「No」 | `"pdf,csv"` | 「`pdf`」、「`csv`」、「`json`」、「`png`」の組み合わせで、カンマで区切られています。|
| `export` | `output_dir` | 「No」 | `"results"` | レポートファイル用のフォルダーです。「Sweepy」が必要に応じて自動的に作成します。|
| `export` | `tracking` | 「No」 | `true` | CSVにジョブ追跡用の列（`date_applied`、`status`、`interview_stage`、`offer_amount`、`offer_date`、`follow_up_date`、`contact`、`notes`）を追加します。「Sweepy」は同じプロフィールの後続の処理で入力した値を保持します。「`false`」は生データ専用に設定されます。|
| `export` | `description_chars` | いいえ | `0` | 投稿テキストの文字数はCSVとJSONに保存される。`0`は投稿全体を保存する。正の数は文境界で切り捨てる。 |
| `export` | `timezone` | いいえ | `"local"` | 各レポートファイル名内の日付時刻の後ろに時計を付加する。`local`はマシンに従い、`UTC`は協定世界時を固定し、`America/New_York`のようなIANA名前がそのタイムゾーンに続き、`-05:00`のようなオフセットはタイムゾーンデータベースなしでも動作する。Windowsでは、IANA名前には`tzdata`パッケージが必要であり、Sweepyはその要件と共にこのパッケージをインストールする。 |

:::tip
ソースとプラットフォームサポートの詳細は[ソースとプラットフォーム](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md)に記載されている。そこにあるゲーティングルールでは、`platforms.*`と`sources.*`がどのように連携して動作するかを説明している。任意の`hirehunt`、`openroles`、`jobdrop`ブロックも`sources`の下に置かれており、[コマンドラインリファレンス](https://pvega62.github.io/software/ja/docs/sweepy/reference/cli-reference.md)にはそれらのキーを設定するフラグが一覧されている。
:::

## レザーブ（Resume）トラック

これらの設定は、スウィープがローカル市場を読み取るか米国市場を読み取るかを決定する。[ロケールの注意点](https://pvega62.github.io/software/ja/docs/sweepy/locale-caveats.md)では米国外で何が変わるかを扱い、この表ではメカニズムを扱っている。

| 設定 | 決定内容 | 備考 |
|:--------|:----------------|:------|
| `country` | ルート、ゲート、シード、およびタイトル言語 | `GB`または`United Kingdom`を受け付ける。省略された場合は`location`から解決される。 |
| `locations` | エリアフィルターが保持するすべての場所 | フィルタリングにおいて`location`を上書きする。クエリエンジンは依然として1つの回答を必要とし、それを`primary_location`が供給する。 |
`radius_km` / `radius_miles` は、都市または郵便番号周辺の距離です。郵便番号にはその国のテーブルが必要です。`radius_km`を持つ都市はバンドルされた都市リストを使用します。
| `radius_unit` | `mi`または`km` | キー名から暗示される単位を上書きする。 |
| `nationwide` | エリアフィルターが実行されるかどうか | `true`はそれを無視する。プロファイルがその項目を空にした場合にのみ、デフォルトで`true`となる。 |
| `sectors` | タイトルリストおよび認識リスト | [職種](https://pvega62.github.io/software/ja/docs/sweepy/reference/sectors.md)は全23を一覧表示する。 |
| `locale` | タイトル言語 | `it`のようにセクターブロックを持たないコードは、英語の標準形を維持する。 |

同じ制限がすべての市場で適用される。給与パーサーは3つの記号と5つのコードを認識し、それ以外は`USD`にフォールバックする。シフト、スケジュール、および資格フィルターは英語の用語とのみ一致する。両方の制限は[ロケールに関する注意事項](https://pvega62.github.io/software/ja/docs/sweepy/locale-caveats.md)に記載されている。

## レザーブ（Resume）トラック \{#resume-tracks\}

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
- **`path`**はそのトラックの履歴書（resume）のPDFファイルを、**DOCX**はそのトラックの関連ファイルを指します。
- **`color`** はバッジの色を設定します。`#1D4ED8` のような16進数コード、または `navy` のような色名を使用してください。
- **`route_keywords`** は、Sweepyがどのトラックに投稿を割り当てるかを決定します。

Sweepyは投稿のタイトルや説明と各トラックの `route_keywords` との間で単語全体の一致を調べ、一致数が最も多いトラックに投稿を割り当てます。複数のトラックで一致数が同じ場合は、リスト内で最初に記載されているトラックが選ばれます。

:::tip
`route_keywords` は履歴書用のフレーズを指定し、これらのフレーズは後で変更されることはありません。各職種で実際に使用されているフレーズをすべて追加してください。
:::

`tracks` を省略すると、Sweepyは `resume.path` をデフォルトのトラックとして使用します。

## 履歴書用の同義語 \{#resume-synonyms\}

`resume.synonyms` は同じ意味を持つ単語群を表します。グループ内の各単語は同等と見なされ、どちらの順番でもマッチングが行われます。[業界固有の用語の追加方法](https://pvega62.github.io/software/ja/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms) を参照してください。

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
