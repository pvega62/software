# 払い戻し情報の更新

> 「既存の払い戻し記録に関連付けられたカスタムキー値メタデータを更新します。」

既存の払い戻しに関連付けられたカスタムメタデータを更新します。金額および送金先ルートは、一度生成されると永久に変更できません。

POST `https://api.stripe.com/v1/refunds/{id}`

:::note[不変の財務データ]

返金時には`metadata`をいつでも更新することができます。ただし、返金額や送金先のカード情報を変更することはできません。

:::

## 例

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_meta_ticket_8821" \
  -d "metadata[internal_support_ticket]=ticket_8821" \
  -d "metadata[approved_by]=ops_manager_2"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.update(
  're_1Nispe2eZvKYlo2Cd31jOCgZ',
  {
    metadata: {
      internal_support_ticket: 'ticket_8821',
      approved_by: 'ops_manager_2',
    },
  },
  {
    idempotencyKey: 'refund_meta_ticket_8821',
  }
);

console.log('Updated metadata:', refund.metadata);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.modify(
    "re_1Nispe2eZvKYlo2Cd31jOCgZ",
    metadata={
        "internal_support_ticket": "ticket_8821",
        "approved_by": "ops_manager_2",
    },
    idempotency_key="refund_meta_ticket_8821",
)

print(f"Updated metadata: {refund.metadata}")
```

## パラメータ

### パス変数

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `id` | 文字列 | 必須 | 返金処理用の一意識別子で、前缀に`re_`が付きます。 |

### ヘッダーパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `Idempotency-Key` | 文字列 | 推奨 | クライアントが生成するキーで、再試行された更新を安全に処理するためのものです。このキーとリクエストボディが一致する場合、Stripeは保存されたレスポンスを24時間間再送信します。 |

### ボディパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `metadata` | オブジェクト | オプション | 内部参照用のキー値ペア。キーを空文字（`""`）に設定すると、そのキーが削除されます。最大50個のキーを設定できます。 |
| `expand[]` | 文字列の配列 | オプション | レターンされたオブジェクト内でインライン表示するために展開すべきネストされた属性を識別します。 |

## レスポンス

| コード | ステータス | 説明 |
|------|--------|-------------|
| `200` | OK | 更新されたRefundオブジェクトを返します。 |
| `400` | Unauthorized | シークレットキーが欠落または有効期限切れです。 |
| `400` | 不正なリクエスト | 再利用された`Idempotency-Key`が異なるリクエストボディを持って送信されました。 |
| `401` | 認可されていません | シークレットキーが欠落しているか有効期限が切れています。|
| `404` | 見つかりませんでした | Stripeでは該当する返金記録が見つかりませんでした。|
| `409` | 冲突 | 同じ`Idempotency-Key`を持つリクエストがまだ処理中です。|

### レスポンス例

`200: OK` エンドポイント

```json title="レスポンス"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "metadata": {
    "internal_support_ticket": "ticket_8821",
    "approved_by": "ops_manager_2"
  },
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### レスポンス属性

| 属性 | タイプ | 説明|
|-----------|------|-------------|
| `id` | 文字列 | 返金のための一意な識別子。前缀に`re_`が付く。 |
| `object` | 文字列 | 定数識別子。常に`refund`を返す。 |
| `amount` | 整数 | 最小通貨単位での返金総額。 |
| `metadata` | オブジェクト | このレコードに保存されているカスタムのキー値ペア。|
| `status` | 文字列 | 決済状態。可能な値は`pending`、`requires_action`、`succeeded`、`failed`、または`canceled`です。|

## エラー応答

| HTTP 状態 | エラータイプ | コード | 解決策 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `metadata_key_too_long` | メタデータのキー名は40文字以下にしてください。|
| `404` | `invalid_request_error` | `resource_missing` | 現在の環境で返金識別子が存在するかを確認してください。|
| `400` | `idempotency_error` | なし。このメッセージは、そのキーが別のパラメータセットに属していることを示しています。| 同じ内容のリクエストには同じキーを再利用しないでください。内容が変更された場合は新しいキーを使用してください。|
| `409` | `idempotency_error` | なし。このメッセージは、リクエストが処理中であることを示しています。| 以前のリクエストが完了するまで待ってから結果を読んでください。|

`400: Bad Request` エンドポイント

```json title="レスポンス"
{
  "error": {
    "type": "invalid_request_error",
    "code": "metadata_key_too_long",
    "message": "Metadata keys can be at most 40 characters.",
    "param": "metadata"
  }
}
```

## 単純性（Idempotency）

更新処理は再試行しても安全に思えますが、実際にはそうではありません。再試行するとデータが重複したり上書きされたりする可能性があります。

- 接続が切断されると結果が分からなくなり、無闇に再試行するとデータが上書きされます。
- ネットワークエッジでタイムアウトが発生すると、異なるメタデータ値を持つ2つのリクエストが処理中になります。後方のリクエストが前方のリクエストを上書きしてしまい、どちらの値が正しいか判断できなくなります。

すべての更新処理時に`Idempotency-Key`を送信してください。Stripeはレスポンスを24時間間保存し、キーと内容が一致した場合に再度送信します。予定されている変更ごとに新しいキー（例：`refund_meta_ticket_8821`）を生成してください。メタデータ値が変更された場合は新しいキーを使用してください。

同じキーを持つ以前のリクエストがまだ実行中の場合、エンドポイントは`409 Conflict`を返します。そのリクエストが完了するまで待ってから結果を読んでください。異なる内容で同じキーを再利用すると`400`と`idempotency_error`が返されます。これは、保存されているレスポンスが要求内容を正確に反映していないためです。

## 関連するエンドポイントと概念

- [返金の取得](https://pvega62.github.io/software/ja/docs/stripe-api/refund/retrieve-refund.md)：既存の返金に関する詳細な処理状況を確認します。
- [返金の申請](https://pvega62.github.io/software/ja/docs/stripe-api/refund/create-refund.md)：新規の顧客返金を開始します。
- [拡張機能およびメタデータ](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/expansion.md)：メタデータフィールドのサイズ制限や文字エンコーディングについて理解します。
