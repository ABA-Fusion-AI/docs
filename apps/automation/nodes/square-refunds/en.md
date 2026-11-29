---
node_id: "square-refunds"
title: "Square Refunds"
description: "List, retrieve, or create refunds for Square payments."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-11-26"
author: "Fusion Team"
tags: [square, refunds, payments, integration]
related_nodes:
  - square-payments
  - square-orders
---

<!-- SECTION: overview -->
# Square Refunds

> **Category:** Peer-only Integrations | **Type:** Action Node

List refunds, look up a refund by ID, or submit a refund for a payment. The node returns Square's JSON response. A refund created in production can return money to a customer, so use Sandbox for your first tests.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Required | Default | What to enter |
|-------|----------|---------|---------------|
| `operation` | No | `listRefunds` | `listRefunds`, `getRefund`, or `createRefund`. |
| `accessToken` | At runtime | — | Square access token; an incoming object may supply `accessToken`, `access_token`, or `token`. |
| `sandbox` | No | `false` | `true` for Sandbox; `false` for production. An incoming boolean `sandbox` overrides this field. |
| `refundId` | For `getRefund` | — | Refund ID to retrieve. |
| `requestBody` | For `createRefund`, unless built from input | — | JSON **string** containing a Square RefundPayment request. |
| `limit` | No | — | Page size for `listRefunds`. |
| `cursor` | No | — | Cursor from a previous `listRefunds` response. |

### Operations

| Operation | Request sent | Result |
|-----------|--------------|--------|
| `listRefunds` | `GET /v2/refunds` | Refund list and possible next-page `cursor`. |
| `getRefund` | `GET /v2/refunds/{refundId}` | One refund. |
| `createRefund` | `POST /v2/refunds` | Submitted refund. |

For `createRefund`, you can supply a full `requestBody` containing `idempotency_key`, `payment_id`, and `amount_money`. Alternatively, pass an incoming object with `paymentId` (or `payment_id` / `payment.id`), a positive integer `amount` in the smallest currency unit, and `currency`. In that path, the node builds the body and generates an idempotency key. Optional `reason` defaults to `Workflow refund`.

```json
{
  "paymentId": "PAYMENT_ID",
  "amount": 500,
  "currency": "USD",
  "reason": "Customer request"
}
```

The node does not automatically retry a failed refund. If you supply your own `requestBody`, manage its idempotency key yourself. See Square's [Refund payment reference](https://developer.squareup.com/reference/square/refunds/refund-payment).

The node sends `Square-Version: 2021-08-18`. If a linked Square reference shows different fields, compare against that API version. Keep `accessToken` in a platform secret and remove it from exported workflows.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Configured values take precedence over incoming fields. For `getRefund`, a plain string input is treated as `refundId`. An object can supply `refundId`, `refund_id`, `refund.id`, or `id`. For `createRefund`, an incoming `requestBody`, `body`, or `data` object can supply the full body.

| Output | Content |
|--------|---------|
| `success` | Raw Square JSON, such as `{ "refunds": [...] }` or `{ "refund": {...} }`. |
| `error` | Missing fields, invalid JSON, invalid amount/currency in the generated-body path, network failure, or Square API error. |

A list response can include a `cursor`. Pass it back to fetch the next page.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Example Workflow

**List refunds:** Manual Trigger → Square Refunds (`listRefunds`, its default operation) → Log. Add your Square access token and choose the matching Sandbox or production environment before running. This example only reads refunds; it does not create one.

```fusion-workflow
src: example.workflow.json
title: List Square refunds
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| `accessToken is required` or HTTP 401 | Provide the correct Sandbox or production token. |
| `refundId is required` | Set `refundId` for `getRefund`. |
| `requestBody is required` | Provide a full JSON body or the input fields needed for the generated-body path. |
| `amount must be provided as a positive safe integer` | Use an integer in the smallest currency unit, such as `500` for USD 5.00. |
| HTTP 403 | Check Square payment-write permission on the token. |
| Square rejects the refund | Confirm payment ID, refundable balance, currency, and idempotency key. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Square Payments](/docs/square-payments) – Retrieve the payment ID and amount.
- [Square Orders](/docs/square-orders) – Look up related order details.

<!-- /SECTION: related -->
