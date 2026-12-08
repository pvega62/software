# 『はじめに』

> MarkdownおよびMDX形式のソフトウェアドキュメントサンプル集。開発者ガイド、手書きのAPIリファレンス、Sweepy製品ドキュメントを含む。

## 私のテクニカルライティングポートフォリオへようこそ

このポートフォリオは、6つのプロジェクトにわたる開発者向けガイド、API リファレンス、ケーススタディを扱っています。各ページにはリポジトリ内に Markdown または MDX のソースファイルがあり、表示結果とソースを比較できます。

## ポートフォリオナビゲーション

実行物の種類や分野別にサンプルを閲覧できます：

### 開発者およびシステムガイド
- [Google Chromeにテーマをインストールして適用する方法](/docs/google-chrome-theme-installation)。インタラクティブなUIタブやレスポンシブなレイアウトを特徴とした、ブラウザカスタマイズの手順説明。
- [Writageを使ったMicrosoft WordからGitHub Wikiへのワークフロー](/docs/word-github-wiki-writage)。Word内でMarkdownを記述し、GitHub Desktopを使ってWikiの変更内容をコミットする方法のガイド。
- [Postmanを使ってStripe APIに接続する方法](/docs/stripe-api/using-postman)。Postmanで認証を行いAPIリクエストを送信するためのガイド。
- [Postmanモックサーバーの作成](/docs/data-pipelines/creating-postman-mock-server)：Webhookの統合やAPIスキーマをテストするためのモックサーバーの設定方法に関する実践的なチュートリアルです。
- [クラウドアプリのログをパイプラインに送信する方法](/docs/data-pipelines/route-cloud-app-logs-guide)。クラウドアプリのテレメトリデータを取り込み、フィルタリングするための運用手順です。
- [オブジェクトデータの取得方法](/docs/typescript-tutorial/sui-data-fetcher)。Sui TypeScript SDKを使用したRPCリードクエリに関するチュートリアルです。
- [トランザクションの送信方法](/docs/typescript-tutorial/write-transaction-tutorial)。プログラマブルなトランザクションの署名および送信に関する開発者向けガイドです。

