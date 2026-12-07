---
node_id: "rymo-upsert"
title: "Rymo Upsert"
description: "Insert a PostgreSQL record or update it automatically on unique constraint conflict (ON CONFLICT DO UPDATE), with user scoping and cache invalidation."
category: "database-and-storage"
subcategory: "postgresql"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - postgresql
  - upsert
  - on-conflict
related_nodes:
  - rymo-create
  - rymo-update
  - rymo-query
  - log
---

<!-- SECTION: overview -->
# Rymo Upsert

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Perform an atomic PostgreSQL **upsert** (`INSERT ... ON CONFLICT (<conflictTarget>) DO UPDATE SET ...`) without schema generation, with support for composite conflict targets, strict **user scoping**, and **Redis cache invalidation**.

### Use Cases

- **Idempotent Syncs:** Insert a record by `email`, `sku`, or external ID if new, or update it if it already exists
- **Composite Unique Keys:** Pass comma-separated columns in `conflictTarget` (e.g., `tenant_id, external_id`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Requirement:** `conflictTarget` must match an existing `UNIQUE` or `PRIMARY KEY` constraint/index on the PostgreSQL table.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `databaseUrl` | `string` | ✅ Yes | — | PostgreSQL connection URL. |
| `schema` | `string` | ❌ No | `public` | PostgreSQL schema name. |
| `requireAuth` | `boolean` | ❌ No | `false` | Require `authPayload` containing `userId`. |
| `authPayload` | `string` | When `requireAuth = true` | `{}` | JSON object with authenticated `userId` (e.g., `{"userId": 1}`). |
| `tableName` | `string` | ✅ Yes | — | Target PostgreSQL table name. |
| `conflictTarget` | `string` | ✅ Yes | — | Unique column or comma-separated columns (e.g., `email` or `userId, sku`). |
| `data` | `string` | ✅ Yes | — | JSON object of columns and values to insert/update. |
| `useUserScoping` | `boolean` | ❌ No | `false` | Automatically set `userIdField` from `authPayload`. Requires `requireAuth = true`. |
| `userIdField` | `string` | When `useUserScoping = true` | `userId` | Column name for the owner user ID. |
| `returnData` | `boolean` | ❌ No | `true` | Return the inserted/updated row (`RETURNING *`). |
| `invalidateCache` | `boolean` | ❌ No | `false` | Invalidate cached **Rymo Query** keys for `tableName`. |
| `redisUrl` | `string` | When `invalidateCache = true` | `redis://localhost:6379` | Redis connection URL. |
| `cacheKeyPrefix` | `string` | When `invalidateCache = true` | `rymo` | Redis cache key prefix. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration

```json
{
  "databaseUrl": "[[secrets.DATABASE_URL]]",
  "tableName": "users",
  "conflictTarget": "email",
  "data": "{\"email\": \"alice@example.com\", \"name\": \"Alice Updated\"}",
  "returnData": true
}
```

### Example Output

```json
{
  "id": 1,
  "email": "alice@example.com",
  "name": "Alice Updated"
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Insert or update PostgreSQL records with Rymo Upsert
```

1. **Manual Trigger** starts the workflow.
2. **Rymo Upsert** runs `INSERT ... ON CONFLICT DO UPDATE` and returns the resulting row.
3. **Log** prints the upserted record.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `there is no unique or exclusion constraint matching the ON CONFLICT specification` | `conflictTarget` column(s) lack a `UNIQUE` or `PRIMARY KEY` index | Add a `UNIQUE` constraint on `conflictTarget` in PostgreSQL or choose the actual unique column. |
| `User scoping is enabled, but no authenticated userId was found in workflow context.` | `useUserScoping` is `true` without `requireAuth` / `userId` | Enable `requireAuth` and provide `authPayload` containing `userId`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Create](/docs/rymo-create) – Insert records with nested child writes
- [Rymo Update](/docs/rymo-update) – Update existing records by `WHERE` condition
- [Rymo Query](/docs/rymo-query) – Query upserted records
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Upsert |

<!-- /SECTION: changelog -->
