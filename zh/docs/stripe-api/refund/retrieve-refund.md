# 申请退款

> 查看已发放退款的结算状态、目标银行卡信息以及收单机构参考编号。

根据唯一标识符检索现有退款的详细信息。

GET `https://api.stripe.com/v1/refunds/{id}`

:::note[卡组织追踪]

在退款信用卡支付时，请查看 `destination_details.card.reference` 以获取“收单机构参考编号”（Acquirer Reference Number, ARN）。如果退款处理时间超过标准的 5 至 10 天，客户可以提供此编号给银行以便追踪退款进度。

:::

## 示例

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.retrieve(
  're_1Nispe2eZvKYlo2Cd31jOCgZ'
);
console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.retrieve("re_1Nispe2eZvKYlo2Cd31jOCgZ")
print(f"Refund status: {refund.status}")
```

## 参数

### 参数 | 类型 | 是否必填 | 描述

| 参数 | 类型 | 是否必填 | 说明 |
|-----------|------|----------|-------------|
| `id` | 字符串 | 必填项 | 用于标识退款的唯一标识符，前缀为 `re_`。 |

### 查询参数

| 参数 | 类型 | 是否必填 | 说明 |
|-----------|------|----------|-------------|
| `expand[]` | 字符串数组 | 可选 | 用于在线显示相关资源；支持`expand[]=payment_intent`和`expand[]=balance_transaction`。 |

## 回复

| 代码 | 状态 | 描述 |
|------|--------|-------------|
| `200` | 成功 | 返回请求的退款信息对象。 |
| `401` | OK | 返回请求的退款信息。 |
| `404` | Unauthorized | 密钥缺失或已过期。 |

### Response example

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
  "destination_details": {
    "card": {
      "reference": "12345678901234567890123",
      "reference_status": "available",
      "reference_type": "acquirer_reference_number",
      "type": "refund"
    },
    "type": "card"
  },
  "metadata": {},
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### 响应属性（Response Attributes）

| 属性 | 类型 | 描述 |
|-----------|------|-------------|
| `id` | 字符串 | 退款的唯一标识符，前缀为 `re_`。 |
| `object` | 字符串 | 常量标识符；始终返回 `refund`。 |
| `amount` | 整数 | 以最小货币单位表示的退款总额。 |
| `balance_transaction` | 字符串 | 在您的账户账本中创建的交易记录的 ID（可扩展）。 |
| `charge` | 字符串 | 被退款的费用的 ID。 |
| `destination_details` | 对象 | 显示 Stripe 如何处理资金的详细信息（针对信用卡退款时，包含参考状态、网络类型及 ARN）。 |
| `payment_intent` | 字符串 | 相关支付意图的 ID。 |
| `status` | 字符串 | 结算状态；可能的值为 `pending`、`requires_action`、`succeeded`、`failed` 或 `canceled`。 |

## 错误响应

| HTTP | 状态 | 错误类型 | 代码 | 解决方案
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | 验证当前环境中是否存在该退款标识符。 |

`404: Not Found`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such refund: re_missing9921",
    "param": "id"
  }
}
```

## 相关端点与概念

- [创建退款](https://pvega62.github.io/software/zh/docs/stripe-api/refund/create-refund.md)：发起全额或部分退款操作。
- [更新退款信息](https://pvega62.github.io/software/zh/docs/stripe-api/refund/update-refund.md)：修改现有退款记录的元数据。
- [查看退款记录](https://pvega62.github.io/software/zh/docs/stripe-api/refund/list-refunds.md)：查询历史退款详情。
