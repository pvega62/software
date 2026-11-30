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
| 2. ロールの発見 | `engine/discovery.py` | クエリアグリゲーターが`python-jobspy`を通じて各プラットフォームを分類する。 |
| 2. ロールの検索 | `engine/sources/` | 公開エンドポイントからGreenhouse、Ashby、Lever、Workable、Built In NYCのボードデータを取得する。|
| 2. 重複データの除去 | `swee.py` | アグリゲーターとソースの結果を各ジョブリンクごとに1枚のカードに統合する。|
| 3. URLの検証 | `engine/validator.py` | HTTP `HEAD`リクエストと`GET`フォールバックを使用して各リンクをチェックし、不要な投稿を削除する。|
| 4. 経歴書とのマッチング評価 | `engine/scorer.py` | 投稿内容と経歴書の用語を抽出し、要件やキーワードの一致度を評価する。書面による回答が必要な投稿にはタグを付ける。|
| 5. 経歴書情報のルーティング | `engine/enrich.py` | 用語の一致度が最も高い経歴書情報を選択し、対応するバッジの色を割り当てる。|
| 5. カードの詳細表示 | `engine/enrich.py` | カードの要約、給与情報、カスタマイズされたヒントテキストを生成する。|
| 5. カードのPDF出力 | `engine/report.py` | デフォルトで1ページに6枚のカードを表示し、ページ数を返す。|
| 5. レガシーテーブルPDF | `engine/pdf_builder.py` | プロファイル設定によってテーブルのレイアウトが表示されます（`report.style: legacy`）。 |
| 5. データのエクスポート | `engine/exporter.py` | CSVおよびJSONファイルを生成する。リクエストに応じてPNG画像をレスタライズする。|
| 5. ジョブの追跡 | `engine/tracking.py` | 追跡用の列を追加し、以前のエクスポートデータを読み込んで入力した値を再利用する。|

`engine/session.py` | ステートフルモデルコンテキストプロトコル（MCP）のフローにおいてカードデータを保持する。各ジョブリンクの安定したハッシュ値でカードを管理する。

### 変更を加える場所

| あなたは変更したいと思っています。 | Start in |
|:-------------------|:---------|
| 仕事の情報源またはそのエンドポイント | `engine/sources/`、および`data/sources/`内にあるシードリスト |
| スコアの比較方法 | `engine/scorer.py` |
| カードに表示される内容 | `engine/enrich.py`、その後 `engine/report.py` |
| リンクのチェック方法 | `engine/validator.py` |
| コマンドラインフラグ | `swee.py` |
| MCP ツール | `server.py` |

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
| `engine/discovery.py` | `python-jobspy`用のスクレイパー処理、申請者追跡システム（ATS）の検出、重複データの除去。|
| `engine/validator.py` | リンクの稼働状況チェックおよびソフト404エラーの検出。検証不能なリンクは処理を続行する。|
| `engine/scorer.py` | 履歴書からの情報抽出、パーセンテージマッチング、タグ付け、各項目のスコアリング。|
| `engine/enrich.py` | 概要表示用のカードデータの充実処理、給与情報の表示、トラックのルーティング、カスタマイズされたヒントの提供。|
| `engine/session.py` | スレッドセーフなカードストレージ機能。MCPフローにおいて安定したIDを使用。|
| `engine/report.py` | デフォルトのカードレイアウト用PDFファイル。|
| `engine/pdf_builder.py` | `report.style: legacy`用のレガシーなテーブルレイアウトPDFファイル。|
| `engine/exporter.py` | CSVおよびJSON形式でのデータ出力、報告書PDFのPNG画像化処理。|
| `engine/tracking.py` | トラッキング用の列および、以前のエクスポートデータの継続的な読み込み処理。|
| `engine/docx.py` | DOCXを使って`python-docx`および`reportlab`と共にPDF形式に変換し、Microsoft Wordでも閲覧可能にする。|
| `engine/documents.py` | `--convert`向けのドキュメント配信処理およびMCPコンバーターの使用。対応フォーマットはDOC、テキスト、Markdown、PDF。|
| `engine/logging.py` | `logs/`でオプションとしてデバッグログを記録する。|
| `engine/cache.py` | クエリ内容とエンジン設定に基づいてSQLiteからデータをスクレイピングし、キャッシュする。キャッシュの有効期限は1時間。|
| `engine/circuit_breaker.py` | 絶え間ないソースエラーの発生回数をカウントし、冷却期間中は呼び出しを一時停止する。|
| `engine/engine_defaults.py` | 共通のデフォルトサイトリストおよびエンジン設定です。サイクルを避けるため、インポートは不要です。 |
| `engine/engines.py` | hirehunt、openroles、apify、jobdropエンジン用のアダプターレジストリおよびインストーラー。|
| `engine/history.py` | 既に報告された求人情報の永続的な記録。毎日のスキャンでは新規の求人情報のみを報告する。|
| `engine/normalize.py` | 生のエンジンデータを共有された投稿用の列に正規化する。|
| `engine/salary.py` | ボードが構造化された給与情報を省略している場合、投稿テキストから給与情報を抽出する。|
| `engine/sweep_config.py` | プロフィール設定に共有されたエンジンのデフォルト値を適用する。|
| `engine/updater.py` | チェックアウト時のGitベースの更新チェックおよび依存関係の再インストール。|

