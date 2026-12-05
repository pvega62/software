# すべてのPayment Intentsを一覧表示

> 「カーソルベースのページングを使用して、過去のPaymentIntentsを照会およびフィルタリングします。」

作成日の新しい順に並べた PaymentIntent の一覧を、カーソルページネーションで返します。

GET `https://api.stripe.com/v1/payment_intents`

:::note[セキュリティ]
この呼び出しは、必ずサーバー側から実行してください。クライアント側のコードで秘密のAPIキーを公開しないでください。

:::

## 例

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/payment_intents?limit=3&customer=cus_9921" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntents = await stripe.paymentIntents.list({
  limit: 3,
  customer: 'cus_9921',
});

console.log(`Fetched ${paymentIntents.data.length} records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intents = stripe.PaymentIntent.list(
    limit=3,
    customer="cus_9921",
)

print(f"Fetched {len(payment_intents.data)} records")
```

## パラメータ

### クエリパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `limit` | 整数 | オプション | 返却するオブジェクトの数（1～100の範囲）。デフォルト値は10。 |
| `starting_after` | string | オプション | カーソルポインター。このレコードより前に生成された結果の次のスライスを取得するためのオブジェクトIDを渡します。|
| `ending_before` | string | オプション | カーソルポインター。このレコードより前の結果のスライスを取得するためのオブジェクトIDを渡します。|
| `customer` | string | オプション | 特定の顧客IDに関連するPaymentIntentsのみを返すように結果をフィルタリングします。|
| `created` | オブジェクト | オプション | `created[gte]=1690000000` のような比較演算子を使用してUnixタイムスタンプでフィルタリングする。 |
| `expand[]` | array of strings | オプション | 返された各要素のネストされた属性を展開します（例：`expand[]=data.latest_charge`）。|

## レスポンス

| コード | ステータス | 説明 |
|------|--------|-------------|
| `200` | OK | PaymentIntentsのページングされたリストを返します。|
| `400` | Bad Request | パラメータ検証エラー（例：制限値が100を超えている）。|
| `401` | 認可されていません | シークレットキーが欠落しているか有効期限が切れています。|

### レスポンス例

`200: OK` エンドポイント

```json title="レスポンス"
{
  "object": "list",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "url": "/v1/payment_intents"
}
```

### レスポンス属性

| 属性 | タイプ | 説明|
|-----------|------|-------------|
| `object` | 文字列 | 定数識別子。常に `list` を返す。 |
| `data` | オブジェクトの配列 | クエリフィルターにマッチする PaymentIntent オブジェクトを含む配列。 |
| `has_more` | ブール値 | 現在の表示範囲を超えて追加のレコードが存在する場合は `true` に設定。 |
| `url` | 文字列 | コレクションの相対リソースアドレス。 |

## エラー応答

| HTTP 状態 | エラータイプ | コード | 解決策 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | `limit` を、1から100の範囲内の整数値として入力してください。 |

`400: Bad Request` エンドポイント

```json title="レスポンス"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## カーソルページネーションの仕組み

Stripeはページ番号やオフセットの代わりに、`starting_after`および`ending_before`を使用したカーソルベースのページングを採用している。次のページに進むには：
1. 最初のリクエストは`limit=100`を使用して行ってください。
2. 如果`has_more`が`true`と等しい場合、`data`配列の最後の項目の`id`を読んでください。
3. 再度`starting_after=<last_id>`を渡してエンドポイントを呼び出してください。

## 関連するエンドポイントと概念

- [PaymentIntent](https://pvega62.github.io/software/ja/docs/stripe-api/payment-intent/create-payment-intent.md)を作成します。チェックアウト処理を開始します。
- [ページングの概念](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/pagination.md)。カーソルの意味論やフィルタリングルールについて詳しく学ぶ。
- [SearchPaymentIntents](https://pvega62.github.io/software/ja/docs/stripe-api/payment-intent/search-payment-intents.md)：履歴記録全体に対して構造化されたLuceneスタイルの検索クエリを実行します。
