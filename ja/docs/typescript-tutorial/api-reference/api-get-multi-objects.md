# multiGetObjects

> Sui TypeScript SDKにおけるSuiClientのmultiGetObjectsメソッドの詳細なAPIリファレンスです。パラメータースキーマ、レスポンスエンベロープ、部分的な失敗処理、チャンクング戦略、およびオンチェーン上での複数オブジェクトの一括照会のためのコード例について解説します。

## `multiGetObjects`

32バイトの16進数Object IDにより、複数のSuiオブジェクトについてオンチェーン詳細およびメタデータを1回のバッチリクエストで取得します。

- クラス: `multiGetObjects`

- **パッケージ:** `SuiClient`
- **パッケージ:** `@mysten/sui/client`
- 概要

---

## 概要

ループ内で`multiGetObjects`を呼び出す方が`getObject`を呼び出すよりもはるかに効率的です。これは、複数のオブジェクトクエリを1つのリモートプロシージャコール（RPC）でまとめることでネットワーク遅延を削減するためです。

```text title="シーケンシャル対バッチ比較"
Sequential getObject (N Round Trips):
App ── getObject(A) ──► Fullnode ──► App ── getObject(B) ──► Fullnode

Batch multiGetObjects (1 Round Trip):
App ──────────── multiGetObjects([A, B, C]) ────────────► Fullnode
App ◄─────────── [ResultA, ResultB, ResultC] ─────────── Fullnode
```

## パラメータ

```typescript title="シグネチャ"
client.multiGetObjects(input: MultiGetObjectsParams): Promise<SuiObjectResponse[]>
```

## パラメータ

パラメータ タイプ 必須 説明

| パラメータ | 型 | 必須 | 説明 |
| :--- | :--- | :--- | :--- |
| `ids` | `string[]` | いいえ | 特定のデータフィールドを切り替えるための設定フラグ。要求された**すべて**のオブジェクトに適用されます |
| `options` | `SuiObjectDataOptions` | いいえ | 特定のデータフィールドをオン/オフにするための設定フラグです。すべてのリクエストされたオブジェクトに適用されます。 |

:::note
ほとんどのパブリックRPCノードでは、通常、1回のリクエストにつき50個のIDという制限が設けられています。これより大きなバッチを処理する場合は、配列を複数のチャンクに分割する必要があります。
:::

---

## 返り値

`Promise`を返し、その値は`SuiObjectResponse`オブジェクトからなる**配列**として解釈されます。

配列の順序は、リクエストで渡された`ids`の順序と完全に一致しています。

```json title="レスポンス"
[
  {
    "data": { "objectId": "0xA...", "version": "1" }
  },
  {
    "error": { "code": "notExists", "object_id": "0xB..." }
  },
  {
    "data": { "objectId": "0xC...", "version": "5" }
  }
]
```

---

## 使用例

### ノンフンジブルトークン（NFT）のメタデータを一括で取得し、その属性を表示する
ノンフンジブルトークン（NFT）のID一覧を照会します。このリクエストでは、オンチェーン上のフィールド情報および画像URLが表示されます。

```javascript title="bulkFetch.js"
const objectIds = ['0x123...', '0x456...', '0x789...'];

const results = await client.multiGetObjects({
    ids: objectIds,
    options: {
        showContent: true,
        showDisplay: true
    }
});

// Process the results
results.forEach((result) => {
    if (result.data) {
        console.log("Found Item:", result.data.display?.data?.name);
    } else {
        console.warn("Item failed to load:", result.error);
    }
});
```

### 大規模なIDリストはバッチ処理の制限に応じて分割します。
ほとんどのパブリックRPCノードでは1回のリクエストで50件までしか取得できないため、大規模なリストには分割処理を用いる必要があります。

```javascript title="chunking.js"
import { chunk } from 'lodash'; // or your own helper

const allIds = [/* ... array of 200 IDs ... */];
const CHUNK_SIZE = 50;
const chunks = chunk(allIds, CHUNK_SIZE);

for (const batch of chunks) {
    const batchResults = await client.multiGetObjects({
        ids: batch,
        options: { showType: true }
    });
    // Process batchResults...
}
```

---

## 最善の実装方法

### 各項目における部分的な失敗に対処する
通常のデータベースクエリとは異なり、`multiGetObjects`はすべてのIDに対して結果を返します。たとえ1つのオブジェクトが削除された場合でも、バッチ内の残りの項目は正常に返されます。返された配列内の各項目については常に`data`と`error`を確認してください。

### インデックス順序の保持
SDKは入力配列のインデックス順序を維持します。
- `results[0]` は `ids[0]` に対応します
- `results[1]` は `ids[1]` に対応します

この順序に従えば、結果を元のデータソースに直接マッピングできます。

---

## 関連項目

- **[`getObject`](https://pvega62.github.io/software/ja/docs/typescript-tutorial/api-reference/api-get-object.md)**：チェーン上のオブジェクトに関する詳細情報を取得する。
- **[SuiClientアーキテクチャ](https://pvega62.github.io/software/ja/docs/typescript-tutorial/api-reference/api-get-owned-objects.md)**：`getOwnedObjects`および読み取り操作の概念的な概要。
- **[オブジェクトデータの取得方法](https://pvega62.github.io/software/ja/docs/typescript-tutorial/sui-data-fetcher.md)**：Node.jsスクリプト内での読み取り操作を使用したステップバイステップのチュートリアル。
- **[SuiClientアーキテクチャ](https://pvega62.github.io/software/ja/docs/typescript-tutorial/sui-client-concept.md)**：`SuiClient`および読み取り操作の概念的な概要。
