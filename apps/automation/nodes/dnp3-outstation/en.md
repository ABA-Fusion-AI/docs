---
node_id: "dnp3-outstation"
title: "DNP3 Outstation"
description: "Act as a DNP3 outstation (RTU/IED) over TCP that responds to master station requests and triggers workflows on control, freeze, or time-sync events."
category: "triggers-and-ingress"
subcategory: "industrial-protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-02"
author: "Fusion Team"
tags:
  - dnp3
  - outstation
  - scada
  - rtu
  - industrial-iot
  - trigger
  - tcp
related_nodes:
  - dnp3-master
  - function
  - if
  - log
---

<!-- SECTION: overview -->
# DNP3 Outstation

> **Category:** Triggers & Ingress&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Run a real-wire **DNP3 Outstation (RTU/IED)** TCP server that responds to **DNP3 Master** station requests (reads, writes, Select-Before-Operate, freeze, and time synchronization), persists point state in memory, and triggers your workflow whenever a `control`, `freeze`, or `time-sync` command arrives.

### Use Cases

- **SCADA Command Receiver:** Trigger downstream automation whenever a DNP3 Master writes an `analog-output` setpoint or operates a `binary-output` breaker
- **RTU / IED Simulation & Testing:** Stand up a live DNP3 Outstation on port `20000` to test **DNP3 Master** workflows end-to-end
- **Counter Freeze & Clock Sync Audits:** Capture `freeze` and `time-sync` events in real time for industrial telemetry logging

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `transport` | `enum` | ❌ No | `TCP` | Transport layer: `TCP` (supported) or `Serial` (unsupported in cloud/serverless runtimes; throws a `Transport Error`). |
| `host` | `string` | ❌ No | `0.0.0.0` | Bind IP address or hostname for the TCP server (for `TCP` transport). IPv6 must use brackets, e.g., `[::1]`. |
| `port` | `number` | ❌ No | `20000` | TCP listening port (`1`–`65535`). |
| `serialPort` | `string` | ❌ No | — | Serial device path (shown when `transport` is `Serial`). |
| `baudRate` | `number` | ❌ No | `9600` | Serial baud rate (`300`–`115200`, shown when `transport` is `Serial`). |
| `outstationAddress` | `number` | ❌ No | `1` | DNP3 link-layer Outstation address (`0`–`65535`). Requests from a Master with a different address are ignored. |
| `eventBufferSize` | `number` | ❌ No | `1000` | Maximum number of buffered DNP3 events (`1`–`100000`). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This is a **Trigger** node and has no upstream input ports. It listens for incoming DNP3 TCP connections once the workflow is started.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Emitted whenever a Master executes a `control` (`write`, `select`, `operate`), `freeze`, or `time-sync` command |
| `error` | `Error` | Emitted if the TCP server fails to bind or receives invalid configuration |

### Output Example (`success`)

```json
{
  "type": "control",
  "operation": "write",
  "functionCode": 5,
  "pointType": "analog-output",
  "index": 0,
  "value": 123,
  "status": "SUCCESS",
  "outstationAddress": 1,
  "sourceAddress": 100,
  "timestamp": "2026-12-02T12:59:52.605Z",
  "event": {
    "type": "control",
    "operation": "write",
    "functionCode": 5,
    "pointType": "analog-output",
    "index": 0,
    "value": 123,
    "status": "SUCCESS",
    "outstationAddress": 1,
    "sourceAddress": 100,
    "timestamp": "2026-12-02T12:59:52.605Z"
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Listen for DNP3 Master commands and log events
```

### How It Works

1. **DNP3 Outstation** binds a TCP listener on `0.0.0.0:20000` with `outstationAddress: 1`.
2. When a **DNP3 Master** connects and sends a `write`, `select`, `operate`, `freeze`, or `time-sync` frame, the Outstation updates its internal point table and emits the event to **Log1**.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `EADDRINUSE` / Port already in use

**Cause:** Another Outstation workflow or process is already listening on port `20000`.

**Solution:** Stop the existing listener or configure a different `port` (e.g., `20001`).

#### `Transport Error: Serial DNP3 Outstation ... is not supported in this runtime environment`

**Cause:** `transport` was set to `Serial`, which requires OS-level serial hardware drivers not available in cloud containers.

**Solution:** Use `TCP` transport.

#### Master requests time out without triggering the Outstation

**Cause:** `outstationAddress` mismatch between Master and Outstation, or the Master is targeting an isolated container/host.

**Solution:** Verify both nodes use the same `outstationAddress` (default `1`) and reachable `host`:`port`.

### Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `Validation Error: Host must be a valid hostname or IP` | Invalid `host` containing spaces, protocol, or trailing characters | Use a clean IP or hostname (e.g., `0.0.0.0`) |
| `Validation Error: Port must be an integer between 1 and 65535` | Invalid `port` number | Use a valid TCP port (default `20000`) |
| `Transport Error: Serial DNP3 Outstation ... is not supported` | `Serial` selected in a TCP-only runtime | Switch `transport` to `TCP` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [DNP3 Master](/docs/dnp3-master) – Send `read`, `write`, `select`, `operate`, `freeze`, and `time-sync` commands to a DNP3 Outstation
- [Function](/docs/function) – Process incoming DNP3 point values and timestamps
- [If](/docs/if) – Branch workflows based on `pointType`, `index`, or `value`
- [Log](/docs/log) – Inspect incoming DNP3 Outstation events

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-02 | Updated documentation for real-wire TCP Outstation server, persisted writes, `freeze`/`time-sync` events, and example workflow |

<!-- /SECTION: changelog -->
