---
node_id: "files-com"
title: "Files.com"
description: "Upload, download, list, update metadata, create folders, and delete files or directories using the Files.com REST API v1."
category: "storage-and-files"
subcategory: "cloud-storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-02"
author: "Fusion Team"
tags:
  - files-com
  - file-storage
  - mft
  - upload
  - download
  - cloud-storage
  - api
related_nodes:
  - function
  - if
  - http-request
  - log
---

<!-- SECTION: overview -->
# Files.com

> **Category:** Storage & Files&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage files and folders in **Files.com** using the Files.com REST API v1 (`https://app.files.com/api/rest/v1`). Supports listing folders, downloading or inspecting files, 3-step file uploads (from base64 or URL), updating file metadata, creating folders, and deleting files or directories.

### Use Cases

- **Automated File Ingestion:** List incoming folders (`listFolder`) and download text or binary files (`getFile`) for downstream processing
- **3-Step Cloud Uploads:** Upload generated reports or fetched assets (`uploadFile`) from base64 strings, data URLs, or remote URLs with automatic parent folder creation
- **File Lifecycle & Cleanup:** Tag files with `priorityColor` or custom `providedMtime` (`updateFileMetadata`), create structured directories (`createFolder`), and clean up temporary folders (`deleteFile` with `recursive: true`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Common Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `listFolder` | Operation to perform: `listFolder`, `getFile`, `uploadFile`, `deleteFile`, `updateFileMetadata`, or `createFolder`. |
| `apiKey` | `string` | ✅ Yes | — | Files.com API key sent in the `X-FilesAPI-Key` header. |
| `path` | `string` | Conditional | — | File or folder path (e.g., `/test-fusion/hello.txt`). Required for `getFile`, `uploadFile`, `deleteFile`, `updateFileMetadata`, and `createFolder`. |

### Operation-Specific Parameters

#### `listFolder`
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `folderPath` | `string` | ❌ No | `/` | Folder path to list. Defaults to the root folder `/`. |
| `cursor` | `string` | ❌ No | — | Pagination cursor returned by a previous `listFolder` call. |
| `perPage` | `number` | ❌ No | `100` | Number of records per page (`1`–`10000`). |
| `filter` | `string` | ❌ No | — | Wildcard filter for file/folder names (`*` and `?` supported). |
| `previewSize` | `enum` | ❌ No | — | Preview size: `small`, `large`, `xlarge`, or `pdf`. |
| `withPreviews` | `boolean` | ❌ No | `false` | Include file preview metadata in the response. |

#### `getFile`
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `action` | `enum` | ❌ No | `download` | `download` (returns file metadata + `download_uri`), `redirect` (follows the 302 redirect and returns the file `content` or `contentBase64`), or `stat` (metadata only). |
| `previewSize` | `enum` | ❌ No | — | Preview size: `small`, `large`, `xlarge`, or `pdf`. |
| `withPreviews` | `boolean` | ❌ No | `false` | Include file preview metadata. |

#### `uploadFile`
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `fileData` | `string` | Conditional | — | Valid base64-encoded file content (or `data:...;base64,...` data URL). Required if `fileUrl` is not provided. |
| `fileUrl` | `string` | Conditional | — | Remote URL to fetch the file from before uploading. Required if `fileData` is not provided. |
| `mkdirParents` | `boolean` | ❌ No | `true` | Automatically create missing parent directories. |
| `withRename` | `boolean` | ❌ No | `false` | Rename the file instead of overwriting if it already exists. |
| `providedMtime` | `string` | ❌ No | — | Custom modified timestamp in ISO 8601 format. |

#### `updateFileMetadata`
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `priorityColor` | `string` | ❌ No | — | Priority/bookmark color label (e.g., `green`, `red`, `blue`). |
| `providedMtime` | `string` | ❌ No | — | Modified timestamp in ISO 8601 format. |

#### `deleteFile`
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `recursive` | `boolean` | ❌ No | `false` | Set to `true` to recursively delete non-empty folders. |

#### `createFolder`
- Uses `path` to create the target folder (e.g., `/test-fusion`).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string \| object` | Optional dynamic payload.<br>‑ **String:** Sets `folderPath` for `listFolder`; sets `fileUrl` (if `http(s)://`) or `fileData` for `uploadFile` when neither is configured; otherwise sets `path`.<br>‑ **Object:** Can supply `apiKey`/`token`/`api_token`, `path`/`filePath`/`file_path`/`folderPath`/`folder_path`, `fileData`/`file_data`/`data`, and `fileUrl`/`file_url`/`url` when not already set in node parameters. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object \| array` | Response from Files.com (folder listing array, file metadata object, downloaded content object, or `{ "success": true }` for `deleteFile`) |
| `error` | `Error` | Emitted on validation errors, authentication failures, missing resources, or rate limits |

### Output Examples (`success`)

**`getFile` with `action: "redirect"` (text file):**
```json
{
  "success": true,
  "url": "https://s3.amazonaws.com/objects.brickftp.com/...",
  "contentType": "text/plain",
  "size": 13,
  "content": "Hello Fusion!"
}
```
*(Binary files return `contentBase64` instead of `content`.)*

**`deleteFile`:**
```json
{
  "success": true
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Delete a folder recursively in Files.com
```

### How It Works

1. **Manual Trigger** starts the workflow.
2. **Files.com** executes `deleteFile` on `/test-fusion` with `recursive: true` and returns `{ "success": true }` once the directory and its contents are removed.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `fileData must be valid base64; use fileUrl for a URL`

**Cause:** `fileData` contains non-base64 text, malformed padding, or a URL.

**Solution:** Encode file contents as standard base64 (or a `data:...;base64,...` data URL), or pass remote HTTP(S) links in `fileUrl` instead.

#### `Files.com deleteFile failed` on a folder

**Cause:** Attempting to delete a non-empty directory while `recursive` is `false`.

**Solution:** Enable `recursive: true` to delete the folder and all nested files.

#### `Files.com API Authentication failed (401)`

**Cause:** Missing, invalid, or expired `apiKey`.

**Solution:** Generate a valid API key in your Files.com account and verify there are no trailing spaces or newline characters.

### Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `Files.com API Authentication failed (401)` | Invalid or missing `X-FilesAPI-Key` | Check `apiKey` in node settings or upstream input |
| `Files.com API Resource not found (404)` | File or folder path does not exist | Verify `path` / `folderPath` spelling |
| `Files.com API Rate limit exceeded (429)` | Too many requests to Files.com API | Add a delay or reduce polling frequency |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) – Encode/decode base64 payloads or transform file listings
- [If](/docs/if) – Branch workflows based on file metadata, size, or MIME type
- [HTTP Request](/docs/http-request) – Call additional Files.com REST endpoints
- [Log](/docs/log) – Inspect file metadata and API responses during testing

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-02 | Initial documentation covering all 6 operations, base64/URL uploads, `redirect` file downloads, and metadata updates |

<!-- /SECTION: changelog -->
