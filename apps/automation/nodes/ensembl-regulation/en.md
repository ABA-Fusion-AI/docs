---
node_id: "ensembl-regulation"
title: "Ensembl Regulation"
description: "Access Ensembl Regulatory Build features including promoters, enhancers, CTCF binding sites, and open chromatin regions."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - regulation
  - enhancers
  - promoters
related_nodes:
  - ensembl-overlap
  - ensembl-lookup
  - ensembl-vep
  - log
---

<!-- SECTION: overview -->
# Ensembl Regulation

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query **Ensembl Regulatory Build** features without an API key to inspect promoters, enhancers, CTCF binding sites, open chromatin regions, and transcription factor binding motifs overlapping a genomic region (`regulatoryByRegion`) or a gene/transcript Stable ID (`regulatoryById`).

### Use Cases

- **Promoter & Enhancer Mapping:** Identify regulatory elements near a gene or transcript (`regulatoryById`)
- **Regional Epigenomic Scan:** Retrieve all `regulatory`, `motif`, or `chipseq` features inside a chromosome interval (`regulatoryByRegion`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `regulatoryByRegion` | Find regulatory features overlapping a genomic region | `species`, `region` |
| `regulatoryById` | Find regulatory features overlapping a gene or transcript Stable ID | `id` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `regulatoryByRegion` | Regulation operation (`regulatoryByRegion` or `regulatoryById`). |
| `species` | `string` | When `operation = regulatoryByRegion` | `homo_sapiens` | Species name/alias (e.g., `homo_sapiens`). |
| `region` | `string` | When `operation = regulatoryByRegion` | — | Genomic region (e.g., `1:1000000-1000500` or `1:1000000..1000500`). |
| `id` | `string` | When `operation = regulatoryById` | — | Ensembl gene or transcript Stable ID (e.g., `ENSG00000139618` or `ENST00000288602`). Note: `ENSR...` regulatory IDs are not supported by Ensembl's `/overlap/id` endpoint. |
| `feature` | `string` | ❌ No | `regulatory` | Regulatory feature type (`regulatory`, `motif`, or `chipseq`). |
| `contentType` | `string` | ❌ No | — | Optional response `Content-Type`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`regulatoryByRegion`)

```json
{
  "operation": "regulatoryByRegion",
  "species": "homo_sapiens",
  "region": "17:43044295..43125483",
  "feature": "regulatory"
}
```

### Example Output (`regulatoryByRegion`)

```json
[
  {
    "id": "ENSR00000094959",
    "feature_type": "regulatory",
    "description": "Promoter",
    "seq_region_name": "17",
    "start": 43124400,
    "end": 43126200,
    "strand": 0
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
title: Query Ensembl regulatory features by region or gene ID
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Regulation** fetches promoters, enhancers, or binding motifs.
3. **Log** displays the regulatory elements and their coordinates.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `400 Bad Request` on `regulatoryById` | Passed an `ENSR...` regulatory ID instead of a gene/transcript ID | Use a gene (`ENSG...`) or transcript (`ENST...`) Stable ID, or query by region (`regulatoryByRegion`). |
| Empty array `[]` | No regulatory features in the selected interval or `feature` type | Widen the genomic interval or switch `feature` to `regulatory`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Overlap](/docs/ensembl-overlap) – Query genes, transcripts, and variants in the same region
- [Ensembl Lookup](/docs/ensembl-lookup) – Find gene/transcript Stable IDs and coordinates
- [Ensembl VEP](/docs/ensembl-vep) – Assess variant effects on regulatory features
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Regulation node |

<!-- /SECTION: changelog -->
