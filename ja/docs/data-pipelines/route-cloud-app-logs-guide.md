# クラウドアプリのログをパイプラインにルーティングする

> クラウドアプリから Datadog Log Ingestion API に JSON ログを送信し、取り込みを確認するためのステップバイステップガイド。

このガイドでは、クラウドアプリから1つのJSONログをDatadog Log Ingestion APIに送信します。その後、Log Explorerでイベントを追跡し、宛先にルーティングします。

## ルーティング前に取り込みを確認する

まず取り込み経路を確認します。イベントが届くことを確認してから、パースルールを構築するか、高価なセキュリティ情報およびイベント管理（SIEM）ツールにデータを振り分けます。
このワークフローでは、3つの事項を確認します：
1. Datadog API キーが認証されること。
2. Log Ingestion API が JSON 配列を受け入れること。
3. イベントが Log Explorer に表示されること。

## はじめる前に

以下のものが準備できていることを確認してください：
- **ログ取り込み権限を持つ Datadog API キー**。**Organization Settings** → **API Keys** で確認できます。
- **Datadog サイト**アドレス（`datadoghq.com`、`ap2.datadoghq.com` など）。
- **ターミナルアクセス**（`curl` を実行するため）、または **Postman**。

## パイプラインの概要

**図**

```mermaid
flowchart LR
    A["クラウドアプリ"] -->|JSON ログ| B["ログインジェスチョンAPI"]
    B --> C{"ログパイプライン"}
    C -->|status:ERROR| D["ログエクスプローラー"]
    C -->|マッチなし| E["デフォルトインデックス"]
```

**ASCII**

```text title="ASCII 図"
  [Cloud App]
       |
       | JSON Log
       v
  [Log Ingestion API]
       |
       v
{ Log Pipeline }
       |
       +-----------------------+
       |                       |
       v status:ERROR          v No Match
+-----------------------+    +-----------------------+
|     Log Explorer      |    |    Default Index      |
+-----------------------+    +-----------------------+
```

## 1. インデックスを作成または選択する

1. **Logs** > **Configuration** > **Indexes** に移動します。
2. **Add Index** を選択するか、クラウドアプリのログを保存するインデックスを選択します。
3. インデックスに `app-logs` という名前を付けます。
4. コンプライアンスポリシーが求める保持期間を設定します。

## 2. サンプルログイベントを作成する

次の配列を `app-log.json` として保存し、クラウドアプリのログをシミュレートします。

```json title="app-log.json"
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
`timestamp` には国際標準化機構（ISO）8601 の協定世界時（UTC）形式を使用してください。Datadog はこの値に合わせて Log Explorer のログタイムラインを整列します。タイムスタンプのないログは取り込み時刻を使用します。
:::

## 3. ログイベントを送信する

`curl` を使用して、アプリと同じ方法でログを送信します。

```bash title="cURL"
export DD_API_KEY="your_datadog_api_key_here"
export DD_SITE="datadoghq.com"

curl -X POST "https://http-intake.logs.$DD_SITE/api/v2/logs" \
  -H "DD-API-KEY: $DD_API_KEY" \
  -H "Content-Type: application/json" \
  -d @app-log.json
```

### 期待される応答

```json title="レスポンス"
{}
```

空の JSON 本文を伴う `202 Accepted` 応答は、Log Ingestion API がペイロードを受理したことを示します。

## 4. Log Explorer でログを確認する

1. **Log Explorer** を開きます。
2. `service:payment-gateway` でフィルターします。
3. **Live Tail** を選択します。

イベントは数秒以内に表示されます。

```text title="ライブテール出力"
[ERROR] 2025-11-15T08:30:00Z service=payment-gateway msg="Transaction failed..."
```

## 5. ログを送信先に振り分ける

エラーイベントに一致するパイプラインを作成します。

1. **Logs** > **Configuration** > **Pipelines** に移動します。
2. **New Pipeline** を選択します。
3. フィルタークエリを `status:ERROR` に設定します。
4. パイプラインに `error-routing` という名前を付けます。
5. **Save** を選択します。

同じリクエストを再度送信します。パイプラインがイベントに一致するため、そのイベントを処理できます。

- 一致したログをアーカイブするには、**Logs** > **Configuration** > **Archives** を開き、S3 バケットを対象とする `s3-archive` アーカイブを作成します。
- 一致したログでアラートを出すには、クエリ `status:ERROR` のログモニターを作成し、通知を Slack チャンネルに振り分けます。

## 6. パイプラインを改善する

フローが機能したら、パイプラインにプロセッサを追加します。
- **リマッパー** は `customer_id` を、ファセットとフィルターをきれいに適用できる属性に移動します。
- **Grok パーサー** は生の `message` 文字列からエラーコードやトランザクション ID を抽出します。
- **ルックアッププロセッサ** は `service` 名から `team_owner` タグを追加します。
- **Sensitive Data Scanner** は `customer_id` が個人を特定できる情報（PII）である場合にマスクします。

## トラブルシューティング

| 問題 / ステータスコード | 考えられる原因 / 解決策 |
| :--- | :--- |
| `401 Unauthorized` | `DD-API-KEY` ヘッダーを追加します。 |
| `403 Forbidden` | API キーにログ取り込み権限があることを確認します。 |
| `400 Bad Request` | JSON の構文を確認し、ペイロードを JSON 配列として送信します。 |
| `413 Payload Too Large` | バッチを分割するか、`Content-Encoding: gzip` でペイロードを圧縮します。 |
| `Log not in Log Explorer` | イベントを除外するパイプラインフィルターがないか確認し、次にインデックスフィルターを確認します。 |
| `Timestamp out of order` | `2025-11-15T08:30:00Z` など ISO 8601 UTC のタイムスタンプを、イベントから 18 時間以内に送信します。 |

## 次のステップ

- [ログ取り込みAPI](https://pvega62.github.io/software/ja/docs/data-pipelines/api-ingest-stream.md)
- [イベントストリームと可観性パイプライン](https://pvega62.github.io/software/ja/docs/data-pipelines/concept-observability-pipelines.md)
- [並列可視性の概要](https://pvega62.github.io/software/ja/docs/data-pipelines/before-you-begin.md)
- [Postmanモックサーバーの作成](https://pvega62.github.io/software/ja/docs/data-pipelines/creating-postman-mock-server.md)
- VM ログ、コンテナログ、API イベントなど、さまざまな種類のログを送信してみてください。
