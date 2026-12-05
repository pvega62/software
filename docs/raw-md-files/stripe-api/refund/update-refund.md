---
id: update-refund
title: Update a refund
sidebar_label: 'Update a refund'
sidebar_position: 2
slug: /stripe-api/refund/update-refund
description: 'Update custom key-value metadata attached to an existing refund record.'
sidebar_custom_props:
  api_type: POST
---

import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Updates the custom metadata associated with an existing refund. Financial values and destination routes remain permanently immutable once generated.

<span className="badge badge--info">POST</span> `https://api.stripe.com/v1/refunds/{id}`

:::note[Immutable financial data]

You can update `metadata` on a refund at any point. You can't alter the refunded amount or the destination card details.

:::

## Examples

<Tabs>
  <TabItem value="curl" label="cURL" default>

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_meta_ticket_8821" \
  -d "metadata[internal_support_ticket]=ticket_8821" \
  -d "metadata[approved_by]=ops_manager_2"
```

  </TabItem>
  <TabItem value="node" label="Node.js">

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.update(
  're_1Nispe2eZvKYlo2Cd31jOCgZ',
  {
    metadata: {
      internal_support_ticket: 'ticket_8821',
      approved_by: 'ops_manager_2',
    },
  },
  {
    idempotencyKey: 'refund_meta_ticket_8821',
  }
);

console.log('Updated metadata:', refund.metadata);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.modify(
    "re_1Nispe2eZvKYlo2Cd31jOCgZ",
    metadata={
        "internal_support_ticket": "ticket_8821",
        "approved_by": "ops_manager_2",
    },
    idempotency_key="refund_meta_ticket_8821",
)

print(f"Updated metadata: {refund.metadata}")
```

  </TabItem>
</Tabs>

## Parameters

### Path variables

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | Required | Unique identifier for the refund, prefixed `re_`. |

### Header parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `Idempotency-Key` | string | Recommended | Client-generated key that makes a retried update safe. Stripe replays the stored response for 24 hours when the key and the request body match. |

### Body parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `metadata` | object | Optional | Key-value pairs for internal references. Setting a key to an empty string (`""`) deletes that key. Maximum 50 keys. |
| `expand[]` | array of strings | Optional | Identifies nested attributes on the returned object to expand inline. |

## Responses

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Returns the updated Refund object. |
| `400` | Bad Request | Parameter validation failed when metadata keys exceed character limits. |
| `400` | Bad Request | A reused `Idempotency-Key` arrived with a different request body. |
| `401` | Unauthorized | Missing or expired secret key. |
| `404` | Not Found | Stripe doesn't find a matching refund record. |
| `409` | Conflict | A request with the same `Idempotency-Key` is still in flight. |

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
  "metadata": {
    "internal_support_ticket": "ticket_8821",
    "approved_by": "ops_manager_2"
  },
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
| `metadata` | object | Custom key-value pairs stored on this record. |
| `status` | string | Settlement state. Possible values are `pending`, `requires_action`, `succeeded`, `failed`, or `canceled`. |

## Error responses

| HTTP Status | Error Type | Code | Resolution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `metadata_key_too_long` | Keep metadata key names under 40 characters. |
| `404` | `invalid_request_error` | `resource_missing` | Verify the refund identifier exists in the current environment. |
| `400` | `idempotency_error` | None. The message states that the key belongs to a different parameter set. | Reuse one key only for an identical body. A changed body needs a new key. |
| `409` | `idempotency_error` | None. The message states that a request is in flight. | Wait for the earlier request to finish, then read its result. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "metadata_key_too_long",
    "message": "Metadata keys can be at most 40 characters.",
    "param": "metadata"
  }
}
```

## Idempotency

An update looks safe to retry, and it isn't. A retry can duplicate a write or overwrite one.

- A dropped connection hides the outcome, and a blind retry repeats the write.
- A timeout at the network edge leaves two requests in flight with different metadata values. The later write overwrites the earlier one, and you can't tell which value survived.

Send an `Idempotency-Key` on every update. Stripe stores the response for 24 hours, then replays it when the key and the body match. Generate one key per intended change, such as `refund_meta_ticket_8821`. A new metadata value means a new key.

The endpoint returns `409 Conflict` while an earlier request with the same key still runs. Wait for that request to finish, then read the result. It returns `400` with `idempotency_error` when you reuse a key with a different body, because the stored response no longer describes what you asked for.

## Related endpoints and concepts

- [Retrieve a refund](./retrieve-refund.md). Inspect detailed settlement tracking for an existing refund.
- [Create a refund](./create-refund.md). Initiate a new customer refund.
- [Expansion and metadata](../concepts/expansion.md). Understand size limits and character encoding for metadata fields.
