---
node_id: "dnp3-master"
title: "DNP3 Master"
description: "Communicate with DNP3 outstations (RTUs/IEDs) over TCP to read/write points, run Select-Before-Operate controls, freeze counters, and synchronize clocks."
category: "industrial-iot"
subcategory: "scada-protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-02"
author: "Fusion Team"
tags:
  - dnp3
  - master
  - scada
  - rtu
  - industrial-iot
  - tcp
related_nodes:
  - dnp3-outstation
  - function
  - if
  - log
---

<!-- SECTION: overview -->
# DNP3 Master

> **Category:** Industrial IoT&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Act as a **DNP3 Master** station communicating over real-wire TCP (`mode: "real-wire"`) with DNP3 Outstations (RTUs/IEDs). Supports reading all standard DNP3 point types, persisting `write` commands, 2-step Select-Before-Operate (`select` → `operate`), counter `freeze`, and `time-sync` with full 16-bit point indices (`0`–`65535`).

### Use Cases

- **SCADA Telemetry Polling:** Periodically `read` `analog-input`, `binary-input`, `counter`, `binary-input-event`, or `analog-input-event` points from field RTUs
- **Setpoint & Breaker Control:** Send direct `write` commands to `analog-output` / `binary-output` points, or chain `select` → `operate` for safety-critical controls
- **Counter Freeze & Time Sync:** Snapshot counters (`freeze`) and synchronize outstation clocks (`time-sync`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `transport` | `enum` | ❌ No | `TCP` | Transport layer: `TCP` (supported) or `Serial` (unsupported in cloud/serverless runtimes; throws a `Transport Error`). |
| `host` | `string` | ✅ Yes | — | Outstation IP address or hostname (for `TCP` transport), e.g., `127.0.0.1` or `192.168.1.50`. |
| `port` | `number` | ❌ No | `20000` | Outstation TCP port (`1`–`65535`). |
| `serialPort` | `string` | ❌ No | — | Serial device path (shown when `transport` is `Serial`). |
| `baudRate` | `number` | ❌ No | `9600` | Serial baud rate (`300`–`115200`, shown when `transport` is `Serial`). |
| `outstationAddress` | `number` | ❌ No | `1` | Target DNP3 Outstation link-layer address (`0`–`65535`). Must match the Outstation's configured address. |
| `operation` | `enum` | ❌ No | `read` | DNP3 operation: `read`, `write`, `select`, `operate`, `freeze`, or `time-sync`. |
| `pointType` | `enum` | ❌ No | `analog-input` | Point group: `binary-input`, `binary-output`, `analog-input`, `analog-output`, `counter`, `binary-input-event`, or `analog-input-event`. |
| `startIndex` | `number` | ❌ No | `0` | Starting 16-bit point index (`0`–`65535`). |
| `count` | `number` | ❌ No | `1` | Number of consecutive points to read/freeze (`1`–`65536`). |
| `value` | `any` | Conditional | — | Value to write or control (`boolean` for `binary-output`, `number` for `analog-output`). Shown for `write`, `select`, and `operate`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Optional dynamic overrides for `transport`, `operation`, `outstationAddress`, `pointType`, `startIndex`, `count`, `value`, and `timeoutMs`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Real-wire DNP3 response with `success: true`, `mode: "real-wire"`, `values` array (`index`, `value`, `quality`, `timestamp`), and `syncedTimestamp` (for `time-sync`) |
| `error` | `Error` | Emitted on validation errors, TCP timeouts/connection failures, or Outstation rejections (e.g., `CONTROL_STATUS_2`) |

### Output Example (`success`)

```json
{
  "success": true,
  "transport": "TCP",
  "host": "127.0.0.1",
  "port": 20000,
  "outstationAddress": 1,
  "operation": "write",
  "pointType": "analog-output",
  "startIndex": 0,
  "count": 1,
  "values": [
    {
      "index": 0,
      "value": 123,
      "quality": "GOOD",
      "timestamp": "2026-12-02T12:59:52.606Z"
    }
  ],
  "timestamp": "2026-12-02T12:59:52.607Z",
  "mode": "real-wire"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Write an analog-output value to a DNP3 Outstation over TCP
```

### How It Works

1. **Manual Trigger** starts the workflow.
2. **DNP3 Master** connects to `127.0.0.1:20000` (`outstationAddress: 1`), sends a real-wire DNP3 `write` frame (`analog-output`, `startIndex: 0`, `value: 123`), and receives confirmation from the Outstation.
3. **Log1** displays the `values` array and `mode: "real-wire"`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `DNP3 TCP connection to ... timed out after 3000ms`

**Cause:** The target Outstation is unreachable, the port is wrong, or `outstationAddress` does not match the Outstation's address.

**Solution:** Verify `host` (with no trailing commas or spaces), `port`, and `outstationAddress` match the running Outstation.

#### `DNP3 Control Error: Outstation rejected "operate" command (CONTROL_STATUS_2)`

**Cause:** `operate` was sent without a recent `select` (`NO_SELECT`), or too much time elapsed between `select` and `operate` (SBO selection timeout).

**Solution:** Chain the `select` **DNP3 Master** node directly into the `operate` **DNP3 Master** node in the same workflow so `operate` executes immediately.

#### `Transport Error: Serial DNP3 transport is not supported in this runtime environment`

**Cause:** `transport` was set to `Serial` in a cloud/container environment without OS serial drivers.

**Solution:** Use `TCP` transport.

### Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `DNP3 TCP connection ... timed out` | Unreachable host/port or `outstationAddress` mismatch | Check `host`, `port`, firewall, and `outstationAddress` |
| `DNP3 Control Error ... CONTROL_STATUS_2` | `operate` called without an active `select` | Run `select` immediately before `operate` |
| `Transport Error: Serial DNP3 transport is not supported` | `Serial` selected in a TCP-only runtime | Switch `transport` to `TCP` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [DNP3 Outstation](/docs/dnp3-outstation) – Run a DNP3 Outstation TCP listener to receive Master commands
- [Function](/docs/function) – Transform DNP3 `values` arrays or compute control setpoints
- [If](/docs/if) – Trigger alerts when telemetry values cross thresholds
- [Log](/docs/log) – Inspect real-wire DNP3 responses

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-02 | Updated documentation for real-wire TCP responses, persisted writes, 16-bit indices, `freeze`/`time-sync`, and example workflow |

<!-- /SECTION: changelog -->
