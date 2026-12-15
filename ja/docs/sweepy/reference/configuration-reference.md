# プロファイル設定リファレンス

> Sweepyのプロフィールが受け入れるすべての設定項目を調べてください。これには検索フィルター、履歴書の記載内容、求人情報の入手元、レポートのレイアウト、エクスポート形式などが含まれます。

このページには、Sweepyのプロフィールで受け入れられるすべての設定項目が記載されています。プロフィールの編集中はこのページを開いたままにしてください。ガイド付きの手順については、[Sweepyの設定方法](https://pvega62.github.io/software/ja/docs/sweepy/setup.md)を参照してください。

## プロフィールが保存されている場所

Sweepyは、Sweepyディレクトリ内の`profiles/`フォルダからプロフィールを読み取ります。各プロフィールはYAMLという形式で保存されており、インデントとコロン（:）によって構成されています。Notepad、VS Code、またはお使いのテキストエディタで開くことができます。

`config.sample.yaml` または `profiles/paralegal_nyc.yaml` のようなプリセットから始めます。テンプレートをコピーし、名前を変更した後、値を編集してください。

```powershell title="ターミナル"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

そのファイルに向けて「sweep」というコマンドを実行してください。

```powershell title="ターミナル"
sweepy --profile profiles/my_search.yaml
```

:::note
プロファイルにはすべての設定情報が保存されます。都市や役割ごとに1つのプロファイルを作成してください。Sweepyでは、プロファイル外にスウィープ処理の状態が「ディスカバリーキャッシュ」、「ヒストリーデータベース」、および`logs/`および`results/`フォルダに保持されます。
:::

:::caution
インデントはスペースを使用し、絶対にタブを使用しないでください。YAMLはタブを認識しないため、タブが1つでも含まれているとプロフィール全体が読み取り不能になります。
:::

## 完整なプロフィール例

下記の例はAlexの完全なプロフィールです。`#`で始まる行はコメントとして機能し、Sweepyはこれらを無視します：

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
  # Optional. Without this list, Sweepy enables JobSpy and supported national
  # boards for the profile country. Employer ATS readers need named boards or
  # the optional seed lists below.
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Name employer boards directly. Empty lists stay empty unless seed_lists.enabled is true.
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
  currency_conversion:
    enabled: true         # 投稿の横に、自分の通貨での金額を表示する
    target: ""            # プロファイル対象国の後に空白が続くか、あるいは「USD」、「CAD」

# ─── オプションの検索API ──────────────────────────
site_search:
  enabled: true           # 保存されたキーがない場合、このレイヤーは何も行わない
  provider: "brave"       # "brave", "tavily", or "searxng"
  base_url: ""            # 検索時のみ必要
  cadence: "weekly"       # "every_sweep", "weekly", or "custom"
  rotate_days: 7          # ケイデンスが「カスタム」の場合にのみ使用される
  queries_per_sweep: 0    # 0は、選択したケイデンスで1回のフルパスを意味する
  cache_hours: 24

# ─── コンソール出力 ───────────────────────────────
log:
  console: "grouped"      # "grouped", "verbose", or "quiet"

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## すべての設定

Sweepyでは、設定を省略した場合にはデフォルト値が適用されます。有効なスウィープ処理にはタイトルのソースと配置場所（`search.titles`または`search.sectors`）が必要であり、さらに`search.location`、`search.locations`、`search.nationwide`も必要です。`must_have_skills`でスコアリング条件が指定されている場合に限り、`resume.path`はオプションです。

| セクション | キー | 必須 | デフォルト | 説明 |
|:--------|:----|:--------:|:-------:|:------------|
| トップレベル | `name` | × | `"Job Seeker"` | ご自身の名前です。PDFレポートのヘッダーに表示されます。 |
| トップレベル | `debug` | いいえ | `false` | `true` を設定して、`logs/`にローテーションするデバッグログを書き出す。 |
| `search` | `titles` | はい* | `[]` | 目標とする職種です。Sweepyはすべての職種を一度に検索します。| `sectors`でリストが埋められていない場合にのみ必要です。
| `search` | `sectors` | なし | `[]` | 標準職業分類（SOC）のセクターコードです。[職業セクター](https://pvega62.github.io/software/ja/docs/sweepy/reference/sectors.md)を参照してください。 |
| `search` | `sector` | なし | `""` | `sectors`の単一セクターを示す略語。 |
| `search` | `title_aliases` | いいえ | `{}` | あるタイトルから、それに一致する単語へのマップです。エイリアスもクエリとして扱われます。 |
| `search` | `exclude_titles` | 否 | `[]` | 見た目が似ているが実際には異なる職種のタイトルです。この除外規則は、選択された業界でそのタイトルが求められない場合にのみ適用されます。 |
| `search` | `location` | はい* | `""` | お客様の市場（「`"City, State"`」または「`"City, Country"`」と表記）。`locations`や`nationwide`が検索範囲をカバーしていない場合に必要です。 |
| `search` | `locations` | なし | `[]` | 保存場所は複数あります。フィルタリングには`location`が優先されます。 |
| `search` | `primary_location` | なし | `""` | クエリエンジンが検索を行う唯一の場所です。それでも見つからない場合は`location`、次に`locations`の最初のエントリー、そして`zip`が参照されます。 |
| `search` | `country` | なし | `""` | 2文字のコードまたは国名。IndeedおよびAdzunaのインデックス、オプションのシード行、タイトル言語、および国別設定を設定する。 |
| `search` | `zip` | いいえ | `""` | 半径フィルター用の郵便番号。チェックアウト処理にはアメリカ合衆国に関する情報が含まれる。`python tools/fetch_geo_data.py --postal <CC>`を使用して別の国を作成する。テーブルに記載されていない郵便番号の場合は、都市の情報が代わりに使用される。 |
| `search` | `radius_miles` | いいえ | `0` | 半径（マイル単位）。`0`は展開を省略する。 |
| `search` | `radius_km` | いいえ | `0` | 半径（キロメートル）。 |
| `search` | `radius_unit` | いいえ | country | `mi` または `km`。キーによって示される単位を上書きします。 |
| `search` | `nationwide` | いいえ | このフィルターは場所を無視します。| `true` は場所のフィルターを無視します。プロフィールの「場所」の項目が空の場合のみ、デフォルトで`true`が適用されます。 |
| `search` | `remote_only` | いいえ | `false` | 「`true`」を「リモートロールのみ」と設定する。 |
| `search` | `include_remote` | いいえ | `true` | `false` を設定してリモートロールを削除する。 |
| `search` | `include_hybrid` | いいえ | `true` | `false` を設定してハイブリッドロールを廃止する。 |
| `search` | `min_salary` | なし | `0` | 年収の下限額は、プロフィールの国の通貨で表示されます。`0` フィルターを無効にします。 |
| `search` | `salary_from_description` | いいえ | `true` | ボードが構造化された給与情報を公開していない場合、求人情報のテキストから給与範囲を読み取ります。 |
| `search` | `shifts` | いいえ | `[]` | これらのシフトは維持してください。`first`、`second`、`third`、`night`、`rotating`といった英語の用語はそのまま使用してください。 |
| `search` | `schedules` | いいえ | `[]` | これらのスケジュールは維持してください。| `full-time`, `part-time`, `weekend`, `seasonal`.
| `search` | `credentials_required` | いいえ | `[]` | これらの用語のいずれかを含む投稿は保持します。 |
| `search` | `credentials_excluded` | × | `[]` | これらの用語のいずれかが含まれている求人情報は削除してください。 |
| `search` | `max_queries` | いいえ | `12` | 各地域ごとに送信されるタイトル数。上限を超えたタイトルでも、ボードへの投稿は引き続き認識されます。 |
| `search` | `max_query_pairs` | なし | `12` | 職位と勤務地の組み合わせに上限がある。 |
| `search` | `max_locale_queries` | No | `4` | スキャンごとに現地語のタイトルが送信されます。`0`の場合は、すべてのタイトルが送信されます。 |
| `search` | `unknown_location` | No | `"keep"` | `keep`では、読み取れない内容が含まれた投稿がそのまま残っています。`drop`では、その投稿が削除されます。 |
| `search` | `locale` | なし | 国家 | タイトル言語。国別の設定を上書きします。 |
| `search` | `backfill` | いいえ | `true` | ボディ（本文）がない状態で到着したトップレベルの求人の投稿テキストを取得する。 |
| `search` | `backfill_limit` | いいえ | `40` | バックフィル中にスキャンごとに取得されたロールの数。 |
| `resume` | `path` | なし | `""` | ご自身の履歴書（PDFまたはWord形式）のファイルパス（DOCX）。`must_have_skills`の項目に得点を入力する場合は、この欄を空のままにしてください。 |
| `resume` | `must_have_skills` | いいえ | `[]` | 最も高い評価値を受ける用語。|
| `resume` | `keywords_weight` | なし | `1.0` | スキルの一致に対する重み付け値。値が高いほど重複が報酬として扱われる。 |
| `resume` | `synonyms` | いいえ | `[]` | 互換可能な用語のグループです。[履歴書の同義語](#resume-synonyms)を参照してください。 |
| `resume` | `tracks` | いいえ | `[]` | 各職務群ごとに1つの履歴書を提出してください。[履歴書の記載方法については](#resume-tracks)を参照してください。|
| `resume.tracks[]` | `name` | はい | 該当なし | レポートカードおよびトラックバッジに表示されるラベル。 |
| `resume.tracks[]` | `path` | はい | 該当なし | そのトラックの履歴書（PDF形式）またはDOCXファイルへのパス。 |
| `resume.tracks[]` | `color` | なし | `#1D4ED8` | バッジの色は16進数コード、または`navy`のような色名で指定します。 |
| `resume.tracks[]` | `route_keywords` | いいえ | `[]` | このトラックに投稿を割り当てるキーワード。|
| `platforms` | `greenhouse` | いいえ | `true` | Greenhouseの検索を実行します。 |
| `platforms` | `ashby` | いいえ | `true` | Ashbyの検索を実行します。 |
| `platforms` | `lever` | いいえ | `true` | Leverの検索を実行します。 |
| `platforms` | `workable` | いいえ | `true` | 実行可能な検索を実行します。 |
| `platforms` | `smartrecruiters` | いいえ | `true` | SmartRecruitersの検索を実行します。 |
| `platforms` | `workday` | いいえ | `true` | Workdayの検索を実行します。 |
| `platforms` | `personio` | いいえ | `true` | Personioの検索を実行します。 |
| `platforms` | `recruitee` | いいえ | `true` | Recruiteeの検索を実行します。 |
| `platforms` | `rippling` | いいえ | `true` | 「Rippling」検索を実行します。 |
| `platforms` | `aggregators` | いいえ | `false` | RemotiveやAdzunaのような無料のアグリゲーターフィードを実行してください。 |
| `platforms` | `custom` | なし | `[]` | 追加の応募者管理システム（ATS）用ドメイン。各エントリには`name`、`domain`、`enabled`が必要です。 |
| `sources` | `enabled` | いいえ | `["jobspy", "ats"]` | 実行するためのエンジンです。各エンジンをインストールまたは設定した後に、`hirehunt`、`openroles`、`jobdrop`、`free_api`、`keyed_api`を追加してください。[ソースとプラットフォーム](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md)を参照してください。 |
| `sources` | `jobspy.linkedin` | いいえ | `true` | `python-jobspy`を通じてLinkedInをクエリします。 |
| `sources` | `jobspy.indeed` | いいえ | `true` | `python-jobspy` を通じて Indeed をクエリします。 |
| `sources` | `jobspy.glassdoor` | いいえ | `true` | `python-jobspy`を通じてGlassdoorにクエリを送信します。 |
| `sources` | `jobspy.zip_recruiter` | いいえ | `true` | `python-jobspy` を通じてZipRecruiterにクエリを送信します。 |
| `sources` | `jobspy.sites` | いいえ | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpyはリストとして扱われます。これは`jobspy.linkedin`スタイルのブール値よりも優先されます。 |
| `sources` | `jobspy.fetch_descriptions` | いいえ | `true` | JobSpy 内で求人本文全体を取得します。`search.backfill` が実行されると、Sweepy は実行時にこの取得を無効にします。 |
| `sources` | `routing.enabled` | いいえ | `false` | 学習した歩留まりを使用して各共有ボードを 1 つのエンジン（`jobspy` または `jobdrop`）にルーティングし、空のボードや `429` でスロットルされたボードを補完します。 |
| `sources` | `jobspy.proxies` | いいえ | `[]` | プロキシのターゲットは`user:pass@host:port`として記述されます。プロキシの認証情報はお使いのマシンに残ります。 |
| `sources` | `jobspy.user_agent` | なし | `null` | JobSpyのリクエストに使用されるユーザーエージェントです。内蔵のChromeの値を使用する場合はこれを省略してください。 |
| `sources` | `greenhouse.enabled` | いいえ | `true` | Greenhouseのソースをオンまたはオフにします。 |
| `sources` | `seed_lists.enabled` | いいえ | `false` | 読者が明確なターゲットを持っていない場合には、厳選された雇用主リストや「Built In NYC」のカテゴリを表示する。 |
| `sources` | `greenhouse.boards` | なし | `[]` | Greenhouseのボードトークンです。シードリストが有効になっていない場合、空の状態ではボードを読み取ることはできません。 |
| `sources` | `greenhouse.discovery` | いいえ | `"standard"` | `broad` | これにより、`boards`で指定されたものに「619個のバンドル済みスラグ」が追加される。
| `sources` | `greenhouse.concurrency` | いいえ | `1` | ボードは一度に読み込まれます。ブロードモードのデフォルト設定は`20`です。 |
| `sources` | `ashby.enabled` | いいえ | `true` | Ashbyのソースをオンまたはオフにします。 |
| `sources` | `ashby.orgs` | なし | `[]` | アシュビー（Ashby）組織のスラング。シードリストが有効になっていない場合、空の状態ではボードを読み取れない。 |
| `sources` | `lever.enabled` | いいえ | `true` | 「Gate the Lever」のソースをオンまたはオフにする。 |
| `sources` | `lever.companies` | なし | `[]` | レバー社のトークンです。シードリストが有効になっていない場合、空の読み取りではボードは表示されません。 |
| `sources` | `workable.enabled` | いいえ | `true` | 「Workable」というソースの使用をオン/オフに切り替えます。 |
| `sources` | `workable.slugs` | なし | `[]` | 使用可能なアカウント名。シードリストが有効になっていない場合、空のアカウントではボードを読み取ることはできない。 |
| `sources` | `smartrecruiters.enabled` | いいえ | `true` | SmartRecruitersのソースをオンまたはオフにします。 |
| `sources` | `smartrecruiters.slugs` | なし | `[]` | 会社識別子。シードリストが有効でない場合、このフィールドは空のままです。 |
| `sources` | `smartrecruiters.country` | なし | `""` | 読者が投稿内容を取得する前に、2文字のISO国コードフィルターが適用されます。 |
| `sources` | `smartrecruiters.max_details` | いいえ | `40` | タイトルのマッチング後、各雇用主ごとに本文が取得されます。 |
| `sources` | `workday.enabled` | いいえ | `true` | Workdayのソースをオンまたはオフにします。 |
| `sources` | `workday.boards` | なし | `[]` | `{tenant}.{host}/{site}` エントリーあり。シードリストが有効でない場合、ボードは読み取れません。 |
| `sources` | `workday.pages` | いいえ | `3` | 各ボードでは20件の投稿が表示されます。 |
| `sources` | `workday.search` | いいえ | `true` | 各ボードにタイトルを依頼し、そのタイトルはリストのかなり下の方に表示されます。 |
| `sources` | `workday.max_searches` | いいえ | `6` | 各ボードで要求されたタイトルの数。 |
| `sources` | `workday.max_details` | いいえ | `15` | スウィープごとに取得された投稿内容。|
| `sources` | `workday.max_boards` | いいえ | `40` | ボードはシードモードで読み込まれ、大きい順に表示されます。 |
| `sources` | `workday.states` | なし | `[]` | 状態フィルター。「Empty」は`search.location`から派生します。 |
| `sources` | `personio.enabled` | いいえ | `true` | Personioのソースをオンまたはオフにします。そのシード名が指定された国の情報のみを読み取ります。 |
| `sources` | `personio.tenants` | なし | `[]` | `{tenant}.jobs.personio.de`のサブドメインです。シードリストが有効になっていない場合、何も読み取れません。 |
| `sources` | `recruitee.enabled` | いいえ | `true` | 採用候補者の情報源をオン/オフに切り替えます。 |
| `sources` | `recruitee.tenants` | なし | `[]` | `{tenant}.recruitee.com`のサブドメインです。シードリストが有効になっていない場合、何も読み取れません。 |
| `sources` | `rippling.enabled` | いいえ | `true` | 「Rippling」のソースをオン/オフにします。 |
| `sources` | `rippling.boards` | いいえ | `[]` | ボードは`api.rippling.com/platform/api/ats/v1/board/{board}/jobs`にアクセスします。シードリストが有効でない限り、空のボードは読み取られません。 |
| `sources` | `builtinnyc.enabled` | いいえ | `false` | ニューヨーク限定の「Built In」ソースを有効にします。 |
| `sources` | `builtinnyc.categories` | なし | `[]` | 「Built In NYC」といったカテゴリパス（例：`jobs/legal`）。シードリストが有効な場合にのみ、空の値としてキュレートされたカテゴリが使用される。 |
| `sources` | `builtinnyc.detail_pages` | いいえ | `false` | 各投稿の全文をその詳細ページから読み取ります。「Built In」は数回のリクエスト後にそれらのページを処理します。 |
| `sources` | `computrabajo.enabled` | いいえ | `false` | Computrabajoのサービスを提供している18カ国でComputrabajoを有効にする。 |
| `sources` | `computrabajo.queries` | いいえ | `[]` | 取締役会に求められた役職名。空欄の場合は業界固有のスペイン語表記が使用される。 |
| `sources` | `computrabajo.max_searches` | いいえ | `6` | 1回のスキャンごとに尋ねられるタイトルの数。 |
| `sources` | `computrabajo.max_details` | いいえ | `16` | 1回のスキャンで読まれたページ数。 |
| `sources` | `locale_boards.enabled` | いいえ | `false` | お住まいの国に対応するナショナルボードを有効にします。新しい暗黙のATSプロファイルでは、利用可能なボードが自動的に選択されます。 |
| `sources` | `locale_boards.sites` | いいえ | `[]` | 名前を指定したボードに絞ります。空の場合は、プロフィールの国情報にすべてのボードが使用されます。 |
| `sources` | `locale_boards.queries` | なし | `[]` | 各ボードで求められるタイトル。空の場合はそのセクターのローカルタイトルが使用される。 |
| `sources` | `locale_boards.max_searches` | いいえ | `6` | 各ボードで尋ねられたタイトルの一覧。 |
| `sources` | `locale_boards.max_details` | いいえ | `8` | 1回のスキャンで読まれたページ数。 |
| `sources` | `free_api.enabled` | いいえ | `false` | 6つのキーレスフィードをオンにしてください。 |
| `sources` | `free_api.providers` | いいえ | `[]` | 読み取るフィード：`remotive`、`remoteok`、`arbeitnow`、`jobicy`、`himalayas`、`working_nomads`。Sweepyは、指定しない限りこれらのフィードを一切読み取りません。 |
| `sources` | `free_api.max_age_days` | No | `0` | これより古い投稿は削除してください。`0`ではすべての投稿が保持されます。 |
| `sources` | `keyed_api.enabled` | いいえ | `false` | 4つのキー付き集計ツールを有効にしてください。 |
| `sources` | `keyed_api.providers` | なし | `[]` | 受信データを処理するアグリゲーター：`adzuna`、`jooble`、`usajobs`、`findwork`。指定しない限り、どのアグリゲーターも実行されません。 |
| `sources` | `keyed_api.results_per_title` | いいえ | `25` | タイトルごとに要求される行数。 |
| `cache` | `enabled` | 禁止 | `true` | スウィープ処理間でディスカバリー結果を再利用する。 |
| `cache` | `ttl_seconds` | いいえ | `3600` | Secondsはキャッシュされた結果を再利用します。 |
| `cache` | `path` | いいえ | `null` | キャッシュデータベースの保存場所。 `null`は`~/.sweepy/cache.db`を使用しています。 そして`SWEEPY_CACHE_PATH`はその両方を上書きする。 |
| `history` | `enabled` | いいえ | `true` | 以前にスキャンされて報告済みの投稿を非表示にする。 |
| `history` | `retention_days` | いいえ | `4` | Sweepyは、報告された投稿が再び表示される前にそれを非表示にします。 |
| `history` | `match` | No | `"url+role"` | `url`は、投稿アドレスが完全に一致する場合のみマッチします。`url+role`は、別の掲示板にある同じタイトル、会社、所在地もマッチします。 |
| `history` | `path` | なし | `null` | ヒストリーデータベースの保存場所。| `null` は `~/.sweepy/history.db` を使用し、`SWEEPY_HISTORY_PATH` はその両方を上書きする。
| `orchestrator` | `timeout_per_source_seconds` | いいえ | `180` | Sweepyが実行を停止するまでに、1つのソースが実行される秒数。 |
| `orchestrator` | `parallel_engines` | いいえ | `true` | ネイティブ ATS ディスカバリーとオプションのエンジンを同時に実行します。 |
| `orchestrator` | `engine_stagger_seconds` | いいえ | `3` | ネイティブディスカバリーと並行してオプションエンジンを開始するまでの遅延です。 |
| `orchestrator` | `circuit_breaker.failure_threshold` | いいえ | `5` | Sweepyがそのソースをスキップする前に連続して発生した失敗回数。 |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | いいえ | `30` | Sweepyがスキップしたソースの再試行を行うまでの待機時間（秒） |
| `report` | `style` | いいえ | `"cards"` | レポートのレイアウト：`cards` または `legacy`。 |
| `report` | `cards_per_page` | いいえ | `6` | 各PDFページにカードが配置されています。 |
| `report` | `max_cards` | No | `24` | 表示されるカードの数が最も多い場合、`0`以下であればすべての試合が表示されます。ページ数は`max_cards`と`max_postings`のうち小さい方によって決まります。 |
| `report` | `max_postings` | いいえ | `300` | PDFに保存されるスコアリング結果のリストには上限があります。CSVおよびJSONにはすべての行が含まれます。 |
| `report` | `destinations` | いいえ | `[]` | PDFファイルとPNGファイルのコピーが送信される追加のフォルダー。|
| `report` | `assessment` | 「No」 | `"agent"` | `agent`：いずれかのカードに単独でキーワードの重複がある場合、そのレポートはブロックされます。| `keyword`：エージェントの判断なしでレポートを許可します。
| `report` | `handoff` | いいえ | `true` | ブロックされた各チャンネルごとに、事前に入力された検索リンクをPDFに追加してください。 |
| `report` | `handoff_titles` | いいえ | `2` | 各ハンドオフリンクに記載されているタイトル。|
| `export` | `format` | 否 | `"pdf,csv"` | `pdf`、`csv`、`json`、`png`のいずれかの組み合わせで、カンマで区切る。 |
| `export` | `output_dir` | いいえ | `"results"` | レポートファイル用のフォルダーです。Sweepyが必要に応じて自動的に作成します。 |
| `export` | `tracking` | いいえ | `true` | CSVにジョブ追跡用の列（`date_applied`、`status`、`interview_stage`、`offer_amount`、`offer_date`、`follow_up_date`、`contact`、`notes`）を追加してください。Sweepyは、同じプロフィールに対する後続のスキャン時に入力した値を保持します。`false`は生データ専用に設定してください。 |
| `export` | `description_chars` | いいえ | `0` | CSVに保存された投稿テキストの文字列。`0`は投稿内容全体を保存する。正の数値は文の境界で使用される。 |
| `export` | `timezone` | いいえ | `"local"` | 各レポートファイル名内の日時情報よりも時計の表示が遅れている。 `local`はマシンに続き、`UTC`は協定世界時（Coordinated Universal Time）を示します。そのタイムゾーンに属する地域には`America/New_York`のような名称が付けられ、また`-05:00`のようなオフセット値も存在します。このようなオフセット値はタイムゾーンデータベースなしで使用することができます。 Windowsでは、IANAという名前のコンポーネントを使用するには`tzdata`というパッケージが必要です。Sweepyはそのインストール時に必要なパッケージも一緒に自動的にインストールしてくれます。 |
| `report` | `currency_conversion.enabled` | いいえ | `true` | 投稿に記載された金額の横に、自分の通貨での金額を表示する。 |
| `report` | `currency_conversion.target` | いいえ | `""` | 変換後の数値の通貨コード。空欄の場合はプロファイルの国の通貨が使用され、テーブルに通貨がない国については、そのレイヤーが非表示になる。 |
| `site_search` | `enabled` | いいえ | `true` | ボードスコープの`site:` 検索を続ける。保存されたキーがない場合、レイヤーは何も行わない。 |
| `site_search` | `provider` | いいえ | `"brave"` | `brave`,`tavily`、または`searxng`. |
| `site_search` | `base_url` | いいえ | `""` | SearXNGのアドレス。以下の場合にのみ必須だ`searxng`、これはキーを必要としない。URL自体が認証情報となるため、BraveやTavilyのキーがシークレットストアに保存されるのに対し、これはプロファイル内に残される。 |
| `site_search` | `cadence` | いいえ | `"weekly"` | ローテーションがどれくらいの頻度で進むか：`every_sweep`,`weekly`、または`custom`. |
| `site_search` | `rotate_days` | いいえ | `7` | ローテーションステップ間の日数。以下の場合にのみ使用される。`cadence` は`custom`. |
| `site_search` | `queries_per_sweep` | いいえ | `0` | 1回のスイープあたりのクエリ数の上限、`0` ～へ`200`.`0` これは、選択されたケイデンスでの1回の完全なパスを意味し、capはスキップされたペアを報告する。 |
| `site_search` | `cache_hours` | いいえ | `24` | 検索結果が再利用される時間、`0` ～へ`168`. |
| `log` | `console` | いいえ | `"grouped"` | `grouped` ステージヘッダーと、空のソースのグループごとに1行ずつを出力し、`verbose` ソース、ボード、URLごとに1行ずつ出力し、`quiet` ステージヘッダーと終了ブロックのみを表示する。 |

:::tip
ソースおよびプラットフォームのサポートに関する詳細は[Sources and platforms](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md)に記載されています。そこにあるガーティングルールにより、`platforms.*`と`sources.*`がどのように連携するかが説明されています。オプションの`hirehunt`、`openroles`、`jobdrop`ブロックも`sources`の下にあり、[コマンドリファレンス](https://pvega62.github.io/software/ja/docs/sweepy/reference/cli-reference.md)にはそれらの設定フラグが一覧されています。
:::

## 国際設定

これらの設定は、スウィープ（sweep）がローカル市場のデータを読み取るか、アメリカ合衆国のデータを読み取るかを決定します。[Locale caveats](https://pvega62.github.io/software/ja/docs/sweepy/locale-caveats.md)ではアメリカ合衆国以外で変更される内容について説明しており、この表ではその仕組みについて説明しています。

| 設定 | 決定される内容 | 備考 |
|:--------|:----------------|:------|
| `country` | ルート、ゲート、シード、およびタイトル言語 | `GB` または `United Kingdom` を受け付けます。省略された場合は `location` から解決されます。|
| `locations` | エリアフィルターが適用されるすべての場所で | フィルタリングに際して `location` を上書きします。クエリエンジンは依然として1つの回答が必要であり、それは `primary_location` によって提供されます。|
| `radius_km` / `radius_miles` | 都市または郵便番号周辺の距離 | 郵便番号には国別の情報テーブルが必要です。`radius_km` を指定した都市の場合は、組み込まれた都市リストが使用されます。|
| `radius_unit` | `mi` または `km` | キー名に含まれる単位を上書きします。|
| `nationwide` | エリアフィルターが実際に実行されるかどうか | `true` は無視されます。プロフィールに該当する情報がない場合のみ、デフォルトで `true` が使用されます。|
| `sectors` | タイトルリストおよび認識リスト | [職種](https://pvega62.github.io/software/ja/docs/sweepy/reference/sectors.md) には全23の職種がリストアップされています。|
| `locale` | タイトル言語 | 職種情報がない場合（例：`it`）、英語の標準表記が保持されます。|

これらの制限はすべての市場で同じです。給与解析エンジンは3つの記号と5つのコードを認識し、それ以外の場合は `USD` が使用されます。シフト、スケジュール、資格情報のフィルターは英語の用語のみに対応します。これらの制限については [Locale caveats](https://pvega62.github.io/software/ja/docs/sweepy/locale-caveats.md) を参照してください。

## レジュメ追跡機能 \{#resume-tracks\}

「トラック」とは名前付けられたレジュメのことです。異なる役職やタイトルを対象とし、各求人情報を正しい文書に基づいて評価したい場合に使用します。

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

- **`name`** トラックの名称です。レポートカードにこの名称が表示されるため、1〜2語で記述してください。
- **`path`** そのトラックに対応するレジュメのPDFファイルを示します。
- **`color`** バッジの色を設定します。hexコード（例：`#1D4ED8`）または色名（例：`navy`）を使用してください。
- **`route_keywords`** Sweepyがどの求人情報をこのトラックに割り当てるかを指定します。

Sweepyは、投稿のタイトルや説明と各トラック内の`route_keywords`との間で全語一致を検出し、その投稿を一致数が最も多いトラックに割り当てます。複数のトラックで一致数が同じ場合は、リスト内で最初に記載されているトラックが選ばれます。

:::tip
`route_keywords` 管理者は履歴書を送信するが、マッチングの割合は一切変更されない。また、各職種ごとに実際に使用されているフレーズも含める必要がある。
:::

`tracks` を省略すると、Sweepyは `resume.path` をデフォルトのトラックとして使用します。

## レジュメの同義語 \{#resume-synonyms\}

`resume.synonyms` には同じ意味を持つ単語群が保存されています。Sweepyはグループ内のすべての単語を同等として扱います。マッチングは両方向で行われます。[業界固有の用語の追加方法](https://pvega62.github.io/software/ja/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms) を参照してください。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

グループには少なくとも2つの項目が必要であり、そうでなければSweepyはそのグループを無視します。マッチングでは大文字小文字は区別されず、単数形および複数形も正常に処理されます。エンジンはフレーズ全体もマッチングするため、両方をカウントしたい場合は`legal research`と`legal researcher`を別々の項目としてリストアップしてください。

Alexがレジュメに記載した単語（`e-discovery`）は、その単語が同じグループに属しているため、求人情報（`electronic discovery`）とマッチします。

:::tip
同じ単語が2回以上登場する場合は、その単語をグループに追加してください。求人情報の正確な表現を自分の単語の横にコピーしてください。
:::

## 一般的なフォーマットの間違い

多くの問題はいくつかの一般的なエラーに起因しています。

**Windowsのパスにはフロントスラッシュ（/）またはダブルバックスラッシュ（\\）が必要です。** YAMLではバックスラッシュがエスケープ文字として解釈されます。`C:\Users\Alex`のようなパスはファイルを破損させる可能性があります。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
パス内にバックスラッシュが1つでも含まれていると、Sweepyはプロフィールの読み取りを停止します。セットアップウィザードが自動的にフロントスラッシュを生成するので、手動で編集する際も同じ形式を使用してください。
:::

**コメントは`#`で始まります。** Sweepyはその行の`#`以降の内容を無視します。例のプロフィールのように、値がなぜ重要かを説明するためにコメントを利用してください。

**インデントが構造を決定します。** 各レベルは2つのスペースでインデントしてください。ファイル内の任意の場所でタブ（Tab）を使用するとYAMLの意味が変わってしまいます。
