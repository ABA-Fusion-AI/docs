---
node_id: "ensembl-ld"
title: "Ensembl Linkage Disequilibrium"
description: "Compute and query Linkage Disequilibrium (LD) metrics (r2 and D') across variants, pairs, and genomic regions."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - linkage-disequilibrium
  - gwas
  - variation
related_nodes:
  - ensembl-variation
  - ensembl-vep
  - ensembl-info
  - log
---

<!-- SECTION: overview -->
# Ensembl Linkage Disequilibrium

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Compute and query **Linkage Disequilibrium (LD)** metrics (`r2` and `D'`) from the Ensembl REST API without an API key — around a single variant (`ldById`), between a specific pair of variants (`ldPairwise`), or across a genomic region (`ldByRegion`).

### Use Cases

- **GWAS Proxy Variant Search:** Find all variants in high LD (`r2 >= 0.8`) around a lead GWAS SNP (`ldById`)
- **Pairwise LD Calculation:** Check `r2` and `D'` between two candidate SNPs (`ldPairwise`)
- **Regional LD Mapping:** Extract LD blocks across a genomic interval (`ldByRegion`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `ldById` | Compute LD around a single variant ID | `species`, `id`, `populationName` |
| `ldPairwise` | Compute LD between two specific variant IDs | `species`, `id1`, `id2` |
| `ldByRegion` | Compute LD for all variant pairs in a genomic region | `species`, `region`, `populationName` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `ldById` | LD operation (`ldById`, `ldPairwise`, `ldByRegion`). |
| `species` | `string` | ✅ Recommended | — | Species name/alias (e.g., `homo_sapiens`). |
| `id` | `string` | When `operation = ldById` | — | Variant rsID (e.g., `rs6792369`). |
| `id1` | `string` | When `operation = ldPairwise` | — | First variant rsID (e.g., `rs6792369`). |
| `id2` | `string` | When `operation = ldPairwise` | — | Second variant rsID (e.g., `rs1042779`). |
| `region` | `string` | When `operation = ldByRegion` | — | Genomic region (e.g., `6:25837556..25843455`). |
| `populationName` | `string` | Conditional | — | 1000 Genomes population name (e.g., `1000GENOMES:phase_3:KHV` or `1000GENOMES:phase_3:EUR`). Required by Ensembl for `ldById` and `ldByRegion`. |
| `dPrime` | `number` | ❌ No | — | Filter results by minimum `D'` value (e.g., `0.8`). |
| `r2` | `number` | ❌ No | — | Filter results by minimum `r2` value (e.g., `0.8`). |
| `windowSize` | `number` | ❌ No | — | Window size in kb around variant for `ldById` (max `500` kb). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`ldPairwise`)

```json
{
  "operation": "ldPairwise",
  "species": "homo_sapiens",
  "id1": "rs6792369",
  "id2": "rs1042779",
  "populationName": "1000GENOMES:phase_3:EUR"
}
```

### Example Output (`ldPairwise`)

```json
[
  {
    "variation1": "rs6792369",
    "variation2": "rs1042779",
    "population_name": "1000GENOMES:phase_3:EUR",
    "r2": "0.002975",
    "d_prime": "0.104677"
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
title: Compute Linkage Disequilibrium metrics in Ensembl
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Linkage Disequilibrium** queries `/ld/:species/*` for `r2` and `D'` metrics.
3. **Log** outputs the matching variant pairs and LD scores.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `population_name` error on `ldById` / `ldByRegion` | Missing `populationName` | Provide a valid 1000 Genomes population such as `1000GENOMES:phase_3:KHV` (discoverable via **Ensembl Information** `infoVariationPopulations`). |
| `window_size` rejected | Exceeds 500 kb limit | Keep `windowSize` at `500` or below. |
| Empty array `[]` returned | Filters (`r2` / `dPrime`) too strict or variants in different chromosomes | Lower `r2` / `dPrime` thresholds or verify both variants are on the same chromosome. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Variation](/docs/ensembl-variation) – Inspect alleles and frequencies of LD variants
- [Ensembl VEP](/docs/ensembl-vep) – Predict functional consequences of proxy variants
- [Ensembl Information](/docs/ensembl-info) – List available `populationName` values
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Linkage Disequilibrium node |

<!-- /SECTION: changelog -->
