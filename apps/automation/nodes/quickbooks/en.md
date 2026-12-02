---
node_id: "quickbooks"
title: "QuickBooks Online"
description: "Automate accounts, bills, customers, employees, estimates, invoices, items, payments, purchases, transactions, financial reports, and vendors via the QuickBooks Online API v3."
category: "business-and-commerce"
subcategory: "accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-02"
author: "Fusion Team"
tags:
  - quickbooks
  - accounting
  - invoices
  - customers
  - reports
  - erp
  - api
related_nodes:
  - function
  - if
  - http-request
  - log
---

<!-- SECTION: overview -->
# QuickBooks Online

> **Category:** Business & Commerce&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Connect to **QuickBooks Online (QBO) API v3** (`https://quickbooks.api.intuit.com` for Production or `https://sandbox-quickbooks.api.intuit.com` for Sandbox) to automate accounting entities, custom Intuit Query Language (IQL) queries, and financial reports.

### Use Cases

- **Customer & Invoice Automation:** Create customers (`Create`), issue and email invoices (`Create` → `Send`), or void cancelled invoices (`Void`)
- **Financial Reporting:** Pull `ProfitAndLoss`, `BalanceSheet`, `TrialBalance`, or `GeneralLedger` reports by `dateMacro` or custom date range
- **Accounting Sync & Queries:** Paginate records with `GetAll` (`limit`, `offset`, `queryFilter`) or run custom SQL-like queries via `ExecuteQuery`

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection & Routing Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessToken` | `string` | ✅ Yes | — | QuickBooks OAuth 2.0 Bearer access token (expires every 60 minutes). Supports expressions. |
| `realmId` | `string` | ✅ Yes | — | QuickBooks Company ID (Realm ID). Supports expressions. |
| `sandbox` | `boolean` | ❌ No | `false` | When `true`, routes requests to `sandbox-quickbooks.api.intuit.com`. Keep `false` for Production. |
| `resource` | `enum` | ✅ Yes | `Account` | Target entity or service: `Account`, `Bill`, `Customer`, `Employee`, `Estimate`, `Invoice`, `Item`, `Payment`, `Purchase`, `Transaction`, `Vendor`, `Report`, or `HttpRequest`. |
| `action` | `enum` | ✅ Yes | `GetAll` | Operation to execute: `GetAll`, `Get`, `Create`, `Update`, `Delete`, `Send`, `Void`, `Report`, or `ExecuteQuery`. |
| `operation` | `enum` | ❌ No | — | Legacy operation selector (`getInvoices`, `createInvoice`, `getCustomers`, `createCustomer`, `getAccounts`). Leave empty / unset (`useResourceAction`) to use `resource` + `action`. |

### Supported Actions by Resource

| Resource | Supported Actions |
|----------|-------------------|
| `Account`, `Customer`, `Employee`, `Item`, `Vendor` | `GetAll`, `Get`, `Create`, `Update` |
| `Bill`, `Purchase` | `GetAll`, `Get`, `Create`, `Update`, `Delete` |
| `Estimate` | `GetAll`, `Get`, `Create`, `Update`, `Delete`, `Send` |
| `Invoice` | `GetAll`, `Get`, `Create`, `Update`, `Send`, `Void` |
| `Payment` | `GetAll`, `Get`, `Create`, `Update`, `Delete`, `Void` |
| `Transaction` | `GetAll` (via `reports/TransactionList`) |
| `Report` | `Report` |
| `HttpRequest` | `ExecuteQuery` |

### Action-Specific Parameters

| Parameter | Type | Used In | Default | Description |
|-----------|------|---------|---------|-------------|
| `entityId` | `string` | `Get`, `Update`, `Delete`, `Send`, `Void` | — | Record `Id` to target. |
| `syncToken` | `string` | `Update`, `Delete`, `Void` | — | Optimistic concurrency `SyncToken` from the latest `Get` / `Create` / `Update` response. |
| `limit` | `number` | `GetAll` | `20` | Maximum records to return (`1`–`1000`). |
| `offset` | `number` | `GetAll` | `1` | 1-based starting position (`STARTPOSITION`). |
| `queryFilter` | `string` | `GetAll` | — | Optional SQL `WHERE` filter (e.g., `Active = true`). |
| `query` | `string` | `ExecuteQuery`, `HttpRequest` | — | Raw QuickBooks IQL query (e.g., `SELECT * FROM Customer MAXRESULTS 5`). |
| `reportName` | `enum` | `Report` | `BalanceSheet` | `BalanceSheet`, `ProfitAndLoss`, `GeneralLedger`, `TrialBalance`, `CustomerSales`, `ItemSales`, `VendorExpenses`, or `TransactionList`. |
| `dateMacro` | `string` | `Report` | — | Date macro such as `Today`, `This Month`, or `This Fiscal Year`. |
| `startDate` / `endDate` | `string` | `Report` | — | Custom report window (`YYYY-MM-DD`). |
| `sendToEmail` | `string` | `Send` | — | Optional recipient email override for `Invoice` or `Estimate`. |
| `data` | `string` | `Create`, `Update` | — | Raw JSON payload string (merged with convenience fields below). |

### Convenience Fields (`Create` / `Update`)

- **Customers / Vendors / Employees:** `displayName`, `email`, `phone`
- **Accounts / Items:** `name`, `accountType` (for `Account`), `itemRef` (for `Item`)
- **Invoices / Estimates:** `customerRef`, `docNumber`, `dueDate`, `lineItems` (JSON array), or `amount` + `itemRef` (auto-builds a `SalesItemLineDetail` line)
- **Bills / Purchases:** `vendorRef`, `accountRef`, `docNumber`, `dueDate` (Bills), `lineItems`, or `amount` + `accountRef` (for Bills)
- **Payments:** `customerRef`, `accountRef`, `amount`

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Trigger or upstream payload. All QuickBooks parameters support dynamic expressions (e.g., `{{input.id}}`, `{{input.SyncToken}}`). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Normalized response with `success: true`, `resource`/`action`, `data`, and convenience fields (`id`, `pagination`, `summary`, `deleted`, `voided`, `sent`) |
| `error` | `Error` | Emitted on validation errors, expired/invalid OAuth tokens (`401`), stale `SyncToken` conflicts, or QuickBooks API errors |

### Output Examples (`success`)

**`GetAll` (`Customer`):**
```json
{
  "success": true,
  "resource": "Customer",
  "action": "GetAll",
  "data": [
    {
      "Id": "58",
      "SyncToken": "1",
      "DisplayName": "Abdelkhalek Client 7964",
      "Active": true
    }
  ],
  "pagination": {
    "totalCount": 1,
    "offset": 1,
    "limit": 5
  }
}
```

**`Delete` (`Estimate`):**
```json
{
  "success": true,
  "resource": "Estimate",
  "action": "Delete",
  "deleted": true,
  "id": "156",
  "data": {
    "domain": "QBO",
    "status": "Deleted",
    "Id": "156"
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
title: Delete a QuickBooks Online Estimate by ID and SyncToken
```

### How It Works

1. **Manual Trigger** starts the workflow.
2. **QuickBooks Online** sends a `Delete` request for `Estimate` `Id: "156"` with `SyncToken: "0"` to the Sandbox API (`sandbox: true`).
3. **Log** outputs `{ "success": true, "deleted": true, "id": "156" }`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `QuickBooks error [3200]: message=AuthenticationFailed; errorCode=003200; statusCode=401`

**Cause:** QuickBooks OAuth 2.0 `accessToken` has expired (tokens are valid for 60 minutes), or `sandbox` does not match the token's environment.

**Solution:** Refresh your OAuth 2.0 `accessToken` in the Intuit OAuth Playground (or your token refresh flow) and ensure `sandbox` is `true` for Sandbox companies and `false` for Production.

#### `Validation Error: syncToken is required for Update, Delete, and Void operations`

**Cause:** `Update`, `Delete`, or `Void` was called without `syncToken`, or with an outdated `syncToken` after the record was modified.

**Solution:** Pass the latest `SyncToken` returned by `Get`, `Create`, or `Update` (e.g., `{{input.data.SyncToken}}`).

#### `Resource` and `Action` seem ignored

**Cause:** The legacy `operation` dropdown is set to a legacy value (`getInvoices`, `createInvoice`, etc.).

**Solution:** Clear `operation` (or keep it on `useResourceAction`) so `resource` and `action` control execution.

### Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `QuickBooks error [3200]` (`401`) | Expired or invalid `accessToken`, or Sandbox/Prod mismatch | Refresh `accessToken` and verify `sandbox` flag |
| `Unsupported action '...' for resource '...'` | Action is not supported for the chosen entity (e.g., `Delete` on `Customer`) | Check the **Supported Actions by Resource** table |
| `Validation Error: Invoice requires lineItems...` | Missing `lineItems` or `amount` + `itemRef` on `Create` | Provide `lineItems` JSON or both `amount` and `itemRef` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) – Build dynamic `lineItems` JSON or extract `Id` and `SyncToken`
- [If](/docs/if) – Branch workflows based on invoice `Balance` or `EmailStatus`
- [HTTP Request](/docs/http-request) – Call custom Intuit QuickBooks REST endpoints
- [Log](/docs/log) – Inspect QuickBooks API responses and reports

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-02 | Updated documentation covering all 13 resources, 9 actions, `SyncToken` handling, financial reports, and example workflow |

<!-- /SECTION: changelog -->
