# 払い戻しの請求

> 発行された払い戻しについて、決済状況、宛先カードの詳細、およびアクワイザー参照番号を確認します。

一意の識別子に基づいて、既存の払い戻しの詳細を取得します。

GET `https://api.stripe.com/v1/refunds/{id}`

:::note[カードネットワークの追跡]

カード決済の払い戻しを行う際は、`destination_details.card.reference`でアクワイザー参照番号（Acquirer Reference Number: ARN）を確認してください。資金の処理に5〜10日以上かかる場合、顧客はこの参照番号を銀行に提供することでキャッシュバックを追跡できます。

:::

## 例

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.retrieve(
  're_1Nispe2eZvKYlo2Cd31jOCgZ'
);
console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.retrieve("re_1Nispe2eZvKYlo2Cd31jOCgZ")
print(f"Refund status: {refund.status}")
```

## パラメータ

### パス変数

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `id` | 文字列 | 必須 | 返金処理用の一意識別子で、前缀に`re_`が付きます。 |

### クエリパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `expand[]` | 文字列の配列 | オプション | 関連リソースをインラインで展開します。`expand[]=payment_intent`および`expand[]=balance_transaction`をサポートします。 |

## レスポンス

| コード | ステータス | 説明 |
|------|--------|-------------|
| `200` | OK | 要求された払い戻しオブジェクトを返します。 |
| `401` | 認可されていません | シークレットキーが欠落しているか有効期限が切れています。|
| `404` | 見つかりませんでした | Stripeでは該当する返金記録が見つかりませんでした。|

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
  "destination_details": {
    "card": {
      "reference": "12345678901234567890123",
      "reference_status": "available",
      "reference_type": "acquirer_reference_number",
      "type": "refund"
    },
    "type": "card"
  },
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
| `balance_transaction` | 文字列 | お客様のアカウント台帳に作成されたトランザクションレコードのID。拡張可能。|
| `charge` | 文字列 | 返金された請求のID。|
| `destination_details` | オブジェクト | Stripeが資金をどのように振り分けたかを示す詳細。カード返金の場合、参照ステータス、ネットワークタイプ、およびARNを含む。|
| `payment_intent` | 文字列 | 関連する支払いインテントのID。|
| `status` | 文字列 | 決済状態。可能な値は`pending`、`requires_action`、`succeeded`、`failed`、または`canceled`です。|

## エラー応答

| HTTP 状態 | エラータイプ | コード | 解決策 |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | 現在の環境で返金識別子が存在するかを確認してください。|

`404: Not Found` エンドポイント

```json title="レスポンス"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such refund: re_missing9921",
    "param": "id"
  }
}
```

## 関連するエンドポイントと概念

- [返金の作成](https://pvega62.github.io/software/ja/docs/stripe-api/refund/create-refund.md) 完全または部分的な返金を開始する。
- [返金の更新](https://pvega62.github.io/software/ja/docs/stripe-api/refund/update-refund.md) 既存の返金レコードのメタデータを変更する。
- [返金リストの表示](https://pvega62.github.io/software/ja/docs/stripe-api/refund/list-refunds.md) 過去の返金履歴を閲覧する。
