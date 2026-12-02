---
node_id: "shotstack"
title: "Shotstack: Video Editing"
description: "Edit, render, and retrieve videos, GIFs, audio, and images using the Shotstack Edit API."
category: "media-and-content"
subcategory: "video-editing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-02"
author: "Fusion Team"
tags:
  - shotstack
  - video-editing
  - render
  - gif
  - mp4
  - media
  - api
related_nodes:
  - function
  - if
  - http-request
  - log
---

<!-- SECTION: overview -->
# Shotstack: Video Editing

> **Category:** Media & Content&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Programmatically edit, render, and retrieve videos, GIFs, audio, and images using the **Shotstack Edit API** (`sandbox` / `stage` or `production` / `v1`). Supports submitting full Shotstack Timeline JSON objects with automatic render polling (`waitForRender: true`), async queuing (`waitForRender: false`), and checking existing render jobs (`getStatus`).

### Use Cases

- **Automated Video Generation:** Render dynamic MP4 videos from HTML, text, image, or video clips using a Shotstack `timeline`
- **GIF & Social Media Exports:** Generate custom-sized GIFs (e.g., `480x480` at `15` fps) or vertical `9:16` clips
- **Async Render Pipelines:** Queue a render with `waitForRender: false` and poll its progress later using `getStatus` and the returned `id`

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Common Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | Shotstack API key sent in the `X-Api-Key` header (use your Sandbox key for `sandbox` and Production key for `production`). |
| `environment` | `enum` | ❌ No | `sandbox` | Target Shotstack environment: `sandbox` (`stage` API) or `production` (`v1` API). |
| `operation` | `enum` | ❌ No | `render` | Operation to perform: `render` (submit a timeline) or `getStatus` (query an existing render job by ID). |

### `render` Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `timeline` | `object \| string` | ✅ Yes | — | Shotstack Timeline JSON object (`background`, `tracks`, `soundtrack`, `fonts`, etc.). Passed directly to the Shotstack API. |
| `output.format` | `enum` | ❌ No | `mp4` | Output format: `mp4`, `gif`, `mp3`, `jpg`, `png`, or `bmp`. |
| `output.resolution` | `enum` | ❌ No | `sd` | Output resolution: `preview`, `mobile`, `sd`, `hd`, `1080`, or `4k` (omitted when custom `size` is set unless explicitly provided). |
| `output.aspectRatio` | `enum` | ❌ No | — | Aspect ratio: `16:9`, `9:16`, `1:1`, `4:5`, or `4:3`. |
| `output.size.width` | `number` | ❌ No | — | Custom output width in pixels (`>= 1`). |
| `output.size.height` | `number` | ❌ No | — | Custom output height in pixels (`>= 1`). |
| `output.fps` | `number` | ❌ No | — | Frames per second (`1`–`120`). Shotstack accepts standard rates such as `12`, `15`, `24`, `25`, `30`, `48`, `50`, `60`. |
| `output.quality` | `enum` | ❌ No | — | Compression quality: `low`, `medium`, or `high`. |
| `waitForRender` | `boolean` | ❌ No | `true` | When `true`, polls Shotstack every 3 seconds (up to 180 seconds) until `status` is `done` and returns the output `url`. When `false`, returns immediately with `status: "queued"`. |

### `getStatus` Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `renderId` | `string` | ✅ Yes | — | Render job UUID returned by a previous `render` call. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Optional dynamic payload. For `getStatus`, `renderId`, `id`, or `response.id` can be passed from upstream. For `render`, `timeline` and `output` can be supplied dynamically when not set in node parameters. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Shotstack response object with top-level convenience fields `id`, `status`, and `url` |
| `error` | `Error` | Emitted on validation errors, authentication/environment mismatches (`401`/`403`), invalid timeline/output (`400`), or failed renders |

### Output Examples (`success`)

**`render` with `waitForRender: true` (`done`):**
```json
{
  "success": true,
  "message": "OK",
  "id": "ebd79482-644c-4c11-9367-909fcbb123e8",
  "status": "done",
  "url": "https://shotstack-api-stage-output.s3-ap-southeast-2.amazonaws.com/.../ebd79482-644c-4c11-9367-909fcbb123e8.mp4"
}
```

**`render` with `waitForRender: false` (`queued`):**
```json
{
  "success": true,
  "message": "Created",
  "id": "05168c6f-66a9-41dc-968b-7ad590e4e85a",
  "status": "queued",
  "url": null
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Queue a custom 480x480 GIF render in Shotstack Sandbox
```

### How It Works

1. **Manual Trigger** starts the workflow.
2. **Shotstack: Video Editing** submits an HTML clip timeline to the `sandbox` environment with `output.format: "gif"`, `size: { width: 480, height: 480 }`, `fps: 15`, and `waitForRender: false`, returning `status: "queued"` and the job `id` immediately.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Shotstack API error (Status: 403): Invalid or disabled API key for the Production API`

**Cause:** A Sandbox API key was used with `environment: "production"` (or vice versa).

**Solution:** Match `environment` (`sandbox` vs `production`) to the corresponding Shotstack API key from your dashboard.

#### `Shotstack API error (Status: 400): Invalid configuration at output.fps`

**Cause:** Shotstack only accepts specific frame rates (e.g., `12`, `15`, `24`, `25`, `30`, `48`, `50`, `60`), so values like `10` are rejected.

**Solution:** Set `output.fps` to a supported value such as `15`, `24`, or `30`, or leave it empty.

#### Render still processing after 180 seconds

**Cause:** Long or complex timelines can exceed the 180-second polling window when `waitForRender` is `true`.

**Solution:** Set `waitForRender` to `false` and use a subsequent **Shotstack** node with `operation: "getStatus"` and the returned `id` to check completion.

### Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `Shotstack API error (Status: 401/403)` | Invalid, disabled, or wrong-environment API key | Verify `apiKey` and `environment` |
| `Shotstack API error (Status: 400)` | Invalid `timeline` or `output` configuration (e.g., unsupported `fps`) | Fix timeline JSON or output settings |
| `Shotstack render failed (ID: ...)` | Shotstack failed to process an asset or timeline | Check asset URLs and timeline structure |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) – Dynamically build Shotstack `timeline` JSON payloads
- [If](/docs/if) – Branch workflows based on `status` (`done`, `queued`, `failed`)
- [HTTP Request](/docs/http-request) – Call additional Shotstack Serve or Ingest endpoints
- [Log](/docs/log) – Inspect render job IDs and output URLs

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-02 | Updated documentation for `render` polling, `getStatus`, `sd` default resolution, and `403` error handling |

<!-- /SECTION: changelog -->
