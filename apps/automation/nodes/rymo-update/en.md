---
node_id: "rymo-update"
title: "Rymo Update"
description: "Update single or bulk PostgreSQL records with mandatory WHERE guards, strict user scoping, nested child operations, and cache invalidation."
category: "database-and-storage"
subcategory: "postgresql"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - postgresql
  - update
  - bulk
  - nested-writes
related_nodes:
  - rymo-create
  - rymo-upsert
  - rymo-delete
  - log
---

<!-- SECTION: overview -->
# Rymo Update

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Update PostgreSQL records in `single` mode (by `whereClause`) or `bulk` mode (array of `{ where, data }`), with mandatory non-empty `WHERE` validation, strict **user scoping** (`Record not found or access denied` when out of scope), **nested child writes**, and **Redis cache invalidation**.

### Use Cases

- **Scoped Profile/Order Updates (`single`):** Update a row only if it belongs to the authenticated `userId` (`useUserScoping: true`)
- **Batch Status Updates (`bulk`):** Apply multiple `{ where, data }` updates in one node run
- **Nested Child Updates (`useNestedOperations`):** Create, update, or delete related child rows alongside the parent update

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Safety:** Empty `whereClause` is rejected in `single` mode. When a `single` update matches 0 rows (including out-of-scope records), the node throws `"Record not found or access denied"`.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `databaseUrl` | `string` | ✅ Yes | — | PostgreSQL connection URL. |
| `schema` | `string` | ❌ No | `public` | PostgreSQL schema name. |
| `requireAuth` | `boolean` | ❌ No | `false` | Require `authPayload` containing `userId`. |
| `authPayload` | `string` | When `requireAuth = true` | `{}` | JSON object with authenticated `userId` (e.g., `{"userId": 1}`). |
| `tableName` | `string` | ✅ Yes | — | Target PostgreSQL table name. |
| `operationMode` | `enum` | ✅ Yes | `single` | Update mode: `single` or `bulk`. |
| `whereClause` | `string` | When `operationMode = single` | `{}` | Non-empty JSON filter object (e.g., `{"id": 1}`). |
| `bulkUpdates` | `string` | When `operationMode = bulk` | `[]` | JSON array of `{ "where": {...}, "data": {...} }` objects. |
| `dataSource` | `enum` | When `operationMode = single` | `defineBelow` | Input source: `defineBelow`, `autoMapInputData`, or `jsonString`. |
| `data` | `string` | When `dataSource = defineBelow` | `{}` | JSON object of columns to update. |
| `inputsToIgnore` | `string` | When `dataSource = autoMapInputData` | `""` | Comma-separated keys to omit from upstream input. |
| `jsonData` | `string` | When `dataSource = jsonString` | `""` | Raw JSON string of columns to update. |
| `useUserScoping` | `boolean` | ❌ No | `false` | Enforce `userIdField = userId` in `WHERE`. Requires `requireAuth = true`. |
| `userIdField` | `string` | When `useUserScoping = true` | `userId` | Column name for the owner user ID. |
| `returnData` | `boolean` | ❌ No | `true` | Return updated record(s) (`RETURNING *`). |
| `invalidateCache` | `boolean` | ❌ No | `false` | Invalidate cached **Rymo Query** keys for `tableName`. |
| `redisUrl` | `string` | When `invalidateCache = true` | `redis://localhost:6379` | Redis connection URL. |
| `cacheKeyPrefix` | `string` | When `invalidateCache = true` | `rymo` | Redis cache key prefix. |
| `useNestedOperations` | `boolean` | ❌ No | `false` | Enable nested writes on related child tables. |
| `relationConfigs` | `string` | When `useNestedOperations = true` | `{}` | JSON map of relation configs. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`single` with User Scoping)

```json
{
  "databaseUrl": "[[secrets.DATABASE_URL]]",
  "requireAuth": true,
  "authPayload": "{\"userId\": 1}",
  "tableName": "orders",
  "operationMode": "single",
  "whereClause": "{\"id\": 1}",
  "dataSource": "defineBelow",
  "data": "{\"status\": \"shipped\"}",
  "useUserScoping": true,
  "userIdField": "userId",
  "returnData": true
}
```

### Example Output

```json
{
  "id": 1,
  "userId": 1,
  "total": 42.5,
  "status": "shipped"
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Update PostgreSQL records safely with Rymo Update
```

1. **Manual Trigger** starts the workflow.
2. **Rymo Update** validates `whereClause` and `userId` scope, updates the row(s), and returns the updated record.
3. **Log** prints the updated row(s).

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `Record not found or access denied` | No row matched `whereClause` + `userIdField` scope | Verify the record ID exists and belongs to the authenticated `userId` in `authPayload`. |
| `Update where conditions must not be empty` | `whereClause` is `{}` in `single` mode | Provide at least one field in `whereClause` (e.g., `{"id": 1}`). |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Create](/docs/rymo-create) – Insert new records
- [Rymo Upsert](/docs/rymo-upsert) – Insert or update on unique conflict
- [Rymo Delete](/docs/rymo-delete) – Delete records safely
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Update |

<!-- /SECTION: changelog -->
