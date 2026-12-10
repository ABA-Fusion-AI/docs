---
node_id: "ncbi-toolkit"
title: "NCBI Toolkit"
description: "Search and retrieve records from any of 23 NCBI Entrez databases with a single configurable node."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-10"
author: "Fusion Team"
tags:
  - ncbi
  - entrez
  - toolkit
  - search
  - bioinformatics
  - life-sciences
  - genomics
  - literature
related_nodes:
  - ncbi-protein
  - ncbi-taxonomy
  - ncbi-clinvar
  - ncbi-sra
  - ncbi-assembly
  - log
---

<!-- SECTION: header -->
# NCBI Toolkit

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Query any of 23 NCBI Entrez databases from one node. Instead of adding a separate node per database, pick the database with a parameter — useful when the database itself is decided at design time or varies between workflows.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **NCBI Toolkit** node calls the NCBI E-utilities API:

```text
https://eutils.ncbi.nlm.nih.gov/entrez/eutils
```

It behaves exactly like the dedicated NCBI nodes (NCBI Protein, NCBI Taxonomy and so on) and returns the same normalized record shape. The difference is that the database is a dropdown rather than being fixed by the node.

A **search** runs two requests: `esearch.fcgi` to find matching IDs, then `esummary.fcgi` to fetch their summaries. A **getById** runs only the summary request.

### Key Features

- **23 databases in one node:** Switch database without swapping nodes
- **Two operations:** `search` with pagination, or `getById` for a single record
- **Normalized results:** The same fields (`title`, `authors`, `year`, `url`, …) whatever the database
- **Full record preserved:** NCBI's complete summary stays available under `metadata`
- **Built-in rate limiting:** Requests are spaced automatically to respect NCBI's limits
- **Automatic retry:** A rate-limit response is retried up to 3 times with growing delays
- **Direct links:** Each result carries a ready-made URL to the record on the NCBI website

### Use Cases

- Search literature, genes and proteins from one reusable node
- Build a research tool where the database is a configuration choice
- Look up a record by UID when you already have the identifier
- Enrich a dataset with NCBI metadata across several databases
- Prototype a query before committing to a dedicated database node

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `database` | `enum` | ❌ No | `gene` | Which Entrez database to query (see the list below) |
| `operation` | `enum` | ❌ No | `getById` | `search` to find records, or `getById` to fetch one |
| `query` | `string` | Conditional | — | Search term or Entrez expression. Used when `operation` is `search` |
| `page` | `number` | ❌ No | `1` | Result page, starting at 1. Used with `search` |
| `pageSize` | `number` | ❌ No | `20` | Results per page. Used with `search` |
| `id` | `string` | Conditional | — | The record's UID. Used when `operation` is `getById` |
| `apiKey` | `string` | ❌ No | `""` | NCBI API key. Raises the rate limit from 3 to 10 requests per second |

> The default operation is **`getById`**, not `search`. Switch it explicitly when you want to search.

### Available Databases

| Value | Database | Value | Database |
|-------|----------|-------|----------|
| `gene` | Gene | `mesh` | MeSH terms |
| `pubmed` | PubMed literature | `nlmcatalog` | NLM Catalog |
| `protein` | Protein sequences | `pccompound` | PubChem Compound |
| `nuccore` | Nucleotide sequences | `pcsubstance` | PubChem Substance |
| `sra` | Sequence Read Archive | `pcassay` | PubChem BioAssay |
| `assembly` | Genome assemblies | `structure` | Molecular structures |
| `bioproject` | BioProject | `books` | NCBI Bookshelf |
| `biosample` | BioSample | `omim` | OMIM |
| `taxonomy` | Taxonomy | `gap` | dbGaP |
| `clinvar` | ClinVar variants | `gds` | GEO DataSets |
| `dbvar` | dbVar | `geoprofiles` | GEO Profiles |
| `medgen` | MedGen | | |

> Some databases that have their own dedicated node — CDD, GTR, IPG, Protein Family Models, Protein Clusters, dbSNP, Genome and BioCollections — are **not** in this list. Use the dedicated node for those.

### Search Queries

`query` accepts plain text or full Entrez syntax, including field tags and boolean operators:

```text
BRCA1[Gene] AND Homo sapiens[Organism]
kinase[Title] AND 2024:2026[PDAT]
P38398[Accession]
```

