---
node_id: "stackby"
title: "Stackby"
description: "Work with a Stackby spreadsheet database: list tables, read rows, and create, update or delete a row."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-11"
author: "Fusion Team"
tags:
  - stackby
  - spreadsheet
  - database
  - no-code
  - rows
  - tables
  - airtable-alternative
  - integration
  - peer-only
related_nodes:
  - airtable
  - baserow
  - nocodb
  - google-sheets
  - function
  - http-request
---

<!-- SECTION: header -->
# Stackby

> **Category:** Peer-only Integrations | **Type:** Action Node

Read and write records in [Stackby](https://stackby.com/), a spreadsheet-database platform. List a stack's tables, fetch a table's rows, and create, update or delete a row.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Stackby** node calls the Stackby REST API, authenticating with an API key sent in the `api-key` header.

Stackby organises data as **stack → table → row**, and the node mirrors that: every operation needs a `stackId`, and all but `getTables` also need a `tableId`.

Request bodies for `createRow` and `updateRow` are written as JSON text and sent to the API **exactly as typed** — the node does not parse or validate them first.

### Key Features

- **Five operations:** List tables, read rows, create, update and delete a row
- **Raw API responses:** Results are passed through exactly as Stackby returns them
- **Expression support:** Every parameter accepts dynamic values from upstream nodes
- **Full error detail:** Failed requests include Stackby's own response body, which usually names the offending field

### Use Cases

- Append a row whenever a form is submitted
- Pull a table into a workflow for reporting or a scheduled export
- Update a record's status after a process finishes
- Mirror rows between Stackby and another database
- Discover the table IDs that other workflows need

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ❌ No | `getRows` | Which operation to run |
| `apiKey` | `string` | ✅ Yes | — | Stackby API key. Needed by **every** operation |
| `stackId` | `string` | ✅ Yes | — | Stack ID, e.g. `stzWlqu6FsJYquArSm`. Needed by **every** operation |
| `tableId` | `string` | Conditional | — | Table ID, e.g. `tbAp9uv5Rn7EKvbPMo`. Needed by every operation except `getTables` |
| `rowId` | `string` | Conditional | — | Row ID. Needed by `updateRow` and `deleteRow` |
| `requestBody` | `string` | Conditional | — | JSON text for `createRow` and `updateRow` |

All parameters support expressions.

### Operations

| Operation | Method | Endpoint | Needs |
|-----------|--------|----------|-------|
| `getTables` | `GET` | `/api/v0/tablelist/{stackId}` | `stackId` |
| `getRows` | `GET` | `/api/betav1/rowlist/{stackId}/{tableId}` | `tableId` |
| `createRow` | `POST` | `/api/betav1/rowcreate/{stackId}/{tableId}` | `tableId`, `requestBody` |
| `updateRow` | `PATCH` | `/api/betav1/rowupdate/{stackId}/{tableId}` | `tableId`, `rowId`, `requestBody` |
| `deleteRow` | `DELETE` | `/api/betav1/rowdelete/{stackId}/{tableId}?rowIds[]={rowId}` | `tableId`, `rowId` |

All requests go to `https://stackby.com`.

> `getTables` uses the older **`v0`** API, while every other operation uses **`betav1`**. This is how the node is built and needs no configuration, but it explains why `getTables` can behave differently from the rest.

### Finding the IDs

Open the stack in Stackby and read the IDs from the browser address bar, or call `getTables` to list a stack's tables with their IDs. Stack IDs start with `st`, table IDs with `tb`.

### Request Body

`createRow` and `updateRow` take their payload as JSON **text** in `requestBody`. The node sends it through untouched, so the exact shape is whatever the Stackby API expects — typically a `records` array of `field` objects:

```json
{
  "records": [
    {
      "field": {
        "Name": "Acme Corp",
        "Status": "Active",
        "Amount": 1500
      }
    }
  ]
}
```

> The node does **not** check that `requestBody` is valid JSON. Malformed text is sent as-is, and the resulting error comes back from Stackby rather than from Fusion. Use the response body in the error message to work out what went wrong.

### Updating a Row

`updateRow` needs `rowId` to be filled in, but **the value is not used in the request** — not in the URL, and not added to the body. Stackby identifies the row from the `id` inside `requestBody`.

So the ID must appear in the body as well:

```json
{
  "records": [
    {
      "id": "rwAbC123XyZ",
      "field": { "Status": "Completed" }
    }
  ]
}
```

> Setting `rowId` to one row and a different `id` in `requestBody` updates the row named in the **body**. Keep the two in step — for example `rowId: {{input.id}}` alongside the same expression inside the body.

### API Key

Create a key in Stackby under **Account → API**. Store it in Fusion's secret system and reference it:

```json
{
  "apiKey": "{{secrets.stackbyApiKey}}"
}
```

> ⚠️ Never save a real API key inside a workflow file. Exported workflow JSON is often committed to Git, where the key becomes readable by anyone with repository access.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read — every value comes from the node's parameters |

> To act on data from a previous node, bind it with an expression, e.g. `rowId: {{input.id}}`.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Stackby response, passed through unchanged |
| `error` | `Error` | A missing parameter, or an API or network failure |

`deleteRow` is the one exception: when Stackby replies with an empty body, the node returns a confirmation of its own instead.

```json
{
  "success": true,
  "deletedRowId": "rwAbC123XyZ"
}
```

### Response Shapes

Responses come straight from Stackby. A row listing typically looks like:

```json
[
  {
    "id": "rwAbC123XyZ",
    "field": {
      "Name": "Acme Corp",
      "Status": "Active",
      "Amount": 1500
    }
  }
]
```

> Field names are your own column names, so they differ per table. Connect a **Log** node the first time to see the real shape before mapping fields downstream.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List a Stack's Tables

Run this first to discover your table IDs.

```json
{
  "operation": "getTables",
  "apiKey": "{{secrets.stackbyApiKey}}",
  "stackId": "stzWlqu6FsJYquArSm"
}
```

---

### Example: Read a Table's Rows

```json
{
  "operation": "getRows",
  "apiKey": "{{secrets.stackbyApiKey}}",
  "stackId": "stzWlqu6FsJYquArSm",
  "tableId": "tbAp9uv5Rn7EKvbPMo"
}
```

---

### Example: Create a Row

```json
{
  "operation": "createRow",
  "apiKey": "{{secrets.stackbyApiKey}}",
  "stackId": "stzWlqu6FsJYquArSm",
  "tableId": "tbAp9uv5Rn7EKvbPMo",
  "requestBody": "{\"records\":[{\"field\":{\"Name\":\"Acme Corp\",\"Status\":\"Active\"}}]}"
}
```

---

### Example: Create a Row from Upstream Data

Build the JSON in a **Function** node, then pass it in:

```json
{
  "operation": "createRow",
  "apiKey": "{{secrets.stackbyApiKey}}",
  "stackId": "stzWlqu6FsJYquArSm",
  "tableId": "tbAp9uv5Rn7EKvbPMo",
  "requestBody": "{{input.payload}}"
}
```

The Function node that prepares it:

```javascript
JSON.stringify({
  records: [{ field: { Name: input.company, Status: "New" } }]
})
```

---

### Example: Update a Row

The row ID goes in **both** `rowId` and the body.

```json
{
  "operation": "updateRow",
  "apiKey": "{{secrets.stackbyApiKey}}",
  "stackId": "stzWlqu6FsJYquArSm",
  "tableId": "tbAp9uv5Rn7EKvbPMo",
  "rowId": "rwAbC123XyZ",
  "requestBody": "{\"records\":[{\"id\":\"rwAbC123XyZ\",\"field\":{\"Status\":\"Completed\"}}]}"
}
```

---

### Example: Delete a Row

```json
{
  "operation": "deleteRow",
  "apiKey": "{{secrets.stackbyApiKey}}",
  "stackId": "stzWlqu6FsJYquArSm",
  "tableId": "tbAp9uv5Rn7EKvbPMo",
  "rowId": "rwAbC123XyZ"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

A Manual Trigger runs `getRows` against a table, and the result goes to a Log node.

```fusion-workflow
src: example.workflow.json
title: Read rows from a Stackby table
```

### Common Patterns

- **Form capture:** Webhook → Function (build the JSON) → Stackby (`createRow`)
- **Scheduled export:** Cron → Stackby (`getRows`) → Function (map the records) → Email / CSV
- **Status update:** Process finishes → Stackby (`updateRow`) with the new status
- **Table discovery:** Stackby (`getTables`) → Function (pick a table) → Stackby (`getRows`)
- **Cleanup:** Cron → Stackby (`getRows`) → Function (find stale rows) → Stackby (`deleteRow`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `apiKey and stackId are required`

**Cause:** One of the two values every operation needs is empty.

**Solution:** Fill both in. The check runs before any request, so this isn't an API error.

#### `tableId is required`

**Cause:** `getRows` ran without a table ID.

**Solution:** Set `tableId`, or use `getTables` to find it.

#### `tableId and requestBody are required`

**Cause:** `createRow` is missing the table ID or the payload.

**Solution:** Provide both. An empty string counts as missing.

#### `tableId, rowId, and requestBody are required`

**Cause:** `updateRow` is missing one of the three.

**Solution:** Provide all three — and remember the row's `id` must also appear inside `requestBody`.

#### `tableId and rowId are required`

**Cause:** `deleteRow` is missing the table or row ID.

**Solution:** Provide both.

#### The wrong row gets updated

**Cause:** `updateRow` targets the row named by the `id` inside `requestBody`, not the one in `rowId`. If the two disagree, the body wins.

**Solution:** Keep both in step. Use the same expression for `rowId` and for the `id` in the body.

#### `Stackby Error: 401 Unauthorized`

**Cause:** The API key is wrong or revoked.

**Solution:** Generate a new key in Stackby under **Account → API**.

#### `Stackby Error: 404 Not Found`

**Cause:** The stack, table or row doesn't exist, or the key's account can't see it. IDs are nested, so a table ID only resolves inside the right stack.

**Solution:** Confirm the IDs with `getTables` and check the account's access to the stack.

#### `Stackby Error: 400 Bad Request`

**Cause:** Usually a malformed `requestBody` — invalid JSON, the wrong shape, or a column name that doesn't exist in the table.

**Solution:** Read the response body included in the error; it usually names the problem field. Check that your JSON is valid and that the column names match the table exactly, including capitalisation.

#### A `JSON.parse` error on delete

**Cause:** `deleteRow` tries to parse a non-empty response. If Stackby returns something that isn't JSON, parsing fails.

**Solution:** Check the stack's state in Stackby. The row may already have been removed.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `apiKey and stackId are required` | Missing credentials or stack | Fill both in |
| `tableId is required` | No table for `getRows` | Set `tableId` |
| `Stackby Error: <status> <text> - <body>` | The API rejected the request | Read the body; it usually names the field |
| `Unknown operation: <name>` | An unrecognised operation | Use one of the five listed values |

> Error messages include Stackby's full response body, untruncated. If you log errors, be aware that body may contain row data.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: security -->
## Security

- **Store the API key as a secret.** Never place it directly in workflow parameters or exported examples.
- **The key is sent in the `api-key` header** over HTTPS to `stackby.com`.
- **Error messages are not truncated or redacted.** They carry Stackby's full response body, which can include row data — keep that in mind when routing the `error` output to logs or notifications.
- **Deletes are immediate.** `deleteRow` has no confirmation step and no undo. Guard it with an **If** node when the row ID comes from upstream data.

<!-- /SECTION: security -->

---

<!-- SECTION: related -->
## Related

- [Google Sheets](/docs/google-sheets) - Spreadsheet alternative
- [Function](/docs/function) - Build the JSON request body
- [HTTP Request](/docs/http-request) - Reach Stackby endpoints this node doesn't cover
- [Stackby API documentation](https://stackby.com/) - Official endpoint reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-11 | Documented the five operations, all parameters, the request body format and the full error reference |
| 1.0.0 | 2026-08-04 | Initial placeholder documentation |

<!-- /SECTION: changelog -->
