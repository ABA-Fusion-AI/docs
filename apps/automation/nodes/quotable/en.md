---
node_id: "quotable"
title: "Quotable"
description: "Get random quotes with verified tag and length filters."
category: "Web Search & Information"
subcategory: "Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - quotable
  - quotes
  - reference
  - inspiration
  - random
  - tags
related_nodes:
  - free-dictionary
  - function
  - set-variable
  - manual-trigger
---

<!-- SECTION: header -->
# Quotable

> **Category:** Web Search & Information&nbsp;&nbsp;|&nbsp;&nbsp;**Subcategory:** Reference&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Retrieve random quotes from Quotable with strict tag (`AND` / `OR`) and maximum character length verification, backed by Quotable's published dataset repository when the live API endpoint is unavailable.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Quotable** node fetches random quotes without requiring any API key or credentials.

1. It first queries the public Quotable API (`https://api.quotable.io/quotes/random`) with an 8-second timeout and verifies that the returned quote matches the requested `tags` and `maxLength`.
2. If the public API endpoint is unavailable or does not return a valid matching quote, the node transparently falls back to Quotable's official dataset (`https://raw.githubusercontent.com/quotable-io/data/master/data/quotes.json`), filters matching quotes locally, and returns a random match while reporting the source used in `source` (`"Quotable API"` or `"Quotable data repository"`).

### Key Features

- **Verified Tag Filtering (`AND` & `OR`):** Filter by a single tag (`wisdom`), combine tags with `|` for `OR` (`inspirational|wisdom`), or combine tags with `,` for `AND` (`technology,famous-quotes`). Tag comparison normalizes case and spaces to hyphens (e.g., `"Famous Quotes"` matches `famous-quotes`).
- **Strict Length Constraint:** Enforce a maximum quote character length (`maxLength`, positive integer) across both the API query and dataset fallback.
- **Resilient Official Fallback:** Automatically switches from `"Quotable API"` to `"Quotable data repository"` if `api.quotable.io` is down or unreachable, without inventing data or changing schemas.
- **Normalized Quote Metadata:** Returns `id`, `content`, `author`, `author_slug`, `tags`, `length`, and optional `date_added` / `date_modified`.
- **Dynamic Input Support:** Accepts `tags` and `maxLength` from incoming workflow data when not statically configured.
- **Zero Authentication Required:** Works immediately out of the box.

### Use Cases

- **Daily Inspiration & Team Digests:** Post a short wisdom or technology quote (`maxLength: 100`) to Slack, Discord, or email every morning.
- **Social Media & Content Automation:** Generate quote cards or newsletter headers filtered by topic tags.
- **UI & Widget Feeds:** Populate dashboards or notification banners with verified concise quotes.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `tags` | `string` | ❌ No | `""` | Tag filter expression. Separate tags with `,` for **AND** (all tags required) or `\|` for **OR** (any group matches), e.g., `inspirational\|wisdom` or `technology,famous-quotes`. Supports expressions. |
| `maxLength` | `number` | ❌ No | — | Maximum quote length in characters. Must be a positive integer (`>= 1`). Supports expressions. |

### Tag Expression Syntax

| Syntax | Meaning | Example |
|--------|---------|---------|
| Single tag | Quote must have this tag | `wisdom` |
| Comma `,` (**AND**) | Quote must have **all** listed tags | `technology,famous-quotes` |
| Pipe `\|` (**OR**) | Quote matches if **any** group matches | `inspirational\|wisdom` |
| Combined | Groups split by `\|`, each requiring all `,` tags | `technology,famous-quotes\|wisdom` |

