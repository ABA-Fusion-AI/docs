---
node_id: "rymo-query"
title: "Rymo Query"
description: "Query PostgreSQL with bidirectional relation includes, joins, complex filters, JSONB operations, window functions, CTEs, pagination, read-only raw SQL, and Redis caching."
category: "database-and-storage"
subcategory: "postgresql"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - postgresql
  - query
  - sql
  - joins
  - pagination
  - cache
related_nodes:
  - rymo-count
  - rymo-aggregate
  - rymo-cache
  - rymo-auth
  - log
---

<!-- SECTION: overview -->
# Rymo Query

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Execute rich **read-only PostgreSQL queries** (`BEGIN READ ONLY`) without schema generation: `findMany`, `findFirst`, or `findUnique`, with bidirectional relation `include` (many-to-one & one-to-many with automatic password field stripping), `JOIN`s, `AND`/`OR`/`NOT` filters, JSONB filters, offset/cursor pagination, `GROUP BY`/`HAVING`, window functions, CTEs, Redis caching, and read-only raw SQL.

### Use Cases

- **Relational Fetching (`useInclude`):** Load `orders` with their `user` (`isMany: false`), or `users` with their `orders` array (`isMany: true`) while automatically stripping sensitive password columns from included relations
- **JSONB Filtering (`useJSONOperations`):** Filter JSONB columns using `jsonContains`, `jsonContainedBy`, `jsonHasKey`, `jsonHasAnyKey`, `jsonHasAllKeys`, or `jsonPath`
- **Multi-Tenant Reads (`useUserScoping`):** Enforce `userIdField = userId` from `authPayload` on every query
- **Cached Read Queries (`enableCache`):** Automatically cache query results in Redis and return parsed JSON

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Read-Only Safety:** All queries run inside a `BEGIN READ ONLY` transaction. When `useRawSQL` is enabled, only `SELECT` or `WITH` queries are permitted (`acknowledgeRisk` must be `true`).

### Core Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `databaseUrl` | `string` | ✅ Yes | — | PostgreSQL connection URL. |
| `schema` | `string` | ❌ No | `public` | PostgreSQL schema name. |
| `requireAuth` | `boolean` | ❌ No | `false` | Require `authPayload` containing `userId`. |
| `authPayload` | `string` | When `requireAuth = true` | `{}` | JSON object with authenticated `userId` (e.g., `{"userId": 1}`). |
| `tableName` | `string` | ✅ Yes | — | Primary table name. |
| `tableAlias` | `string` | ❌ No | `t` | SQL alias for the primary table. |
| `operationType` | `enum` | ✅ Yes | `findMany` | `findMany`, `findFirst`, or `findUnique`. |
| `uniqueWhere` | `string` | When `operationType = findUnique` | `{}` | Unique lookup JSON object (e.g., `{"id": 1}`). |

