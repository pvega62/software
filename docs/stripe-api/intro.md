# Introduction to the Stripe API

> Learn the Stripe API: money movement, request authentication, versioning, and error reporting.

The Stripe API moves money between customers, your platform, and your bank account. Every endpoint in this reference operates on one shared set of objects. Read this page before you send your first request.

All endpoints share one base address: `https://api.stripe.com`.

## The payment object model

A payment leaves a trail of five objects. Follow them from checkout and you reach your bank account. Each object records one stage, so you can audit the whole path later.

| Object | ID prefix | Role |
|---|---|---|
| `Customer` | `cus_` | Stores the payer, saved payment methods, and billing history. Optional for one-time payments. |
| `PaymentIntent` | `pi_` | Tracks one attempt to collect a payment. Holds the amount, currency, and current status. |
| `Charge` | `ch_` | Records the money movement against a payment method. A successful PaymentIntent produces one Charge. |
| `BalanceTransaction` | `txn_` | Records the effect of a Charge, refund, or payout on your balance, including the fee. |
| `Payout` | `po_` | Moves settled balance to your bank account on the payout schedule. |

```mermaid
flowchart TD
    A["Customer"] -->|"Payment method"| B["PaymentIntent"]
    B -->|"Confirms"| C["Charge"]
    C -->|"Gross"| D["Balance"]
    C -->|"Fees"| E["Balance transaction"]
    E -.->|"Net"| D
    D -->|"Payout"| F["Bank account"]
```

A payment starts as an intent. The PaymentIntent records the amount and the status until a payment method confirms it. Confirmation creates a Charge and moves the money. A BalanceTransaction then records the gross amount, the Stripe fee, and the net amount. Settled funds appear in the balance and leave through a Payout.

[How money moves through Stripe](https://pvega62.github.io/software/docs/stripe-api/concepts/money-flow.md) walks through each stage with a worked example, including declines, refunds, and disputes.

## Conventions

Request and response bodies follow the same conventions across the platform. Code samples in this reference rely on them.

| Convention | Rule | Example |
|---|---|---|
| Amounts | Integer in the smallest currency unit. Never a decimal. | `2120` charges \$21.20 in USD. |
| Timestamps | Unix time in seconds, UTC. | `1754447247` |
| Currency | Lowercase ISO 4217 code. | `usd`, `eur`, `jpy` |
| Field names | `snake_case`. | `payment_method_types` |
| Object type | Every response repeats its type in `object`. | `"object": "payment_intent"` |
| Nullability | An unset or empty field returns `null`. The field itself remains. | `"customer": null` |

:::note
A zero-decimal currency such as JPY takes the amount as a whole unit. `1000` charges ¥1,000, not ¥10.00.
:::

## Authentication at a glance

Send a secret API key with every request, as the Basic auth username with an empty password. Test keys begin with `sk_test_` and live keys begin with `sk_live_`. A secret key grants full account permissions, so send it from server code only.

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:"
```

[Authentication and key management](https://pvega62.github.io/software/docs/stripe-api/concepts/authentication.md) covers restricted keys and rotation. It also shows where to store a key without exposing it.

## Test mode and live mode

Each account has two independent environments. Objects you create in test mode never move real money.

| Mode | Key prefix | Data | Use for |
|---|---|---|---|
| Test | `sk_test_` | Separate from live data | Development, automated tests, demos |
| Live | `sk_live_` | Real charges and payouts | Production |

Test mode maps card numbers to specific outcomes, including a decline and a failed authentication. [Test mode and test cards](https://pvega62.github.io/software/docs/stripe-api/concepts/test-mode.md) lists the cards this reference uses in its examples.

## Errors at a glance

Failures return a JSON envelope with a stable `type` and a human-readable `message`. A `code` and a `param` narrow the cause further.

```json
{
  "error": {
    "code": "parameter_invalid_integer",
    "doc_url": "https://stripe.com/docs/error-codes/parameter-invalid-integer",
    "message": "Invalid integer: 21.20",
    "param": "amount",
    "type": "invalid_request_error"
  }
}
```

| HTTP status | Error type | Typical cause |
|---|---|---|
| `400` | `invalid_request_error` | A parameter is missing, malformed, or out of range. |
| `401` | `invalid_request_error` | The key is missing, revoked, or belongs to another account. |
| `402` | `card_error` | The issuer declined the charge. |
| `403` | `invalid_request_error` | The key lacks permission for this resource. |
| `404` | `invalid_request_error` | The object doesn't exist in this mode. |
| `429` | `rate_limit_error` | The key exceeded its request rate. |

[Errors and retries](https://pvega62.github.io/software/docs/stripe-api/concepts/errors.md) maps every error type to a recovery step and explains which failures are safe to retry.

## API versions

Stripe pins an API version to your account. Requests without a `Stripe-Version` header use that pinned version, so a server upgrade never changes your response shapes without warning. Override the version per request while you test a change.

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Stripe-Version: 2024-06-20"
```

[API versioning and upgrades](https://pvega62.github.io/software/docs/stripe-api/concepts/versioning.md) walks through the upgrade. It also explains what the pin protects.

## Make retries safe with idempotency

A network timeout leaves you unsure whether Stripe processed the request. Send an `Idempotency-Key` header on every `POST` and repeat the same key on the retry. Stripe returns the original result instead of charging twice.

[Idempotent requests](https://pvega62.github.io/software/docs/stripe-api/concepts/idempotency.md) explains how to pick a key and how long Stripe stores the result. It also covers the error you get when you reuse a key with new parameters.

## Reference layout

- **Concepts.** These pages explain the shared behavior behind every endpoint. Start here.
- **Quickstart.** [Accept a card payment](https://pvega62.github.io/software/docs/stripe-api/quickstart/accept-a-payment.md) and [Handle payment webhooks](https://pvega62.github.io/software/docs/stripe-api/quickstart/handle-webhooks.md) build a working integration from the concepts.
- **Endpoint reference.** The balance, payment intent, and refund groups document one endpoint per page, with parameters, response attributes, and error examples.
- **Guides.** [Using Postman to connect to the Stripe API](https://pvega62.github.io/software/docs/stripe-api/using-postman.md) sets up authenticated requests without writing code.

## Next steps

- [How money moves through Stripe](https://pvega62.github.io/software/docs/stripe-api/concepts/money-flow.md) for the object lifecycle.
- [Authentication and key management](https://pvega62.github.io/software/docs/stripe-api/concepts/authentication.md) for a first key.
- [Accept a card payment](https://pvega62.github.io/software/docs/stripe-api/quickstart/accept-a-payment.md) for the end-to-end flow.
- [Idempotent requests](https://pvega62.github.io/software/docs/stripe-api/concepts/idempotency.md) and [Errors and retries](https://pvega62.github.io/software/docs/stripe-api/concepts/errors.md) to harden the integration.