### 定型的なソースコード（Deterministic sources）

| モジュール（Module） | 目的（Purpose）|
|:-------|:--------|
| `engine/sources/__init__.py` | `data/sources/`からのデータ取得およびシードリストの読み込みを行うフェッチャー（Fetcher）。|
| `engine/sources/_common.py` | HTTPのヘッダー処理、タイトルの事前フィルタリング、およびHTMLからテキストへの変換を行うための共通ヘルパーモジュール（Shared helpers）。|
| `engine/sources/greenhouse.py` | グリーンハウス（Greenhouse）の求人情報取得用フェッチャー。|
| `engine/sources/ashby.py` | アシュビー（Ashby）の求人情報取得用フェッチャー。|
| `engine/sources/lever.py` | レバー（Lever）の求人情報取得用フェッチャー。|
| `engine/sources/workable.py` | ワークアブル（Workable）ウィジェット用APIの取得モジュール。|
| `engine/sources/builtinnyc.py` | 「Built In NYC」カテゴリのスクレイパーモジュール。|

### エンジンアダプター（Engine adapters）

| モジュール（Module） | 目的（Purpose）|
|:-------|:--------|
| `engine/adapters/__init__.py` | 各エンジン名をそのアダプタにマッピングするレジストリ。|
| `engine/adapters/base.py` | `ScraperAdapter` 基礎クラス、共通の`User-Agent`ヘッダー、および結果の形状を処理するヘルパーファンクション。|
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` LinkedIn、Indeed、Glassdoor、ZipRecruiter向けのアグリゲーターアダプター。|
| `engine/adapters/ats_adapter.py` | `engine/sources/`内の決定的なATSフェッチャーを上書きするアダプタ。|
| `engine/adapters/hirehunt_adapter.py` | オプションとして利用可能なhirehuntエンジンアダプタ。|
| `engine/adapters/openroles_adapter.py` | オプションとして利用可能なopenrolesエンジンアダプタ。|
| `engine/adapters/apify_adapter.py` | オプションとして利用可能なApifyアクターアダプタ。|
| `engine/adapters/jobdrop_adapter.py` | オプションとして利用可能なjobdropエンジンアダプタ。|

### データ、スクリプト、テスト

| パス | 目的|
|:-----|:--------|
| `data/sources/*.txt` | ボード、企業、組織、カテゴリ用のシードリスト。|
| `scripts/make_sample.py` | `docs/`に保存されているサンプルレポートを生成するためのビルダー。|
| `tests/` | pytestスイートで、各機能領域ごとにファイルが分かれている：アダプター、設定、ドキュメント、docxファイル、エンジン、データの処理、履歴記録、ログ記録、レポート作成用のファイルなど。その他にも給与情報、スコアリング機能、サーバー処理、セッション管理、ソースコード、追跡機能、更新処理、検証処理用のファイルがある。|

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
| `beautifulsoup4` | 4.15.0 | Greenhouse, Lever, Workable, Built In NYCからのデータを解析する。|
| `pyyaml` | 6.0.3 | YAMLのプロフィール情報を読み取り/書き込む。|
| `questionary` | 2.1.1 | インタラクティブなウィザードの質問処理を行う。|
| `prompt-toolkit` | 3.0.53 | ウィザードのインタラクティブなテキスト入力を処理する。|
| `python-jobspy` | 1.2.0 | LinkedIn、Indeed、Glassdoor、ZipRecruiterからデータをスクレイピングする（API認証不要）。|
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

```bash title="Terminal"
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
`pymupdf`パッケージは、事前にビルドされたバイナリ（wheel）が存在しない場合でもソースからコンパイルすることができます。[Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)をインストールし、依存関係をインストールする前に「Desktop development with C++」ワークロードを選択してください。
:::

## リポジトリの構成

```text title="Repository layout"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Deterministic ATS fetchers
engine/adapters/     Aggregator and optional engine adapters
data/sources/        Seed lists for each fetcher
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

`server.py`内のツールの設定を変更した場合は、同じコミットで[MCPツールの参照情報](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-tool-reference.md)も更新してください。
