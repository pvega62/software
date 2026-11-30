# 列出所有支付意图（List all Payment Intents）

> 使用基于光标的分页功能，查询和筛选历史支付意图（PaymentIntents）数据。

返回一个按创建日期降序排列的 PaymentIntents 列表，该列表支持使用光标进行页面导航。

GET `https://api.stripe.com/v1/payment_intents`

:::note[安全性]

请务必在服务器端执行此调用。请勿在客户端代码中暴露机密 API 密钥。
:::

## 参数（## Parameters）

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/payment_intents?limit=3&customer=cus_9921" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntents = await stripe.paymentIntents.list({
  limit: 3,
  customer: 'cus_9921',
});

console.log(`Fetched ${paymentIntents.data.length} records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intents = stripe.PaymentIntent.list(
    limit=3,
    customer="cus_9921",
)

print(f"Fetched {len(payment_intents.data)} records")
```

## 参数

### 参数 | 类型 | 是否必填 | 描述

| 参数 | 类型 | 必填 | 说明 |
|-----------|------|----------|-------------|
| `limit` | 整数 | 可选 | 需返回的对象数量（范围：1–100），默认值为10。 |
| `starting_after` | 字符串 | 可选 | 光标位置。传递一个对象ID以获取此记录之前创建的结果片段。 |
| `ending_before` | 字符串 | 可选 | 光标位置。传递一个对象ID以获取此记录之前的结果片段。 |
| `customer` | 字符串 | 可选 | 过滤结果，仅返回与特定客户ID关联的PaymentIntents。 |
| `created` | 对象 | 可选 | 使用`created[gte]=1690000000`等比较运算符按Unix时间戳进行过滤。 |
| `expand[]` | 字符串数组 | 可选 | 展开每个返回元素中的嵌套属性（例如`expand[]=data.latest_charge`）。 |

## Code | 状态码 | 描述

| 代码 | 状态 | 描述 |
|------|--------|-------------|
| `200` | Bad Request | 参数验证错误（例如指定的限制值超过100）。 |
| `400` | Unauthorized | 未授权或密钥已过期。 |
| `401` | 未经授权 | 密钥缺失或已过期。 |

### 响应示例

`200: OK`

```json title="Response"
{
  "object": "list",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "url": "/v1/payment_intents"
}
```

### 响应属性

| 属性 | 类型 | 描述 |
|-----------|------|-------------|
| `object` | 字符串 | 常量标识符；始终返回 `list`。 |
| `data` | 对象数组 | 包含符合查询条件的 PaymentIntent 对象的数组。 |
| `has_more` | 布尔值 | 如果存在超出当前显示范围的记录，则设置为 `true`。 |
| `url` | 字符串 | 数据集合的相对资源地址。 |

## 错误响应

| HTTP 状态 | 错误类型 | 代码 | 解决方案 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | `limit` 应以整数形式输入（范围：1–100）。 |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## 游标分页机制

Stripe 使用基于游标的分页方式（通过 `starting_after` 和 `ending_before`），而非页码或偏移量。要向前翻页：
1. 使用 `limit=100` 发出初始请求。
2. 如果 `has_more` 的值等于 `true`，则读取 `data` 数组中最后一个元素的 `id` 部分内容。
3. 再次调用该端点，并传入 `starting_after=<last_id>` 参数。

## 相关端点和概念：

- [创建一个 PaymentIntent](https://pvega62.github.io/software/zh/docs/stripe-api/payment-intent/create-payment-intent.md)。启动结账流程。
- [分页概念](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/pagination.md)：深入探讨光标语义及过滤规则。
- [搜索 PaymentIntents](https://pvega62.github.io/software/zh/docs/stripe-api/payment-intent/search-payment-intents.md)：在历史记录中执行结构化的 Lucene 风格搜索查询。
