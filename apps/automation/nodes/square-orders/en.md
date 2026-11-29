---
node_id: "square-orders"
title: "Square Orders"
description: "Search orders, retrieve an order, or create a new Square order."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-11-26"
author: "Fusion Team"
tags: [square, orders, sales, integration]
related_nodes:
  - square-locations
  - square-catalog
  - square-payments
---

<!-- SECTION: overview -->
# Square Orders

> **Category:** Peer-only Integrations | **Type:** Action Node

Search orders at one or more Square locations, retrieve an order by ID, or create a new order. The node returns Square's response without reshaping it. Creating an order does **not** charge a customer; use the appropriate payment flow separately.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Required | Default | What to enter |
|-------|----------|---------|---------------|
| `operation` | No | `listOrders` | `listOrders`, `getOrder`, or `createOrder`. |
| `accessToken` | At runtime | — | Square access token; an incoming object may supply `accessToken`, `access_token`, or `token`. |
| `sandbox` | No | `false` | `true` for Sandbox; `false` for production. An incoming boolean `sandbox` overrides this field. |
| `orderId` | For `getOrder` | — | Order ID to retrieve. |
| `locationId` | No | — | A single location to search for `listOrders`. If absent, the node looks up active locations and searches the first ten. |
| `requestBody` | For `createOrder` | — | JSON **string** containing the Square CreateOrder request. |
| `limit` | No | — | Page size for `listOrders`. |
| `cursor` | No | — | Cursor from a previous `listOrders` response. |

### Operations

| Operation | Request sent | Result |
|-----------|--------------|--------|
| `listOrders` | `POST /v2/orders/search` | Orders for the chosen location(s), plus possible `cursor`. |
| `getOrder` | `GET /v2/orders/{orderId}` | One `order`. |
| `createOrder` | `POST /v2/orders` | The created `order`. |

If `locationId` is omitted for `listOrders`, the node first calls `GET /v2/locations`, filters for `ACTIVE`, and takes at most ten IDs. An explicit `locationId` avoids this extra call. If there are no active locations, listing fails. The node does not fetch subsequent pages automatically.

A `createOrder` body must follow Square's API format. For example, it typically contains an `order` with `location_id` and `line_items`; use a unique `idempotency_key` when applicable. The node checks JSON syntax, while Square validates the contents. See the [Create order reference](https://developer.squareup.com/reference/square/orders/create-order).

The node sends `Square-Version: 2021-08-18`. If a linked Square reference shows different fields, compare against that API version. Keep `accessToken` in a platform secret and remove it from exported workflows.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

An incoming object can provide `orderId` (also `order_id`, `order.id`, or `id`), `locationId` (also `location_id` or `location.id`), and `requestBody` (also `body`; an incoming `data` object is serialized). A plain string becomes `orderId` for `getOrder`. Configured values take precedence.

| Output | Content |
|--------|---------|
| `success` | Raw Square JSON, such as `{ "orders": [...] }` or `{ "order": {...} }`. |
| `error` | Missing fields, invalid JSON, no active location for a search, network failure, or Square API error. |

A list response can contain a `cursor`; pass it back to retrieve the next page.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Example Workflow

**List orders:** Manual Trigger → Square Orders (`listOrders`) → Log. Add your Square access token and choose the matching Sandbox or production environment before running. When `locationId` is empty, the node looks up active locations for the search. The Log node displays any returned orders and pagination cursor.

```fusion-workflow
src: example.workflow.json
title: List Square orders
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| `accessToken is required` or HTTP 401 | Supply a token for the selected environment. |
| `orderId is required` | Set `orderId` for `getOrder`. |
| `locationId is required for listOrders` | Supply a location ID, or check whether the account has active locations. |
| `Invalid JSON in requestBody` | Correct the JSON string for `createOrder`. |
| HTTP 403 | Check order and, for automatic location discovery, location-read permissions. |
| HTTP 429 | Reduce request frequency and retry later. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Square Locations](/docs/square-locations) – Find an active location ID.
- [Square Catalog](/docs/square-catalog) – Look up items for an order.
- [Square Payments](/docs/square-payments) – Process a payment separately.

<!-- /SECTION: related -->
