---
id: search-payment-intents
title: Search Payment Intents
sidebar_label: 'Search Payment Intents'
sidebar_position: 3
slug: /stripe-api/payment-intent/search-payment-intents
description: 'Search historical PaymentIntents using the Stripe Search Query Language.'
sidebar_custom_props:
  api_type: GET
---

import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Queries historical PaymentIntents matching structured search clauses. Supports field matching across amount, currency, customer, status, and metadata.

<span className="badge badge--success">GET</span> `https://api.stripe.com/v1/payment_intents/search`

:::warning[Consistency latency]

Don't use the Search API for real-time order fulfillment or read-after-write confirmation flows. Search indexing runs asynchronously. Newly created records appear within one minute under normal operation. During platform incidents, indexing lag can reach one hour. Use the [List PaymentIntents](./list-payment-intents.md) endpoint or webhook events when immediate consistency matters.

:::

## Examples

<Tabs>
  <TabItem value="curl" label="cURL" default>

```bash title="cURL"
curl -G -X GET https://api.stripe.com/v1/payment_intents/search \
  -u "sk_test_51Mz0...:" \
  --data-urlencode "query=status:'succeeded' AND metadata['order_id']:'ord_9921'" \
  -d "limit=5"
```

  </TabItem>
  <TabItem value="node" label="Node.js">

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const results = await stripe.paymentIntents.search({
  query: "status:'succeeded' AND metadata['order_id']:'ord_9921'",
  limit: 5,
});

console.log(`Matched ${results.data.length} payment intents`);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

results = stripe.PaymentIntent.search(
    query="status:'succeeded' AND metadata['order_id']:'ord_9921'",
    limit=5,
)

print(f"Matched {len(results.data)} payment intents")
```

  </TabItem>
</Tabs>

## Parameters

### Query parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Required | Search query string using Stripe search syntax, such as `status:'succeeded' AND amount>2000`. |
| `limit` | integer | Optional | Number of records to return per page between 1 and 100. Defaults to 10. |
| `page` | string | Optional | Pagination cursor. Supply the opaque `next_page` token returned from a preceding response to fetch the subsequent slice. |
| `expand[]` | array of strings | Optional | Expands nested attributes on matched objects, such as `expand[]=data.customer`. |

## Responses

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Returns matching search records and pagination tokens. |
| `400` | Bad Request | Search query has a syntax error or unsupported field filter. |
| `401` | Unauthorized | Missing or expired secret key. |

### Response example

`200: OK`

```json title="Response"
{
  "object": "search_result",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "metadata": {
        "order_id": "ord_9921"
      },
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "next_page": null,
  "total_count": 1,
  "url": "/v1/payment_intents/search"
}
```

### Response attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `object` | string | Constant identifier. Always returns `search_result`. |
| `data` | array of objects | PaymentIntent objects satisfying the search query. |
| `has_more` | boolean | Set to `true` if additional matching records exist. |
| `next_page` | string | Opaque cursor token passed to `page` on subsequent calls. Returns `null` when no additional pages remain. |
| `total_count` | integer | Approximate total count of matched records. |
| `url` | string | Relative resource address. |

## Error responses

| HTTP Status | Error Type | Code | Resolution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `search_query_syntax_error` | Check quote pairing, boolean operators (`AND`, `OR`, `NOT`), and field names against the search reference. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "search_query_syntax_error",
    "message": "Malformed search query: unclosed quote at position 18",
    "param": "query"
  }
}
```

## Search pagination rules

Search pagination differs from standard Stripe list endpoints:
- Never use `starting_after` or `ending_before` with search endpoints.
- Read the `next_page` field from the response. If non-null, supply it directly as `page=<next_page>`.
- Search cursor tokens expire after 30 minutes.

## Related endpoints and concepts

- [List PaymentIntents](./list-payment-intents.md) - Standard cursor list endpoint with immediate data consistency.
- [Pagination concept](../concepts/pagination.md) - Compare cursor walks against search token pagination.
