# 获取已拥有对象

> 这是 Sui TypeScript SDK 中 SuiClient getOwnedObjects 方法的详细 API 参考。可了解参数模式、基于游标的分页、Move 结构体过滤器以及查询已拥有对象的代码示例。

## `getOwnedObjects`

分页原理：

使用此方法来填充钱包仪表板并管理用户资产清单。一个账户可以持有数千个对象。Sui API 会以分页的形式（基于光标）返回用户拥有的对象。JSON：RPC（JavaScript 对象表示法远程过程调用）用于向 Sui 全节点发送请求；`getOwnedObjects`：直接从全节点状态中读取数据，无需进行交易或消耗 Gas。调用者无需提供钱包签名即可使用该功能。

- **类别：** `SuiClient`
- **软件包：** `@mysten/sui/client`
- **操作类型：** 读取操作
- **交易（Transaction）：** 不需要提供。
- **燃气：**未被消耗
- **钱包签名：** 不需要

---

## 分页的实现原理

调用 `getOwnedObjects` 会从 fullnode 索引中查询分配给目标地址的对象。这些对象的所有权类型为 `AddressOwner`。

Fullnodes 通过分页方式显示查询结果，以避免高延迟和网络超时问题。它们不会在单次响应中返回全部库存信息。

### 可视化分页循环

**图**

```mermaid
flowchart TD
    Start([启动分页]) --> Init["初始化 cursor = null<br/>allObjects = []"]
    Init --> Query["调用 getOwnedObjects<br/>(cursor, limit: 50)"]
    Query --> Resp["接收响应:<br/>data[], hasNextPage, nextCursor"]
    Resp --> Append["将项目追加到<br/>allObjects 数组"]
    Append --> Check{"hasNextPage == true?"}
    Check -->|是| Update["更新 cursor = nextCursor"]
    Check -->|否| Done([返回所有累积的对象])
    Update -.->|下一页| Query
```

**ASCII**

```text
  Pagination Flow (Cursor Loop):

  Start Pagination
        │
        ▼
  Initialize cursor = null
  allObjects = []
        │
        ▼
  Call getOwnedObjects(cursor, limit: 50)
        │
        ▼
  Receive response:
  data[], hasNextPage, nextCursor
        │
        ▼
  Append items to allObjects
        │
        ▼
  hasNextPage == true?
        │
        ├── Yes ─► Update cursor = nextCursor
        │          └──► go back to "Call getOwnedObjects"
        │
        └── No ──► Return all accumulated objects
  ```

## 签名

```typescript title="签名"
client.getOwnedObjects(input: GetOwnedObjectsParams): Promise<PaginatedObjectsResponse>
```

## 参数

该方法接受一个配置对象，该对象包含以下属性：

| 参数 | 类型 | 是否必填 | 描述 |
| :--- | :--- | :--- | :--- |
| `owner` | `string` | **是** | 目标钱包的32字节十六进制地址。 |
| `filter` | `SuiObjectDataFilter` | 否 | 无法根据类型、包或模块来筛选结果。 |
| `options` | `SuiObjectDataOptions` | 否 | 可使用`showType`、`showContent`、`showDisplay`等标志来添加更多详细信息。 |
| `cursor` | `string \| null` | 否 | 使用上一次响应中的`nextCursor`令牌来获取下一页数据。 |
| `limit` | `number` | 否 | 每页的最大项目数量。公共的JSON-RPC节点默认为50个，且不允许超过50个。 |

### `SuiObjectDataFilter`

参数`filter`可以缩小查询范围，从而节省带宽并减少客户端处理负担：

| 过滤键 | 值类型 | 描述 |
| :--- | :--- | :--- |
| `MatchAll` | `SuiObjectDataFilter[]` | 必须满足所有过滤条件。 |
| `MatchAny` | `SuiObjectDataFilter[]` | 只需满足任意一个过滤条件即可。 |
| `StructType` | `string` | 对于完全限定的Move结构类型（如`0x2::coin::Coin<0x2::sui::SUI>`），进行精确匹配。 |
| `Package` | `string` | 匹配指定包内模块中实例化的任何对象。 |
| `MoveModule` | `{ package: string, module: string }` | 匹配特定包内某个模块中定义的任何对象。 |

---

## 返回值

返回一个`Promise`对象，该对象可解析为`PaginatedObjectsResponse`对象：

```json title="响应"
{
  "data": [
    { "data": { "objectId": "0xA...", "version": "1", "type": "0x2::coin::Coin<0x2::sui::SUI>" } },
    { "data": { "objectId": "0xB...", "version": "4", "type": "0x2::coin::Coin<0x2::sui::SUI>" } }
  ],
  "hasNextPage": true,
  "nextCursor": "0x12345...ResultCursor"
}
```

响应数据包含以下字段：

| 字段 | 类型 | 描述 |
| :--- | :--- | :--- |
| `data` | `SuiObjectResponse[]` | 当前页面的对象响应数据数组。 |
| `hasNextPage` | `boolean` | 表示是否存在更多对象页面。 |
| `nextCursor` | `string \| null` | 用于下一次调用的分页令牌（格式为`cursor`）。如果`hasNextPage`为`false`，则`nextCursor`为`null`。 |

---

## 使用示例

### 获取库存列表的第一页
获取某个地址拥有的前5个对象：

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

### 按Move结构类型筛选资产
仅查询用户拥有的SUI代币对象（SUI是该网络的原生代币，排除其他代币和NFT）：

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

### 分页浏览所有拥有的对象
使用`while`循环处理属于某个地址的所有对象：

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

## 常见错误

| 错误代码 | 原因 | 解决方案 |
| :--- | :--- | :--- |
| `cursor_invalid` | 字符串 `cursor` 已过期、格式无效，或来自其他查询。 | 请传递 `nextCursor` 从前一个查询中返回的准确字符串。 |
| `limit_exceeded` | 请求的 `limit` 超出了 FullNode 的页面大小限制（通常为 50 个）。 | 将 `limit` 设置为 50 个或更少的条目。 |

---

## 参见

- [`getObject`](https://pvega62.github.io/software/zh/docs/typescript-tutorial/api-reference/api-get-object.md) 获取链上单个对象的详细信息。
- [`multiGetObjects`](https://pvega62.github.io/software/zh/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) 通过一次批量请求获取多个对象的详细信息。
- [如何获取对象数据](https://pvega62.github.io/software/zh/docs/typescript-tutorial/sui-data-fetcher.md) 提供了在 Node.js 中使用读取操作的逐步教程。
- [SuiClient 架构](https://pvega62.github.io/software/zh/docs/typescript-tutorial/sui-client-concept.md) 解释了 `SuiClient` 和读取操作的概念设计。
