---
node_id: "ensembl-eqtl"
title: "Ensembl eQTL"
description: "Query Expression Quantitative Trait Loci (eQTL) endpoints by gene ID, variant rsID, or tissue (retired in Ensembl Release 105)."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - eqtl
  - variation
related_nodes:
  - ensembl-variation
  - ensembl-vep
  - ensembl-lookup
  - log
---

<!-- SECTION: overview -->
# Ensembl eQTL

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query Ensembl **Expression Quantitative Trait Loci (eQTL)** endpoints by Ensembl Stable ID, variant rsID, or tissue name.

> **Important Note:** Ensembl retired its `/eqtl/*` REST endpoints starting in **Ensembl Release 105**. When called against the live public Ensembl REST server, this node detects the retirement and returns a structured decommissioned status instead of failing unexpectedly.

### Use Cases

- **Legacy Pipeline Compatibility:** Keep existing workflows that reference `ensembl-eqtl` running cleanly with a structured decommissioned response
- **eQTL Parameter Mapping:** Capture gene (`stableId`), variant (`variantName`), and `tissue` inputs cleanly before routing to modern alternatives

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `eqtlById` | Query eQTL associations for an Ensembl Stable ID | `stableId` |
| `eqtlByVariantName` | Query eQTL associations for an rsID (and optional `eqtlId`) | `variantName` |
| `eqtlTissues` | List available eQTL tissues for a species | `species` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `eqtlById` | eQTL operation (`eqtlById`, `eqtlByVariantName`, `eqtlTissues`). |
| `species` | `string` | ❌ No | — | Species name/alias (e.g., `homo_sapiens`). |
| `stableId` | `string` | When `operation = eqtlById` | — | Ensembl stable ID (e.g., `ENSG00000122435`). |
| `variantName` | `string` | When `operation = eqtlByVariantName` | — | Variant rsID (e.g., `rs17438086`). |
| `eqtlId` | `string` | ❌ No | — | Optional Ensembl stable ID filter for `eqtlByVariantName`. |
| `statistic` | `string` | ❌ No | — | Filter by statistic (for `eqtlById` / `eqtlByVariantName`). |
| `tissue` | `string` | ❌ No | — | Tissue of interest (e.g., `Stomach`, `Thyroid`, `Whole_Blood`). |
| `externalDb` | `string` | ❌ No | — | Filter by external database (`eqtlByVariantName`). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`eqtlById`)

```json
{
  "operation": "eqtlById",
  "species": "homo_sapiens",
  "stableId": "ENSG00000122435",
  "tissue": "Whole_Blood"
}
```

### Example Output (Decommissioned Endpoint Status)

```json
{
  "decommissioned": true,
  "status": "retired",
  "message": "Ensembl retired the /eqtl REST endpoints in Release 105."
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check Ensembl eQTL endpoint status
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl eQTL** executes the configured eQTL query and returns the decommissioned status payload.
3. **Log** prints the response.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `decommissioned` / `retired` status returned | Ensembl removed `/eqtl/*` from the public REST API in Release 105 | Use the **GTEx API** or **EBI eQTL Catalogue** via an HTTP Request node for active eQTL queries. |
| Missing `stableId` or `variantName` | Required field for selected `operation` left empty | Fill `stableId` for `eqtlById` or `variantName` for `eqtlByVariantName`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Variation](/docs/ensembl-variation) – Query active variant alleles, frequencies, and phenotypes
- [Ensembl VEP](/docs/ensembl-vep) – Predict functional consequences of genetic variants
- [Ensembl Lookup](/docs/ensembl-lookup) – Look up gene and transcript Stable IDs
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl eQTL node |

<!-- /SECTION: changelog -->
