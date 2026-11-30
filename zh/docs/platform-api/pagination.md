# 使用光标进行分页

> GET /animals 的光标信封、limit 的取值范围，以及一个在最后一页停止、而不是在空数组处停止的翻页循环。

`GET /animals` 每次请求仅返回一页数据；响应中包含当前页面的记录、指向下一页的光标，以及一个表示是否有更多页面的标志。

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

## 参数

| 参数 | 类型 | 默认值 | 界限 |
|---|---|---|---|
| `limit` | integer | 20 | 1 to 100 |
| `cursor` | 字符串 | 无 | 上一页的 `next_cursor` 值 |

在第一次调用时，省略 `cursor`。后续的所有调用都会发送上一次响应返回的值（保持不变）。

## 阅读标志（flag），而不是数组（array）

一个页面显示的行数可以少于 `limit`，但仍然会保留更多的数据；因为过滤操作是在数据切片之后进行的。页面上显示的20行数据并不能反映其后的所有数据情况。

`has_more: false` 表示内容的结束； `next_cursor` returns `null` 在同一页上；一个以空值（或空字符串）为条件的循环。 `data` 数组会执行到较晚的位置，从而浪费一次调用（即导致不必要的计算或资源消耗）。应该使用循环来替代数组，这样能更高效地处理数据。 `has_more` 该功能仅会停止一次。

## 遍历每个页面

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

## 将光标视为“不可见”的元素（即：光标不参与数据传输或处理过程）

该值编码了服务器所选择的位置信息；如果客户端尝试解码该值并自行构建数据结构，当编码方式发生变化时，解码过程会出错（因为这种变化并未在协议中明确约定）。

应将原始字符串原封不动地传输（无需截断、解码或重新格式化），它可以直接作为查询参数使用；不过某些代理服务器可能会因认为字符串长度过长而对其进行截断——因此请确保保留完整的字符串。

## 保持过滤条件的稳定性（即在整个数据遍历过程中，过滤条件不应发生变化）。

每次遍历时，应始终发送相同的过滤参数（`status`、`species`、`branch_id`、`temperament_tag`）。

如果在遍历过程中修改了过滤条件，所选位置将无法再匹配正确的数据集；此时需要从初始状态（`cursor`）重新开始遍历——这其实与搜索框的运作方式相同（每次输入都会重新生成搜索结果）。

## 返回所有数据的集合

参数`GET /retail/inventory`和`GET /animals/{animalId}/health-records`用于返回一个完整的对象，而非单个页面的数据；库存系统会维护一个商品编号（SKU）到数量的映射关系，每条动物记录都属于特定的动物。

客户端在处理数据时，只需根据 `Array.isArray(body.data)` 的值来区分这两种情况：应按照协议规定的数据结构进行读取，而不是假设数据是一个列表。

## 相关指南

- [错误与问题详情](https://pvega62.github.io/software/zh/docs/platform-api/errors.md)：当使用错误的`limit`参数时，`400`会返回相应的错误信息。
- [速率限制](https://pvega62.github.io/software/zh/docs/platform-api/rate-limits.md)：当页面加载速度过慢时，可能会触发 429 错误（即“请求过多”错误）。
- [交互式 API 参考](https://pvega62.github.io/software/zh/docs/platform-api/reference.md)：可以通过在沙箱网关中输入参数 `cursor` 来测试相关功能。
