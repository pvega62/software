# 创建支付意图（Create a PaymentIntent）

> 创建一个支付意图，以启动并跟踪客户的完整结账和结算流程。

参数 类型 是否必填 描述

POST `https://api.stripe.com/v1/payment_intents`

:::note[安全性]

必须从服务器端执行此调用。将返回的 `client_secret` 值传输给客户端应用程序，以便通过 Stripe Elements 获取卡片详细信息。切勿在浏览器代码中泄露任何秘密的 API 密钥。

:::

## 示例

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/payment_intents \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: order_checkout_9921_init" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "automatic_payment_methods[enabled]=true" \
  -d "metadata[order_id]=ord_9921"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 2120,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
    metadata: { order_id: 'ord_9921' },
  },
  {
    idempotencyKey: 'order_checkout_9921_init',
  }
);

console.log('Client secret:', paymentIntent.client_secret);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intent = stripe.PaymentIntent.create(
    amount=2120,
    currency="usd",
    automatic_payment_methods={"enabled": True},
    metadata={"order_id": "ord_9921"},
    idempotency_key="order_checkout_9921_init",
)

print(f"Client secret: {payment_intent.client_secret}")
```

## 参数

### 正文参数

| 参数 | 类型 | 是否必填 | 说明 |
|-----------|------|----------|-------------|
| `amount` | 整数 | 必填项 | 需要收取的金额，以该货币的最小单位表示。传递 `2120` 可收取 21.20 美元。 |
| `currency` | 字符串 | 必填 | 由三个小写字母组成的货币代码（例如 `usd` 或 `eur`）。|
| `automatic_payment_methods` | 对象 | 可选 | 根据客户的位置和设备动态显示支持的支付方式。需要传递 `automatic_payment_methods[enabled]=true` 参数。|
| `customer` | 字符串 | 可选 | 现有客户对象的标识符（`cus_123`）。关联客户后，可以保存其支付信息以供后续使用。|
| `description` | 字符串 | 可选 | 用于内部记账的任意文本字符串，描述交易详情。最长 1,000 个字符。|
| `metadata` | 对象 | 可选 | 用于存储自定义结构化数据的键值对。最多可包含 50 个键，每个键的长度限制为 40 个字符。|
| `capture_method` | 字符串 | 可选 | 默认值为 `automatic`。传递 `manual` 可立即授权资金，并将交易记录保留最多 7 天。|
| `confirm` | 布尔值 | 可选 | 当设置为 `true` 时，会立即尝试使用关联的支付方式来确认支付请求（PaymentIntent）。|
| `payment_method` | 字符串 | 可选 | 用于直接关联到该支付请求的支付方式标识符（`pm_123`）。|
| `expand[]` | 字符串数组 | 可选 | 用于引用相关资源（例如 `expand[]=latest_charge`）。|

## 响应结果

| 代码 | 状态码 | 描述 |
|------|--------|-------------|
| `200` | OK | 返回创建的 PaymentIntent 及其相关信息（`status: "requires_payment_method"`）。|
| `400` | 错误请求（Bad Request） | 参数验证失败：由于缺少货币信息或金额格式无法解析，导致验证失败。 |
| `401` | 未经授权 | 密钥丢失或已过期。 |
| `409` | 冲突 | 已有一个使用该幂等性键的请求正在运行中。 |

### 响应示例（Response example）

`200: OK`

```json title="Response"
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "amount": 2120,
  "amount_capturable": 0,
  "amount_received": 0,
  "automatic_payment_methods": {
    "enabled": true
  },
  "capture_method": "automatic",
  "client_secret": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9_secret_7sqfufxuIYiBhbw52Vi51Z47o",
  "confirmation_method": "automatic",
  "created": 1754447247,
  "currency": "usd",
  "customer": null,
  "livemode": false,
  "metadata": {
    "order_id": "ord_9921"
  },
  "status": "requires_payment_method"
}
```

### 响应属性（Response attributes）

| 属性（Attribute） | 类型（Type） | 描述（Description） |
|-----------|------|-------------|
| `id` | string | PaymentIntent 的唯一标识符，前缀为 `pi_`。 |
| `object` | string | 固定标识符，始终返回 `payment_intent`。 |
| `amount` | integer | 总计费用金额（以最小货币单位表示）。 |
| `client_secret` | string | Stripe Elements 在前端用于确认支付的临时客户端密钥。 |
| `status` | string | 当前的生命周期状态；从 `requires_payment_method` 开始，随后进入 `processing` 或 `succeeded` 阶段。 |
| `capture_method` | 字符串 | 必须是 `automatic` 或 `manual`。|
| `metadata` | 对象 | 与该交易相关的自定义键值对。|
| `livemode` | 布尔值 | 在生产环境中值为 `true`，在测试模式下值为 `false`。|

## 错误响应

| HTTP 状态 | 错误类型 | 代码 | 解决方案 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | 成功时返回 `amount`（以最小货币单位表示，例如 `2120`）。|
| `409` | `idempotency_error` | `idempotency_key_in_use` | 此请求正在使用相同的幂等性标识符进行并发处理；请稍后重试。|

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "amount",
    "message": "Invalid integer: 21.20. You must provide an integer in cents (e.g. 2120)."
  }
}
```

## 幂等性与安全重试

在创建 PaymentIntents 时必须添加 `Idempotency-Key` 标头。如果网络超时导致请求中断，请使用相同的键重新发送相同的请求数据。Stripe 确保在 24 小时内不会对客户重复收费。

## 相关端点与概念

- [快速入门：接收付款](https://pvega62.github.io/software/zh/docs/stripe-api/quickstart/accept-a-payment.md)：逐步指导如何在浏览器中创建并确认付款意图。
- [幂等性概念](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/idempotency.md)：理解24小时缓存机制以及409冲突处理方式。
- [列出支付意图](https://pvega62.github.io/software/zh/docs/stripe-api/payment-intent/list-payment-intents.md)：查询并筛选历史上的支付意图记录。
