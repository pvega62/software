---
id: retrieve-refund
title: Retrieve a refund
sidebar_label: 'Retrieve a refund'
sidebar_position: 3
slug: /stripe-api/refund/retrieve-refund
description: 'Inspect settlement status, destination card details, and acquirer reference numbers for an issued refund.'
sidebar_custom_props:
  api_type: GET
---

import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Retrieves the details of an existing refund by its unique identifier.

<span className="badge badge--success">GET</span> `https://api.stripe.com/v1/refunds/{id}`

:::note[Card network tracking]

When refunding card payments, check `destination_details.card.reference` for the Acquirer Reference Number (ARN). Customers can provide this reference to their bank to track credits if funds delay beyond standard five-to-ten day processing windows.

:::

## Examples

<Tabs>
  <TabItem value="curl" label="cURL" default>

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:"
```

  </TabItem>
  <TabItem value="node" label="Node.js">

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.retrieve(
  're_1Nispe2eZvKYlo2Cd31jOCgZ'
);
console.log('Refund status:', refund.status);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.retrieve("re_1Nispe2eZvKYlo2Cd31jOCgZ")
print(f"Refund status: {refund.status}")
```

  </TabItem>
</Tabs>

## Parameters

### Path variables

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | Required | Unique identifier for the refund, prefixed `re_`. |

### Query parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `expand[]` | array of strings | Optional | Expands related resources inline. Supports `expand[]=payment_intent` and `expand[]=balance_transaction`. |

## Responses

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Returns the requested Refund object. |
| `401` | Unauthorized | Missing or expired secret key. |
| `404` | Not Found | Stripe doesn't find a matching refund record. |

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
  "destination_details": {
    "card": {
      "reference": "12345678901234567890123",
      "reference_status": "available",
      "reference_type": "acquirer_reference_number",
      "type": "refund"
    },
    "type": "card"
  },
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
| `balance_transaction` | string | ID of the transaction record created on your account ledger. Expandable. |
| `charge` | string | ID of the refunded charge. |
| `destination_details` | object | Details showing how Stripe routed funds. For card refunds, contains reference status, network type, and the ARN. |
| `payment_intent` | string | ID of the associated payment intent. |
| `status` | string | Settlement state. Possible values are `pending`, `requires_action`, `succeeded`, `failed`, or `canceled`. |

## Error responses

| HTTP Status | Error Type | Code | Resolution |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | Verify the refund identifier exists in the current environment. |

`404: Not Found`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such refund: re_missing9921",
    "param": "id"
  }
}
```

## Related endpoints and concepts

- [Create a refund](./create-refund.md). Initiate full or partial refunds.
- [Update a refund](./update-refund.md). Modify metadata on existing refund records.
- [List refunds](./list-refunds.md). View historical refund collections.
