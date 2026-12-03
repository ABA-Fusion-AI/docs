---
node_id: "ensembl-xref"
title: "Ensembl Cross References"
description: "Look up external database cross-references (HGNC, RefSeq, UniProt, EntrezGene, MIM) for Ensembl Stable IDs, gene symbols, or names."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - xref
  - uniprot
  - hgnc
  - refseq
related_nodes:
  - ensembl-lookup
  - ensembl-archive
  - ensembl-info
  - log
---

<!-- SECTION: overview -->
# Ensembl Cross References

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query **Ensembl Cross References (`xrefs`)** REST endpoints without an API key to map Ensembl Stable IDs (`xrefById`), gene symbols (`xrefBySymbol`), or display names (`xrefByName`) to external biological databases such as **HGNC**, **UniProt/SwissProt**, **RefSeq**, **NCBI EntrezGene**, and **OMIM**.

### Use Cases

- **ID Translation:** Map an Ensembl gene/protein ID (`ENSG...` / `ENSP...`) to its **UniProt** accession or **Entrez Gene ID** (`xrefById`)
- **Symbol-to-External-DB Mapping:** Retrieve all external database records matching a gene symbol like `BRCA2` (`xrefBySymbol`)
- **Filtered Cross-Reference Lookup:** Set `externalDb` (e.g., `HGNC`, `Uniprot/SWISSPROT`) to return only the target database

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `xrefById` | Fetch external references linked to an Ensembl Stable ID | `id` |
| `xrefBySymbol` | Fetch external references for a gene symbol in a species | `species`, `symbol` |
| `xrefByName` | Fetch external references matching a display name in a species | `species`, `name` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `xrefById` | Cross-reference operation (`xrefById`, `xrefBySymbol`, `xrefByName`). |
| `id` | `string` | When `operation = xrefById` | — | Ensembl Stable ID (e.g., `ENSG00000157764`). |
| `symbol` | `string` | When `operation = xrefBySymbol` | — | Gene symbol or display name (e.g., `BRCA2`). |
| `name` | `string` | When `operation = xrefByName` | — | External name or display label (e.g., `BRCA2`). |
| `species` | `string` | For `xrefBySymbol`, `xrefByName` | — | Species name/alias (e.g., `homo_sapiens`). |
| `allLevels` | `boolean` | ❌ No | — | Include external references from child transcripts/translations (`xrefById`). |
| `dbType` | `string` | ❌ No | — | Restrict to a database other than `core`. |
| `externalDb` | `string` | ❌ No | — | Filter by external database name (e.g., `HGNC`, `EntrezGene`, `Uniprot/SWISSPROT`). |
| `objectType` | `string` | ❌ No | — | Filter by Ensembl object type (`gene`, `transcript`, `translation`). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`xrefById`)

```json
{
  "operation": "xrefById",
  "id": "ENSG00000157764",
  "externalDb": "HGNC",
  "allLevels": false
}
```

### Example Output (`xrefById`)

```json
[
  {
    "dbname": "HGNC",
    "primary_id": "HGNC:1097",
    "display_id": "BRAF",
    "description": "B-Raf proto-oncogene, serine/threonine kinase",
    "info_type": "DIRECT"
  }
]
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Map Ensembl IDs to HGNC, UniProt, and RefSeq cross-references
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Cross References** queries `/xrefs/*` for external database identifiers.
3. **Log** outputs the matched `dbname`, `primary_id`, and `display_id` entries.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Empty array `[]` with `externalDb` filter | Exact `externalDb` casing/name mismatch | Run **Ensembl Information** (`infoExternalDbs`) to list exact external DB names (e.g., `Uniprot/SWISSPROT`, `HGNC`, `RefSeq_mRNA`). |
| Missing UniProt links on a Gene ID | UniProt links are attached at the `translation` level | Set `allLevels: true` on `xrefById` to include transcript and protein cross-references. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Lookup](/docs/ensembl-lookup) – Look up gene, transcript, and translation Stable IDs
- [Ensembl Information](/docs/ensembl-info) – List valid `externalDb` names via `infoExternalDbs`
- [Ensembl Archive](/docs/ensembl-archive) – Verify whether a Stable ID is current
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Cross References node |

<!-- /SECTION: changelog -->
