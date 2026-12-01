---
node_id: "mrds"
title: "Mineral Resources Data System (MRDS)"
description: "Search and get details about mineral resources from USGS MRDS database."
category: "Web Search & Information"
subcategory: "Environment"
version: "1.0.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - mrds
  - usgs
  - minerals
  - geology
  - mining
  - geospatial
  - resources
related_nodes:
  - usgs-earthquakes
  - usgs-realtime
  - global-solar-atlas
  - geospatial-utils
  - function
  - manual-trigger
---

<!-- SECTION: header -->
# Mineral Resources Data System (MRDS)

> **Category:** Web Search & Information&nbsp;&nbsp;|&nbsp;&nbsp;**Subcategory:** Environment&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query the U.S. Geological Survey (USGS) Mineral Resources Data System (MRDS) to search mineral deposits by commodity or site name and retrieve full geological, production, and coordinate records without requiring an API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Mineral Resources Data System (MRDS)** node connects Fusion workflows directly to public USGS MRDS endpoints (`https://mrdata.usgs.gov/services/wfs/mrds` and `https://mrdata.usgs.gov/mrds/show-mrds.php`).

It supports two core workflows:
- **Search (`search`):** Builds an OGC WFS `GetFeature` query to find mineral deposits by mineral name (automatically mapped to USGS commodity codes such as `gold` → `AU` and `copper` → `CU`), short commodity code, site/deposit name, and/or FIPS country/state code.
- **Record Details (`get_details`):** Fetches the complete GeoJSON `Feature` record for any deposit by numeric ID or `mrdata.usgs.gov` URL, including rock types, ore/gangue materials, production history, coordinates, and bibliographic references.

### Key Features

- **Automatic Mineral-to-Code Mapping:** Recognizes common mineral names (e.g., `gold` → `AU`, `copper` → `CU`, `lithium` → `LI`, `rare earth` → `REE`, `bauxite` → `AL`, `uranium` → `U`) and matches both `site_name` and `code_list`.
- **FIPS Region Filtering:** Filter deposits by two-letter FIPS country code (e.g., `US`, `CI`) or prefixed regional code (e.g., `fUS02`), including country-only searches when `q` is omitted.
- **Safe OGC Filter Escaping:** Escapes XML entities (`&`, `<`, `>`, `"`, `'`) and OGC wildcard characters (`!`, `*`, `.`) in search queries automatically.
- **Flexible Record Lookup:** Accepts numeric deposit IDs (`10058048`) as well as `https://mrdata.usgs.gov/mrds/show-mrds.php?dep_id=...` and `https://mrdata.usgs.gov/mrds/record/...` URLs.
- **Dynamic Input Resolution:** Reads missing `q`, `c`, `limit`, or `id` values from incoming workflow payloads (such as `dep_id` from an upstream **Function** or search node).
- **Zero Authentication Required:** Queries public USGS endpoints with a 15-second timeout per request.

### Use Cases

- **Critical Minerals & Exploration Research:** Locate known `lithium`, `copper`, `gold`, or `rare earth` sites within a target region and extract geographic coordinates.
- **Two-Stage Discovery → Enrichment Pipelines:** Search deposits with `operation: "search"` and pipe each `dep_id` into `operation: "get_details"` to retrieve full orebody, rock, and production history.
- **GIS & Mapping Integration:** Convert returned `coordinates` (`longitude`, `latitude`) or GeoJSON `geometry` into maps or spatial reports.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Operations

The `operation` parameter defaults to `search`.

| Operation | Purpose | Relevant Parameters |
|-----------|---------|---------------------|
| `search` | Search mineral deposits via USGS WFS by mineral, site name, and/or FIPS code | `q`, `c`, `limit` |
| `get_details` | Retrieve comprehensive GeoJSON details for a specific MRDS deposit | `id` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ❌ No | `search` | Operation to execute: `search` or `get_details`. |
| `q` | `string` | Conditional | — | Mineral name (e.g., `gold`, `copper`, `lithium`), short commodity code (e.g., `AU`, `REE`), or deposit/site name (e.g., `Estaca`, `Buckhorn`). Required for `search` unless `c` is provided. |
| `c` | `string` | Conditional | — | FIPS country code (e.g., `US`, `CI`) or prefixed code (e.g., `fUS02`). Case-insensitive; trimmed and uppercased automatically. Country names and ISO-to-FIPS conversion are not supported. |
| `limit` | `number` | ❌ No | `10` | Maximum number of search results to return (integer from `1` to `100`). Used by `search`. |
| `id` | `string` | Conditional | — | Numeric MRDS record ID (e.g., `10058048`) or `mrdata.usgs.gov` record URL (`/mrds/show-mrds.php?dep_id=...` or `/mrds/record/...`). Required for `get_details`. |

