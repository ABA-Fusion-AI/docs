---
node_id: "censys"
title: "Censys IP Lookup"
description: "Look up internet-facing host intelligence for an IPv4 address (services, location, ASN, operating system) using the Censys Platform API v3"
category: "security"
subcategory: "security-intelligence"
version: "1.0.0"
language: "en"
last_updated: "2026-12-09"
author: "Fusion Team"
tags:
  - censys
  - security
  - ip
  - threat-intelligence
  - attack-surface
  - reconnaissance
  - lookup
  - action
related_nodes:
  - shodan-lookup
  - grey-noise
  - abuse-ipdb
  - virus-total
  - binary-edge
  - ip-geolocation
  - if
---

<!-- SECTION: header -->
# Censys IP Lookup

> **Category:** Security | **Type:** Action Node

Retrieve Censys host intelligence for an IPv4 address: exposed services, protocols, geolocation, autonomous system (ASN) and operating system. The node uses the Censys Platform API v3 and authenticates with a Personal Access Token.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Censys IP Lookup** node calls the Censys Platform **Global Data host endpoint** (`GET https://api.platform.censys.io/v3/global/asset/host/{ip}`) and returns a normalized summary of the host together with the full raw Censys record. It shows what an IP address exposes to the internet and where that address is hosted.

### Key Features

- **Censys Platform API v3:** Authenticates with a **Personal Access Token**, which replaces the legacy API ID and secret pair
- **Flexible IP Input:** Set the IP in the node, or leave it empty and read it from upstream data (a plain string, `{ ip }` or `{ ipv4 }`)
- **Normalized Output:** Puts the most useful fields (`country`, `countryCode`, `asn`, `asnDescription`, `protocols`) at the top level so they're easy to use in later nodes
- **Full Raw Record:** The complete Censys host resource is always available in `raw`
- **Organization Support:** An optional Organization ID runs the lookup under a paid Censys organization instead of free-account credits
- **Safe Error Handling:** Shows clear messages for common HTTP errors, applies a 30-second request timeout, and redacts the token from error messages
- **Expression Support:** All parameters accept dynamic expressions

### Use Cases

