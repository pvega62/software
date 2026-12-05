# スクレイピングソースとプラットフォームサポート

> Sweepyが読み取るすべてのソース、それを有効にする設定、その背後にあるシードファイル、および各ソースがリクエストコストとしていくらかかるかを確認してください。

Sweepyには4つの組み込みエンジン、3つのオプションエンジン、およびピッカーの背後にある79個のボードがあります。Employerリーダーは応募者追跡システム（ATS）およびBuilt In NYCを開き、一方21個のリーダーは全国の求人ボードを対象とします。KeylessフィードはJSONを公開し、4つのアグリゲーターは無料キーを使用します。このページでは各ソースとそれを有効にする設定について記述しています。

## 組み込みエンジン

| エンジン | 読み取る内容 | 必要なキー | スウィープあたりのリクエスト数 |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri, BDJobs | なし | 各ボードごとの各タイトルにつき1回 |
| `ats` | Employerボード, Computrabajo, 全国ボード | なし | 各ボードまたは雇用主ごとに1回 |
| `free_api` | JSONを返すパブリックフィード | なし | 各フィードにつき1回 |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | プロバイダーごとの無料キー | 各プロバイダーごとの各タイトルにつき1回 |

`sources.enabled`は実行するエンジンを一覧表示します。キーを省略すると、Sweepyは`jobspy`およびネイティブATSリーダーを実行します：

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
```

## Employerボード

9つのATSリーダーはキャリアシステムに直接アクセスし、それぞれがパブリックエンドポイントを呼び出すため、リクエストにアカウント、ブラウザ、プロキシは含まれない。Built In NYCは代わりにパブリック求人ボードを読み取る。

| リーダー | 設定キー | シードファイル | エンドポイント | 国別動作 |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs?content=true` | タグ付けされていないシードはすべてのプロフィールに応答する |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | タグ付けされていないシードはすべてのプロフィールに応答する |
| Lever | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | タグ付けされていないシードはすべてのプロフィールに応答する |
| Workable | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | タグ付けされていないシードはすべてのプロフィールに応答する |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` ボディ取得前にフィルタリングする |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | シードで指定された国のみを読み取る |
| Recruitee | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | シードで指定された国のみを読み取る |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | シードで指定された国のみを読み取る |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | シードは`US`、`CA`、または`ALL`で終了する |
| Built In NYC | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | ニューヨークのみ |

各リーダーは独自の`enabled`フラグ、シードリスト、および詳細予算を取得する：

```yaml title="profiles/paralegal_nyc.yaml"
sources:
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
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### シードと国タグの動作方法

各シード行は`#`ノートで終わることがある。Sweepyはその行を有効と証明した投稿数と末尾の2文字の国に関するノートを読み取り、残りは無視する。

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **空のリストはキュレーション済みシードファイルにフォールバックする。**`boards: []`はそのファイルを読む。名前付きリストがそれに置き換わる。
- **国ゲートが行を選択する。**`GB`プロファイルは`GB`行と`ALL`行を読むため、ロンドンのスイープではベルリンのボードには決してクエリしない。
- **タグ付けされていないWorkday行は`US`として扱われる。**他の9つのリーダー上のタグ付けされていない行はすべてのプロファイルに適用される。
- 収穫されたプールはキュレーション済みリストを拡張します。`merge_harvested`はプロフィールの国に対して`{reader}_harvested.txt`件のエントリを追加します。プロフィールが国を設定した場合、未タグ付きのプール行は削除されます。なぜなら、不明なボードは後でエリアフィルターによって破棄されるリクエストを消費するからです。
- **Workdayには候補リストが必要です。**公開ディレクトリが存在しないため、`data/sources/workday_candidates.txt`は17業界にまたがる278の雇用主を保持している。`python tools/probe_workday_seeds.py --merge`はそれぞれをライブで検証し、応答したボードを記録する。

Workdayはリクエストとカバレッジを交換する：

| 設定 | デフォルト | 変更内容 |
|:--------|:--------|:----------------|
| `boards` | `[]` | 空の場合は36件の検証済みシードを読み、最大のボードから先に処理する |
| `pages` | 3 | 1ページあたり20件の投稿、したがって各ボードあたり60行 |
| `search` | `true` | ボードにタイトルを要求し、数百行下の投稿を検索する |
| `max_searches` | 6 | ボードごとに要求されるタイトル数 |
| `max_details` | 15 | スイープごとに取得される投稿本文数 |
| `max_boards` | 40 | シードモードで読み込まれるボード数 |
| `states` | `[]` | 空の場合は `search.location` から状態を導出する |

### Computrabajo

ラテンアメリカ各国ごとに1サイト、合計18サイト。リーダーはプロフィールの国からサブドメインを構築する。ロンドンのプロフィールはこれをスキップする。各カードには雇用主、都市、給与が記載される。各投稿ページでは完全な本文を含む `schema.org` JobPosting を公開する。

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## 国別ボード

