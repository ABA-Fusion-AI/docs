---
node_id: "ensembl-sequence"
title: "Ensembl Sequence"
description: "Fetch biological sequences (genomic DNA, cDNA, CDS, and protein) by Ensembl Stable ID or genomic coordinates, in JSON or FASTA format."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - sequence
  - fasta
  - dna
  - protein
related_nodes:
  - ensembl-lookup
  - ensembl-mapping
  - ensembl-overlap
  - log
---

<!-- SECTION: overview -->
# Ensembl Sequence

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Fetch **biological sequences** (`genomic`, `cdna`, `cds`, or `protein`) from Ensembl without an API key — by single Stable ID (`sequenceById`), batch IDs (`sequenceByIds`), single genomic region (`sequenceByRegion`), or batch regions (`sequenceByRegionPost`).

### Use Cases

- **Sequence Retrieval:** Download the `cdna`, `cds`, or `protein` sequence for any Ensembl transcript or gene (`sequenceById`)
- **Flanking Region Extraction:** Use `expand5prime` and `expand3prime` to include upstream promoter or downstream flanking DNA
- **FASTA Export & Repeat Masking:** Request `formatSequence: "fasta"` or apply `hard` (`N`s) / `soft` (lowercase) repeat masking

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `sequenceById` | Fetch sequence for a single Ensembl Stable ID | `id` |
| `sequenceByIds` | Batch fetch sequences for multiple Stable IDs | `sequenceIds` |
| `sequenceByRegion` | Fetch genomic sequence for a coordinate region | `species`, `region` |
| `sequenceByRegionPost` | Batch fetch genomic sequences for multiple regions | `species`, `regions` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `sequenceById` | Sequence operation (`sequenceById`, `sequenceByIds`, `sequenceByRegion`, `sequenceByRegionPost`). |
| `id` | `string` | When `operation = sequenceById` | — | Ensembl Stable ID (e.g., `ENSG00000157764` or `ENST00000288602`). |
| `sequenceIds` | `string` | When `operation = sequenceByIds` | — | JSON array or comma-separated list of Stable IDs (e.g., `["ENSG00000157764", "ENSG00000248378"]`). |
| `species` | `string` | For `sequenceByRegion*` | — | Species name/alias (e.g., `homo_sapiens`). |
| `region` | `string` | When `operation = sequenceByRegion` | — | Genomic region (e.g., `X:1000000..1000100:1`). |
| `regions` | `string` | When `operation = sequenceByRegionPost` | — | JSON array or comma-separated list of regions (e.g., `["X:1000000..1000100:1"]`). |
| `typeSequence` | `enum` | ❌ No | `genomic` | Sequence type (`genomic`, `cds`, `cdna`, `protein`). |
| `formatSequence` | `enum` | ❌ No | — | Set to `fasta` to receive FASTA-formatted text instead of JSON. |
| `start` | `number` | ❌ No | — | Trim the start of the sequence by this many basepairs. |
| `end` | `number` | ❌ No | — | Trim the end of the sequence by this many basepairs. |
| `expand5prime` | `number` | ❌ No | — | Expand upstream by N basepairs (genomic only). |
| `expand3prime` | `number` | ❌ No | — | Expand downstream by N basepairs (genomic only). |
| `mark` | `enum` | ❌ No | — | Repeat masking (`hard` = `N`s, `soft` = lowercase). |
| `maskFeature` | `boolean` | ❌ No | — | Mask introns (`genomic`) or UTRs (`cDNA`). |
| `multipleSequences` | `boolean` | ❌ No | — | Allow returning more than 1 sequence per identifier (e.g., all transcripts of a gene). |
| `objectTypeSequence` | `string` | ❌ No | — | Filter by feature type. |
| `coordSystemVersion` | `string` | ❌ No | — | Filter by coordinate system version. |
| `dbType` | `string` | ❌ No | — | Database type other than `core`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`sequenceByRegion`)

```json
{
  "operation": "sequenceByRegion",
  "species": "homo_sapiens",
  "region": "X:1000000..1000050:1",
  "typeSequence": "genomic"
}
```

### Example Output (`sequenceByRegion`)

```json
{
  "id": "chromosome:GRCh38:X:1000000:1000050:1",
  "desc": "chromosome:GRCh38:X:1000000:1000050:1",
  "molecule": "dna",
  "seq": "CTGTCCAGGCTGGTCTCAAACTCCTGACCTCAAGTGATCCACCCGCCTCGG"
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Fetch biological sequences from Ensembl
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Sequence** downloads the requested DNA, cDNA, CDS, or protein sequence.
3. **Log** outputs the sequence payload or FASTA string.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `Can only request cds/cdna/protein for transcript/translation` | Used `typeSequence = cds/cdna/protein` on a Gene ID (`ENSG...`) without `multipleSequences: true` | Pass a Transcript ID (`ENST...`) or set `multipleSequences: true`. |
| `400 Bad Request` on region length | Region exceeds Ensembl REST sequence limit (10 Mb) | Split large regions into smaller chunks. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Lookup](/docs/ensembl-lookup) – Find transcript IDs (`ENST...`) for a gene symbol
- [Ensembl Mapping](/docs/ensembl-mapping) – Convert coordinates before fetching sequences
- [Ensembl Overlap](/docs/ensembl-overlap) – Inspect overlapping features in a sequence region
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Sequence node |

<!-- /SECTION: changelog -->
