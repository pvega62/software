# 查询账户余额

> 查询所有支持货币中可用于支付的当前资金以及待结算的资金。

请始终从安全服务器调用此接口；切勿在客户端应用程序中泄露密钥。

GET `https://api.stripe.com/v1/balance`

:::note[安全性]

请务必从您的安全服务器调用此端点。切勿在客户端应用程序中暴露密钥。
:::

## 示例

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const balance = await stripe.balance.retrieve();
console.log('Available USD:', balance.available[0].amount);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

balance = stripe.Balance.retrieve()
print(f"Available USD: {balance.available[0].amount}")
```

## 参数

### 参数 | 类型 | 是否必填 | 描述

| 参数 | 类型 | 必填 | 说明 |
|-----------|------|----------|-------------|
| `expand[]` | 字符串数组 | 可选 | 用于标识需要内联展开的嵌套对象。请查阅 API 参考文档，确认您的账户类型支持哪些路径。 |

## 响应结果

| 代码 | 状态 | 描述 |
|------|--------|-------------|
| `200` | 成功 | 返回完整的余额信息。 |
| `401` | 未授权 | 请求缺少有效的 API 密钥或提供的密钥已过期。 |
| `403` | 被禁止 | 该用户没有权限访问“Balance”资源。 |

### 响应示例

`200: OK`

```json title="Response"
{
  "object": "balance",
  "available": [
    {
      "amount": 202900,
      "currency": "usd",
      "source_types": {
        "card": 202900
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 42000,
      "currency": "usd",
      "source_types": {
        "card": 42000
      }
    }
  ],
  "instant_available": [
    {
      "amount": 150000,
      "currency": "usd",
      "source_types": {
        "card": 150000
      }
    }
  ],
  "refund_and_dispute_prefunding": {
    "available": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ],
    "pending": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ]
  }
}
```

### 响应属性

| 属性 | 类型 | 描述 |
|-----------|------|-------------|
| `object` | 字符串 | 常量标识符；始终返回 “`balance`”。 |
| `available` | 对象数组 | 每种货币可用于转账或支付的资金；每个元素包含 “`amount`”、“`currency`” 和 “`source_types`”。 |
| `pending` | 对象数组 | 最近未结算的付款金额（按货币分类）；资金会在银行清算完成后变为可用状态。 |
| `instant_available` | 对象数组 | 注册了“即时支付”（Instant Payouts）功能后，可立即通过借记卡领取资金的账户。 |
| `refund_and_dispute_prefunding` | 对象 | 用于处理客户纠纷和退款的前置储备金。 |
| `livemode` | 布尔值 | 在生产环境中值为`true`，在测试模式下值为`false`。 |

## 错误响应

| HTTP | 状态 | 错误类型 | 代码 | 解决方案
|-------------|------------|------|------------|
| `401` | `invalid_request_error` | `api_key_expired` | 在Stripe控制台中轮换密钥，然后更新部署的环境变量。 |
| `403` | `invalid_request_error` | 该代码尚未稳定（即仍在开发中）。错误信息指出缺少必要的权限。 | 需为受限的 API 密钥授予对 “Balance” 资源的读取权限。 |

`401: Unauthorized`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "message": "Invalid API Key provided: sk_test_********************1234"
  }
}
```

## 函数幂等性与缓存

- **函数幂等性：** `GET /v1/balance` 该接口用于读取数据，因此Stripe会忽略与幂等性相关的键。
- **缓存：** Stripe实时计算账户余额；请勿频繁调用此接口，建议使用`balance.available` Webhook进行监控。

## 相关接口

- [查询余额交易](https://pvega62.github.io/software/zh/docs/stripe-api/balance/retrieve-balance-transaction.md)：查看已结算金额背后的交易账本。
- [资金流动概念](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/money-flow.md)：了解五阶段的结算流程。
