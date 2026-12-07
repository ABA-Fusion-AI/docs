---
node_id: "rymo-transaction"
title: "Rymo Transaction"
description: "Execute multiple parameterized SQL statements inside an atomic PostgreSQL transaction with automatic rollback on error."
category: "database-and-storage"
subcategory: "postgresql"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - postgresql
  - transaction
  - sql
  - rollback
related_nodes:
  - rymo-create
  - rymo-update
  - rymo-delete
  - log
---

<!-- SECTION: overview -->
# Rymo Transaction

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Execute a sequence of **parameterized SQL statements** inside a single atomic PostgreSQL transaction (`BEGIN` ... `COMMIT`). If any statement fails or times out, the entire transaction automatically rolls back (`ROLLBACK`) so partial writes never persist.

### Use Cases

- **Atomic Balance Transfers:** Debit one account and credit another in a single all-or-nothing transaction
- **Multi-Table Workflows:** Run coordinated `INSERT`, `UPDATE`, and `DELETE` statements with `$1, $2...` bound parameters

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Explicit Opt-In:** Because raw SQL transactions are powerful, `acknowledgeRisk` must be set to `true`.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `databaseUrl` | `string` | ✅ Yes | — | PostgreSQL connection URL. |
| `requireAuth` | `boolean` | ❌ No | `false` | Require `authPayload` containing `userId`. |
| `authPayload` | `string` | When `requireAuth = true` | `{}` | JSON object with authenticated `userId` (e.g., `{"userId": 1}`). |
| `queries` | `string` | ✅ Yes | — | JSON array of SQL strings or `{ "sql": "...", "params": [...] }` objects. |
| `acknowledgeRisk` | `boolean` | ✅ Yes | `false` | Must be `true` to execute raw SQL transaction statements. |
| `timeout` | `number` | ❌ No | `5000` | Statement timeout in milliseconds (`1000` to `30000`). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration

```json
{
  "databaseUrl": "[[secrets.DATABASE_URL]]",
  "acknowledgeRisk": true,
  "timeout": 5000,
  "queries": "[{\"sql\":\"UPDATE accounts SET balance = balance - $1 WHERE id = $2\",\"params\":[50,1]},{\"sql\":\"UPDATE accounts SET balance = balance + $1 WHERE id = $2\",\"params\":[50,2]}]"
}
```

### Example Output

```json
{
  "success": true,
  "results": [
    { "rowCount": 1, "rows": [] },
    { "rowCount": 1, "rows": [] }
  ]
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run atomic SQL statements in Rymo Transaction
```

1. **Manual Trigger** starts the workflow.
2. **Rymo Transaction** opens a transaction, sets `statement_timeout`, runs each `{ sql, params }` step, and commits on success (or rolls back on any error).
3. **Log** prints the per-statement execution results.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Risk acknowledgement error | `acknowledgeRisk` is `false` | Enable `acknowledgeRisk: true` after reviewing your SQL statements. |
| Transaction rolled back | One of the queries threw a constraint, syntax, or timeout error | Check the failing statement/parameters; no partial changes were committed. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Create](/docs/rymo-create) – Single-table and nested inserts without raw SQL
- [Rymo Update](/docs/rymo-update) – Single or bulk updates without raw SQL
- [Rymo Delete](/docs/rymo-delete) – Single or bulk deletes without raw SQL
- [Log](/docs/log) – Inspect transaction output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Transaction |

<!-- /SECTION: changelog -->
