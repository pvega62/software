# Sweepy開発者リファレンス

> Sweepyの各パイプラインステージをそれを実行するモジュールにマッピングし、そのモジュールの一覧、依存関係、およびサポートされているPythonバージョンを確認します。

SweepyはシンプルなPythonプロジェクトとして動作しており、このページでは各パイプラインステージがどのモジュールによって実行されているかを示しているため、変更を加えるべき場所がわかります。

## 対象読者

Sweepyのコードを変更したり、ジョブソースを追加したい場合はこのページを読んでください。レビュアーはこのページを参考にしてプルリクエストを処理できます。このページでは内部構造（モジュール、依存関係、Pythonのバージョン）のみについて説明しています。

:::tip
スウィープ処理を実行したい場合はこのページをスキップしてください。[インストール](https://pvega62.github.io/software/ja/docs/sweepy/installation.md)から始めてください。
:::

## パイプラインのステージとモジュール

`swee.py`は順番に5つのステージを実行します。ターミナルでは、各ステージが`[1/5]`から`[5/5]`までとして表示されます。

| ステージ | モジュール | 機能 |
|:------|:-------|:-------------|
| 1. プロフィールの読み込み | `engine/config.py` | プロフィールを読み込み、検証します。同じモジュール内にあるウィザードがプロフィールを作成します。 |
| 1. 場所の解決 | `engine/countries.py`, `engine/locations.py` | `search.country`から国を、または場所名を読み取り、設定した場所、半径、地名辞書からエリアフィルターを構築する。 |
| 1. タイトルの計画 | `engine/sectors.py`, `engine/locales.py` | `search.sectors`をクエリおよび認識タイトルに変換し、その後プロファイル国のローカルタイトルを追加する。 |
| 2. ロールの発見 | `engine/discovery.py` | 有効化されたエンジンを実行し、各プラットフォームを分類する。 |
| 2. 雇用主ボードの読み取り | `engine/sources/` | 公開エンドポイントから10件の雇用主リーダーを取得し、シードファイル内の国タグを適用する。 |
| 2. 国別ボードの読み取り | `engine/sources/locale_boards.py` | 各市場ごとに1サイトとなる21の国別ボードを読み取ります。ブロックはデフォルトでオフです。 |
| 2. キー付きサービスの読み取り | `engine/adapters/keyed_api_adapter.py` | 環境変数キーからAdzuna、Jooble、USAJobs、Findworkをクエリする。 |
| 2. 重複排除 | `swee.py` | 結果を各求人リンクごとに1枚のカードに統合する。 |
| 2. 場所によるフィルタリング | `engine/locations.py` | 国ゲートおよびエリアフィルターを適用する。`unknown_location`が読めない行を決定する。 |
| 2. 欠落している本文の取得 | `engine/backfill.py` | 本文がないまま到着した上位ロールの投稿テキストを読み取り、`backfill_limit`で範囲を制限する。 |
| 2. シフトおよび資格によるフィルタリング | `engine/filters.py` | プロファイルが条件を設定した場合にのみ投稿を除外し、フィルターによってスイープが空になる場合は取り消す。 |
| 3. URLの検証 | `engine/validator.py` | HTTP `HEAD`リクエストと`GET`フォールバックを使用して各リンクをチェックし、不要な投稿を削除する。|
| 4. 履歴書に対するスコアリング | `engine/scorer.py` | 投稿項目と履歴書項目を抽出し、その後`0.6 * job_cover + 0.4 * resume_cover`をスコアリングする。記述式回答を求める投稿にタグを付与する。 |
| 5. 経歴書情報のルーティング | `engine/enrich.py` | 用語の一致度が最も高い経歴書情報を選択し、対応するバッジの色を割り当てる。|
| 5. カードの詳細表示 | `engine/enrich.py` | カードの要約、給与情報、カスタマイズされたヒントテキストを生成する。|
| 5. カードのPDF出力 | `engine/report.py` | デフォルトで1ページに6枚のカードを表示し、ページ数を返す。|
| 5. レガシーテーブルPDF | `engine/pdf_builder.py` | プロファイルが`report.style: legacy`を設定した場合にテーブルレイアウトをレンダリングする。 |
| 5. データエクスポート | `engine/exporter.py` | 同じランク付け済みカードリストから、41のCSV列とJSONファイルを同じ順序で書き出します。リクエスト時にPNGページ画像をラスタライズします。 |
| 5. ジョブ追跡 | `engine/tracking.py` | 8つの追跡列を追加し、以前のエクスポートを読み込むことで、入力した値が再び反映されます。 |
| 5. ハンドオフリンク | `engine/handoff.py` | ブロックされたチャネルごとに、事前に値が埋め込まれた検索リンクを1つ作成します。 |
| 5. レポート時刻 | `engine/timefmt.py` | レポートファイル名のスタンプに`export.timezone`を適用します。 |

`engine/session.py` | ステートフルモデルコンテキストプロトコル（MCP）のフローにおいてカードデータを保持する。各ジョブリンクの安定したハッシュ値でカードを管理する。

### 変更を加える場所

| あなたは変更したいと思っています。 | Start in |
|:-------------------|:---------|
| ジョブソースまたはそのエンドポイント | `engine/sources/`, 加えて`data/sources/`内のシードリスト |
| 新しいナショナルボード | `engine/sources/locale_boards.py` および `LOCALE_SITES` |
| 国別ルーティングまたは場所名 | `engine/countries.py` および `engine/locations.py` |
| セクター、エイリアス、または除外項目 | `data/sectors/` および `engine/sectors.py` |
| ローカルジョブタイトル | `data/sectors/*.yaml`, 次に `engine/locales.py` |
| シフトまたは資格用語 | `engine/filters.py` |
| マッチのスコアリング方法 | `engine/scorer.py` |
| カードに表示される内容 | `engine/enrich.py`, 次に `engine/report.py` |
| リンクがどのようにチェックされるか | `engine/validator.py` |
| コマンドラインフラグ | `swee.py` |
| MCPツール | `server.py` |

:::tip
`server.py`はコマンドラインツールと同じエンジンモジュールをインポートします。エンジンの変更後はMCPパスをテストしてください。なぜなら、1つの修正が両方のエントリーポイントに影響を与えるからです。
:::

## モジュールリファレンス

### エントリーポイント

| モジュール（Module） | 目的（Purpose）|
|:-------|:--------|
| `swee.py` | 5段階のパイプラインにおける主要なオーケストレーターおよび`argparse`コマンドラインエントリーポイント。 |
| `server.py` | 「Model Context Protocol（`stdio`）」サーバーは、AIアシスタントにエンジンツールを提供する。`get_jobs` 解析された履歴書のテキストを返し、アシスタントがその内容を評価する。プロフィール情報のキーワードリストではない。|

### エンジンモジュール

| モジュール（Module） | 目的（Purpose）|
|:-------|:--------|
| `engine/config.py` | インタラクティブなウィザード機能およびYAMLの読み込み・検証処理。|
| `engine/discovery.py` | すべてのエンジン向けのスクレイパーオーケストレーション、Applicant Tracking System（ATS）検出、および重複排除。 |
| `engine/validator.py` | リンクの稼働状況チェックおよびソフト404エラーの検出。検証不能なリンクは処理を続行する。|
| `engine/scorer.py` | 経歴書用語抽出、パーセンテージマッチング（`0.6 * job_cover + 0.4 * resume_cover`）、タギング、およびトラック別スコアリング。 |
| `engine/enrich.py` | 概要表示用のカードデータの充実処理、給与情報の表示、トラックのルーティング、カスタマイズされたヒントの提供。|
| `engine/session.py` | スレッドセーフなカードストレージ機能。MCPフローにおいて安定したIDを使用。|
| `engine/report.py` | デフォルトのカードレイアウトPDFで、`report_limit`、すなわち`max_postings`と`max_cards`のうち小さい方によって境界が定められる。スイープのログ行とMCP評価ゲートはいずれも`report_limit`を呼び出す。 |
| `engine/pdf_builder.py` | `report.style: legacy`用のレガシーなテーブルレイアウトPDFファイル。|
| `engine/exporter.py` | CSVおよびJSONエクスポート、さらにレポートPDFのPNGラスタライズ。スイープは役職を一度ランク付けし、そのリストを各エクスポーターに渡す。また、空のスイープでも要求された各ファイルは依然として書き出される。 |
| `engine/tracking.py` | トラッキング用の列および、以前のエクスポートデータの継続的な読み込み処理。|
| `engine/docx.py` | DOCXを使って`python-docx`および`reportlab`と共にPDF形式に変換し、Microsoft Wordでも閲覧可能にする。|
| `engine/documents.py` | `--convert`向けのドキュメント配信処理およびMCPコンバーターの使用。対応フォーマットはDOC、テキスト、Markdown、PDF。|
| `engine/logging.py` | `logs/`でオプションとしてデバッグログを記録する。|
| `engine/cache.py` | クエリ内容とエンジン設定に基づいてSQLiteからデータをスクレイピングし、キャッシュする。キャッシュの有効期限は1時間。|
| `engine/circuit_breaker.py` | 絶え間ないソースエラーの発生回数をカウントし、冷却期間中は呼び出しを一時停止する。|
| `engine/engine_defaults.py` | 共通のデフォルトサイトリストおよびエンジン設定です。サイクルを避けるため、インポートは不要です。 |
| `engine/engines.py` | 3つのオプションエンジン用のアダプターレジストリおよびインストーラー。 |
| `engine/history.py` | 既に報告された求人情報の永続的な記録。毎日のスキャンでは新規の求人情報のみを報告する。|
| `engine/normalize.py` | 生のエンジンデータを共有された投稿用の列に正規化する。|
| `engine/salary.py` | ボードが構造化された給与情報を省略している場合、投稿テキストから給与情報を抽出する。|
| `engine/sweep_config.py` | プロフィール設定に共有されたエンジンのデフォルト値を適用する。|
| `engine/updater.py` | チェックアウト時のGitベースの更新チェックおよび依存関係の再インストール。|
| `engine/countries.py` | 国レジストリ、およびISOコードでキー付けされたIndeed、Adzuna、およびロケールルート。 |
| `engine/locations.py` | プレース解析、地名辞書、半径拡張、および位置フィルター。 |
| `engine/locales.py` | 42カ国のロケールマップおよびローカルタイトルラベル。 |
| `engine/sectors.py` | セクターカタログ、エイリアス展開、除外プルーニング、およびクエリプランナー。 |
| `engine/filters.py` | シフト、スケジュール、および認証情報フィルターで、空の結果が返った場合に中止するガードを備える。 |
| `engine/backfill.py` | ボディなしで到着した上位ロール向けの投稿テキスト取得。 |
| `engine/harvest.py` | 収集されたボードプールとその国タグ。 |
| `engine/handoff.py` | Sweepy が読み取れないチャネル向けの検索リンクの事前入力。 |
| `engine/fonts.py` | PDF のフォント解像度で、Latin-1 外の記号も含む。 |
| `engine/timefmt.py` | レポートファイル名のタイムゾーン解決。 |
| `engine/portfolio.py` | ポートフォリオソース、ピース抽出、およびトラックごとの照会。 |
| `engine/resolve.py` | リーダーアダプター間で共有されるタイトルおよび企業マッチングヘルパー。 |

### 定型的なソースコード（Deterministic sources）

| モジュール（Module） | 目的（Purpose）|
|:-------|:--------|
| `engine/sources/__init__.py` | `data/sources/`からのデータ取得およびシードリストの読み込みを行うフェッチャー（Fetcher）。|
| `engine/sources/_common.py` | HTTPのヘッダー処理、タイトルの事前フィルタリング、およびHTMLからテキストへの変換を行うための共通ヘルパーモジュール（Shared helpers）。|
| `engine/sources/greenhouse.py` | Greenhouse 求人ボード取得器。 |
| `engine/sources/ashby.py` | Ashby 求人ボード取得器。 |
| `engine/sources/lever.py` | レバー（Lever）の求人情報取得用フェッチャー。|
| `engine/sources/workable.py` | ワークアブル（Workable）ウィジェット用APIの取得モジュール。|
| `engine/sources/smartrecruiters.py` | SmartRecruiters 投稿取得器。 |
| `engine/sources/workday.py` | Workday CXS 取得器で、ページネーション、タイトル検索、およびシードローダーを備える。 |
| `engine/sources/personio.py` | Personio XMLフィードフェッチャー。 |
| `engine/sources/recruitee.py` | Recruitee offers APIフェッチャー。 |
| `engine/sources/rippling.py` | RipplingボードAPIフェッチャー。 |
| `engine/sources/builtinnyc.py` | 「Built In NYC」カテゴリのスクレイパーモジュール。|
| `engine/sources/computrabajo.py` | 18のラテンアメリカサイト向けComputrabajoフェッチャー。 |
| `engine/sources/locale_boards.py` | 21の全国ボード、国ごとのルール、および各ボード用パーサー。 |
| `engine/sources/world_boards.py` | 追加の全国および州レベルボードで、それぞれ独自のページ構造を持つ。合計14件。 |
| `engine/sources/africa_boards.py` | 3つのホスト上のMyJobMag、CareerJunction、およびTanitjobs。 |

### エンジンアダプター（Engine adapters）

| モジュール（Module） | 目的（Purpose）|
|:-------|:--------|
| `engine/adapters/__init__.py` | 各エンジン名をそのアダプタにマッピングするレジストリ。|
| `engine/adapters/base.py` | `ScraperAdapter`ベースクラス、共通の`User-Agent`ヘッダー、および結果形状用ヘルパー。 |
| `engine/adapters/jobspy_adapter.py` | LinkedIn、Indeed、Glassdoor、ZipRecruiterを含む4つのボード向け`python-jobspy`アグリゲーターアダプター。 |
| `engine/adapters/ats_adapter.py` | `engine/sources/`内の10個の雇用主リーダー上のアダプター。 |
| `engine/adapters/free_api_adapter.py` | 6つのキーレスフィード向けアダプター。 |
| `engine/adapters/keyed_api_adapter.py` | Adzuna、Jooble、USAJobs、Findwork向けアダプターで、環境変数によるプレフライトを備える。 |
| `engine/adapters/hirehunt_adapter.py` | オプションとして利用可能なhirehuntエンジンアダプタ。|
| `engine/adapters/openroles_adapter.py` | オプションとして利用可能なopenrolesエンジンアダプタ。|
| `engine/adapters/jobdrop_adapter.py` | オプションとして利用可能なjobdropエンジンアダプタ。|

### データ、スクリプト、テスト

| パス | 目的|
|:-----|:--------|
| `data/sources/*.txt` | ボード、企業、組織、カテゴリのシードリストを設定します。各行は投稿数と国タグで終わることがあります。 |
| `data/geo/` | `cities.csv`（244か国における34,255都市）、`countries.json`（252か国、5,429の下位区分）、`us_zips.csv`、および`us_cities.csv`です。チェックアウトにはこれら4つのファイルすべてが含まれます。`tools/fetch_geo_data.py`がそれらを更新します。`--postal <CC>`が1つの国郵便表をgit外の`data/geo/postal/<CC>.csv`に書き込みます。 |
| `data/sectors/*.yaml` | 23のセクターファイル：タイトル、エイリアス、除外項目、ローカルタイトル、認証情報、およびシフトです。 |
| `tools/make_sector_profile.py` | セクターからプロファイルを構築し、指定した雇用主ボードを検証します。 |
| `tools/probe_workday_seeds.py` | `workday_candidates.txt`をプローブし、応答したボードを書き出します。 |
| `tools/probe_openroles_seeds.py` | OpenRoles企業リストを検証します。 |
| `tools/resolve_boards.py` | 企業名をそのATSボードに解決します。 |
| `tools/prune_ats_boards.py` | もはや応答しないシード行を削除します。 |
| `tools/fetch_geo_data.py` | `data/geo/`内の4つのファイルをダウンロードして再構築し、`--postal <CC>`を使用して1回につき1つの国郵便表を構築します。 |
| `scripts/make_sample.py` | `docs/`に保存されているサンプルレポートを生成するためのビルダー。|
| `tests/` | 56個のpytestファイルで、各エリアごとに1つです。これらはアダプター、設定、国、ドキュメント、docx、エンジン、enrich、フィルター、履歴、ロケール、およびロケールボードを対象としています。さらなるファイルはログ、レポート、給与、スコアラー、セクター、サーバー、セッション、ソース、swee、トラッキング、アップデーター、およびバリデーターを対象としています。 |

:::note
`discovery.py`, `exporter.py`, `pdf_builder.py`を変更した場合は、専用のテストファイルを作成し、そのファイルを`tests/`に配置する。
:::

## 依存関係（Dependencies）

ランタイムパッケージは`requirements.txt`から取得される。記載されているバージョンがそのファイルの内容と一致する。

| パッケージ（Package） | バージョン（Version） | Sweepyでの役割（What it does for Sweepy）|
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | クリック可能なリンク付きのスタイリッシュなPDFレポートを生成する。|
| `pymupdf` | 1.28.2 | 経歴書のPDFからテキストを抽出し、PNG形式に変換する。|
| `python-docx` | 1.2.0 | `.docx`の経歴書を読み取り、Wordを使用せずにDOCXのテキストをPDF形式に再構築する。|
| `requests` | 2.32.5 | ATSエンドポイントにアクセスし、各求人リンクの応答状況を確認する。|
| `beautifulsoup4` | 4.15.0 | Greenhouse、Lever、Workable、およびBuilt In NYCのソースからHTMLを解析します。 |
| `pyyaml` | 6.0.3 | YAMLのプロフィール情報を読み取り/書き込む。|
| `questionary` | 2.1.1 | インタラクティブなウィザードの質問処理を行う。|
| `prompt-toolkit` | 3.0.53 | ウィザードのインタラクティブなテキスト入力を処理する。|
| `python-jobspy` | 1.2.0 | API認証情報なしでLinkedIn、Indeed、Glassdoor、およびZipRecruiterをスクレイピングします。 |
| `pandas` | 2.2.3 | 求人情報を構造化し、CSVやJSON形式で出力する。|
| `mcp` | 1.30.0 | Model Context Protocolサーバーを実行する。|
| `anyio` | 4.12.1 | 非同期のMCPトランスポートを実行する。|
| `tzdata` | 2026.5 | Windows上でIANAゾーンデータベースを提供するため、`export.timezone`は`America/New_York`といった名前を受け付ける。|

`requirements.txt` | 任意のパッケージもリストアップしている。WordでPDFを生成する場合は`docx2pdf`のコメントを解除する。

- | `docx2pdf` (0.5.2、オプション) | Windows上のMicrosoft Wordを通じてDOCXをPDF形式に変換する。SweepyはマシンにMicrosoft Wordがインストールされている場合にこれを実行する。

:::note
`mcp` | 目的として1.xバージョンを維持している。2.x SDKは2026-07-28以降のプロトコルにのみ対応している。`server/discover`を検証した後に`initialize`のハンドシェイクに切り替わるクライアントは`-32022`エラーを受け取る。VS CodeのCopilotもこのフォールバックルーチンに従う。
:::

:::tip
`pandas` | 目的として2.xバージョンを維持している。Pandas 3.xではPython 3.11以上が必要だが、CI環境ではまだPython 3.10がテスト対象となっている。
:::

### 開発用パッケージ（`requirements-dev.txt`）

| パッケージ | バージョン | 機能 |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | `tests/`内でテストスイートを実行する。 |
| `pytest-cov` | 7.1.0 | `swee.py`、`server.py`、`engine/scorer.py`のカバレッジ状況を報告する。 |
| `ruff` | 0.17.0 | コードをチェックし、インポート関連の問題を修正する。 |
| `tomli` | 2.2.1 | Python 3.10のテスト実行に必要な`tomllib`ライブラリを提供する。|

```bash title="ターミナル"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## 必要条件およびサポートされているPythonバージョン

| 項目 | 詳細 |
|:-----|:-------|
| Pythonの要件 | SweepyはPython 3.10以降が必要であり、すべてのモジュールでは3.10のシンタクスが使用されている。 |
| テスト対象範囲 | `.github/workflows/ci.yml`のCIワークフローではUbuntu上でPython 3.10、3.11、3.12が実行される。 |
| チェック対象の規則 | `pyproject.toml`ではruff`target-version = "py310"`が設定されている。より新しいバージョンのみがチェック対象となる。 |
| 行の長さ | ruffでは行の長さが100文字以下でなければならず、`E501`の設定は無視される。 |
| CI（継続的インテグレーション）ステップ | ジョブは必要なファイルをインストールした後、`ruff check .`を実行し、その後`pytest`を実行する。|

:::note
`pyproject.toml`によって`requires-python = ">=3.10"`が宣言されているため、インストール時に古いPythonインタプリタは使用できない。CIの設定とruffの規則によってテスト対象範囲が決定される。Python 3.13は実際には動作するが、この範囲には含まれていない。
:::

:::caution[Python 3.13]
`pymupdf`パッケージは、事前にビルドされたバイナリ（wheel）が存在しない場合にソースからコンパイルすることができます。[Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)をインストールし、依存関係をインストールする前に**“Desktop development with C++”**ワークロードを選択してください。
:::

## リポジトリの構成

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

`server.py`内のツールの設定を変更した場合は、同じコミットで[MCPツールの参照情報](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-tool-reference.md)も更新してください。
