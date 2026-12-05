# エラーと再試行

> Stripeのエラーメッセージを確認し、再試行可能な失敗と永続的な失敗を区別し、バックオフ処理およびイデンポテンシー（idempotency）キーを使用して再試行を行う。

Stripeは失敗をHTTPのステータスコードとJSONのエラーメッセージで報告する。ステータスコードはリクエストがどのように失敗したかを示し、エラーメッセージには失敗の原因や修正すべきパラメータが記載されている。

## エラーメッセージの構造

失敗したリクエストは`error`オブジェクトを返す。含まれるフィールドは失敗の種類によって異なる。

```json
{
  "error": {
    "type": "card_error",
    "code": "card_declined",
    "decline_code": "insufficient_funds",
    "message": "Your card has insufficient funds.",
    "charge": "ch_3Rsx4dDtWMrPDtgt1",
    "param": "",
    "doc_url": "https://stripe.com/docs/error-codes/card-declined",
    "request_log_url": "https://dashboard.stripe.com/test/logs/req_UQf6XBwBl9yk66"
  }
}
```

| フィールド | 機能 |
|---|---|
| `type` | エラーの種類。処理の方向性を決定する。 |
| `code` | マシンが読み取り可能な短い原因（例：`parameter_invalid_integer`）。 |
| `decline_code` | カードエラーの発生理由（例：`insufficient_funds`）。 |
| `message` | 人間が読み取り可能なテキスト。サポートスタッフ向けであり、顧客には表示しない。 |
| `param` | 失敗が特定のフィールドに起因する場合、そのパラメータ。 |
| `charge` | カードエラーが発生した際のチャージID（チャージが存在する場合）。|
| `doc_url` | 具体のエラーコードを説明するページ。|
| `request_log_url` | ダッシュボード内のリクエストログエントリ。リクエスト内容と応答内容が表示される。|

:::note
すべての失敗ケースにおいて`request_log_url`を記録する。これにより、サポートチケットから具体的に失敗したリクエストまでの最短経路が分かる。
:::

## エラータイプ

4つの`type`値がプラットフォーム全体をカバーしている。

| `type` | 意味 | 再試行|
|---|---|---|
| `invalid_request_error` | パラメータが欠落しているか形式が不正確である、オブジェクトが存在しない、またはアクセス権がない。| いいえ。リクエストを修正してください。|
| `card_error` | カード発行者がチャージを拒否した、またはカードの認証が必要。| `decline_code`に依存します。|
| `idempotency_error` | 誰かが異なるパラメータで同じキーを再利用した。| いいえ。新しいキーを使用してください。|
| `api_error` | Stripeが有効なリクエストを処理できなかった。| はい。再試行処理を行います。|

## ステータスコード

| 状態 | 通常の処理時間（`type`） | 原因 | 再試行 |
|---|---|---|---|
| `400` | `invalid_request_error` | パラメータの形式が不正確、必要なフィールドが欠落している、または互換性のない組み合わせ。 | いいえ |
| `401` | `invalid_request_error` | キーが欠落している、無効になっている、または別のアカウントからのもの。 | いいえ |
| `402` | `card_error` | 発行者が請求を拒否した。 | `decline_code` に依存 |
| `403` | `invalid_request_error` | キーにそのリソースへのアクセス権限がない。 | いいえ |
| `404` | `invalid_request_error` | このモードでは該当するオブジェクトが存在しない。 | いいえ |
| `409` | `idempotency_error` | このキーを使用したリクエストがまだ実行中。 | はい（一時停止後） |
| `429` | `rate_limit_error` | キーのリクエスト頻度が制限を超えている。 | はい（バックオフ処理あり） |
| `500` | `api_error` | Stripeが予期しない状況に遭遇した。 | はい（バックオフ処理あり） |
| `502` | `api_error` | 上流サービスに障害が発生した。 | はい（バックオフ処理あり） |
| `503` | `api_error` | Stripeが一時的に利用できない。 | はい（バックオフ処理あり） |
| `504` | `api_error` | リクエストがStripe内でタイムアウトした。 | はい（バックオフ処理あり） |

## カードの拒否コード

`card_error` の後に `decline_code` が続きます。このコードは、再試行が有効かどうかを示します。

