---
node_id: "format-date"
title: "Format Date"
description: "Format a date, ISO string or millisecond timestamp into a custom string pattern, optionally in a specific timezone."
category: "data-transformation-etl"
subcategory: "date-time"
version: "1.0.0"
language: "en"
last_updated: "2026-12-09"
author: "Fusion Team"
tags:
  - format-date
  - date
  - time
  - format
  - timezone
  - timestamp
  - date-time
related_nodes:
  - now
  - parse-date
  - convert-timezone
  - date-add
  - date-compare
---

<!-- SECTION: header -->
# Format Date

> **Category:** Data Transformation (ETL) | **Subcategory:** Date & Time | **Type:** Action Node

Turn a date (ISO string, date string or Unix timestamp in milliseconds) into a custom string such as `2026-03-15 14:05` or `15/03/2026`. You can format it in any IANA timezone.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Format Date** node takes a date value and builds a string from a format pattern made of tokens (`YYYY`, `MM`, `DD`, `HH`, `mm`, `ss`, …). The date can come from the node's `data` parameter or from the incoming data. If you set a `timezone`, the date parts (year, month, day, hour, minute, second) are calculated in that timezone. Otherwise the timezone of the server running the workflow is used.

### Key Features

- **Custom Patterns:** Build any layout from year, month, day, hour, minute and second tokens
- **Padded or Unpadded:** Double tokens (`MM`, `DD`, `HH`, …) add a leading zero, single tokens (`M`, `D`, `H`, …) don't
- **Timezone Support:** Format the date in any IANA timezone (e.g. `Europe/Paris`, `America/New_York`, `Asia/Tokyo`)
- **Flexible Input:** Accepts ISO 8601 strings, other date strings that JavaScript can parse, and Unix timestamps in **milliseconds** (as a number or a numeric string)
- **24-Hour Clock:** Hours are always output from `0` to `23`

### Use Cases

- Build file names like `report_20260315_140509.csv`
- Display dates in a local format (`DD/MM/YYYY`, `MM/DD/YYYY`) in emails, Slack messages or PDFs
- Convert a UTC timestamp into a customer's local time
- Produce `YYYY-MM-DD` keys for database partitions or folder names

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `string` | ❌ No | — | The date to format. If empty, the node uses its incoming data |
| `format` | `string` | ✅ Yes | — | The output pattern, built from the tokens below (e.g. `YYYY-MM-DD HH:mm:ss`) |
| `timezone` | `string` | ❌ No | Server timezone | IANA timezone to format the date in (e.g. `UTC`, `Europe/Paris`, `Africa/Casablanca`) |

### Format Tokens

| Token | Meaning | Example (`2026-03-05 09:07:03`) |
|-------|---------|------|
| `YYYY` | 4-digit year | `2026` |
| `YY` | 2-digit year | `26` |
| `MM` | Month, 2 digits | `03` |
| `M` | Month, no padding | `3` |
| `DD` | Day of month, 2 digits | `05` |
| `D` | Day of month, no padding | `5` |
| `HH` | Hour (0–23), 2 digits | `09` |
| `H` | Hour (0–23), no padding | `9` |
| `mm` | Minutes, 2 digits | `07` |
| `m` | Minutes, no padding | `7` |
| `ss` | Seconds, 2 digits | `03` |
| `s` | Seconds, no padding | `3` |

All other characters (`-`, `/`, `:`, `_`, spaces, `T`, `Z`, …) are copied as they are.

> **Not supported:** month or day names (`MMM`, `dddd`), 12-hour clock (`hh`, `A`), milliseconds (`SSS`) and timezone offsets. If you need these, use a **Function** node.

### Supported Input Values

| Input | Example | How it's read |
|-------|---------|---------------|
| ISO 8601 string | `"2026-03-15T14:05:09Z"` | Parsed as a date |
| ISO string with offset | `"2026-03-15T14:05:09+01:00"` | Parsed as a date, with the offset taken into account |
| Number | `1773583509000` | Unix timestamp in **milliseconds** |
| Numeric string | `"1773583509000"` | Converted to a number, then read as milliseconds |

> Timestamps are read as **milliseconds**. A Unix timestamp in **seconds** (e.g. `1773583509`) gives a date in January 1970. Multiply it by `1000` first.

### Example

```json
{
  "data": "2026-03-15T14:05:09Z",
  "format": "DD/MM/YYYY HH:mm",
  "timezone": "Europe/Paris"
}
```

**Output:** `"15/03/2026 15:05"`

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string \| number` | The date to format, used when the `data` parameter is empty. It must be the date value itself, not an object (e.g. `"2026-03-15T14:05:09Z"`, not `{ "date": "..." }`) |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The formatted date |
| `error` | `Error` | Emitted if the date, format or timezone is missing or invalid |

### Output Example

```json
"2026-03-15 14:05:09"
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

