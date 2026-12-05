---
id: create-payment-intent
title: Create a PaymentIntent
sidebar_label: 'Create a PaymentIntent'
sidebar_position: 1
slug: /stripe-api/payment-intent/create-payment-intent
description: 'Create a PaymentIntent to initiate and track the complete customer checkout and settlement lifecycle.'
sidebar_custom_props:
  api_type: POST
---

import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Creates a PaymentIntent to initiate and track a customer payment lifecycle from intent creation through authorization and capture.

<span className="badge badge--info">POST</span> `https://api.stripe.com/v1/payment_intents`

:::note[Security]

Always execute this call from your server. Transmit the returned `client_secret` to your client app to collect card details with Stripe Elements. Never reveal secret API keys in browser code.

:::

## Examples

<Tabs>
  <TabItem value="curl" label="cURL" default>

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/payment_intents \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: order_checkout_9921_init" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "automatic_payment_methods[enabled]=true" \
  -d "metadata[order_id]=ord_9921"
```

  </TabItem>
  <TabItem value="node" label="Node.js">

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

  </TabItem>
  <TabItem value="python" label="Python">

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

  </TabItem>
</Tabs>

## Parameters

### Body parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `amount` | integer | Required | Amount to charge in the currency's smallest unit. Pass `2120` to charge 21.20 dollars. |
| `currency` | string | Required | Lowercase three-letter currency code such as `usd` or `eur`. |
| `automatic_payment_methods` | object | Optional | Dynamically displays supported payment methods based on customer location and device. Pass `automatic_payment_methods[enabled]=true`. |
| `customer` | string | Optional | Identifier of an existing Customer object (`cus_123`). Attaching a customer enables saving cards for reuse. |
| `description` | string | Optional | Arbitrary text string describing the transaction for internal accounting. Maximum 1,000 characters. |
| `metadata` | object | Optional | Key-value pairs for storing custom structured references. Maximum 50 keys, with keys limited to 40 characters. |
| `capture_method` | string | Optional | Defaults to `automatic`. Pass `manual` to authorize funds immediately and hold capture for up to 7 days. |
| `confirm` | boolean | Optional | When `true`, immediately attempts to confirm the PaymentIntent with an attached payment method. |
| `payment_method` | string | Optional | PaymentMethod identifier (`pm_123`) to attach directly to this intent. |
| `expand[]` | array of strings | Optional | Identifies related resources to expand inline, such as `expand[]=latest_charge`. |

## Responses

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Returns the created PaymentIntent with `status: "requires_payment_method"`. |
| `400` | Bad Request | Parameter validation failed due to missing currency or an unparseable amount. |
| `401` | Unauthorized | Missing or expired secret key. |
| `409` | Conflict | A concurrent request is already running with this idempotency key. |

### Response example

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

### Response attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `id` | string | Unique identifier for the PaymentIntent, prefixed `pi_`. |
| `object` | string | Constant identifier. Always returns `payment_intent`. |
| `amount` | integer | Total charge amount in the smallest currency unit. |
| `client_secret` | string | Ephemeral client secret used by Stripe Elements on your frontend to confirm payment. |
| `status` | string | Current lifecycle state. Initiates at `requires_payment_method` before advancing through `processing` or `succeeded`. |
| `capture_method` | string | Either `automatic` or `manual`. |
| `metadata` | object | Custom key-value pairs stored with this transaction. |
| `livemode` | boolean | Value is `true` for live production transactions and `false` in test mode. |

## Error responses

| HTTP Status | Error Type | Code | Resolution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | Pass `amount` as an integer in the smallest currency unit, such as `2120`. |
| `409` | `idempotency_error` | `idempotency_key_in_use` | A concurrent request is running with this idempotency key. Wait and retry with backoff. |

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

## Idempotency and safe retries

Always supply an `Idempotency-Key` header when creating PaymentIntents. If a network timeout interrupts the request, resend the identical request payload with the same key. Stripe ensures you never double-charge customers for matching idempotency tokens within a 24-hour window.

## Related endpoints and concepts

- [Accept a payment quickstart](../quickstart/accept-a-payment.md). Step-by-step tutorial creating a payment intent and confirming it in the browser.
- [Idempotency concept](../concepts/idempotency.md). Understand the 24-hour cache layer and 409 conflict handling.
- [List PaymentIntents](./list-payment-intents.md). Query and filter historical payment intents.
