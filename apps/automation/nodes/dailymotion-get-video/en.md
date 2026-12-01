---
node_id: "dailymotion-get-video"
title: "Dailymotion Get Video"
description: "Get Dailymotion video details via public oEmbed or the Data API with an OAuth access token."
category: "Web Search & Information"
subcategory: "Video"
version: "1.0.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - dailymotion
  - video
  - oembed
  - metadata
  - media
  - api
related_nodes:
  - dailymotion-get-thumbnails
  - dailymotion-get-transcript
  - vimeo-get-video
  - function
  - manual-trigger
---

<!-- SECTION: header -->
# Dailymotion Get Video

> **Category:** Web Search & Information&nbsp;&nbsp;|&nbsp;&nbsp;**Subcategory:** Video&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Retrieve Dailymotion video metadata, thumbnails, and embed HTML using either the public **oEmbed** endpoint (no credentials required) or the **Dailymotion Data API** when an OAuth access token is provided.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Dailymotion Get Video** node extracts a Dailymotion video ID from a full URL, short URL, or bare ID and returns normalized video metadata.

- **Without `apiKey`:** The node queries Dailymotion's public oEmbed endpoint (`https://www.dailymotion.com/services/oembed`) directly — no account or token required.
- **With `apiKey`:** The node queries the Dailymotion Data API (`https://api.dailymotion.com/video/{id}`) using `Authorization: Bearer <token>`, unlocking additional metrics such as `duration`, `views_total`, and higher-resolution `thumbnail_720_url` / `thumbnail_1080_url` URLs.

### Key Features

- **Flexible Video Input:** Accepts `dailymotion.com`, `www.dailymotion.com`, `m.dailymotion.com`, `dai.ly` short URLs, slugged URLs (e.g., `/video/xbweuki_title`), and bare alphanumeric video IDs (e.g., `xbweuki`).
- **Dual Mode (`oembed` / `api`):** Works zero-config via public oEmbed and scales to richer Data API fields when supplied with an OAuth access token.
- **Transparent Failure Handling:** Authentication errors (`401`, `403`), missing videos (`404`), rate limits (`429`), and client errors fail explicitly rather than masking invalid credentials. Only transient `5xx` or Data API network failures fall back to oEmbed (reported in `fallback_reason`).
- **Normalized Output Structure:** Returns a consistent `video` object along with `method` (`"api"` or `"oembed"`).

### Use Cases

- **Video Catalog Enrichment:** Fetch title, description, owner, duration, and view counts from a Dailymotion link submitted to a workflow.
- **CMS & Blog Embedding:** Automatically extract `embed_url` (`<iframe>` snippet) and `thumbnail_url` for publishing pipelines.
- **Link Validation:** Verify that submitted Dailymotion URLs resolve to active public videos before downstream processing.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `videoUrl` | `string` | ✅ Yes | — | Dailymotion video URL (`dailymotion.com/video/...`, `dai.ly/...`) or bare video ID (e.g., `xbweuki`). Supports expressions. |
| `apiKey` | `string` | ❌ No | — | Optional Dailymotion **OAuth access token** (with or without a `Bearer ` prefix). Without it, the node uses public oEmbed data. Supports expressions. |
| `fields` | `string` | ❌ No | `id,title,description,duration,owner,views_total,thumbnail_url,thumbnail_240_url,thumbnail_720_url,thumbnail_1080_url,embed_html` | Comma-separated Dailymotion Data API fields. Used only when `apiKey` is provided. Supports expressions. |

### Supported `videoUrl` Formats

- Full URL: `https://www.dailymotion.com/video/xbweuki`
- Slugged URL: `https://www.dailymotion.com/video/xbweuki_sample-title`
- Mobile or domain-only URL: `m.dailymotion.com/video/xbweuki` or `dailymotion.com/video/xbweuki`
- Short link: `https://dai.ly/xbweuki`
- Bare video ID: `xbweuki`

> **Note:** URLs containing embedded credentials (`username`/`password`), non-HTTP(S) schemes, or unsupported domains are rejected before making network requests.

### Authentication Notes (`apiKey`)

The `apiKey` parameter expects a **Dailymotion OAuth access token** (sent as `Authorization: Bearer <token>`), not a raw Studio client ID (`API Key`).

If you created a Dailymotion API Key and Secret (`client_id` + `client_secret`), exchange them at `https://api.dailymotion.com/oauth/token` (for example with `grant_type=client_credentials` or `grant_type=password`) to obtain an `access_token` compatible with `https://api.dailymotion.com/video/{id}`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `unknown` | Standard workflow trigger/input connection. Parameter values can reference upstream fields using Fusion expressions (for example `{{input.videoUrl}}`). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Emitted when video details are retrieved via Data API or oEmbed. |
| `error` | Runtime error | Emitted on URL/token validation errors, authentication failures, `404` / `429` responses, or network failures. |

### Output Examples (`success`)

#### 1. Public oEmbed Mode (without `apiKey`)

```json
{
  "success": true,
  "video": {
    "id": "xbweuki",
    "title": "➰ rodeo rope line 👉grip strength👈",
    "description": "Up-for-grabs rodeo rope and several obstacles to reach the end...",
    "duration": null,
    "width": 480,
    "height": 853,
    "thumbnail_url": "https://s2.dmcdn.net/v/guxv21g_zk--okOYT/x720",
    "thumbnail_720_url": null,
    "thumbnail_1080_url": null,
    "embed_url": "<iframe frameborder=\"0\" width=\"480\" height=\"853\" src=\"https://geo.dailymotion.com/player.html?video=xbweuki&\" allowfullscreen allow=\"autoplay; fullscreen; picture-in-picture; web-share\"></iframe>",
    "url": "https://www.dailymotion.com/video/xbweuki",
    "owner": "Tyler Ninja Bowers",
    "views_total": null
  },
  "method": "oembed"
}
```