All examples use the date `2026-03-15T14:05:09Z`.

### Example: SQL Datetime in UTC

```json
{
  "data": "2026-03-15T14:05:09Z",
  "format": "YYYY-MM-DD HH:mm:ss",
  "timezone": "UTC"
}
```

**Output:** `"2026-03-15 14:05:09"`

---

### Example: Local Time in New York

```json
{
  "data": "2026-03-15T14:05:09Z",
  "format": "YYYY-MM-DD HH:mm:ss",
  "timezone": "America/New_York"
}
```

**Output:** `"2026-03-15 10:05:09"`

---

### Example: File Name Timestamp

```json
{
  "data": "2026-03-15T14:05:09Z",
  "format": "YYYYMMDD_HHmmss",
  "timezone": "Asia/Tokyo"
}
```

**Output:** `"20260315_230509"`

---

### Example: Unpadded Short Format

```json
{
  "data": "2026-03-15T14:05:09Z",
  "format": "D/M/YY H:m:s",
  "timezone": "UTC"
}
```

**Output:** `"15/3/26 14:5:9"`

---

### Example: Format a Millisecond Timestamp from the Input

Leave `data` empty so the node uses the incoming value.

**Input:** `1773583509000`

```json
{
  "format": "YYYY-MM-DD",
  "timezone": "UTC"
}
```

**Output:** `"2026-03-15"`

---

### Example: The Timezone Can Change the Day

```json
{
  "data": "2026-03-15T23:30:00Z",
  "format": "YYYY-MM-DD",
  "timezone": "Asia/Tokyo"
}
```

**Output:** `"2026-03-16"` (it's already the next day in Tokyo)

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Format a date in a workflow
```

### Common Patterns

- **Readable Notifications:** Trigger → Now → Format Date (`DD/MM/YYYY HH:mm`, `Europe/Paris`) → Slack / Email
- **Daily Export Files:** Cron → Now → Format Date (`YYYY-MM-DD`) → Create File (`export_<date>.csv`) → Google Drive / S3
- **Customer Local Time:** Webhook (UTC event time) → Format Date (customer's timezone) → SMS / WhatsApp

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Letters in my text are replaced by numbers

**Cause:** The node replaces **every** occurrence of `Y`, `M`, `D`, `H`, `m` and `s` in the pattern, including letters inside words. There's no escape syntax. For example `Date: YYYY-MM-DD` gives `15ate: 2026-03-15`, and `MMM` gives `033`.

**Solution:** Keep only tokens and separators in `format`, and add any text before or after the date in the next node (e.g. `Date: {{formattedDate}}`).

#### The year is 1970

**Cause:** The timestamp is in **seconds** but the node reads it as **milliseconds**. `1773583509` gives `1970-01-21 12:39:43`.

**Solution:** Multiply the timestamp by `1000` before formatting.

#### The time is off by a few hours

**Cause:** No `timezone` is set, so the server's timezone is used. Also, a date string without `Z` or an offset (e.g. `2026-03-15T14:05:09`) is read as the server's local time.

**Solution:** Always set `timezone` (e.g. `UTC`), and send ISO strings that include `Z` or an offset.

#### `Date formatting failed: Invalid date input - expected Date, string, or number`

**Cause:** The incoming data is an object or an array instead of a date value.

**Solution:** Set the `data` parameter to the date field, or extract the field with a node before this one so that only the date value is passed in.

### Error Messages

| Message | Cause | Solution |
|---------|-------|----------|
| `Data is required for date formatting` | `data` is empty and there's no input | Set `data` or connect a node that sends a date |
| `Format is required for date formatting` | `format` is empty | Enter a pattern such as `YYYY-MM-DD` |
| `Date formatting failed: Invalid date string: ...` | The string can't be read as a date | Use ISO 8601 (e.g. `2026-03-15T14:05:09Z`) |
| `Date formatting failed: Invalid date timestamp: ...` | The number is out of range | Check the timestamp value |
| `Date formatting failed: Unsupported timezone: ...` | The timezone isn't a valid IANA name | Use an IANA name such as `Europe/Paris` or `UTC` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Now](../now/en.md) - Get the current date and time to format
- [Parse Date](../parse-date/en.md) - Read a date string into a date value
- [Convert Timezone](../convert-timezone/en.md) - Convert a date from one timezone to another
- [Date Add](../date-add/en.md) - Add or subtract time from a date

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-09 | Initial release |

<!-- /SECTION: changelog -->
