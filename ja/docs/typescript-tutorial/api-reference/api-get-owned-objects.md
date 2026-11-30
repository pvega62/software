# getOwnedObjects

> Sui TypeScript SDK の SuiClient `getOwnedObjects` メソッドの詳細な API リファレンスです。パラメータスキーマ、カーソルベースのページネーション、Move 構造体フィルター、所有オブジェクトを照会するコード例を解説します。

## `getOwnedObjects`

- パッケージ: `mcbackend`

この方法を使用してウォレットのダッシュボードを埋め込み、ユーザーのインベントリを管理します。1つのアカウントで数千個のオブジェクトを保持することができます。Sui APIは、カーソルベースのページング機能を備えた形で所有しているオブジェクトを返します。JSON RPC（JavaScript Object Notation Remote Procedure Call）はこのリクエストをSuiのフルノードに送信します。`getOwnedObjects`はフルノードの状態からデータを読み取り、トランザクションやガス費用なしで即座に処理を実行します。呼び出し側はウォレットの署名を必要としません。

- **クラス:** `SuiClient`
- **パッケージ:** `@mysten/sui/client`
- **- **ウォレット署名**: 不要
- **## ページングの仕組み**
- **### ページングの流れの視覚化**
- **## 署名**

---

## ページネーションの仕組み

`getOwnedObjects`を呼び出すと、ターゲットアドレスに割り当てられたオブジェクトのfullnodeインデックスが取得されます。所有権の種類は`AddressOwner`です。

Fullnodesは高い遅延やネットワークタイムアウトを避けるために結果をページングして表示します。すべての在庫情報を一度のレスポンスで返すことはありません。

### ページネーションループの可視化

**Diagram**

```mermaid
flowchart TD
    Start([ページネーションを開始]) --> Init["カーソル = null を初期化<br/>allObjects = []"]
    Init --> Query["getOwnedObjects を呼び出す<br/>(cursor, limit: 50)"]
    Query --> Resp["レスポンスを受信:<br/>data[], hasNextPage, nextCursor"]
    Resp --> Append["allObjects 配列に<br/>項目を追加"]
    Append --> Check{"hasNextPage == true?"}
    Check -->|はい| Update["カーソル = nextCursor を更新"]
    Check -->|いいえ| Done([蓄積したすべてのオブジェクトを返す])
    Update -.->|次のページ| Query
```

**ASCII**

```text
  ページネーションの流れ（カーソルループ）:

  ページネーションを開始
        │
        ▼
  カーソル = null を初期化
  allObjects = []
        │
        ▼
  getOwnedObjects(cursor, limit: 50) を呼び出す
        │
        ▼
  レスポンスを受信:
  data[], hasNextPage, nextCursor
        │
        ▼
  allObjects に項目を追加
        │
        ▼
  hasNextPage == true?
        │
        ├── はい ─► カーソル = nextCursor を更新
        │         └──► 「getOwnedObjects を呼び出す」に戻る
        │
        └── いいえ ──► 蓄積したすべてのオブジェクトを返す
  ```

## シグネチャ

```typescript title="Signature"
client.getOwnedObjects(input: GetOwnedObjectsParams): Promise<PaginatedObjectsResponse>
```

## パラメータ

このメソッドは、以下のプロパティを持つ設定オブジェクトを受け取ります：

| パラメータ | 型 | 必須 | 説明 |
| :--- | :--- | :--- | :--- |
| `owner` | `string` | **はい** | ターゲットウォレットの32バイトの16進数アドレス。 |
| `filter` | `SuiObjectDataFilter` | いいえ | 結果をタイプ、パッケージ、またはモジュールでフィルタリングするための基準はありません。 |
| `options` | `SuiObjectDataOptions` | いいえ | `showType`、`showContent`、`showDisplay`などのフラグを使用して詳細を追加できます。|
| `cursor` | `string \| null` | いいえ | 前回のレスポンスから得た`nextCursor`トークンを使用して次のページを取得します。|
| `limit` | `number` | いいえ | 1ページあたりの最大アイテム数。公開されているJSON-RPCノードではデフォルトで50件であり、50件を超えることはできません。|

### `SuiObjectDataFilter`

`filter`パラメータによりfullnodeでのクエリが絞り込まれ、帯域幅とクライアント側の処理が節約されます：

