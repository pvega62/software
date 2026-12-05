---
id: retrieve-balance-transaction
title: Retrieve a balance transaction
sidebar_label: 'Retrieve a balance transaction'
sidebar_position: 2
slug: /stripe-api/balance/retrieve-balance-transaction
description: 'Inspect gross amounts, processing fee breakdowns, and net settlements for an individual ledger event.'
sidebar_custom_props:
  api_type: GET
---

import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Retrieves a balance transaction record by its identifier. Each balance transaction records the exact financial ledger movement for a charge, refund, payout, or dispute.

<span className="badge badge--success">GET</span> `https://api.stripe.com/v1/balance_transactions/{id}`

:::note[Ledger immutability]

A balance transaction never changes after Stripe creates it. When a charge changes state or a refund completes, Stripe writes a new balance transaction instead of editing the old one.

:::

## Examples

<Tabs>
  <TabItem value="curl" label="cURL" default>

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance_transactions/txn_1NirD82eZvKYlo2CIvbtLWuY \
  -u "sk_test_51Mz0...:"
```

  </TabItem>
  <TabItem value="node" label="Node.js">

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const txn = await stripe.balanceTransactions.retrieve(
  'txn_1NirD82eZvKYlo2CIvbtLWuY'
);
console.log(`Net amount: ${txn.net} ${txn.currency}`);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

txn = stripe.BalanceTransaction.retrieve("txn_1NirD82eZvKYlo2CIvbtLWuY")
print(f"Net amount: {txn.net} {txn.currency}")
```

  </TabItem>
</Tabs>

## Parameters

### Path variables

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | Required | The balance transaction identifier, starting with prefix `txn_`. |

### Query parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `expand[]` | array of strings | Optional | Expands related objects inline. Supports `expand[]=source` to return the complete Charge or Refund object. |

## Responses

| Code | Status | Description |
|------|--------|-------------|
| `200` | OK | Returns the balance transaction object. |
| `400` | Bad Request | The client sent a malformed transaction ID or invalid expand parameter. |
| `401` | Unauthorized | Missing or expired secret key. |
| `404` | Not Found | No matching transaction ID exists in the account. |

### Response example

`200: OK`

```json title="Response"
{
  "id": "txn_1NirD82eZvKYlo2CIvbtLWuY",
  "object": "balance_transaction",
  "amount": 2120,
  "available_on": 1693028800,
  "created": 1692942400,
  "currency": "usd",
  "description": "Payment for invoice inv_9921",
  "exchange_rate": null,
  "fee": 91,
  "fee_details": [
    {
      "amount": 91,
      "application": null,
      "currency": "usd",
      "description": "Stripe processing fees",
      "type": "stripe_fee"
    }
  ],
  "net": 2029,
  "reporting_category": "charge",
  "source": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "status": "available",
  "type": "charge"
}
```

### Response attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `id` | string | Unique identifier for the transaction record, prefixed `txn_`. |
| `object` | string | Constant identifier. Always returns `balance_transaction`. |
| `amount` | integer | Gross amount of the ledger movement in the smallest currency unit. Positive numbers represent incoming funds. Negative numbers represent refunds or payouts. |
| `available_on` | timestamp | Unix epoch timestamp indicating when funds become available for payout. |
| `created` | timestamp | Unix epoch timestamp indicating when Stripe generated the ledger event. |
| `currency` | string | Lowercase three-letter currency code such as `usd`. |
| `fee` | integer | Total processing fee Stripe deducts, in the smallest currency unit. |
| `fee_details` | array of objects | Granular breakdown of charges. Includes Stripe processing percentages and app fees. |
| `net` | integer | Net ledger impact calculated as `amount` minus `fee`. |
| `reporting_category` | string | Accounting classification bucket, including `charge`, `refund`, or `payout`. |
| `source` | string | Identifier of the originating resource (`ch_`, `re_`, `po_`). Expandable into the full object. |
| `status` | string | Settlement state. Values are `available` or `pending`. |

## Error responses

| HTTP Status | Error Type | Code | Resolution |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | Verify that the `txn_` ID exists in your current environment (live vs test mode). |

`404: Not Found`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such balance transaction: txn_invalid9999",
    "param": "id"
  }
}
```

## Idempotency and reconciliation

- Idempotency doesn't apply to read operations.
- For financial reconciliation, calculate total net settlements by summing `net` across transactions rather than tracking charges directly.

## Related endpoints

- [Retrieve the balance](./obtain-balance.md). View aggregate settled and pending currency amounts.
- [Money flow concept](../concepts/money-flow.md). Detailed breakdown of fee calculations and settlement timelines.
