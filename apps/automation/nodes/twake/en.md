---
node_id: "twake"
title: "Twake"
description: "Work with Twake Legacy workspaces, channels and channel feeds: list workspaces and channels, read a page of messages, and post a message to a channel."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-11"
author: "Fusion Team"
tags:
  - twake
  - linagora
  - messaging
  - collaboration
  - chat
  - channels
  - workspace
  - integration
  - peer-only
related_nodes:
  - slack-action
  - mattermost
  - rocket-chat
  - function
  - cron
---

<!-- SECTION: header -->
# Twake

> **Category:** Peer-only Integrations | **Type:** Action Node

Read and post to a self-hosted [Twake Legacy](https://github.com/linagora/twake-legacy) instance. List the workspaces of a company, list a workspace's channels, read a page of a channel's feed, or post a message to a channel.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Twake** node calls the internal REST API of a Twake Legacy server, under `/internal/services`, authenticating with a Bearer access token.

Twake organises data in three levels — **company → workspace → channel** — and the node mirrors that. Every operation needs a `companyId`; most also need a `workspaceId`, and the message operations need a `channelId` too.

Because the token is sent on every request, the node requires HTTPS for anything other than localhost, refuses to follow redirects, and strips both the access token and the page token out of its error messages.

### Key Features

- **Four operations:** List workspaces, list channels, read a feed page, post a message
- **Raw API responses:** Results are passed through exactly as Twake returns them, pagination metadata included
- **Paging:** `limit` and `pageToken` on all three list operations
- **Adjustable timeout:** From 1 ms up to 5 minutes, 30 seconds by default
- **Token redaction:** Both the access token and the page token are replaced with `[REDACTED]` in errors, in all their encoded forms
- **Transport safety:** HTTPS is required off-localhost, and redirects are refused rather than followed with the token attached

### Use Cases

- Post a build or alert notification into a team channel
- Archive a channel's messages into a database
- Discover the workspace and channel IDs needed by other workflows
- Relay messages between Twake and another chat platform
- Send a daily summary to a channel on a schedule

> This node targets **Twake Legacy**, the earlier Twake generation. It is not compatible with Twake Mail or the newer Twake Workplace APIs.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | ✅ Yes | — | Instance origin, e.g. `https://twake.example.com`. Supports expressions |
| `accessToken` | `string` | ✅ Yes | — | Twake Legacy Bearer access token. Supports expressions |
| `companyId` | `string` | ✅ Yes | — | Company ID. Needed by **every** operation. Supports expressions |
| `timeoutMs` | `number` | ❌ No | `30000` | Request timeout in milliseconds, 1 to 300000 (5 minutes) |

#### Instance URL Rules

`baseUrl` must be a bare **origin** — scheme and host only. It's rejected if it has:

- a path of any kind, including `/api` or a subpath (unlike some other nodes, no installation subpath is allowed);
- a query string (`?`) or a fragment (`#`);
- a username or password (`https://user:pass@host`);
- plain `http://` for anything other than `localhost`, `127.0.0.1` or `[::1]`.

Trailing slashes are removed for you. So enter `https://twake.example.com` — not `https://twake.example.com/api` or `https://twake.example.com/twake`.

> Plain HTTP is refused off-localhost because the access token is sent on every request. Redirects are **not** followed either: a redirect is reported as an error rather than silently forwarding the token to another host.

### Operations

| Operation | Method | Endpoint (under `/internal/services`) | Purpose |
|-----------|--------|---------------------------------------|---------|
| `getWorkspaces` | `GET` | `/workspaces/v1/companies/{companyId}/workspaces` | List the company's workspaces |
| `getChannels` | `GET` | `/channels/v1/companies/{companyId}/workspaces/{workspaceId}/channels` | List a workspace's channels |
| `getMessages` | `GET` | `/messages/v1/companies/{companyId}/workspaces/{workspaceId}/channels/{channelId}/feed` | Read one page of a channel's feed |
| `sendMessage` | `POST` | `/messages/v1/companies/{companyId}/threads` | Post a message to a channel |

The default operation is `getChannels`.

### Parameters by Operation

| Parameter | `getWorkspaces` | `getChannels` | `getMessages` | `sendMessage` |
|-----------|:---------------:|:-------------:|:-------------:|:-------------:|
| `companyId` | ✅ | ✅ | ✅ | ✅ |
| `workspaceId` | — | ✅ | ✅ | ✅ |
| `channelId` | — | — | ✅ | ✅ |
| `content` | — | — | — | ✅ |
| `limit` | optional | optional | optional | — |
| `pageToken` | optional | optional | optional | — |

| Parameter | Type | Description |
|-----------|------|-------------|
| `workspaceId` | `string` | Workspace ID. Find it with `getWorkspaces` |
| `channelId` | `string` | Channel ID. Find it with `getChannels` |
| `content` | `string` | The message text. Rendered as a multi-line field |
| `limit` | `number` | Page size. Must be a positive whole number |
| `pageToken` | `string` | Token for the next page, taken from the previous response |

All of these support expressions.

### Paging

The three list operations return **one page**, exactly as the API sends it, including whatever pagination metadata Twake includes. The node does not merge pages for you.

To walk through a feed, read the next-page token from the response and feed it back as `pageToken` on the following run.

> `limit` and `pageToken` are sent as the query parameters `limit` and `page_token`.

### Posting a Message

`sendMessage` creates a **new discussion thread** in the channel. It does not reply to an existing thread, and there's no parameter for a thread ID. The request body is built for you:

```json
{
  "resource": {
    "participants": [
      {
        "type": "channel",
        "id": "<channelId>",
        "company_id": "<companyId>",
        "workspace_id": "<workspaceId>"
      }
    ]
  },
  "options": { "message": { "text": "<content>" } }
}
```

Only plain text is supported — there are no parameters for attachments, formatting blocks or reactions.

### Access Token

Store the token in Fusion's secret system and reference it:

```json
{
  "accessToken": "{{secrets.twakeAccessToken}}"
}
```

> ⚠️ Never save a real token inside a workflow file. Exported workflow JSON is often committed to Git, where the token becomes readable by anyone with repository access.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read — every value comes from the node's parameters |

> To post a message built by a previous node, bind it with an expression, e.g. `content: {{input.text}}`.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Twake response, passed through unchanged |
| `error` | `Error` | A validation, authentication, API, timeout or network failure |

> An empty response body is treated as an **error**, not a success: every operation is expected to return JSON.

### Response Shapes

Responses come straight from Twake and depend on your server version. A list operation typically returns a `resources` array plus paging metadata:

```json
{
  "resources": [
    {
      "id": "8f2c1a40-...",
      "name": "general",
      "company_id": "1a2b3c...",
      "workspace_id": "4d5e6f..."
    }
  ],
  "next_page_token": "eyJvZmZzZXQiOjIwfQ=="
}
```

> The exact field names vary by version. Connect a **Log** node the first time to see what your server returns, especially for the next-page token, whose name you need for paging.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List the Company's Workspaces

Run this first to discover your workspace IDs.

```json
{
  "operation": "getWorkspaces",
  "baseUrl": "https://twake.example.com",
  "accessToken": "{{secrets.twakeAccessToken}}",
  "companyId": "1a2b3c4d-5e6f-7890-abcd-ef1234567890"
}
```

---

### Example: List a Workspace's Channels

```json
{
  "operation": "getChannels",
  "baseUrl": "https://twake.example.com",
  "accessToken": "{{secrets.twakeAccessToken}}",
  "companyId": "1a2b3c4d-5e6f-7890-abcd-ef1234567890",
  "workspaceId": "4d5e6f70-1234-5678-9abc-def012345678"
}
```

---

### Example: Post a Message to a Channel

```json
{
  "operation": "sendMessage",
  "baseUrl": "https://twake.example.com",
  "accessToken": "{{secrets.twakeAccessToken}}",
  "companyId": "1a2b3c4d-5e6f-7890-abcd-ef1234567890",
  "workspaceId": "4d5e6f70-1234-5678-9abc-def012345678",
  "channelId": "8f2c1a40-abcd-1234-5678-90abcdef1234",
  "content": "Deployment finished successfully ✅"
}
```

---

### Example: Post a Message Built Upstream

```json
{
  "operation": "sendMessage",
  "baseUrl": "https://twake.example.com",
  "accessToken": "{{secrets.twakeAccessToken}}",
  "companyId": "{{secrets.twakeCompanyId}}",
  "workspaceId": "4d5e6f70-1234-5678-9abc-def012345678",
  "channelId": "8f2c1a40-abcd-1234-5678-90abcdef1234",
  "content": "Build #{{input.buildNumber}} failed on {{input.branch}}"
}
```

---

### Example: Read a Page of a Channel Feed

```json
{
  "operation": "getMessages",
  "baseUrl": "https://twake.example.com",
  "accessToken": "{{secrets.twakeAccessToken}}",
  "companyId": "1a2b3c4d-5e6f-7890-abcd-ef1234567890",
  "workspaceId": "4d5e6f70-1234-5678-9abc-def012345678",
  "channelId": "8f2c1a40-abcd-1234-5678-90abcdef1234",
  "limit": 50
}
```

---

### Example: Fetch the Next Page

Pass the token from the previous response.

```json
{
  "operation": "getMessages",
  "baseUrl": "https://twake.example.com",
  "accessToken": "{{secrets.twakeAccessToken}}",
  "companyId": "1a2b3c4d-5e6f-7890-abcd-ef1234567890",
  "workspaceId": "4d5e6f70-1234-5678-9abc-def012345678",
  "channelId": "8f2c1a40-abcd-1234-5678-90abcdef1234",
  "limit": 50,
  "pageToken": "{{input.next_page_token}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Use Twake in a workflow
```

### Common Patterns

- **Build notification:** CI webhook → Function (format the text) → Twake (`sendMessage`)
- **Daily summary:** Cron → Database (collect figures) → Function (build the message) → Twake (`sendMessage`)
- **Channel discovery:** Twake (`getWorkspaces`) → Function (pick a workspace) → Twake (`getChannels`) → Log
- **Feed archive:** Cron → Twake (`getMessages`) → Function (map the records) → Database
- **Alert relay:** Monitoring alert → If (severity) → Twake (`sendMessage`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Errors are prefixed with the operation, e.g. `Twake sendMessage: ...`, and include the URL without its query string.

### Common Issues

#### `Security Error: Twake baseUrl must use HTTPS because the access token is sent on every request`

**Cause:** `baseUrl` uses `http://` for something other than localhost.

**Solution:** Use `https://`. Plain HTTP is only allowed for `localhost`, `127.0.0.1` and `[::1]`.

#### `Twake: baseUrl must be an HTTP or HTTPS instance origin without a path, query or fragment.`

**Cause:** The URL has a path, a query string or a fragment. Adding `/api` is the usual mistake — the node appends the API path itself.

**Solution:** Enter the origin only: `https://twake.example.com`.

#### `Twake <operation>: <field> is required.`

**Cause:** A parameter the operation needs is empty or whitespace only. Note that whitespace alone doesn't count as a value, even though the field looks filled.

**Solution:** Fill it in. Check the parameter table above for which operation needs what.

#### `Twake: limit must be a positive integer.`

**Cause:** `limit` is zero, negative or not a whole number.

**Solution:** Use a whole number of 1 or more.

#### `Twake: timeoutMs must be an integer between 1 and 300000.`

**Cause:** The timeout is outside the allowed range.

**Solution:** Use a value between `1` and `300000` (5 minutes).

#### `Twake <operation>: timeout after N ms`

**Cause:** The server didn't answer within `timeoutMs`.

**Solution:** Raise `timeoutMs`, or check that the server is reachable and responsive.

#### `HTTP 401` or `HTTP 403`

**Cause:** The access token is invalid or expired, or the account can't see that company, workspace or channel.

**Solution:** Renew the token and check the account's access in Twake.

#### `HTTP 404`

**Cause:** One of the IDs doesn't exist, or the server doesn't expose this route. IDs are nested, so a channel ID only resolves inside the right workspace and company.

**Solution:** Confirm the IDs with `getWorkspaces` and `getChannels`, and check your Twake Legacy version.

#### `non-JSON response (text/html)`

**Cause:** An HTML page came back — often a login page, a proxy error or a reverse proxy misroute.

**Solution:** Check `baseUrl` and anything sitting in front of Twake. Confirm the internal API is reachable from the Fusion server.

#### A redirect is reported as an error

**Cause:** The node deliberately refuses redirects so the token isn't forwarded elsewhere.

**Solution:** Point `baseUrl` at the final origin — the one the redirect leads to.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Twake: accessToken must not contain line breaks.` | A stray newline in the token | Re-copy the token |
| `Twake: baseUrl must be an HTTP or HTTPS instance origin.` | Not a valid URL | Include `https://` and a hostname |
| `... network/request failure` | Server unreachable, DNS or TLS problem | Check the host, network and certificate |
| `... empty response, expected JSON.` | The server returned nothing | Check the server logs; the route may not exist |
| `Twake: unknown operation: <name>` | An unrecognised operation | Use one of the four listed values |

> Error messages are truncated to 300 characters. Both the access token and the page token are replaced with `[REDACTED]`, and the query string is stripped from the URL so the page token never appears.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: security -->
## Security

- **Store the access token as a secret.** Never place it directly in workflow parameters or exported examples.
- **HTTPS is enforced** for every host except loopback addresses, because the token is sent on each request.
- **Redirects are refused** rather than followed, so the token is never forwarded to an unexpected host.
- **Errors are sanitised:** both tokens are redacted in all their encoded forms, the query string is removed from the URL, and the text is truncated.
- **Mind what you archive.** Channel feeds can contain personal or confidential information; handle `getMessages` output accordingly downstream.

<!-- /SECTION: security -->

---

<!-- SECTION: related -->
## Related

- [Slack Action](/docs/slack-action) - Post messages to Slack instead
- [Function](/docs/function) - Format a message or walk through pages
- [Cron](/docs/cron) - Schedule recurring summaries or archives
- [Twake Legacy on GitHub](https://github.com/linagora/twake-legacy) - Source and API routes

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-11 | Documented the four operations, all parameters, the URL and transport rules, paging and the full error reference |
| 1.0.0 | 2026-08-04 | Initial placeholder documentation |

<!-- /SECTION: changelog -->
