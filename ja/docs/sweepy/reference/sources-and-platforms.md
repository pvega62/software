# スクレイピングソースとプラットフォームサポート

> Sweepyの検索エンジン、雇用主情報掲載板の設定、オプションとなるシードリスト、およびリクエストにかかる費用について説明します。

Sweepyには4つの内蔵エンジン、3つのオプションエンジンがあり、ピッカーの後ろには79の求人板が用意されている。雇用主向けのリーダー（ATS）や「Built In NYC」は応募者管理システムを読み取り、21のリーダーが全国の求人板をカバーしている。「Keyless Feed」はJSONデータを提供し、4つのアグリゲーターは無料でデータを取得できる。Sweepyは運用に雇用主リストを必要としない。名前付けられた求人板IDを直接使用でき、`sources.seed_lists.enabled`を選択するとキュレートされたリストが利用可能になる。

## ビルトインエンジン

| エンジン | 読み取るデータ | 必要なキー | 1回のスキャンでのリクエスト数 |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri, BDJobs | なし | 各求人広告につき1つのタイトルを表示 |
| `ats` | 雇用主向け求人板、Computrabajo、全国規模の求人板 | なし | 各求人板または雇用主ごとに1件 |
| `free_api` | 公開フィード（JSONを返す） | なし | フィードごとに1つ |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | 提供元ごとに1つの無料アカウントキー | 提供元ごとに職種ごとに1つのアカウント |

`sources.enabled`は実行するエンジンを一覧表示します。この項目を省略すると、SweepyはJobSpyおよび検索対象国で利用可能なすべての求人サイトを自動的に処理します。求人サイトの名前を指定したり、選択されたリストを使用する場合は、雇用主側のATS（応募管理システム）が動作します。

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false
```

## 雇用主の求人情報掲示板

これら9つのATS（応募管理システム）は直接キャリアサービスのエンドポイントにアクセスするため、アカウント、ブラウザ、プロキシなどがリクエスト処理に関与することはありません。「Built In NYC」は公開されている求人情報サイトからデータを取得します。初期設定では「Seed List」は表示されませんが、プロフィール内で雇用主の求人情報サイト名を指定するか、`sources.seed_lists.enabled: true`を使用して設定することができます。

| リーダー | コンフィギュレーションキー | オプションのシードリスト | エンドポイント | 国別動作 |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs` | まず一覧を読み取り、一致するタイトルについてのみ `/jobs/{id}` を取得します。 |
| アシュビー | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | タグ付けされていないシードデータがすべてのプロフィールに対して回答を返す |
| レバー | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | タグ付けされていないシードデータがすべてのプロフィールに対して回答を返す |
| 実行可能 | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | タグ付けされていないシードデータがすべてのプロフィールに対応している |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` ボディの取得前にフィルターを適用し、`sectors` 雇用主の範囲を狭める |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | 自社が保有するデータセットに含まれる国名のみを読み取る |
| 採用対象者 | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | 自分の「シード名」に含まれる国名のみを読み取る |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | 自分のシード名が含まれる国々のみを読み取る |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | シード（seed）は`US`、`CA`、または`ALL`で終わります。 |
| Built In NYC | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | ニューヨーク限定 |

各読者は、自分用の`enabled`フラグ、オプションのボードID、および詳細な予算を持ちます。

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  seed_lists:
    enabled: false
  greenhouse:
    enabled: true
    boards: ["databricks", "gitlab", "cloudflare"]
    discovery: standard   # broad adds 619 bundled slugs
    concurrency: 1
  smartrecruiters:
    enabled: true
    slugs: ["SGS", "Aramark"]
    country: us
    max_details: 40
    sectors: ["53"]       # セクター53にタグ付けされた雇用主のみを読み込む
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### オプションのシードリストと国別タグ

`data/sources/`の下にあるファイルには、オプションとして雇用主名や「Built In NYC」カテゴリのパスが保存されています。プロフィールで`sources.seed_lists.enabled: true`が設定されていない限り、空のターゲットリストではこれらの情報は読み込まれません。明示的なボードIDや「Built In」カテゴリのパスは、その設定なしでも正常に処理されます。「Greenhouse」の広範囲な検索機能は別途選択可能であり、`discovery: broad`を使用するとバンドルされた広範囲のリストが読み込まれます。

すべてのシードラインの末尾には`#`という記号が付いている場合がある。Sweepyは、その記号を読んでそのシードラインが有効であることを確認し、またその後に続く2文字で表された国名も確認するが、それ以外の情報は無視する。

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **「seed-list switch」はフォールバック処理を制御します。** `sources.seed_lists.enabled: true` を設定すると、バンドルされた雇用主リストや収集されたデータ、さらには「Built In NYC」の提供するカテゴリ情報も読み込まれます。 「false」のままにしておくと、名前が指定されたボードIDやカテゴリパスのみを使用できます。
- **名前付けられたリストが優先されます。** 読者がボードIDを持っている場合、通常のキュレートされたリストではなく、そのIDが読み取られます。
- **「The country gate」は必要な行を選択する。** `GB`プロファイルは`GB`行および`ALL`行の内容を読み取るため、ロンドンのシステムは決してベルリンのデータを参照しない。
- **タグが付けられていないWorkday関連の行は`US`として扱われます。** 他の9つのリーダーでは、タグが付けられていない行はすべてのプロフィールに適用されます。
- **Harvested poolsは有効になっている場合にのみ、キュレートされたリストを拡張します。** `merge_harvested`はプロフィールの国情報に基づいて`{reader}_harvested.txt`件のエントリを追加します。プロフィールで国が設定されると、タグ付けされていないプールの行は削除されます。
- **Workdayには候補者リストが必要です。** 公開されているディレクトリがないため、`data/sources/workday_candidates.txt`には17の業界にわたる278社の雇用主情報が保存されています。`python tools/probe_workday_seeds.py --merge`はそれぞれの雇用主を確認し、応答した企業の情報を記録しています。

