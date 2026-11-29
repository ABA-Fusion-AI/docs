---
node_id: "square-locations"
title: "Square Locations"
description: "List the business locations available to a Square account."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-11-26"
author: "Fusion Team"
tags: [square, locations, integration]
related_nodes:
  - square-orders
  - square-payments
---

<!-- SECTION: overview -->
# Square Locations

> **Category:** Peer-only Integrations | **Type:** Action Node

List the locations associated with a Square seller account. Use the returned IDs when configuring order or payment workflows. This node currently supports **listing locations only**; it does not retrieve a location by ID or change locations.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Required | Default | What to enter |
|-------|----------|---------|---------------|
| `operation` | No | `listLocations` | The only available operation. |
| `accessToken` | At runtime | — | Square access token. An incoming object may instead supply `accessToken`, `access_token`, or `token`. |
| `sandbox` | No | `false` | `true` for Sandbox; `false` for production. An incoming boolean `sandbox` overrides this field. |

The node calls `GET /v2/locations`. A Sandbox token must be used with `sandbox: true`; a production token must be used with `sandbox: false`. Keep the token in a secret.

The node sends `Square-Version: 2021-08-18`. If a linked Square reference shows different fields, compare against that API version. Keep `accessToken` in a platform secret and remove it from exported workflows.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

The input is optional unless you provide the token or environment dynamically. Configuration values take precedence over incoming token values.

| Output | Content |
|--------|---------|
| `success` | Raw Square response, usually `{ "locations": [...] }`. Each location may include an `id`, name, and status. |
| `error` | Missing token, network error, or Square API error. |

Square can return inactive locations too. If a later step needs an active location, select one with `status: "ACTIVE"` from the response.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Example Workflow

**List locations:** Manual Trigger → Square Locations (`listLocations`) → Log. Add your Square access token and choose the matching Sandbox or production environment before running. The Log node displays the returned `locations`, including their IDs when available.

```fusion-workflow
src: example.workflow.json
title: List Square locations
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| `accessToken is required` or HTTP 401 | Supply a token for the environment selected by `sandbox`. |
| HTTP 403 | Grant the token permission to read locations. |
| No usable location | Inspect `locations` and each location's `status`; the API can include inactive locations. |
| HTTP 429 | Reduce request frequency and retry later. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Square Orders](/docs/square-orders) – Search orders at a location.
- [Square Payments](/docs/square-payments) – Work with payments at a Square seller account.

<!-- /SECTION: related -->
