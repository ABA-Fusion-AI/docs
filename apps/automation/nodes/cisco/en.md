---
node_id: "cisco"
title: "Cisco"
description: "Retrieve network device inventory and individual device details from Cisco Catalyst Center (DNA Center)."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-09"
author: "Fusion Team"
tags: [cisco, catalyst-center, dna-center, network, inventory]
related_nodes:
  - netscaler
  - ssh
---

<!-- SECTION: overview -->
# Cisco

> **Category:** Network Tools&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

The Cisco node connects to Cisco Catalyst Center (DNA Center) to list network devices or retrieve details for one device. It authenticates with a username and password, obtains an API token, and returns the appliance's JSON response unchanged.

### Use Cases

- Retrieve network device inventory for reporting.
- Look up a device using its Catalyst Center UUID.
- Pass device details to downstream workflow steps for inspection or processing.

<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `baseUrl` | String | Yes | None | HTTPS base URL of the Catalyst Center appliance, such as `https://dnac.example.com`. |
| `username` | String | Yes | None | Catalyst Center username used to obtain an API token. |
| `password` | String | Yes | None | Catalyst Center password. This field supports secrets. |
| `operation` | Enum | No | `listDevices` | Choose `listDevices` or `getDeviceInfo`. |
| `deviceId` | String | For `getDeviceInfo` | None | Device UUID from the `id` field of an inventory record. Visible only for `getDeviceInfo`. |

`baseUrl`, `username`, `password`, and `deviceId` support expressions. The operation selector does not advertise expression support.

Supply the appliance base URL without the API endpoint. The node trims surrounding whitespace and trailing slashes from the URL, preserves any path prefix, and appends the paths listed below. The URL must use HTTPS and must not contain embedded credentials, a query string, or a fragment.

The username is trimmed and must be nonempty, with no colon or line breaks. The password must be nonempty and contain no line breaks; its whitespace is preserved. For device lookup, the node trims `deviceId`, rejects a whitespace-only value, and URL-encodes the ID before inserting it into the request path.

### Authentication

The first execution sends `POST /dna/system/api/v1/auth/token` with HTTP Basic credentials. The response must contain a nonempty string named `Token`. Device requests then send that token in the `X-Auth-Token` header.

The node reuses its client and token while `baseUrl`, `username`, and `password` remain unchanged. Changing any of these values creates a new client; stopping the node clears the cached client. Overlapping requests on the same client share an in-progress login.

If a device request returns HTTP `401`, the client authenticates again and retries that request once. A second failure is reported as an error. There are no other automatic request retries.

<!-- /SECTION: configuration -->

<!-- SECTION: operations -->
## Operations

Paths are appended to `baseUrl`.

| Operation | Method | Path | Result |
| --- | --- | --- | --- |
| `listDevices` | GET | `/dna/intent/api/v1/network-device` | Network device inventory response. |
| `getDeviceInfo` | GET | `/dna/intent/api/v1/network-device/{deviceId}` | Response for the specified device UUID. |

The node exposes no inventory filters, pagination parameters, or automatic page traversal. `deviceId` is ignored by `listDevices`.

<!-- /SECTION: operations -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Direction | Description |
| --- | --- | --- |
| `input` | Input | Triggers the selected operation. The handler does not directly read or merge the incoming payload; request values come from the configured fields. |
| `success` | Output | The parsed API JSON, returned unchanged. An empty successful response body returns `null`. |
| `error` | Output | Configuration, authentication, network, HTTP, or response-parsing failures. |

The node does not extract the `response` property, split inventory records into separate events, or add an output wrapper. Successful nonempty response bodies must be valid JSON.

### Illustrative Inventory Response

The actual fields depend on the appliance response. A simplified example is:

```json
{
  "response": [
    {
      "id": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
      "hostname": "branch-switch-01",
      "managementIpAddress": "192.0.2.10"
    }
  ]
}
```

To look up this device, select `getDeviceInfo` and set `deviceId` to `a1b2c3d4-5678-90ab-cdef-1234567890ab`.

<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Connect **Manual Trigger → Cisco → Log** to inspect the device inventory.

```fusion-workflow
src: example.workflow.json
title: Inspect Cisco Catalyst Center device inventory
```

1. Set Cisco's `baseUrl` to your Catalyst Center HTTPS URL.
2. Supply `username` and `password`, using a secret for the password.
3. Select `listDevices`.
4. Run the Manual Trigger and inspect the Cisco success result in Log.

The example contains the connected nodes and their positions. Saved parameters and workflow variables are removed, so configure the connection before running it.

For a single-device lookup, change the operation to `getDeviceInfo` and provide an inventory record's `id` in `deviceId`. Connect the error output to your workflow's error-handling branch if needed.

<!-- /SECTION: examples -->

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Error or symptom | Meaning and next step |
| --- | --- |
| `Validation Error: baseUrl ...` | Supply a valid HTTPS URL without embedded credentials, query parameters, or a fragment. |
| `Validation Error: username ...` | Supply a nonempty username without a colon or line breaks. |
| `Validation Error: password ...` | Supply a nonempty password without line breaks. |
| `Validation Error: deviceId is required` | Enter a nonblank device UUID for `getDeviceInfo`. |
| `authentication response is missing Token` | The login response did not contain a nonempty string `Token`. Check that the base URL points to Catalyst Center and that authentication succeeds. |
| `Cisco Catalyst Center API error (401)` | Authentication failed, or the device request was still unauthorized after one token refresh. Check the account credentials and access. |
| `Cisco Catalyst Center API error (...)` | The server returned an unsuccessful HTTP status. Inspect the included response details and check the operation, device ID, and account permissions. |
| `Cisco Catalyst Center network error: ...` | Check appliance reachability, TLS trust, redirects, and request timeout. Each HTTP request has a 30-second timeout and redirects are refused. |
| `Cisco Catalyst Center returned invalid JSON (...)` | A successful nonempty response was not valid JSON. Check for a proxy or HTML login page at the configured URL. |
| `Unknown operation: ...` | Use `listDevices` or `getDeviceInfo`. |
| Success output is `null` | The device request succeeded but its response body was empty. |

HTTP error details include up to 2,000 characters after redaction. An empty HTTP error body falls back to the status text.

<!-- /SECTION: troubleshooting -->

<!-- SECTION: security -->
## Connection Security

HTTPS is required and redirects are refused for both login and device requests. For an appliance using a private or self-signed certificate, configure the runtime to trust the issuing CA, for example with `NODE_EXTRA_CA_CERTS`, as indicated by the client implementation.

The client replaces exact occurrences of the password, current token, and Base64 Basic credential value with `[REDACTED]` in HTTP error details and network errors caught during the request. Successful responses are returned unchanged.

<!-- /SECTION: security -->

<!-- SECTION: related -->
## Related

- [NetScaler ADC](/docs/netscaler) - Retrieve appliance statistics and manage load-balancing resources.
- [SSH](/docs/ssh) - Run commands on remote systems through SSH.

<!-- /SECTION: related -->