### Sweepyのジョブ検索機能に関するドキュメント
[Sweepy](https://github.com/pvega62/sweepy)は、42カ国79の求人ボードで応募者追跡システムや求人情報サイトを検索し、各求人情報を履歴書と照合してランキングを付けます。このオープンソースのPythonプロジェクトには、16ページ分のドキュメントセットが含まれています。このドキュメントセットには、インストール、プロファイル設定、23の職種分野、およびPDFまたはCSV形式でのデータ出力方法が記載されています。また、AIアシスタントからスキャンを実行するModel Context Protocol（MCP）サーバーについても解説しています。

#### はじめに
- [Sweepyについて](/docs/sweepy/intro)。Sweepyの機能、パイプラインの各ステージ、および履歴書の評価方法について説明します。
- [Sweepyのインストール方法](/docs/sweepy/installation)。Windows、macOS、LinuxでのPython、Git、リポジトリの設定方法について解説します。
- [Sweepyの設定方法](/docs/sweepy/setup)。設定ウィザードまたはYAMLファイルを使用して検索プロフィールを作成します。
- [初回のスキャンの実行方法](/docs/sweepy/first-sweep)。プロフィールの作成から結果の確認までの手順を説明します。

#### 結果の読み方
- [結果の解釈方法](/docs/sweepy/understanding-results)。PDFファイルの構造、マッチ率、求人情報のバッジ、CSVファイル内の追跡情報について説明します。
- [「アメリカ国外でのSweepyの結果を信頼できますか？」](/docs/sweepy/locale-caveats)。現地市場の設定や、海外でのスキャン範囲を定めるカバレッジの限界について説明しています。
- [履歴書のフォーマットとスコアリングの仕組み](/docs/category/resumes-and-match-scores)。履歴書の解析方法および、履歴書からマッチ率までのスコアリングプロセスについて解説。
- [Sweepyが履歴書をどのように評価するか](/docs/sweepy/guides/scoring-and-limits)。各スコアの算出方法や、スコアでは測定できない項目について説明。

#### 参考情報と連携機能
- [Sweepyのコマンドと設定の参考情報](/docs/category/command-and-configuration-reference)。使用可能なすべてのコマンド、プロファイル設定、対応する求人ソースの一覧。
- [職種セクター](/docs/sweepy/reference/sectors)。23のSOCベースのセクターファイルと、それらに含まれる190のクエリおよび1,005の役職名を網羅しています。
- [SweepyのMCP統合](/docs/sweepy/reference/mcp-integration)。内蔵のMCPサーバーをAntigravity、Claude Desktop、VS Codeに接続する方法。
- [Sweepy MCPツールの詳細](/docs/sweepy/reference/mcp-tool-reference)。17種類のツールの仕様、パラメータ、返却されるデータについての記録。

[Sweepyのドキュメントインデックス](/docs/category/automated-job-search-with-sweepy)。インストール方法、初回の処理手順、開発者向けのメモ、ユーザーインターフェースのケーススタディなど、すべてのページをまとめたもの。

### APIリファレンス
- [Stripe API](/docs/category/stripe-api)。決済インフラに関する詳細な参考資料。各エンドポイントごとにページが用意されており、概念やクイックスタートの情報も別途掲載。
- [バランスの取れたAPI設計](/docs/category/balance-apis)
  - [支払いインテントAPI](/docs/category/payment-intent-apis)
  - [返金API](/docs/category/refund-apis)
- [Blüdhaven Pets API](/docs/platform-api/intro)：企業向けのペット管理システムで、自治体によるライセンス発行や小売在庫管理を行う機能を提供しており、OpenAPI 3.1規格に準拠したドキュメントが用意されている。
  - [インタラクティブなAPIリファレンス](/docs/platform-api/reference)
  - [ドメインモデル](/docs/platform-api/domain-model)
  - [認証とアクセス範囲](/docs/platform-api/authentication)
  - [エラーや問題の詳細](/docs/platform-api/errors)
  - [ページネーション](/docs/platform-api/pagination)
  - [レートリミットとバックオフ処理](/docs/platform-api/rate-limits)
  - [バージョニングと変更ポリシー](/docs/platform-api/versioning)
  - [Webhookと署名処理](/docs/platform-api/webhooks)
  - [テスト用リクエストの送信方法](/docs/platform-api/test-requests)
  - [トラブルシューティング手順](/docs/platform-api/troubleshooting)
  - [ペットの引き取り予約処理と並行処理の仕組み](/docs/platform-api/holds-and-concurrency)
  - [料金と返金](/docs/platform-api/fees-and-refunds)
  - [コンプライアンスとライセンス](/docs/platform-api/compliance-and-licensing)
- [DatadogログインストージョンAPI](/docs/data-pipelines/api-ingest-stream)：バッチテレメトリデータを送信するためのストリーミングAPI
- Sui TypeScript SDKリファレンス
  - [`SuiClient.getObject`](/docs/typescript-tutorial/api-reference/api-get-object)
  - [`SuiClient.multiGetObjects`](/docs/typescript-tutorial/api-reference/api-get-multi-objects)
  - [`SuiClient.getOwnedObjects`](/docs/typescript-tutorial/api-reference/api-get-owned-objects)

### アーキテクチャおよび概念的ドキュメント
- [Stripe APIの概要](/docs/stripe-api/intro)：支払いライフサイクル、キー、再試行、ページネーション、バージョニングの概念的な概観
- [Stripe APIの仕組み](/docs/category/concepts)：Stripe内での資金の流れ、各エンドポイントの共通動作（認証、 idempotency、エラー処理、ページネーション、バージョニング、テストモード）
- [Stripe APIクイックスタート](/docs/category/quickstart)：カード決済の受け付けから検証済みWebhookによる注文の履行までのエンドツーエンドの手順
- [イベントストリームと可視化パイプライン](/docs/data-pipelines/concept-observability-pipelines)：ストリーム処理、エッジルーティング、データ変換のアーキテクチャ的な概要
- [クラウドとAI向けの並列可視性](/docs/data-pipelines/before-you-begin)：企業システム向けのログルーティングモデルを比較するアーキテクチャガイド。
- [SuiClient](/docs/typescript-tutorial/sui-client-concept)：分散型RPCクライアントが状態クエリをどのようにルーティングするかを説明する。

### コミットメッセージとプルリクエスト
- [F順の配列におけるprotobufの往復通信の修正](/docs/cm-pr/numpy-f-ordered-arrays)：宿題での実践例からのコミットメッセージとプルリクエストの説明。関連するパッチも再現されている。
- [JAX環境下でak.meanを微分可能にする](/docs/cm-pr/ak-mean-jax)：宿題での実践例からのコミットメッセージとプルリクエストの説明。関連するパッチも再現されている。

### ケーススタディ
- [AIドキュメントアシスタントArtieの設計](/docs/artie-case-study)。プロンプトエンジニアリング、OWASPLLMセキュリティ、およびRAG検索アーキテクチャを分析したエンジニアリングケーススタディ。
- [「92%」が異なる意味を持つとき](/docs/sweepy/case-study)：Sweepyのターミナルインターフェースにおけるスコアラベル、ステータス表示、プロンプトヒントに関するUXライティングケーススタディ。

これらのドキュメントの原始Markdownソースを確認するには、**[GitHubリポジトリ](https://github.com/pvega62/software/tree/main/docs/raw-md-files)**を閲覧してください。

## 「Docs-as-Code」ワークフロー
- VS CodeおよびAntigravityを使用したMarkdownおよびMDXの執筆
- Valeによる文章およびスタイルガイドのチェック
- DeepLおよびLaraを使用した国際化と翻訳
- Mermaidを用いたシステムアーキテクチャ図の作成
- コマンドラインツールおよびそのMCPサーバーのリリースごとに製品ドキュメントの作成
- GitおよびGitHubを利用したバージョン管理と協同コードレビュー
- PostmanおよびSwagger/OpenAPIを用いたAPIの探索と検証
- 共有スキーマを使用したOpenAPI 3.1コントラクトの作成およびScalarによるレンダリング
- Docusaurusを用いた継続的なデプロイメント

## テクニカルスタック
- **Docusaurus**: 静的なサイト、ナビゲーションサイドバー、およびローカライズされたバージョンの生成
- **VS Code**: MarkdownおよびMDXの編集に使用される主要なエディタ
- **Postman**: APIエンドポイントの検証およびリクエスト/レスポンス例の生成
- **OpenAPI 3.1およびScalar**: Blüdhaven Petsのコントラクトの定義およびインタラクティブな3パネルレファレンスとしてのレンダリング
- **Vale**: 技術的な文章をチェックし、Google Developer Documentationのガイドラインに準拠させます。
- **GitおよびGitHub**: ブランチ上の変更を追跡し、サイトをデプロイします。
- **Mermaid**: フローチャートやデータパイプラインの図を生成します。
- **PythonおよびMCP**: Sweepyスキャンエンジンを実行し、それをAIアシスタントに接続するツールサーバーを運用します。
- **DeepLおよびLara**: ドキュメントを他言語に自動翻訳します。

各ページには同じリポジトリ内にMarkdownまたはMDXファイルが存在します。生成された出力と元のテキストを比較します。

> > すべてのサンプルは、研究・起草から実際の出力へのテスト、レビュー、そして公開まで、同じプロセスに従います。
