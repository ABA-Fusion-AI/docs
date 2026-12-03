---
node_id: "ensembl-variation"
title: "Ensembl Variation"
description: "Query Ensembl Variation for genetic variants (rsIDs, COSMIC IDs), alleles, MAF, population frequencies, genotypes, and phenotypes."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - variation
  - snp
  - rsid
related_nodes:
  - ensembl-vep
  - ensembl-ld
  - ensembl-phenotype
  - log
---

<!-- SECTION: overview -->
# Ensembl Variation

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query **Ensembl Variation** REST endpoints without an API key to retrieve alleles, minor allele frequencies (MAF), genomic mappings, synonyms, and optionally individual genotypes, phenotypes, and population allele/genotype frequencies for single (`variationById`) or batch (`variationByIds`) variant IDs.

### Use Cases

- **Variant Annotation:** Look up ancestral/minor alleles, clinical significance, and genomic coordinates for an rsID (`rs56116432`) or COSMIC ID (`COSM476`)
- **Population Frequency Lookup:** Enable `pops: true` to fetch gnomAD / 1000 Genomes allele frequencies
- **Batch Variant Lookup:** Query multiple rsIDs in one request using `variationByIds`

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `variationById` | Fetch variation details for a single variant ID | `species`, `id` |
| `variationByIds` | Batch fetch variation details for multiple variant IDs | `species`, `variationIds` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `variationById` | Variation operation (`variationById` or `variationByIds`). |
| `species` | `string` | ✅ Recommended | — | Species name/alias (e.g., `homo_sapiens`). |
| `id` | `string` | When `operation = variationById` | — | Variant identifier (e.g., `rs56116432`, `COSM476`). |
| `variationIds` | `string` | When `operation = variationByIds` | — | JSON array or comma-separated list of variant IDs (e.g., `["rs56116432", "rs699"]` or `rs56116432, rs699`). |
| `genotypes` | `boolean` | ❌ No | — | Include individual sample genotypes. |
| `variationPhenotypes` | `boolean` | ❌ No | — | Include phenotype associations. |
| `pops` | `boolean` | ❌ No | — | Include population allele frequencies. |
| `population` | `boolean` | ❌ No | — | Include population genotype frequencies. |
| `contentType` | `string` | ❌ No | — | Optional response `Content-Type`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`variationById`)

```json
{
  "operation": "variationById",
  "species": "homo_sapiens",
  "id": "rs56116432",
  "pops": true,
  "variationPhenotypes": false
}
```

### Example Output (`variationById`)

```json
{
  "name": "rs56116432",
  "source": "Variants (including SNPs and indels) imported from dbSNP",
  "MAF": 0.002995,
  "minor_allele": "A",
  "ancestral_allele": "G",
  "most_severe_consequence": "missense_variant",
  "mappings": [
    {
      "seq_region_name": "9",
      "start": 133256042,
      "end": 133256042,
      "allele_string": "G/A/C/T"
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
title: Query Ensembl variant alleles and population frequencies
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Variation** queries `/variation/:species/:id`.
3. **Log** displays alleles, MAF, coordinates, and optional population/phenotype data.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `400 Bad Request` / `Variation not found` | Unknown rsID or missing `species` | Ensure `species` is set (e.g., `homo_sapiens`) and the rsID is valid. |
| Very large response | `genotypes: true` enabled | Turn off `genotypes` unless individual sample genotypes are required. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl VEP](/docs/ensembl-vep) – Predict transcript and protein consequences for variants
- [Ensembl Linkage Disequilibrium](/docs/ensembl-ld) – Find variants in LD with an rsID
- [Ensembl Phenotype](/docs/ensembl-phenotype) – Search variants by phenotype/disease
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Variation node |

<!-- /SECTION: changelog -->
