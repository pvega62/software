# ページネーションとリストエンドポイント

> Stripeのリストエンドポイントを使用し、カーソルによるページネーションを実現する。サーバーサイドでフィルタリングを行い、オフセットベースのクライアントが誤動作するのを防ぐ。

リストエンドポイントは1ページ分の結果と、次のページを示すマーカーを返す。クライアントは`has_more`がfalseになるまでそのマーカーに従う。

## リストのエンベロープ

```json
{
  "object": "list",
  "url": "/v1/charges",
  "has_more": true,
  "data": [
    { "id": "ch_3Rsx4dDtWMrPDtgt1", "object": "charge", "amount": 2120 }
  ]
}
```

| フィールド | 意味 |
|---|---|
| `data` | このページに表示されるオブジェクト。 |
| `has_more` | 別のページが存在する場合は、`true`と表示する。 |
| `url` | このページを生成したエンドポイントのパス。 |

最新のオブジェクトが最初に表示され、ページ間での順序は変わらない（カーソルは数字のオフセットではなくオブジェクトを指しているため）。

## ページサイズを設定する

`limit`でページサイズを指定でき、`1`から`100`までの値を指定可能。デフォルトは`10`で、インタラクティブなダッシュボードに適しているが、バッチ処理では無駄な通信が発生する。

```bash
curl -s -G https://api.stripe.com/v1/charges \
  -u "$STRIPE_SECRET_KEY:" \
  -d limit=100 | jq '.data | length, .has_more'
```

ページサイズを大きくすると、リクエスト数や総遅延が減少します。しかし、メモリ使用量やリクエスト失敗時の影響も増加するため、ほとんどの同期処理には100件分のデータが適しています。

## カーソルを追跡する

ページ内の最後のオブジェクトの`id`を読み取り、それを`starting_after`として次の処理に渡します。`has_more`が偽（false）になるまでこの処理を繰り返します。

```bash
curl -s -G https://api.stripe.com/v1/charges \
  -u "$STRIPE_SECRET_KEY:" \
  -d limit=100 \
  -d starting_after=ch_3Rsx4dDtWMrPDtgt1
```

```javascript title="Node.js"
async function listAllCharges() {
  const charges = [];
  let startingAfter;

  while (true) {
    const url = new URL("https://api.stripe.com/v1/charges");
    url.searchParams.set("limit", "100");
    if (startingAfter) url.searchParams.set("starting_after", startingAfter);

    const response = await fetch(url, {
      headers: { Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}` },
    });

    if (!response.ok) throw new Error(`Stripe returned ${response.status}`);

    const page = await response.json();
    charges.push(...page.data);

    if (!page.has_more) break;
    startingAfter = page.data.at(-1).id;
  }

  return charges;
}
```

:::tip
公式のライブラリではページング処理が自動的に行われます。Node.jsでは`stripe.charges.list({ limit: 100 })`と`for await`を使って反復処理を行い、Pythonでは返されたリストに対して`.auto_paging_iter()`を呼び出し、Javaでは`StripeCollection`に対して`autoPagingIterable()`を呼び出します。SDKのバージョンに合致するか確認してからその機能を利用してください。
:::

## サーバー側でのフィルタリング

フィルターは、Stripeが結果をページ分割する前に結果セットを絞り込みます。フェッチ処理後にクライアント側でフィルタリングを行うと、コレクション全体を読み込まざるを得なくなります。

| フィルター | 例 | 対象範囲 |
|---|---|---|
| 時間帯 | `created[gte]=1735689600&created[lt]=1738368000` | 料金、払い戻し、残高の取引 |
| ステータス | `status=available` | バランス取引 |
| 顧客 | `customer=cus_QyJ8...` | 費用、支払い意図、請求書 |
| 支払い金額 | `payout=po_1N...` | 一度の支払いに含まれる取引の残高 |

フィルターを組み合わせて、レコンシリエーション処理を1ページ内に表示する。昨日の請求データを読み取る日次処理で、`created`の範囲を指定すれば、そのデータは1ページに収まる。

## オフセット方式とカーソル方式のページネーションの比較

オフセットページネーションでは、行番号100のページをリクエストします。新しいデータがリクエストの間に追加されるとデータベースが更新され、その結果、行番号100は行番号101になり、同じレコードが2回表示されます。カーソルは最後に見たレコードを指します。新しいデータはカーソルの後ろに追加され、ページの順序は変わりません。

この設計にはクライアントにとって2つの影響があります：

- **ページ番号はありません。** 標準のリストエンドポイントには、`page=2` も `total_count` もありません。合計数が必要な場合は、ご自身のストアで結果をカウントしてください。検索エンドポイントについては、次のセクションで説明するように異なります。
- **ランダムアクセスは禁止されています。** `starting_after` を使って前に進み、`ending_before` を使って後ろに戻ります。どちらも200ページ中の40ページにはたどり着きません。

## 検索エンドポイントでは、ページネーションの仕組みが異なります

検索エンドポイントはクエリ文字列を受け取り、オブジェクトカーソルの代わりに`next_page`トークンを返します。

```bash
curl -s -G https://api.stripe.com/v1/charges/search \
  -u "$STRIPE_SECRET_KEY:" \
  -d query="amount>1000 AND status:'succeeded'" | jq '.next_page'
```

次のページを読むためにトークンを`page`として送り返します。`next_page: null`を含む応答がページの終わりを示します。検索結果には`starting_after`が含まれないため、クライアントではこれら2つのページングモデルを別々に扱ってください。

| エンドポイントの種類 | カーソルパラメータ | 終了シグナル |
|---|---|---|
| 標準リスト | `starting_after` | `has_more: false` |
| 検索 | `page` | `next_page: null` |

## 一括読み取りはレート制限の範囲内で行う

1年以上分の未払い料金がある場合、数千件ものリクエストが発生する可能性があります。負荷を分散させ、Stripeからの反応があるまで待機しましょう。

- 一度に1ページずつ読み込んでください。同じコレクションを処理する際は、並行処理の制限を超えないようにしてください。
- `429`内の`Retry-After`ヘッダーを必ず尊重してください。[エラーと再試行](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/errors.md)を参照してください。
- 最後に使用されたカーソル情報を永続的なストレージにキャッシュしておくことで、再起動時に前回の処理から続けることができます。
- 全コレクションを一通り見るよりも、狭い範囲を指定した`created` の使用をお勧めします。

## 次の手順

- ネストされたオブジェクトを展開することで、余分なリクエストなしにページの内容を豊かにします。[ネストされたオブジェクトの処理方法](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/expansion.md)を参照してください。
- バッチ読み取り処理時の再試行ポリシーについては[エラーと再試行](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/errors.md)を参照してください。
- 各行の属性リストを取得するには[残高トランザクションの取得方法](https://pvega62.github.io/software/ja/docs/stripe-api/balance/retrieve-balance-transaction.md)を参照してください。
