---
node_id: "cockpit"
title: "Cockpit"
description: "Read, create, update and delete Cockpit CMS entries, and list or upload assets, through the Cockpit API."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - cockpit
  - cms
  - headless-cms
  - content
  - assets
related_nodes:
  - cockpit-action
---

<!-- SECTION: overview -->
# Cockpit

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with the content of a **Cockpit** headless CMS from a workflow. The node supports both Cockpit APIs:

- **Modern** (Cockpit 2.x): `<host>/api/content/...`, authenticated with the `api-key` header.
- **Legacy** (Cockpit 1.x): `<host>/api/collections/...` and `<host>/api/cockpit/...`, authenticated with the `Cockpit-Token` header.

The node offers **6 operations**:

| Operation | Description | API |
|-----------|-------------|-----|
| `getEntries` | List the entries of a collection, with optional filter and paging. | Modern and legacy |
| `createEntry` | Create an entry in a collection. | Modern and legacy |
| `updateEntry` | Update an entry by ID. | Modern and legacy |
| `deleteEntry` | Delete an entry by ID. | Modern and legacy |
| `getAssets` | List the assets of the media library. | Legacy only |
| `uploadAsset` | Upload one or more files to the media library. | Legacy only |

### Use Cases

- **Publishing:** Create a blog post or a product entry in Cockpit when content is approved elsewhere (form, sheet, AI generation).
- **Content sync:** Keep a Cockpit collection in sync with a database or a CRM.
- **Media upload:** Push generated images or documents into the Cockpit media library.
- **Reporting:** Read the entries of a collection and send them to a sheet or a report.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `host` | `string` | Yes | Cockpit URL, e.g. `https://cockpit.example.com`. The node adds `/api`, so do not include it. A trailing `/` is removed. |
| `apiKey` | `string` | Yes | Cockpit API key. Sent as `api-key` (modern) or `Cockpit-Token` (legacy). |
| `apiVersion` | `enum` | No | `modern` (Cockpit 2.x, default) or `legacy` (Cockpit 1.x). |

Where to get the key:

- **Cockpit 2.x:** **Settings → API & Security → API Keys**. Create a key and give its role read and write access to the collections the workflow uses.
- **Cockpit 1.x:** **Settings → API Access**. Use the master key, or a custom key whose rules allow the endpoints you call (`/api/collections/*`, `/api/cockpit/assets`, `/api/cockpit/addAssets`).

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operation` | `enum` | Yes | One of the 6 operations. Default: `getEntries`. |
| `collectionName` | `string` | For the 4 entry operations | Collection (content model) name, as defined in Cockpit. |
| `entryId` | `string` | For `updateEntry`, `deleteEntry` | Entry `_id`, from `getEntries` or `createEntry`. |
| `filter` | `string` | No (`getEntries`) | Filter as a JSON string, e.g. `{"published": true}`. |
| `limit` | `string` | No (`getEntries`, `getAssets`) | Maximum number of results. |
| `skip` | `string` | No (`getEntries`, `getAssets`) | Number of results to skip (paging offset). |
| `body` | `string` | For `createEntry`, `updateEntry`, `uploadAsset` | JSON string. Entry fields for the entry operations, file data for `uploadAsset` (see below). |

### Operations

| Operation | Modern request (Cockpit 2.x) | Legacy request (Cockpit 1.x) |
|-----------|------------------------------|------------------------------|
| `getEntries` | `GET /api/content/items/{collection}?filter=&limit=&skip=` | `POST /api/collections/get/{collection}` with `{ filter, limit, skip }` |
| `createEntry` | `POST /api/content/item/{collection}` with `{ data: <body> }` | `POST /api/collections/save/{collection}` with `{ data: <body> }` |
| `updateEntry` | `POST /api/content/item/{collection}` with `{ data: { _id, ...<body> } }` | `POST /api/collections/save/{collection}` with `{ data: { _id, ...<body> } }` |
| `deleteEntry` | `DELETE /api/content/item/{collection}/{entryId}` | `POST /api/collections/remove/{collection}` with `{ filter: { _id } }` |
| `getAssets` | Not available (error) | `POST /api/cockpit/assets` with `{ limit, skip }` |
| `uploadAsset` | Not available (error) | `POST /api/cockpit/addAssets` (multipart: `files[]`, optional `folder`) |

> `updateEntry` sends only the fields in `body`, plus the `_id`. Fields you leave out keep their current value.

> Cockpit 2.x does not expose a list or upload endpoint for assets in its public API, so `getAssets` and `uploadAsset` need `apiVersion: legacy`. With `modern`, the node stops with an error before calling Cockpit.

### `body` for `uploadAsset`

`body` is a JSON string describing one file, an array of files, or an object with a `files` array:

```json
{
  "fileName": "photo.png",
  "base64": "iVBORw0KGgoAAAANSUhEUgAA...",
  "mimeType": "image/png",
  "folder": "<optional Cockpit folder id>"
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `fileName` (or `name`) | Yes | Name of the file in Cockpit. |
| `base64` (or `data`) | Yes | File content in base64, or a data URL (`data:image/png;base64,...`). Spaces and line breaks are ignored. |
| `mimeType` | No | MIME type. Taken from the data URL if present, else `application/octet-stream`. |
| `folder` | No | ID of the Cockpit asset folder to upload into. |

The node decodes each file and sends a real multipart upload, which is what `/api/cockpit/addAssets` expects.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values (e.g. a title or a base64 file) in the parameters through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` / `array` | The Cockpit response as JSON. An empty response becomes `{ "success": true }`; a non-JSON response becomes `{ "result": "<text>" }`. |
| `error` | `Error` | Missing or invalid fields (see Troubleshooting), or `Cockpit error: <response>` when Cockpit returns an HTTP error. |

### Output Examples

The examples show the shape of the responses; IDs and dates change on each run.

#### `getEntries` (modern)

```json
[
  {
    "title": "Hello Fusion",
    "content": "First entry created from a workflow",
    "_id": "6745c0f2a1b2c3d4e5f60718",
    "_state": 1,
    "_created": 1764590000,
    "_modified": 1764590000
  }
]
```

#### `createEntry` / `updateEntry` (modern)

```json
{
  "title": "Hello Fusion",
  "content": "First entry created from a workflow",
  "_id": "6745c0f2a1b2c3d4e5f60718",
  "_created": 1764590000,
  "_modified": 1764590120
}
```

#### `getAssets` (legacy)

```json
{
  "assets": [
    {
      "_id": "6745c3a9e8f7d6c5b4a39281",
      "title": "photo.png",
      "path": "/2026/12/01/photo.png",
      "mime": "image/png",
      "size": 18342,
      "image": true
    }
  ],
  "total": 1
}
```

#### `uploadAsset` (legacy)

```json
{
  "uploaded": ["photo.png"],
  "failed": [],
  "assets": [
    {
      "_id": "6745c3a9e8f7d6c5b4a39281",
      "title": "photo.png",
      "path": "/2026/12/01/photo.png",
      "mime": "image/png",
      "size": 18342
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Use Cockpit in a workflow
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Cockpit Node:** Runs the selected operation.
3. **Log Node:** Displays the response.

### Example Configurations

#### List published posts (Cockpit 2.x)

```json
{
  "host": "https://cockpit.example.com",
  "apiKey": "{{ secrets.COCKPIT_API_KEY }}",
  "apiVersion": "modern",
  "operation": "getEntries",
  "collectionName": "posts",
  "filter": "{\"published\": true}",
  "limit": "20"
}
```

#### Create a post from upstream data

```json
{
  "host": "https://cockpit.example.com",
  "apiKey": "{{ secrets.COCKPIT_API_KEY }}",
  "apiVersion": "modern",
  "operation": "createEntry",
  "collectionName": "posts",
  "body": "{\"title\": \"{{ input.title }}\", \"content\": \"{{ input.content }}\"}"
}
```

#### Update one field of an entry

```json
{
  "host": "https://cockpit.example.com",
  "apiKey": "{{ secrets.COCKPIT_API_KEY }}",
  "apiVersion": "modern",
  "operation": "updateEntry",
  "collectionName": "posts",
  "entryId": "6745c0f2a1b2c3d4e5f60718",
  "body": "{\"published\": true}"
}
```

#### Upload an image (Cockpit 1.x)

```json
{
  "host": "https://cockpit.example.com",
  "apiKey": "{{ secrets.COCKPIT_TOKEN }}",
  "apiVersion": "legacy",
  "operation": "uploadAsset",
  "body": "{\"fileName\": \"photo.png\", \"base64\": \"{{ input.imageBase64 }}\", \"mimeType\": \"image/png\"}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Give the key's role access only to the collections the workflow needs. On Cockpit 1.x, prefer a custom key with rules over the master key.
- `deleteEntry` cannot be undone: check the `entryId` before running it.
- Use `https` for the host so the key is not sent in clear text.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `getAssets is only available with Cockpit legacy API...` / `uploadAsset is only available with Cockpit legacy API...`
- **Cause:** `apiVersion` is `modern`. Cockpit 2.x has no public list or upload endpoint for assets.
- **Solution:** Set `apiVersion` to `legacy` and point `host` to a Cockpit 1.x instance.

#### `Cockpit error: {"error":"Unauthorized"}` (401)
- **Cause:** Wrong API key, or the key is sent with the wrong header because `apiVersion` does not match the Cockpit version.
- **Solution:** Check the key, and use `modern` for Cockpit 2.x and `legacy` for Cockpit 1.x.

#### `Cockpit error: ...` 404 on the entry operations
- **Cause:** Wrong collection name, wrong `entryId`, or `host` already contains `/api`.
- **Solution:** Use the collection name exactly as defined in Cockpit (case-sensitive), get the ID from `getEntries`, and set `host` without `/api`.

#### `collectionName is required` / `entryId is required`
- **Cause:** A required field is empty for the selected operation.
- **Solution:** Fill in `collectionName` for the entry operations, and `entryId` for `updateEntry` and `deleteEntry`.

#### `body must be a valid JSON string` / `filter must be a valid JSON string`
- **Cause:** `body` or `filter` is not valid JSON (single quotes, trailing comma, unescaped quotes from an expression).
- **Solution:** Use double quotes and check the value after expressions are resolved.

#### `body is required for uploadAsset`, `File N: fileName is required`, `File N: base64 content is required`, `File N: content is not valid base64`
- **Cause:** The `uploadAsset` body is missing a field, or the content is not base64.
- **Solution:** Send `fileName` and `base64` for each file. A data URL (`data:<mime>;base64,...`) is accepted.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-01 | Full documentation: 6 operations, modern and legacy APIs, multipart asset upload, output examples, troubleshooting |
| 1.0.0 | 2026-08-04 | Initial page |

<!-- /SECTION: changelog -->
