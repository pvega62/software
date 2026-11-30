# DatadogのログインストグーションAPIを使用してイベントを取り込む

> ログデータやイベントデータをDatadogに送信し、処理やパイプライン経由での配信を行うためのAPIリファレンス

このエンドポイントは、構造化データおよび半構造化データの高スループットかつリアルタイムでのインストグーションをサポートします。

このAPIでサポートされている操作：
半構造化されたJSONペイロード。

## 開始する前に：

- Datadog Agentをインストールすることなく、クラウドアプリから直接ログを送信する。
- 入力データに対して、Grok Parser、Remapper、Lookup Processorなどのパイプライン処理ツールを適用する。
- コンテンツに基づいて、ルートログをインデックス、アーカイブ、またはアラート先に送信する。
- このエンドポイントをサンプリング処理やフィルタリングルールと組み合わせることで、インデックス作成のコストを削減する。

:::note
認証情報を管理するには、[Datadog APIおよびアプリケーションキー](https://docs.datadoghq.com/ja/account_management/api-app-keys/)を参照してください。
:::

## はじめる前に

以下のものが準備できていることを確認してください：

- ログのインゲージメント権限を持つ**Datadog APIキー**です。これは**組織設定** → **APIキー**で確認できます。
- ご利用の**Datadogサイトのアドレス**。このアドレスは地域によって異なります：

| 地域 | サイトアドレス |
  |---|---|
| 米国東部 | `datadoghq.com` |
  | US3 West | `us3.datadoghq.com` |
  | US5 Central | `us5.datadoghq.com` |
  | EU | `datadoghq.eu` |
  | AP1 Japan | `ap1.datadoghq.com` |
| AP2 オーストラリア | `ap2.datadoghq.com` |

- `curl` または Postman がインストールされていること。
- JSON 形式で記述されたログペイロード。

## パイプラインの概要

**Diagram**

```mermaid
flowchart LR
    A["クラウドアプリ<br/>またはマイクロサービス"] -->|POST /api/v2/logs| B["Datadog<br/>ログ取り込み API"]
    B --> C["ログパイプライン<br/>• Grok パーサー<br/>• リマッパー<br/>• ルックアッププロセッサ"]
    C --> D["ルーティングエンジン<br/>• フィルター<br/>• インデックス<br/>• サンプリングルール"]
    D --> E{{"送信先<br/>ログエクスプローラー · S3 · SIEM · アラート"}}
```

**ASCII**

```text title="ASCII diagram"
 [Cloud App]      POST /api/v2/logs     [Datadog Log]
 [or Microservice] -------------------> [Ingestion API]
                                               |
                                               v
                                        [Log Pipeline]
                                       (Grok, Remap,
                                           Lookup)
                                               |
                                               v
                                        [Routing Engine]
                                       (Filters, Indexes,
                                             Rules)
                                               |
                                               v
                                        { Destinations }
                                       (Explorer, S3,
                                        SIEM, Alerts)
```

## 取り込みエンドポイント

POST `https://http-intake.logs.{dd_site}/api/v2/logs`

`{dd_site}` をお客様の地域のサイトアドレス（例：`datadoghq.com` または `ap2.datadoghq.com`）に置き換えてください。

### リクエストヘッダー

| ヘッダー | 値 | 必須 | 説明 |
|---|---|---|---|
| `DD-API-KEY` | `<your_api_key>` | はい | Datadog API キー |
| `Content-Type` | `application/json` | はい | ペイロード形式 |
| `Content-Encoding` | `gzip` | オプション | 圧縮ペイロード形式。大量データの処理に推奨されます。 |

### リクエストボディ

リクエストボディは、1つ以上のログオブジェクトからなる JSON 配列です。各ログオブジェクトには以下のフィールドが含まれます：

| フィールド | タイプ | 必須 | 説明 |
|---|---|---|---|
| `message` | 文字列 | はい | ログメッセージの内容 |
| `ddsource` | 文字列 | 推奨 | ログの出典となったテクノロジーの名称（例：`python` または `nginx`） |
| `ddtags` | 文字列 | オプション | コンマで区切られたタグ（例：`env:prod,team:payments`） |
| `hostname` | 文字列 | オプション | ログを生成したホストの名前 |
| `service` | 文字列 | 推奨 | アプリケーションやサービスの名前 |
| `status` | 文字列 | 推奨 | ログイベントの重大度（例：`info` または `ERROR`） |
| `timestamp` | 文字列 | オプション | イベントの時間（例：`2025-11-15T08:30:00Z`）。タイムスタンプの形式については注記を参照してください。 |

:::note
`message` を必ず含めてください。Datadog では `service`、`ddsource`、`ddtags` を使用してパイプラインをフィルタリング・分類します。その他のフィールドはオプションです。
:::

### ペイロードの例

```json title="Payload: single log"
[
  {
    "message": "Transaction failed: Gateway timeout",
    "ddsource": "java",
    "ddtags": "env:prod,region:us-east-1",
    "hostname": "payments-host-01",
    "service": "payment-gateway",
    "status": "ERROR",
    "timestamp": "2025-11-15T08:30:00Z",
    "transaction_id": "txn_998877",
    "customer_id": "cus_554433"
  }
]
```

:::note
`timestamp` には国際標準化機構（ISO）8601 の協定世界時（UTC）形式を使用してください。Datadog はログエクスプローラー内でこの値に基づいてタイムラインを表示します。タイムスタンプがないログは取り込み時刻が使用されます。Datadog では過去18時間以内のタイムスタンプも受け付けます。
:::

### cURL の例

```bash title="cURL"
export DD_API_KEY="your_datadog_api_key_here"
export DD_SITE="datadoghq.com"

curl -X POST "https://http-intake.logs.$DD_SITE/api/v2/logs" \
  -H "DD-API-KEY: $DD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "message": "Transaction failed: Gateway timeout",
      "ddsource": "java",
      "ddtags": "env:prod,region:us-east-1",
      "hostname": "payments-host-01",
      "service": "payment-gateway",
      "status": "ERROR",
      "transaction_id": "txn_998877"
    }
  ]'
```

## レスポンスコード

| コード | ステータス | 説明 |
|---|---|---|
| `202` | 受理済み | ペイロードが受け取られ、インデックスングのためにキューに入れられました。 |
| `400` | 不正なリクエスト | フォーマットや検証にエラーがあります。 |
| `401` | 権限なし | `DD-API-KEY`ヘッダーが欠落しています。 |
| `403` | 禁止されています | APIキーが無効であるか、ログの取り込み権限がありません。 |
| `408` | リクエストタイムアウト | リクエストがタイムアウトしました。少し待ってから再試行してください。 |
| `413` | ペイロードが大きすぎます | ペイロードのサイズが5MBを超えています（圧縮前）。 |
| `429` | リクエスト数が多すぎます | クライアントが制限を超えています。 |
| `500` | 内部サーバーエラー | Datadogで予期しない状況が発生しました。少し待ってから再試行してください。 |
| `503` | サービスが利用できません | Datadogの処理能力に達しています。少し待ってから再試行してください。 |

### 202件が受理されました

`202 Accepted`のレスポンスは、Datadogがペイロードを受け取ったことを確認します。レスポンスボディには空のJSONオブジェクトが含まれています。ログイベントは数秒以内にLog Explorerに表示されます。

```http title="Response: 202 Accepted"
HTTP/1.1 202 Accepted
Content-Type: application/json
```

```json title="Response body: 202 Accepted"
{}
```

### 不適切なリクエストが400件ありました。

ペイロードの検証に失敗した場合、Datadogはこのコードを返します：

- JSONの構文が正しくない、またはエスケープされていない文字が含まれている。
- 必須の`message`フィールドが省略されている。
- ペイロードのサイズが5MBの制限を超えています。

```json title="Response: 400 Bad Request"
{
  "errors": [
    {
      "detail": "Invalid JSON",
      "status": "400",
      "title": "Bad Request"
    }
  ]
}
```

### 401「未認証」および403「アクセス禁止」

`DD-API-KEY`ヘッダーがない場合、Datadogは`401 Unauthorized`を返します。APIキーの検証に失敗したり、ログの取り込み権限がない場合は`403 Forbidden`を返します。

```json title="Response: 403 Forbidden"
{
  "errors": [
    {
      "detail": "Forbidden",
      "status": "403",
      "title": "Forbidden"
    }
  ]
}
```

### 413ペイロードが大きすぎます

リクエストのペイロードサイズが5MBを超えた場合、Datadogはこのコードを返します。

```json title="Response: 413 Payload Too Large"
{
  "errors": [
    {
      "detail": "Payload too large",
      "status": "413",
      "title": "Payload Too Large"
    }
  ]
}
```

### リクエストが429件もありすぎます。

リクエスト数が多すぎます。リクエスト数を減らすか、複数のログオブジェクトを1つの配列ペイロードにまとめて送信してください。

### 再試行可能なその他のエラー

Datadogは、一時的な障害に対しても`408 Request Timeout`、`500 Internal Server Error`、`503 Service Unavailable`を返します。指数関数的なバックオフを用いてリクエストを再試行してください。`408 Request Timeout`が継続する場合は、より小さなバッチで送信してください。

## ログイベントのバッチ処理

配列を渡すことで、1回のリクエストで最大**1,000件**のログエントリを送信できます。Datadogは大量データを扱うサービスにこの方法を推奨しています。

```json title="Payload: batched logs"
[
  {
    "message": "User login succeeded",
    "service": "auth-service",
    "ddsource": "python",
    "ddtags": "env:prod",
    "status": "INFO"
  },
  {
    "message": "Transaction failed: Gateway timeout",
    "service": "payment-gateway",
    "ddsource": "python",
    "ddtags": "env:prod",
    "status": "ERROR",
    "transaction_id": "txn_998877"
  }
]
```

**制限事項：**

- ## 一般的な使用例
- ## トラブルシューティング
- ## 次のステップ

## 一般的な使用例

- Datadog Agentをデプロイすることなく、マイクロサービスからログを取り込む。
- アマゾンウェブサービス（AWS）のLambdaやGoogle Cloud Runなどのサーバーレス関数から、構造化されたJSONイベントを送信する。
- IoTデバイスやエッジサービスからのストリーミング型テレメトリデータ
- ローティング処理により、イベント情報をセキュリティ管理システム（SIEM）、S3、またはログパイプライン経由のアラート宛先に送信する。
- 継続的インテグレーション（CI）および継続的デリバリー（CD）パイプライン、またはデプロイメントスクリプトからのログの送信。

## トラブルシューティング

| 問題 | 考えられる原因 | 解決策 |
|---|---|---|
| `401 Unauthorized` | APIキーが正しくない、または存在しない | **Organizational Settings** → **API Keys** で `DD_API_KEY` を確認してください。 |
| `400 Bad Request` | 横形データ（Malformed data） | 送信する前に `jq . payload.json` で確認してください。 |
| エクスプローラーでログインしない | パイプラインフィルターでログを除外する | フィルターをクリアする。その後、インデックスルーティングルールを確認する。 |
| タイムスタンプの順序が乱れている | UTCまたはISO 8601形式ではない、または18時間前のもの | `"2025-11-15T08:30:00Z"`形式を使用してください。イベント発生から18時間以内にログを送信してください。 |
| `429 Too Many Requests` | レートリミットを超えました | ログオブジェクトを一つの配列ペイロードにバッチ処理する |

## 次のステップ

- [クラウドアプリのログをパイプラインにルーティングする](https://pvega62.github.io/software/ja/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [Postmanモックサーバーの作成](https://pvega62.github.io/software/ja/docs/data-pipelines/creating-postman-mock-server.md)
- [並列可視性の概要](https://pvega62.github.io/software/ja/docs/data-pipelines/before-you-begin.md)
- [イベントストリームと可観性パイプライン](https://pvega62.github.io/software/ja/docs/data-pipelines/concept-observability-pipelines.md)
- [Datadog Log Ingestion API リファレンス](https://docs.datadoghq.com/api/latest/logs/)
- [ログパイプラインプロセッサ](https://docs.datadoghq.com/ja/logs/log_configuration/processors/)
