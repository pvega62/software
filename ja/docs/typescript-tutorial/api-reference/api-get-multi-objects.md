# multiGetObjects

> Sui TypeScript SDKにおけるSuiClientのmultiGetObjectsメソッドの詳細なAPIリファレンスです。パラメータースキーマ、レスポンスエンベロープ、部分的な失敗処理、チャンクング戦略、およびオンチェーン上での複数オブジェクトの一括照会のためのコード例について解説します。

## `multiGetObjects`

このメソッドを使用すると、複数のオブジェクトクエリを1回のネットワーク呼び出しにまとめることができます。この方法により、オブジェクトを個別にクエリする場合に比べてレイテンシを低減できます。`multiGetObjects` は、フルノードのローカル状態から直接読み取ります。トランザクションやガスを必要とせず、即座に実行されます。

- **パッケージ:** `SuiClient`
- **パッケージ:** `@mysten/sui/client`
- **操作の種類：** 読み取り操作

---

## 概要

ループ内で`multiGetObjects`を呼び出す方が`getObject`を呼び出すよりもはるかに効率的です。これは、複数のオブジェクトクエリを1つのリモートプロシージャコール（RPC）でまとめることでネットワーク遅延を削減するためです。

32バイトの16進数オブジェクトIDを指定することで、多数のSuiオブジェクトのオンチェーン詳細情報とメタデータを、1回のバッチリクエストで取得します。
```text title="Sequential vs batch comparison"
Sequential getObject (N Round Trips):
App ── getObject(A) ──► Fullnode ──► App ── getObject(B) ──► Fullnode

Batch multiGetObjects (1 Round Trip):
App ──────────── multiGetObjects([A, B, C]) ────────────► Fullnode
App ◄─────────── [ResultA, ResultB, ResultC] ─────────── Fullnode
```

## パラメータ

```typescript title="Signature"
client.multiGetObjects(input: MultiGetObjectsParams): Promise<SuiObjectResponse[]>
```

## パラメータ

このメソッドは、以下のプロパティを持つ設定オブジェクトを受け取ります：

| パラメータ | 型 | 必須 | 説明 |
| :--- | :--- | :--- | :--- |
| `ids` | `string[]` | いいえ | 特定のデータフィールドを切り替えるための設定フラグ。リクエストされた**すべて**のオブジェクトに適用されます |
| `options` | `SuiObjectDataOptions` | いいえ | 特定のデータフィールドの表示/非表示を切り替えるための設定フラグ。リクエストされた**すべての**オブジェクトに適用されます。 |

:::note
ほとんどのパブリックRPCノードでは、通常、1回のリクエストにつき50個のIDという制限が設けられています。これより大きなバッチを処理する場合は、配列を複数のチャンクに分割する必要があります。
:::

---

## 戻り値

`Promise`を返し、その値は`SuiObjectResponse`オブジェクトからなる**配列**として解釈されます。

配列の順序は、リクエストで渡された`ids`の順序と完全に一致しています。

```json title="Response"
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
- `results[0]` corresponds to `ids[0]`
- `results[1]` corresponds to `ids[1]`

この順序に従えば、結果を元のデータソースに直接マッピングできます。

---

## 関連項目

- **[`getObject`](https://pvega62.github.io/software/ja/docs/typescript-tutorial/api-reference/api-get-object.md)**：チェーン上のオブジェクトに関する詳細情報を取得する。
- **[SuiClientアーキテクチャ](https://pvega62.github.io/software/ja/docs/typescript-tutorial/api-reference/api-get-owned-objects.md)**：`getOwnedObjects`および読み取り操作の概念的な概要。
- **[オブジェクトデータの取得方法](https://pvega62.github.io/software/ja/docs/typescript-tutorial/sui-data-fetcher.md)**：Node.jsスクリプト内での読み取り操作を使用したステップバイステップのチュートリアル。
- **[SuiClientアーキテクチャ](https://pvega62.github.io/software/ja/docs/typescript-tutorial/sui-client-concept.md)**：`SuiClient`および読み取り操作の概念的な概要。