| `decline_code` | 意味 | 再試行 | 対応方法 |
|---|---|---|---|
| `insufficient_funds` | アカウントの残高では支払いができません。 | はい、後で | お客様に別のカードを使用するよう依頼するか、待機してください。 |
| `expired_card` | カードの有効期限が切れています。 | いいえ | 新しいカードを入手してください。 |
| `incorrect_cvc` | カードの認証コード（CVC）が一致しません。 | 1回 | お客様に再度コードを入力してもらってください。 |
| `processing_error` | ネットワークでの処理に失敗しました。 | はい | 短時間待った後に再試行してください。 |
| `card_declined` | 発行者から特別な理由なく拒否されました。 | いいえ | 別の支払い方法をお願いしてください。 |
| `authentication_required` | 発行者が3Dセキュリティの利用を要求しています。 | 認証後 | 認証手続きを行い、その後再度確認してください。 |
| `lost_card`, `stolen_card` | 発行者が報告されたカードをブロックしました。 | いいえ | 再試行しないでください。このケースをリスクチームに連絡してください。 |

:::warning
困難な拒否処理を繰り返すと、さらに拒否が発生し、アカウントの拒否率が上昇する可能性があります。はいと表示された場合のみ再試行し、再試行回数の上限に達したら中止してください。
:::

## 再試行ポリシーの構築

2回目の試行で成功する可能性のある失敗のみを再試行する：`409`、`429`、および`5xx`ファミリー。各試行間には指数関数的な間隔（バックオフ）とジッターを設ける。再試行回数には上限を設ける。

```javascript title="Node.js"
// Retry only these status codes.
const RETRYABLE = new Set([409, 429, 500, 502, 503, 504]);

async function requestWithRetry(url, options, attempts = 4) {
  for (let attempt = 0; attempt < attempts; attempt++) {
    const response = await fetch(url, options);
    if (response.ok) return response;

    // Stop on a permanent failure, or when the budget runs out.
    if (!RETRYABLE.has(response.status) || attempt === attempts - 1) {
      return response;
    }

    // Wait 500 ms, then 1 s, then 2 s, plus jitter.
    const base = 2 ** attempt * 500;
    const delay = base + Math.random() * 250;
    await new Promise((resolve) => setTimeout(resolve, delay));
  }
}
```

再試行は約0.5秒、1秒、2秒後に実行され、その間にジッターが加わる。このスケジュールにより、短時間のサービス停止からもAPIへの過度な負荷を避けることができる。

各`POST`には[不変性キー](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/idempotency.md)をペアリングする。これがない場合、タイムアウト後の再試行によってカードから料金が2回請求される可能性がある。

## 再試行する前にレスポンスを確認する

`429`には、いつ再度試行すべきかを示すヘッダー情報が含まれている。推測するのではなく、必ずその情報を確認する。

| ヘッダー | 意味 |
|---|---|
| `Retry-After` | 次の試行までの待機時間（秒） |
| `Stripe-Rate-Limited-Reason` | どの制限（`global-concurrency`や`endpoint-concurrency`など）が発生したか |

1つのエンドポイントにおける`429`は、多くの場合、総リクエスト数が多いことではなく、並行リクエスト数が多すぎることを意味します。並列呼び出しを減らす方が、バックオフを長くするよりも速く問題を解決します。

## 障害を診断する

1. `type`を読み、その内容に基づいてブランチ分岐を行います。`card_error`には顧客のアクションが必要です。`api_error`には再試行が必要です。
2. `param`を読んで`400`を取得してください。リクエスト全体ではなく、指定されたフィールドの値を修正してください。
3. `request_log_url`を読みます。Stripeがリクエストを受け取ったことを確認し、正確なペイロードをチェックします。
4. モードを確認します。有効なオブジェクトに対する`404`は、テスト用のオブジェクトを読んでいる可能性があります。
5. キーを確認します。`403`は許可なくアクセスできないキーを示しています。

## よくある間違い

| 間違い | 結果 | 修正方法 |
|---|---|---|
| すべての`4xx`を再試行する | 複数回の拒否処理やクォータの無駄 | `409`、`429`、`5xx`のみを再試行する。 |
| 1秒間の待機時間の設定 | 障害後に同期して再試行する | 各再試行にジッター（ランダムな遅延）を加える。 |
| キーなしで再試行する | 複数回の請求が発生する | 各`POST`ごとに`Idempotency-Key`を送信する。 |
| 顧客に`message`を表示する | 内部情報が誤解を招くか漏洩する | `decline_code`を自分のコピーにマッピングする。 |
| `request_log_url`を無視する | デバッグが遅くなる | エラー情報を含むリンクをログに記録する。 |

## 次のステップ

- 書き込み処理の安全な再試行のために[非依存性のあるリクエスト](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/idempotency.md)を使用する。
- [ページングとリストエンドポイント](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/pagination.md)：`429`回分の無料一括読み取り機能用。
- [APIのバージョン管理とアップグレード](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/versioning.md)：スキーマの変更により呼び出しが失敗する場合