21個のリーダーが15か国をカバーする。各ボードは自国市場のみに対応し、ブロック全体はデフォルトで無効になっている。アメリカのプロフィールはこれをスキップする。

| キー | ボード | 市場 |
|:----|:------|:-------|
| `reed` | Reed | ブリテン |
| `ba` | Arbeitsagentur Jobsuche | ドイツ |
| `jobtech` | Arbetsformedlingen | スウェーデン |
| `mcf` | MyCareersFuture | シンガポール |
| `bayt` | Bayt | アラブ首長国連邦 |
| `jobbank` | Job Bank Canada | カナダ |
| `talentca` | Talent.com Canada | カナダ |
| `elempleo` | Elempleo | コロンビア |
| `empregos` | Empregos.com.br | ブラジル |
| `mjm:ng` | MyJobMag | ナイジェリア |
| `mjm:ke` | MyJobMag | ケニア |
| `mjm:za` | MyJobMag | 南アフリカ |
| `jbm:ng` | Jobberman | ナイジェリア |
| `jbm:gh` | Jobberman | ガーナ |
| `jwk` | Jobweb Kenya | ケニア |
| `cj` | CareerJunction | 南アフリカ |
| `tnj` | Tanitjobs | チュニジア |
| `jobswa` | Jobs WA | 西オーストラリア |
| `qldjob` | SmartJobs Queensland | クイーンズランド |
| `ethical` | Ethical Jobs | オーストラリア |
| `nzgovt` | NZ Government Jobs | ニュージーランド |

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

ブロックがオフの間、ログはお客様の市場に対応するボードを報告します：

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

ウィザードは、プロファイルの国にあるすべての全国ボードを地域タグ付きで一覧表示します。シドニーのプロファイルには Jobs WA（WA）、Ethical Jobs（AU）、SmartJobs Queensland（QLD）が表示されます。検索時に地域フィルターが読み取るのは、その都市を対象とするボードだけです。したがって Ethical Jobs が実行され、2つの州ボードはスキップとしてログに記録されます。

![オーストラリア向けのウィザードの全国ボードグループで、WAタグ付きのJobs WA、AUタグ付きのEthical Jobs、QLDタグ付きのSmartJobs Queensland を一覧表示しています](../screenshots/sweepy-13-national-boards.png)

