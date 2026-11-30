# Stripe API简介

> 了解Stripe API：资金转移、请求认证、版本控制以及错误报告。

Stripe API负责在客户、您的平台以及您的银行账户之间进行资金转移。本参考文档中的所有接口都基于同一组共享数据对象进行操作。在发送第一个请求之前，请先阅读此页面。

所有接口都使用相同的基地址：`https://api.stripe.com`。

## 支付对象模型

每笔支付都会生成五个相关对象。通过追踪这些对象，您可以了解资金流动的完整路径（从用户结账到最终到达您的银行账户）。每个对象记录了一个具体的处理阶段，便于后续审计。

| 对象 | ID前缀 | 功能 |
|---|---|---|
| `Customer` | `cus_` | 存储付款人信息、保存的支付方式以及账单历史记录（一次性支付可选）。 |
| `PaymentIntent` | `pi_` | 记录每次收款尝试的详细信息（包括金额、货币及当前状态）。 |
| `Charge` | `ch_` | 记录资金通过特定支付方式的转移情况；成功的支付请求会生成一个Charge对象。 |
| `BalanceTransaction` | `txn_` | 记录Charge、退款或资金发放对您账户余额的影响（包含相关费用）。 |
| `Payout` | `po_` | 根据支付计划，将已结算的余额转入您的银行账户。 |

```mermaid
flowchart TD
    A["客户"] -->|"支付方式"| B["PaymentIntent"]
    B -->|"确认"| C["收费"]
    C -->|"总金额"| D["余额"]
    C -->|"费用"| E["余额交易"]
    E -.->|"净额"| D
    D -->|"打款"| F["银行账户"]
```

一笔付款首先以“PaymentIntent”的形式开始记录；该记录会包含付款金额和状态，直到付款方式完成确认。确认后，系统会生成相应的“Charge”记录并转移资金；随后，“BalanceTransaction”记录下总金额、Stripe费用以及实际到账金额。已结算的资金会显示在账户余额中，并通过“Payout”流程完成转账。

文章《[资金如何在Stripe中流动](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/money-flow.md)》通过具体示例详细说明了每个处理阶段，包括支付失败、退款及争议处理等情形。

## 规范说明

请求与响应数据的结构在整个平台内保持一致；本参考文档中的代码示例均遵循这些规范。

| 规范名称 | 规则内容 | 示例说明 |
|---|---|---|
| 金额 | 必须使用最小货币单位表示（不能使用小数）。 | `2120`：收费金额为21.20美元（USD）。 |
| 时间戳 | 采用UTC时间格式（以秒为单位）。 | `1754447247` |
| 货币代码 | 使用ISO 4217标准的小写形式。 | `usd`, `eur`, `jpy` |
| 字段名称 | `snake_case`. | `payment_method_types` |
| 对象类型 | 所有响应数据都会在`object`中明确标注其类型。 | `"object": "payment_intent"` |
| Nullability | 如果某个字段未被设置或为空，其返回值为 `null`；该字段本身仍然会保留原样。 | `"customer": null` |

:::note
对于像日元（JPY）这样的零小数货币，金额会被视为整数单位。例如，`1000` 表示收费 1,000 日元，而不是 10.00 日元。
:::

## 一目了然的认证流程