- Enrich security alerts with the services and ports exposed by a source IP
- Map your organization's internet-facing attack surface
- Identify the hosting provider (ASN) and country of a suspicious IP
- Detect unexpected exposed services (e.g. RDP, Telnet, databases) on your own IP ranges
- Combine with GreyNoise, AbuseIPDB or Shodan for multi-source IP reputation

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `ip` | `string` | ❌ No | — | IPv4 address to look up (e.g. `8.8.8.8`). Leave empty to read it from the node input (see [IP resolution](#ip-resolution)) |
| `personalAccessToken` | `string` | ✅ Yes | — | Censys Platform Personal Access Token. Replaces the legacy API ID and secret |
| `organizationId` | `string` | ❌ No | — | Censys organization to run the lookup under (e.g. `12345678-91011-1213`). Leave empty to use the free account's credits. Only letters, digits and dashes are allowed |

> All parameters support expressions, e.g. `{{input.sourceIp}}`.

### Getting a Personal Access Token

1. Sign in to the [Censys Platform](https://platform.censys.io).
2. Open your **account settings** and go to **Personal Access Tokens**.
3. Create a new token and copy it. Censys shows it only once.
4. Paste it into the `personalAccessToken` field. Storing it as a secret or credential is recommended.

> Legacy Censys Search credentials (API ID + secret) **do not work** with this node.

### IP Resolution

The node determines the target IP in this order:

1. The `ip` parameter, if it is set and not empty
2. The node input, if it is a **string** (e.g. `"8.8.8.8"`)
3. The `ip` property of the input object (e.g. `{ "ip": "8.8.8.8" }`)
4. The `ipv4` property of the input object. If `ipv4` is an array, the **first** element is used (e.g. `{ "ipv4": ["8.8.8.8", "1.1.1.1"] }`)

The value is trimmed and must be a valid **IPv4** address. IPv6 addresses and hostnames are rejected.

### Example

```json
{
  "ip": "8.8.8.8",
  "personalAccessToken": "{{secrets.CENSYS_PAT}}",
  "organizationId": ""
}
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string \| object` | Optional. Supplies the IP when the `ip` parameter is empty: a string, `{ ip }` or `{ ipv4 }` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `output` | `object` | Normalized Censys host data (see schema below) |
| `error` | `Error` | Emitted if validation, the network request or the Censys API call fails |

### Output Schema

| Field | Type | Description |
|-------|------|-------------|
| `ip` | `string` | The IPv4 address that was looked up |
| `services` | `array` | Services observed on the host (port, protocol, banners, etc.). Empty array if none |
| `location` | `object \| null` | Censys geolocation object (country, city, coordinates, ...) |
| `autonomousSystem` | `object \| null` | Autonomous system the IP belongs to |
| `operatingSystem` | `object \| null` | Detected operating system, if any |
| `protocols` | `string[]` | Unique list of protocols across all services (e.g. `["HTTP", "DNS"]`) |
| `metadata` | `object \| null` | Censys v3 `extensions` from the response. Legacy metadata is not returned by API v3 |
| `country` | `string \| null` | Country name, shortcut for `location.country` |
| `countryCode` | `string \| null` | ISO country code, shortcut for `location.country_code` |
| `asn` | `number \| null` | AS number, shortcut for `autonomousSystem.asn` |
| `asnDescription` | `string \| null` | AS description / owner, shortcut for `autonomousSystem.description` |
| `raw` | `object` | The full, unmodified Censys host resource |

### Sample Output

```json
{
  "ip": "8.8.8.8",
  "services": [
    { "port": 53, "protocol": "DNS", "transport_protocol": "udp" },
    { "port": 443, "protocol": "HTTP", "transport_protocol": "tcp" }
  ],
  "location": {
    "continent": "North America",
    "country": "United States",
    "country_code": "US",
    "city": "Mountain View"
  },
  "autonomousSystem": {
    "asn": 15169,
    "description": "GOOGLE",
    "name": "GOOGLE"
  },
  "operatingSystem": null,
  "protocols": ["DNS", "HTTP"],
  "metadata": null,
  "country": "United States",
  "countryCode": "US",
  "asn": 15169,
  "asnDescription": "GOOGLE",
  "raw": { "ip": "8.8.8.8", "services": [ ... ], "location": { ... }, "autonomous_system": { ... } }
}
```

> The exact contents of `services`, `location` and `raw` depend on what Censys has observed for the host.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Look Up a Fixed IP

**Configuration:**
```json
{
  "ip": "8.8.8.8",
  "personalAccessToken": "{{secrets.CENSYS_PAT}}"
}
```

**Output (excerpt):**
```json
{
  "ip": "8.8.8.8",
  "protocols": ["DNS", "HTTP"],
  "country": "United States",
  "countryCode": "US",
  "asn": 15169,
  "asnDescription": "GOOGLE"
}
```

---

### Example: Read the IP from Upstream Data

Leave `ip` empty and the node reads it from the incoming data.

**Input:**
```json
{ "ip": "1.1.1.1", "alertId": "ALRT-2041" }
```

**Configuration:**
```json
{
  "personalAccessToken": "{{secrets.CENSYS_PAT}}"
}
```

The node looks up `1.1.1.1`. An input of `"1.1.1.1"` or `{ "ipv4": ["1.1.1.1"] }` gives the same result.

---

### Example: Use an Expression and an Organization

Run the lookup under a paid Censys organization, using an IP from a previous node.

**Configuration:**
```json
{
  "ip": "{{input.event.sourceIp}}",
  "personalAccessToken": "{{secrets.CENSYS_PAT}}",
  "organizationId": "12345678-91011-1213"
}
```

---

### Example: Flag Hosts Exposing Risky Protocols

Send the Censys output to an **If** node that checks the `protocols` array:

```javascript
{{ output.protocols.some(p => ["RDP", "TELNET", "SMB", "VNC"].includes(p)) }}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow:

```fusion-workflow
src: example.workflow.json
title: Use Censys IP Lookup in a workflow
```

### Common Patterns

- **Alert Enrichment:** Webhook (SIEM alert) → Censys IP Lookup → Function (format summary) → Slack / Email
- **Multi-Source Reputation:** Censys IP Lookup → GreyNoise → AbuseIPDB → Function (risk score) → If (block / allow)
- **Attack Surface Monitoring:** Cron → Function (list of company IPs) → Censys IP Lookup → If (unexpected protocol) → Jira `createIssue`
- **Geo / ASN Filtering:** Censys IP Lookup → If (`countryCode` or `asn` not in allow-list) → Alert

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `IP address is required for Censys lookup`

**Cause:** The `ip` parameter is empty and no IP could be read from the input.

**Solution:** Set the `ip` parameter, or make sure the upstream node sends a string, `{ ip }` or `{ ipv4 }`.

#### `Invalid IPv4 address format, e.g. 8.8.8.8 (got "...")`

**Cause:** The resolved value is not a valid IPv4 address (for example a hostname, an IPv6 address, or an IP with a port such as `1.2.3.4:80`).

**Solution:** Pass a plain IPv4 address. To resolve a hostname first, use a DNS node (e.g. **DNS to IP**).

#### `A Personal Access Token is required for Censys lookup`

**Cause:** The token is empty or contains only whitespace.

**Solution:** Provide a valid Censys Platform Personal Access Token.

#### `Organization ID may only contain letters, digits and dashes`

**Cause:** The Organization ID contains spaces, line breaks or other characters.

**Solution:** Copy the Organization ID exactly from the Censys Platform (e.g. `12345678-91011-1213`), or leave it empty.

#### `Censys network error: ...`

**Cause:** The request could not reach Censys (DNS, firewall, proxy) or took longer than **30 seconds**.

**Solution:** Check outbound access to `api.platform.censys.io` over HTTPS and retry.

#### `Censys lookup failed: invalid JSON response` / `invalid Platform host response`

**Cause:** Censys returned a body that is not JSON, or a host record that does not match the requested IP or the expected format.

**Solution:** Retry the request. If the error persists, check the [Censys status page](https://status.censys.com) or the API documentation for changes.

### Error Codes

| HTTP Code | Message | Solution |
|-----------|---------|----------|
| `401` | Invalid or expired Personal Access Token | Generate a new token in the Censys Platform |
| `403` | Access denied: check account permissions and API access | Confirm your account or organization has API access to Global Data |
| `404` | No host found for this IP address | Censys has no data for this IP. Handle this case in the `error` branch |
| `422` | Request rejected: check the Organization ID | Verify the Organization ID, or leave it empty |
| `429` | Rate limit exceeded; retry later | Reduce request frequency or add a delay between lookups |
| other | Censys API request failed | See the error details (the first 2000 characters of the response are included) |

> For security, the Personal Access Token is always replaced with `[REDACTED]` in error messages.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Shodan Lookup](../shodan-lookup/en.md) - Alternative source for exposed services and banners
- [GreyNoise IP Lookup](../grey-noise/en.md) - Check whether an IP is internet noise or targeted activity
- [AbuseIPDB](../abuse-ipdb/en.md) - Check abuse reports for an IP address
- [VirusTotal](../virus-total/en.md) - Reputation for IPs, domains, URLs and files
- [IP Geolocation](../ip-geolocation/en.md) - Lightweight geolocation without an API token

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-09 | Initial release (Censys Platform API v3 with Personal Access Token) |

<!-- /SECTION: changelog -->
