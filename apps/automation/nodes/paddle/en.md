---
node_id: "paddle"
title: "Paddle"
description: "Manage products, prices, customers, subscriptions, transactions, and discounts via the Paddle Billing API."
category: "business-and-commerce"
subcategory: "billing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-02"
author: "Fusion Team"
tags:
  - paddle
  - billing
  - subscriptions
  - payments
  - discounts
  - saas
  - api
related_nodes:
  - function
  - if
  - http-request
  - log
---

<!-- SECTION: overview -->
# Paddle

> **Category:** Business & Commerce&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Automate SaaS billing and subscription management using the **Paddle Billing API** (`https://api.paddle.com` for Live or `https://sandbox-api.paddle.com` for Sandbox). Supports querying products, prices, customers, subscriptions, and transactions, as well as canceling or rescheduling subscriptions and creating/updating discount coupons.

### Use Cases

- **Subscription Lifecycle Automation:** List active subscriptions (`listSubscriptions`), inspect details (`getSubscription`), reschedule next billing (`rescheduleSubscription`), or cancel (`cancelSubscription`)
- **Promotional Campaigns:** Programmatically create percentage or flat-amount coupons (`createDiscount`) and update existing discounts (`updateDiscount`)
- **Revenue & Catalog Sync:** Pull products (`listProducts`), pricing plans (`listPrices`), customers (`listCustomers`), and transactions (`listTransactions`) into downstream analytics or CRM workflows

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Common Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | Paddle API Bearer token (`pdl_live_...` for Live, or `pdl_sdbx_...` for Sandbox). Supports expressions. |
| `sandbox` | `boolean` | ❌ No | `false` | When `true`, routes requests to `https://sandbox-api.paddle.com`. Keep `false` for `pdl_live_...` tokens. |
| `operation` | `enum` | ✅ Yes | `listProducts` | The Paddle Billing operation to execute (see **Supported Operations** below). |

### Conditional Parameters

| Parameter | Type | Required | Default | Shown For | Description |
|-----------|------|----------|---------|-----------|-------------|
| `id` | `string` | ✅ Yes | — | All `get*`, `cancelSubscription`, `rescheduleSubscription`, `updateDiscount` | Resource ID (`pro_...`, `pri_...`, `ctm_...`, `sub_...`, `txn_...`, or `dsc_...`). |
| `perPage` | `number` | ❌ No | `10` | All `list*` operations | Maximum number of records to return per page. |
| `description` | `string` | Conditional | — | `createDiscount`, `updateDiscount` | Coupon or discount description (required for `createDiscount`). |
| `amount` | `string` | Conditional | — | `createDiscount`, `updateDiscount` | Discount value, e.g., `"20"` for 20% or `"1000"` for $10.00 (required for `createDiscount`). |
| `discountType` | `enum` | ❌ No | `percentage` | `createDiscount`, `updateDiscount` | Calculation mode: `percentage` or `flat`. |
| `nextBilledAt` | `string` | ✅ Yes | — | `rescheduleSubscription` | New next payment date in ISO/RFC 3339 format (e.g., `2026-11-15T00:00:00Z`). |

### Supported Operations

| Group | Operations |
|-------|------------|
| **Products** | `listProducts`, `getProduct` |
| **Prices (Plans)** | `listPrices`, `getPrice` |
| **Customers** | `listCustomers`, `getCustomer` |
| **Subscriptions** | `listSubscriptions`, `getSubscription`, `cancelSubscription`, `rescheduleSubscription` |
| **Transactions** | `listTransactions`, `getTransaction` |
| **Discounts (Coupons)** | `listDiscounts`, `getDiscount`, `createDiscount`, `updateDiscount` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Trigger or upstream payload. Parameters use node settings (with expression support on `apiKey`, `id`, `perPage`, `description`, `amount`, and `nextBilledAt`). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Raw JSON response from Paddle (`data` array/object and `meta` with `request_id` and `pagination`) |
| `error` | `Error` | Emitted on missing/invalid parameters, authentication errors, or Paddle API errors |

### Output Example (`success`)

```json
{
  "data": [
    {
      "id": "pro_01m3rfreedgactrqw8dxx1fyf8",
      "name": "Fusion Starter Plan",
      "tax_category": "standard",
      "type": "standard",
      "status": "active",
      "created_at": "2026-09-30T06:24:16.845Z",
      "updated_at": "2026-09-30T06:24:16.845Z"
    }
  ],
  "meta": {
    "request_id": "5d54617e-1359-43cb-a554-18eaa4617df8",
    "pagination": {
      "per_page": 10,
      "next": "https://sandbox-api.paddle.com/products?after=pro_01m3rfreedgactrqw8dxx1fyf8&per_page=10",
      "has_more": false,
      "estimated_total": 1
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List transactions in Paddle Sandbox and log the result
```

### How It Works

1. **Manual Trigger** starts the workflow.
2. **Paddle** executes `listTransactions` against `https://sandbox-api.paddle.com` (`sandbox: true`).
3. **Log** prints the returned `data` and `meta.pagination` objects to the console.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Paddle error (401): You aren't authenticated` or token rejected

**Cause:** Using a Sandbox token (`pdl_sdbx_...`) with `sandbox: false`, or a Live token (`pdl_live_...`) with `sandbox: true`.

**Solution:** Enable `sandbox: true` for `pdl_sdbx_...` keys and `sandbox: false` for `pdl_live_...` keys.

#### `Missing required parameter 'id'`

**Cause:** A single-entity operation (`getProduct`, `getDiscount`, `updateDiscount`, `cancelSubscription`, etc.) was selected without providing `id`.

**Solution:** Supply the corresponding Paddle resource ID (`pro_...`, `pri_...`, `ctm_...`, `sub_...`, `txn_...`, or `dsc_...`).

### Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `Validation Error: 'apiKey' is required` | Missing Paddle API token | Enter your `pdl_live_...` or `pdl_sdbx_...` key |
| `Paddle error (401/403)` | Invalid token or Sandbox/Live mismatch | Verify token permissions and `sandbox` toggle |
| `Paddle error (404)` | Resource ID does not exist in the selected environment | Check the ID and ensure `sandbox` matches where it was created |
| `Paddle error (400)` | Invalid request body (e.g., invalid `nextBilledAt` date or `amount`) | Check RFC 3339 date format and numeric string values |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) – Parse Paddle `data` arrays or compute discount rules
- [If](/docs/if) – Branch workflows based on subscription `status` or transaction totals
- [HTTP Request](/docs/http-request) – Call additional Paddle Billing endpoints
- [Log](/docs/log) – Inspect Paddle API responses during workflow testing

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-02 | Updated documentation covering all 16 Paddle Billing operations, Sandbox/Live routing, and example workflow |

<!-- /SECTION: changelog -->
