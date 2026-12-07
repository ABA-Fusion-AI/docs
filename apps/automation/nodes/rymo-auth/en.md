---
node_id: "rymo-auth"
title: "Rymo Authentication"
description: "Authenticate users with Argon2 password hashing/verification and build safe user payloads from PostgreSQL tables without leaking password hashes."
category: "database-and-storage"
subcategory: "postgresql"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - rymo
  - auth
  - argon2
  - password
  - postgresql
related_nodes:
  - rymo-query
  - rymo-create
  - rymo-update
  - log
---

<!-- SECTION: overview -->
# Rymo Authentication

> **Category:** Database & Storage&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage **Argon2 authentication** against PostgreSQL without schema generation: hash passwords (`hashPassword`), verify a plain password against a stored hash (`verifyPassword`), authenticate users and return a sanitized payload (`authenticate`), or construct a user payload with joined relations (`constructPayload`).

### Use Cases

- **User Login (`authenticate`):** Look up a user by email/username, verify `plainPassword` with Argon2, and return a clean payload (automatically stripping password columns)
- **User Registration (`hashPassword`):** Hash a user's password using `argon2id` (default), `argon2i`, or `argon2d` before saving with **Rymo Create**
- **Session / JWT Payload Building (`constructPayload`):** Fetch user columns plus related profile/role tables via `include`

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Security:** Password columns (`password`, `password_hash`, `passwordHash`, `hashedPassword`, etc.) are automatically blocked from `payload` and stripped from returned user objects.

### Operations

| Operation | Description | Key Required Fields |
|-----------|-------------|---------------------|
| `authenticate` | Find user via `filters`, verify `plainPassword`, and return `payload` | `tableName`, `useFilters`, `filters`, `plainPassword`, `payload` |
| `hashPassword` | Hash `passwordToHash` using configured Argon2 options | `passwordToHash` |
| `verifyPassword` | Verify `plainPassword` against `hashedPassword` (no DB query) | `plainPassword`, `hashedPassword` |
| `constructPayload` | Find user via `filters` and build `payload` without password check | `tableName`, `useFilters`, `filters`, `payload` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `databaseUrl` | `string` | ✅ Yes | — | PostgreSQL connection URL. |
| `schema` | `string` | ❌ No | `public` | PostgreSQL schema name. |
| `tableName` | `string` | ❌ No | `users` | Users table name. |
| `operation` | `enum` | ✅ Yes | `authenticate` | Operation: `authenticate`, `hashPassword`, `verifyPassword`, or `constructPayload`. |
| `passwordHashStrategy` | `enum` | ❌ No | `argon2id` | Argon2 variant (`argon2id`, `argon2i`, `argon2d`). |
| `passwordField` | `string` | ❌ No | `password` | Column name storing the hashed password in `tableName`. |
| `memoryCost` | `number` | ❌ No | `65536` | Argon2 memory cost in KiB (`2^16`). |
| `timeCost` | `number` | ❌ No | `3` | Argon2 time cost (iterations). |
| `parallelism` | `number` | ❌ No | `1` | Argon2 parallelism factor. |
| `useFilters` | `boolean` | ❌ No | `false` | Enable `filters` to locate the user record. |
| `filters` | `string` | When `useFilters = true` | `{}` | JSON filter object (e.g., `{"email": "alice@example.com"}`). |
| `payload` | `string` | ✅ Yes | `[]` | JSON array of `{ table, column, alias? }` items to include in the output payload. |
| `useInclude` | `boolean` | ❌ No | `false` | Join related tables when building `payload`. |
| `include` | `string` | When `useInclude = true` | `{}` | JSON relation configuration for joined tables. |
| `plainPassword` | `string` | For `authenticate` / `verifyPassword` | `""` | Plain-text password to verify. |
| `hashedPassword` | `string` | For `verifyPassword` | `""` | Stored Argon2 hash to verify against. |
| `passwordToHash` | `string` | For `hashPassword` | `""` | Plain-text password to hash. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`authenticate`)

```json
{
  "databaseUrl": "[[secrets.DATABASE_URL]]",
  "tableName": "users",
  "operation": "authenticate",
  "useFilters": true,
  "filters": "{\"email\": \"alice@example.com\"}",
  "plainPassword": "[[Trigger.body.password]]",
  "payload": "[{\"table\":\"users\",\"column\":\"id\"},{\"table\":\"users\",\"column\":\"email\"},{\"table\":\"users\",\"column\":\"name\"}]"
}
```

### Example Output (`authenticate`)

```json
{
  "authenticated": true,
  "payload": {
    "id": 1,
    "email": "alice@example.com",
    "name": "Alice"
  }
}
```

### Example Output (`hashPassword`)

```json
{
  "hashedPassword": "$argon2id$v=19$m=65536,t=3,p=1$..."
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Authenticate user with Argon2 and build safe payload
```

1. **Manual Trigger** (or a Webhook trigger) provides user credentials.
2. **Rymo Authentication** queries the user row, verifies the Argon2 hash, and builds the sanitized `payload`.
3. **Log** outputs `{ authenticated, payload }` (pass `payload` downstream to `authPayload` on scoped Rymo nodes).

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `User not found with the provided filters` | `filters` didn't match any row or `useFilters` is `false` | Enable `useFilters` and verify the exact filter field/value (e.g., `{"email": "..."}`). |
| `Invalid password` | `plainPassword` doesn't match the stored Argon2 hash | Verify `passwordField` points to the column holding the `$argon2...` hash. |
| `Password hash cannot be included in payload` | `payload` explicitly requests a password column | Remove `password` / `password_hash` from the `payload` array. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Rymo Create](/docs/rymo-create) – Store new users with the hash from `hashPassword`
- [Rymo Query](/docs/rymo-query) – Pass `authPayload` into user-scoped queries
- [Rymo Update](/docs/rymo-update) – Update user profiles with `useUserScoping`
- [Log](/docs/log) – Inspect authentication output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation for Rymo Authentication |

<!-- /SECTION: changelog -->