### Search Matching Behavior

- **Known Mineral Names (`COMMODITY_MAP`):** Lowercased queries matching built-in minerals (such as `gold`, `silver`, `copper`, `iron`, `lead`, `zinc`, `uranium`, `lithium`, `nickel`, `cobalt`, `platinum`, `molybdenum`, `tungsten`, `tin`, `manganese`, `chromium`, `aluminum`/`bauxite`, `gypsum`, `rare earth`/`ree`, `titanium`, `phosphate`, `mercury`, `diamond`, `graphite`, `potash`, and more) search both `site_name` and `code_list` using the mapped code, and report `matched_commodity_code`.
- **Short Codes (`<= 4` characters):** Queries of 4 characters or fewer not in `COMMODITY_MAP` (e.g., `AU`, `REE`) search both `site_name` and uppercased `code_list`.
- **General Site/Deposit Names (`> 4` characters):** Longer queries not in `COMMODITY_MAP` (e.g., `Estaca`) search `site_name`.
- **Country-Only Filter:** When `q` is empty and `c` is provided, the node queries by `fips_code` prefix directly and verifies every returned record matches the normalized FIPS prefix.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string \| number \| object` | Optional incoming workflow data used when static parameters are omitted. |

#### Dynamic Input Mapping

- **For `search` (when `q` is unset):**
  - If `input` is a `string`, it is used as `q`.
  - If `input` is an `object`, the node reads:
    - Query (`q`): `input.q` → `input.query` → `input.commodity` → `input.name` → `input.search`
    - Country (`c`, when unset): `input.c` → `input.country`
    - Limit (`limit`, when `input.limit` is defined): `Number(input.limit)`
- **For `get_details` (when `id` is unset):**
  - If `input` is a `string` or `number`, it is used as `id`.
  - If `input` is an `object`, the node reads `input.id` → `input.dep_id` → `input.record_id` → `input.recordId`.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Emitted with normalized `search` results or full GeoJSON `Feature` details for `get_details`. |
| `error` | Runtime error | Emitted on parameter validation errors, invalid FIPS codes, non-USGS URLs, or USGS API/network failures. |

### Output Examples (`success`)

#### 1. `search` (`q: "gold"`, `c: "US"`, `limit: 3`)

```json
{
  "success": true,
  "operation": "search",
  "query": "gold",
  "matched_commodity_code": "AU",
  "country": "US",
  "total_results": 3,
  "results": [
    {
      "id": "10000408",
      "dep_id": "10000408",
      "name": "Tidewater",
      "site_name": "Tidewater",
      "development_status": "Prospect",
      "commodities": [
        "AU"
      ],
      "fips_code": "fUS02",
      "huc_code": null,
      "quad_code": "q60153C2",
      "url": "https://mrdata.usgs.gov/mrds/show-mrds.php?dep_id=10000408",
      "coordinates": {
        "longitude": -150.48253,
        "latitude": 59.50949
      }
    }
  ],
  "note": "Use the 'id' (or 'dep_id') field from any result with operation 'get_details' to retrieve comprehensive geological details."
}
```

#### 2. `get_details` (`id: "10058048"`)

```json
{
  "success": true,
  "operation": "get_details",
  "id": "10058048",
  "details": {
    "id": "https://mrdata.usgs.gov/mrds/record/10058048",
    "type": "Feature",
    "geometry": {
      "type": "Point",
      "coordinates": [
        -70.30232,
        -26.38777
      ]
    },
    "properties": {
      "grade": "C",
      "deposits": {
        "dep_id": "10058048",
        "rec_tp": "Site",
        "dev_st": "Past Producer",
        "dep_tp": "Vein"
      },
      "name": {
        "name": "Estaca",
        "status": "Current"
      },
      "location": {
        "region": "SA",
        "country": "Chile"
      },
      "commodity": [
        {
          "commod": "Copper",
          "code": "CU",
          "import": "Primary"
        },
        {
          "commod": "Gold",
          "code": "AU",
          "import": "Secondary"
        }
      ]
    }
  },
  "note": "Returns comprehensive geological, material, commodity, and production data for the mineral deposit."
}
```

> **Note:** When no deposits match a `search` query, the node returns `"total_results": 0` and `"results": []` without throwing an error.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

The example workflow connects **Manual Trigger → Function → Mineral Resources Data System (MRDS) → Log**. The **Function** node outputs `{ dep_id: "10058048" }`, which **MRDS** resolves dynamically in `get_details` mode to retrieve and log full geological details for the Estaca deposit.

```fusion-workflow
src: example.workflow.json
title: Dynamically look up MRDS mineral deposit details
```

### Common Implementation Patterns

#### Pattern 1: Search & Enrich Deposit Pipeline
1. Run **MRDS** with `operation: "search"`, `q: "gold"`, `c: "US"`, `limit: 5`.
2. Iterate over `results` with a **Loop** node.
3. Pass each item into a second **MRDS** node configured with `operation: "get_details"` (leaving `id` empty so `dep_id` is read automatically from `input`).

#### Pattern 2: Regional Exploration Inventory
1. Set `operation: "search"`, leave `q` empty, and set `c` to a FIPS region code such as `fUS02` (Alaska) or `CI` (Chile).
2. Extract `site_name`, `commodities`, `development_status`, and `coordinates` for mapping or reporting.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `MRDS operation failed: Country must be a two-letter FIPS code (US) or a prefixed FIPS code (fUS02)`
- **Cause:** An ISO 3-letter code (`USA`), full country name (`United States`), or invalid characters were entered in `c`.
- **Solution:** Provide a valid 2-letter FIPS code (`US`, `CI`, `FR`) or prefixed FIPS code (`fUS02`). Note that FIPS codes differ from ISO codes for some countries.

#### `MRDS operation failed: Record URL must belong to mrdata.usgs.gov`
- **Cause:** A URL pointing to an external domain was passed to `id` in `get_details`.
- **Solution:** Supply a numeric MRDS ID (`10058048`) or a valid `https://mrdata.usgs.gov/mrds/...` record URL.

