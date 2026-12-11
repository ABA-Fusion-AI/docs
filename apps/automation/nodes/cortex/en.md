---
node_id: "cortex"
title: "Cortex"
description: "Run analyzers and manage jobs on a Cortex threat intelligence server: list analyzers, submit an observable for analysis, and read or delete jobs."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-11"
author: "Fusion Team"
tags:
  - cortex
  - thehive
  - strangebee
  - threat-intelligence
  - security
  - analyzer
  - observable
  - soc
  - integration
  - peer-only
related_nodes:
  - cortex-action
  - virus-total
  - abuse-ipdb
  - grey-noise
  - censys
  - if
---

<!-- SECTION: header -->
# Cortex

> **Category:** Peer-only Integrations | **Type:** Action Node

Submit an observable — an IP, domain, URL or hash — to a [Cortex](https://docs.strangebee.com/cortex/) server for analysis, and manage the resulting jobs. Cortex is StrangeBee's analysis engine, usually deployed alongside TheHive in a security operations centre.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Cortex** node calls the [Cortex REST API](https://docs.strangebee.com/cortex/api/api-guide) on your own server, authenticating with a Bearer API key. It offers five operations covering the normal analysis cycle: discover the available analyzers, run one against an observable, then follow or clean up the job it creates.

Running an analyzer is **asynchronous**. The call returns a job straight away, and you poll `getJob` until the report is ready.

Because the API key travels on every request, the node enforces HTTPS for anything other than localhost, refuses to follow redirects, and strips the key out of its own error messages.

### Key Features

- **Five operations:** List analyzers, run one, get a job, list jobs, delete a job
- **Any analyzer:** Works with whatever analyzers your Cortex instance has installed
- **TLP support:** Tag each submission with its Traffic Light Protocol level
- **Analyzer parameters:** Pass per-run options as a JSON object
- **Cache bypass:** `force` re-runs an analyzer instead of returning a cached report
- **Secret redaction:** The API key is replaced with `[REDACTED]` in every error message
- **Transport safety:** HTTPS is required off-localhost, and redirects are refused rather than followed with the key attached

### Use Cases

- Enrich a security alert by running an analyzer on the source IP
- Check a suspicious hash against every configured analyzer
- Trigger analysis automatically when a TheHive case is created
- Poll for an analysis report and branch on the verdict
- Clean up old jobs on a schedule

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Cortex server URL **without** `/api`, e.g. `https://cortex.example.com`. Include any installation subpath. Supports expressions |
| `apiKey` | `string` | ✅ Yes | — | Cortex Bearer API key. Stored as a secret. Supports expressions |

#### Host Rules

The URL is validated before any request is sent, and is rejected if it:

- isn't an absolute `http://` or `https://` URL;
- contains a username or password (`https://user:pass@host`);
- contains a query string (`?`) or a fragment (`#`);
- uses plain `http://` for anything other than `localhost`, `127.0.0.1` or `[::1]`.

Trailing slashes are removed, and `/api` is appended automatically — so enter `https://cortex.example.com`, not `https://cortex.example.com/api`.

> Plain HTTP is refused off-localhost because the API key is sent on every request. Redirects are **not** followed, for the same reason: a redirect is reported as an error rather than silently forwarding the key to another host.

### Operations

| Operation | Method | Endpoint | Purpose |
|-----------|--------|----------|---------|
| `listAnalyzers` | `GET` | `/api/analyzer` | List the analyzers installed on the server |
| `runAnalyzer` | `POST` | `/api/analyzer/{analyzerId}/run` | Submit an observable for analysis |
| `getJob` | `GET` | `/api/job/{jobId}` | Fetch a job and its report |
| `listJobs` | `POST` | `/api/job/_search` | List all jobs |
| `deleteJob` | `DELETE` | `/api/job/{jobId}` | Delete a job |

> `listJobs` sends an empty search query, so it returns everything the server gives back by default. There is no filter or pagination parameter on this node.

### Parameters for `runAnalyzer`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `analyzerId` | `string` | ✅ Yes | — | The analyzer to run. Get the ID from `listAnalyzers` |
| `dataType` | `string` | ✅ Yes | — | Observable type: `ip`, `domain`, `url`, `hash`, `mail`, `fqdn`… |
| `data` | `string` | ✅ Yes | — | The observable itself, e.g. `8.8.8.8` |
| `tlp` | `number \| string` | ❌ No | `2` | Traffic Light Protocol level, `0` to `3` |
| `message` | `string` | ❌ No | — | A free-text note attached to the run |
| `parameters` | `object \| string` | ❌ No | — | Analyzer-specific options as a JSON object |
| `force` | `boolean` | ❌ No | `false` | `true` re-runs the analyzer instead of returning a cached report |

> **`dataType: "file"` is not supported.** File analysis needs a multipart upload, which this node cannot do. It fails with a clear message.

#### TLP Levels

| Value | Level | Meaning |
|-------|-------|---------|
| `0` | White | Unrestricted |
| `1` | Green | Community |
| `2` | Amber | Limited distribution (**default**) |
| `3` | Red | Named recipients only |

Accepted as a number (`2`) or as a string (`"2"`).

#### Analyzer Parameters

Pass either a JSON object or a JSON string. Both of these work:

```json
{ "parameters": { "max_tlp": 3, "verbose": true } }
```

```json
{ "parameters": "{\"max_tlp\": 3, \"verbose\": true}" }
```

An array or any non-object value is rejected.

### Parameters for `getJob` and `deleteJob`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `jobId` | `string` | ✅ Yes | The job identifier returned by `runAnalyzer` |

### Timeout

Every request is given **30 seconds**. This isn't configurable. Since analysis is asynchronous, the limit applies to the API call rather than to the analysis itself — a long-running analyzer is fine, because you poll for its result separately.

### API Key

Create a key in Cortex under **Organization → Users**. Store it in Fusion's secret system:

```json
{
  "apiKey": "{{secrets.cortexApiKey}}"
}
```

> ⚠️ Never save a real API key inside a workflow file. Exported workflow JSON is often committed to Git, where the key becomes readable by anyone with repository access.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read — every value comes from the node's parameters |

> To analyse an observable from a previous node, bind it with an expression, e.g. `data: {{input.sourceIp}}`.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Cortex response, passed through unchanged |
| `error` | `Error` | A validation, authentication, API, timeout or network failure |

An operation that succeeds with an empty body — typically `deleteJob` — returns `{ "success": true }`.

### Response Shapes

Responses come straight from Cortex and depend on your server version.

**`listAnalyzers`** returns an array of analyzers:

```json
[
  {
    "id": "VirusTotal_GetReport_3_0",
    "name": "VirusTotal_GetReport",
    "version": "3.0",
    "dataTypeList": ["ip", "domain", "hash", "url"]
  }
]
```

**`runAnalyzer`** returns the newly created job. The report is not ready yet:

```json
{
  "id": "a1b2c3d4e5f6",
  "analyzerId": "VirusTotal_GetReport_3_0",
  "status": "Waiting",
  "dataType": "ip",
  "data": "8.8.8.8",
  "date": 1796000000000
}
```

**`getJob`** returns the same job with its current `status` — `Waiting`, `InProgress`, `Success` or `Failure` — and, once finished, its `report`.

> Connect a **Log** node the first time to see the exact fields your Cortex version returns.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List Available Analyzers

Run this first to discover the analyzer IDs your server offers.

```json
{
  "operation": "listAnalyzers",
  "host": "https://cortex.example.com",
  "apiKey": "{{secrets.cortexApiKey}}"
}
```

---

### Example: Analyse an IP Address

```json
{
  "operation": "runAnalyzer",
  "host": "https://cortex.example.com",
  "apiKey": "{{secrets.cortexApiKey}}",
  "analyzerId": "VirusTotal_GetReport_3_0",
  "dataType": "ip",
  "data": "8.8.8.8",
  "tlp": 2
}
```

Returns a job. Keep its `id` to fetch the report.

---

### Example: Analyse an IP from the Previous Node

```json
{
  "operation": "runAnalyzer",
  "host": "https://cortex.example.com",
  "apiKey": "{{secrets.cortexApiKey}}",
  "analyzerId": "AbuseIPDB_1_0",
  "dataType": "ip",
  "data": "{{input.sourceIp}}",
  "message": "Automatic enrichment from alert {{input.alertId}}"
}
```

---

### Example: Force a Fresh Run with Options

Bypass the cached report and pass analyzer-specific options.

```json
{
  "operation": "runAnalyzer",
  "host": "https://cortex.example.com",
  "apiKey": "{{secrets.cortexApiKey}}",
  "analyzerId": "VirusTotal_GetReport_3_0",
  "dataType": "hash",
  "data": "44d88612fea8a8f36de82e1278abb02f",
  "tlp": 3,
  "force": true,
  "parameters": { "max_tlp": 3 }
}
```

---

### Example: Fetch the Report

```json
{
  "operation": "getJob",
  "host": "https://cortex.example.com",
  "apiKey": "{{secrets.cortexApiKey}}",
  "jobId": "{{input.id}}"
}
```

Check whether it's finished with an **If** node:

```javascript
{{ output.status === "Success" }}
```

---

### Example: Delete a Job

```json
{
  "operation": "deleteJob",
  "host": "https://cortex.example.com",
  "apiKey": "{{secrets.cortexApiKey}}",
  "jobId": "a1b2c3d4e5f6"
}
```

Returns `{ "success": true }`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Use Cortex in a workflow
```

### Common Patterns

- **Alert enrichment:** Webhook (SIEM alert) → Cortex (`runAnalyzer`) → Wait → Cortex (`getJob`) → If (verdict) → Notification
- **Poll until ready:** Cortex (`runAnalyzer`) → Loop [ Wait → Cortex (`getJob`) → If (`status` is `Success`) ] → Report
- **Multi-source check:** Cortex (`runAnalyzer`) in parallel with GreyNoise and AbuseIPDB → Function (combine verdicts)
- **Housekeeping:** Cron → Cortex (`listJobs`) → Function (pick old jobs) → Cortex (`deleteJob`)

> Analysis is asynchronous, so always put a wait between `runAnalyzer` and `getJob`. Fetching the job immediately returns `Waiting`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Security Error: Cortex host must use HTTPS because the API key is sent on every request`

**Cause:** `host` uses `http://` for something other than localhost.

**Solution:** Use `https://`. Plain HTTP is only allowed for `localhost`, `127.0.0.1` and `[::1]`, where the request never leaves the machine.

#### `Cortex: host must be an HTTP(S) URL without credentials, query strings or fragments.`

**Cause:** The URL embeds a username and password, or carries a `?` or `#`.

**Solution:** Enter just the server URL, e.g. `https://cortex.example.com`. Authentication goes in `apiKey`, not in the URL.

#### `Cortex: host must be an absolute HTTP(S) URL.`

**Cause:** The value isn't a complete URL — the scheme is probably missing.

**Solution:** Include `https://` at the front.

#### `Cortex: <field> is required for <operation>.`

**Cause:** A parameter the chosen operation needs is empty or whitespace only.

**Solution:** Fill it in. `runAnalyzer` needs `analyzerId`, `dataType` and `data`; `getJob` and `deleteJob` need `jobId`.

#### `Cortex: dataType=file requires multipart file upload, which this node does not support.`

**Cause:** You set `dataType` to `file`.

**Solution:** This node handles text observables only. For file analysis, submit the file through the Cortex web interface or its API directly. Analysing the file's **hash** instead works well in many cases.

#### `Cortex: parameters must be a valid JSON object.`

**Cause:** `parameters` is a string that isn't valid JSON, or parses to an array or a scalar.

**Solution:** Use a JSON object with double-quoted keys, e.g. `{"max_tlp": 3}`.

#### `Cortex: tlp must be 0, 1, 2 or 3.`

**Cause:** The TLP value is outside the range, or isn't a whole number.

**Solution:** Use `0`, `1`, `2` or `3`, as a number or a string.

#### `Cortex ... HTTP 302` or a redirect error

**Cause:** The server answered with a redirect, which the node deliberately refuses to follow so the API key isn't forwarded elsewhere. Often caused by a missing subpath in `host`, or an HTTP-to-HTTPS redirect.

**Solution:** Point `host` at the final URL, including any installation subpath.

#### `Cortex network or response-read failure`

**Cause:** The server was unreachable, the TLS certificate was rejected, or the request passed 30 seconds.

**Solution:** Check the host, the network route and the certificate. A self-signed certificate needs its CA trusted by the Fusion server.

#### A job stays `Waiting` forever

**Cause:** Cortex has no worker available, or the analyzer is misconfigured.

**Solution:** Check the analyzer and the worker status in the Cortex interface. This is a server-side matter, not a node error.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Cortex: apiKey must not contain line breaks.` | A stray newline in the key | Re-copy the key |
| `Cortex: <field> must be a valid ID` | The ID is `.` or `..` | Use a real identifier |
| `Cortex: message must be text.` | `message` isn't a string | Pass text |
| `Cortex: force must be a boolean.` | `force` isn't `true`/`false` | Use a boolean |
| `Cortex ...: HTTP 401` | The API key is invalid | Check the key and its permissions |
| `Cortex ...: HTTP 404` | The analyzer or job doesn't exist | Verify the ID with `listAnalyzers` or `listJobs` |
| `Cortex ...: unexpected non-JSON response` | An HTML page came back, often a proxy or login page | Check `host` and anything sitting in front of Cortex |

> Error messages include the operation and URL for diagnosis, truncated to 300 characters. The API key is always replaced with `[REDACTED]`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: security -->
## Security

- **Store the API key as a secret.** Never place it directly in workflow parameters or exported examples.
- **HTTPS is enforced** for every host except loopback addresses, because the key is sent on each request.
- **Redirects are refused** rather than followed, so the key is never forwarded to an unexpected host.
- **Errors are sanitised:** the key is redacted, `Bearer` tokens are masked, control characters are stripped and the text is truncated.
- **Mind the TLP.** It tells the analyzer how widely the observable may be shared. Submitting sensitive data to a third-party analyzer can disclose it externally — `tlp: 0` (white) means unrestricted.

<!-- /SECTION: security -->

---

<!-- SECTION: related -->
## Related

- [Cortex Action](../cortex-action/en.md) - The companion Cortex node
- [VirusTotal](../virus-total/en.md) - Query VirusTotal directly, without Cortex
- [AbuseIPDB](../abuse-ipdb/en.md) - Check abuse reports for an IP
- [GreyNoise](../grey-noise/en.md) - Tell internet background noise from targeted activity
- [Cortex API documentation](https://docs.strangebee.com/cortex/api/api-guide) - Full endpoint reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-11 | Documented the five operations, all parameters, the host and transport rules, and the full error reference |
| 1.0.0 | 2026-08-04 | Initial placeholder documentation |

<!-- /SECTION: changelog -->