Workdayはカバレッジのためにリクエストを行います：

| 設定 | デフォルト値 | 変更される内容 |
|:--------|:--------|:----------------|
| `boards` | `[]` | シードリストが有効になっていない場合、空の結果となり雇用主情報は表示されません。シードモードが有効な場合は、最大36件の検証済みの雇用主情報が表示され、大きな企業が先に表示されます。 |
| `pages` | 3 | 1ページに20件の投稿が表示されるため、各ボードには60行が表示されます。 |
| `search` | `true` | 取締役会にタイトルの提供を依頼し、その結果として数百行下にある求人情報が見つかる |
| `max_searches` | 6 | 各ボードで要求されるタイトルの数 |
| `max_details` | 15 | 1回のスキャンで取得された投稿内容の数 |
| `max_boards` | 40 | シードモードで読み込まれたボード |
| `states` | `[]` | 「Empty」は`search.location`から状態を導き出す |

### コンプトラバホ

ラテンアメリカの各国につき1つのサイトがあり、合計18個です。読者はプロフィールに記載された国名からサブドメインを自動的に生成します。ロンドンのプロフィールについてはこの処理は適用されません。各カードには雇用主、都市、給与が記載されています。各求人情報ページには`schema.org`というタグが付けられた求人情報（JobPosting）が掲載されており、その内容が全文で表示されます。

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## 国家委員会

24人のリーダーが16の市場をカバーしている。各ボードは、自身の市場についてのみ回答する。暗黙のATS設定により、検索対象の国で利用可能なボードが有効になる。もし設定すれば`sources.enabled` 自分自身を含め、`ats` そして設定する`sources.locale_boards.enabled: true` 全米資格試験の解説を読む。