每个请求都必须附带一个秘密 API 密钥，该密钥应作为 Basic Auth 的用户名并使用空密码进行验证。测试用密钥以 `sk_test_` 开头，生产环境密钥以 `sk_live_` 开头。由于秘密密钥具有完整的账户权限，因此只能通过服务器代码发送。

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:"
```

[认证与密钥管理](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/authentication.md) 部分介绍了受限密钥的使用及轮换机制，还说明了如何安全地存储密钥。

## 测试模式与生产模式

每个账户都有两个独立的环境：在测试模式下创建的对象不会涉及实际资金交易。

| 模式 | 键前缀 | 数据类型 | 用途 |
|---|---|---|---|
| 测试 | `sk_test_` | 与生产数据隔离 | 开发、自动化测试、演示用途 |
| 实时状态 | `sk_live_` | 实际费用与支付记录 | 生产环境 |

测试模式会将卡片编号映射到特定的结果，包括“交易被拒绝”和“身份验证失败”。文档[“测试模式与测试卡片”](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/test-mode.md)列出了该参考资料在示例中使用的卡片编号。

## 一目了然地查看错误

当请求失败时，系统会返回一个包含稳定状态 `type` 和人类可读信息的 `message` 的响应；`code` 和 `param` 可进一步帮助诊断问题原因。

```json
{
  "error": {
    "code": "parameter_invalid_integer",
    "doc_url": "https://stripe.com/docs/error-codes/parameter-invalid-integer",
    "message": "Invalid integer: 21.20",
    "param": "amount",
    "type": "invalid_request_error"
  }
}
```

| HTTP 状态 | 错误类型 | 常见原因 |
|---|---|---|
| `400` | `invalid_request_error` | 缺少参数、参数格式错误或参数值超出范围。 |
| `401` | `invalid_request_error` | 该密钥已丢失、被撤销，或属于其他账户。 |
| `402` | `card_error` | 发卡机构拒绝了这笔交易请求。 |
| `403` | `invalid_request_error` | 该密钥没有访问此资源的权限。 |
| `404` | `invalid_request_error` | 在这种模式下，该对象不存在。 |
| `429` | `rate_limit_error` | 该密钥的请求频率超出了限制。 |

[错误与重试](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/errors.md) 将每种错误类型映射到相应的恢复步骤，并说明哪些失败情况可以安全地重新尝试。

## API版本

Stripe 会为您的账户指定一个固定的 API 版本。如果没有包含 `Stripe-Version` 标头的请求，系统会使用这个固定版本；因此，服务器升级不会对响应格式造成任何影响（也不会发出任何警告）。在测试新功能时，您可以针对每个请求手动覆盖该 API 版本。

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Stripe-Version: 2024-06-20"
```

[API版本控制与升级](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/versioning.md)详细介绍了升级流程，并解释了“pin”（固定机制）的作用。

## 通过幂等性确保重试的安全性

当网络请求超时后，您无法确定 Stripe 是否已经处理了该请求。此时，您需要发送一条消息来确认请求的状态。重试时 `POST` 会携带相同的 `Idempotency-Key`；Stripe 会返回原始结果，而不会重复收费。

[幂等请求](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/idempotency.md)介绍了如何选择密钥，以及Stripe会存储结果多长时间。该文档还解释了当您使用相同的密钥但新的参数重新发起请求时可能出现的错误。

## 参考文档结构

- **概念。** 这些页面解释了每个端点背后的共同行为。请从这里开始阅读。
- **快速入门。** 通过[接受卡片支付](https://pvega62.github.io/software/zh/docs/stripe-api/quickstart/accept-a-payment.md)和[处理支付Webhook](https://pvega62.github.io/software/zh/docs/stripe-api/quickstart/handle-webhooks.md)，您可以基于这些基础知识构建一个可用的集成系统。
- **端点参考。** 每页记录一个端点（endpoint）的相关信息，包括参数、响应属性以及错误示例。这些信息涵盖余额（balance）、支付意图（payment intent）和退款操作（refund）。
- **指南：** [使用 Postman 连接到 Stripe API](https://pvega62.github.io/software/zh/docs/stripe-api/using-postman.md) 可以在不编写代码的情况下完成身份验证请求的配置。

## 下一步

- [资金如何在Stripe中流动](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/money-flow.md)，以及这些资金在整个对象生命周期中的流转过程。
- 首个密钥的[身份验证与密钥管理](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/authentication.md)。
- [支持通过卡片完成支付](https://pvega62.github.io/software/zh/docs/stripe-api/quickstart/accept-a-payment.md)，以实现端到端的交易流程。
- 使用[幂等请求](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/idempotency.md)和[错误处理与重试机制](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/errors.md)来增强系统的稳定性（即确保多次请求不会产生不同的结果，同时能够自动处理失败并重新尝试）。
