---
node_id: "rymo-delete"
title: "Rymo Delete"
description: "Delete single or bulk PostgreSQL records with mandatory WHERE guards, optional cascade relation deletes, user scoping, and cache invalidation."
category: "database-and-storage"
subcategory: "postgresql"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - postgresql
  - delete
  - cascade
  - bulk
related_nodes:
  - rymo-update
  - rymo-create
  - rymo-query
  - log
---

<!-- SECTION: overview -->
# Rymo Delete

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Delete one or more PostgreSQL rows in `single` mode (by `whereClause`) or `bulk` mode (by `bulkDeleteIds`), with safety guards rejecting empty conditions, optional **cascade deletion** across child relations, strict **user scoping**, and **Redis cache invalidation**.

### Use Cases

- **Safe Record Deletion (`single`):** Delete a record matching `whereClause` while enforcing `userId` ownership via `useUserScoping`
- **Batch Cleanup (`bulk`):** Delete multiple rows by an array of IDs (`bulkDeleteIds`)
- **Cascade Child Removal (`useCascadeDelete`):** Delete dependent child table rows before removing the parent record

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Safety:** Empty `whereClause` (in `single` mode) or empty `bulkDeleteIds` (in `bulk` mode) are rejected to prevent accidental full-table deletes.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `databaseUrl` | `string` | ✅ Yes | — | PostgreSQL connection URL. |
| `schema` | `string` | ❌ No | `public` | PostgreSQL schema name. |
| `requireAuth` | `boolean` | ❌ No | `false` | Require `authPayload` containing `userId`. |
| `authPayload` | `string` | When `requireAuth = true` | `{}` | JSON object with authenticated `userId` (e.g., `{"userId": 1}`). |
| `tableName` | `string` | ✅ Yes | — | Target PostgreSQL table name. |
| `operationMode` | `enum` | ✅ Yes | `single` | Deletion mode: `single` or `bulk`. |
| `whereClause` | `string` | When `operationMode = single` | `{}` | Non-empty JSON filter object (e.g., `{"id": 10}`). |
| `bulkDeleteIds` | `string` | When `operationMode = bulk` | `[]` | JSON array of IDs to delete (e.g., `[10, 11, 12]`). |
| `bulkDeleteIdField` | `string` | When `operationMode = bulk` | `id` | Column name matched against `bulkDeleteIds`. |
| `useCascadeDelete` | `boolean` | ❌ No | `false` | Delete related child records before deleting parent row(s). |
| `cascadeRelations` | `string` | When `useCascadeDelete = true` | `{}` | JSON relation map `{ relName: { table, foreignKey } }`. |
| `useUserScoping` | `boolean` | ❌ No | `false` | Enforce `userIdField = userId` in `WHERE`. Requires `requireAuth = true`. |
| `userIdField` | `string` | When `useUserScoping = true` | `userId` | Column name for the owner user ID. |
| `returnData` | `boolean` | ❌ No | `true` | Return deleted record(s) (`RETURNING *`). |
| `invalidateCache` | `boolean` | ❌ No | `false` | Invalidate cached **Rymo Query** keys for `tableName`. |
| `redisUrl` | `string` | When `invalidateCache = true` | `redis://localhost:6379` | Redis connection URL. |
| `cacheKeyPrefix` | `string` | When `invalidateCache = true` | `rymo` | Redis cache key prefix. |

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
  "whereClause": "{\"id\": 3}",
  "useUserScoping": true,
  "userIdField": "userId",
  "returnData": true
}
```

### Example Output

```json
{
  "id": 3,
  "userId": 1,
  "total": 55,
  "status": "paid"
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Safely delete PostgreSQL records with Rymo Delete
```

1. **Manual Trigger** starts the workflow.
2. **Rymo Delete** validates the non-empty condition and user scope, deletes the matching row(s), and optionally invalidates Redis cache.
3. **Log** prints the deleted row(s).

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `Delete where conditions must not be empty` | `whereClause` is `{}` in `single` mode | Provide at least one filter condition (e.g., `{"id": 3}`). |
| `User scoping is enabled, but no authenticated userId was found in workflow context.` | `useUserScoping` is `true` without `requireAuth` / `userId` | Enable `requireAuth` and provide `authPayload` with `userId`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Update](/docs/rymo-update) – Update records instead of deleting
- [Rymo Query](/docs/rymo-query) – Query records before deleting
- [Rymo Transaction](/docs/rymo-transaction) – Run multi-step atomic SQL operations
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Delete |

<!-- /SECTION: changelog -->
