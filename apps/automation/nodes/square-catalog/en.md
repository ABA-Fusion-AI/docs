---
node_id: "square-catalog"
title: "Square Catalog"
description: "List catalog objects, retrieve one object, or search catalog items in Square."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-11-26"
author: "Fusion Team"
tags: [square, catalog, products, items, integration]
related_nodes:
  - square-orders
  - square-locations
---

<!-- SECTION: overview -->
# Square Catalog

> **Category:** Peer-only Integrations | **Type:** Action Node

Browse Square catalog objects, retrieve one object by ID, or search items by text. This node is **read-only**: it does not create, update, or delete catalog objects.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Required | Default | What to enter |
|-------|----------|---------|---------------|
| `operation` | No | `listCatalog` | `listCatalog`, `getCatalogObject`, or `searchCatalog`. |
| `accessToken` | At runtime | — | Square access token; an incoming object may supply `accessToken`, `access_token`, or `token`. |
| `sandbox` | No | `false` | `true` for Sandbox; `false` for production. An incoming boolean `sandbox` overrides this field. |
| `objectId` | For `getCatalogObject` | — | ID of the catalog object to retrieve. |
| `query` | No | — | Text used by `searchCatalog`; if omitted, the node sends an unfiltered search body. |
| `limit` | No | — | Page size for `searchCatalog` only. |
| `cursor` | No | — | Pagination cursor for `listCatalog` or `searchCatalog`. |

### Operations

| Operation | Request sent | Result |
|-----------|--------------|--------|
| `listCatalog` | `GET /v2/catalog/list` | Catalog objects and possible `cursor`. |
| `getCatalogObject` | `GET /v2/catalog/object/{objectId}` | One catalog object. |
| `searchCatalog` | `POST /v2/catalog/search-catalog-items` | Matching items or variations. |

`searchCatalog` sends `query` as Square's `text_filter`, which searches supported item and variation fields. To search arbitrary catalog object types, use `listCatalog` or another Square API operation; this node's search endpoint is specifically **Search Catalog Items**. See the [Catalog API reference](https://developer.squareup.com/reference/square/catalog-api).

The node sends `Square-Version: 2021-08-18`. If a linked Square reference shows different fields, compare against that API version. Keep `accessToken` in a platform secret and remove it from exported workflows.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

An incoming object can provide `objectId` (also `object_id`, `object.id`, or `id`) or `query` (also `search` or `q`). A plain string becomes the object ID for `getCatalogObject`, or the text query for `searchCatalog`. Configured values take precedence.

| Output | Content |
|--------|---------|
| `success` | Raw Square JSON. List/search results contain catalog objects or items; a retrieve result contains an `object`. |
| `error` | Missing object ID, missing token, network failure, or Square API error. |

The node sends one request per run. If Square returns a `cursor`, pass it into the next run to continue paging.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Example Workflow

**List catalog objects:** Manual Trigger → Square Catalog (`listCatalog`) → Log. Add your Square access token and choose the matching Sandbox or production environment before running. The Log node displays the returned catalog objects and any pagination cursor.

```fusion-workflow
src: example.workflow.json
title: List Square catalog objects
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| `accessToken is required` or HTTP 401 | Supply a token for the selected environment. |
| `objectId is required` | Set `objectId` for `getCatalogObject`. |
| Search returns unexpected types or no matches | `searchCatalog` searches items and variations; check the text filter and catalog data. |
| HTTP 403 | Check item-read permission on the Square token. |
| HTTP 429 | Reduce request frequency and retry later. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Square Orders](/docs/square-orders) – Use catalog items when creating an order.
- [Square Locations](/docs/square-locations) – Find the business location for an order.

<!-- /SECTION: related -->
