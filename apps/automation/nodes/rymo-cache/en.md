---
node_id: "rymo-cache"
title: "Rymo Cache"
description: "Manage Redis query caching with get/set/delete, table or pattern invalidation, prefix-scoped clearAll, and cache statistics."
category: "database-and-storage"
subcategory: "redis"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - redis
  - cache
  - invalidation
related_nodes:
  - rymo-query
  - rymo-create
  - rymo-update
  - log
---

<!-- SECTION: overview -->
# Rymo Cache

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage **Redis** keys and **Rymo Query** caches (`redis://` or TLS `rediss://` such as Upstash) — store and retrieve typed JSON values (`set` / `get`), delete keys (`delete`), invalidate cached queries by table (`invalidateTable`) or wildcard pattern (`invalidatePattern`), clear all prefix keys (`clearAll`), and inspect cache stats (`getStats`).

### Use Cases

- **Key-Value Caching (`set` / `get` / `delete`):** Cache API responses or computed JSON objects with a configurable `ttl` (1–86400s); `get` automatically parses JSON values back into objects/arrays/numbers
- **Table Cache Invalidation:** Clear all cached **Rymo Query** entries for a specific table (`invalidateTable`)
- **Full Prefix Reset:** Wipe all keys under `keyPrefix` (default `rymo:*`) using `clearAll`

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Connection:** Requires a Redis URL (`redisUrl`), supporting both standard (`redis://host:6379`) and TLS (`rediss://default:token@host:6379`) connections.

### Operations

| Operation | Description | Key Required Fields |
|-----------|-------------|---------------------|
| `set` | Store a string or JSON value with TTL | `cacheKey`, `value`, `ttl` |
| `get` | Retrieve a cached value (auto-parses JSON strings) | `cacheKey` |
| `delete` | Delete a specific cache key | `cacheKey` |
| `invalidateTable` | Invalidate all cached query keys for `tableName` | `tableName` |
| `invalidatePattern` | Invalidate keys matching a Redis glob `pattern` | `pattern` |
| `clearAll` | Delete all keys matching `<keyPrefix>:*` | `keyPrefix` |
| `getStats` | Return Redis cache key counts and memory stats | `keyPrefix` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `redisUrl` | `string` | ✅ Yes | — | Redis connection URL (`redis://...` or `rediss://...`). |
| `operation` | `enum` | ✅ Yes | `invalidateTable` | Cache operation to perform. |
| `tableName` | `string` | When `operation = invalidateTable` | `""` | Table name whose cached queries should be invalidated. |
| `pattern` | `string` | When `operation = invalidatePattern` | `""` | Redis pattern to match (e.g., `orders:*`). |
| `cacheKey` | `string` | For `set`, `get`, `delete` | `""` | Key name (stored as `<keyPrefix>:<cacheKey>`). |
| `value` | `string` | When `operation = set` | `""` | Value to cache (plain text or JSON string such as `{"ok":true}`). |
| `ttl` | `number` | When `operation = set` | `300` | Time-to-live in seconds (`1` to `86400`). |
| `keyPrefix` | `string` | ❌ No | `rymo` | Namespace prefix for all cache keys. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`set` & `get`)

```json
{
  "redisUrl": "[[secrets.REDIS_URL]]",
  "operation": "set",
  "cacheKey": "user_summary_1",
  "value": "{\"ok\":true,\"count\":7}",
  "ttl": 300,
  "keyPrefix": "rymo"
}
```

### Example Output (`get`)

```json
{
  "success": true,
  "operation": "get",
  "key": "rymo:user_summary_1",
  "value": {
    "ok": true,
    "count": 7
  },
  "found": true
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Manage Redis query cache with Rymo Cache
```

1. **Manual Trigger** starts the workflow.
2. **Rymo Cache** connects to Redis and runs the selected cache operation (`set`, `get`, `invalidateTable`, `clearAll`, etc.).
3. **Log** outputs `{ success, operation, key, value, found }` (or invalidation count/stats).

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Connection timeout / TLS error on Upstash | Used `redis://` instead of `rediss://` | Use `rediss://` for TLS-enabled cloud Redis (Upstash, Redis Cloud). |
| `found: false` right after `set` | Different `keyPrefix` used on `set` vs `get`, or TTL expired | Ensure `keyPrefix` (default `rymo`) matches across `set`, `get`, and `clearAll`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Query](/docs/rymo-query) – Enable `enableCache` to automatically cache SQL query results
- [Rymo Create](/docs/rymo-create) – Invalidate table cache automatically on insert
- [Rymo Update](/docs/rymo-update) – Invalidate table cache automatically on update
- [Log](/docs/log) – Inspect cache operation output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Cache |

<!-- /SECTION: changelog -->
