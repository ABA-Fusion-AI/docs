---
node_id: "ensembl-lookup"
title: "Ensembl Lookup"
description: "Find Ensembl gene, transcript, and translation objects by Stable ID or gene symbol, with optional exon/transcript expansion."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - lookup
  - gene
  - transcript
related_nodes:
  - ensembl-sequence
  - ensembl-xref
  - ensembl-archive
  - log
---

<!-- SECTION: overview -->
# Ensembl Lookup

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query the **Ensembl Lookup** REST endpoints without an API key to retrieve genomic coordinates, biotype, description, and optional nested transcripts, exons, translations, UTRs, and phenotypes by Ensembl Stable ID or gene symbol (single or batch).

### Use Cases

- **Gene Symbol Resolution:** Convert common gene symbols (`BRCA2`, `TP53`) into canonical Ensembl Stable IDs (`ENSG...`) and genomic coordinates
- **Transcript & Exon Structure:** Set `expand: true` to fetch all transcripts, exons, and protein translations for a gene
- **Batch Gene Annotation:** Look up multiple IDs (`lookupByIds`) or symbols (`lookupBySymbols`) in a single API request

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `lookupById` | Look up a single gene, transcript, or translation by Stable ID | `id` |
| `lookupByIds` | Batch look up multiple Ensembl Stable IDs | `lookupIds` |
| `lookupBySymbol` | Look up a gene by symbol and species | `species`, `symbol` |
| `lookupBySymbols` | Batch look up multiple gene symbols in a species | `species`, `lookupSymbols` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `lookupById` | Lookup operation (`lookupById`, `lookupByIds`, `lookupBySymbol`, `lookupBySymbols`). |
| `id` | `string` | When `operation = lookupById` | — | Ensembl Stable ID (e.g., `ENSG00000157764`). |
| `lookupIds` | `string` | When `operation = lookupByIds` | — | JSON array or comma-separated list of Stable IDs (e.g., `["ENSG00000157764", "ENSG00000248378"]` or `ENSG00000157764, ENSG00000248378`). |
| `symbol` | `string` | When `operation = lookupBySymbol` | — | Gene symbol (e.g., `BRCA2`). |
| `lookupSymbols` | `string` | When `operation = lookupBySymbols` | — | JSON array or comma-separated list of symbols (e.g., `["BRCA2", "BRAF"]` or `BRCA2, BRAF`). |
| `species` | `string` | When using `symbol` / `lookupSymbols` | — | Species name/alias (e.g., `homo_sapiens`). |
| `expand` | `boolean` | ❌ No | — | Expand response to include connected transcripts, translations, and exons. |
| `formatParam` | `enum` | ❌ No | — | Response layout (`full` or `condensed`). |
| `phenotypes` | `boolean` | ❌ No | — | Include phenotype associations (genes only, `lookupById`). |
| `utr` | `boolean` | ❌ No | — | Include 5' and 3' UTR features when `expand` is `true` (`lookupById`). |
| `dbType` | `string` | ❌ No | — | Database type other than `core`. |
| `externalDb` | `string` | ❌ No | — | Filter by external database. |
| `objectType` | `string` | ❌ No | — | Filter by feature type (e.g., `gene`, `transcript`). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`lookupBySymbol`)

```json
{
  "operation": "lookupBySymbol",
  "species": "homo_sapiens",
  "symbol": "BRCA2",
  "expand": false
}
```

### Example Output (`lookupBySymbol`)

```json
{
  "id": "ENSG00000139618",
  "display_name": "BRCA2",
  "biotype": "protein_coding",
  "seq_region_name": "13",
  "start": 32315086,
  "end": 32400268,
  "strand": 1,
  "species": "homo_sapiens",
  "assembly_name": "GRCh38"
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Look up Ensembl gene metadata by ID or symbol
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Lookup** resolves the Stable ID or gene symbol to full Ensembl object metadata.
3. **Log** displays the gene coordinates, biotype, and IDs.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `400 Bad Request` / `ID not found` | Retired or misspelled Stable ID | Check the ID status with **Ensembl Archive** (`archiveById`). |
| `lookupBySymbol` returns empty or wrong species | Missing `species` parameter | Always set `species` (e.g., `homo_sapiens`) when using `lookupBySymbol` or `lookupBySymbols`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Archive](/docs/ensembl-archive) – Check if a Stable ID is retired or replaced
- [Ensembl Sequence](/docs/ensembl-sequence) – Fetch sequences for resolved Stable IDs
- [Ensembl Cross References](/docs/ensembl-xref) – Map Ensembl IDs to HGNC, RefSeq, or UniProt
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Lookup node |

<!-- /SECTION: changelog -->
