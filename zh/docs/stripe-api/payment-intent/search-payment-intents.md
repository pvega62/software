# 搜索支付意图（Search Payment Intents）

> 使用Stripe搜索查询语言来搜索历史支付意图数据。

查询符合结构化搜索条件的历史支付意图（PaymentIntents）数据。支持在金额、货币、客户、状态和元数据等字段上进行匹配。

GET `https://api.stripe.com/v1/payment_intents/search`

:::warning[一致性延迟]

注意：请勿使用搜索 API 进行实时订单处理或读写确认操作。搜索索引是异步运行的；在正常情况下，新创建的记录会在 1 分钟内显示在结果中。在平台出现故障时，索引延迟可能长达 1 小时。当需要立即获取一致的结果时，请使用 [List PaymentIntents](https://pvega62.github.io/software/zh/docs/stripe-api/payment-intent/list-payment-intents.md) 端点或 Webhook 事件。

:::

## 参数：

**cURL**

```bash title="cURL"
curl -G -X GET https://api.stripe.com/v1/payment_intents/search \
  -u "sk_test_51Mz0...:" \
  --data-urlencode "query=status:'succeeded' AND metadata['order_id']:'ord_9921'" \
  -d "limit=5"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const results = await stripe.paymentIntents.search({
  query: "status:'succeeded' AND metadata['order_id']:'ord_9921'",
  limit: 5,
});

console.log(`Matched ${results.data.length} payment intents`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

results = stripe.PaymentIntent.search(
    query="status:'succeeded' AND metadata['order_id']:'ord_9921'",
    limit=5,
)

print(f"Matched {len(results.data)} payment intents")
```

## 查询参数：

### 查询参数

| 参数 | 类型 | 是否必填 | 描述 |
|-----------|------|----------|-------------|
| `query` | 字符串 | 必填 | 使用 Stripe 的搜索语法输入查询字符串，例如 `status:'succeeded' AND amount>2000`。 |
| `limit` | 整数 | 可选 | 每页返回的记录数量（范围：1–100），默认值为10。 |
| `page` | 字符串 | 可选 | 分页游标；使用上一次响应中返回的`next_page`令牌来获取后续数据。 |
| `expand[]` | 字符串数组 | 可选 | 展开匹配对象中的嵌套属性（例如`expand[]=data.customer`）。 |

## 响应结果

| 代码 | 状态码 | 描述 |
|------|--------|-------------|
| `200` | OK | 返回匹配的搜索结果及分页令牌。 |
| `400` | Bad Request | 搜索查询存在语法错误或使用了不支持的字段过滤器。 |
| `401` | Unauthorized | 未提供有效的密钥或密钥已过期。 |

### 响应示例

`200: OK`

```json title="Response"
{
  "object": "search_result",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "metadata": {
        "order_id": "ord_9921"
      },
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "next_page": null,
  "total_count": 1,
  "url": "/v1/payment_intents/search"
}
```

### 响应属性

| 属性 | 类型 | 描述 |
|-----------|------|-------------|
| `object` | 字符串 | 常量标识符；始终返回 `search_result`。 |
| `data` | 对象数组 | 符合搜索条件的支付意图（PaymentIntent）对象。 |
| `has_more` | 布尔值 | 如果存在更多匹配记录，则设置为 `true`。 |
| `next_page` | 字符串 | 在后续调用中传递给 `page` 的“不透明光标标记”（opaque cursor token）。当没有更多页面可显示时，返回 `null`。 |
| `total_count` | 整数 | 匹配记录的近似总数。 |
| `url` | 字符串 | 相对资源地址。 |

## 错误响应

| HTTP | 状态 | 错误类型 | 代码 | 解决方法
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `search_query_syntax_error` | 根据搜索参考资料，检查引号的使用、布尔运算符（`AND`、`OR`、`NOT`）以及字段名的正确性。 |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "search_query_syntax_error",
    "message": "Malformed search query: unclosed quote at position 18",
    "param": "query"
  }
}
```

## 搜索分页规则

搜索分页机制与标准的 Stripe 列表端点不同：
- 禁止在搜索端点中使用`starting_after`或`ending_before`。
- 从响应中读取`next_page`字段；如果该字段不为空，则直接将其作为`page=<next_page>`提供。
- 搜索游标令牌在30分钟后失效。

## 相关端点和概念

- [ListPaymentIntents](https://pvega62.github.io/software/zh/docs/stripe-api/payment-intent/list-payment-intents.md) – 提供即时数据一致性的标准游标列表端点。
- [分页概念](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/pagination.md) – 将游标的移动过程与搜索令牌的分页机制进行对比。
