# 返金の申請を行う

> 「決済が完了した請求やPaymentIntentに対して、全額または一部の返金を行います。」

キャプチャ済みの請求または PaymentIntent に対して、全額または一部の返金を発行します。確定した資金を、取引通貨で顧客の元の支払い方法に返します。

POST `https://api.stripe.com/v1/refunds`

:::note[残高の上限]

返金できる金額は、未返金分の残高を超えることはできません。Stripeでは、すでに全額返金された請求に対する返金要求は拒否されますし、残高を超える金額も拒否されます。

:::

## 例

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_ord_9921_full" \
  -d "payment_intent=pi_3Rsx4dDtWMrPDtgt0mUrePJ9" \
  -d "amount=2120" \
  -d "reason=requested_by_customer"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.create(
  {
    payment_intent: 'pi_3Rsx4dDtWMrPDtgt0mUrePJ9',
    amount: 2120,
    reason: 'requested_by_customer',
  },
  {
    idempotencyKey: 'refund_ord_9921_full',
  }
);

console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.create(
    payment_intent="pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
    amount=2120,
    reason="requested_by_customer",
    idempotency_key="refund_ord_9921_full",
)

print(f"Refund status: {refund.status}")
```

## パラメータ

### ボディパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `payment_intent` | 文字列 | 条件付き | 返金対象のPaymentIntentを識別するための情報。`payment_intent`または`charge`のいずれかを指定してください。 |
| `charge` | 文字列 | 条件付き | 返金対象の請求の識別子（`ch_123`）。`payment_intent`または`charge`のいずれかを指定してください。 |
| `amount` | 整数 | オプション | 返金額（最小通貨単位で表記。例：2120は21.20ドルを意味する）。このパラメータを省略すると、残高の全額が返金される。 |
| `reason` | 文字列 | オプション | リーズンコード。許可される値には`duplicate`、`fraudulent`、`requested_by_customer`があります。`fraudulent`を選択すると、その支払い方法がRadarブロックのリストに追加されます。 |
| `metadata` | オブジェクト | オプション | 内部会計参照用のキー値ペア。最大50個のキーを指定でき、キーの長さは40文字まで。 |
| `refund_application_fee` | ブール値 | オプション | `true`の場合、接続されたアカウントに対してプラットフォーム利用料を比例して返金します。 |
| `reverse_transfer` | ブール値 | オプション | `true`の場合、返金額に応じて接続されたアカウントから資金を回収する。 |
| `expand[]` | 文字列の配列 | オプション | レターンされたオブジェクト内のネストされた属性（例：`expand[]=balance_transaction`）を展開する。 |

## レスポンス

| コード | ステータス | 説明 |
|------|--------|-------------|
| `200` | OK | 生成された返金オブジェクトを`status: "succeeded"`または`"pending"`と共に返します。 |
| `400` | 不正なリクエスト | 返金額が残高を超えたため、パラメータの検証に失敗しました。 |
| `401` | 認可されていません | シークレットキーが欠落しているか有効期限が切れています。|
| `409` | 矛盾 | 同時に行われた返金処理による非単純性（イデンポテンシー）の矛盾。 |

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
  "metadata": {},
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
| `balance_transaction` | 文字列 | 資金移動を示すバランシングトランザクションレコードの識別子。拡張可能。 |
| `charge` | 文字列 | 返金された請求の識別子。 |
| `payment_intent` | 文字列 | 返金された支払いインテントの識別子。 |
| `reason` | 文字列 | 作成時に指定された理由コード、または`null`。 |
| `status` | 文字列 | 決済状態。値は`pending`、`requires_action`、`succeeded`、`failed`、または`canceled`。 |

## エラー応答

| HTTP 状態 | エラータイプ | コード | 解決策 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `charge_already_refunded` | ローカルデータベースで請求状況を確認してください。請求残高は既にゼロです。 |
| `400` | `invalid_request_error` | `amount_too_large` | 残りの未返金請求残高以下の金額を指定してください。 |

`400: Bad Request` エンドポイント

```json title="レスポンス"
{
  "error": {
    "type": "invalid_request_error",
    "code": "charge_already_refunded",
    "message": "The charge you are attempting to refund has already been refunded."
  }
}
```

## 単純性とWebhookの同期

返金を開始する際は常に`Idempotency-Key`ヘッダーを含めてください。クライアントが200レスポンスを受け取る前にネットワーク接続が切断した場合は、同じリクエストを再送信してください。Stripeは24時間以内に同一のキーに対して重複した返金が発生しないようにします。`charge.refunded`のWebhookを監視して注文状態を非同期で更新してください。

## 関連するエンドポイントと概念

- [返金一覧](https://pvega62.github.io/software/ja/docs/stripe-api/refund/list-refunds.md)：ページごとに履歴的な返金情報を取得する。
- [返金の取得](https://pvega62.github.io/software/ja/docs/stripe-api/refund/retrieve-refund.md): 特定の返金に関する追跡番号や決済詳細を確認する。
- [マネーフローの概念](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/money-flow.md): 返金イベントにおける手数料の保持や残高の調整について確認する。
