---
node_id: "rymo-aggregate"
title: "Rymo Aggregate"
description: "Run PostgreSQL aggregations (COUNT, SUM, AVG, MIN, MAX) with optional complex filters and multi-tenant user scoping."
category: "database-and-storage"
subcategory: "postgresql"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - postgresql
  - aggregate
  - count
  - sum
  - avg
related_nodes:
  - rymo-count
  - rymo-query
  - rymo-auth
  - log
---

<!-- SECTION: overview -->
# Rymo Aggregate

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Execute **PostgreSQL aggregate calculations** (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) on any table without schema generation, with support for complex JSON filters (`AND`/`OR`/`NOT`) and strict multi-tenant user scoping.

### Use Cases

- **Revenue & Order Totals:** Compute `SUM(total)` or `AVG(total)` across paid orders
- **Min/Max Bounds:** Find the earliest/latest timestamp or lowest/highest numeric value in a table
- **Tenant-Isolated Metrics:** Enable `requireAuth` + `useUserScoping` to restrict aggregations to the authenticated user's rows

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Connection:** Requires a PostgreSQL connection string (`databaseUrl`, e.g., `postgresql://user:pass@host:5432/db?sslmode=require`). Store it in workflow secrets/variables when possible.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `databaseUrl` | `string` | ✅ Yes | — | PostgreSQL connection URL. |
| `schema` | `string` | ❌ No | `public` | PostgreSQL schema name. |
| `requireAuth` | `boolean` | ❌ No | `false` | Require `authPayload` containing `userId` (or `id` / `user.id`). |
| `authPayload` | `string` | When `requireAuth = true` | `{}` | JSON object containing the authenticated user's ID (e.g., `{"userId": 1}`). |
| `tableName` | `string` | ✅ Yes | — | Target PostgreSQL table name (e.g., `orders`). |
| `aggregationType` | `enum` | ✅ Yes | `COUNT` | Aggregate function: `COUNT`, `SUM`, `AVG`, `MIN`, or `MAX`. |
| `aggregateField` | `string` | For `SUM`, `AVG`, `MIN`, `MAX` | `""` | Column name to aggregate (e.g., `total`). |
| `useFilters` | `boolean` | ❌ No | `false` | Enable `WHERE` filtering. |
| `filters` | `string` | When `useFilters = true` | `{}` | JSON filter object (supports `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `contains`, `AND`, `OR`, `NOT`). |
| `useUserScoping` | `boolean` | ❌ No | `false` | Enforce `userIdField = userId` on the query. Requires `requireAuth = true` with a valid `userId`. |
| `userIdField` | `string` | When `useUserScoping = true` | `userId` | Column name storing the owner user ID. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`SUM` with Filter & User Scoping)

```json
{
  "databaseUrl": "[[secrets.DATABASE_URL]]",
  "schema": "public",
  "requireAuth": true,
  "authPayload": "{\"userId\": 1}",
  "tableName": "orders",
  "aggregationType": "SUM",
  "aggregateField": "total",
  "useFilters": true,
  "filters": "{\"status\": \"paid\"}",
  "useUserScoping": true,
  "userIdField": "userId"
}
```

### Example Output

```json
{
  "result": 97.5,
  "aggregationType": "SUM",
  "field": "total"
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Aggregate PostgreSQL records with Rymo Aggregate
```

1. **Manual Trigger** starts the workflow.
2. **Rymo Aggregate** runs the parameterized aggregate SQL query against PostgreSQL.
3. **Log** outputs the numeric result (`result`).

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `User scoping is enabled, but no authenticated userId was found in workflow context.` | `useUserScoping` is `true` while `requireAuth` is `false` or `authPayload` has no `userId` | Enable `requireAuth` and pass `authPayload` with `userId` (e.g., `{"userId": 1}`). |
| `aggregateField` error on `SUM` / `AVG` | `aggregateField` left empty or non-numeric column | Provide a valid numeric column name in `aggregateField`. |
| Invalid JSON in `filters` | Malformed JSON string | Pass a valid JSON object string (e.g., `{"status": "paid"}`). |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Count](/docs/rymo-count) – Fast record counting without configuring aggregate fields
- [Rymo Query](/docs/rymo-query) – Full `SELECT`, `GROUP BY`, `HAVING`, joins, and window functions
- [Rymo Authentication](/docs/rymo-auth) – Authenticate users and build `authPayload`
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Aggregate |

<!-- /SECTION: changelog -->
