---
id: list-refunds
title: List all refunds
sidebar_label: 'List all refunds'
sidebar_position: 4
slug: /stripe-api/refund/list-refunds
description: 'Retrieve a paginated collection of historical refunds filtered by charge or PaymentIntent.'
sidebar_custom_props:
  api_type: GET
---

import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Returns a cursor-paginated list of all refunds issued on your account, ordered by creation date descending.

<span className="badge badge--success">GET</span> `https://api.stripe.com/v1/refunds`

:::note[Security]

Execute this call from your server. Don't expose secret API keys in client-side code.

:::

## Examples

<Tabs>
  <TabItem value="curl" label="cURL" default>

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/refunds?limit=3&charge=ch_1NirD82eZvKYlo2CIvbtLWuY" \
  -u "sk_test_51Mz0...:"
```

  </TabItem>
  <TabItem value="node" label="Node.js">

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refunds = await stripe.refunds.list({
  limit: 3,
  charge: 'ch_1NirD82eZvKYlo2CIvbtLWuY',
});

console.log(`Fetched ${refunds.data.length} refund records`);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refunds = stripe.Refund.list(
    limit=3,
    charge="ch_1NirD82eZvKYlo2CIvbtLWuY",
)

print(f"Fetched {len(refunds.data)} refund records")
```

  </TabItem>
</Tabs>

## Parameters

### Query parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `limit` | integer | Optional | Number of objects to return between 1 and 100. Defaults to 10. |
| `starting_after` | string | Optional | Cursor pointer. Pass an object ID (`re_123`) to fetch the subsequent slice of records. |
| `ending_before` | string | Optional | Cursor pointer. Pass an object ID (`re_123`) to fetch the preceding slice of records. |
| `charge` | string | Optional | Filter refunds to those issued against a specific Charge identifier (`ch_123`). |
| `payment_intent` | string | Optional | Filter refunds to those issued against a specific PaymentIntent (`pi_123`). |
| `created` | object | Optional | Filter by Unix timestamp using comparison operators such as `created[gte]=1690000000`. |
| `expand[]` | array of strings | Optional | Expands nested attributes on each returned element, such as `expand[]=data.balance_transaction`. |

## Responses

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Returns a paginated collection of Refund objects. |
| `400` | Bad Request | Parameter validation failed (such as specifying an invalid limit). |
| `401` | Unauthorized | Missing or expired secret key. |

### Response example

`200: OK`

```json title="Response"
{
  "object": "list",
  "data": [
    {
      "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
      "object": "refund",
      "amount": 2120,
      "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
      "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
      "created": 1692942318,
      "currency": "usd",
      "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "reason": "requested_by_customer",
      "status": "succeeded"
    }
  ],
  "has_more": false,
  "url": "/v1/refunds"
}
```

### Response attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `object` | string | Constant identifier. Always returns `list`. |
| `data` | array of objects | An array containing Refund objects matching your query filters. |
| `has_more` | boolean | Set to `true` if additional records exist beyond the current window. |
| `url` | string | Relative resource address for the collection. |

## Error responses

| HTTP Status | Error Type | Code | Resolution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | Pass `limit` as an integer value between 1 and 100. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## Related endpoints and concepts

- [Create a refund](./create-refund.md). Issue new full or partial customer refunds.
- [Retrieve a refund](./retrieve-refund.md). View tracking details and reference numbers for an individual refund.
- [Pagination concept](../concepts/pagination.md). Guide to cursor iteration using `starting_after`.
