---
node_id: "square-payments"
title: "Square Payments"
description: "List and retrieve Square payments, or create a payment from a Square API request body."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-11-26"
author: "Fusion Team"
tags: [square, payments, transactions, integration]
related_nodes:
  - square-locations
  - square-orders
  - square-refunds
---

<!-- SECTION: overview -->
# Square Payments

> **Category:** Peer-only Integrations | **Type:** Action Node

Use this node to list payments, look up one payment, or submit a new payment to Square. It sends requests to the Square Payments API and returns Square's response without reshaping it.

### Before you start

1. Create or select an application in the Square Developer Console and obtain an access token for the environment you will use.
2. Start with **Sandbox**. Set `sandbox` to `true` and use a Sandbox token. Production is the default when `sandbox` is `false`.
3. Give the token the Square permissions needed for the selected operation. Store it in a secret rather than in a shared workflow export.

Creating a payment moves money in production. Test the request in Sandbox before switching environments. The node does not create a payment source or an idempotency key for you.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Required | Default | What to enter |
|-------|----------|---------|---------------|
| `operation` | No | `listPayments` | `listPayments`, `getPayment`, or `createPayment`. |
| `accessToken` | At runtime | — | Square access token for the selected environment. It can also come from the incoming object as `accessToken`, `access_token`, or `token`. |
| `sandbox` | No | `false` | `true` for Square Sandbox; `false` for production. An incoming boolean `sandbox` overrides this field. |
| `paymentId` | For `getPayment` | — | Payment ID to retrieve. |
| `requestBody` | For `createPayment` | — | JSON **string** containing the Square CreatePayment request. |
| `limit` | No | — | Page size for `listPayments`. |
| `cursor` | No | — | Cursor from a previous `listPayments` response. |

### Operations

| Operation | Request sent | Result |
|-----------|--------------|--------|
| `listPayments` | `GET /v2/payments` | Square payment list and any next-page `cursor`. |
| `getPayment` | `GET /v2/payments/{paymentId}` | A `payment` object. |
| `createPayment` | `POST /v2/payments` | The newly created `payment` object. |

For `createPayment`, supply the fields required by Square, including `source_id`, a unique `idempotency_key`, and `amount_money` where applicable. Amounts are in the currency's smallest unit. The node checks that `requestBody` is valid JSON; Square validates its payment fields.

```json
{
  "source_id": "SANDBOX_SOURCE_ID",
  "idempotency_key": "UNIQUE_REQUEST_KEY",
  "amount_money": { "amount": 1000, "currency": "USD" }
}
```

See Square's [Create payment reference](https://developer.squareup.com/reference/square/payments-api/create-payment) for current request requirements.

The node sends `Square-Version: 2021-08-18`. If a linked Square reference shows different fields, compare against that API version. Keep `accessToken` in a platform secret and remove it from exported workflows.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

The incoming object can provide `paymentId` (also `payment_id`, `payment.id`, or `id`) and `requestBody` (also `body`; an incoming `data` object is JSON-serialized). Configured values take precedence. For `getPayment`, a plain string input is treated as the payment ID. The operation is selected in the node configuration.

| Output | Content |
|--------|---------|
| `success` | Raw Square JSON, such as `{ "payments": [...] }` or `{ "payment": {...} }`. |
| `error` | Missing inputs, invalid JSON, network failures, or Square API errors. |

Use the `cursor` returned by a list response to request the next page; the node does not fetch all pages automatically.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Example Workflow

**List payments:** Manual Trigger → Square Payments (`listPayments`) → Log. Add your Square access token and choose the matching Sandbox or production environment before running. The Log node displays the Square response, including `payments` and a pagination `cursor` when available.

```fusion-workflow
src: example.workflow.json
title: List Square payments
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| `accessToken is required` or HTTP 401 | Add a token and make sure its Sandbox/production environment matches `sandbox`. |
| HTTP 403 | Check the Square permissions granted to the token. |
| `paymentId is required` | Set `paymentId` or pass it from the previous node. |
| `Invalid JSON in requestBody` | Enter a JSON string, not JavaScript or an unquoted object. |
| Square rejects `createPayment` | Check `source_id`, `idempotency_key`, `amount_money`, currency, and the returned Square error. |
| HTTP 429 | Reduce request frequency and retry later. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Square Locations](/docs/square-locations) – Find a location ID.
- [Square Orders](/docs/square-orders) – Inspect an order associated with a payment.
- [Square Refunds](/docs/square-refunds) – Refund an existing payment.

<!-- /SECTION: related -->
