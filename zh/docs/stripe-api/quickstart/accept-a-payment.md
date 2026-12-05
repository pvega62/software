# 接受信用卡支付

> 从服务器端点和客户端确认信息出发，实现信用卡支付的完整流程；验证结果后完成订单处理。

- **目标受众**：首次通过Stripe API进行支付的开发者。
- **先决条件**：拥有处于测试模式的Stripe账户、环境配置中的密钥，以及Node.js 18或更高版本。
- **最终目标**：接收信用卡付款信息，读取支付状态，并仅在服务器确认支付成功后完成订单。

完成本教程后，您将掌握如何创建用于发起支付请求的服务器端点（PaymentIntent），以及如何让客户端确认该请求。所有操作均基于测试模式进行，且无需任何费用。

## 请求流程

信用卡支付过程涉及服务器、客户端和Stripe三个环节：服务器存储密钥，客户端收集信用卡信息并确认支付请求，Stripe会向客户端和Webhook分别发送两次反馈。

每个步骤都在相应的平台上执行，密钥的使用也遵循相应的平台规范。

| 步骤 | 执行平台 | 所需凭证 |
|---|---|---|
| 创建 PaymentIntent | 您的服务器 | 密钥 |
| 收集卡片信息 | 客户端 | 可发布的密钥（Publishable key）|
| 确认支付 | 客户端 | `client_secret` |
| 报告支付结果 | Stripe | Webhook签名（Webhook signature）|

[处理支付Webhook](https://pvega62.github.io/software/zh/docs/stripe-api/quickstart/handle-webhooks.md)涵盖了最后一个阶段；此页面仅展示支付状态已验证的情况。

## 1. 创建PaymentIntent对象

在服务器上为每个订单创建一个PaymentIntent对象；响应中会包含一个`client_secret`，客户端用它来确认支付。

```javascript title="server.js"
import express from "express";

const app = express();
app.use(express.json());

app.post("/create-payment-intent", async (req, res) => {
  const orderId = req.body.orderId;

  if (!orderId) {
    return res.status(400).json({ error: "orderId is required" });
  }

  const params = new URLSearchParams({
    amount: "2120",
    currency: "usd",
    "automatic_payment_methods[enabled]": "true",
    "metadata[order_id]": orderId,
  });

  const response = await fetch("https://api.stripe.com/v1/payment_intents", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}`,
      "Content-Type": "application/x-www-form-urlencoded",
      "Idempotency-Key": `order-${orderId}`,
    },
    body: params,
  });

  if (!response.ok) {
    const failure = await response.json();
    return res.status(response.status).json({ error: failure.error.message });
  }

  const intent = await response.json();
  res.json({ clientSecret: intent.client_secret });
});

app.listen(4242, () => console.log("Listening on port 4242"));
```

- **`amount`使用最小的货币单位**；`2120`的收费标准是21.20美元，而非2,120美元。
- **`Idempotency-Key`会重用订单ID**；如果请求失败，系统会返回原始的PaymentIntent对象，而不会重新创建一个新的。
- **`metadata[order_id]`会将PaymentIntent对象与订单关联起来**；Webhook 处理程序可以直接读取该对象，无需查询数据库。

:::warning
每个订单的`client_secret`对象只能用于浏览器端；不要将其记录在日志中，也不要在不同客户之间重复使用。
:::

在编写任何客户端代码之前，请先确认服务器端的响应是否正确。

```bash
curl -X POST http://localhost:4242/create-payment-intent \
  -H "Content-Type: application/json" \
  -d '{"orderId":"ord_8842"}'
```

响应中包含一个以`pi_`开头的`clientSecret`值，其中包含`_secret_`信息。

## 在客户端确认付款信息。

加载 Stripe.js，并与客户确认支付信息。Stripe 负责处理信用卡信息的输入，因此信用卡号码永远不会被传输到您的服务器上。

```html title="checkout.html"
<div id="card-element"></div>
<script src="https://js.stripe.com/v3/"></script>
<script>
  const stripe = Stripe("pk_test_REPLACE_WITH_YOUR_KEY");
  const elements = stripe.elements();
  const cardElement = elements.create("card");
  cardElement.mount("#card-element");

  async function pay() {
    const response = await fetch("/create-payment-intent", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ orderId: "ord_8842" }),
    });

    const { clientSecret } = await response.json();

    const result = await stripe.confirmCardPayment(clientSecret, {
      payment_method: { card: cardElement },
    });

    if (result.error) {
      showDecline(result.error.message, result.error.decline_code);
      return;
    }

    if (result.paymentIntent.status === "succeeded") {
      showConfirmation();
    } else {
      showPending();
    }
  }
