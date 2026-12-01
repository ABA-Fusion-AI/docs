---
node_id: "dailymotion-get-thumbnails"
title: "Dailymotion Get Thumbnails"
description: "Get available Dailymotion video thumbnails from the Data API, with a public oEmbed fallback when the API is unavailable."
category: "Web Search & Information"
subcategory: "Video"
version: "1.0.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - dailymotion
  - thumbnails
  - images
  - video
  - oembed
  - media
related_nodes:
  - dailymotion-get-video
  - dailymotion-get-transcript
  - vimeo-get-thumbnails
  - function
  - manual-trigger
---

<!-- SECTION: header -->
# Dailymotion Get Thumbnails

> **Category:** Web Search & Information&nbsp;&nbsp;|&nbsp;&nbsp;**Subcategory:** Video&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Fetch all available thumbnail resolutions (`240p`, `720p`, `1080p`) for a Dailymotion video via the Dailymotion Data API (working even without an API key for public videos), with automatic fallback to public oEmbed when the Data API is unavailable.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Dailymotion Get Thumbnails** node extracts a video ID from any supported Dailymotion URL or ID and retrieves its thumbnail URLs.

Unlike endpoints that require authentication for every call, the node queries `https://api.dailymotion.com/video/{id}` first — **with or without `apiKey`** — allowing public videos to return multiple thumbnail resolutions (`thumbnail_url`, `thumbnail_720_url`, `thumbnail_1080_url`). If the Data API is unreachable, returns a `5xx` status, or rejects an unauthenticated request (`401`/`403` when no `apiKey` was provided), the node automatically falls back to Dailymotion's public oEmbed service (`method: "oembed"`).

### Key Features

- **Multi-Resolution Retrieval:** Returns `thumbnail_url` (240p / default), `thumbnail_720_url` (720p), and `thumbnail_1080_url` (1080p) when available from the Data API.
- **Zero-Auth Public Support:** Works without credentials for public Dailymotion videos, while optionally accepting an OAuth access token (`apiKey`) for authenticated requests.
- **Single-Size Selection:** Set `thumbnailSize` to `"all"` to retrieve the full map, or select a specific resolution (`"thumbnail_url"`, `"thumbnail_720_url"`, `"thumbnail_1080_url"`) to also emit `selectedThumbnail` and `selectedSize`.
- **Transparent Error Handling:** Explicit authentication failures (`401`/`403` when `apiKey` is supplied), missing videos (`404`), and rate limits (`429`) fail clearly instead of silently hiding invalid credentials.

### Use Cases

- **Video Preview Galleries:** Pull 720p or 1080p thumbnails for automated social previews, newsletters, or video portals.
- **Asset Downloading Pipelines:** Extract `selectedThumbnail` and pass it directly to an HTTP download or storage node.
- **Content Moderation / AI Vision:** Feed `thumbnail_1080_url` into an image analysis or tagging workflow.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `videoUrl` | `string` | ✅ Yes | — | Dailymotion video URL (`dailymotion.com/video/...`, `dai.ly/...`) or bare video ID (e.g., `xbweuki`). Supports expressions. |
| `apiKey` | `string` | ❌ No | — | Optional Dailymotion **OAuth access token** (`Bearer` prefix stripped if present). Public videos can be queried without one. Supports expressions. |
| `thumbnailSize` | `enum` | ❌ No | `all` | Which thumbnail size to select: `all`, `thumbnail_url`, `thumbnail_720_url`, or `thumbnail_1080_url`. |

### `thumbnailSize` Behavior

- **`all` (default):** Returns the `thumbnails` object containing every available resolution.
- **Specific resolution (`thumbnail_url`, `thumbnail_720_url`, `thumbnail_1080_url`):** Returns the `thumbnails` object **plus** `selectedThumbnail` (the chosen URL string) and `selectedSize`. Throws an error if that resolution is unavailable (for example, when falling back to oEmbed, which only provides `thumbnail_url`).

### Resolution Mapping Note

In Data API mode, the node populates `thumbnails.thumbnail_url` from `thumbnail_240_url` when present (falling back to `thumbnail_url`), alongside `thumbnail_720_url` and `thumbnail_1080_url`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `unknown` | Standard workflow trigger/input connection. Reference upstream fields via Fusion expressions (e.g., `{{input.videoUrl}}`). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Emitted with `videoUrl`, `videoId`, `thumbnails`, `method`, and optional `selectedThumbnail` / `selectedSize` / `fallback_reason`. |
| `error` | Runtime error | Emitted when the URL is invalid, the video is not found, `apiKey` authentication fails, or a requested `thumbnailSize` is missing. |

### Output Examples (`success`)

#### 1. All Thumbnails (`thumbnailSize: "all"`)

