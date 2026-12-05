# 查询余额交易记录

> 查看单个账本事件的总额、手续费明细以及最终结算情况。

根据标识符检索余额交易记录。每笔余额交易都会记录收费、退款、付款或争议对应的准确财务账簿变动。

GET `https://api.stripe.com/v1/balance_transactions/{id}`

:::note[账本的不可变性]

一旦Stripe创建了余额交易记录，该记录就不会被修改。当收费状态发生变化或退款完成时，Stripe会生成新的交易记录而非修改原有记录。

:::

## 示例

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance_transactions/txn_1NirD82eZvKYlo2CIvbtLWuY \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const txn = await stripe.balanceTransactions.retrieve(
  'txn_1NirD82eZvKYlo2CIvbtLWuY'
);
console.log(`Net amount: ${txn.net} ${txn.currency}`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

txn = stripe.BalanceTransaction.retrieve("txn_1NirD82eZvKYlo2CIvbtLWuY")
print(f"Net amount: {txn.net} {txn.currency}")
```

## 参数

### 路径变量

| 参数 | 类型 | 是否必填 | 描述 |
|-----------|------|----------|-------------|
| `id` | 字符串 | 必填项 | 余额交易标识符，以前缀 `txn_` 开头。 |

### 查询参数

| 参数 | 类型 | 是否必填 | 描述 |
|-----------|------|----------|-------------|
| `expand[]` | 字符串数组 | 可选 | 用于展开相关对象；使用 `expand[]=source` 可返回完整的收费（Charge）或退款（Refund）对象。 |

## 响应结果

| 代码 | 状态 | 描述 |
|------|--------|-------------|
| `200` | OK | 返回余额交易对象。 |
| `400` | OK | 返回余额交易对象。 |
| `401` | 权限未获授权 | 密钥缺失或已过期。 |
| `404` | Unauthorized | 未提供或密钥已过期。 |

### 响应示例

`200: OK`

```json title="响应"
{
  "id": "txn_1NirD82eZvKYlo2CIvbtLWuY",
  "object": "balance_transaction",
  "amount": 2120,
  "available_on": 1693028800,
  "created": 1692942400,
  "currency": "usd",
  "description": "Payment for invoice inv_9921",
  "exchange_rate": null,
  "fee": 91,
  "fee_details": [
    {
      "amount": 91,
      "application": null,
      "currency": "usd",
      "description": "Stripe processing fees",
      "type": "stripe_fee"
    }
  ],
  "net": 2029,
  "reporting_category": "charge",
  "source": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "status": "available",
  "type": "charge"
}
```

### 响应属性

| 属性 | 类型 | 描述 |
|-----------|------|-------------|
| `id` | 字符串 | 交易记录的唯一标识符，前缀为 `txn_`。 |
| `object` | 字符串 | 常量标识符；始终返回 `balance_transaction`。 |
| `amount` | 整数 | 账户变动的总额（以最小货币单位计）；正数表示收入，负数表示退款或支出。 |
| `available_on` | 时间戳 | 表示资金可支付的 Unix 纪元时间戳。 |
| `created` | 时间戳 | 表示 Stripe 生成该账务事件的 Unix 纪元时间戳。 |
| `currency` | 字符串 | 由三个小写字母组成的货币代码（例如 `usd`）。 |
| `fee` | 整数 | Stripe 扣除的总处理费用（以最小货币单位计）。 |
| `fee_details` | 对象数组 | 收费的详细明细，包括 Stripe 的处理费和应用费用。 |
| `net` | 整数 | 账户净变动额（计算方式为 `amount` 减去 `fee`）。 |
| `reporting_category` | 字符串 | 会计分类类别（包括 `charge`、`refund` 或 `payout`）。 |
| `source` | 字符串 | 资金来源的标识符（`ch_`、`re_`、`po_`）；可展开为完整对象信息。 |
| `status` | 字符串 | 结算状态。取值为 `available` 或 `pending`。 |

## 错误响应

| HTTP | 状态 | 错误类型 | 代码 | 解决方案
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | 验证 `txn_` ID 是否存在于当前环境中（生产模式或测试模式）。 |

`404: Not Found`

```json title="响应"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such balance transaction: txn_invalid9999",
    "param": "id"
  }
}
```

## 幂等性与对账

- 幂等性不适用于读取操作。
- 在财务对账中，通过汇总所有交易的 `net` 值来计算总净结算金额，而不是直接跟踪各项费用。

## 相关端点

- [查询余额](https://pvega62.github.io/software/zh/docs/stripe-api/balance/obtain-balance.md)：查看已结算和待处理的货币金额。
- [资金流动概念](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/money-flow.md)：费用计算及结算时间线的详细说明。
