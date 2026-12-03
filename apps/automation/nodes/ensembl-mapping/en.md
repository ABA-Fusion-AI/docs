---
node_id: "ensembl-mapping"
title: "Ensembl Mapping"
description: "Convert between cDNA, CDS, translation, and genomic coordinates or lift over regions between genome assemblies (e.g., GRCh37 to GRCh38)."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - mapping
  - liftover
  - coordinates
related_nodes:
  - ensembl-lookup
  - ensembl-overlap
  - ensembl-sequence
  - log
---

<!-- SECTION: overview -->
# Ensembl Mapping

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Use **Ensembl Mapping** REST endpoints without an API key to project transcript coordinates (`cDNA`, `CDS`, or `translation` peptide positions) onto genomic chromosome coordinates, or lift over genomic intervals between assemblies (such as `GRCh37` ↔ `GRCh38`).

### Use Cases

- **Assembly Liftover:** Convert legacy `GRCh37` coordinates into `GRCh38` coordinates (`mapAssembly`)
- **Coding-to-Genomic Projection:** Map a CDS or cDNA base range on a transcript (`ENST...`) to exact chromosome positions (`mapCdna`, `mapCds`)
- **Protein-to-Genomic Mapping:** Convert amino acid positions on a translation (`ENSP...`) to genomic exon coordinates (`mapTranslation`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `mapCdna` | Map cDNA coordinates of a transcript to genomic coordinates | `id`, `mapRegion` |
| `mapCds` | Map CDS coordinates of a transcript to genomic coordinates | `id`, `mapRegion` |
| `mapTranslation` | Map protein translation coordinates to genomic coordinates | `id`, `mapRegion` |
| `mapAssembly` | Convert genomic coordinates between two genome assemblies | `species`, `asmOne`, `asmTwo`, `mapRegionParam` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `mapCdna` | Coordinate mapping operation (`mapCdna`, `mapCds`, `mapTranslation`, `mapAssembly`). |
| `id` | `string` | For `mapCdna`, `mapCds`, `mapTranslation` | — | Ensembl transcript (`ENST...`) or translation (`ENSP...`) Stable ID. |
| `mapRegion` | `string` | For `mapCdna`, `mapCds`, `mapTranslation` | — | Coordinate range within cDNA/CDS/translation (e.g., `100..300`). |
| `includeOriginalRegion` | `boolean` | ❌ No | — | Include original input region alongside target mappings (`mapCdna`, `mapCds`). |
| `species` | `string` | When `operation = mapAssembly` | — | Species name/alias (e.g., `homo_sapiens`). |
| `asmOne` | `string` | When `operation = mapAssembly` | — | Input assembly name (e.g., `GRCh37`). |
| `asmTwo` | `string` | When `operation = mapAssembly` | — | Target assembly name (e.g., `GRCh38`). |
| `mapRegionParam` | `string` | When `operation = mapAssembly` | — | Genomic region to convert (e.g., `X:1000000..1000100:1`). |
| `coordSystem` | `string` | ❌ No | — | Input coordinate system name (`mapAssembly`, defaults to `chromosome`). |
| `targetCoordSystem` | `string` | ❌ No | — | Output coordinate system name (`mapAssembly`, defaults to `chromosome`). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`mapAssembly`)

```json
{
  "operation": "mapAssembly",
  "species": "homo_sapiens",
  "asmOne": "GRCh37",
  "asmTwo": "GRCh38",
  "mapRegionParam": "X:1000000..1000100:1"
}
```

### Example Output (`mapAssembly`)

```json
{
  "mappings": [
    {
      "original": {
        "seq_region_name": "X",
        "start": 1000000,
        "end": 1000100,
        "strand": 1,
        "assembly": "GRCh37"
      },
      "mapped": {
        "seq_region_name": "X",
        "start": 1039265,
        "end": 1039365,
        "strand": 1,
        "assembly": "GRCh38"
      }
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
title: Map coordinates across Ensembl transcripts or assemblies
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Mapping** converts transcript or assembly coordinates.
3. **Log** prints the `mappings` array.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `400 Bad Request` on `mapRegion` | Wrong region syntax | Use `start..end` (e.g., `100..300`) for `mapCdna`/`mapCds`/`mapTranslation`, and `chr:start..end:strand` (e.g., `X:1000000..1000100:1`) for `mapAssembly`. |
| Empty `mappings` array | Region falls in an unmapped gap or non-coding UTR (for `mapCds`) | Verify the coordinate range lies within the coding sequence or valid chromosome bounds. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Lookup](/docs/ensembl-lookup) – Find transcript (`ENST...`) and translation (`ENSP...`) Stable IDs
- [Ensembl Overlap](/docs/ensembl-overlap) – Find features overlapping mapped genomic regions
- [Ensembl Sequence](/docs/ensembl-sequence) – Fetch sequences for mapped regions
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Mapping node |

<!-- /SECTION: changelog -->
