# カーソルを使ったページネーション

> GET /animals のカーソルエンベロープ、limit の境界値、空配列ではなく最終ページで停止するページループについて説明します。

`GET /animals` は一度に1ページ分のデータを返します。各レスポンスには、次のページ用のカーソル情報と、他にページが存在するかどうかを示すフラグが含まれます。

```json title="200 OK"
{
  "data": [
    { "id": "pet_krypto_210", "name": "Krypto", "status": "AVAILABLE" },
    { "id": "pet_luna_118", "name": "Luna", "status": "AVAILABLE" }
  ],
  "next_cursor": "eyJvZmZzZXQiOjQwfQ",
  "has_more": true
}
```

## パラメータ

| パラメータ | タイプ | デフォルト値 | 範囲 |
|---|---|---|---|
| `limit` | integer | 20 | 1 to 100 |
| `cursor` | 文字列 | なし | 前のページからの `next_cursor` の値 |

最初の呼び出しでは `cursor` を省略してください。それ以降の呼び出しでは、前回のレスポンスで返された値が変更されることなく送信されます。

## 配列ではなくフラグを読み取る

ページに表示される行数が`limit`未満であっても、フィルタリング処理が実行された後にさらに多くのデータが残る場合があります。ページ上に20行表示されていても、その後にあるデータ量については何も示されません。

`has_more: false`は処理の終了を示し、`next_cursor`はその同じページ上で`null`を返します。空の`data`配列に基づくループは途中で終了し、無駄な処理が発生します。一方、`has_more`に基づくループは正確に1回だけ実行されます。

## すべてのページを順に処理する

```bash
cursor=""
while :; do
  page=$(curl -s -G https://api.bludhavenpets.com/v1/animals \
    --data-urlencode "status=AVAILABLE" \
    --data-urlencode "limit=100" \
    --data-urlencode "cursor=${cursor}")
  echo "$page" | jq -r '.data[] | [.id, .name] | @tsv'
  has_more=$(echo "$page" | jq -r '.has_more')
  [ "$has_more" = "true" ] || break
  cursor=$(echo "$page" | jq -r '.next_cursor')
done
```

```javascript title="Node.js"
async function listAvailableAnimals(token) {
  const animals = [];
  let cursor = '';

  for (;;) {
    const url = new URL('https://api.bludhavenpets.com/v1/animals');
    url.searchParams.set('status', 'AVAILABLE');
    url.searchParams.set('limit', '100');
    if (cursor) url.searchParams.set('cursor', cursor);

    const response = await fetch(url, {
      headers: { Authorization: `Bearer ${token}` },
    });
    if (!response.ok) throw new Error(`List failed with ${response.status}`);

    const page = await response.json();
    animals.push(...page.data);
    if (!page.has_more) return animals;
    cursor = page.next_cursor;
  }
}
```

```python title="Python"
import requests


def list_available_animals(token):
    animals = []
    cursor = ""
    while True:
        params = {"status": "AVAILABLE", "limit": 100}
        if cursor:
            params["cursor"] = cursor
        response = requests.get(
            "https://api.bludhavenpets.com/v1/animals",
            params=params,
            headers={"Authorization": f"Bearer {token}"},
            timeout=20,
        )
        response.raise_for_status()
        page = response.json()
        animals.extend(page["data"])
        if not page["has_more"]:
            return animals
        cursor = page["next_cursor"]
```

## カーソルを不透明なものとして扱う

その値はサーバーが選択した位置を表している。それを解読して独自のデータ構造を作成するクライアントは、エンコーディングが変更された場合に正しく動作しなくなる（ただし、その変更が契約違反とはならない）。

その文字列をトリミングや再フォーマットせずにそのまま送信する。クエリパラメータに収まるようにする。一部のプロキシでは長さが不適切と判断されて文字列が切り捨てられる場合もあるが、値全体を保持する。

## フィルタは一定に保つ

カーソルはそれを生成したフィルターセットに属している。1回の処理（ウォーク）の各ページで `status`, `species`, `branch_id`, `temperament_tag` を変更せずに送信する。

フィルターを処理中に変更すると、その位置はもはや同じ結果セットを示さなくなる。フィルターが変更された場合は `cursor` を初期状態に戻して再開する。これは検索ボックスがキー入力ごとに行う動作と同じです。

## すべてのデータを返すコレクション

`GET /retail/inventory` と `GET /animals/{animalId}/health-records` は1つの完全なオブジェクトを返す。インベントリにはSKUのマップが保存されており、健康記録は1匹の動物に属している。

カーソルの動きを制御するクライアントは、`Array.isArray(body.data)` 上の1つの処理ルーチンで両方のケースを処理する。契約で定義された形状を読み取り、リストとして仮定しない。

## 関連ガイド

- [エラーと問題の詳細](https://pvega62.github.io/software/ja/docs/platform-api/errors.md) – 悪い`limit`が返す`400`内容について。
- [レートリミット](https://pvega62.github.io/software/ja/docs/platform-api/rate-limits.md) – 広範囲にわたるページ処理が引き起こす「429エラー」
- [インタラクティブAPIリファレンス](https://pvega62.github.io/software/ja/docs/platform-api/reference.md) – サンドボックスゲートウェイで`cursor`パラメータを実行する
