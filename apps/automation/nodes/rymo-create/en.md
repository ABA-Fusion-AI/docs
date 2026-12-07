---
node_id: "rymo-create"
title: "Rymo Create"
description: "Insert records into PostgreSQL with optional nested child relations (including plain array shorthand), user scoping, and Redis cache invalidation."
category: "database-and-storage"
subcategory: "postgresql"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - postgresql
  - insert
  - create
  - nested-writes
related_nodes:
  - rymo-update
  - rymo-upsert
  - rymo-query
  - log
---

<!-- SECTION: overview -->
# Rymo Create

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Insert a new record into any PostgreSQL table without schema generation, with support for **nested child writes** (both `{ create: [...] }` and plain array shorthand `[{...}]`), automatic **`userId` injection** via `useUserScoping`, and **Redis cache invalidation**.

### Use Cases

- **Order + Line Items Creation:** Insert a parent `orders` row and its child `order_items` rows in one step using `useNestedOperations`
- **Multi-Tenant Inserts:** Automatically set `userId` from `authPayload` using `useUserScoping`
- **Dynamic Input Mapping:** Use `autoMapInputData` to insert upstream node output directly (excluding `inputsToIgnore`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Connection:** Requires `databaseUrl` (PostgreSQL). Optionally requires `redisUrl` when `invalidateCache` is enabled.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `databaseUrl` | `string` | ✅ Yes | — | PostgreSQL connection URL. |
| `schema` | `string` | ❌ No | `public` | PostgreSQL schema name. |
| `requireAuth` | `boolean` | ❌ No | `false` | Require `authPayload` containing `userId`. |
| `authPayload` | `string` | When `requireAuth = true` | `{}` | JSON object with authenticated `userId` (e.g., `{"userId": 1}`). |
| `tableName` | `string` | ✅ Yes | — | Target PostgreSQL table name. |
| `dataSource` | `enum` | ✅ Yes | `defineBelow` | Input source: `defineBelow`, `autoMapInputData`, or `jsonString`. |
| `data` | `string` | When `dataSource = defineBelow` | `{}` | JSON object of column-value pairs (supports `[[...]]` expressions). |
| `inputsToIgnore` | `string` | When `dataSource = autoMapInputData` | `""` | Comma-separated keys to omit from upstream input. |
| `jsonData` | `string` | When `dataSource = jsonString` | `""` | Raw JSON string of column-value pairs. |
| `useUserScoping` | `boolean` | ❌ No | `false` | Automatically set `userIdField` from `authPayload`. Requires `requireAuth = true`. |
| `userIdField` | `string` | When `useUserScoping = true` | `userId` | Column name for the owner user ID. |
| `returnData` | `boolean` | ❌ No | `true` | Return the created record (`RETURNING *`). |
| `invalidateCache` | `boolean` | ❌ No | `false` | Invalidate cached **Rymo Query** keys for `tableName` after insert. |
| `redisUrl` | `string` | When `invalidateCache = true` | `redis://localhost:6379` | Redis connection URL. |
| `cacheKeyPrefix` | `string` | When `invalidateCache = true` | `rymo` | Redis cache key prefix. |
| `useNestedOperations` | `boolean` | ❌ No | `false` | Enable nested writes on related child tables. |
| `relationConfigs` | `string` | When `useNestedOperations = true` | `{}` | JSON map of `{ relationField: { table, foreignKey, isMany } }`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (Order + Plain Array Nested Items)

```json
{
  "databaseUrl": "[[secrets.DATABASE_URL]]",
  "tableName": "orders",
  "dataSource": "defineBelow",
  "data": "{\"userId\":1,\"total\":55,\"status\":\"paid\",\"items\":[{\"sku\":\"UI-1\",\"qty\":3}]}",
  "returnData": true,
  "useNestedOperations": true,
  "relationConfigs": "{\"items\":{\"table\":\"order_items\",\"foreignKey\":\"orderId\",\"isMany\":true}}"
}
```

### Example Output

```json
{
  "id": 3,
  "userId": 1,
  "total": 55,
  "status": "paid",
  "_nested": {
    "items": {
      "created": [
        {
          "id": 2,
          "orderId": 3,
          "sku": "UI-1",
          "qty": 3
        }
      ]
    }
  }
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create PostgreSQL records with nested relations
```

1. **Manual Trigger** starts the workflow.
2. **Rymo Create** inserts the parent row, executes any configured nested child writes, and optionally invalidates Redis cache.
3. **Log** displays the inserted record and `_nested` results.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `column "<relation>" of relation "<table>" does not exist` | Nested field key in `data` doesn't match any key in `relationConfigs`, or `useNestedOperations` is `false` | Enable `useNestedOperations` and make sure the key in `relationConfigs` matches the field name in `data`. |
| `User scoping is enabled, but no authenticated userId was found in workflow context.` | `useUserScoping` is `true` without `requireAuth` / `userId` | Enable `requireAuth` and provide `authPayload` with `userId`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Update](/docs/rymo-update) – Update existing records and nested relations
- [Rymo Upsert](/docs/rymo-upsert) – Insert or update on conflict
- [Rymo Query](/docs/rymo-query) – Query inserted records with `include`
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Create |

<!-- /SECTION: changelog -->
