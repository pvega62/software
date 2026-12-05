---
id: list-payment-intents
title: List all Payment Intents
sidebar_label: 'List all Payment Intents'
sidebar_position: 2
slug: /stripe-api/payment-intent/list-payment-intents
description: 'Query and filter historical PaymentIntents using cursor-based pagination.'
sidebar_custom_props:
  api_type: GET
---

import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Returns a cursor-paginated list of PaymentIntents ordered by creation date descending.

<span className="badge badge--success">GET</span> `https://api.stripe.com/v1/payment_intents`

:::note[Security]

Always execute this call from your server. Don't expose secret API keys in client-side code.

:::

## Examples

<Tabs>
  <TabItem value="curl" label="cURL" default>

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/payment_intents?limit=3&customer=cus_9921" \
  -u "sk_test_51Mz0...:"
```

  </TabItem>
  <TabItem value="node" label="Node.js">

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntents = await stripe.paymentIntents.list({
  limit: 3,
  customer: 'cus_9921',
});

console.log(`Fetched ${paymentIntents.data.length} records`);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intents = stripe.PaymentIntent.list(
    limit=3,
    customer="cus_9921",
)

print(f"Fetched {len(payment_intents.data)} records")
```

  </TabItem>
</Tabs>

## Parameters

### Query parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `limit` | integer | Optional | Number of objects to return between 1 and 100. Defaults to 10. |
| `starting_after` | string | Optional | Cursor pointer. Pass an object ID to fetch the next slice of results created before this record. |
| `ending_before` | string | Optional | Cursor pointer. Pass an object ID to fetch the preceding slice of results. |
| `customer` | string | Optional | Filter results to only return PaymentIntents associated with a specific Customer ID. |
| `created` | object | Optional | Filter by Unix timestamp using comparison operators such as `created[gte]=1690000000`. |
| `expand[]` | array of strings | Optional | Expands nested attributes on each returned element, such as `expand[]=data.latest_charge`. |

## Responses

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Returns a paginated list of PaymentIntents. |
| `400` | Bad Request | Parameter validation error, such as specifying a limit over 100. |
| `401` | Unauthorized | Missing or expired secret key. |

### Response example

`200: OK`

```json title="Response"
{
  "object": "list",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "url": "/v1/payment_intents"
}
```

### Response attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `object` | string | Constant identifier. Always returns `list`. |
| `data` | array of objects | An array containing PaymentIntent objects matching your query filters. |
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

## Cursor pagination mechanics

Stripe uses cursor-based pagination with `starting_after` and `ending_before` rather than page numbers or offsets. To page forward:
1. Make your initial request with `limit=100`.
2. If `has_more` equals `true`, read the `id` of the final item in the `data` array.
3. Call the endpoint again passing `starting_after=<last_id>`.

## Related endpoints and concepts

- [Create a PaymentIntent](./create-payment-intent.md). Initiate checkout transactions.
- [Pagination concept](../concepts/pagination.md). Deep dive into cursor semantics and filtering rules.
- [Search PaymentIntents](./search-payment-intents.md). Run structured Lucene-style search queries across historical records.
