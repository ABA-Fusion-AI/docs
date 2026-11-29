---
node_id: "suno-ai"
title: "Suno AI: Generate Music"
description: "Generate high-fidelity songs, instrumental tracks, and vocal music from text prompts and lyrics using the Suno AI API."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-11-26"
author: "Fusion Team"
tags:
  - "suno-ai"
  - "suno"
  - "music-generation"
  - "audio"
  - "text-to-music"
  - "instrumental"
  - "generative-ai"
  - "lyrics"
related_nodes:
  - "deepgram"
  - "stability-ai"
  - "open-ai-dalle"
  - "function"
  - "log"
---

<!-- SECTION: header -->

# Suno AI: Generate Music

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Generates studio-quality original music, full songs with realistic vocals, or background instrumentals across any genre using the Suno AI generation engine.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->

## Overview

The **Suno AI: Generate Music** node connects your workflows to the [Suno AI API](https://docs.sunoapi.org/), enabling automated, programmatic generation of full-length music tracks from text prompts, style tags, and lyrics.

Suno is a state-of-the-art generative audio foundation model capable of producing realistic singing vocals, complex acoustic and electronic arrangements, dynamic chord progressions, and studio-grade mastering. Whether you need background music for marketing videos, custom podcast intros, automated soundtrack scoring, or full lyrical pop and rock songs, this node delivers finished audio directly into your workflow.

### Key Capabilities

- **Vocal & Instrumental Generation:** Generate complete songs featuring male or female singing voices, or toggle `makeInstrumental` for purely acoustic, ambient, or electronic instrumentals.
- **Dual Operating Modes:**
  - **Prompt Mode (`customMode: false`):** Simply describe the vibe or concept (e.g., *"An upbeat retro 80s synthwave anthem with energetic drums"*), and Suno composes the music, arrangement, and lyrics automatically.
  - **Custom Songwriting Mode (`customMode: true`):** Provide your own custom lyrics, specify verse/chorus structures, assign a track title, pick exact musical genres (`style`), exclude unwanted instruments (`negativeTags`), and configure fine-grained acoustic weights.
- **Multi-Model Support:** Choose between Suno foundation model architectures, including the flagship `V6`, `V6_WILD`, `V6_MINI`, `V5_5`, `V5`, and `V4` series.
- **Integrated Polling (`waitAudio`):** Polls the Suno task every 5 seconds, for up to 150 seconds, and returns the tracks available when the first or all tracks are ready.
- **Asynchronous Callback Support:** For long-running batch jobs, disable `waitAudio` and provide a `callBackUrl` to receive webhook notifications upon completion.
- **Graceful Lifecycle Management:** Supports workflow cancellation and abortion (`stop`), immediately releasing polling loops when a workflow run is stopped.

### How It Works

```text
Prompt / lyrics → Suno AI node → Generate task
  waitAudio: true  → Poll → Return available tracks or a pending task ID
  waitAudio: false → Return the initial API response with the task ID
  callBackUrl      → Provider sends task updates to your webhook
```

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

To use this node, you need an API key from a Suno API provider (such as [SunoAPI.org](https://docs.sunoapi.org/)):
1. Create an account on the provider's platform.
2. Obtain your **API Key** from the developer dashboard.
3. Keep your key secure and reference it using Fusion secrets or environment variables.

---

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiKey` | `string` | ✅ Yes | — | Secret API key for authentication with the Suno API wrapper (`Bearer <token>`). |
| `prompt` | `string` | ✅ Yes | — | Text prompt describing the music, or full song lyrics when `customMode` is enabled. |
| `makeInstrumental` | `boolean` | ❌ No | `false` | When enabled (`true`), generates audio without vocals or singing. |
| `customMode` | `boolean` | ❌ No | `false` | Enables advanced song customization (`title`, `style`, `negativeTags`, `duration`, `vocalGender`, etc.). |
| `model` | `enum` | ❌ No | `V6` | Suno model generation architecture: `V6`, `V6_WILD`, `V6_MINI`, `V5_5`, `V5`, `V4_5PLUS`, `V4_5ALL`, `V4_5`, `V4`. |
| `title` | `string` | ❌ No | — | Title of the generated song (used when `customMode` is `true`). |
| `style` | `string` | ❌ No | — | Musical style and genre description; sent only when `customMode` is `true`. |
| `tags` | `array[string]` | ❌ No | — | In custom mode, tags are joined to create the style prompt when `style` is empty. |
| `negativeTags` | `string` | ❌ No | — | Styles, instruments, or acoustic qualities to exclude (e.g., `"drums, distortion, heavy bass"`). |
| `duration` | `number` | ❌ No | — | Desired duration in seconds (`10`–`360`); sent only when `customMode` is `true`. |
| `vocalGender` | `enum` | ❌ No | — | Preferred vocal performer gender: `"m"` (Male) or `"f"` (Female). |
| `styleWeight` | `number` | ❌ No | — | How strictly the generation adheres to the style prompt (`0.0` to `1.0`). |
| `weirdnessConstraint`| `number` | ❌ No | — | Controls sonic experimentalism and creative unpredictability (`0.0` = conventional, `1.0` = avant-garde). |
| `audioWeight` | `number` | ❌ No | — | Audio consistency weighting factor (`0.0` to `1.0`). |
| `waitAudio` | `boolean` | ❌ No | `true` | When `true`, waits and polls until the audio is rendered and ready. When `false`, returns the initial `taskId` immediately. |
| `callBackUrl` | `string` | ✅ Yes | — | Valid, publicly reachable webhook URL for provider task updates. The current node schema requires this even when `waitAudio` is `true`. |

---

### Choosing the Right Generation Mode

#### 1. Quick Instrumental Mode
Ideal for background music, YouTube videos, meditation, and presentations:
- **`makeInstrumental`:** `true`
- **`customMode`:** `true` (required for `tags` and `duration` to be sent)
- **`prompt`:** `"A relaxing piano instrumental with gentle rain and warm ambient pads"`
- **`tags`:** `["piano", "relaxing", "ambient"]`
- **`duration`:** `60`
- **`callBackUrl`:** Your publicly reachable callback URL

#### 2. Full Song Mode (Lyrics + Vocals)
Ideal for custom jingles, marketing songs, or songwriting:
- **`makeInstrumental`:** `false`
- **`customMode`:** `true`
- **`title`:** `"Midnight Horizon"`
- **`style`:** `"Synthpop, 80s drums, energetic female vocals, retro synthesizer"`
- **`vocalGender`:** `"f"`
- **`prompt`:**
  ```text
  [Verse 1]
  Neon lights across the floor
  We don't look back anymore
  Racing through the city night
  Everything is burning bright

  [Chorus]
  Hold on to the midnight wire
  Catch the sparks and feel the fire!
  ```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->

## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Incoming workflow trigger data. Parameters can reference upstream values using expressions (e.g. `{{ $json.musicPrompt }}`). |

---

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | Returns the initial API response when `waitAudio` is `false`; otherwise returns available tracks on `FIRST_SUCCESS`/`SUCCESS`, or a pending task ID after a polling timeout. |
| `error` | `object` | Emitted if authentication fails, sensitive words are rejected, or network errors occur. |

---

### Output Schema

With `waitAudio: true`, the node returns `tracks` when the provider reports `FIRST_SUCCESS` or `SUCCESS`. The first status may contain only one track. The following is an illustrative `SUCCESS` response; track fields come directly from the provider and may vary:

```json
{
  "code": 200,
  "msg": "Music generated successfully.",
  "taskId": "c1f789ab-45cd-4e89-91ab-67890abcdef1",
  "status": "SUCCESS",
  "tracks": [
    {
      "id": "track-01a2b3c4-5678-90de-f123-456789abcdef",
      "title": "A relaxing piano instrumental",
      "audio_url": "https://cdn1.suno.ai/track-01a2b3c4.mp3",
      "image_url": "https://cdn1.suno.ai/track-01a2b3c4.jpeg",
      "duration": 30.2,
      "tags": "piano, relaxing",
      "prompt": "A relaxing piano instrumental",
      "model_name": "V6"
    }
  ],
  "data": {
    "taskId": "c1f789ab-45cd-4e89-91ab-67890abcdef1",
    "status": "SUCCESS",
    "response": {
      "sunoData": [
        {
          "id": "track-01a2b3c4-5678-90de-f123-456789abcdef",
          "title": "A relaxing piano instrumental",
          "audio_url": "https://cdn1.suno.ai/track-01a2b3c4.mp3",
          "image_url": "https://cdn1.suno.ai/track-01a2b3c4.jpeg",
          "duration": 30.2,
          "tags": "piano, relaxing",
          "prompt": "A relaxing piano instrumental",
          "model_name": "V6"
        }
      ]
    }
  }
}
```

---

### Downstream Expressions Reference

Downstream nodes (such as **Email**, **Slack**, **HTTP Request**, or **Cloud Storage**) can access generated audio files directly:

| Field Expression | Return Type | Description |
|---|---|---|
| `{{ $json.tracks[0].audio_url }}` | `string` | Direct public URL to download the first generated MP3 audio track. |
| `{{ $json.tracks[1]?.audio_url }}` | `string or undefined` | Second track URL, if the provider has returned a second variation. |
| `{{ $json.tracks[0].image_url }}` | `string` | Cover artwork image URL generated for the track. |
| `{{ $json.tracks[0].duration }}` | `number` | Exact duration in seconds of the rendered track. |
| `{{ $json.taskId }}` | `string` | Unique task ID associated with the generation job. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->

## Examples

### Example 1: Generate a 30-Second Ambient Piano Instrumental

Create a soothing acoustic piano track for background listening or video narration.

**Node Parameters:**
```json
{
  "apiKey": "••••••••••••••••••••••••",
  "prompt": "A relaxing piano instrumental",
  "makeInstrumental": true,
  "customMode": true,
  "tags": ["piano", "relaxing"],
  "duration": 30,
  "model": "V6",
  "callBackUrl": "https://your-domain.example/webhooks/suno"
}
```

---

### Example 2: AI Music Video Pipeline

Chain Suno AI with downstream storage and messaging services:

1. **Manual Trigger:** Initiates the music creation process.
2. **Suno AI: Generate Music:** Starts generation and returns the tracks available when polling succeeds.
3. **HTTP Request:** Downloads the MP3 file from `{{ $json.tracks[0].audio_url }}`.
4. **Google Drive / S3:** Uploads the finished MP3 and cover artwork.
5. **Slack:** Posts the song title, duration, and download link to the `#media-production` channel.

---

### Example Workflow

The following workflow triggers the **Suno AI: Generate Music** node to request a 30-second relaxing piano instrumental. Replace the blank API key and example callback URL before running it.

```fusion-workflow
src: example.workflow.json
title: Generate Music with Suno AI
```

<!-- /SECTION: examples -->

---

<!-- SECTION: troubleshooting -->

## Troubleshooting

### API & Authentication Errors

#### `Suno AI API HTTP 401: Unauthorized`
- **Cause:** The provided `apiKey` is invalid, expired, or missing.
- **Solution:** Verify your API key on your Suno provider dashboard and ensure it is entered without leading or trailing spaces.

#### `Suno AI API HTTP 402 / 429: Insufficient credits or Rate Limit`
- **Cause:** Your account balance has run out of generation credits, or too many concurrent tasks were requested.
- **Solution:** Top up generation credits on your provider dashboard, or space requests out using workflow delays.

---

### Generation Failures

#### `Suno AI generation failed (Status: SENSITIVE_WORD_ERROR)`
- **Cause:** The prompt or lyrics contain terms flagged by content safety and moderation filters (e.g. copyrighted artist names, explicit language, or prohibited themes).
- **Solution:** Rephrase the prompt using generic genre descriptions (e.g., use *"heavy rock in the style of 90s grunge"* instead of referencing a trademarked band name).

#### `Generation is taking longer than expected (status: PENDING)`
- **Cause:** Suno server load is exceptionally high, and rendering exceeded the default 150-second polling timeout.
- **Solution:** The task is still completing on Suno servers. Use the returned `taskId` with a custom HTTP check, or configure `callBackUrl` to handle notifications asynchronously.

#### `Suno AI task execution was stopped`
- **Cause:** The user manually clicked Stop / Cancel in the workflow canvas while the polling loop was running.
- **Solution:** This is expected behavior. Rerun the workflow when ready to initiate a new generation job.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->

## Related Nodes

- [Stability AI: Generate Images](/docs/stability-ai) – Generate photorealistic cover artwork and visual assets for your music.
- [Deepgram](/docs/deepgram) – Transcribe audio tracks, voice notes, and speech to text.
- [OpenAI DALL-E](/docs/open-ai-dalle) – Create promotional banners and album artwork.
- [Function](/docs/function) – Dynamically build complex lyrics and prompt templates using JavaScript.
- [Log](/docs/log) – Inspect Suno response objects, task IDs, and CDN download links.

<!-- /SECTION: related -->
