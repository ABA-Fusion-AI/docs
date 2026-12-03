---
node_id: "ensembl-vep"
title: "Ensembl VEP"
description: "Run Ensembl Variant Effect Predictor (VEP) by rsID, genomic region/allele, or HGVS notation to assess functional consequences and pathogenicity."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - vep
  - variant-effect
  - hgvs
  - pathogenicity
related_nodes:
  - ensembl-variation
  - ensembl-ld
  - ensembl-lookup
  - log
---

<!-- SECTION: overview -->
# Ensembl VEP

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Run Ensembl's **Variant Effect Predictor (VEP)** REST endpoints without an API key to calculate transcript consequences, amino acid substitutions, splice-site predictions, protein domains, and pathogenicity scores (SIFT, PolyPhen, BLOSUM62, dbNSFP) from variant IDs, genomic coordinates, or HGVS notations.

### Use Cases

- **Clinical Variant Interpretation:** Annotate an HGVS coding change (`AGT:c.803T>C`) with `canonical`, `hgvs`, `protein`, and `CSN` flags
- **Genomic Coordinate Annotation:** Score a newly called SNP or indel by chromosome, position, and alternate allele (`vepByRegion` / `vepByRegionPost`)
- **Batch rsID Effect Prediction:** Run VEP across multiple rsIDs in one call (`vepByIds`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `vepById` | Predict consequences for a single variant ID | `species`, `id` |
| `vepByIds` | Batch predict consequences for multiple variant IDs | `species`, `vepIds` |
| `vepByRegion` | Predict consequences for a single genomic region and allele | `species`, `region`, `allele` |
| `vepByRegionPost` | Batch predict consequences for VCF/region variant lines | `species`, `variants` |
| `vepByHgvs` | Predict consequences for a single HGVS notation | `species`, `hgvsNotation` |
| `vepByHgvsPost` | Batch predict consequences for multiple HGVS notations | `species`, `hgvsNotations` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `vepById` | VEP operation (`vepById`, `vepByIds`, `vepByRegion`, `vepByRegionPost`, `vepByHgvs`, `vepByHgvsPost`). |
| `species` | `string` | ✅ Recommended | — | Species name/alias (e.g., `homo_sapiens`). |
| `id` | `string` | When `operation = vepById` | — | Variant ID (e.g., `rs56116432`, `COSM476`). |
| `vepIds` | `string` | When `operation = vepByIds` | — | JSON array or comma-separated list of variant IDs (e.g., `["rs56116432", "COSM476"]`). |
| `region` | `string` | When `operation = vepByRegion` | — | Genomic region (e.g., `21:26960070..26960071:1`). |
| `allele` | `string` | When `operation = vepByRegion` | — | Alternate allele (e.g., `C`). |
| `variants` | `string` | When `operation = vepByRegionPost` | — | JSON array, newline-separated, or comma-separated variant lines (e.g., `["21 26960070 rs116645811 G A . . ."]`). |
| `hgvsNotation` | `string` | When `operation = vepByHgvs` | — | HGVS notation (e.g., `AGT:c.803T>C`, `9:g.22125504G>C`). |
| `hgvsNotations` | `string` | When `operation = vepByHgvsPost` | — | JSON array or comma-separated HGVS notations. |
| `canonical` | `boolean` | ❌ No | — | Flag the canonical transcript in results. |
| `hgvs` | `boolean` | ❌ No | — | Include HGVS nomenclature in output. |
| `protein` | `boolean` | ❌ No | — | Include Ensembl protein IDs (`ENSP...`). |
| `domains` | `boolean` | ❌ No | — | Include overlapping protein domains. |
| `numbers` | `boolean` | ❌ No | — | Include affected exon and intron numbers. |
| `ccds` | `boolean` | ❌ No | — | Include CCDS transcript identifiers. |
| `refseq` | `boolean` | ❌ No | — | Use RefSeq transcript set (human only). |
| `merged` | `boolean` | ❌ No | — | Use merged Ensembl + RefSeq transcript set (human only). |
| `xrefRefseq` | `boolean` | ❌ No | — | Include aligned RefSeq mRNA IDs. |
| `Blosum62` | `boolean` | ❌ No | — | Include BLOSUM62 amino acid conservation score. |
| `CSN` | `boolean` | ❌ No | — | Report Clinical Sequencing Nomenclature (CSN). |
| `Conservation` | `boolean` | ❌ No | — | Retrieve Compara conservation score. |
| `GeneSplicer` | `boolean` | ❌ No | — | Detect splice sites in genomic DNA. |
| `MaxEntScan` | `boolean` | ❌ No | — | Maximum entropy splice site predictions. |
| `miRNA` | `boolean` | ❌ No | — | Determine secondary structure position of miRNA variants. |
| `UpDownDistance` | `number` | ❌ No | — | Upstream/downstream distance (bp) for consequence assignment. |
| `dbNSFP` | `string` | ❌ No | — | Comma-separated dbNSFP fields (e.g., `SIFT_score,REVEL_score`). |
| `dbscSNV` | `string` | ❌ No | — | Splicing predictions from dbscSNV. |
| `contentType` | `string` | ❌ No | — | Optional response `Content-Type`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`vepByHgvs`)

```json
{
  "operation": "vepByHgvs",
  "species": "homo_sapiens",
  "hgvsNotation": "AGT:c.803T>C",
  "canonical": true,
  "hgvs": true,
  "protein": true
}
```

### Example Output (`vepByHgvs`)

```json
[
  {
    "id": "AGT:c.803T>C",
    "most_severe_consequence": "missense_variant",
    "seq_region_name": "1",
    "start": 230710048,
    "end": 230710048,
    "transcript_consequences": [
      {
        "gene_symbol": "AGT",
        "consequence_terms": ["missense_variant"],
        "impact": "MODERATE",
        "amino_acids": "M/T",
        "canonical": 1
      }
    ]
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
title: Predict variant consequences with Ensembl VEP
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl VEP** evaluates variant consequences against Ensembl/RefSeq transcripts.
3. **Log** outputs `most_severe_consequence` and `transcript_consequences`.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `400 Bad Request` on `vepByRegion` | Missing `allele` or wrong region format | Provide `region` as `chr:start..end:strand` (e.g., `21:26960070..26960071:1`) and `allele` (e.g., `C`). |
| `Unable to parse HGVS` | Ambiguous gene/transcript prefix | Use standard HGVS such as `ENST00000366667:c.803T>C`, `AGT:c.803T>C`, or `9:g.22125504G>C`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Variation](/docs/ensembl-variation) – Fetch rsID alleles and population frequencies
- [Ensembl Linkage Disequilibrium](/docs/ensembl-ld) – Find proxy variants in LD
- [Ensembl Lookup](/docs/ensembl-lookup) – Look up transcript IDs for HGVS queries
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl VEP node |

<!-- /SECTION: changelog -->
