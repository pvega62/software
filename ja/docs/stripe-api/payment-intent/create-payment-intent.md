# PaymentIntentの作成

> 「Customerのチェックアウトおよび決済プロセス全体を開始し、追跡するためのPaymentIntentを作成します。」

PaymentIntent を作成し、インテントの作成から承認、キャプチャに至るまでの顧客の支払いライフサイクルを開始および追跡します。

POST `https://api.stripe.com/v1/payment_intents`

:::note[セキュリティ]

この呼び出しは、必ずサーバー側から実行してください。返された `client_secret` をクライアントアプリに送信し、Stripe Elements を使用してカード情報を取得してください。ブラウザ側のコード内で秘密の API キーを絶対に公開しないでください。

:::

## 例

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/payment_intents \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: order_checkout_9921_init" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "automatic_payment_methods[enabled]=true" \
  -d "metadata[order_id]=ord_9921"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 2120,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
    metadata: { order_id: 'ord_9921' },
  },
  {
    idempotencyKey: 'order_checkout_9921_init',
  }
);

console.log('Client secret:', paymentIntent.client_secret);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intent = stripe.PaymentIntent.create(
    amount=2120,
    currency="usd",
    automatic_payment_methods={"enabled": True},
    metadata={"order_id": "ord_9921"},
    idempotency_key="order_checkout_9921_init",
)

print(f"Client secret: {payment_intent.client_secret}")
```

## パラメータ

### パラメータ | タイプ | 必須 | 説明

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|----------|-------------|
| `amount` | 整数 | 必須 | 請求金額（通貨の最小単位）。`2120`を指定すると21.20ドルが請求されます。 |
| `currency` | 文字列 | 必須 | `usd`や`eur`のような、小文字3文字で構成された通貨コード。|
| `automatic_payment_methods` | オブジェクト | オプション | 顧客の位置情報やデバイスに基づいてサポートされる支払い方法を動的に表示する。`automatic_payment_methods[enabled]=true`を渡す。|
| `customer` | 文字列 | オプション | 既存のCustomerオブジェクトの識別子（`cus_123`）。顧客情報を添付することで、カード情報を保存して再利用できる。|
| `description` | 文字列 | オプション | 内部会計用の取引内容を記述する任意のテキスト文字列。最大1,000文字。|
| `metadata` | オブジェクト | オプション | カスタム構造化データを格納するためのキー値ペア。キーは最大40文字まで。|
| `capture_method` | 文字列 | オプション | デフォルトは`automatic`。`manual`を渡すと資金の認証が即時に行われ、最大7日間保持される。|
| `confirm` | ブール値 | オプション | `true`の場合、添付された支払い方法を使ってPaymentIntentの確認を即座に試みる。|
| `payment_method` | 文字列 | オプション | このPaymentIntentに直接関連付けるためのPaymentMethodの識別子（`pm_123`）。|
| `expand[]` | 文字列の配列 | オプション | インラインで表示するための関連リソースを識別する。例：`expand[]=latest_charge`など。|

## レスポンス

| コード | ステータス | 説明 |
|------|--------|-------------|
| `200` | OK | `status: "requires_payment_method"`を含む作成されたPaymentIntentを返す。|
| `400` | 不正なリクエスト | 通貨情報が欠落しているか、金額が解析不能でパラメータの検証に失敗しました。|
| `401` | 認可されていません | シークレットキーが欠落しているか有効期限が切れています。|
| `409` | 冲突 | この同一性キーを使用したリクエストがすでに実行中です。|

### レスポンス例

`200: OK`

```json title="Response"
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "amount": 2120,
  "amount_capturable": 0,
  "amount_received": 0,
  "automatic_payment_methods": {
    "enabled": true
  },
  "capture_method": "automatic",
  "client_secret": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9_secret_7sqfufxuIYiBhbw52Vi51Z47o",
  "confirmation_method": "automatic",
  "created": 1754447247,
  "currency": "usd",
  "customer": null,
  "livemode": false,
  "metadata": {
    "order_id": "ord_9921"
  },
  "status": "requires_payment_method"
}
```

### レスポンス属性

| 属性 | タイプ | 説明|
|-----------|------|-------------|
| `id` | string | PaymentIntentの一意な識別子で、`pi_`を前接辞として使用します。|
| `object` | string | 常定の識別子で、常に`payment_intent`を返します。|
| `amount` | integer | 最小通貨単位での合計請求金額。|
| `client_secret` | string | フロントエンドで支払いを確認するためにStripe Elementsが使用する一時的なクライアントシークレット。|
| `status` | string | 現在のライフサイクル状態。`requires_payment_method`から開始し、`processing`または`succeeded`へ進行します。|
| `capture_method` | 文字列 | `automatic` または `manual` のいずれか。|
| `metadata` | オブジェクト | このトランザクションに保存されたカスタムのキー値ペア。|
| `livemode` | ブール値 | ライブ本番環境では `true`、テストモードでは `false`。|

## エラー応答

| HTTP 状態 | エラータイプ | コード | 解決策 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | `amount` を整数として返す。通貨単位は `2120` のような最小単位を使用する。|
| `409` | `idempotency_error` | `idempotency_key_in_use` | 同じイデンポテンシティキーを持つ並行リクエストが実行中です。待機してから再試行してください。|

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "amount",
    "message": "Invalid integer: 21.20. You must provide an integer in cents (e.g. 2120)."
  }
}
```

## イデンポテンシティと安全な再試行

PaymentIntents を作成する際には常に `Idempotency-Key` ヘッダーを指定してください。ネットワークタイムアウトによりリクエストが中断した場合は、同じキーを使用して同一のリクエストペイロードを再送信してください。Stripe は、24時間以内に一致するイデンポテンシティトークンによる二重請求を防ぎます。

## 関連するエンドポイントと概念

- [支払いのクイックスタート](https://pvega62.github.io/software/ja/docs/stripe-api/quickstart/accept-a-payment.md)。ブラウザで支払いインテントを作成し、確認するためのステップバイステップチュートリアル。
- [恒等性の概念](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/idempotency.md)。24時間キャッシュ層および409エラー処理について理解してください。
- [ListPaymentIntents](https://pvega62.github.io/software/ja/docs/stripe-api/payment-intent/list-payment-intents.md)：履歴的な支払い意図（payment intents）を照会およびフィルタリングする。
