# 支払い意図の検索

> 「Stripeの検索クエリ言語を使用して、過去の支払い意図（PaymentIntents）を検索します。」

構造化された検索条件にマッチする過去のPaymentIntentsデータを照会します。金額、通貨、顧客、ステータス、メタデータなどのフィールドでの照合が可能です。

GET `https://api.stripe.com/v1/payment_intents/search`

:::warning[整合性の遅延]

リアルタイムの注文処理や書き込み後の確認処理にはSearch APIを使用しないでください。Searchのインデックス作成は非同期で実行されるため、通常の運用状態では新しく作成されたレコードは1分以内に表示されます。プラットフォームに障害が発生した場合、インデックス作成に1時間かかることもあります。即時の一貫性が求められる場合は、[List PaymentIntents](https://pvega62.github.io/software/ja/docs/stripe-api/payment-intent/list-payment-intents.md)エンドポイントまたはWebhookイベントを使用してください。

:::

## 使用例

**cURL**

```bash title="cURL"
curl -G -X GET https://api.stripe.com/v1/payment_intents/search \
  -u "sk_test_51Mz0...:" \
  --data-urlencode "query=status:'succeeded' AND metadata['order_id']:'ord_9921'" \
  -d "limit=5"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const results = await stripe.paymentIntents.search({
  query: "status:'succeeded' AND metadata['order_id']:'ord_9921'",
  limit: 5,
});

console.log(`Matched ${results.data.length} payment intents`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

results = stripe.PaymentIntent.search(
    query="status:'succeeded' AND metadata['order_id']:'ord_9921'",
    limit=5,
)

print(f"Matched {len(results.data)} payment intents")
```

## パラメータ

### クエリパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `query` | 文字列 | オプション | ページネーション用のカーソル。前回の応答で返された`status:'succeeded' AND amount>2000`トークンを指定すると、次のデータを取得できます。 |
| `limit` | 整数 | 省略可 | 1 から 100 までの範囲で、1 ページあたりに返すレコード数。デフォルトは 10 です。 |
| `page` | 文字列 | オプション | ページネーション用カーソル。前のレスポンスから返された不透明な`next_page`トークンを使用して、次のデータスライスを取得する。 |
| `expand[]` | 文字列の配列 | オプション | マッチしたオブジェクト内のネストされた属性（例：`expand[]=data.customer`）を展開する。 |

## レスポンス

| コード | ステータス | 説明 |
|------|--------|-------------|
| `200` | Unauthorized | シークレットキーが欠落しているか有効期限が切れています。 |
| `400` | 不正なリクエスト | 検索クエリに構文エラーがあるか、サポートされていないフィールドフィルターが使用されています。 |
| `401` | 誰もがアクセスできない状態 | シークレットキーが欠落しているか有効期限が切れています。 |

### 応答例

`200: OK`

```json title="Response"
{
  "object": "search_result",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "metadata": {
        "order_id": "ord_9921"
      },
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "next_page": null,
  "total_count": 1,
  "url": "/v1/payment_intents/search"
}
```

### レスポンスの属性

| 属性 | 型 | 説明 |
|-----------|------|-------------|
| `object` | 文字列 | 定数識別子。常に `search_result` を返す。 |
| `data` | オブジェクトの配列 | 検索クエリに一致するPaymentIntentオブジェクト。|
| `has_more` | ブール値 | 追加の一致するレコードが存在する場合は`true`に設定される。|
| `next_page` | 文字列 | 後続の呼び出しで`page`に渡されるカーソルトークン。追加のページがなくなった場合は`null`を返す。|
| `total_count` | 整数 | 一致するレコードのおおよその総数。|
| `url` | 文字列 | 相対的なリソースアドレス。|

## エラー応答

| HTTP 状態 | エラータイプ | コード | 解決策 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `search_query_syntax_error` | 検索参照と引用符の組み合わせ、ブール演算子（`AND`、`OR`、`NOT`）、フィールド名を照合する。|

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "search_query_syntax_error",
    "message": "Malformed search query: unclosed quote at position 18",
    "param": "query"
  }
}
```

## 検索のページネーションルール

検索ページングは標準的なStripeのリストエンドポイントとは異なる：
- 検索エンドポイントでは`starting_after`や`ending_before`を使用しない。
- レスポンスから`next_page`フィールドを読み取り、非nullの場合はそのまま`page=<next_page>`として提供する。
- 検索カーソルトークンは30分後に有効期限が切れる。

## 関連するエンドポイントと概念

- [PaymentIntentsの一覧](https://pvega62.github.io/software/ja/docs/stripe-api/payment-intent/list-payment-intents.md) - 即時にデータが更新される標準的なカーソルリストエンドポイント。
- [ページングの概念](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/pagination.md) - カーソルの移動を検索トークンのページングと比較する。
