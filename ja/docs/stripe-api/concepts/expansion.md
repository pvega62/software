# ネストされたオブジェクトの展開

> expand を使ってオブジェクト ID を完全なネストオブジェクトに置き換え、metadata で独自の識別子を添付します。

レスポンスでは関連するオブジェクトがIDとして返される（完全なオブジェクトではない）。`expand`パラメータは、それが指すオブジェクトの名前付きIDを置き換えるため、1回のリクエストで3つのオブジェクトではなく1つのデータが返される。

## 未展開のレスポンスを読む

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "amount": 2120,
  "customer": "cus_QyJ8bT2vLk9mNp",
  "payment_method": "pm_1Rsx4dDtWMrPDtgt"
}
```

`customer`フィールドにはIDが格納されている。このIDを`GET /v1/customers/{id}`に渡すと顧客情報が返されるが、これには2回目のリクエストと2回目の通信が必要になる。

## フィールドを展開する

`expand[]`にフィールド名を指定して渡すと、Stripeがそのオブジェクトを直接返す。

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer"
```

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "customer": {
    "id": "cus_QyJ8bT2vLk9mNp",
    "object": "customer",
    "email": "ada@example.com",
    "created": 1735689600
  }
}
```

IDは消えずに`customer.id`内に移動するため、IDのみを読み取るクライアントでも展開後も正常に動作する。

## 2つ以上のレベルを展開する

ドット記法を使用するとネストオブジェクト内にアクセスできる。`payment_method.card`は支払い方法内のカード情報を返す。

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer" \
  -d "expand[]=payment_method.card"
```

展開は最大4レベルまで可能であり、レベルが増えるごとにStripeが処理する処理量が増加する。より深いパスを指定するとエラーが発生する。

| リクエスト | 結果 |
|---|---|
| `expand[]=customer` | 顧客情報の完全なオブジェクト。 |
| `expand[]=payment_method.card` | 支払い方法内に含まれるカード情報の完全なオブジェクト。 |
| `expand[]=customer.default_source` | 顧客に関するすべてのソースデータのオブジェクト。 |
| `expand[]=customer.default_source.card.fingerprint` | リクエストが拒否された場合、拡張処理によりオブジェクトが返され、`fingerprint`はスカラー値となる。 |

## 拡張処理を行うかどうかを決定する

拡張処理を行うとリクエスト回数が増え、応答時間も長くなる。

| 状況 | 拡張処理を使用する必要がある場合 |
|---|---|
| 1件の支払い情報とその顧客情報を一度にレンダリングする | はい。1回のリクエストで済む。 |
| レポート用に100件分の請求情報を表示する | いいえ。ペイロードのサイズが許容範囲を超える。 |
| 関連するフィールドを1つ確認する | いいえ。関連するエンドポイントからそのフィールドを読み取る。 |
| Webhookハンドラー内で請求情報を検証する | 場合による。ハンドラーが必要とする際に関連するオブジェクトを取得する。 |

:::tip
`POST`および`GET`について詳細を説明します。オブジェクトを作成した後、フォローアップの読み取りをスキップするために`expand[]`をリクエストボディに含めてください。
:::

## リスト内での展開方法

`expand[]`パラメータはリストエンドポイントで機能します。100件のアイテムがあるページで関連するオブジェクトを展開すると、そのオブジェクトが各行に繰り返し表示され、レスポンスのサイズが増大します。各行でネストデータが必要な場合にのみリストを展開してください。

## メタデータに独自の識別子を付加する

`metadata`はキー値ペアを保存します。これを使用してStripeオブジェクトを自社のデータベースのレコードにリンクさせます。

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "metadata[order_id]=ord_8842" \
  -d "metadata[tenant]=acme"
```

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "metadata": {
    "order_id": "ord_8842",
    "tenant": "acme"
  }
}
```

- **制限事項:** 1つのオブジェクトあたり50組のキー値ペアまで。キーは40文字まで、値は500文字まで。
- **秘密情報には使用しないでください。** Stripeのスタッフがメタデータを閲覧できます。また、ダッシュボードやエクスポートデータにも表示されます。
- **空の値を送信すると削除されます。** 空の文字列を送信すると該当するデータが削除されます。
- **検索可能な場合もあります。** ダッシュボードの検索機能ではメタデータが読み取られますが、APIのリストフィルターでは読み取れません。

:::warning
データポリシーで許可されていない限り、個人情報をメタデータに含めないでください。顧客名、メールアドレス、カード情報などはStripeが提供するフィールドにのみ保存してください。自由テキスト形式のストレージにはこれらの情報を保存しないでください。
:::

## 展開内容の確認方法

リクエストを2回送信してください。1回は`expand[]`を含めて、もう1回は含めずに。`customer`フィールドを比較してください。未展開のレスポンスでは文字列が返され、展開されたレスポンスでは`id`フィールドを持つオブジェクトが返されます。

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer" | jq '.customer | type'
```

出力結果は「`"object"`」となります。フラグを除外すると、同じコマンドが実行され、「`"string"`」が出力されます。

## 次のステップ

- [ページネーションとリストエンドポイント](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/pagination.md)：コレクションを拡張しながら処理するための機能。
- [残高トランザクションの取得](https://pvega62.github.io/software/ja/docs/stripe-api/balance/retrieve-balance-transaction.md)：拡張可能な`source`フィールド用の処理。
- [Payment Intentの作成](https://pvega62.github.io/software/ja/docs/stripe-api/payment-intent/create-payment-intent.md)：`expand[]`ボディパラメータ用の処理。
