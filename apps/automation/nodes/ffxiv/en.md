---
node_id: "ffxiv"
title: "FFXIV API"
description: "Search Final Fantasy XIV game data (items, actions, quests, achievements and more) through XIVAPI v2."
category: "Utilities & Misc"
subcategory: "Games"
version: "1.0.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - ffxiv
  - final-fantasy
  - xivapi
  - gaming
  - games
  - search
  - items
  - quests
related_nodes:
  - function
  - http-request
  - log
  - manual-trigger
  - poke-api
  - dn-d5e
---

<!-- SECTION: header -->
# FFXIV API

> **Category:** Utilities & Misc | **Subcategory:** Games | **Type:** Action Node

Search Final Fantasy XIV game data (items, actions, quests, achievements, mounts, NPCs and more) through the public [XIVAPI v2](https://v2.xivapi.com) search endpoint. No account or API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **FFXIV API** node sends one search request to `https://v2.xivapi.com/api/search` and returns the matching game rows, each with its sheet name, row ID, relevance score and a few display fields (name and icon).

Type a plain name such as `Potion` and the node searches the English `Name` column for you. Type an XIVAPI query such as `+Name~"Ring" +LevelItem>=700` and the node sends it unchanged, so you can filter on any column.

### Key Features

- **Plain-text search:** `Excalibur` is turned into `Name~"Excalibur"` (partial, case-insensitive match).
- **Advanced queries:** exact matches, numeric comparisons, required/excluded clauses, other languages and related columns.
- **Several sheets in one call:** search `Item`, `Action`, `Quest`, `Achievement` and other game sheets at once.
- **Ranked results:** every row comes with a `score`; best matches come first.
- **No credentials:** XIVAPI v2 is public.

### Use Cases

- **Chat bots:** answer `!item Excalibur` in Discord or Slack with the item name, ID and icon.
- **Item ID lookup:** turn item names into `row_id` values for crafting calculators or market-board tools.
- **AI agent tools:** give an assistant a reliable way to look up FFXIV game content.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | `string` | ✅ Yes | — | A plain name (`Potion`) or an XIVAPI query (`Name="Excalibur"`). See [How the query is read](#how-the-query-is-read). |
| `indexes` | `string` | ❌ No | `Item,Quest,Action,Achievement,Title` | Comma-separated XIVAPI sheet names to search, e.g. `Item` or `Item,Action`. |
| `limit` | `number` | ❌ No | `100` | Maximum number of rows to return. Whole number, `1` or more. XIVAPI returns at most **500** rows per request. |

Every parameter can be switched to **Expression** to take its value from an upstream node (see [Inputs](#inputs)).

### How the query is read

The node looks for any of these characters in `query`: `=` `~` `>` `<`.

| What you type | What is sent to XIVAPI | Behaviour |
|---------------|------------------------|-----------|
| `Hi-Potion` (none of the characters) | `Name~"Hi-Potion"` | Partial, case-insensitive match on the English `Name` column. Double quotes in your text are escaped for you. |
| `Name="Excalibur"` (contains `=`) | `Name="Excalibur"` | Sent unchanged as an XIVAPI query. |

> ⚠️ Plain text that happens to contain `=`, `~`, `>` or `<` (for example `Fire > Ice`) is sent unchanged and rejected by XIVAPI with a `400` error. Wrap it yourself: `Name~"Fire > Ice"`.

#### XIVAPI query syntax

| Syntax | Meaning | Example (verified) |
|--------|---------|--------------------|
| `Field~"text"` | Partial match, case-insensitive | `Name~"Potion"` → Potion, X-Potion, Hi-Potion… |
| `Field="text"` | Exact match | `Name="Excalibur"` → one row (`row_id` 9491) |
| `>` `>=` `<` `<=` | Numeric comparison | `LevelItem>=700` |
| `+clause` | Clause **must** match | `+Name~"Ring" +LevelItem>=700` |
| `-clause` | Clause **must not** match | `+Name~"Potion" -Name~"Hi"` → Potion, X-Potion, Max-Potion… |
| `clause` (no prefix) | Optional: only raises the score | `Name~"Potion"` |
| `Field@ja~"text"` | Search another language (`ja`, `de`, `fr`) | `Name@ja~"ポーション"` → Potion, Hi-Potion |
| `Relation.Field~"text"` | Search a related row's column | `ItemResult.Name~"Titanium Ingot"` on `Recipe` |

> 💡 When you combine several clauses, put `+` in front of each one you need. Without it, a clause is optional and rows that only match the other clauses are still returned.

### Indexes (sheets)

Write sheet names exactly as XIVAPI spells them:

- **Case-sensitive:** `Item` works, `item` fails.
- **No spaces after commas:** write `Item,Action`. With `Item, Action` only `Item` is searched and `Action` is silently skipped.
- **Unknown names are skipped** when at least one other name is valid (`Item,Foo` searches `Item`). If none is valid, XIVAPI returns `400 … no queries could be resolved`.

A plain-text query searches the `Name` column, so it only works on sheets that have one:

| Sheet | Content | Searchable column | Example query |
|-------|---------|-------------------|---------------|
| `Item` | Gear, consumables, materials | `Name` | `Excalibur` |
| `Action` | Job and role actions | `Name` | `Cure` |
| `Quest` | Main scenario, side and job quests | `Name` | `The Ultimate Weapon` |
| `Achievement` | Achievements | `Name` | `Mapping the Realm` |
| `ContentFinderCondition` | Duties: dungeons, trials, raids | `Name` | `Praetorium` |
| `Fate` | FATEs | `Name` | `The Eyes Have It` |
| `Status` | Buffs and debuffs | `Name` | `Regen` |
| `ClassJob` | Classes and jobs | `Name` | `paladin` |
| `PlaceName` | Zones and places | `Name` | `Limsa` |
| `Emote` | Emotes | `Name` | `dance` |
| `Mount` | Mounts | `Singular` | `Singular~"chocobo"` |
| `Companion` | Minions | `Singular` | `Singular~"chocobo"` |
| `ENpcResident` | Friendly NPCs | `Singular` | `Singular~"Tataru"` |
| `BNpcName` | Enemies | `Singular` | `Singular~"tonberry"` |
| `Recipe` | Crafting recipes | `ItemResult.Name` | `ItemResult.Name~"Titanium Ingot"` |

Notes:

- On `Singular` sheets a plain name fails with `400 … no queries could be resolved`; use the `Singular~"…"` form.
- `Title` is part of the default list but has no `Name` column, so plain-text searches never return titles.
- `NPC` and `InstanceContent` are **not** usable here: use `ENpcResident` and `ContentFinderCondition`.
- `Recipe` rows come back with an empty `fields` object (only `sheet` and `row_id`).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Description |
|-------|-------------|
| `input` | Starts the node. The node does **not** read the incoming data on its own: `query` must be filled in, either as text or as an **Expression**. |

To search for a value produced upstream, click **Expression** next to `Query` and pick the value, for example:

```
outputs.Function.success.query
```

With a **Function** node returning `{ query: "Potion" }`, the node searches for `Potion`.

### Outputs

| Output | Description |
|--------|-------------|
| `success` | The search ran. Fires even when nothing matched (`results` is then empty). |
| `error` | The query was empty, XIVAPI rejected the request, or XIVAPI could not be reached. |

### Output Schema (`success`)

Example for `query: "Hi-Potion"`, `indexes: "Item"`, `limit: 2`:

```json
{
  "success": true,
  "query": "Hi-Potion",
  "results": [
    {
      "score": 1,
      "sheet": "Item",
      "row_id": 4552,
      "fields": {
        "Icon": {
          "id": 20602,
          "path": "ui/icon/020000/020602.tex",
          "path_hr1": "ui/icon/020000/020602_hr1.tex"
        },
        "Name": "Hi-Potion",
        "Singular": "hi-potion"
      }
    },
    {
      "score": 0.5294118,
      "sheet": "Item",
      "row_id": 4603,
      "fields": {
        "Icon": {
          "id": 20669,
          "path": "ui/icon/020000/020669.tex",
          "path_hr1": "ui/icon/020000/020669_hr1.tex"
        },
        "Name": "Hi-Potion of Mind",
        "Singular": "hi-potion of mind"
      }
    }
  ],
  "pagination": {
    "next": "0563face-9061-4a8b-9842-1f4ce0be028c"
  },
  "total_results": 2
}
```

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | Always `true` on this output. |
| `query` | `string` | The query as you typed it (before `Name~"…"` is added). |
| `results` | `array` | Matching rows, best first. Empty when nothing matched. |
| `results[].score` | `number` | Relevance. `1` is an exact name match; higher values are possible with several clauses. |
| `results[].sheet` | `string` | Sheet the row comes from, e.g. `Item`, `Action`. |
| `results[].row_id` | `number` | Row ID inside that sheet (the game's item/action/quest ID). |
| `results[].fields` | `object` | Display columns returned by XIVAPI, usually `Name` (or `Singular`) and `Icon`. Can be `{}` (e.g. `Recipe`). |
| `results[].fields.Icon.path` | `string` | Game texture path (`.tex`), not a direct image URL. See below. |
| `pagination.next` | `string` | Cursor for the next page. **Only present** when XIVAPI has more rows than `limit`. |
| `total_results` | `number` | Number of rows in **this** response (`results.length`), not the total number of matches. |

#### Showing an icon

`Icon.path` points to a game texture. To get a PNG, pass it to the XIVAPI asset endpoint:

```
https://v2.xivapi.com/api/asset?path=ui/icon/020000/020602.tex&format=png
```

#### Getting the next page

The node does not take a cursor. To fetch the next page, call XIVAPI with an **HTTP Request** node:

```
GET https://v2.xivapi.com/api/search?cursor=<pagination.next>&limit=100
```

#### Getting the full row

`fields` only holds display columns. To read every column of a row (level, stats, etc.), call:

```
GET https://v2.xivapi.com/api/sheet/<sheet>/<row_id>
```

For example `https://v2.xivapi.com/api/sheet/Item/4551?fields=Name,LevelItem`.

### Output Schema (`error`)

```json
{
  "name": "Error",
  "message": "FFXIV search failed: FFXIV API error: 400 Bad Request - {\"code\":400,\"message\":\"invalid request: malformed search query: no queries could be resolved\"}"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

The example connects **Manual Trigger → Function → FFXIV API → Log**. The **Function** node returns `{ query: "Potion" }`. The **FFXIV API** node reads it through the expression `outputs.Function.success.query`, searches the `Item` sheet with `limit: 5`, and **Log** shows Potion, X-Potion, Hi-Potion, Max-Potion and Mega-Potion.

```fusion-workflow
src: example.workflow.json
title: Search FFXIV items by name from an upstream value
```

### Common Patterns

#### Pattern 1: Chat command lookup
1. A **Discord** or **Slack** trigger receives `!item Excalibur`.
2. A **Function** node strips the command and returns `{ query: "Excalibur" }`.
3. **FFXIV API** (`indexes: "Item"`, `limit: 1`, `query` as an Expression) finds the item.
4. A **Function** node builds the reply from `results[0].fields.Name`, `results[0].row_id` and the PNG icon URL.

#### Pattern 2: Name → ID for market or crafting tools
1. Run **FFXIV API** with `query: Name="<exact item name>"` and `indexes: "Item"` so only the exact item matches.
2. Use `results[0].row_id` as the item ID in the next request (for example an **HTTP Request** to a market-board API).

#### Pattern 3: Filtered gear search
Use an advanced query such as `+Name~"Ring" +LevelItem>=700` on `Item` to list high-level rings, then loop over `results`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### "Please fill out this field" on `Query`
- **Cause:** `query` is required; the builder will not start the node without it. The node does not fall back to the incoming data.
- **Solution:** Type a search term, or switch `Query` to **Expression** and pick an upstream value.

#### `Search query is required`
- **Cause:** `query` contains only spaces, or its Expression resolved to an empty value.
- **Solution:** Check that the upstream node really outputs the field you picked.

#### `FFXIV search failed: FFXIV API error: 400 Bad Request - … no queries could be resolved`
- **Cause:** None of the sheets in `indexes` can be searched with this query. Usually:
  - the sheet name is misspelled or lowercase (`item`, `NPC`, `Foo`);
  - a plain name is used on a sheet without a `Name` column (`Mount`, `Companion`, `ENpcResident`, `BNpcName`, `Title`, `InstanceContent`).
- **Solution:** Fix the sheet name (see [Indexes](#indexes-sheets)) or use the right column, e.g. `Singular~"chocobo"` on `Mount`.

#### `FFXIV search failed: FFXIV API error: 400 Bad Request - … Failed to deserialize query string …`
- **Cause:** The query contains `=`, `~`, `>` or `<` but is not valid XIVAPI syntax: plain text like `Fire > Ice`, or an unfinished clause like `Name=`.
- **Solution:** Remove those characters from plain text, or write a full clause such as `Name~"Fire > Ice"`.

#### A sheet is missing from the results
- **Cause:** There is a space after a comma in `indexes` (`Item, Action`), so the second sheet is skipped without an error.
- **Solution:** Write `Item,Action`.

#### `results` is empty
- **Cause:** No row matches. Plain text only searches the **English** `Name` column, and some words simply don't appear in names (for example no quest name contains `Bahamut`).
- **Solution:** Check spelling, add sheets to `indexes`, or search another language with `Name@ja~"…"`, `Name@de~"…"` or `Name@fr~"…"`.

#### Fewer rows than `limit`
- **Cause:** Fewer rows match, or `limit` is above 500 (XIVAPI caps each response at 500 rows).
- **Solution:** Keep `limit` at 500 or less and follow `pagination.next` with an **HTTP Request** node if you need more.

#### `FFXIV search failed: FFXIV API request failed due to a network or response read error`
- **Cause:** XIVAPI could not be reached.
- **Solution:** Check the server's internet access and retry later.

### Error Reference

| Error Message | Cause | Resolution |
|---------------|-------|------------|
| "Please fill out this field" (builder) | `Query` is empty | Fill in `Query` or use an Expression. |
| `Search query is required` | `Query` is only spaces or resolved to empty | Provide a non-empty value. |
| `… 400 Bad Request - … no queries could be resolved` | Invalid sheet name, or plain name on a sheet without `Name` | Fix `indexes` or use `Singular~"…"`. |
| `… 400 Bad Request - … Failed to deserialize query string …` | `=` `~` `>` `<` in plain text, or malformed clause | Clean the text or write a full clause. |
| `… 429 …` | XIVAPI rate limit reached | Slow down loops (add a delay between calls). |
| `… network or response read error` | XIVAPI unreachable | Check connectivity and retry. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) – Build the search term or reshape the results
- [HTTP Request](/docs/http-request) – Fetch the next page or a full row from XIVAPI
- [Log](/docs/log) – Inspect the search results
- [PokéAPI](/docs/poke-api) – Look up Pokémon game data
- [D&D 5e API](/docs/dn-d5e) – Look up Dungeons & Dragons 5th Edition reference data

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-01 | Documentation for `ffxiv` checked against XIVAPI v2: plain-text vs advanced queries, supported sheets, real output schema, icon/pagination/full-row tips, verified errors and example workflow. |

<!-- /SECTION: changelog -->
