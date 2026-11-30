# 列出所有退款记录

> 按收费类型或支付意图筛选的历史退款记录（分页显示）

请在服务器端执行此请求；切勿在客户端代码中暴露API密钥。

GET `https://api.stripe.com/v1/refunds`

:::note[安全性]

请在服务器端执行此调用。请勿在客户端代码中暴露机密 API 密钥。
:::

## 示例

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/refunds?limit=3&charge=ch_1NirD82eZvKYlo2CIvbtLWuY" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refunds = await stripe.refunds.list({
  limit: 3,
  charge: 'ch_1NirD82eZvKYlo2CIvbtLWuY',
});

console.log(`Fetched ${refunds.data.length} refund records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refunds = stripe.Refund.list(
    limit=3,
    charge="ch_1NirD82eZvKYlo2CIvbtLWuY",
)

print(f"Fetched {len(refunds.data)} refund records")
```

## 参数

### 参数 | 类型 | 是否必填 | 说明

| 参数 | 类型 | 必填 | 说明 |
|-----------|------|----------|-------------|
| `limit` | 整数 | 可选 | 需要返回的对象数量，范围为 1 至 100。默认值为 10。 |
| `starting_after` | 字符串 | 可选 | 光标位置。传递一个对象ID（`re_123`）以获取后续的记录片段。 |
| `ending_before` | 字符串 | 可选 | 光标位置。传递一个对象ID（`re_123`）以获取之前的记录片段。 |
| `charge` | 字符串 | 可选 | 将退款过滤为针对特定收费标识符（`ch_123`）发出的退款。 |
| `payment_intent` | 字符串 | 可选 | 将退款过滤为针对特定支付意图（`pi_123`）发出的退款。 |
| `created` | 对象 | 可选 | 使用比较运算符（如`created[gte]=1690000000`）按Unix时间戳进行过滤。 |
| `expand[]` | 字符串数组 | 可选 | 展开每个返回元素的嵌套属性（例如`expand[]=data.balance_transaction`）。 |

## 响应结果

| 代码 | 状态码 | 描述 |
|------|--------|-------------|
| `200` | OK | 返回分页的退款对象集合。 |
| `400` | Bad Request | 参数验证失败（例如指定了无效的限制值）。 |
| `401` | Unauthorized | 未授权或密钥已过期。 |

### 响应示例

`200: OK`

```json title="Response"
{
  "object": "list",
  "data": [
    {
      "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
      "object": "refund",
      "amount": 2120,
      "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
      "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
      "created": 1692942318,
      "currency": "usd",
      "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "reason": "requested_by_customer",
      "status": "succeeded"
    }
  ],
  "has_more": false,
  "url": "/v1/refunds"
}
```

### 响应属性（Response Attributes）

| 属性（Attribute） | 类型（Type） | 描述（Description） |
|-----------|------|-------------|
| `object` | 字符串（string） | 常量标识符（Constant identifier），始终返回 `list`。 |
| `data` | 对象数组（array of objects） | 包含符合查询条件的退款记录（Refund objects）。 |
| `has_more` | 布尔值（boolean） | 如果存在超出当前显示范围的记录，则设置为 `true`。 |
| `url` | 字符串（string） | 数据集合的相对资源地址（Relative resource address）。 |

## 错误响应（Error Responses）

| HTTP 状态 | 错误类型 | 代码 | 解决方案 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | 将 `limit` 作为 1 到 100 之间的整数值传递。 |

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

## 相关端点与概念（Related Endpoints and Concepts）

- [创建退款](https://pvega62.github.io/software/zh/docs/stripe-api/refund/create-refund.md)：为顾客办理全额或部分退款。
- [查询退款信息](https://pvega62.github.io/software/zh/docs/stripe-api/refund/retrieve-refund.md)：查看特定退款的处理进度及参考编号。
- [分页功能](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/pagination.md)：使用`starting_after`来指导光标在页面间的移动（即实现分页浏览）。
