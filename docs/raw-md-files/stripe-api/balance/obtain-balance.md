---
id: obtain-balance
title: Retrieve the balance
sidebar_label: 'Retrieve the balance'
sidebar_position: 1
slug: /stripe-api/balance/obtain-balance
description: 'Retrieve current funds available for payout and pending settlement across all supported currencies.'
sidebar_custom_props:
  api_type: GET
---

import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Retrieves the current account balance split between available funds and pending settlements across all supported currencies.

<span className="badge badge--success">GET</span> `https://api.stripe.com/v1/balance`

:::note[Security]

Always call this endpoint from your secure server. Never expose secret keys in client applications.

:::

## Examples

<Tabs>
  <TabItem value="curl" label="cURL" default>

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance \
  -u "sk_test_51Mz0...:"
```

  </TabItem>
  <TabItem value="node" label="Node.js">

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const balance = await stripe.balance.retrieve();
console.log('Available USD:', balance.available[0].amount);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

balance = stripe.Balance.retrieve()
print(f"Available USD: {balance.available[0].amount}")
```

  </TabItem>
</Tabs>

## Parameters

### Query parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `expand[]` | array of strings | Optional | Identifies nested objects to expand inline. Confirm the supported paths in the API reference for your account type. |

## Responses

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Returns the complete balance object. |
| `401` | Unauthorized | The request lacked a valid API key or supplied an expired secret key. |
| `403` | Forbidden | The restricted key lacks read permission on the Balance resource. |

### Response example

`200: OK`

```json title="Response"
{
  "object": "balance",
  "available": [
    {
      "amount": 202900,
      "currency": "usd",
      "source_types": {
        "card": 202900
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 42000,
      "currency": "usd",
      "source_types": {
        "card": 42000
      }
    }
  ],
  "instant_available": [
    {
      "amount": 150000,
      "currency": "usd",
      "source_types": {
        "card": 150000
      }
    }
  ],
  "refund_and_dispute_prefunding": {
    "available": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ],
    "pending": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ]
  }
}
```

### Response attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `object` | string | Constant identifier. Always returns `balance`. |
| `available` | array of objects | Funds available for transfer or payout per currency. Each element contains `amount`, `currency`, and `source_types`. |
| `pending` | array of objects | Funds not yet settled from recent payments per currency. Funds move to available when bank clearing completes. |
| `instant_available` | array of objects | Funds eligible for immediate debit card payout when enrolled in Instant Payouts. |
| `refund_and_dispute_prefunding` | object | Prefunded reserves held to cover customer disputes and chargebacks. |
| `livemode` | boolean | Value is `true` for live production transactions and `false` in test mode. |

## Error responses

| HTTP Status | Error Type | Code | Resolution |
|-------------|------------|------|------------|
| `401` | `invalid_request_error` | `api_key_expired` | Rotate the secret key in the Stripe Dashboard, then update the deployment's environment variables. |
| `403` | `invalid_request_error` | No stable code. The error message identifies the missing permission. | Grant the restricted API key read access to the Balance resource. |

`401: Unauthorized`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "message": "Invalid API Key provided: sk_test_********************1234"
  }
}
```

## Idempotency and caching

- **Idempotency.** `GET /v1/balance` reads data, so Stripe ignores idempotency keys.
- **Caching.** Stripe computes balance figures in real time. Don't poll this endpoint in a tight loop. Monitor `balance.available` webhooks instead.

## Related endpoints

- [Retrieve a balance transaction](./retrieve-balance-transaction.md). Inspect the underlying transaction ledger behind settled amounts.
- [Money flow concept](../concepts/money-flow.md). Review the five-stage settlement lifecycle.
