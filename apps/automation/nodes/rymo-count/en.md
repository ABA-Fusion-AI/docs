---
node_id: "rymo-count"
title: "Rymo Count"
description: "Count records in a PostgreSQL table with optional complex JSON filters and strict multi-tenant user scoping."
category: "database-and-storage"
subcategory: "postgresql"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - postgresql
  - count
  - filtering
related_nodes:
  - rymo-aggregate
  - rymo-query
  - rymo-auth
  - log
---

<!-- SECTION: overview -->
# Rymo Count

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Quickly **count matching rows** (`COUNT(*)`) in any PostgreSQL table without schema generation, supporting complex JSON `filters` (`AND`/`OR`/`NOT`, comparisons, `in`, `contains`) and multi-tenant `useUserScoping`.

### Use Cases

- **Pagination Totals:** Count matching records before paginating with **Rymo Query**
- **Per-User Quota Checks:** Count how many orders, projects, or items belong to the authenticated `userId`

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Connection:** Requires a PostgreSQL connection string (`databaseUrl`).

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `databaseUrl` | `string` | ✅ Yes | — | PostgreSQL connection URL. |
| `schema` | `string` | ❌ No | `public` | PostgreSQL schema name. |
| `requireAuth` | `boolean` | ❌ No | `false` | Require `authPayload` containing `userId` (or `id` / `user.id`). |
| `authPayload` | `string` | When `requireAuth = true` | `{}` | JSON object containing the authenticated user's ID (e.g., `{"userId": 1}`). |
| `tableName` | `string` | ✅ Yes | — | Target PostgreSQL table name. |
| `useFilters` | `boolean` | ❌ No | `false` | Enable `WHERE` filtering. |
| `filters` | `string` | When `useFilters = true` | `{}` | JSON filter object (e.g., `{"status": "paid"}`). |
| `useUserScoping` | `boolean` | ❌ No | `false` | Enforce `userIdField = userId`. Requires `requireAuth = true` with a valid `userId`. |
| `userIdField` | `string` | When `useUserScoping = true` | `userId` | Column name storing the owner user ID. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration

```json
{
  "databaseUrl": "[[secrets.DATABASE_URL]]",
  "schema": "public",
  "requireAuth": true,
  "authPayload": "{\"userId\": 1}",
  "tableName": "orders",
  "useFilters": true,
  "filters": "{\"status\": \"paid\"}",
  "useUserScoping": true,
  "userIdField": "userId"
}
```

### Example Output

```json
{
  "count": 2
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Count PostgreSQL records with Rymo Count
```

1. **Manual Trigger** starts the workflow.
2. **Rymo Count** executes a parameterized `SELECT COUNT(*)` query.
3. **Log** prints `{ "count": <number> }`.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `User scoping is enabled, but no authenticated userId was found in workflow context.` | `useUserScoping` is `true` without an authenticated `userId` | Enable `requireAuth` and provide `authPayload` containing `userId`. |
| `filters must be a JSON object` | Invalid JSON or array passed to `filters` | Pass a valid JSON object string (e.g., `{"status": "paid"}`). |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Aggregate](/docs/rymo-aggregate) – Run `SUM`, `AVG`, `MIN`, or `MAX` calculations
- [Rymo Query](/docs/rymo-query) – Fetch the actual matching rows with pagination
- [Rymo Authentication](/docs/rymo-auth) – Authenticate users before scoped queries
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Count |

<!-- /SECTION: changelog -->
