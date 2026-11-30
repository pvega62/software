# 幂等请求

> 发送一个幂等性标识符（idempotency key），这样重新发起的请求会返回原始结果，而不会导致重复收费。

如果请求超时，其结果可能无法确定（例如：请求可能已经成功扣费，但在返回过程中数据丢失）。在没有幂等性标识符的情况下重新发起请求可能会导致再次扣费。

使用`Idempotency-Key`头部信息可以避免这种风险：Stripe会将第一次请求的结果存储在该标识符下，并在后续的所有重试中返回相同的结果。

## 功能机制：

1. 客户端会为每个逻辑操作生成一个唯一的键。
2. 这个请求（`POST`）将包含头部的键值对发送到了 Stripe 服务器。
3. Stripe会处理用户的请求，并将响应结果存储在相应的键值对中，保存时间为24小时。
4. 使用相同的键进行重试时，系统会直接返回之前存储的响应结果，而无需再次执行操作。

Stripe 会同时缓存错误信息和成功结果。如果第一次请求返回的是 `400`，那么之后使用该请求键的所有重试请求都会返回相同的 `400`。

## 发送一个密钥

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Idempotency-Key: a1b2c3d4-0001-4f8e-9a1c-7d2e3f4a5b6c" \
  -d "amount=2120" \
  -d "currency=usd"
```

```javascript title="Node.js"
const key = crypto.randomUUID();

const response = await fetch("https://api.stripe.com/v1/payment_intents", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}`,
    "Content-Type": "application/x-www-form-urlencoded",
    "Idempotency-Key": key,
  },
  body: new URLSearchParams({ amount: "2120", currency: "usd" }),
});
```

```python title="Python"
import os, uuid, requests

response = requests.post(
    "https://api.stripe.com/v1/payment_intents",
    auth=(os.environ["STRIPE_SECRET_KEY"], ""),
    headers={"Idempotency-Key": str(uuid.uuid4())},
    data={"amount": 2120, "currency": "usd"},
)
```

## 选择键值对

策略 | 键值对 | 权衡点

| 策略 | 键值对 | 权衡点 |
|---|---|---|
| 生成标识符 | 每次操作都会生成一个全局唯一的标识符（UUID），并将其传递给重试机制。 | 生成速度很快；客户端必须保留该标识符，直到操作完成为止。 |
| Derived | 一个稳定的值，例如 `order-4471-charge-1`。 | 在日志中易于阅读；需要遵循由您控制的唯一性规则。 |

:::warning
在重试循环之外生成一次密钥。如果在重试过程中调用 `crypto.randomUUID()`，每次尝试都会生成一个新的密钥，从而导致每次重试都变成一个独立的请求。
:::

## 处理三种可能的结果

| 结果 | 含义 | 执行操作 |
|---|---|---|
| 相同的响应，相同的处理结果 | Stripe重新返回了之前存储的数据。 | 应将其视为正常的成功或失败情况来处理。 |
| `409 Conflict` | 使用该键的请求仍在执行中。 | 请稍等，然后使用相同的键重新尝试。 |
| `400` 和 `idempotency_error` | 调用者使用了相同的密钥，但参数不同。 | 对于新的操作，请使用一个新的密钥。 |

标记为`idempotency_error`的案例表明存在一个错误：收到的数据包含错误的数量、货币单位或参数设置。Stripe无法判断调用者实际想要处理的是哪个请求。

```json
{
  "error": {
    "message": "Keys for idempotent requests can only be used with the same parameters they were first used with.",
    "type": "idempotency_error"
  }
}
```

## 设置数据保留时间

**适用场景**
- **延迟对账（Delayed Reconciliation）**：用于重新执行昨日请求的任务会遇到同样的数据不一致问题。此时应通过对象ID来读取数据，而不是重新执行写入操作。
- **密钥的重复使用问题：** 基于日期生成的密钥（如 `charge-2026-11-09`）可能会与明天重试的请求冲突。因此，应在密钥中包含对象 ID（object ID），而不仅仅是日期信息。

## 验证行为

使用同一个密钥和相同的请求体，发送两次`POST`请求。第二次请求会返回相同的PaymentIntent ID。

```bash
KEY=$(uuidgen)

curl -s https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Idempotency-Key: $KEY" \
  -d "amount=2120" -d "currency=usd" | jq -r '.id'

curl -s https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Idempotency-Key: $KEY" \
  -d "amount=2120" -d "currency=usd" | jq -r '.id'
```

这两个命令都会输出相同的值 `pi_...`。现在，在第二次调用时将 `amount` 的值更改为其他值，并保留该键（key）不变。Stripe 会返回值 `idempotency_error`。

## 应用场景

对于所有涉及资金创建或变动的操作（即所有使用 `POST` 的请求），都必须应用相应的密钥。

- 创建支付意图（PaymentIntent）、退款请求、付款指令或订阅相关操作。
- 捕获已授权的收费信息。
- 当调用者可能尝试重试时，需要创建一个新客户。

忽略 `GET` 和 `DELETE` 中的头部信息；`GET` 不会改变任何内容，而重复执行 `DELETE` 本质上也会返回相同的结果。

## 下一步操作

- [错误与重试机制](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/errors.md)，用于描述重试计划和退避策略。
- [资金在 Stripe 中的流动方式](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/money-flow.md)，解释这些调用所涉及的数据对象。
