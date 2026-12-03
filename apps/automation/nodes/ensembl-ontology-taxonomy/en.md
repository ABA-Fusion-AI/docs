---
node_id: "ensembl-ontology-taxonomy"
title: "Ensembl Ontology & Taxonomy"
description: "Explore Gene Ontology (GO), EFO terms, ancestor/descendant hierarchies, and NCBI taxonomic classifications."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - ontology
  - taxonomy
  - go
  - ncbi
related_nodes:
  - ensembl-phenotype
  - ensembl-lookup
  - ensembl-info
  - log
---

<!-- SECTION: overview -->
# Ensembl Ontology & Taxonomy

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query Ensembl **Ontology** (Gene Ontology `GO`, Experimental Factor Ontology `EFO`, etc.) and **NCBI Taxonomy** REST endpoints without an API key to look up term definitions, traverse ancestor/descendant graphs, and retrieve full taxonomic lineages.

### Use Cases

- **Ontology Term Resolution:** Look up GO or EFO accessions (`GO:0005634`) or search by term name (`ontologyById`, `ontologyByName`)
- **Hierarchy Traversal:** Retrieve parent ancestors (`ontologyAncestors`, `ontologyAncestorsChart`) or child terms (`ontologyDescendants`)
- **Taxonomic Lineage:** Resolve NCBI taxon IDs (`9606`) or scientific names (`Homo sapiens`) into full taxonomic classifications

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `ontologyById` | Fetch an ontology term by accession ID | `id` |
| `ontologyByName` | Search ontology terms by name | `name` |
| `ontologyAncestors` | List ancestor terms for an ontology accession | `id` |
| `ontologyAncestorsChart` | Retrieve ancestor graph/chart paths for an ontology accession | `id` |
| `ontologyDescendants` | List descendant terms for an ontology accession | `id` |
| `taxonomyById` | Fetch NCBI taxonomy entry by taxon ID | `id` |
| `taxonomyByName` | Search NCBI taxonomy entries by name | `name` |
| `taxonomyClassification` | Retrieve full taxonomic lineage for a taxon ID | `id` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `ontologyById` | Ontology or taxonomy operation to run. |
| `id` | `string` | For `*ById`, `ontologyAncestors*`, `ontologyDescendants`, `taxonomyClassification` | — | Ontology accession (e.g., `GO:0005634`) or NCBI taxonomy ID (e.g., `9606`). |
| `name` | `string` | For `ontologyByName`, `taxonomyByName` | — | Ontology term or taxon name (e.g., `Homo sapiens`, `nucleus`). |
| `ontology` | `string` | ❌ No | — | Filter ontology queries by ontology namespace (e.g., `GO`, `EFO`). |
| `closestTerm` | `boolean` | ❌ No | — | Return only the closest ancestor/descendant terms. |
| `subset` | `string` | ❌ No | — | Filter ontology terms by subset. |
| `zeroDistance` | `boolean` | ❌ No | — | Include terms with distance `0`. |
| `relation` | `string` | ❌ No | — | Relationship types to include (`ontologyById`, `ontologyByName`). |
| `simple` | `boolean` | ❌ No | — | Avoid fetching parent and child terms (`ontologyById`, `ontologyByName`, `taxonomyClassification`). |
| `contentType` | `string` | ❌ No | — | Optional response `Content-Type` header. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`ontologyById`)

```json
{
  "operation": "ontologyById",
  "id": "GO:0005634",
  "simple": false
}
```

### Example Output (`ontologyById`)

```json
{
  "accession": "GO:0005634",
  "name": "nucleus",
  "namespace": "cellular_component",
  "ontology": "GO",
  "definition": "A membrane-bounded organelle of eukaryotic cells in which chromosomes are housed and replicated."
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Query Ensembl ontology terms and taxonomy classifications
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Ontology & Taxonomy** queries `/ontology/*` or `/taxonomy/*` endpoints.
3. **Log** prints the ontology term details or taxonomic lineage.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `400 Bad Request` on `ontologyById` | Missing colon or invalid prefix | Use standard CURIE format such as `GO:0005634` or `EFO:0003900`. |
| Too many results on `ontologyByName` | Broad search term without ontology filter | Set `ontology` (e.g., `GO` or `EFO`) to narrow the search. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Phenotype](/docs/ensembl-phenotype) – Search genomic features linked to EFO/phenotype terms
- [Ensembl Information](/docs/ensembl-info) – List Ensembl species and taxonomy IDs
- [Ensembl Lookup](/docs/ensembl-lookup) – Look up genes and transcripts
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Ontology & Taxonomy node |

<!-- /SECTION: changelog -->