</script>
```

`status` 字段用于指示支付状态：`succeeded` 表示发卡机构已批准支付请求；`requires_action` 表示客户仍需完成某些验证步骤（`Stripe.js` 会在该状态下提示客户完成这些步骤）。

## 在服务器端验证支付状态。

客户端会返回支付结果，但浏览器可能会伪造这些结果；任何人都可以打开开发者工具并发送虚假的状态信息。在发货之前，请务必从 Stripe 获取真实的支付状态。

```javascript title="server.js"
app.get("/orders/:orderId/status", async (req, res) => {
  const intentId = await lookupIntentId(req.params.orderId);

  const response = await fetch(
    `https://api.stripe.com/v1/payment_intents/${intentId}`,
    { headers: { Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}` } }
  );

  const intent = await response.json();

  res.json({
    fulfilled: intent.status === "succeeded",
    status: intent.status,
    amountReceived: intent.amount_received,
  });
});
```

还需要比较 `amount_received` 和 `amount` 的值；如果支付信息不完整，`amount_received` 的值会低于 `amount` 的值。这个差值决定了需要退还或释放的金额。

:::tip
为每个订单缓存支付结果几秒钟；否则，在快速结账页面上每次请求都可能频繁调用 API。
:::

## 只在确认支付成功后才能执行订单处理。

`payment_intent.succeeded` Webhook 提供更可靠的订单处理触发机制（即使客户关闭浏览器，该通知也会发送一次），并且其中包含可验证的签名信息。

```javascript title="fulfillment.js"
async function handleSucceeded(intent) {
  const orderId = intent.metadata.order_id;

  if (!orderId) {
    console.warn("No order_id on intent", intent.id);
    return;
  }

  if (intent.amount_received < intent.amount) {
    console.warn("Underpaid intent", intent.id);
    return;
  }

  await markOrderPaid(orderId, intent.id);
}
```

订单 ID 来自您在第一步中设置的元数据，该字段可避免后续需要重新查询支付意图的情况。

## 处理支付失败的情况：

当交易失败（卡片被拒绝）时，相关交易信息会保留在 `requires_payment_method` 中。交易金额和客户信息仍然有效，因此客户可以使用另一张卡片重新尝试完成该笔交易。

```javascript title="client.js"
function showDecline(message, code) {
  const copy = {
    insufficient_funds: "That card can't cover this order. Try another card.",
    expired_card: "That card has expired. Add a new one.",
    incorrect_cvc: "The security code doesn't match. Check it and try again.",
  };

  showMessage(copy[code] ?? "That card was declined. Try another payment method.");
}
```

将 `decline_code` 的内容替换为您自己的数据，而不是直接显示原始的 `message`。原始文本会暴露卡片发行商的信息，这不适合用于结账表单中。

## 测试四种不同的处理结果

使用 [测试模式和测试卡片](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/test-mode.md) 中提供的每张卡片号码，确认相应的处理行为。

| 卡片类型 | 预期结果 | 需要验证的内容 |
|---|---|---|
| `4242 4242 4242 4242` | 支付成功。 | 状态显示为 `succeeded`，订单状态变为“已支付”。 |
| `4000 0000 0000 9995` | 由于资金不足，交易被拒绝。 | 拒绝通知已显示，但用户的购买意愿仍然有效。 |
| `4000 0025 0000 3155` | 需要身份验证。 | 挑战开始后，流程会继续进行。 |
| `4000 0000 0000 0002` | 通用拒绝处理方式。 | 备用方案会被显示出来，但相关费用仍需用户自行支付。 |

然后使用相同的幂等性键（idempotency key）重新发起确认请求。Stripe 会返回原始的支付指令，从而确保所有交易按顺序被处理且仅收取一次费用。

## 正式上线

一次性将系统从测试模式切换到正式运行模式。

1. 将测试密钥对替换为生产环境中的实际密钥对，并存储在生产的密钥存储库中。
2. 注册生产环境的 Webhook 端点，并保存签名密钥。
3. 发送一笔金额较低的测试交易，随后立即退款。
4. 确认支付计划以及系统中记录的银行账户信息。
5. 为 `5xx` 类型的响应以及失败的 Webhook 请求启用警报功能。

## 下一步操作

- [处理支付Webhook](https://pvega62.github.io/software/zh/docs/stripe-api/quickstart/handle-webhooks.md)，以完成来自已验证事件的订单。
- 关键字后面的重试规则涉及[幂等请求](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/idempotency.md)。
- [错误与重试机制](https://pvega62.github.io/software/zh/docs/stripe-api/concepts/errors.md)：用于处理拒绝代码（decline codes）以及实现重试策略（backoff policy）。
- [创建支付意图](https://pvega62.github.io/software/zh/docs/stripe-api/payment-intent/create-payment-intent.md) for the full parameter list.
