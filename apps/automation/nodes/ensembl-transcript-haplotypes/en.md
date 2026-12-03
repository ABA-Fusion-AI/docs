---
node_id: "ensembl-transcript-haplotypes"
title: "Ensembl Transcript Haplotypes"
description: "Compute observed transcript haplotypes combining 1000 Genomes Phase 3 genotypes into full cDNA and protein haplotype sequences."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - haplotypes
  - transcript
  - 1000-genomes
related_nodes:
  - ensembl-lookup
  - ensembl-variation
  - ensembl-sequence
  - log
---

<!-- SECTION: overview -->
# Ensembl Transcript Haplotypes

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query Ensembl's **Transcript Haplotypes** endpoint (`/transcript_haplotypes/:species/:id`) without an API key to compute observed cDNA and protein haplotypes for a coding transcript using 1000 Genomes Phase 3 phased genotypes.

### Use Cases

- **Protein Isoform Diversity:** Inspect common vs. rare protein haplotypes observed in human populations for a transcript (`ENST...`)
- **Population Frequency Analysis:** Retrieve haplotype frequencies across 1000 Genomes super-populations and populations
- **Sample-Level Genotypes:** Enable `samples: true` or `sequence: true` when you need sample assignments or full haplotype sequences

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `species` | `string` | ✅ Recommended | — | Species name/alias (e.g., `homo_sapiens`). |
| `id` | `string` | ✅ Yes | — | Ensembl **transcript** Stable ID (e.g., `ENST00000288602`). |
| `alignedSequences` | `boolean` | ❌ No | — | Include aligned sequences used to generate haplotype differences. |
| `samples` | `boolean` | ❌ No | — | Include individual sample-to-haplotype assignments (increases response size). |
| `sequence` | `boolean` | ❌ No | — | Include full raw cDNA/protein sequences for each haplotype. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration

```json
{
  "species": "homo_sapiens",
  "id": "ENST00000288602",
  "alignedSequences": false,
  "samples": false,
  "sequence": false
}
```

### Example Output

```json
{
  "transcript_id": "ENST00000288602",
  "cds_haplotypes": [
    {
      "name": "ENST00000288602:REF",
      "frequency": 0.92,
      "count": 4612,
      "contributing_variants": []
    }
  ],
  "protein_haplotypes": [
    {
      "name": "ENSP00000288602:REF",
      "frequency": 0.99,
      "count": 4968
    }
  ]
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Compute transcript haplotypes in Ensembl
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Transcript Haplotypes** queries `/transcript_haplotypes/:species/:id`.
3. **Log** prints the `cds_haplotypes` and `protein_haplotypes` arrays.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `400 Bad Request` / `Not a transcript` | Passed a Gene ID (`ENSG...`) instead of a Transcript ID (`ENST...`) | Use **Ensembl Lookup** (`expand: true`) first to get a coding `ENST...` transcript ID. |
| Very large payload or slow response | `samples: true` and `sequence: true` enabled together | Keep `samples: false` and `sequence: false` unless sample-level assignments are explicitly needed. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Lookup](/docs/ensembl-lookup) – Find `ENST...` transcript IDs for any gene
- [Ensembl Variation](/docs/ensembl-variation) – Inspect individual variants contributing to a haplotype
- [Ensembl Sequence](/docs/ensembl-sequence) – Fetch the reference cDNA/protein sequence
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Transcript Haplotypes node |

<!-- /SECTION: changelog -->
