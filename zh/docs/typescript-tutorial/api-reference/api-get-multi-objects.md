# multiGetObjects

> Sui TypeScript SDK 中 SuiClient 的 multiGetObjects 方法的详细 API 参考。了解参数模式、响应封装、部分失败处理、分块策略以及用于批量查询链上 Move 对象的代码示例。

## `multiGetObjects`

通过 32 字节十六进制对象 ID，在一次批量请求中检索许多 Sui 对象的链上详细信息和元数据。

使用此方法可在一次网络调用中合并许多对象查询。与逐个查询对象相比，此方法可以减少延迟。`multiGetObjects` 直接读取全节点的本地状态。它无需交易或 gas 即可立即运行。

- **类别：** `SuiClient`
- **软件包：** `@mysten/sui/client`
- **操作类型：** 读取操作

---

## 概述

调用 `multiGetObjects` 比在循环中调用 `getObject` 效率高得多。它通过将多个对象查询合并为单个远程过程调用（RPC），从而降低了网络延迟。

```text title="顺序处理与批量处理的比较"
Sequential getObject (N Round Trips):
App ── getObject(A) ──► Fullnode ──► App ── getObject(B) ──► Fullnode

Batch multiGetObjects (1 Round Trip):
App ──────────── multiGetObjects([A, B, C]) ────────────► Fullnode
App ◄─────────── [ResultA, ResultB, ResultC] ─────────── Fullnode
```

## 签名

```typescript title="签名"
client.multiGetObjects(input: MultiGetObjectsParams): Promise<SuiObjectResponse[]>
```

## 参数

该方法接受一个配置对象，该对象包含以下属性：

| 参数 | 类型 | 是否必填 | 描述 |
| :--- | :--- | :--- | :--- |
| `ids` | `string[]` | **是** | 由 32 字节十六进制对象 ID 组成的数组。 |
| `options` | `SuiObjectDataOptions` | 否 | 用于切换特定数据字段的配置标志。适用于**所有**请求的对象。 |

:::note
大多数公共 RPC 节点通常对每个请求的 ID 数量限制为 50 个。对于更大的批次，必须将数组拆分为多个块（chunk）。
:::

---

## 返回值

返回一个解析为 `SuiObjectResponse` 对象**数组**的 `Promise`。

数组的顺序与请求中传递的 `ids` 顺序完全一致：

```json title="响应"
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

## 使用示例

### 批量获取 NFT 元数据并显示属性
查询一组 NFT ID，以获取链上字段和图片 URL：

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

### 为批量限制分块处理大型 ID 列表
由于大多数公共 RPC 节点对单次请求限制为 50 个项目，对于大型列表请使用分块辅助函数：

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

## 最佳实践

### 按项目处理部分失败
与在出现错误时可能会停止整个批次的标准数据库查询不同，`multiGetObjects` 会针对每个 ID 返回结果。即使其中一个对象失败（例如被交易删除），批次中的其余项目仍会成功返回。请务必对返回数组中的每个项目检查 `data` 与 `error`。

### 依赖索引顺序保持
SDK 严格保留输入数组的索引顺序：
- `results[0]` 对应 `ids[0]`
- `results[1]` 对应 `ids[1]`

您可以依赖此顺序将结果直接映射回原始数据源。

---

## 参见

- **[`getObject`](https://pvega62.github.io/software/zh/docs/typescript-tutorial/api-reference/api-get-object.md)**: 检索单个链上对象的详细信息。
- **[`getOwnedObjects`](https://pvega62.github.io/software/zh/docs/typescript-tutorial/api-reference/api-get-owned-objects.md)**: 列出特定地址拥有的所有对象。
- **[如何获取对象数据](https://pvega62.github.io/software/zh/docs/typescript-tutorial/sui-data-fetcher.md)**: 在 Node.js 脚本中实现读取操作的分步教程。
- **[SuiClient 架构](https://pvega62.github.io/software/zh/docs/typescript-tutorial/sui-client-concept.md)**: `SuiClient` 及读取操作的概念概述。
