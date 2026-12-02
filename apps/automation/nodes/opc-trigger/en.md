---
node_id: "opc-trigger"
title: "OPC Trigger"
description: "Monitor OPC UA nodes via an HTTP proxy for value changes and trigger workflows automatically with error reporting."
category: "triggers-and-ingress"
subcategory: "industrial-protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-02"
author: "Fusion Team"
tags:
  - opc
  - opc-ua
  - trigger
  - industrial-iot
  - scada
  - polling
  - telemetry
related_nodes:
  - opc
  - function
  - if
  - log
---

<!-- SECTION: overview -->
# OPC Trigger

> **Category:** Triggers & Ingress&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Continuously polls one or more **OPC UA** node IDs through an **OPC HTTP Proxy** (`POST {endpointUrl}/read`) and triggers your workflow whenever a monitored node's value changes. Proxy errors (such as `401 Unauthorized`, `404 Not Found`, or network failures) are routed cleanly to the `error` output with deduplication so repeated identical failures do not spam downstream nodes.

### Use Cases

- **Real-Time Sensor Monitoring:** Watch `ns=2;s=Temperature` or `ns=2;s=Pressure` and trigger alerts when values change
- **Multi-Tag SCADA Ingestion:** Poll multiple OPC node IDs in a single trigger and route each change event by `nodeId`
- **Fault & Disconnection Detection:** Connect the `error` output to an alerting node to catch proxy `401`/`404` or timeout errors immediately

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | Bearer token sent in the `Authorization: Bearer <apiKey>` header to the OPC HTTP proxy. |
| `endpointUrl` | `string` | ✅ Yes | — | Base `http://` or `https://` URL of the OPC HTTP proxy (e.g., `http://localhost:3039`). Do **not** pass an `opc.tcp://` URL or include credentials, query parameters, or fragments. |
| `nodeIds` | `string[]` | ✅ Yes | — | Array of non-empty OPC node IDs to monitor (e.g., `ns=2;s=Temperature`). Duplicates are automatically removed. |
| `pollingInterval` | `number` | ❌ No | `1000` | Polling interval in milliseconds (`250`–`60000`). |

### Proxy Contract (`POST {endpointUrl}/read`)

Your OPC HTTP proxy must accept:
- **Method:** `POST`
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer <apiKey>`
- **Body:** `{ "nodeId": "ns=2;s=Temperature" }`
- **Response (`200 OK`):** JSON object containing at least `value` (and optionally `dataType`, `quality`, `timestamp`):
```json
{
  "nodeId": "ns=2;s=Temperature",
  "value": 22,
  "dataType": "Double",
  "quality": "Good",
  "timestamp": "2026-12-02T21:45:22.544Z"
}
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This is a **Trigger** node and has no upstream input ports. It begins polling at `pollingInterval` when the workflow is started.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Emitted on the first successful read and whenever `value` changes for any monitored `nodeId` |
| `error` | `object` | Emitted when a proxy read fails (HTTP error, invalid JSON, missing `value`, or 10-second timeout), deduplicated per `nodeId` + error signature |

### Output Examples

**`success`:**
```json
{
  "nodeId": "ns=2;s=Temperature",
  "value": 22,
  "previousValue": 21,
  "dataType": "Double",
  "timestamp": "2026-12-02T21:45:22.544Z",
  "quality": "Good",
  "changeDetected": true
}
```

**`error`:**
```json
{
  "nodeId": "ns=2;s=Bad",
  "error": "OPC proxy read failed (HTTP 404 Not Found): Node not found",
  "statusCode": 404,
  "timestamp": "2026-12-02T15:13:08.497Z"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Monitor multiple OPC nodes and log both value changes and errors
```

### How It Works

1. **OPC Trigger** polls `ns=2;s=Temperature` and `ns=2;s=Pressure` every `2000` ms via `http://localhost:3039`.
2. Whenever a value changes, **OPC Trigger** emits the update on `success` to **Log**; any proxy or read errors are emitted on `error` to **Log**.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Endpoint URL must be the HTTP proxy URL... Do not use the opc.tcp:// server URL here.`

**Cause:** `endpointUrl` was set to an `opc.tcp://` address or port `53530` instead of the HTTP proxy URL.

**Solution:** Point `endpointUrl` to your HTTP proxy (e.g., `http://localhost:3039` or its HTTPS tunnel URL).

#### `OPC proxy read failed (HTTP 401 Unauthorized)`

**Cause:** The `apiKey` does not match the Bearer token expected by the OPC HTTP proxy.

**Solution:** Verify `apiKey` matches the proxy configuration.

#### `fetch failed` on `error` output

**Cause:** The OPC HTTP proxy is unreachable, stopped, or (when using a tunnel) the tunnel expired or pointed to `localhost` (IPv6 `::1`) while the proxy listened on IPv4 `127.0.0.1`.

**Solution:** Confirm the proxy is running and reachable from the workflow runner (use `127.0.0.1` when forwarding ports locally).

### Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `Endpoint URL must be the HTTP proxy URL...` | Non-HTTP(S) URL or port `53530` | Use `http://` or `https://` proxy URL |
| `Polling interval must be an integer between 250 and 60000 ms` | `pollingInterval` out of range | Set `pollingInterval` between `250` and `60000` |
| `OPC proxy returned non-JSON data` | Proxy returned HTML/text instead of JSON | Ensure `endpointUrl` points to the HTTP proxy `/read` base URL |
| `OPC proxy read timed out after 10000 ms` | Proxy did not respond within 10s | Check proxy health and network connectivity |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [OPC](/docs/opc) – Read, write, and browse OPC UA nodes on demand
- [Function](/docs/function) – Parse OPC `value` payloads or compute deltas from `previousValue`
- [If](/docs/if) – Route alerts when `value` exceeds thresholds or `statusCode` is present
- [Log](/docs/log) – Inspect incoming OPC trigger events and errors

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-02 | Updated documentation covering HTTP proxy contract, multi-`nodeIds` polling, `error` output reporting, and example workflow |

<!-- /SECTION: changelog -->
