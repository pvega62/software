# 如何获取对象数据

> 本教程介绍了如何从 Sui `devnet` 中获取对象数据。初次使用 Sui 的开发者可以参考本教程。

正在开发首个 Sui 读取操作的开发者可以参考本教程。
使用 Node.js 编写一个脚本，从 Sui `devnet` 中检索并检查原始对象数据。

---

## 概述

在本教程中，您将使用 `SuiClient` 执行**读取操作**。您会针对链上的**非同质化代币**对象查询 **Sui `devnet`**，然后检查该对象的属性。

本教程会构建一个轻量级的 Node.js 脚本。该脚本连接到网络，并打印您所请求对象的 JSON 数据。

## 先决条件

- **Node.js:** v18.0.0 或更高版本。
- **包管理器：** `npm` 或 `yarn`。
- 访问终端并掌握基本的命令行操作。

---

## 1. 设置项目

1.  创建一个新的目录并打开它：
    ```bash title="终端"
    mkdir sui-data-fetcher && cd sui-data-fetcher
    ```

2.  初始化一个 Node.js 项目并配置为使用 ES Modules：
    ```bash title="终端"
    npm init -y
    npm pkg set type="module"
    ```

3.  安装 Sui TypeScript SDK：
    ```bash title="终端"
    npm install @mysten/sui
    ```

## 2. 初始化客户端

创建一个名为 `index.js` 的文件。首先导入所需的客户端库，并将其连接到 `devnet`。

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

## 3. 编写查询逻辑

查询一个已知的“`devnet` 非同质化代币”对象。
:::note
在 `devnet` 上，网络清理操作会频繁删除相关对象。如果下面的 ID 失效了，您可能需要从 [Sui Explorer](https://suiscan.xyz/devnet/home) 中获取一个新的对象 ID。
:::
将以下代码添加到 `index.js` 中：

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

## 4. 运行并验证

在终端中运行该脚本：

```bash title="终端"
node index.js
```

### 理解输出结果

您应该会看到如下所示的 JSON 结构：

```json title="输出"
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

- `digest`：用于验证对象版本的哈希值。
- `type`：具体的 Move 语言类型定义（例如 `Package::Module::Type`）。
- `content.fields`：存储在链上的数据，例如非同质化代币的名称、描述以及图片的网址。

---

## 下一步操作

原始对象数据已显示在输出结果中。`options` 参数用于控制查询返回的数据类型。请参考以下资源：

- 查阅 [`getObject` API 参考文档](https://pvega62.github.io/software/zh/docs/typescript-tutorial/api-reference/api-get-object.md)，了解所有可用的响应选项和过滤条件。
- 阅读 [如何批量获取对象](https://pvega62.github.io/software/zh/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) 和 [如何获取自己拥有的对象](https://pvega62.github.io/software/zh/docs/typescript-tutorial/api-reference/api-get-owned-objects.md)，以进行批量查询。
- 继续学习下一个教程：[使用写入操作发送交易](https://pvega62.github.io/software/zh/docs/typescript-tutorial/write-transaction-tutorial.md)，从而构建并提交链上的状态变更。
