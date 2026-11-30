# 残高の照会

> 「サポートされているすべての通貨における、支払い可能な現在の資金額および未決済の資金額を照会します。」

このエンドポイントは常にセキュアなサーバーから呼び出してください。秘密鍵をクライアントアプリケーションで公開しないでください。

GET `https://api.stripe.com/v1/balance`

:::note[セキュリティ]

このエンドポイントへの呼び出しは、必ずセキュアなサーバーから行ってください。クライアントアプリケーション内で秘密鍵を絶対に公開しないでください。
:::

## 例

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const balance = await stripe.balance.retrieve();
console.log('Available USD:', balance.available[0].amount);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

balance = stripe.Balance.retrieve()
print(f"Available USD: {balance.available[0].amount}")
```

## パラメータ

### パラメータ | タイプ | 必須か | 説明

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `expand[]` | 文字列の配列 | オプション | インラインで展開するためのネストされたオブジェクトを識別します。アカウントタイプに対応するサポートされているパスは、APIリファレンスで確認してください。 |

## レスポンス

| コード | ステータス | 説明 |
|------|--------|-------------|
| `200` | OK | 完全な残高情報を返します。 |
| `401` | アクセス拒否 | リクエストに有効なAPIキーが欠けているか、有効期限切れの秘密鍵が指定されています。 |
| `403` | 禁止 | そのキーには「Balance」リソースへの読み取り権限がありません。 |

### レスポンス例

`200: OK`

```json title="Response"
{
  "object": "balance",
  "available": [
    {
      "amount": 202900,
      "currency": "usd",
      "source_types": {
        "card": 202900
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 42000,
      "currency": "usd",
      "source_types": {
        "card": 42000
      }
    }
  ],
  "instant_available": [
    {
      "amount": 150000,
      "currency": "usd",
      "source_types": {
        "card": 150000
      }
    }
  ],
  "refund_and_dispute_prefunding": {
    "available": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ],
    "pending": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ]
  }
}
```

### レスポンス属性

| 属性 | タイプ | 説明 |
|-----------|------|-------------|
| `object` | 文字列 | 常定識別子。常に「`balance`」を返します。 |
| `available` | オブジェクトの配列 | 各通貨ごとに振込または支払いに利用可能な資金。各要素には`amount`、`currency`、`source_types`が含まれます。 |
| `pending` | オブジェクトの配列 | 最近の支払いからまだ決済されていない資金（銀行の決済処理完了後に利用可能になる）。 |
| `instant_available` | オブジェクトの配列 | 「Instant Payouts」に登録すると、即時にデビットカードで支払いが可能な資金。|
| `refund_and_dispute_prefunding` | オブジェクト | 顧客の紛争やチャージバックに対応するために保持されている前払い準備金。|
| `livemode` | ブール値 | ライブ本番環境では`true`、テストモードでは`false`。|

## エラー応答

| HTTP 状態 | エラータイプ | コード | 解決策 |
|-------------|------------|------|------------|
| `401` | `invalid_request_error` | `api_key_expired` | Stripeのダッシュボードで秘密鍵を更新し、その後デプロイメントの環境変数も更新する。|
| `403` | `invalid_request_error` | 安定したコードは存在しない。エラーメッセージには必要な権限がないことが記載されている。| 「Balance」リソースへのAPIキーの読み取りアクセスを許可する。|

`401: Unauthorized`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "message": "Invalid API Key provided: sk_test_********************1234"
  }
}
```

## 単純性とキャッシング

- **単純性。** `GET /v1/balance`はデータを読み取るのみなので、Stripeは単純性に関するキーを無視する。
- **キャッシング。** Stripeは残高をリアルタイムで計算する。このエンドポイントを頻繁に呼び出さないでください。代わりに`balance.available`ウェブフックを監視してください。

## 関連エンドポイント

- [残高照会トランザクションの取得](https://pvega62.github.io/software/ja/docs/stripe-api/balance/retrieve-balance-transaction.md)。決済済み金額の背後にあるトランザクション台帳を確認する。
- [マネーフローの概念](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/money-flow.md)。5段階の決済ライフサイクルを確認する。