| キー | ボード | マーケット | 対象範囲 |
|:----|:------|:------- |:------|
| `reed` | リード | イギリス | 国 |
| `ba` | アルバイト求人サービス | ドイツ | 国 |
| `jobtech` | Arbetsformedlingen | スウェーデン | 国 |
| `mcf` | MyCareersFuture | シンガポール | 国 |
| `bayt` | Bayt | アラブ首長国連邦 | 国 |
| `jobbank` | Job Bank Canada | カナダ | 国 |
| `talentca` | Talent.com Canada | カナダ | 国 |
| `eluta` | Eluta | カナダ | 国 |
| `alberta` | Alberta Job Postings | アルバータ州 | 州：`AB` ただ |
| `bandana` | Bandana | アメリカ合衆国 | 国、および特定可能な都市が必要だ |
| `elempleo` | Elempleo | コロンビア | 国 |
| `empregos` | Empregos.com.br | ブラジル | 国 |
| `mjm:ng` | MyJobMag | ナイジェリア | 国 |
| `mjm:ke` | MyJobMag | ケニア | 国 |
| `mjm:za` | MyJobMag | 南アフリカ | 国 |
| `jbm:ng` | Jobberman | ナイジェリア | 国 |
| `jbm:gh` | Jobberman | ガーナ | 国 |
| `jwk` | Jobweb Kenya | ケニア | 国 |
| `cj` | CareerJunction | 南アフリカ | 国 |
| `tnj` | Tanitjobs | チュニジア | 国 |
| `jobswa` | Jobs WA | 西オーストラリア | 状態：`WA` ただ |
| `qldjob` | SmartJobs Queensland | クイーンズランド | 状態：`QLD` ただ |
| `ethical` | Ethical Jobs | オーストラリア | 国 |
| `nzgovt` | NZ Government Jobs | ニュージーランド | 国 |

```yaml title="profiles/london.yaml"
sources:
  locale_boards:
    enabled: true
    sites: []          # empty uses every board for the profile country
    queries: []        # empty uses the sector's local titles
    max_searches: 6
    max_details: 8
    detail_pages: true
```

ブロックがオフの間、ログにはユーザーの市場をサポートする求人サイトの情報が記録されます：

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

ウィザードはプロフィールの国に対応するすべての国内求人サイトを一覧表示し、それぞれに地域情報が付けられています。シドニーのプロフィールの場合、Jobs WA（西オーストラリア）、Ethical Jobs（オーストラリア）、SmartJobs Queensland（クイーンズランド）が表示されます。検索時には該当する地域の求人サイトのみが表示されるため、Ethical Jobsは表示されず、他の2つのサイトはスキップされます。

![ウィザードが表示するオーストラリアの求人サイト一覧：Jobs WA（西オーストラリア）、Ethical Jobs（オーストラリア）、SmartJobs Queensland（クイーンズランド）](../screenshots/sweepy-13-national-boards.png)

