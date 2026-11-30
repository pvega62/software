# Postman モックサーバーを作成する

> Datadog Log Ingestion API をシミュレートする Postman モックサーバーを設定します。実際のデータを送信せずに、リクエスト形式とパイプラインのワークフローをテストします。

付属の Postman サンプルファイルを使用して、Datadog Log Ingestion API をローカルでシミュレートします。リクエスト形式とエラー応答を確認し、実際の Datadog アカウントにデータを送信せずにハンズオン例を実行します。

## 前提条件

- **[Postman](https://www.postman.com/downloads/)**（デスクトップ版または Web 版）。
- このプロジェクトに含まれる JSON ファイル。開始前にそれぞれをダウンロードしてください。

  | ファイル | 目的 |
  |---|---|
  | [`DataPipeline-Environment.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-Environment.json) | 再利用する変数 `dd_site`、`mock_base_url`、`dd_api_key` を定義します。 |
  | [`DataPipeline-postman-collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-postman-collection.json) | Datadog Log Ingestion API（`/api/v2/logs`）に実際のリクエストを送信します。 |
  | [`DataPipeline-MockServer-Collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-MockServer-Collection.json) | Postman モックサーバーを使用して、同じエンドポイントのモックレスポンスを設定します。 |

同じファイルは [GitHub の software リポジトリ](https://github.com/pvega62/software/tree/main/downloads/mock-postman-json) でも参照できます。

## 1. ファイルを Postman にインポートする

1. Postman を開き、**Import** を選択します。
2. ダウンロードした 3 つの JSON ファイルを一度に選択します。
3. ツールバーの環境セレクターで **Data Pipeline Environment** を選択します。

インポート後、Postman に 3 つの項目が表示されます。

- **Data Pipeline Documentation Project** は実際のリクエストを送信します。
- **Data Pipeline Mock Server Collection** は保存済みのモックレスポンスを定義します。
- **Data Pipeline Environment** は両方のコレクションが共有する変数を提供します。

## 2. モックサーバーを作成する

1. Postman のサイドバーで追加メニューを開き、**Mock Server** を選択します。
2. **Existing collection** を選択します。
3. **Collection** で **Data Pipeline Mock Server Collection** を選択します。**Environment** で **Data Pipeline Environment** を選択します。
4. **Deploy** を選択します。
5. ワークベンチからモックサーバーのアドレスをコピーします。

Postman はモックサーバーに一意のアドレスを生成します。例：
`https://a12b34cd-1234-5678.mock.pstmn.io`

## 3. 環境変数を更新する

1. **Environments** に移動し、**Data Pipeline Environment** を開きます。
2. `mock_base_url` 変数を見つけます。
3. プレースホルダーを、コピーしたアドレスに置き換えます。

```text title="ASCII ダイアグラム"
+-----------------------+                       +-----------------------+
|        Postman        |   POST /api/v2/logs   |    モックサーバー     |
|    (クライアント)     | --------------------> |                       |
|                       |                       |     リクエストを      |
| - DD-API-KEY ヘッダー |                       |    サンプルと照合     |
|   - JSON ログボディ   | <-------------------- |                       |
|                       |    202 / 400 / 401    |                       |
+-----------------------+                       +-----------------------+
```

4. **Save** を選択して変更を保存します。

## 4. 最初のモックリクエストを送信する

1. **Data Pipeline Mock Server Collection** で **POST /api/v2/logs** を開きます。
2. 環境セレクターに **Data Pipeline Environment** が表示されていることを確認します。
3. **Send** を選択します。

モックサーバーは、シミュレートした `202 Accepted` 応答を返し、保存済みのサンプル本文を再生します。

```json title="Response: 202 Accepted"
{
  "status": "accepted",
  "message": "Log event received by mock server."
}
```

実際の Datadog Log Ingestion API は、空の JSON オブジェクト（`{}`）を伴う `202 Accepted` を返します。モックコレクションは、モックサーバーがリクエストを受信したことを確認できるよう、読みやすいオブジェクトを返します。

## 5. エラー応答をテストする

Datadog は、必須の `message` フィールドがないイベントを拒否します。この拒否を再現するには、リクエスト本文から `message` フィールドを削除し、再度 **Send** を選択します。Postman は本文をすべての保存済みサンプルと照合し、`400` のサンプルを返します。

```json title="Response: 400 Bad Request"
{
  "errors": [
    {
      "detail": "Malformed payload: the 'message' field is required",
      "status": "400",
      "title": "Bad Request"
    }
  ]
}
```

本文に関係なく特定のサンプルを返すには、目的のステータスコード（`400` など）を持つ `x-mock-response-code` ヘッダーを追加します。

モックサーバーは保存済みのサンプルを再生し、認証情報を検証しないため、返せる `401` 応答はありません。API キーの欠落をテストするには、`DD-API-KEY` ヘッダーを削除し、**Data Pipeline Documentation Project** から **POST /api/v2/logs** を送信します。[ログ取り込みAPI](https://pvega62.github.io/software/ja/docs/data-pipelines/api-ingest-stream.md) ページに、各エラーコードの応答が記載されています。

## 6. 実環境とモックのテストを切り替える

どちらのコレクションも同じ環境ファイルを使用します。実環境とモックの
テストを切り替えるには、使用するコレクションを変更します。

| 目的 | コレクション | ベースアドレスの変数 |
|---|---|---|
| 実際の Datadog でテストする | `DataPipeline-postman-collection.json` | `{{dd_site}}` → `datadoghq.com` |
| ローカルまたはオフラインでテストする | `DataPipeline-MockServer-Collection.json` | `{{mock_base_url}}` → モックのアドレス |

実際のリクエストを送信する前に、環境で `dd_api_key` を設定します。この方法により、Datadog アカウントにデータを送信する前に、リクエストと応答の形式を検証できます。

## リクエストフローの可視化

**Diagram**

```mermaid
sequenceDiagram
    participant Dev as Postman (ユーザー)
    participant Mock as Postman モックサーバー
    participant Resp as モックレスポンス

    Dev->>Mock: POST /api/v2/logs
    Note right of Dev: ヘッダー: DD-API-KEY, Content-Type
    Note right of Dev: ボディ: JSON ログ配列
    Mock-->>Resp: 保存済みのサンプルと照合します
    Resp-->>Dev: 202 Accepted または 400/401 エラーを返します
```

**ASCII**

```text title="ASCII diagram"
+-----------------------+                       +-----------------------+
|        Postman        |   POST /api/v2/logs   |      Mock Server      |
|       (Client)        | --------------------> |                       |
|                       |                       |  Evaluate request     |
|   - DD-API-KEY header |                       |  against examples     |
|   - JSON log body     | <-------------------- |                       |
|                       |   202 / 400 / 401     |                       |
+-----------------------+                       +-----------------------+
```

## 実トラフィック前の検証

このモックサーバーの設定は、実際の API インテグレーションを開発または
文書化するときに使用する検証パターンと同じです。

- **リクエスト構造**と必須ヘッダー（`DD-API-KEY`、`Content-Type`）を、実際のトラフィックを送信する前に検証します。
- **JSON ペイロード**が想定のスキーマ（ログオブジェクトの配列で、各オブジェクトに `message` フィールドを持つ）に一致することを確認します。
- **エラー処理**（`400`、`401`、`429`）を、API クォータを消費せず、本番のログインデックスを汚さずにテストします。
- **ドキュメントの例**を、安定して再現できるエンドポイントに対して作成し、検証します。

同じパターンは **Galileo ソフトウェア開発キット（SDK）** の文書化にも当てはまります。計測した
関数を `dev` ログストリームでテストしてから `production` に昇格させ、実際のユーザートラフィックが
流れる前に評価メトリクスを正しく設定できるようにします。

## 次のステップ

- [ログ取り込みAPI](https://pvega62.github.io/software/ja/docs/data-pipelines/api-ingest-stream.md)
- [クラウドアプリのログをパイプラインにルーティングする](https://pvega62.github.io/software/ja/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [並列オブザーバビリティの概要](https://pvega62.github.io/software/ja/docs/data-pipelines/before-you-begin.md)
- [イベントストリームとオブザーバビリティパイプライン](https://pvega62.github.io/software/ja/docs/data-pipelines/concept-observability-pipelines.md)
