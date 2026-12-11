---
node_id: "eleven-labs-speech-to-text"
title: "Eleven Labs: Speech to Text"
description: "Transcribe an audio recording into text using the ElevenLabs Scribe speech-to-text API."
category: "Generative AI & LLMs"
subcategory: "Multimodal AI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-11"
author: "Fusion Team"
tags:
  - elevenlabs
  - speech-to-text
  - transcription
  - scribe
  - audio
  - generative-ai
  - multimodal
related_nodes:
  - eleven-labs-text-to-speech
  - eleven-labs-speech-to-speech
  - eleven-labs-list-voices
  - http-request
  - function
---

<!-- SECTION: header -->
# Eleven Labs: Speech to Text

> **Category:** Generative AI & LLMs | **Subcategory:** Multimodal AI | **Type:** Action Node

Transcribe a recording into text with [ElevenLabs](https://elevenlabs.io/) Scribe. The audio can come from a URL, a data URI or a base64 string.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node uploads your audio to one ElevenLabs endpoint:

```text
POST https://api.elevenlabs.io/v1/speech-to-text
```

The file is sent as `multipart/form-data` with the API key in the `xi-api-key` header, and the transcription comes back as JSON.

Whatever form the audio arrives in, the node resolves it to bytes before uploading: a URL is downloaded first, a data URI is decoded, and anything else is treated as raw base64.

### Key Features

- **Three input forms:** An HTTP(S) URL, a `data:` URI, or a plain base64 string
- **Automatic download:** A URL is fetched by the node, so no separate download step is needed
- **Model choice:** Defaults to `scribe_v2`
- **Rich output:** ElevenLabs returns the transcript along with the detected language and per-word timings

### Use Cases

- Transcribe meeting or call recordings
- Generate subtitles from the word-level timings
- Turn voice messages into text for a chatbot or ticketing system
- Index audio content so it can be searched
- Transcribe voicemail into an email or notification

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | ElevenLabs API key, sent in the `xi-api-key` header |
| `audioUrl` | `string` | Conditional | — | The audio to transcribe. See the forms below |
| `audioFile` | `string` | Conditional | — | Alternative field for the same thing |
| `modelId` | `string` | ❌ No | `scribe_v2` | Which transcription model to use |

> **One of `audioUrl` or `audioFile` is required.** If neither is set, the node fails before making a request.

### Audio Input

Both `audioUrl` and `audioFile` accept the same three forms, and the node decides from the string itself:

| Form | Example | What happens |
|------|---------|--------------|
| HTTP(S) URL | `https://example.com/call.mp3` | The node downloads it and uses the server's `Content-Type` |
| Data URI | `data:audio/wav;base64,UklGR...` | Decoded, and the MIME type is read from the prefix |
| Raw base64 | `UklGRiQAAABXQVZF...` | Decoded, and the type is assumed to be `audio/mpeg` |

> Despite their names, **both fields behave identically** — `audioFile` accepts a URL just as `audioUrl` accepts base64. Use whichever reads better.

#### Which Field Wins

If both are filled in, **`audioUrl` is used** and `audioFile` is ignored. Set only one to avoid confusion.

#### Raw Base64 Is Always Labelled `audio/mpeg`

When you pass plain base64 with no data URI prefix, the node labels the upload `audio/mpeg` regardless of the real format. Sending base64 WAV or FLAC this way means the file is announced as MP3.

**Use a data URI** when the audio isn't MP3, so the correct type travels with it:

```text
data:audio/wav;base64,UklGR...
```

### API Key

Create a key in your [ElevenLabs profile settings](https://elevenlabs.io/app/settings/api-keys). Store it in Fusion's secret system:

```json
{
  "apiKey": "{{secrets.elevenLabsApiKey}}"
}
```

> ⚠️ Never save a real API key inside a workflow file. Exported workflow JSON is often committed to Git, where the key becomes readable by anyone with repository access.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read — every value comes from the node's parameters |

> To transcribe audio produced upstream, bind it with an expression, e.g. `audioUrl: {{input.recordingUrl}}`.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The transcription returned by ElevenLabs, passed through unchanged |
| `error` | `Error` | A download, authentication, validation or API failure |

### Output Structure

The response comes straight from ElevenLabs and typically contains:

| Field | Type | Description |
|-------|------|-------------|
| `text` | `string` | The full transcript |
| `language_code` | `string` | The detected language |
| `language_probability` | `number` | Confidence in that detection |
| `words` | `array` | Each word with its `start` and `end` time in seconds |

```json
{
  "text": "Hello, this is a test recording.",
  "language_code": "eng",
  "language_probability": 0.98,
  "words": [
    { "text": "Hello", "start": 0.12, "end": 0.48, "type": "word" },
    { "text": ",", "start": 0.48, "end": 0.48, "type": "spacing" },
    { "text": "this", "start": 0.61, "end": 0.79, "type": "word" }
  ]
}
```

> Fields vary by model and API version. Connect a **Log** node the first time to see the real shape before mapping fields downstream.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Transcribe from a URL

```json
{
  "apiKey": "{{secrets.elevenLabsApiKey}}",
  "audioUrl": "https://example.com/recordings/call-2026-12-11.mp3"
}
```

---

### Example: Transcribe a Recording from a Previous Node

```json
{
  "apiKey": "{{secrets.elevenLabsApiKey}}",
  "audioUrl": "{{input.recordingUrl}}"
}
```

---

### Example: Transcribe Base64 Audio

Use a data URI so the format is declared correctly.

```json
{
  "apiKey": "{{secrets.elevenLabsApiKey}}",
  "audioFile": "data:audio/wav;base64,{{input.audioBase64}}"
}
```

---

### Example: Round Trip from Text to Speech

The **Text to Speech** node returns `audio` as raw base64 and `contentType` alongside it. Combine them into a data URI:

```json
{
  "apiKey": "{{secrets.elevenLabsApiKey}}",
  "audioFile": "data:{{input.contentType}};base64,{{input.audio}}"
}
```

---

### Example: Choose a Model

```json
{
  "apiKey": "{{secrets.elevenLabsApiKey}}",
  "audioUrl": "https://example.com/interview.mp3",
  "modelId": "scribe_v1"
}
```

---

### Example: Build Subtitle Lines

Add a **Function** node after this one to group the words into timed captions:

```javascript
input.words
  .filter(w => w.type === "word")
  .map(w => `${w.start.toFixed(2)} --> ${w.end.toFixed(2)}  ${w.text}`)
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Transcribe audio with Eleven Labs Speech to Text
```

### Common Patterns

- **Call transcription:** Telephony webhook (recording URL) → Speech to Text → Database
- **Voicemail to email:** New recording → Speech to Text → Function (format) → Email
- **Subtitles:** Storage (video audio) → Speech to Text → Function (build SRT) → Storage
- **Voice command:** Chat audio message → Speech to Text → LLM → Reply
- **Summarise a meeting:** Recording → Speech to Text → LLM (summarise) → Slack

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `audioUrl or audioFile is required for speech-to-text operation`

**Cause:** Neither field is set, or an upstream expression resolved to an empty string.

**Solution:** Provide one of them. If the value comes from a previous node, check it actually arrives.

#### `Failed to fetch audio from URL: <status>`

**Cause:** The node couldn't download the file. The URL may be wrong, expired, or need authentication — the node sends no credentials when fetching.

**Solution:** Check the URL opens anonymously. For a protected file, download it with an **HTTP Request** node first and pass the base64 through `audioFile`. Note that many cloud-storage links expire.

#### `Eleven Labs API error (Status: 401)`

**Cause:** The API key is missing, wrong or revoked.

**Solution:** Check the key in your ElevenLabs settings and that the secret resolves.

#### `Eleven Labs API error (Status: 422)` with `Validation errors: ...`

**Cause:** A parameter was rejected — often an unknown `modelId`, or audio the API can't read.

**Solution:** Read the field path in the message. Check the model name, and confirm the audio plays locally.

#### The transcript is empty or nonsense

**Cause:** Often a format mismatch: raw base64 is always announced as `audio/mpeg`, so a WAV or FLAC file sent that way is mislabelled.

**Solution:** Use a data URI with the real MIME type, or pass a URL so the server's own type is used.

#### `Eleven Labs API error (Status: 429)`

**Cause:** Rate limit or concurrency limit reached.

**Solution:** Add a delay between runs, or lower concurrency when transcribing several files in a loop.

#### A long recording fails or times out

**Cause:** The whole file is held in memory and uploaded in one request. There is no chunking and no configurable timeout.

**Solution:** Split long recordings into shorter segments before transcribing, and transcribe them one at a time.

### Error Reference

| Message / Status | Cause | Solution |
|------------------|-------|----------|
| `audioUrl or audioFile is required...` | No audio supplied | Set one of the two fields |
| `Failed to fetch audio from URL: <status>` | The download failed | Check the URL is public and current |
| `401` | Invalid API key | Check the key |
| `403` | Not permitted for this plan | Check the plan's features |
| `422` | Validation error | Read the field path in the message |
| `429` | Rate limit | Slow down or reduce concurrency |

> Error messages include the API's full response body after `Details:`. That body may echo parts of your request, so be careful routing errors to public logs.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Eleven Labs: Text to Speech](../eleven-labs-text-to-speech/en.md) - The reverse operation, turning text into audio
- [Eleven Labs: Speech to Speech](../eleven-labs-speech-to-speech/en.md) - Convert a recording into another voice
- [Eleven Labs: List Voices](../eleven-labs-list-voices/en.md) - Browse the available voices
- [HTTP Request](/docs/http-request) - Download a protected audio file before transcribing
- [ElevenLabs Speech to Text documentation](https://elevenlabs.io/docs/api-reference/speech-to-text/convert) - Full parameter and response reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-11 | Initial release |

<!-- /SECTION: changelog -->
