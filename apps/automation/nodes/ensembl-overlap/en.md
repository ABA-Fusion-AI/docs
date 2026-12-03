---
node_id: "ensembl-overlap"
title: "Ensembl Overlap"
description: "Find genes, transcripts, variants, regulatory elements, and protein domains overlapping a genomic region, Stable ID, or translation."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - overlap
  - region
  - annotation
related_nodes:
  - ensembl-lookup
  - ensembl-regulation
  - ensembl-mapping
  - log
---

<!-- SECTION: overview -->
# Ensembl Overlap

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query **Ensembl Overlap** REST endpoints without an API key to retrieve genomic features (`gene`, `transcript`, `exon`, `variation`, `regulatory`, `motif`, etc.) that overlap a Stable ID (`overlapById`), a chromosomal region (`overlapByRegion`), or a protein translation (`overlapByTranslation`).

### Use Cases

- **Regional Feature Discovery:** Find all genes, transcripts, or variants inside a genomic interval (`overlapByRegion`)
- **Neighborhood Annotation:** Discover nearby overlapping genes or variants around a known Ensembl gene/transcript ID (`overlapById`)
- **Protein Domain Mapping:** Retrieve Pfam/InterPro domains and exon boundaries overlapping a protein translation ID (`overlapByTranslation`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `overlapById` | Find features overlapping an Ensembl Stable ID | `id`, `featureParam` |
| `overlapByRegion` | Find features overlapping a genomic coordinate region | `species`, `region`, `featureParam` |
| `overlapByTranslation` | Find protein domains/features overlapping a translation ID | `id` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `overlapById` | Overlap operation (`overlapById`, `overlapByRegion`, `overlapByTranslation`). |
| `id` | `string` | For `overlapById`, `overlapByTranslation` | — | Ensembl feature or translation Stable ID (e.g., `ENSG00000157764`, `ENSP00000288602`). |
| `species` | `string` | When `operation = overlapByRegion` | — | Species name/alias (e.g., `homo_sapiens`). |
| `region` | `string` | When `operation = overlapByRegion` | — | Genomic region (e.g., `X:1000000..1000100:1`). |
| `featureParam` | `string` | For `overlapById`, `overlapByRegion` | — | Comma-separated feature types to retrieve (e.g., `gene`, `transcript`, `exon`, `variation`, `regulatory`). |
| `biotype` | `string` | ❌ No | — | Filter by gene/transcript biotype (e.g., `protein_coding`). |
| `logicName` | `string` | ❌ No | — | Filter by analysis logic name. |
| `miscSet` | `string` | ❌ No | — | Miscellaneous set grouping feature entries. |
| `soTerm` | `string` | ❌ No | — | Sequence Ontology term to narrow down variants (e.g., `missense_variant`). |
| `speciesSet` | `string` | ❌ No | — | Species set for constrained elements. |
| `variantSet` | `string` | ❌ No | — | Short name of variant set. |
| `trimDownstream` | `boolean` | ❌ No | — | Exclude features overlapping the downstream boundary (`overlapByRegion`). |
| `trimUpstream` | `boolean` | ❌ No | — | Exclude features overlapping the upstream boundary (`overlapByRegion`). |
| `type` | `string` | ❌ No | — | Domain/consequence filter for `overlapByTranslation` (e.g., `Pfam`, `protein_feature`). |
| `dbType` | `string` | ❌ No | — | Database type other than `core`. |
| `objectType` | `string` | ❌ No | — | Filter by object type. |
| `contentType` | `string` | ❌ No | — | Optional response `Content-Type`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`overlapByRegion`)

```json
{
  "operation": "overlapByRegion",
  "species": "homo_sapiens",
  "region": "7:140424943..140624564",
  "featureParam": "gene"
}
```

### Example Output (`overlapByRegion`)

```json
[
  {
    "id": "ENSG00000157764",
    "external_name": "BRAF",
    "feature_type": "gene",
    "biotype": "protein_coding",
    "seq_region_name": "7",
    "start": 140719327,
    "end": 140924929,
    "strand": -1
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
title: Find overlapping genomic features in Ensembl
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Overlap** queries `/overlap/*` for matching features.
3. **Log** prints the list of overlapping genes, variants, or protein domains.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `feature` parameter required error | `featureParam` left empty on `overlapById` or `overlapByRegion` | Provide one or more comma-separated feature types such as `gene`, `transcript`, or `variation`. |
| `Maximum region size exceeded` | Region larger than Ensembl's 5 Mb limit | Split large regions into smaller intervals (under 5,000,000 bp). |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Lookup](/docs/ensembl-lookup) – Resolve gene symbols to coordinates and Stable IDs
- [Ensembl Regulation](/docs/ensembl-regulation) – Specialized queries for promoters and enhancers
- [Ensembl Mapping](/docs/ensembl-mapping) – Convert coordinates across assemblies before overlap queries
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Overlap node |

<!-- /SECTION: changelog -->
