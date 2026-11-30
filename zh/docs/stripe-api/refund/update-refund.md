# 更新退款信息

> 更新已存在退款记录中附加的自定义键值元数据。

更新与现有退款相关的自定义元数据。一旦生成，财务数值和收款地址信息将永久保持不变。

POST `https://api.stripe.com/v1/refunds/{id}`

:::note[不可更改的财务数据]

您可以在任何时候更新退款相关的信息（即`metadata`）。但是，您无法更改退款金额或收款卡的详细信息。

:::

## 示例

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_meta_ticket_8821" \
  -d "metadata[internal_support_ticket]=ticket_8821" \
  -d "metadata[approved_by]=ops_manager_2"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.update(
  're_1Nispe2eZvKYlo2Cd31jOCgZ',
  {
    metadata: {
      internal_support_ticket: 'ticket_8821',
      approved_by: 'ops_manager_2',
    },
  },
  {
    idempotencyKey: 'refund_meta_ticket_8821',
  }
);

console.log('Updated metadata:', refund.metadata);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.modify(
    "re_1Nispe2eZvKYlo2Cd31jOCgZ",
    metadata={
        "internal_support_ticket": "ticket_8821",
        "approved_by": "ops_manager_2",
    },
    idempotency_key="refund_meta_ticket_8821",
)

print(f"Updated metadata: {refund.metadata}")
```

## 参数

### 路径变量

| 参数 | 类型 | 是否必填 | 描述 |
|-----------|------|----------|-------------|
| `id` | 字符串 | 必填项 | 用于标识退款的唯一标识符，前缀为 `re_`。 |

### 标题参数

| 参数 | 类型 | 是否必填 | 描述 |
|-----------|------|----------|-------------|
| `Idempotency-Key` | 字符串 | 推荐使用 | 客户端生成的密钥，用于确保更新操作的可靠性；当该密钥与请求体匹配时，Stripe 会重放存储的响应（有效期为 24 小时）。 |

### 请求体参数

| 参数 | 类型 | 是否必填 | 描述 |
|-----------|------|----------|-------------|
| `metadata` | 对象 | 可选 | 用于内部引用的键值对；将某个键设置为空字符串（`""`）即可删除该键。最多支持 50 个键。 |
| `expand[]` | 字符串数组 | 可选 | 用于标识返回对象中的嵌套属性，以便在页面上以内联形式显示这些属性。 |

## 响应结果

| 代码 | 状态码 | 描述 |
|------|--------|-------------|
| `200` | OK | 返回更新后的退款信息。 |
| `400` | 错误请求（Bad Request） | 元数据键的长度超过了限制。 |
| `400` | 错误请求（Bad Request） | 重复使用的密钥（`Idempotency-Key`）与不同的请求体一起被发送。 |
| `401` | 权限未获授权 | 密钥缺失或已过期。 |
| `404` | 未找到 | Stripe 未找到相应的退款记录。 |
| `409` | 冲突 | 匹配的请求（带有相同的 `Idempotency-Key`）仍在处理中。 |

### 响应示例

`200: OK`

```json title="Response"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "metadata": {
    "internal_support_ticket": "ticket_8821",
    "approved_by": "ops_manager_2"
  },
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
| `metadata` | 对象 | 存储在此记录中的自定义键值对。 |
| `status` | 字符串 | 结算状态。可能的值为 `pending`、`requires_action`、`succeeded`、`failed` 或 `canceled`。 |

## 错误响应

| HTTP 状态码 | 错误类型 | 错误代码 | 解决方案 |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `metadata_key_too_long` | 请确保元数据键的名称长度不超过40个字符。 |
| `404` | `invalid_request_error` | `resource_missing` | 请确认退款标识符在当前环境中是否存在。 |
| `400` | `idempotency_error` | 无。该消息表明该键属于另一组参数。 | 一个键只能用于相同的内容（即相同的参数组合）；如果内容发生变化，则需要使用新的键。 |
| `409` | `idempotency_error` | 无。该消息表示请求正在处理中。 | 等待之前的请求完成，然后再查看其结果。 |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "metadata_key_too_long",
    "message": "Metadata keys can be at most 40 characters.",
    "param": "metadata"
  }
}
```

## 幂等性（Idempotency）

尽管看起来可以安全地重试更新操作，但实际上并非如此：重试可能会导致数据重复写入或被覆盖。

- 如果连接中断，会导致操作结果无法被正确记录；盲目重试会再次执行写入操作。
- 如果网络延迟导致超时，两个请求会同时进行，且它们携带不同的元数据值。后执行的写入操作会覆盖之前的结果，因此无法判断哪个值是有效的。

每次更新操作都应发送一个错误响应（`Idempotency-Key`）。Stripe会将响应信息保存24小时，当键和请求内容匹配时才会重新发送该响应。请为每次更改生成唯一的键（例如`refund_meta_ticket_8821`）；如果元数据值发生变化，则需要创建新的键。

当使用相同键的请求仍在运行时，该端点会返回 `409 Conflict`。请等待该请求完成后再读取结果。当您使用相同的键但发送不同的数据时，端点会返回 `400` 以及相应的响应内容（`idempotency_error`），因为存储的响应已无法准确反映您的请求内容。

## 相关端点和概念

- [检索退款信息](https://pvega62.github.io/software/zh/docs/stripe-api/refund/retrieve-refund.md)：查看已完成的退款的详细处理流程。
- [创建退款](https://pvega62.github.io/software/zh/docs/stripe-api/refund/create-refund.md)：发起新的客户退款申请。
- [扩展信息与元数据](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/expansion.md)：了解元数据字段的大小限制及字符编码规则。
