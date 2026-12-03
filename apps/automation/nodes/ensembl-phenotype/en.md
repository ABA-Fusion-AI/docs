---
node_id: "ensembl-phenotype"
title: "Ensembl Phenotype"
description: "Search Ensembl for genes, variants, and genomic features associated with phenotype terms or ontology accessions (EFO, HP, OMIM)."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - phenotype
  - efo
  - disease
related_nodes:
  - ensembl-ontology-taxonomy
  - ensembl-variation
  - ensembl-lookup
  - log
---

<!-- SECTION: overview -->
# Ensembl Phenotype

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query **Ensembl Phenotype** REST endpoints without an API key to find genes, variants, and QTLs associated with a specific phenotype ontology accession (`phenotypeByAccession`, e.g., `EFO:0003900`) or phenotype text term (`phenotypeByTerm`, e.g., `coffee consumption`).

### Use Cases

- **Disease-Gene Association:** Retrieve all genes and SNPs linked to an EFO, HP, or Orphanet accession (`phenotypeByAccession`)
- **Trait Keyword Search:** Search genomic associations by plain-text trait or phenotype description (`phenotypeByTerm`)
- **Ontology Roll-Up:** Set `includeChildren: true` to include annotations attached to child ontology terms

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `phenotypeByAccession` | Search genomic features by phenotype ontology accession | `species`, `accession` |
| `phenotypeByTerm` | Search genomic features by phenotype keyword/term | `species`, `term` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `phenotypeByAccession` | Phenotype operation (`phenotypeByAccession` or `phenotypeByTerm`). |
| `species` | `string` | ❌ No | `homo_sapiens` | Species name/alias (e.g., `homo_sapiens`). |
| `accession` | `string` | When `operation = phenotypeByAccession` | — | Phenotype ontology accession (e.g., `EFO:0003900`). |
| `term` | `string` | When `operation = phenotypeByTerm` | — | Phenotype ontology term (e.g., `coffee consumption`). |
| `includeChildren` | `boolean` | ❌ No | — | Include annotations attached to child ontology terms. |
| `source` | `string` | ❌ No | — | Restrict annotations to a specific source (e.g., `OMIM`, `NHGRI-EBI GWAS catalog`). |
| `contentType` | `string` | ❌ No | — | Optional response `Content-Type`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`phenotypeByAccession`)

```json
{
  "operation": "phenotypeByAccession",
  "species": "homo_sapiens",
  "accession": "EFO:0003900",
  "includeChildren": false
}
```

### Example Output (`phenotypeByAccession`)

```json
[
  {
    "description": "Type 2 diabetes mellitus",
    "mapped_to_accession": "EFO:0001360",
    "source": "ClinVar",
    "Variation": "rs7903146",
    "location": "10:112998590-112998590"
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
title: Search Ensembl phenotype-to-gene associations
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Phenotype** queries `/phenotype/accession` or `/phenotype/term`.
3. **Log** outputs matching variants, genes, and source databases.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Empty array `[]` for `phenotypeByTerm` | Exact term mismatch or overly narrow phrasing | Try a shorter keyword or look up the exact EFO accession first using **Ensembl Ontology & Taxonomy**. |
| `400 Bad Request` on `phenotypeByAccession` | Invalid accession format | Use `PREFIX:ID` format such as `EFO:0003900` or `HP:0001250`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Ontology & Taxonomy](/docs/ensembl-ontology-taxonomy) – Discover EFO/GO ontology accessions
- [Ensembl Variation](/docs/ensembl-variation) – Inspect variant details returned by phenotype queries
- [Ensembl Lookup](/docs/ensembl-lookup) – Resolve associated gene IDs
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Phenotype node |

<!-- /SECTION: changelog -->
