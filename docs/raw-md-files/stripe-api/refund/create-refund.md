---
id: create-refund
title: Create a refund
sidebar_label: 'Create a refund'
sidebar_position: 1
slug: /stripe-api/refund/create-refund
description: 'Initiate a full or partial refund for a settled charge or PaymentIntent.'
sidebar_custom_props:
  api_type: POST
---

import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Issues a full or partial refund for a captured charge or PaymentIntent. Returns settled funds to the original customer payment method in the transaction currency.

<span className="badge badge--info">POST</span> `https://api.stripe.com/v1/refunds`

:::note[Balance limits]

You can refund no more than the unrefunded remainder of a captured charge. Stripe rejects a refund on a charge that's already fully refunded, and it rejects an amount that exceeds the remaining balance.

:::

## Examples

<Tabs>
  <TabItem value="curl" label="cURL" default>

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_ord_9921_full" \
  -d "payment_intent=pi_3Rsx4dDtWMrPDtgt0mUrePJ9" \
  -d "amount=2120" \
  -d "reason=requested_by_customer"
```

  </TabItem>
  <TabItem value="node" label="Node.js">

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

  </TabItem>
  <TabItem value="python" label="Python">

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

  </TabItem>
</Tabs>

## Parameters

### Body parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `payment_intent` | string | Conditional | Identifier of the PaymentIntent to refund. Supply either `payment_intent` or `charge`. |
| `charge` | string | Conditional | Identifier of the Charge to refund (`ch_123`). Supply either `payment_intent` or `charge`. |
| `amount` | integer | Optional | Refund amount in the smallest currency unit, such as 2120 for 21.20 dollars. Omit this parameter to refund the entire remaining charge balance. |
| `reason` | string | Optional | Reason code. Allowed values include `duplicate`, `fraudulent`, or `requested_by_customer`. Selecting `fraudulent` adds the payment method to your Radar block list. |
| `metadata` | object | Optional | Key-value pairs for internal accounting references. Up to 50 keys, with keys limited to 40 characters. |
| `refund_application_fee` | boolean | Optional | When `true`, proportionally refunds your platform app fee to the connected account. |
| `reverse_transfer` | boolean | Optional | When `true`, reclaims transferred funds from the connected account in proportion to the refund. |
| `expand[]` | array of strings | Optional | Expands nested attributes on the returned object, such as `expand[]=balance_transaction`. |

## Responses

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Returns the created Refund object with `status: "succeeded"` or `"pending"`. |
| `400` | Bad Request | Parameter validation failed when refund amount exceeds remaining balance. |
| `401` | Unauthorized | Missing or expired secret key. |
| `409` | Conflict | Idempotency conflict from a concurrent refund attempt. |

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
  "metadata": {},
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### Response attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `id` | string | Unique identifier for the refund, prefixed `re_`. |
| `object` | string | Constant identifier. Always returns `refund`. |
| `amount` | integer | Total refunded amount in the smallest currency unit. |
| `balance_transaction` | string | Identifier of the balancing transaction record showing funds movement. Expandable. |
| `charge` | string | Identifier of the refunded charge. |
| `payment_intent` | string | Identifier of the refunded payment intent. |
| `reason` | string | Reason code supplied at creation or `null`. |
| `status` | string | Settlement state. Values are `pending`, `requires_action`, `succeeded`, `failed`, or `canceled`. |

## Error responses

| HTTP Status | Error Type | Code | Resolution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `charge_already_refunded` | Check the charge status in your local database. The charge balance already equals zero. |
| `400` | `invalid_request_error` | `amount_too_large` | Specify an amount less than or equal to the remaining unrefunded charge balance. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "charge_already_refunded",
    "message": "The charge you are attempting to refund has already been refunded."
  }
}
```

## Idempotency and webhook reconciliation

Always supply an `Idempotency-Key` header when initiating refunds. If network connectivity drops before your client receives the 200 response, resend the identical request. Stripe ensures you won't issue duplicate refunds for matching keys within a 24-hour window. Listen to `charge.refunded` webhooks to update order statuses asynchronously.

## Related endpoints and concepts

- [List refunds](./list-refunds.md). Retrieve paginated historical refunds.
- [Retrieve a refund](./retrieve-refund.md). Inspect tracking numbers and settlement details for a specific refund.
- [Money flow concept](../concepts/money-flow.md). Review fee retention and balance adjustments on refund events.