`mcf`、`bayt`、`nzgovt`、`jobswa`には特別な処理が必要であり、各読者がそれぞれのケースを処理します。`mcf`、`bayt`、`nzgovt`ではタイムアウトが延長され、`jobswa`では5つの隠しフィールドが表示され、Turbo Streamを使用して回答が送信されます。ボットチェックを返す求人サイトはエラーとして扱われ、市場がないというメッセージは表示されません。[ロケールに関する注意事項](https://pvega62.github.io/software/ja/docs/sweepy/locale-caveats.md)には各サイトの特異な動作が記載されています。

ボード固有のパーサーとトランスポートの癖：

- **`eluta`** は時給に `/hr` を表示し、年収の単位を省略します。リーダーは値の大きさから単位を推測します。サーバーは Python のデフォルトの DHE 暗号スイートも拒否します。Sweepy はセキュリティレベルを下げる代わりに、DHE なしの TLS コンテキストをマウントします。
- **`alberta`** は州が雇用主であるため、雇用主フィールドを省略します。`regions: ("AB",)` を宣言します。Toronto のプロファイルは、Sydney の Jobs WA と同じようにこれをスキップします。
- **`bandana`** は地理的な境界ボックスでクエリし、検索結果の行からタイトルを省略します。リーダーは米国の都市中心部をジオコーディングし、最大 12 件の求人ページを読み取ってタイトルを抽出します。位置を特定できない都市や米国外の都市は 0 行を返します。

## 無料のデータフィード

これらのエンドポイントからのデータはキーなしで公開されます：

| 提供元 | ボード |
|:---------|:------|
| `remotive` | Remotive |
| `remoteok` | RemoteOK |
| `arbeitnow` | Arbeitnow |
| `jobicy` | Jobicy |
| `himalayas` | Himalayas |
| `working_nomads` | Working Nomads |

```yaml title="profiles/remote.yaml"
sources:
  free_api:
    enabled: true
    providers: [jobicy, remoteok, working_nomads]
    max_age_days: 0    # 0 keeps every posting
```

このブロックはデフォルトでオフになっています。なぜなら、各フィードが短い期間のデータを公開するからです。1回のスキャンでは各フィードから1件のリクエストのみが送信され、応答を停止したフィードはスキップされます。

## キー付き集約サービス \{#keyed-aggregators\}

Adzuna、Jooble、USAJobs、Findworkはそれぞれ無料で利用可能なキーを提供します。これらのキーはプロフィール情報からではなく環境変数から取得されるため、認証情報が共有ファイルに保存されることはありません。

| 提供元 | 使用可能な国 | 適用対象 |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19カ国（それぞれ独自のインデックスを持つ） |
| `jooble` | `JOOBLE_API_KEY` | 任意の国 |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | アメリカ連邦政府の採用情報 |
| `findwork` | `FINDWORK_API_TOKEN` | 任意の国 |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

キーを設定していない提供元の場合、最初のリクエスト前にスキャンが中止されます。`sweepy --check-keys`は環境内に存在するキーを表示し、`sweepy --check-keys --live`は各サービスから実際のデータを3件取得します。

Adzunaはプロフィール情報の国別インデックスを照会します。対象外の国ではAdzunaのデータはスキップされ、`no site for NG`が記録されます。アメリカのインデックスには切り替わりません。

## 集約サービスのエンジン

`jobspy`は`python-jobspy`を通じて以下の8つのボードのデータを読み取ります：

| ボード | Reach |
|:------|:------|
| LinkedIn | 世界中 |
| Indeed | 252カ国のうち71カ国向けのサイト |
| Glassdoor | アメリカ国内限定 |
| ZipRecruiter | アメリカ国内限定 |
| Google Jobs | プロフィール情報の国別サイトが存在する場合のみ |
| ベイト | 中東 |
| ナウクリ | インド |
| BDJobs | バングラデシュ |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  routing:
    enabled: true
  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: false
```

`sources.routing.enabled: true` を設定すると、`data/sources/routing_yields.json` の学習済み歩留まりを使用して、`jobspy` と `jobdrop` の間で各共有ボードに 1 つの所有者が割り当てられます。所有者が何も返さない場合や HTTP `429` に達した場合、Sweepy は兄弟エンジンでそのボードを補完します。各補完は最大 3 タイトル、1 タイトルあたり 30 秒に制限され、同じスイープで既に `429` に達した兄弟はスキップします。

### オプションのエンジン \{#optional-engines\}

オプションのエンジンはそれぞれ独立してインストールされます。各エンジンは組み込まれているものを置き換えるのではなく、新たな機能（ボードなど）を追加します。

| エンジン | ボード | インストールする前に |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn, Indeed, Naukri, Shine, Internshala, Unstop, Google Careers, Amazon, Meta, Apple, Netflix, Microsoft | なし |
| `openroles` | 「Greenhouse」、「Lever」、「Ashby」、および「Workday」といったツールのボード | `companies` | リスト
| `jobdrop` | Google、Wellfound、iCIMS、Dice、USAJobsを含む33の求人サイト | `--allow-engine-conflicts` がJobSpyと並んで表示されています。 |

```powershell title="ターミナル"
sweepy --install-engines all
```

`all`のセットはJobDropをスキップするため、`curl-cffi<0.8`が固定されてしまいます。一方、JobSpyには`curl_cffi>=0.16.2`が必要です。単独でインストールしてください。

```powershell title="ターミナル"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

セットアップウィザードの「Job Enginesをダウンロード」オプションを実行すると、同じインストール処理が行われます。その後、該当するエンジンを`sources.enabled`の下にリストアップし、その設定項目を設定します。

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## ゲーティングルール

両方のスイッチがオンの状態になると、リーダーが起動します。

1. `sources.enabled`はそのエンジンの名称を示しており、プロファイルではそのキーが省略されている。Sweepyは`jobspy`と`ats`を実行する。
2. `sources.<reader>.enabled`が真であり、`platforms.<reader>`も真である場合（両方が存在する場合）。

両方の読者用設定（reader gates）はデフォルトで「true」になっていますが、雇用主を選択する機能はありません。`sources.seed_lists.enabled`は厳選された雇用主リストを制御します。`platforms`ブロックは`sources`がシードリストを拡充する前に作成されたプロフィールに引き続き使用されますが、新しいプロフィールでは`sources`を使用する必要があります。

「Built In NYC」と「Glassdoor」はこのパターンに従いません。

- 「**Built In NYC**」には`platforms.builtinnyc`キーが存在しないため、`sources.builtinnyc.enabled`のみが決定要因となります。
- **Glassdoor**は`python-jobspy`を通じて処理が行われ、`sources.jobspy.glassdoor`の要件が尊重されます。`platforms.glassdoor`というキーは存在しません。

## カスタムプラットフォーム

Sweepyには`platforms.custom`未満のIDを持つボードの読み取り機能がありません。このエンジンは検出したすべての求人リンクをお客様のドメインと比較し、一致するものを自社のレポートディレクトリに送信します。

```yaml title="profiles/paralegal_nyc.yaml"
platforms:
  custom:
    - name: "LawCrossing"
      domain: "lawcrossing.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true
```

| フィールド | 必須 | 機能 |
|:------|:--------:|:-------------|
| `name` | **はい** | 「Sweepy」というラベルがレポートに表示されます |
| `domain` | **はい** | 各求人リンクと比較されたドメインまたはパス |
| `enabled` | No | `false`はそのエントリを保持し、マッチ処理をスキップする。 |

## リクエストコスト

1回のスウィープ処理には、各ボードまたは雇用主ごとに1件のリクエストがかかり、さらにクエリエンジン内の各職位についても1件のリクエストが必要です。すべての予算はこの基準に基づいて計算されます。

- `max_queries` (12) 各所在地のタイトルは大文字で表記する。
- `max_query_pairs`(12) は、タイトルと場所の組み合わせの結果を表している。
- `max_searches` （6）各国の取締役会およびWorkdayの取締役会に関するタイトルはすべて大文字で表記されます。
- `max_details`：各読者によるデータ取得回数（body fetchの回数）。

23のセクターからの選択では約190件の求人情報が表示されます。クエリ予算を使用すると12件のみが表示され、残りの178件は引き続き求人掲示板の読者によって認識されたものです。これらの求人情報の取得には雇用主ごとに1回のリクエストが必要です。ログにそのように記録されています。

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY`はリクエスト間の待機時間を設定するもので、デフォルト値は0.2秒です。シードリストを使用する場合、処理時間が短縮されます。

## プラットフォームの互換性

Sweepyは、ヘッドレスブラウザを使用せずにHTMLおよびJSONを読み取ります。

| プラットフォームの種類 | 例 | 互換性 | 注意事項 |
|:--------------|:---------|:--------------|:--------|
| **公開ATS（Public ATS）JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **完全にサポートされている** | 1 つのペイロードがタイトルと場所を提供します。Ashby、Lever、Workable、Personio、Recruitee は本文も返します。Greenhouse は一致するタイトルについて `/jobs/{id}` を取得します。SmartRecruiters と Workday は本文を個別に取得し、`max_details` で制限されます。Rippling は、バックフィルがページを読み取るまでタイトルでスコアリングします。 |
| **サーバーによってレンダリングされたHTML** | Built In NYC, Reed, Bayt, CareerJunction | **対応** | ポストの本文には`max_details`で区切られた別のリクエストが必要になる場合があります。 |
| **認証が必要なポータルサイト** | 企業内ネットワーク | **非対応** | セッションクッキーやSSO（シングルサインオン）の認証情報が必要 |
| **ボットによって保護された掲示板** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **拒否** | 名前付きのエラーメッセージが空の結果に代わって表示され、その掲示板は設計上アクセス不能となっている |

アグリゲーターがレポートに読者のいないボードを含めても、そのボードは依然として表示されます。そのような投稿を別のディレクトリにルーティングするために、そのボードのドメインを`platforms.custom`の下に登録してください。
