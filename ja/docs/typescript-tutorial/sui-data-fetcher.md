# オブジェクトデータの取得方法

> Sui `devnet`からオブジェクトデータを取得する方法に関するチュートリアルです。

初めてSuiの読み取り操作を行う開発者は、このチュートリアルに従ってください。
Node.jsを使用して、Sui `devnet`から原始的なオブジェクトデータを取得し、その内容を確認するスクリプトを作成してください。

---

## 概要

このチュートリアルでは、`SuiClient`を使用して**読み取り操作**を行います。**Sui `devnet`**からオンチェーン上の**非代替トークン**オブジェクトを照会し、その属性を確認します。

このチュートリアルでは軽量なNode.jsスクリプトを作成します。このスクリプトはネットワークに接続し、リクエストしたオブジェクトの情報を出力します。

## 前提条件

- **Node.js:** v18.0.0以降
- **パッケージマネージャ:** `npm`または`yarn`
- テルミナルへのアクセス権および基本的なコマンドライン操作のスキル

---

## 1. プロジェクトの設定

1. 新しいディレクトリを作成し、開きます。
    ```bash title="Terminal"
    mkdir sui-data-fetcher && cd sui-data-fetcher
    ```

2. Node.jsプロジェクトを初期化し、ESモジュール用に設定します。
    ```bash title="Terminal"
    npm init -y
    npm pkg set type="module"
    ```

3. Sui TypeScript SDKをインストールします。
    ```bash title="Terminal"
    npm install @mysten/sui
    ```

## 2. クライアントの初期化

`index.js`という名前のファイルを作成します。まずクライアントをインポートし、`devnet`に接続します。

```javascript title="index.js"
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client';

// Configuration
const NETWORK = 'devnet';

// 1. Initialize the client
// getFullnodeUrl automatically resolves the correct RPC endpoint for 'devnet'
const client = new SuiClient({
	url: getFullnodeUrl(NETWORK),
});

console.log(`✅ Connected to Sui ${NETWORK}`);
```

## 3. クエリロジックの記述

既知の「`devnet`非代替トークン」オブジェクトに対してクエリを実行します。
:::note
ネットワークの都合で`devnet`上のオブジェクトが頻繁に削除される場合があります。下記のIDが利用できない場合は、[Sui Explorer](https://suiscan.xyz/devnet/home)から新しいオブジェクトIDを探す必要があるかもしれません。
:::
`index.js`に以下のコードを追加してください。

```javascript title="index.js"
// A known Object ID on devnet (Example NFT)
const TARGET_OBJECT_ID = '0x7d6539b7a423b035109b823e20c641c73defd23b8f3107b38d1d368688c2797c';

async function fetchObjectData() {
	try {
		console.log(`🔍 Querying object: ${TARGET_OBJECT_ID}...`);

		// 2. Execute the fetch
		const response = await client.getObject({
			id: TARGET_OBJECT_ID,
			// "options" determines how much data the node returns.
			// We strictly request the content (fields) to keep the payload small.
			options: {
				showContent: true,
				showType: true
			}
		});

		// 3. Handle the response
		if (response.error) {
			throw new Error(`Object not found: ${response.error.code}`);
		}

		console.log('--- Object Data ---');
		console.dir(response.data, { depth: null, colors: true });

	} catch (err) {
		console.error('❌ Query failed:', err.message);
	}
}

fetchObjectData();
```

## 4. 実行と検証

テルミナルでスクリプトを実行します。

```bash title="Terminal"
node index.js
```

### 出力内容の理解

このようなJSON構造が表示されるはずです：

```json title="Output"
{
  "objectId": "0x7d...",
  "version": "120",
  "digest": "AuF...",
  "type": "0x2::devnet_nft::DevNetNFT",
  "content": {
    "dataType": "moveObject",
    "fields": {
      "name": "Sui DevNet NFT",
      "description": "An NFT created by the Sui DevNet",
      "url": "ipfs://..."
    }
  }
}
```

- **`digest`**: オブジェクトのバージョンを確認するためのハッシュ値。
- **`type`**: 具体のMove言語タイプの定義（例：`Package::Module::Type`）。
- **`content.fields`**: チェーン上に保存されているデータ（非代替トークンの名前、説明、画像のウェブアドレスなど）。

---

## 次のステップ

出力結果にはオブジェクトデータが含まれています。`options`パラメーターでクエリが返すデータを制御できます。以下のリソースを参照してください：

- すべての利用可能な応答オプションやフィルターについては、[`getObject` APIリファレンス](https://pvega62.github.io/software/ja/docs/typescript-tutorial/api-reference/api-get-object.md)をご覧ください。
- バッチクエリについては、「[バッチでオブジェクトを取得する方法](https://pvega62.github.io/software/ja/docs/typescript-tutorial/api-reference/api-get-multi-objects.md)」および「[所有しているオブジェクトを取得する方法](https://pvega62.github.io/software/ja/docs/typescript-tutorial/api-reference/api-get-owned-objects.md)」を参照してください。
- 次のチュートリアル「[書き込み操作を使用してトランザクションを送信する](https://pvega62.github.io/software/ja/docs/typescript-tutorial/write-transaction-tutorial.md)」に進んで、チェーン上の状態変更を構築・送信してください。