> **Note:** Empty tag segments (such as `wisdom,` or `|wisdom`) are rejected with a validation error rather than silently ignored.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object \| unknown` | Optional incoming workflow data. When configured values are omitted, `input.tags` and `input.maxLength` are used automatically. |

#### Dynamic Input Precedence

- **`tags`:** Uses `config.tags` if non-empty; otherwise falls back to `input.tags` (string).
- **`maxLength`:** Uses `config.maxLength` if defined; otherwise falls back to `input.maxLength`.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Emitted with `query`, `source`, and the normalized `quote` object. |
| `error` | Runtime error | Emitted on invalid `maxLength` / `tags`, unreachable sources, or when no quote matches the filters. |

### Output Examples (`success`)

#### 1. Unfiltered Request (Empty `tags` and `maxLength`)

```json
{
  "success": true,
  "query": {},
  "source": "Quotable data repository",
  "quote": {
    "id": "iUBBoBk8rSal",
    "content": "If you want your life to be more rewarding, you have to change the way you think.",
    "author": "Oprah Winfrey",
    "author_slug": "oprah-winfrey",
    "tags": [
      "Famous Quotes",
      "Change"
    ],
    "length": 81
  }
}
```

#### 2. Filtered by `tags` (`technology,famous-quotes`) and `maxLength` (`100`)

```json
{
  "success": true,
  "query": {
    "tags": "technology,famous-quotes",
    "maxLength": 100
  },
  "source": "Quotable data repository",
  "quote": {
    "id": "_0CfFQ4la0aN",
    "content": "If you can't explain it simply, you don't understand it well enough.",
    "author": "Albert Einstein",
    "author_slug": "albert-einstein",
    "tags": [
      "Famous Quotes",
      "Technology"
    ],
    "length": 68
  }
}
```

### Output Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | Always `true` on successful execution. |
| `query` | `object` | Echoes active `tags` and/or `maxLength` filters (empty `{}` when unfiltered). |
| `source` | `string` | Either `"Quotable API"` or `"Quotable data repository"` (official dataset fallback). |
| `quote.id` | `string` | Unique Quotable quote ID. |
| `quote.content` | `string` | Quote text. |
| `quote.author` | `string` | Author display name. |
| `quote.author_slug` | `string` | Kebab-case author slug (provided by API or derived from `author`). |
| `quote.tags` | `string[]` | List of tag labels on the quote. |
| `quote.length` | `number` | Character length of `quote.content`. |
| `quote.date_added` | `string` | Optional ISO date string when present in the quote record. |
| `quote.date_modified` | `string` | Optional ISO date string when present in the quote record. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

The example workflow connects **Manual Trigger → Quotable → Log**. It requests a random quote tagged `wisdom` with a maximum length of `100` characters and sends the output to **Log**.

```fusion-workflow
src: example.workflow.json
title: Fetch a random wisdom quote under 100 characters
```

### Common Implementation Patterns

#### Pattern 1: Scheduled Daily Quote Notification
1. Trigger daily with a schedule trigger.
2. Configure **Quotable** with `tags: "inspirational|wisdom"` and `maxLength: 140`.
3. Format `"{{input.quote.content}}" — {{input.quote.author}}` in a messaging or email node.

#### Pattern 2: Dynamic Topic-Based Quote Lookup
1. Pass `{ "tags": "technology", "maxLength": 120 }` from upstream workflow logic.
2. Leave **Quotable** `tags` and `maxLength` empty so incoming values apply dynamically.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `No quote matches the requested tags and maxLength`
- **Cause:** No quote in Quotable satisfies both the `tags` filter and `maxLength` constraint (for example, `tags: "wisdom"` with `maxLength: 5`).
- **Solution:** Increase `maxLength`, broaden `tags` with `|` (`OR`), or verify tag spelling (e.g., `famous-quotes` instead of an unknown tag).

#### `maxLength must be a positive integer`
- **Cause:** `maxLength` was set to `0`, a negative number, a decimal, or a non-numeric value.
- **Solution:** Provide a whole integer `>= 1` (e.g., `100`), or leave `maxLength` empty for no limit.

#### `tags must contain non-empty names separated by ',' or '|'`
- **Cause:** `tags` contains a leading, trailing, or consecutive separator (e.g., `wisdom,`, `|wisdom`, or `wisdom,,science`).
- **Solution:** Remove stray commas or pipes so every segment between separators is a non-empty tag name.

### Error Reference

| Error Message | Cause | Resolution |
|---------------|-------|------------|
| `maxLength must be a positive integer` | `maxLength` is `<= 0`, non-integer, or invalid type | Supply an integer `>= 1` or leave empty. |
| `tags must contain non-empty names separated by ',' or '\|'` | Empty segment in tag filter | Clean up leading/trailing `,` or `\|` separators. |
| `No quote matches the requested tags and maxLength` | Overly strict filter combination | Relax `maxLength` or broaden `tags`. |
| `Quotable sources unavailable: <error>` | Both `api.quotable.io` and GitHub dataset unreachable | Check network connectivity and retry. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Free Dictionary](/docs/free-dictionary) – Look up word definitions, phonetics, and examples
- [Function](/docs/function) – Format quote strings or combine author and tags
- [Set Variable](/docs/set-variable) – Store fetched quotes for reuse in a workflow

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-01 | Initial documentation for `quotable` covering verified tag/length filtering, API + GitHub dataset fallback, dynamic inputs, verified outputs, and example workflow. |

<!-- /SECTION: changelog -->
