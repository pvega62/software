# 创建退款

> 为已完成的交易或 PaymentIntent 请求发起全额或部分退款。

为已捕获的收费或 PaymentIntent 发起全额或部分退款。按交易币种将已结算资金退回客户原支付方式。

POST `https://api.stripe.com/v1/refunds`

:::note[余额限制]

退款金额不得超过未退还的部分；Stripe 会拒绝已经完全退款的请求，或者超出剩余余额的退款请求。

:::

## 示例

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_ord_9921_full" \
  -d "payment_intent=pi_3Rsx4dDtWMrPDtgt0mUrePJ9" \
  -d "amount=2120" \
  -d "reason=requested_by_customer"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.create(
  {
    payment_intent: 'pi_3Rsx4dDtWMrPDtgt0mUrePJ9',
    amount: 2120,
    reason: 'requested_by_customer',
  },
  {
    idempotencyKey: 'refund_ord_9921_full',
  }
);

console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.create(
    payment_intent="pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
    amount=2120,
    reason="requested_by_customer",
    idempotency_key="refund_ord_9921_full",
)

print(f"Refund status: {refund.status}")
```

## 参数

### 请求体参数

| 参数 | 类型 | 是否必填 | 描述 |
|-----------|------|----------|-------------|
| `payment_intent` | 字符串 | 条件判断 | 用于标识需要退款的 PaymentIntent 对象。必须提供 `payment_intent` 或 `charge` 其中之一。 |
| `charge` | 字符串 | 条件性参数 | 需要退款的费用标识（`ch_123`）。必须提供`payment_intent`或`charge`中的一个值。 |
| `amount` | 整数 | 可选 | 退款金额，以最小货币单位表示（例如：2120表示21.20美元）。如省略此参数，则会退还全部剩余费用余额。 |
| `reason` | 字符串 | 可选 | 退款原因代码。允许的值包括`duplicate`、`fraudulent`或`requested_by_customer`。选择`fraudulent`会将相应的支付方式添加到您的“Radar”列表中。 |
| `metadata` | 对象 | 可选 | 用于内部会计记录的键值对。最多可包含50个键，每个键的长度不得超过40个字符。 |
| `refund_application_fee` | 布尔值 | 可选 | 当`true`为真时，会按比例从关联账户中退还平台应用费用。 |
| `reverse_transfer` | 布尔值 | 可选 | 当`true`为真时，会按退款金额的比例从关联账户中收回已转出的资金。 |
| `expand[]` | 字符串数组 | 可选 | 用于扩展返回对象中的嵌套属性（例如：`expand[]=balance_transaction`）。 |

## 响应结果

| 代码 | 状态 | 描述 |
|------|--------|-------------|
| `200` | OK | 返回包含`status: "succeeded"`或`"pending"`信息的退款对象。 |
| `400` | Bad Request | 退款金额超出剩余余额，导致参数验证失败。 |
| `401` | 权限未获授权 | 密钥缺失或已过期。 |
| `409` | 冲突 | 来自并发退款尝试的幂等性冲突。 |

### 响应示例

`200: OK`端点

```json title="响应"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "metadata": {},
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### 响应属性

| 属性 | 类型 | 描述 |
|-----------|------|-------------|
| `id` | 字符串 | 退款的唯一标识符，前缀为 `re_`。 |
| `object` | 字符串 | 固定标识符。始终返回 `refund`。 |
| `amount` | 整数 | 以最小货币单位表示的退款总额。 |
| `balance_transaction` | 字符串 | 显示资金流动的平衡交易记录的标识符（可扩展）。 |
| `charge` | 字符串 | 被退款的费用的标识符。 |
| `payment_intent` | 字符串 | 被退款的支付意图的标识符。 |
| `reason` | 字符串 | 创建时提供的原因代码，或由 `null` 确定的原因代码。 |
| `status` | 字符串 | 结算状态。取值为 `pending`、`requires_action`、`succeeded`、`failed` 或 `canceled`。 |

## 错误响应

| HTTP | 状态 | 错误类型 | 代码 | 解决方案
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `charge_already_refunded` | 请在本地数据库中检查充值状态：当前余额已为零。 |
| `400` | `invalid_request_error` | `amount_too_large` | 请输入不超过未退款余额的金额。 |

`400: Bad Request`端点

```json title="响应"
{
  "error": {
    "type": "invalid_request_error",
    "code": "charge_already_refunded",
    "message": "The charge you are attempting to refund has already been refunded."
  }
}
```

## 可重用性与 Webhook 对账

在发起退款请求时，务必添加 `Idempotency-Key` 标头。如果客户端在收到 200 响应之前网络连接中断，请重新发送相同的请求。Stripe 会确保在 24 小时内不会为相同的订单重复退款。通过监听 `charge.refunded` Webhook 来异步更新订单状态。

## 相关端点和概念

- [列出退款记录](https://pvega62.github.io/software/zh/docs/stripe-api/refund/list-refunds.md)：查询分页显示的历史退款信息。
- [获取退款详情](https://pvega62.github.io/software/zh/docs/stripe-api/refund/retrieve-refund.md)：查看特定退款的追踪号码和结算信息。
- [资金流动机制](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/money-flow.md)：了解退款事件中的费用扣留及余额调整规则。
