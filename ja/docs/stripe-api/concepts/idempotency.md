# イデンポテントなリクエスト

> イデンポテント性キーを送信することで、再試行されたPOSTは重複請求を発生させずに元の結果を返します。

タイムアウトが発生した場合、結果は不明確になります。リクエストによってカードから料金が請求された後、応答が途中で失われる可能性があります。キーを使用しないで再試行すると、二度目の請求が発生するリスクがあります。

`Idempotency-Key`ヘッダーによりそのリスクが回避されます。Stripeは最初のリクエストの結果をキーとして保存し、再試行時にも同じ結果を返します。

## キーの仕組み

1. クライアントは、1つの論理的な操作ごとに一意なキーを生成します。
2. `POST`はヘッダー内に含まれるキーを持ってStripeに送信されます。
3. Stripeはリクエストを処理し、その応答データを指定されたキーに24時間間保存します。
4. 同じキーを使用して再試行すると、操作を再度実行することなく保存されたレスポンスが返されます。

Stripeはエラーも成功もキャッシュします。最初のリクエストで`400`が返された場合、そのキーを使ったすべての再試行でも同じ`400`が返されます。

## キーを送信する

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Idempotency-Key: a1b2c3d4-0001-4f8e-9a1c-7d2e3f4a5b6c" \
  -d "amount=2120" \
  -d "currency=usd"
```

```javascript title="Node.js"
const key = crypto.randomUUID();

const response = await fetch("https://api.stripe.com/v1/payment_intents", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}`,
    "Content-Type": "application/x-www-form-urlencoded",
    "Idempotency-Key": key,
  },
  body: new URLSearchParams({ amount: "2120", currency: "usd" }),
});
```

```python title="Python"
import os, uuid, requests

response = requests.post(
    "https://api.stripe.com/v1/payment_intents",
    auth=(os.environ["STRIPE_SECRET_KEY"], ""),
    headers={"Idempotency-Key": str(uuid.uuid4())},
    data={"amount": 2120, "currency": "usd"},
)
```

## キー値の選択

戦略 | キー値 | トレードオフ

| 戦略 | キー値 | トレードオフ |
|---|---|---|
| 生成済み | 操作ごとに一度だけ生成され、リトライ処理に渡されるユニークな識別子（UUID）。| 生成が迅速。クライアントは操作が完了するまでそのキーを保持する必要がある。|
| 派生値 | `order-4471-charge-1`のような安定した値。| ログで読み取り可能。ただし、その一意性を保証するためのルールが必要。|

:::warning
リトライループの外でキーを一度だけ生成する。リトライ中に`crypto.randomUUID()`を呼び出すと、各試行ごとに新しいキーが生成され、すべてのリトライが新規のリクエストとして扱われる。
:::

## 3つの結果に対応する処理を行う

| 結果 | 意味 | アクション |
|---|---|---|
| 同じ応答、同じ内容 | Stripeは保存された結果を再表示した。 | 通常の成功または失敗として扱う。 |
| `409 Conflict` | このキーを持つリクエストはまだ実行中です。| 待ってから、同じキーで再試行してください。|
| `400` と `idempotency_error` | 誰かが異なるパラメータを使って同じキーを再利用しました。 | 新しい操作には新しいキーを使用してください。 |

`idempotency_error`の使用には問題がある。同じキーが異なる金額、通貨、パラメータセットと共に送信された場合、Stripeではどのリクエストを意図していたかを判断できない。

```json
{
  "error": {
    "message": "Keys for idempotent requests can only be used with the same parameters they were first used with.",
    "type": "idempotency_error"
  }
}
```

## 保持期間の設定

- 長期間にわたる再試行：24時間以上続く再試行処理は、結果が保存されていない状態になります。その場合、再試行は新しいリクエストとして実行されます。再試行の期間を24時間未満に制限するか、再試行前にオブジェクトの状態を確認してください。

- **遅延された同期処理**：昨日のリクエストを再実行するジョブも同様の問題に直面します。書き込み処理を再実行する代わりに、オブジェクトをIDで読み取ってください。
- **日をまたぐキーの再利用**：`charge-2026-11-09` のような日付ベースのキーは、翌日の同じキーの再試行と衝突する可能性があります。キーには日付だけでなくオブジェクトIDも含めてください。
- **キーの日次再利用**：`charge-2026-11-09`のような日付ベースのキーは、翌日の同じキーによるリトライと衝突する可能性がある。キーには日付だけでなくオブジェクトIDも含める必要がある。

## 動作を確認する

2つのコマンドともに同じ`pi_...`値を出力します。次に2回目の呼び出しで`amount`を変更し、キーはそのままにしてください。Stripeは`idempotency_error`を返します。

同じ`POST`を1つのキーと1つのデータ内容で2回送信すると、2番目の応答でも同じPaymentIntent IDが返される。

```bash
KEY=$(uuidgen)

curl -s https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Idempotency-Key: $KEY" \
  -d "amount=2120" -d "currency=usd" | jq -r '.id'

curl -s https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Idempotency-Key: $KEY" \
  -d "amount=2120" -d "currency=usd" | jq -r '.id'
```

両方のコマンドともに同じ`pi_...`値を出力します。次に2回目の呼び出し時に`amount`の値を変更しながら、キーはそのまま保持します。Stripeは`idempotency_error`を返します。

## どこで使用できるか

お金を生み出す、または変更するすべての`POST`にキーを適用してください：

- PaymentIntentの作成、返金処理、支払い処理、またはサブスクリプションの管理。
- 認可された請求情報の取得。
- コール者が再試行できる場合に顧客を作成する。

`GET`および`DELETE`のヘッダーは省略する。`GET`は何も変更しないし、繰り返された`DELETE`も同じ結果を返す。

## 次のステップ

- 再試行スケジュールおよびバックオフルールについては[エラーと再試行](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/errors.md)を参照。
- これらの呼び出しが生成するオブジェクトについては[Stripe内での資金の流れ](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/money-flow.md)を参照。