### Rate Limits and API Key

The node spaces its own requests to stay within NCBI's published limits:

| With an API key | Minimum gap between requests | Effective rate |
|-----------------|------------------------------|----------------|
| No | 334 ms | 3 requests/second |
| Yes | 100 ms | 10 requests/second |

If NCBI still answers with a rate-limit error, the node retries up to **3 times**, waiting 1 s, then 2 s, then 4 s. Only rate-limit errors are retried; every other error fails immediately.

> A `search` costs **two** requests, so it consumes the rate budget twice as fast as a `getById`.

Get a free API key from your [NCBI account settings](https://www.ncbi.nlm.nih.gov/account/). Store it in Fusion's secret system and reference it:

```json
{
  "apiKey": "{{secrets.ncbiApiKey}}"
}
```

> ⚠️ Never save a real API key inside a workflow file. Exported workflow JSON is often committed to Git, where the key becomes readable by anyone with repository access.

### Example Configuration

```json
{
  "database": "pubmed",
  "operation": "search",
  "query": "CRISPR[Title] AND 2025:2026[PDAT]",
  "page": 1,
  "pageSize": 20,
  "apiKey": "{{secrets.ncbiApiKey}}"
}
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string \| object` | Optional. Supplies the query or the ID when the matching parameter is empty |

The incoming data is used **only** for `query` or `id`, never for the database, the operation or the API key:

- **`search`:** when `query` is empty, the incoming data is used as the search term.
- **`getById`:** when `id` is empty, a string input is used directly, or the `id` property of an object input.

> For `search`, an object input that isn't a plain string is converted with `String(...)`, which produces the literal text `[object Object]` and returns no results. Pass a string, or set `query` with an expression.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | A page of search results, or a single record |
| `error` | `Error` | Missing query or ID, an NCBI API error, a rate limit after retries, or a network failure |

### Search Output

| Field | Type | Description |
|-------|------|-------------|
| `results` | `array` | The records on this page (see below). Empty when nothing matched |
| `total` | `number` | Total number of matching records in the database |
| `page` | `number` | The page returned |
| `pageSize` | `number` | Records per page |
| `totalPages` | `number` | Total pages available |

### Record Fields

A `getById` returns one of these objects directly. A `search` returns an array of them in `results`.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | The record's UID |
| `title` | `string` | Title, name or caption. `"No title"` when the database has none |
| `authors` | `array` | Authors, where the database provides them. Otherwise empty |
| `abstract` | `string` | Abstract or summary. Empty when absent |
| `journal` | `string` | Source or journal. Empty when absent |
| `year` | `string` | Publication year |
| `url` | `string` | Link to the record on the NCBI or PubChem website |
| `publicationDate` | `string` | Full publication date |
| `metadata` | `object` | The chosen `database`, plus every field NCBI returned |

> These fields are a common shape mapped over very different databases, so some will be empty depending on the database. The complete original record is always in `metadata`.

### Sample Output

```json
{
  "results": [
    {
      "id": "40412345",
      "title": "CRISPR-based genome editing in clinical practice",
      "authors": [{ "name": "Dupont A", "authtype": "Author" }],
      "abstract": "",
      "journal": "Nature Biotechnology",
      "year": "2026",
      "url": "https://www.ncbi.nlm.nih.gov/pubmed/40412345",
      "publicationDate": "2026 Mar 15",
      "metadata": {
        "database": "pubmed",
        "uid": "40412345",
        "pubdate": "2026 Mar 15",
        "source": "Nature Biotechnology"
      }
    }
  ],
  "total": 1432,
  "page": 1,
  "pageSize": 20,
  "totalPages": 72
}
```

> The values above are illustrative. Connect a **Log** node to see the real shape for your chosen database.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search PubMed

```json
{
  "database": "pubmed",
  "operation": "search",
  "query": "CRISPR[Title] AND 2025:2026[PDAT]",
  "page": 1,
  "pageSize": 20
}
```

---

### Example: Look Up a Gene by UID

```json
{
  "database": "gene",
  "operation": "getById",
  "id": "672"
}
```

Returns the record for BRCA1, with its NCBI link in `url`.

---

### Example: Search Taxonomy from the Previous Node

Leave `query` empty and the node uses the incoming string.

**Input:** `"Escherichia coli"`

```json
{
  "database": "taxonomy",
  "operation": "search"
}
```

---

### Example: Paginate Through Results

Fetch the third page of 50 results at a time.

```json
{
  "database": "protein",
  "operation": "search",
  "query": "kinase[Title] AND Homo sapiens[Organism]",
  "page": 3,
  "pageSize": 50,
  "apiKey": "{{secrets.ncbiApiKey}}"
}
```

---

### Example: Keep Only the Titles and Links

Add a **Function** node after this one:

```javascript
input.results.map(r => ({ title: r.title, url: r.url }))
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Query an NCBI Entrez database with the Toolkit node
```

### Common Patterns

- **Literature watch:** Cron → NCBI Toolkit (`pubmed`, `search`) → Function (format) → Email / Slack
- **Identifier lookup:** Webhook (a UID) → NCBI Toolkit (`getById`) → Log
- **Cross-database enrichment:** NCBI Toolkit (`gene`) → Function (extract an accession) → NCBI Toolkit (`protein`)
- **Paged collection:** Loop over pages → NCBI Toolkit (`search`) → Database
- **Error routing:** NCBI Toolkit `error` output → Notification

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Every failure is reported in the form `NCBI <database> <operation> failed: <reason>`, so the message names the database and operation that failed.

### Common Issues

#### `Search query is required`

**Cause:** `operation` is `search`, `query` is empty, and nothing usable arrived from the previous node.

**Solution:** Set `query`, or connect a node that sends the search term as a string.

#### `ID is required for getById operation`

**Cause:** `operation` is `getById`, `id` is empty, and the incoming data is neither a string nor an object with an `id` property.

**Solution:** Set `id`, or send the UID as a string or as `{ "id": "672" }`.

#### A search returns nothing although the term looks right

**Cause:** Either the Entrez syntax doesn't match anything, or an object input was converted to the text `[object Object]`.

**Solution:** Test the query on the [NCBI website](https://www.ncbi.nlm.nih.gov/search/) first. If the term comes from a previous node, make sure it arrives as a string, for example with the expression `{{input.term}}`.

#### `ESummary: no document summary returned for ID <id>`

**Cause:** The UID doesn't exist in the selected database. UIDs are specific to each database, so a gene UID won't resolve in `protein`.

**Solution:** Check that `database` matches where the identifier comes from.

#### `ESearch: missing or invalid idlist/count in NCBI response`

**Cause:** NCBI returned a response the node couldn't read, usually during a service incident.

**Solution:** Retry later and check [NCBI service status](https://www.ncbi.nlm.nih.gov/).

#### `NCBI rate limit exceeded (429). Maximum retries (3) reached.`

**Cause:** Too many requests, even after the node's three automatic retries.

**Solution:** Add an API key to triple your allowance, lower the workflow's frequency, or add a delay between runs. Remember a `search` costs two requests.

#### The workflow feels slow

**Cause:** This is the built-in rate limiting, not a fault. Without an API key the node waits at least 334 ms between requests.

**Solution:** Add an API key to cut the gap to 100 ms. Fetching a larger `pageSize` in one request also beats many small requests.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Search query is required` | No search term | Set `query` or send a string |
| `ID is required for getById operation` | No identifier | Set `id` or send a string / `{ id }` |
| `NCBI request failed with status <code>` | An HTTP error from NCBI | Check the code: `400` usually means a malformed query |
| `ESearch: ...` / `ESummary: ...` | NCBI reported an error in its response | Check the database and the identifier |
| `NCBI returned invalid JSON` | An unreadable response | Retry. NCBI may be unavailable |
| `NCBI rate limit exceeded (429)` | Too many requests | Add an API key or slow down |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [NCBI Protein](/docs/ncbi-protein) - Dedicated node for protein records
- [NCBI Taxonomy](/docs/ncbi-taxonomy) - Dedicated node for taxonomy records
- [NCBI ClinVar](/docs/ncbi-clinvar) - Dedicated node for clinical variants
- [NCBI SRA](/docs/ncbi-sra) - Dedicated node for the Sequence Read Archive
- [NCBI E-utilities documentation](https://www.ncbi.nlm.nih.gov/books/NBK25501/) - Full Entrez query syntax

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-10 | Initial release |

<!-- /SECTION: changelog -->
