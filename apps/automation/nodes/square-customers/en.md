---
node_id: "square-customers"
title: "Square Customers"
description: "List, search, create, retrieve, update, or delete Square customer profiles."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-11-26"
author: "Fusion Team"
tags: [square, customers, profiles, integration]
related_nodes:
  - square-orders
  - square-payments
---

<!-- SECTION: overview -->
# Square Customers

> **Category:** Peer-only Integrations | **Type:** Action Node

Manage Square customer profiles: list, search by email or phone, create, retrieve, update, and delete. The node returns the Square API response directly. Use a Sandbox token when developing workflows that change customer records.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Required | Default | What to enter |
|-------|----------|---------|---------------|
| `operation` | No | `listCustomers` | `listCustomers`, `searchCustomers`, `createCustomer`, `getCustomer`, `updateCustomer`, or `deleteCustomer`. |
| `accessToken` | At runtime | — | Square access token; an incoming object may supply `accessToken`, `access_token`, or `token`. |
| `sandbox` | No | `false` | `true` for Sandbox; `false` for production. An incoming boolean `sandbox` overrides this field. |
| `customerId` | For get, update, delete | — | Customer ID. |
| `requestBody` | For create, update | — | JSON **string** containing customer fields accepted by Square. |
| `query` | No | — | Email address or phone number for `searchCustomers`; if omitted, Square receives an unfiltered search. |
| `limit` | No | — | Page size for list/search. |
| `cursor` | No | — | Cursor from a previous list/search response. |

### Operations

| Operation | Request sent | Result |
|-----------|--------------|--------|
| `listCustomers` | `GET /v2/customers` | Customer list and possible `cursor`. |
| `searchCustomers` | `POST /v2/customers/search` | Customers matching a fuzzy email or phone filter. |
| `createCustomer` | `POST /v2/customers` | Newly created customer. |
| `getCustomer` | `GET /v2/customers/{customerId}` | One customer. |
| `updateCustomer` | `PUT /v2/customers/{customerId}` | Updated customer. |
| `deleteCustomer` | `DELETE /v2/customers/{customerId}` | Square's delete response; an empty response becomes `{}`. |

For `searchCustomers`, a query beginning with `+` or resembling a phone number becomes a fuzzy `phone_number` filter; other text becomes a fuzzy `email_address` filter. This node does not support an arbitrary Square search query. See Square's [customer search guide](https://developer.squareup.com/docs/customers-api/use-the-api/search-customers).

The node sends `Square-Version: 2021-08-18`. If a linked Square reference shows different fields, compare against that API version. Keep `accessToken` in a platform secret and remove it from exported workflows.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Configured values take precedence over incoming fields. An object can supply `customerId` (also `customer_id`, `customer.id`, or `id`), `query` (also `search` or `q`), and `requestBody` (also `body`; an incoming `data` object is serialized). For create/update, an incoming object with a customer field such as `given_name` or `email_address` can be serialized as the request body when no explicit body is set. A plain string becomes the ID for get/update/delete, or the query for search.

| Output | Content |
|--------|---------|
| `success` | Raw Square JSON, usually `customers`, `customer`, or `{}` for an empty delete response. |
| `error` | Missing ID/body/token, invalid JSON, network failure, or Square API error. |

The node performs one list/search request per run. Use a returned `cursor` to fetch another page.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Example Workflow

**List customers:** Manual Trigger → Square Customers (`listCustomers`) → Log. Add your Square access token and choose the matching Sandbox or production environment before running. The Log node displays the returned customers and any pagination cursor.

```fusion-workflow
src: example.workflow.json
title: List Square customers
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| `accessToken is required` or HTTP 401 | Supply a token for the selected environment. |
| `customerId is required` | Set an ID for get, update, or delete. |
| `requestBody is required` | Set JSON for create/update, or pass customer fields in the input object. |
| Search returns no results | Check whether `query` was interpreted as a phone number or email address. |
| HTTP 403 | Check customer read/write permissions for the selected operation. |
| HTTP 429 | Reduce request frequency and retry later. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Square Orders](/docs/square-orders) – Connect a customer to order workflows.
- [Square Payments](/docs/square-payments) – Review payment activity separately.

<!-- /SECTION: related -->