#### 2. Data API Mode (with OAuth `apiKey`)

```json
{
  "success": true,
  "video": {
    "id": "xbweuki",
    "title": "➰ rodeo rope line 👉grip strength👈",
    "description": "Up-for-grabs rodeo rope and several obstacles to reach the end...",
    "duration": 26,
    "owner": "x6m3anq",
    "views_total": 135,
    "thumbnail_url": "https://s2.dmcdn.net/v/guxv21g_zk-OQg7kh",
    "thumbnail_720_url": "https://s2.dmcdn.net/v/guxv21g_zk--okOYT/x720",
    "thumbnail_1080_url": "https://s2.dmcdn.net/v/guxv21g_zk-lK8LiZ/x1080",
    "embed_url": "<iframe src=\"https://geo.dailymotion.com/player.html?video=xbweuki\" allow=\"autoplay; fullscreen; picture-in-picture; web-share\" frameborder=\"0\" width=\"640\" height=\"360\"></iframe>",
    "url": "https://www.dailymotion.com/video/xbweuki"
  },
  "method": "api"
}
```

> **Note:** In oEmbed mode, `duration`, `views_total`, `thumbnail_720_url`, and `thumbnail_1080_url` are `null`, while `width` and `height` are included and `owner` contains the author's display name. In Data API mode, `owner` contains the Dailymotion user ID and `duration` / `views_total` / multi-resolution thumbnails are populated. If Data API falls back to oEmbed after a `5xx` or network issue, `fallback_reason` is also returned.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

The supplied workflow connects **Manual Trigger → Dailymotion Get Video → Log**. It retrieves public oEmbed metadata for `https://www.dailymotion.com/video/xbweuki` without requiring credentials and logs the normalized result.

```fusion-workflow
src: example.workflow.json
title: Retrieve Dailymotion video metadata
```

### Common Implementation Patterns

#### Pattern 1: Automated Media Ingestion
1. Receive a video link from a webhook or form submission.
2. Call **Dailymotion Get Video** with `videoUrl: "{{input.url}}"`.
3. Store `video.title`, `video.description`, `video.thumbnail_url`, and `video.embed_url` in your CMS or database.

#### Pattern 2: Full Dailymotion Metadata + Transcript Pipeline
1. Pass a Dailymotion URL into **Dailymotion Get Video** to fetch core metadata.
2. Run **Dailymotion Get Thumbnails** and **Dailymotion Get Transcript** in parallel for multi-resolution thumbnails and subtitle text.
3. Combine the outputs for AI summarization or content indexing.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Failed to get Dailymotion video: Invalid Dailymotion URL. Use a dailymotion.com or dai.ly video URL.`
- **Cause:** The supplied `videoUrl` is from another host, uses a non-HTTP(S) protocol, contains credentials, or cannot be parsed.
- **Solution:** Supply a valid `dailymotion.com/video/<id>`, `dai.ly/<id>`, or bare alphanumeric video ID.

#### `Failed to get Dailymotion video: Dailymotion Data API authentication failed (HTTP 401).`
- **Cause:** The `apiKey` value is expired, invalid, a raw Studio `API Key` (`client_id`) instead of an OAuth `access_token`, or was obtained from an incompatible token endpoint (e.g., `oauth2.dailymotion.com/v2/token` instead of `api.dailymotion.com/oauth/token`).
- **Solution:** Remove `apiKey` to use public oEmbed for public videos, or generate a valid OAuth access token via `https://api.dailymotion.com/oauth/token`.

#### `Failed to get Dailymotion video: Dailymotion video not found or unavailable (oEmbed rejected video URL).`
- **Cause:** The video ID does not exist, was deleted, or is private/geo-restricted.
- **Solution:** Verify the video opens publicly in a browser or provide a valid OAuth token with access permissions.

### Error Reference

| Error Message | Cause | Resolution |
|---------------|-------|------------|
| `Video URL is required` | `videoUrl` is empty or whitespace | Supply a Dailymotion URL or video ID. |
| `Invalid Dailymotion URL. Could not extract video ID.` | Valid Dailymotion domain without `/video/<id>` path | Use a direct video URL or `dai.ly/<id>`. |
| `Dailymotion Data API authentication failed (HTTP 401/403)` | Invalid or unauthorized `apiKey` token | Clear `apiKey` for public oEmbed or refresh the OAuth token via `api.dailymotion.com/oauth/token`. |
| `Dailymotion video not found` / `oEmbed rejected video URL` | Non-existent or private video | Verify the video ID and public availability. |
| `Dailymotion Data API/oEmbed rate limit reached (HTTP 429)` | Too many requests | Add throttling or delay between requests. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Dailymotion Get Thumbnails](/docs/dailymotion-get-thumbnails) – Retrieve available Dailymotion video thumbnail URLs by resolution
- [Dailymotion Get Transcript](/docs/dailymotion-get-transcript) – Extract Dailymotion video subtitles and transcripts in text, JSON, SRT, or VTT
- [Vimeo Get Video](/docs/vimeo-get-video) – Retrieve metadata for Vimeo videos
- [Function](/docs/function) – Transform video metadata or parse embed fields

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-01 | Initial documentation for `dailymotion-get-video` covering public oEmbed mode, authenticated Data API mode, URL parsing rules, verified outputs, and example workflow. |

<!-- /SECTION: changelog -->
