# すべての払い戻し一覧

> 「チャージやPaymentIntentでフィルタリングされた、履歴的な払い戻しデータをページごとに取得する。」

この呼び出しはサーバー側から実行してください。クライアント側のコードでは秘密APIキーを露出しないでください。

GET `https://api.stripe.com/v1/refunds`

:::note[セキュリティ]

この呼び出しはサーバー側で実行してください。クライアント側のコードで秘密のAPIキーを公開しないでください。
:::

## パラメータ

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/refunds?limit=3&charge=ch_1NirD82eZvKYlo2CIvbtLWuY" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refunds = await stripe.refunds.list({
  limit: 3,
  charge: 'ch_1NirD82eZvKYlo2CIvbtLWuY',
});

console.log(`Fetched ${refunds.data.length} refund records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refunds = stripe.Refund.list(
    limit=3,
    charge="ch_1NirD82eZvKYlo2CIvbtLWuY",
)

print(f"Fetched {len(refunds.data)} refund records")
```

## パラメータ タイプ 必須/オプション 説明

### クエリパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `limit` | 整数 | 省略可 | 1 から 100 までの範囲で返すオブジェクトの数。デフォルトは 10 です。 |
| `starting_after` | 文字列 | オプション | 特定のチャージ識別子（`re_123`）に対して発行された払い戻しをフィルタリングする。 |
| `ending_before` | 文字列 | オプション | カーソルポインター。対象となるレコードの範囲を取得するために、オブジェクトID（`re_123`）を指定する。 |
| `charge` | オブジェクト | オプション | `ch_123`などの比較演算子を使用してUnixタイムスタンプでフィルタリングする。 |
| `payment_intent` | 文字列配列 | オプション | 返却される各要素のネストされた属性を展開する（`pi_123`など）。 |
| `created` | オブジェクト | オプション | `created[gte]=1690000000` のような比較演算子を使用してUnixタイムスタンプでフィルタリングする。 |
| `expand[]` | 文字列の配列 | オプション | 返された各要素において、`expand[]=data.balance_transaction`のようなネストされた属性を展開する。 |

## 回答

| コード | ステータス | 説明 |
|------|--------|-------------|
| `200` | Unauthorized | 秘密キーが欠落または期限切れ。 |
| `400` | 不正なリクエスト | パラメータの検証に失敗しました（例：無効な制限値が指定されている）。 |
| `401` | 認可されていません | シークレットキーが欠落しているか有効期限が切れています。 |

### レスポンス例

`200: OK`

```json title="Response"
{
  "object": "list",
  "data": [
    {
      "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
      "object": "refund",
      "amount": 2120,
      "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
      "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
      "created": 1692942318,
      "currency": "usd",
      "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "reason": "requested_by_customer",
      "status": "succeeded"
    }
  ],
  "has_more": false,
  "url": "/v1/refunds"
}
```

### レスポンス属性

| 属性 | 型 | 説明 |
|-----------|------|-------------|
| `object` | 文字列 | 定数識別子。常に `list` を返す。 |
| `data` | オブジェクトの配列 | クエリフィルターにマッチする払い戻し情報を含む配列。 |
| `has_more` | ブール値 | 現在の表示範囲を超えて追加のレコードが存在する場合は `true` に設定。 |
| `url` | 文字列 | コレクションの相対リソースアドレス。 |

## エラー応答

| HTTP 状態 | エラータイプ | コード | 解決策 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | `limit` を、1から100の範囲内の整数値として入力してください。 |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## 関連するエンドポイントと概念

- [返金処理の実施](https://pvega62.github.io/software/ja/docs/stripe-api/refund/create-refund.md)：お客様に対して、全額または一部の返金を行います。
- [払い戻しの作成](https://pvega62.github.io/software/ja/docs/stripe-api/refund/retrieve-refund.md)：新しい完全な払い戻しまたは部分的な払い戻しを行う。
- [ページネーションの概念](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/pagination.md)。`starting_after`を使用したカーソルの操作方法についてのガイド。