### Filtering, Search, Sorting & Pagination

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `useFilters` / `filters` | `boolean` / `string` | `false` / `{}` | Complex `WHERE` filter JSON (`eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `notIn`, `contains`, `startsWith`, `endsWith`, `AND`, `OR`, `NOT`). |
| `useSearch` / `searchQuery` / `searchFields` | `boolean` / `string` / `string` | `false` / `""` | Case-insensitive `ILIKE` search across comma-separated `searchFields`. |
| `useSorting` / `sortFields` | `boolean` / `string` | `false` / `""` | Sort specification (e.g., `created_at:desc,id:asc`). |
| `paginationType` | `enum` | `offset` | Pagination mode (`offset` or `cursor`). |
| `usePagination` / `page` / `limit` | `boolean` / `number` | `false` / `1`, `10` | Offset pagination (`limit` max `1000`). |
| `useCursor` / `cursorField` / `cursor` / `take` | `boolean` / `string` / `number` | `false` / `id`, `""`, `10` | Cursor-based pagination (`take` max `1000`). |
| `useDistinct` | `boolean` | `false` | Add `SELECT DISTINCT`. |

### Relations, JSONB, Analytics, Cache & Raw SQL

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `useSelect` / `selectFields` | `boolean` / `string` | `false` / `""` | Comma-separated columns to project. |
| `useJoins` / `joins` | `boolean` / `string` | `false` / `[]` | Structured join definitions. |
| `useInclude` / `include` | `boolean` / `string` | `false` / `{}` | JSON map of relations (`{ relName: { table, foreignKey, primaryKey, isMany, select? } }`). Password fields are automatically stripped from included tables. |
| `useJSONOperations` / `jsonFilters` | `boolean` / `string` | `false` / `{}` | Strict JSONB filter object (`jsonContains`, `jsonContainedBy`, `jsonHasKey`, `jsonHasAnyKey`, `jsonHasAllKeys`, `jsonPath`). Unknown operators throw an error. |
| `useGroupBy` / `groupByFields` | `boolean` / `string` | `false` / `""` | Comma-separated `GROUP BY` columns. |
| `useHaving` / `having` | `boolean` / `string` | `false` / `{}` | `HAVING` filter JSON object. |
| `useWindowFunctions` / `windowFunctions` | `boolean` / `string` | `false` / `[]` | JSON array of window function definitions with `alias`. |
| `useCTEs` / `ctes` | `boolean` / `string` | `false` / `[]` | JSON array of Common Table Expressions. |
| `useUserScoping` / `userIdField` | `boolean` / `string` | `false` / `userId` | Enforce `userIdField = userId` (requires `requireAuth = true`). |
| `enableCache` / `redisUrl` / `cacheTTL` / `cacheKeyPrefix` | `boolean` / `string` / `number` | `false` / `300`, `rymo` | Cache query results in Redis. |
| `useRawSQL` / `rawSQL` / `rawSQLParams` / `acknowledgeRisk` | `boolean` / `string` | `false` | Execute a read-only `SELECT` or `WITH` query with `$1, $2...` bound parameters. |
| `enableProfiling` / `analyzeQuery` | `boolean` | `false` | Return query timing / `EXPLAIN` metadata. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (Bidirectional `include`: Users + Orders)

```json
{
  "databaseUrl": "[[secrets.DATABASE_URL]]",
  "tableName": "users",
  "operationType": "findMany",
  "useSelect": true,
  "selectFields": "id, email, name",
  "useInclude": true,
  "include": "{\"orders\":{\"table\":\"orders\",\"foreignKey\":\"userId\",\"primaryKey\":\"id\",\"isMany\":true}}"
}
```

### Example Output

```json
[
  {
    "id": 1,
    "email": "alice@example.com",
    "name": "Alice",
    "orders": [
      {
        "id": 1,
        "userId": 1,
        "total": 42.5,
        "status": "paid"
      }
    ]
  }
]
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Query PostgreSQL tables and relations with Rymo Query
```

1. **Manual Trigger** starts the workflow.
2. **Rymo Query** builds and executes the read-only parameterized SQL query.
3. **Log** prints the returned row(s) with properly typed numbers, dates, and nested relations.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `User scoping is enabled, but no authenticated userId was found in workflow context.` | `useUserScoping` is `true` without `requireAuth` / `userId` | Enable `requireAuth` and provide `authPayload` containing `userId`. |
| `Unsupported JSON filter operator: <op>` | Unknown operator key in `jsonFilters` | Use one of `jsonContains`, `jsonContainedBy`, `jsonHasKey`, `jsonHasAnyKey`, `jsonHasAllKeys`, or `jsonPath`. |
| `Raw SQL in Rymo Query must be a SELECT or WITH query` | Attempted `INSERT`/`UPDATE`/`DELETE`/`DDL` in `rawSQL` | Use **Rymo Create**, **Rymo Update**, **Rymo Delete**, or **Rymo Transaction** for write queries. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Count](/docs/rymo-count) – Fast row counting
- [Rymo Aggregate](/docs/rymo-aggregate) – `SUM`, `AVG`, `MIN`, `MAX` aggregations
- [Rymo Cache](/docs/rymo-cache) – Manage or invalidate cached query keys
- [Log](/docs/log) – Inspect query output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Query |

<!-- /SECTION: changelog -->