#### `MRDS operation failed: USGS MRDS API error [400]`
- **Cause:** The requested numeric MRDS `id` does not exist in USGS MRDS (the USGS endpoint responds with HTTP `400` and an empty body for unknown IDs).
- **Solution:** Verify the `dep_id` using `operation: "search"` first.

#### `Check these settings: Limit: Number must be less than or equal to 100`
- **Cause:** `limit` was set outside the allowed `1`–`100` range.
- **Solution:** Set `limit` to an integer between `1` and `100`.

### Error Reference

| Error Message | Cause | Resolution |
|---------------|-------|------------|
| `MRDS operation failed: Search query (q) is required for search operation` | Both `q` and `c` are empty in `search` | Provide `q`, `c`, or both. |
| `MRDS operation failed: Country must be a two-letter FIPS code (US) or a prefixed FIPS code (fUS02)` | Invalid `c` format | Use a 2-letter FIPS code or `fXX...` code. |
| `MRDS operation failed: ID is required for get_details operation` | Missing `id` in `get_details` | Provide a numeric ID, MRDS URL, or upstream `dep_id`. |
| `MRDS operation failed: ID must be a numeric MRDS record ID or an MRDS record URL` | Non-numeric string or unsupported URL path | Pass digits only or a `mrdata.usgs.gov` record URL. |
| `MRDS operation failed: Record URL must belong to mrdata.usgs.gov` | External URL passed to `id` | Only use URLs hosted on `mrdata.usgs.gov`. |
| `MRDS operation failed: USGS MRDS API error [400]` | Unknown `dep_id` on USGS server | Look up valid IDs via `search`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [USGS Earthquakes](/docs/usgs-earthquakes) – Query historical and recent USGS earthquake events
- [USGS Realtime](/docs/usgs-realtime) – Retrieve real-time USGS seismic feeds
- [Global Solar Atlas](/docs/global-solar-atlas) – Fetch solar irradiance and geospatial resource data
- [Geospatial Utils](/docs/geospatial-utils) – Transform coordinates and spatial geometries
- [Function](/docs/function) – Construct dynamic MRDS inputs or filter deposit results

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-01 | Initial documentation for `mrds` covering `search` (commodity mapping, FIPS codes, OGC escaping), `get_details`, dynamic input resolution, verified outputs, and example workflow. |

<!-- /SECTION: changelog -->
