# 並列クラウドおよび AI オブザーバビリティを始める前に

> Datadog ログパイプラインと Galileo 大規模言語モデル（LLM）オブザーバビリティを扱うための前提条件、ツール、背景情報。

パイプラインとオブザーバビリティの作業に必要なツールを準備します。Datadog のログ取り込みを設定します。Galileo で大規模言語モデルの呼び出しをトレースします。どちらのツールも使用できます。

## 対象となるワークフロー

このセクションには 2 つのワークフローがあります。

1. **Datadog による運用ログの取り込みとルーティング**

   - クラウドアプリから JSON ログを収集します。Datadog Log Ingestion API を使用します。パイプラインプロセッサを適用します。データを下流の送信先に振り分けます。

2. **Galileo による LLM のトレースと評価**

   - AI サービスに Galileo を追加します。呼び出しのトレースとスパンを記録します。

ドキュメントは推奨の順序で進めてください。

1. **[イベントストリームとオブザーバビリティパイプライン](https://pvega62.github.io/software/ja/docs/data-pipelines/concept-observability-pipelines.md)**。概念的なアーキテクチャと、Datadog と Galileo が連携する仕組みを確認します。
2. **[Datadog Log Ingestion API を使用したイベントの送信](https://pvega62.github.io/software/ja/docs/data-pipelines/api-ingest-stream.md)**。エンドポイントのパラメータ、認証、ペイロードのスキーマを学びます。
3. **[クラウドアプリのログをパイプラインにルーティングする](https://pvega62.github.io/software/ja/docs/data-pipelines/route-cloud-app-logs-guide.md)**。実践ガイドに従って、サンプルアプリのログを送信し、確認します。

## 必要なツール

### Datadog のログ取り込み
- **cURL または [Postman](https://www.postman.com/)** は、Datadog Log Ingestion API に API リクエストを送信します。
- **ターミナルまたはシェル** は、macOS、Linux、Windows PowerShell で動作します。
- **`jq`** は、送信前に JSON ペイロードを検証します。このツールは任意ですが、推奨します。

### Galileo による大規模言語モデルのトレース
- **Python 3.9 以降** または **Node.js 18 以降** は Galileo SDK をサポートします。
- **`pip` または `npm`** は SDK をインストールします。

**Python**

```bash
pip install galileo
```

**TypeScript**

```bash
npm install galileo
```

- **コードエディタ** は [VS Code](https://code.visualstudio.com/download)、[Cursor](https://www.cursor.com/)、[Antigravity](https://antigravity.google/) をサポートします。

## 必要な認証情報

### Datadog
| 認証情報 | 確認場所 |
|---|---|
| **API キー** | Datadog → **Organization Settings** → **API Keys** |
| **Datadog サイトアドレス** | リージョンによって異なります。米国では `datadoghq.com` を使用します。EU では `datadoghq.eu` を使用します。[Datadog サイト](https://docs.datadoghq.com/getting_started/site/) を参照してください。 |

### Galileo
| 認証情報 | 確認場所 |
|---|---|
| **API キー** | [app.galileo.ai](https://app.galileo.ai) → **Settings** → **API Keys** |
| **プロジェクト名** | Galileo で新しいプロジェクトを作成するときに設定します。 |
| **ログストリーム名** | 環境ごとに定義します（`dev`、`staging`、`production` など）。 |

:::note
詳細は Galileo ドキュメントの [プロジェクトキーを確認する](https://v2docs.galileo.ai/references/faqs/find-keys) を参照してください。
:::

## 対象読者

| ペルソナ | 主な用途 |
|---|---|
| **プラットフォームエンジニア** | Datadog ログパイプラインを構築し、保守します |
| **サイトリライアビリティエンジニア（SRE）と DevOps** | ログを正規化し、ノイズを減らし、ルーティングとアラートを設定します |
| **AI および機械学習（ML）エンジニア** | LLM サービスを計測し、Galileo でモデル品質を評価します |
| **セキュリティエンジニア** | 監査ログと認証ログをセキュリティ情報およびイベント管理（SIEM）の送信先に振り分けます |
| **開発者** | インフラの深い知識がなくても、アプリログを送信し、大規模言語モデルの呼び出しをトレースします |

## 前提知識

このドキュメントは次を前提としています。

- JSON の基本知識
- コマンドラインの実行に慣れていること
- ログ、イベント、メトリクスに関する一般的な理解
- クラウドまたはマイクロサービス環境に関する知識

実践ガイドでは POST リクエストを手順ごとに説明します。

## 概念モデル

ワークフローは 2 つのトラックを使用します。

**Diagram**

```mermaid
flowchart LR
    A["クラウドアプリ"] -->|HTTP POST| B["Datadog<br/>ログ取り込み API"]
    B --> C["パイプライン<br/> • パース<br/> • エンリッチ<br/> • ルーティング"]
    C --> D{{"送信先<br/> • S3<br/> • SIEM<br/> • アラート"}}

    A -->|Galileo SDK| E["Galileo<br/>ログストリーム"]
    E --> F["評価<br/>エンジン"]
    F --> G{{"メトリクスと<br/>評価"}}
```

**ASCII**

```text title="ASCII diagram"
       [Cloud App]
      /           \
|HTTP POST|   |Galileo SDK|
     v               v
 [Datadog]       [Galileo]
 [Ingest API]    [Log Stream]
     |               |
     v               v
 [Pipeline]     [Evaluation]
 (Parse, Enrich,  [Engine]
     Route)          |
     |               v
     v          [Metrics and]
[Destinations]  [Evaluation]
  (S3, SIEM,
    Alerts)
```

Datadog はログを収集します。エラーを記録します。アラートを振り分けます。

Galileo は AI データを収集します。モデルの入力を記録します。モデルの出力を記録します。速度を測定します。出力品質を採点します。

この 2 つのツールを組み合わせると、現代のクラウドアプリをエンドツーエンドでカバーできます。
