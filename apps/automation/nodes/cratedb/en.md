---
node_id: "cratedb"
title: "CrateDB"
description: "Run SQL statements on CrateDB: query, insert, update, delete and DDL, with parameter placeholders."
category: "peer-only"
subcategory: "integrations"
version: "1.2.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - cratedb
  - sql
  - database
  - distributed
related_nodes:
  - postgres-action
  - mysql-action
  - mssql
---

<!-- SECTION: overview -->
# CrateDB

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Run SQL statements on a **CrateDB** cluster (self-hosted or CrateDB Cloud) through its HTTP endpoint (`<protocol>://<host>:<port>/_sql`). The node offers **5 operations**. Each one accepts only the statement types listed for it:

| Operation | Allowed statements | Description |
|-----------|--------------------|-------------|
| `query` | `SELECT`, `WITH`, `SHOW`, `EXPLAIN` | Read data. |
| `insert` | `INSERT` | Add rows. |
| `update` | `UPDATE` | Change rows. |
| `delete` | `DELETE` | Remove rows. |
| `ddl` | `CREATE`, `ALTER`, `DROP`, `REFRESH`, `OPTIMIZE` | Manage tables and refresh data. |

### Use Cases

- **IoT and time series:** Store sensor or event data sent by a webhook or an MQTT node.
- **Analytics:** Run aggregation queries and send the result to a report, a sheet or a dashboard.
- **Data sync:** Insert, update or delete rows when records change in another system.
- **Table setup:** Create or change tables from a workflow before loading data.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `host` | `string` | Yes | Hostname or IP only, e.g. `my-cluster.aks1.westeurope.azure.cratedb.net` or `192.168.1.20`. No `http://`, no port, no path. IPv6 must use brackets, e.g. `[::1]`. |
| `port` | `string` | No | HTTP port. Default: `4200`. Use `443` behind an HTTPS proxy or tunnel. |
| `protocol` | `enum` | No | `http` (default, local CrateDB) or `https` (CrateDB Cloud and TLS hosts). |
| `username` | `string` | With `password` | Database user. Fill in together with `password`. |
| `password` | `string` | With `username` | Database password. |

