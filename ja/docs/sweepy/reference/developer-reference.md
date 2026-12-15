# Sweepy開発者リファレンス

> Sweepyの各パイプラインステージをそれを実行するモジュールにマッピングし、そのモジュールの一覧、依存関係、およびサポートされているPythonバージョンを確認してください。

Sweepyは、シンプルなPythonプロジェクトとして実行されており、その処理エンジンも単純です。このページでは、各パイプラインステージがどのモジュールによって実行されているかを示しているため、変更を加えるべき場所がわかります。

## 読者層

Sweepyのコードを変更したり、新しい求人情報のソースを追加したい場合は、このページをご覧ください。レビュアーはこのページを参考にしてプルリクエストを行うことができます。このページでは内部構造（モジュール、依存関係、使用されているPythonのバージョン）のみについて説明しています。

:::tip
スウィープ処理を実行したい場合はこのページをスキップしてください。[インストール](https://pvega62.github.io/software/ja/docs/sweepy/installation.md)から始めてください。
:::

## パイプラインのステージとモジュール

`swee.py`は順番に5つのステージを実行します。ターミナルでは、各ステージが`[1/5]`から`[5/5]`までとして表示されます。

| ステージ | モジュール | 機能 |
|:------|:-------|:-------------|
| 1. プロフィールの読み込み | `engine/config.py` | プロフィールを読み込み、検証します。同じモジュール内のウィザードがプロフィールを作成します。 |
| 1. 地域名の解決処理 | `engine/countries.py`, `engine/locations.py` | `search.country`から国名または地名を読み取り、設定した場所情報、半径値、および地図データベースをもとにエリアフィルターを作成する。 |
| 1. プランニングタイトル | `engine/sectors.py`, `engine/locales.py` | 「`search.sectors`」をクエリや認識用のタイトルに変換し、その後プロフィールの国別のローカルタイトルを追加する。 |
| 2. ロールの検索 | `engine/discovery.py` | 有効になっているエンジンを実行し、各プラットフォームを分類する。 |
| 2. 雇用主情報の閲覧 | `engine/sources/` | `sources.seed_lists.enabled`がtrueの場合、指定された雇用主情報の掲示板を取得するか、オプションで指定された初期リストの掲示板を取得する。 |
| 2. 各州の試験問題の読み方 | `engine/sources/locale_boards.py` | 全国ボード登録システム：国のルール、地域のゲート、ボードごとのパーサー、そしてその一つ`LOCALE_SITES` すべての読者が登録するテーブルだ。 |
| 2. 掲示板のホストの検索 | `engine/site_search.py` | プロファイルのタイトルを次のように変換する`site:` Brave、Tavily、あるいは独自のSearXNGへのクエリは、選択した間隔で実行され、1日間キャッシュされる。認証情報は`engine/secrets.py`. |
| 2. リーディングキー付きサービス | `engine/adapters/keyed_api_adapter.py` | Adzuna、Jooble、USAJobs、Findworkといったサービスについて、環境変数に設定されたキーを使って情報を取得する。 |
| 2. 重複データの削除 | `swee.py` | 各ジョブリンクの結果を1つのカードに統合する。 |
| 2. 地域別フィルタリング | `engine/locations.py` | 国家や地域の条件を適用します。`unknown_location` を使用して、読み取れない行を除外します。 |
| 2. 行方不明者の遺体の回収 | `engine/backfill.py` | 投稿テキストが指定されていない上位の役割について、そのテキストを読み取る。範囲は`backfill_limit`. また、各ページがリンクしている雇用主のATSリンクも収集し、テナントのデータ収集に活用する。 |
| 2. 故障した基板の報告 | `engine/board_health.py` | 404 または 410 を返したボードを 7 日間記録し、ボードごとのルーティング歩留まり（`routing_yields.json`）を保存します。403、429、またはタイムアウトではボードを廃止しません。 |
| 2. 共有ボードのルーティング | `engine/routing.py` | 学習した歩留まりに基づいて各共有ボードに 1 つの所有者を割り当て、所有者が何も返さない場合や 429 に達した場合に、上限付きの追加取得を計画します。 |
| 2. ボードリストの拡充 | `engine/board_discovery.py` | Wayback CDXインデックス、urlscan.io、Ashbyの顧客ページ、およびディスク上の雇用主名から、入居候補者を調査する。`swee.py --discover-boards` それを実行する。 |
| シフトと認証情報によるフィルタリング | `engine/filters.py` | プロフィールで指定された条件に合致する場合のみ投稿を表示し、フィルターによって表示内容が空になる場合はその投稿を非表示にする。 |
| 3. 3. URLの有効性の確認 | `engine/validator.py` | すべてのリンクをHTTP `HEAD`のリクエストと`GET`のフォールバックを用いてチェックし、不要な投稿を削除する。 |
| 4. 経歴書の評価 | `engine/scorer.py` | 掲載内容と経歴書の情報を抽出し、その後評価を行う（`0.6 * job_cover + 0.4 * resume_cover`）。書面による回答が求められる求人情報にはタグを付ける。 |
| 5. レジュメのルーティング処理 | `engine/enrich.py` | 最も一致度の高いトラックを選択し、それに合ったバッジの色を割り当てる。 |
| 5. カードを充実させる | `engine/enrich.py` | カードの概要、報酬項目、およびカスタマイズされたヒント文を作成する。また、外国の価格をプロフィールの通貨に換算する。`engine/currency.py`. |
| 5. デフォルトカードPDF | `engine/report.py` | デフォルトではページあたり6枚のカードをレンダリングし、ページ数を返します。 |
| 5. レガシーテーブルPDF | `engine/pdf_builder.py` | プロフィールで`report.style: legacy`が設定されている場合、テーブルのレイアウトが表示されます。 |
| 5. データのエクスポート | `engine/exporter.py` | 同じランク付けされたカードリストから、48列分のCSVデータおよびJSONファイルを同じ順序で出力します。リクエストに応じてPNG形式のページ画像もレンダリングします。 |
| 5. ジョブ追跡 | `engine/tracking.py` | 8つの追跡用列を追加し、以前にエクスポートしたデータを読み込むことで、入力した値が再び表示される。 |
| 5. ハンドオフリンク | `engine/handoff.py` | ブロックされた各チャンネルごとに、事前に入力された検索リンクを1つ生成する。 |
| 5. レポートの日時情報 | `engine/timefmt.py` | レポートファイル名に日時情報を表示するかどうか（`export.timezone`）。 |

`engine/session.py` は、ステートフルな Model Context Protocol (MCP) フローにおけるカードストアを保持しています。各ジョブリンクの安定したハッシュ値によってインデックス付けされたカードが格納されています。

### 変更を加える場所

| 変更したい項目は | 「|」から始めてください。
|:-------------------|:---------|
| 求人元またはそのエンドポイント | `engine/sources/`；`data/sources/`に記載されたシードリストはオプションの補足情報です |
| 新しい国家委員会 | `engine/sources/locale_boards.py` および `LOCALE_SITES` |
| 国名や地名 | `engine/countries.py` および `engine/locations.py` |
| セクター、エイリアス、または除外条件 | `data/sectors/` および `engine/sectors.py` |
| 地元の職種名 | `data/sectors/*.yaml`、その後 `engine/locales.py` |
| シフトまたは認証情報に関する用語 | `engine/filters.py` |
| スコアのマッチ方法 | `engine/scorer.py` |
| カードに表示されている内容 | `engine/enrich.py`、その後 `engine/report.py` |
| リンクのチェック方法 | `engine/validator.py` |
| 検索認証情報の保存方法 | `engine/secrets.py` （その店）と`engine/site_search.py` （プロバイダーへの呼び出し） |
| その`site:` クエリのテキスト、または掲示板の管理者 | `engine/site_search.py`, それから`engine/config.py` ウィザード用 |
| 外国の価格がいくらに換算されるか | `engine/currency.py`; スナップショットは`data/fx/rates.json` |
| どの掲示板が「ライブ」とみなされるか | `engine/board_health.py`、`data/sources/<platform>_dead.txt`、および `data/sources/routing_yields.json` |
| コマンドラインフラグ | `swee.py` |
| MCPツール | `server.py` |

:::tip
`server.py`はコマンドラインツールと同じエンジンモジュールをインポートします。エンジンの変更後はMCPパスもテストしてください。なぜなら、1つの修正が両方のエントリーポイントに影響を与えるからです。
:::

## モジュール参照

### エントリーポイント

| モジュール | 目的 |
|:-------|:--------|
| `swee.py` | 5段階のパイプラインにおける主要なオーケストレーターおよび`argparse`コマンドラインエントリーポイント。 |
| `server.py` | モデルコンテキストプロトコル（Model Context Protocol, `stdio`）：AIアシスタントにエンジンツールを提供するサーバー。`get_jobs`：解析された履歴書のテキストを返し、アシスタントがその文書を評価する際に使用される。プロフィール情報のキーワードリストではない。 |

### エンジンモジュール

| モジュール | 目的 |
|:-------|:--------|
| `engine/config.py` | インタラクティブなウィザード機能に加えて、YAMLによる読み込み処理および検証が行われます。 |
| `engine/discovery.py` | すべてのエンジン向けのスクレイパーオーケストレーション、申請者追跡システム（ATS）の検出、およびデュプリケーションの排除。 |
| `engine/validator.py` | ソフト404検出機能付きの稼働時間チェック用リンクです。検証不能なリンクは実行状態のまま残ります。 |
| `engine/scorer.py` | 経歴書の項目抽出、パーセンテージによるマッチング（`0.6 * job_cover + 0.4 * resume_cover`）、タグ付け、および各トラックごとのスコアリング。 |
| `engine/enrich.py` | 概要情報の充実、報酬処理、ルーティング管理、およびカスタマイズされたヒントの提供。 |
| `engine/session.py` | ステータスフルなMCPフロー向けに、安定したIDを持つスレッドセーフなカードストア。|
| `engine/report.py` | デフォルトのカードレイアウトPDFで、`report_limit`によって境界が定められており、そのサイズは`max_postings`と`max_cards`のうち小さい方です。スウェープのログ行およびMCP評価ゲートの両方が`report_limit`を呼び出します。 |
| `engine/pdf_builder.py` | `report.style: legacy`用のレガシーテーブルレイアウトPDF。 |
| `engine/exporter.py` | CSV形式およびJSON形式でのデータ出力に加え、レポートPDFファイルのPNG画像化も行われる。スウィープ処理では各ロールの順位が一度決定され、そのリストが各データ出力ツールに渡される。また、空のスウィープ設定であっても要求されたすべてのファイルは正常に書き出される。 |
| `engine/tracking.py` | トラッキング用の列および、以前のエクスポートデータの継続的な読み取り処理。 |
| `engine/docx.py` | DOCX を`python-docx`および`reportlab`を使用してPDF形式に変換し、Microsoft Wordも利用可能なバックアップオプションとする。 |
| `engine/documents.py` | `--convert`用のドキュメント配信機能およびMCPコンバーター。対応フォーマットはDOC、テキスト、Markdown、PDF。 |
| `engine/logging.py` | `logs/`の下にあるオプトインデバッグログ。|
| `engine/cache.py` | クエリとエンジンによってキー付けされたSQLiteスクレイプキャッシュで、有効期限は1時間です。 |
| `engine/circuit_breaker.py` | 連続するソースエラーの数をカウントし、クールダウン中にコールを一時停止します。 |
| `engine/engine_defaults.py` | 共有のデフォルトサイトリストおよびエンジン設定です。サイクルを避けるため、インポートは不要です。 |
| `engine/engines.py` | 3つのオプションエンジン用のアダプターレジストリおよびインストーラー。 |
| `engine/history.py` | 既に報告された求人情報の永続的な記録です。毎日のスキャンでは新しい求人情報のみが報告されます。 |
| `engine/normalize.py` | 生のエンジンデータを共有される投稿用の列に正規化する。 |
| `engine/salary.py` | ボードが構造化された給与情報を省略している場合に、投稿テキストから給与情報を抽出する。 |
| `engine/sweep_config.py` | プロファイル設定に基づいた共有エンジンのデフォルト値が適用されます。 |
| `engine/updater.py` | チェックアウト時にGitベースの更新チェックおよび依存関係の再インストールを行う。 |
| `engine/countries.py` | ISOコードに基づいてキー付けされた国のレジストリ、Indeed、Adzuna、およびロケールルーティング。 |
| `engine/locations.py` | パーシング処理、地名辞書の検索、半径範囲の拡大処理、および位置情報のフィルタリング処理を行います。 |
| `engine/locales.py` | 42カ国のロケールマップおよび各国のタイトルラベル。|
| `engine/sectors.py` | セクターカタログ、エイリアスの拡張処理、除外対象の選定、およびクエリプランナー。 |
| `engine/filters.py` | シフト設定、スケジュール設定、および認証情報のフィルター機能。空の結果が返された場合には処理を中止する仕組みも備わっている。 |
| `engine/backfill.py` | ボディ（本文）が含まれていないトップレベルの求人内容を取得するための処理。 |
| `engine/harvest.py` | 収集されたボードプールおよびその国別タグ。|
| `engine/handoff.py` | Sweepyが読み取れないチャンネル用の事前入力された検索リンク。 |
| `engine/fonts.py` | PDFのフォント解像度。Latin-1以外の文字も含まれます。 |
| `engine/timefmt.py` | レポートファイル名のタイムゾーン設定。 |
| `engine/portfolio.py` | ポートフォリオのソース情報、データの抽出、および各トラックごとの照会処理。 |
| `engine/resolve.py` | 読者アダプター間で共有される、タイトルと企業名のマッチングを支援するツール。 |
| `engine/routing.py` | `jobspy` と `jobdrop` にわたるボードの所有権、学習した歩留まりの上書き、および上限付きの追加取得計画です。 |

### 確定的なソース

| モジュール | 目的 |
|:-------|:--------|
| `engine/sources/__init__.py` | `data/sources/` からのデータの取得およびシードリストの読み込みを行います。 |
| `engine/sources/_common.py` | HTTPヘッダー用の共有ヘルパー、タイトルの事前フィルタリング、およびHTMLからテキストへの変換機能。 |
| `engine/sources/greenhouse.py` | Greenhouseの求人ボード取得ツール。 |
| `engine/sources/ashby.py` | アシュビーの求人板取得ツール。 |
| `engine/sources/lever.py` | Leverの投稿取得ツール。 |
| `engine/sources/workable.py` | 使用可能なウィジェットAPIフェッチャー。 |
| `engine/sources/smartrecruiters.py` | SmartRecruitersの求人情報取得ツール。 |
| `engine/sources/workday.py` | Workday CXS フェッチャー：ページング機能、タイトル検索機能、およびシードローダーを備えています。 |
| `engine/sources/personio.py` | Personio XMLフィード取得ツール。 |
| `engine/sources/recruitee.py` | 「Rekrutee」オファー用のAPIフェッチャー。 |
| `engine/sources/rippling.py` | Rippling Board API フェッチャー。 |
| `engine/sources/builtinnyc.py` | 「Built In NYC」カテゴリのスクレイパー。 |
| `engine/sources/computrabajo.py` | 18のラテンアメリカのサイト向けのComputrabajoフェッチャー。 |
| `engine/sources/locale_boards.py` | 21の国内取引所、各国の規制、および各取引所専用のパーサー。 |
| `engine/sources/world_boards.py` | その他の国や州の掲示板で、それぞれ独自のページ構成となっている。Eluta、Alberta、Bandanaを含め、計17ある。 |
| `engine/sources/africa_boards.py` | MyJobMagは3つのホスト（CareerJunction、Tanitjobs）で提供されています。 |

### エンジンアダプター

| モジュール | 目的 |
|:-------|:--------|
| `engine/adapters/__init__.py` | 各エンジン名をそのアダプタにマッピングするレジストリ。|
| `engine/adapters/base.py` | `ScraperAdapter`は基底クラスであり、`User-Agent`は共有ヘッダーです。また、結果の形状を決定するためのヘルパーファンクションも用意されています。 |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` | LinkedIn、Indeed、Glassdoor、ZipRecruiterを含む4つのプラットフォーム向けのアグリゲーターアダプター。
| `engine/adapters/ats_adapter.py` | `engine/sources/`にある10の雇用主向けリーダー（reader）すべてに対応するアダプター。|
| `engine/adapters/free_api_adapter.py` | 6つのキーレスフィード用のアダプター。 |
| `engine/adapters/keyed_api_adapter.py` | Adzuna、Jooble、USAJobs、Findwork向けのアダプターであり、環境変数による事前チェック（preflight）機能を備えています。 |
| `engine/adapters/hirehunt_adapter.py` | オプションの採用活動支援エンジンアダプター。 |
| `engine/adapters/openroles_adapter.py` | オプションのopenrolesエンジンアダプター。 |
| `engine/adapters/jobdrop_adapter.py` | オプションのjobdropエンジンアダプター。 |

### データ、スクリプト、およびテスト

| パス | 目的 |
|:-----|:--------|
| `data/sources/*.txt` | ボード、企業、組織、カテゴリー用のシードリストです。各行の末尾には投稿数と国のタグが表示される場合があります。 |
| `data/geo/` | `cities.csv`（244カ国にある34,255都市）、`countries.json`（252カ国、5,429の行政区画）、`us_zips.csv`、および`us_cities.csv`。チェックアウト処理ではこれら4つのファイルがすべて含まれます。`tools/fetch_geo_data.py`でこれらを更新します。`--postal <CC>`では、1つの国の郵便データをgitの外部にある`data/geo/postal/<CC>.csv`に書き出します。 |
| `data/sectors/*.yaml` | 23のセクターファイル：タイトル、エイリアス、除外項目、ローカルタイトル、認証情報、およびシフト情報。 |
| `tools/make_sector_profile.py` | 指定した業界に基づいてプロフィールを作成し、記載した雇用主の求人情報を確認します。 |
| `tools/probe_workday_seeds.py` | プローブ`workday_candidates.txt`が応答したデータを記録し、それをボードに表示する。 |
| `tools/probe_openroles_seeds.py` | OpenRoles社の企業一覧を確認する。 |
| `tools/resolve_boards.py` | 企業名をそのATS（Application Tracking System）の情報にマッピングする。 |
| `tools/prune_ats_boards.py` | もはや正しい応答をしないシードデータを削除する。|
| `tools/fetch_geo_data.py` | `data/geo/`にある4つのファイルをダウンロードして再構築し、`--postal <CC>`を使用して各国の郵便データテーブルを1つずつ作成する。|
| `scripts/make_sample.py` | `docs/`に保存されているサンプルレポート用のビルダー。|
| `tests/` | 56個のpytestファイルがあり、それぞれがアダプター、設定情報、国、ドキュメント、docxファイル、エンジン、フィルター、履歴情報、ロケール設定などを扱っている。その他のファイルではログ記録、レポート生成、給与情報、スコアリング処理、セクター情報、サーバー設定、セッション管理、ソースデータの処理などが行われる。|

:::note
`discovery.py`、`exporter.py`、`pdf_builder.py`を変更した場合は専用のテストファイルを追加し、そのファイルを`tests/`に配置する。
:::

## 依存関係

ランタイムパッケージは`requirements.txt`から入手する。ここに記載されているバージョンが使用される。

| パッケージ | バージョン | Sweepyでの役割|
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | クリック可能なリンク付きのスタイリッシュなPDFレポートを生成する。|
| `pymupdf` | 1.28.2 | 経歴書のPDFからテキストを抽出し、PNG形式の画像に変換する。|
| `python-docx` | 1.2.0 | `.docx`にある経歴書データを読み取り、Wordを使用せずにDOCXのテキストをPDF形式に再構築する。|
| `requests` | 2.32.5 | ATS（Application Tracking System）のエンドポイントにアクセスし、各求人リンクが有効かを確認する。|
| `beautifulsoup4` | 4.15.0 | Greenhouse、Lever、Built In NYCからのデータを解析する。|
| `pyyaml` | 6.0.3 | YAMLにあるプロフィールデータを読み取り/書き込む。|
| `questionary` | 2.1.1 | インタラクティブなウィザード機能を実行する。|
| `prompt-toolkit` | 3.0.53 | ウィザード内のインタラクティブなテキスト入力処理を行う。|
| `python-jobspy` | 1.2.0 | LinkedIn、Indeed、Glassdoor、ZipRecruiterをAPI認証なしでスクレイピングする。 |
| `pandas` | 2.2.3 | ポスト内容を構造化し、CSVファイルを生成する。また、JSONによってデータをエクスポートする。 |
| `mcp` | 1.30.0 | Model Context Protocolサーバーを実行します。 |
| `anyio` | 4.12.1 | 非同期のMCPトランスポートを実行する。 |
| `tzdata` | 2026.5 | Windows上でIANAゾーンデータベースを提供するため、`export.timezone`は`America/New_York`のような名前を受け付けます。 |

`requirements.txt` Wordを使用してPDFを生成する場合は`docx2pdf`のコメントを解除する。

- `docx2pdf` (0.5.2、オプション) Windows上でMicrosoft Wordを使用してDOCXのデータをPDF形式に変換する。SweepyはマシンにMicrosoft Wordがインストールされている場合にこの機能を呼び出す。

:::note
`mcp`は意図的に1.xバージョンのままとなっています。2.x SDKは2026-07-28以降のプロトコルにのみ対応しています。`server/discover`を試みた後に`initialize`のハンドシェイクに切り替えるクライアントは`-32022`エラーを受け取ります。VS CodeのCopilotもこのフォールバック処理に従います。
:::

:::tip
`pandas` 目的として2.xバージョンを維持している。Pandas 3.xの動作にはPython 3.11以上が必要だが、CI（Continuous Integration）環境ではまだPython 3.10がテスト対象となっている。
:::

### 開発パッケージ（`requirements-dev.txt`）

| パッケージ | バージョン | 機能 |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | `tests/`内でテストスイートを実行する。 |
| `pytest-cov` | 7.1.0 | `swee.py`、`server.py`、`engine/scorer.py`のカバレッジを報告する。 |
| `ruff` | 0.17.0 | コードをチェックし、インポート内容を整理する。 |
| `tomli` | 2.2.1 | Python 3.10のテスト実行に必要なサプライ品（Supplies）`tomllib` |

```bash title="ターミナル"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## 必要要件およびサポートされているPythonバージョン

| 項目 | 詳細 |
|:-----|:-------|
| Pythonの最低バージョン | SweepyはPython 3.10以上が必要であり、すべてのモジュールでは3.10のシンタックスが使用されている。 |
| テスト対象範囲 | `.github/workflows/ci.yml`のCIワークフローではUbuntu上でPython 3.10、3.11、3.12が実行される。 |
| チェック対象のルール | `pyproject.toml`ではruff`target-version = "py310"`が設定されている。新しいバージョン専用の構文はチェックに失敗する。 |
| 行の長さ | ruffでは行の長さを100文字に制限し、`E501`の設定は無視される。 |
| CIステップ | このジョブでは、必要なファイルの両方をインストールした後、`ruff check .`を実行し、その後`pytest`を実行します。 |

:::note
`pyproject.toml`は`requires-python = ">=3.10"`を宣言しているため、インストール時に古いインタプリタは使用できません。CIの設定とruffのルールによってテスト対象範囲が決まります。Python 3.13も実際には動作しますが、この範囲外です。
:::

:::caution[Python 3.13]
`pymupdf`パッケージは、事前にビルドされたwheelファイルが存在しない場合にソースからコンパイルすることができる。[Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)をインストールし、依存関係をインストールする前に**「Desktop development with C++」**のワークロードを選択してください。
:::

## リポジトリの構造

```text title="リポジトリのレイアウト"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Employer, Computrabajo, national, and world board readers
engine/adapters/     Engine adapters
data/sources/        Seed lists for each reader
data/geo/            Gazetteer, country registry, and postal tables
data/geo/postal/     Per-country postal tables, built by --postal <CC>
data/sectors/        Sector files: titles, aliases, local titles, filters
tools/               Seed probes, geo refresh, and sector profile builder
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

`server.py`内のツールの情報を変更した場合は、同じコミットで[MCPツールの参照](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-tool-reference.md)も更新してください。