`mcf`, `bayt`, `nzgovt`, および `jobswa` は特別な処理を必要とし、各リーダーが自身のケースを処理します。`mcf`, `bayt`, および `nzgovt` はタイムアウトを延長し、`jobswa` は5つの隠しフィールドを投稿し、Turbo Stream で応答します。botチェックを返すボードは、空の市場を報告する代わりに名前付きエラーを発生させます。[ロケール上の注意事項](https://pvega62.github.io/software/ja/docs/sweepy/locale-caveats.md) には、ボードごとの特殊な動作が記載されています。

## 無料フィード

これらのエンドポイントはキーなしでJSONを公開します：

| プロバイダー | ボード |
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

各フィードが短い日付範囲を公開するため、ブロックはデフォルトでオフになっています。スウィープごとに各フィードにつき1件のリクエストを行い、応答を停止したフィードはスキップをログに記録します。

## キー付きアグリゲーター \{#keyed-aggregators\}

Adzuna、Jooble、USAJobs、Findworkはそれぞれ無料キーを発行します。各キーはプロファイルではなく環境変数から取得されるため、認証情報が共有ファイルに含まれることはありません。

| プロバイダー | 変数 | 適用先 |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19か国、それぞれ独自のインデックスを持つ |
| `jooble` | `JOOBLE_API_KEY` | 任意の国 |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | 米国連邦採用 |
| `findwork` | `FINDWORK_API_TOKEN` | 任意の国 |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

キーなしで有効化したプロバイダーは、最初のリクエストより前にスイープを停止し、変数名を設定する。`sweepy --check-keys`は環境内に存在するキーを出力し、`sweepy --check-keys --live`は各サービスに対して実際の行を3件要求する。

Adzunaはプロフィール国のインデックスを照会する。その19か国外では、リーダーはAdzunaをスキップし、`no site for NG`を記録する。米国インデックスにフォールバックしない。

## アグリゲーターエンジン

`jobspy`は`python-jobspy`を通じて8つのボードを読み取る：

| ボード | リーチ |
|:------|:------|
| LinkedIn | 世界中 |
| Indeed | 252か国中71か国向けの国別サイト |
| Glassdoor | 米国のみ |
| ZipRecruiter | 米国のみ |
| Google Jobs | プロフィールの国にサイトがある場所 |
| Bayt | 中東 |
| Naukri | インド |
| BDJobs | バングラデシュ |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: true
```

### オプションのエンジン \{#optional-engines\}

オプションのエンジンは個別にインストールされます。各エンジンは組み込みのものを置き換えるのではなく、ボードを追加します：

| エンジン | ボード | インストール前 |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn, Indeed, Naukri, Shine, Internshala, Unstop, Google Careers, Amazon, Meta, Apple, Netflix, Microsoft | なし |
| `openroles` | あなたが指定する Greenhouse, Lever, Ashby, Workday のボード | `companies` のリスト |
| `jobdrop` | Google, Wellfound, iCIMS, Dice, USAJobs を含む 33 個のボード | JobSpy と併せて `--allow-engine-conflicts` |

```powershell title="ターミナル"
sweepy --install-engines all
```

`all` のセットは JobDrop をスキップしており、JobDrop は `curl-cffi<0.8` をピン留めする一方、JobSpy には `curl_cffi>=0.16.2` が必要です。単独でインストールしてください：

```powershell title="ターミナル"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

セットアップウィザードの**Download job engines**オプションは同じインストールを実行します。次に、`sources.enabled`の下にエンジンを一覧表示し、そのオプションを設定してください：

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## ゲーティングルール

両方のスイッチがオンのときにリーダーが実行されます：

1. `sources.enabled`がエンジンを指定するか、プロファイルがキーを省略した場合、Sweepyは`jobspy`および`ats`を実行します。
2. `sources.<reader>.enabled`が真であり、かつ`platforms.<reader>`が真である場合（両方とも存在する場合）。

両方ともデフォルトで真です。`platforms`ブロックは、`sources`がシードを増やす前に作成されたプロファイルでは引き続き残り、新しいプロファイルでは`sources`を記述すべきです。

Built In NYCおよびGlassdoorはこのパターンから外れます：

- **Built In NYC**には`platforms.builtinnyc`キーがないため、`sources.builtinnyc.enabled`が単独で決定します。
- **Glassdoor**は`python-jobspy`を通して実行され、`sources.jobspy.glassdoor`を尊重します。`platforms.glassdoor`キーは存在しません。

## カスタムプラットフォーム

Sweepyがリーダーを持たないボードを`platforms.custom`の下に登録してください。エンジンは検出した各求人リンクをあなたのドメインと照合し、一致したものを自身のレポートディレクトリに送信します。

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
| `name` | **はい** | レポートに表示されるSweepyラベル |
| `domain` | **はい** | 各ジョブリンクと比較されるドメインまたはパス |
| `enabled` | いいえ | `false`はエントリを保持し、マッチをスキップする |

## リクエストコスト

スウィープでは、ボードまたは雇用主ごとに1つのリクエスト、さらにクエリエンジン上のタイトルごとに1つのリクエストがかかります。すべての予算はこの分割から導き出されます：

- `max_queries` (12)は各ロケーションのタイトル数を制限します。
- `max_query_pairs` (12)はタイトル数とロケーション数の積を制限します。
- `max_searches` (6)は各国ボードおよび各Workdayボードのタイトル数を制限します。
- `max_details`は各リーダーのボディフェッチ数を制限します。

23セクターの選択では約190のタイトルが送信されます。クエリ予算では12が送信され、残りの178は依然としてボードリーダーからの投稿を認識します。これらはタイトルに関係なく雇用主ごとに1つのリクエストがかかります。ログにはそう記載されています：

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY`はリクエスト間のポーズを設定し、デフォルトは0.2秒です。シードリストが小さいほど処理が速く終わるため、スウィープが遅いと感じたらまずそれらを絞り込んでください。

## プラットフォーム互換性

SweepyはヘッドレスブラウザなしでHTMLおよびJSONを読み取ります。

| プラットフォームタイプ | 例 | 互換性 | 注意点 |
|:--------------|:---------|:--------------|:--------|
| **パブリックATS JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **完全にサポート** | 1つのペイロードでタイトルと場所を提供します。Greenhouse, Ashby, Lever, Workable, Personio, Recruiteeはボディも返します。SmartRecruitersとWorkdayは`max_details`で制限された形で別途取得します。Ripplingはバックフィルがページを読み取るまでタイトルに基づいてスコアリングします |
| **サーバーレンダリング HTML** | Built In NYC, Reed, Bayt, CareerJunction | **サポート** | 掲載ボディには`max_details`で制限された形で2回目のリクエストが必要になる場合があります |
| **認証で保護されたポータル** | Handshake, 企業イントラネット | **サポートなし** | これらにはセッションクッキーまたはSSO資格情報が必要です |
| **ボットで保護された求人ボード** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **拒否** | 名前付きエラーが空の結果に代わり、設計上そのボードは除外されたままです |

リーダーのないボードでも、アグリゲーターがそれを含める場合はレポートに表示されます。それらの掲載を独自のディレクトリに振り分けるには、`platforms.custom`でそのドメインを登録してください。