- **Local CrateDB** (default user `crate`, no password): `protocol: http`, `port: 4200`, leave `username` and `password` empty.
- **CrateDB Cloud:** `protocol: https`, `port: 4200`, and the username and password of the cluster.
- Credentials are only sent over `https`. With `http`, the node refuses to run if a username or password is set.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operation` | `enum` | Yes | `query`, `insert`, `update`, `delete` or `ddl`. Default: `query`. |
| `sql` | `string` | Yes | One SQL statement. Use `?` placeholders for values. A trailing `;` is allowed. |
| `args` | `array` | No | Values for the `?` placeholders, in order. |
| `acknowledgeRisk` | `boolean` | Yes | Must be checked. Confirms that the SQL statement is trusted. Default: unchecked. |

### Adding the arguments

`args` is a list: **add the values one by one**, one item per `?` placeholder.

1. Click **+ Add Item** once for each `?` in the statement.
2. Fill item `0` with the value of the first `?`, item `1` with the second, and so on.
3. Use the trash icon next to an item to remove it.

Example for `INSERT INTO fusion_test2 (id, name, score) VALUES (?, ?, ?)`:

| Item | Value |
|------|-------|
| `0` | `1` |
| `1` | `alice` |
| `2` | `10` |

> The number of items must match the number of `?`. Items are matched by position, not by name.

> Each item can also be switched to **Expression** mode to take a value from an upstream node, e.g. `{{ input.id }}`.

### Rules checked before the request

- Only **one statement** per run. `SELECT 1; SELECT 2` is refused.
- The statement type must match the operation (e.g. a `DELETE` with operation `query` is refused).
- `acknowledgeRisk` must be checked.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values in `args` through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The CrateDB `_sql` response: `cols`, `rows`, `rowcount` and `duration`. |
| `error` | `Error` | Validation errors from the node, `CrateDB network error: ...`, or `CrateDB error [<status>]: <response>` from CrateDB. |

### Output Examples

The examples show the shape of the responses; `duration` changes on each run.

#### `query`

`SELECT id, name, score FROM fusion_test2`

```json
{
  "cols": ["id", "name", "score"],
  "rows": [[1, "alice", 10]],
  "rowcount": 1,
  "duration": 2.41
}
```

#### `insert`, `update`, `delete`

```json
{
  "cols": [],
  "rows": [[]],
  "rowcount": 1,
  "duration": 5.12
}
```

`rowcount` is the number of rows inserted, changed or deleted.

#### `ddl`

```json
{
  "cols": [],
  "rows": [[]],
  "rowcount": 1,
  "duration": 210.6
}
```

#### Error from CrateDB

```json
{
  "name": "Error",
  "message": "CrateDB error [404]: {\"error\":{\"message\":\"ColumnUnknownException[Column score unknown]\",\"code\":4043}}"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Use CrateDB in a workflow
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **CrateDB Node:** Runs the SQL statement.
3. **Log Node:** Displays the response.

### Example Configurations

#### Create a table (`ddl`)

```json
{
  "host": "localhost",
  "port": "4200",
  "protocol": "http",
  "operation": "ddl",
  "sql": "CREATE TABLE IF NOT EXISTS fusion_test2 (id INT PRIMARY KEY, name TEXT, score INT)",
  "acknowledgeRisk": true
}
```

#### Insert a row (`insert`)

```json
{
  "host": "localhost",
  "port": "4200",
  "protocol": "http",
  "operation": "insert",
  "sql": "INSERT INTO fusion_test2 (id, name, score) VALUES (?, ?, ?)",
  "args": [1, "alice", 10],
  "acknowledgeRisk": true
}
```

#### Make new rows visible (`ddl`)

```json
{
  "operation": "ddl",
  "sql": "REFRESH TABLE fusion_test2",
  "acknowledgeRisk": true
}
```

#### Read rows (`query`)

```json
{
  "operation": "query",
  "sql": "SELECT * FROM fusion_test2 WHERE score > ?",
  "args": [5],
  "acknowledgeRisk": true
}
```

#### Update a row (`update`)

```json
{
  "operation": "update",
  "sql": "UPDATE fusion_test2 SET score = ? WHERE id = ?",
  "args": [99, 1],
  "acknowledgeRisk": true
}
```

#### Delete a row (`delete`)

```json
{
  "operation": "delete",
  "sql": "DELETE FROM fusion_test2 WHERE id = ?",
  "args": [1],
  "acknowledgeRisk": true
}
```

#### Connect to CrateDB Cloud

```json
{
  "host": "my-cluster.aks1.westeurope.azure.cratedb.net",
  "port": "4200",
  "protocol": "https",
  "username": "admin",
  "password": "{{ secrets.CRATEDB_PASSWORD }}",
  "operation": "query",
  "sql": "SELECT name FROM sys.cluster",
  "acknowledgeRisk": true
}
```

> CrateDB is eventually consistent: a row written by `insert` or `update` may not appear in a `SELECT` right away. Run `REFRESH TABLE <table>` (operation `ddl`) before reading it, or query by primary key.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the password in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Always pass values through `?` placeholders and `args`. Never build the `sql` text from webhook or other untrusted values: that opens the door to SQL injection.
- Only check `acknowledgeRisk` for statements you wrote and trust.
- Use a database user with only the privileges the workflow needs (e.g. `DQL` only for a read workflow).
- `delete` and `DROP TABLE` cannot be undone.
- Use `https` for any remote cluster. The node refuses credentials over `http`.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Raw CrateDB SQL requires acknowledgeRisk to be true`
- **Cause:** `acknowledgeRisk` is unchecked.
- **Solution:** Check it.

#### `SQL statement type does not match CrateDB <operation> operation`
- **Cause:** The statement does not fit the selected operation (e.g. `UPDATE` with operation `insert`, or `REFRESH` with operation `query`).
- **Solution:** Pick the operation from the table in Overview.

#### `CrateDB accepts only one SQL statement per node execution`
- **Cause:** The `sql` contains more than one statement.
- **Solution:** Use one node per statement.

#### `CrateDB SQL statement is required`
- **Cause:** `sql` is empty.
- **Solution:** Write a statement.

#### `CrateDB credentials require HTTPS to avoid sending passwords over plaintext connections`
- **Cause:** `username` or `password` is set with `protocol: http`.
- **Solution:** Use `https`, or leave both empty for a local CrateDB without a password.

#### `CrateDB username and password must be provided together`
- **Cause:** Only one of the two is filled in.
- **Solution:** Fill in both, or neither.

#### `CrateDB host must be a hostname or IP address without protocol, credentials, port, or path`
- **Cause:** `host` contains `https://`, a port, a `/` or a space.
- **Solution:** Keep only the hostname; put the port in `port` and the scheme in `protocol`.

#### `CrateDB port must be an integer between 1 and 65535`
- **Cause:** Invalid `port`.
- **Solution:** Use `4200` (default) or the port of your proxy.

#### `CrateDB network error: fetch failed`
- **Cause:** The host cannot be reached (wrong host or port, firewall, or a local address used from the cloud).
- **Solution:** Check that the cluster is reachable from the Fusion engine. A local CrateDB needs a public URL (e.g. a tunnel) to be reached from the cloud.

#### `CrateDB error [404]: ... ColumnUnknownException[Column <name> unknown]`
- **Cause:** The column does not exist in the table. This also happens when `CREATE TABLE IF NOT EXISTS` was skipped because a table with the same name but other columns already existed.
- **Solution:** Check the table with `SHOW CREATE TABLE <table>` (operation `query`), or use another table name.

#### `CrateDB error [404]: ... RelationUnknown`
- **Cause:** The table does not exist.
- **Solution:** Create it first with operation `ddl`, and check the schema name (default `doc`).

#### `CrateDB error [400]: ...` on `insert` or `update`
- **Cause:** The number of `args` items does not match the number of `?`, or a value does not fit the column type.
- **Solution:** Add exactly one item per `?`, in the same order as in the statement.

#### `CrateDB error [401]: ...`
- **Cause:** Wrong username or password.
- **Solution:** Check the credentials of the cluster.

#### A `SELECT` does not return the row just inserted
- **Cause:** The table has not been refreshed yet.
- **Solution:** Run `REFRESH TABLE <table>` with operation `ddl` before the `SELECT`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.2.0 | 2026-12-01 | Added `update`, `delete` and `ddl` operations. Full documentation: connection, adding args, output examples, troubleshooting |
| 1.1.0 | 2026-08-05 | CrateDB Cloud authentication and HTTPS |

<!-- /SECTION: changelog -->
