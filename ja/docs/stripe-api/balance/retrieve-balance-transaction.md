# 残高取引情報の取得

> 「個別の勘定簿イベントに関する総額、手数料の内訳、および純額の決済状況を確認します。」

ストライプ（Stripe）が残高取引を作成した後、その内容は変更されません。請求の状態が変わったり返金が完了したりすると、ストライプは古いレコードを編集するのではなく新しい残高取引レコードを作成します。

GET `https://api.stripe.com/v1/balance_transactions/{id}`

:::note[台帳の不変性]

Stripe によって作成された残高トランザクションは、一度作成されると変更されることはありません。請求のステータスが変更されたり、払い戻しが完了したりした場合、Stripe は古いトランザクションを編集するのではなく、新しい残高トランザクションを書き込みます。
:::

## パラメータ

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance_transactions/txn_1NirD82eZvKYlo2CIvbtLWuY \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const txn = await stripe.balanceTransactions.retrieve(
  'txn_1NirD82eZvKYlo2CIvbtLWuY'
);
console.log(`Net amount: ${txn.net} ${txn.currency}`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

txn = stripe.BalanceTransaction.retrieve("txn_1NirD82eZvKYlo2CIvbtLWuY")
print(f"Net amount: {txn.net} {txn.currency}")
```

## パラメータ | タイプ | 必須か | 説明

### パス変数

| パラメータ | タイプ | 必須か | 説明 |
|-----------|------|----------|-------------|
| `id` | 文字列 | 必須 | バランス取引の識別子で、前缀「`txn_`」で始まります。 |

### クエリパラメータ

| パラメータ | タイプ | 必須か | 説明 |
|-----------|------|----------|-------------|
| `expand[]` | 文字列の配列 | オプション | 関連するオブジェクトをインラインで展開します。`expand[]=source`を使用すると、ChargeまたはRefundオブジェクト全体を返します。 |

## レスポンス

| コード | ステータス | 説明 |
|------|--------|-------------|
| `200` | OK | バランス取引オブジェクトを返します。 |
| `400` | Bad Request | クライアントが不正な取引IDまたは無効な拡張パラメータを送信しました。 |
| `401` | Unauthorized | シークレットキーが欠落しているか有効期限が切れています。 |
| `404` | 見つかりませんでした | アカウント内に該当するトランザクションIDは存在しません。 |

### レスポンス例

`200: OK`

```json title="Response"
{
  "id": "txn_1NirD82eZvKYlo2CIvbtLWuY",
  "object": "balance_transaction",
  "amount": 2120,
  "available_on": 1693028800,
  "created": 1692942400,
  "currency": "usd",
  "description": "Payment for invoice inv_9921",
  "exchange_rate": null,
  "fee": 91,
  "fee_details": [
    {
      "amount": 91,
      "application": null,
      "currency": "usd",
      "description": "Stripe processing fees",
      "type": "stripe_fee"
    }
  ],
  "net": 2029,
  "reporting_category": "charge",
  "source": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "status": "available",
  "type": "charge"
}
```

### レスポンス属性

| 属性 | タイプ | 説明 |
|-----------|------|-------------|
| `id` | 文字列 | トランザクションレコードの一意識別子で、前缀に`txn_`が付く。 |
| `object` | 文字列 | 定数識別子。常に`balance_transaction`を返す。 |
| `amount` | 整数 | レジスター内での金額の合計（最小通貨単位）。正の数は入金を、負の数は払い戻しや支払いを表す。 |
| `available_on` | タイムスタンプ | ファンドが支払い可能になる時刻を示すUnixエポックタイムスタンプ。 |
| `created` | タイムスタンプ | Stripeがレジスターエベントを生成した時刻を示すUnixエポックタイムスタンプ。 |
| `currency` | 文字列 | `usd` のような、小文字で表記された3文字の通貨コード。 |
| `fee` | 整数 | Stripeが差し引く総処理料金（最小通貨単位）。 |
| `fee_details` | オブジェクトの配列 | 費用の詳細情報。Stripeの処理手数料やアプリケーション料金が含まれる。 |
| `net` | 整数 | レジスターへの純影響額（`amount`から`fee`を差し引いた値）。 |
| `reporting_category` | 文字列 | 会計分類カテゴリ（`charge`、`refund`、`payout`など）。 |
| `source` | 文字列 | 費用元となるリソースの識別子（`ch_`、`re_`、`po_`）。完全なオブジェクト情報に展開可能。 |
| `status` | 文字列 | 決済状態。値は`available`または`pending`です。|

## エラー応答

| HTTP 状態 | エラータイプ | コード | 解決策 |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | 現在の環境（ライブモードまたはテストモード）に`txn_`のIDが存在するかを確認してください。|

`404: Not Found`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such balance transaction: txn_invalid9999",
    "param": "id"
  }
}
```

## 単純性と調整処理

- 読み取り操作には単純性の原則は適用されません。
- 金融取引の調整では、料金を直接追跡するのではなく、トランザクションごとの`net`の合計を計算します。

## 関連エンドポイント

- [残高の取得](https://pvega62.github.io/software/ja/docs/stripe-api/balance/obtain-balance.md)。決済済みおよび未決済の通貨額を一覧表示します。
- [マネーフローの概念](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/money-flow.md)。手数料計算と決済タイムラインの詳細な内訳です。