```json
{
  "success": true,
  "videoUrl": "https://www.dailymotion.com/video/xbweuki",
  "videoId": "xbweuki",
  "thumbnails": {
    "thumbnail_url": "https://s1.dmcdn.net/v/guxv21g_zk-f-66YH/x240",
    "thumbnail_720_url": "https://s1.dmcdn.net/v/guxv21g_zk--okOYT/x720",
    "thumbnail_1080_url": "https://s1.dmcdn.net/v/guxv21g_zk-lK8LiZ/x1080"
  },
  "method": "api"
}
```

#### 2. Specific Resolution (`thumbnailSize: "thumbnail_720_url"`)

```json
{
  "success": true,
  "videoUrl": "https://www.dailymotion.com/video/xbweuki",
  "videoId": "xbweuki",
  "thumbnails": {
    "thumbnail_url": "https://s2.dmcdn.net/v/guxv21g_zk-f-66YH/x240",
    "thumbnail_720_url": "https://s2.dmcdn.net/v/guxv21g_zk--okOYT/x720",
    "thumbnail_1080_url": "https://s1.dmcdn.net/v/guxv21g_zk-lK8LiZ/x1080"
  },
  "method": "api",
  "selectedThumbnail": "https://s2.dmcdn.net/v/guxv21g_zk--okOYT/x720",
  "selectedSize": "thumbnail_720_url"
}
```

> **Note:** When falling back to oEmbed (`method: "oembed"`), `fallback_reason` is included and only `thumbnails.thumbnail_url` is returned.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

The supplied workflow connects **Manual Trigger → Dailymotion Get Thumbnails → Log**. It queries `https://www.dailymotion.com/video/xbweuki` with `thumbnailSize: "all"` (no credentials required) and logs all returned thumbnail URLs.

```fusion-workflow
src: example.workflow.json
title: Fetch Dailymotion video thumbnails
```

### Common Implementation Patterns

#### Pattern 1: Pick High-Resolution Cover Image
1. Set `thumbnailSize` to `thumbnail_720_url` or `thumbnail_1080_url`.
2. Pass `{{input.selectedThumbnail}}` directly to an image upload, email, or CMS node.

#### Pattern 2: Resilient Fallback Thumbnail Extraction
1. Set `thumbnailSize` to `all` so both Data API (`720p`/`1080p`) and oEmbed fallback (`thumbnail_url`) succeed seamlessly.
2. In a downstream **Function** node, pick `input.thumbnails.thumbnail_1080_url || input.thumbnails.thumbnail_720_url || input.thumbnails.thumbnail_url`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Requested thumbnail size 'thumbnail_720_url' is unavailable for this video.`
- **Cause:** Either the video does not expose that resolution on Dailymotion, or the node fell back to oEmbed (which only returns `thumbnail_url`).
- **Solution:** Set `thumbnailSize` to `all` or `thumbnail_url` and pick the highest available key downstream.

#### `Failed to get Dailymotion thumbnails: Dailymotion Data API authentication failed (HTTP 401).`
- **Cause:** An invalid or expired `apiKey` token was provided.
- **Solution:** Leave `apiKey` empty for public videos, or exchange your API Key and Secret at `https://api.dailymotion.com/oauth/token` for a valid OAuth access token.

#### `Failed to get Dailymotion thumbnails: Dailymotion video not found (Data API HTTP 404).`
- **Cause:** The video ID does not exist or has been removed.
- **Solution:** Check that the URL or video ID is valid and publicly accessible.

### Error Reference

| Error Message | Cause | Resolution |
|---------------|-------|------------|
| `Video URL is required` | `videoUrl` is empty | Supply a Dailymotion URL or bare video ID. |
| `Invalid Dailymotion URL. Use a dailymotion.com or dai.ly video URL.` | Non-Dailymotion host or malformed URL | Provide a valid `dailymotion.com` or `dai.ly` URL. |
| `Dailymotion Data API authentication failed (HTTP 401/403)` | Invalid `apiKey` supplied | Clear `apiKey` for public videos or refresh the OAuth token. |
| `Dailymotion video not found (Data API HTTP 404)` | Non-existent video ID | Verify the video ID exists on Dailymotion. |
| `Requested thumbnail size '<size>' is unavailable for this video.` | Selected resolution absent | Switch `thumbnailSize` to `all` or `thumbnail_url`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Dailymotion Get Video](/docs/dailymotion-get-video) – Retrieve full Dailymotion video metadata and embed code
- [Dailymotion Get Transcript](/docs/dailymotion-get-transcript) – Extract Dailymotion video subtitles and transcripts
- [Vimeo Get Thumbnails](/docs/vimeo-get-thumbnails) – Retrieve thumbnail images for Vimeo videos
- [Function](/docs/function) – Select or transform the best available thumbnail resolution

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-01 | Initial documentation for `dailymotion-get-thumbnails` covering Data API + oEmbed fallback, resolution selection, verified outputs, and example workflow. |

<!-- /SECTION: changelog -->