| フィルターキー | 値の種類 | 説明 |
| :--- | :--- | :--- |
| `MatchAll` | `SuiObjectDataFilter[]` | すべてのフィルター基準を満たす必要があります。|
| `MatchAny` | `SuiObjectDataFilter[]` | いずれかのフィルター基準を満たす必要があります。|
| `StructType` | `string` | `0x2::coin::Coin<0x2::sui::SUI>`のような完全修飾されたMove Struct型との正確なマッチです。|
| `Package` | `string` | 指定されたパッケージID内のモジュールからインスタンス化された任意のオブジェクトとマッチします。|
| `MoveModule` | `{ package: string, module: string }` | パッケージ内の特定のモジュールで定義された任意のオブジェクトとマッチします。|

---

## 戻り値

`Promise`を返し、これは`PaginatedObjectsResponse`オブジェクトに解決されます：

```json title="Response"
{
  "data": [
    { "data": { "objectId": "0xA...", "version": "1", "type": "0x2::coin::Coin<0x2::sui::SUI>" } },
    { "data": { "objectId": "0xB...", "version": "4", "type": "0x2::coin::Coin<0x2::sui::SUI>" } }
  ],
  "hasNextPage": true,
  "nextCursor": "0x12345...ResultCursor"
}
```

レスポンスエンベロープには以下のフィールドが含まれます：

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `data` | `SuiObjectResponse[]` | 現在のページのオブジェクトレスポンスエンベロープの配列。|
| `hasNextPage` | `boolean` | さらに多くのオブジェクトページが存在するかどうかを示します。|
| `nextCursor` | `string \| null` | 次の呼び出しで`cursor`として渡すためのページネーショントークン。`hasNextPage`が`false`の場合、`nextCursor`は`null`です。|

---

## 使用例

### インベントリの最初のページを取得する
あるアドレスが所有する最初の5つのオブジェクトを取得する：

```javascript title="basicInventory.js"
const response = await client.getOwnedObjects({
    owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
    limit: 5,
    options: { showType: true }
});

response.data.forEach((item) => {
    if (item.data) {
        console.log(`ID: ${item.data.objectId}, Type: ${item.data.type}`);
    }
});
```

### Move構造体の型でアセットをフィルタリングする
ユーザーが所有するSUIコインオブジェクトのみをクエリする。SUIはネットワークのネイティブコインです。他のトークンやNFTは除外します：

```javascript title="filterCoins.js"
const response = await client.getOwnedObjects({
    owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
    filter: {
        StructType: '0x2::coin::Coin<0x2::sui::SUI>'
    },
    options: { showContent: true }
});

console.log(`Found ${response.data.length} SUI coin objects`);
```

### 所有されているすべてのオブジェクトをページ単位で処理する
`while`ループを使用して、あるアドレスに属するすべてのオブジェクトを処理する：

```javascript title="pagination.js"
let hasNextPage = true;
let nextCursor = null;
const allObjects = [];

while (hasNextPage) {
    const response = await client.getOwnedObjects({
        owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
        cursor: nextCursor,
        limit: 50
    });

    allObjects.push(...response.data);
    
    hasNextPage = response.hasNextPage;
    nextCursor = response.nextCursor;
}

console.log(`Total objects fetched: ${allObjects.length}`);
```

---

## よくあるエラー

| エラーコード | 原因 | 解決策 |
| :--- | :--- | :--- |
| `cursor_invalid` | `cursor` 文字列が有効期限を過ぎている、不正な形式をしている、または別のクエリからのものです。 | 前のクエリで `nextCursor` が返した正確な文字列を渡してください。 |
| `limit_exceeded` | リクエストされた `limit` のサイズが FullNode のページ制限（通常は 50）を超えています。 | `limit` を 50 件以下に設定してください。 |

---

## 関連項目

- [`getObject`](https://pvega62.github.io/software/ja/docs/typescript-tutorial/api-reference/api-get-object.md) 1 つのオンチェーンオブジェクトの詳細を取得します。
- [`multiGetObjects`](https://pvega62.github.io/software/ja/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) 一度のリクエストで複数のオブジェクトの詳細を取得します。
- [オブジェクトデータの取得方法](https://pvega62.github.io/software/ja/docs/typescript-tutorial/sui-data-fetcher.md) Node.js での読み取り操作の使い方に関するステップバイステップのチュートリアルです。
- [SuiClient アーキテクチャ](https://pvega62.github.io/software/ja/docs/typescript-tutorial/sui-client-concept.md) `SuiClient` および読み取り操作の概念的な設計について説明しています。
