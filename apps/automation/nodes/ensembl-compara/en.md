---
node_id: "ensembl-compara"
title: "Ensembl Compara"
description: "Query Ensembl Compara for gene trees, whole-genome alignments, and orthology/paralogy homology relationships across species."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - compara
  - homology
  - genetree
  - alignment
related_nodes:
  - ensembl-lookup
  - ensembl-sequence
  - ensembl-info
  - log
---

<!-- SECTION: overview -->
# Ensembl Compara

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query **Ensembl Compara** REST endpoints without an API key to retrieve phylogenetic gene trees, pairwise/multiple genomic alignments by region, and evolutionary homology (orthologues, paralogues, and projections) by Stable ID or gene symbol.

### Use Cases

- **Orthologue Discovery:** Find human-to-mouse or cross-species orthologues for a gene (`homologyById` or `homologyBySymbol`)
- **Phylogenetic Gene Trees:** Retrieve New Hampshire / JSON gene trees by tree ID (`genetreeById`), member ID (`genetreeByMemberId`), or gene symbol (`genetreeByMemberSymbol`)
- **Comparative Alignments:** Fetch EPO, PECAN, or LASTZ_NET genomic alignments for a chromosomal region (`alignmentByRegion`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Key Required Fields |
|-----------|-------------|---------------------|
| `genetreeById` | Fetch a gene tree by Compara tree ID | `id` |
| `genetreeByMemberId` | Fetch the gene tree containing an Ensembl member Stable ID | `species`, `id` |
| `genetreeByMemberSymbol` | Fetch the gene tree for a gene symbol in a species | `species`, `symbol` |
| `alignmentByRegion` | Fetch comparative genomic alignment for a region | `species`, `region` |
| `homologyById` | Retrieve orthologues/paralogues for a Stable ID | `species`, `id` |
| `homologyBySymbol` | Retrieve orthologues/paralogues for a gene symbol | `species`, `symbol` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `genetreeById` | Compara operation to execute. |
| `species` | `string` | Conditional | — | Species name/alias (e.g., `homo_sapiens`, `human`). Used by all operations except `genetreeById`. |
| `id` | `string` | Conditional | — | Ensembl Stable ID (e.g., `ENSGT00390000003602` or `ENSG00000157764`). Used by `genetreeById`, `genetreeByMemberId`, `homologyById`. |
| `symbol` | `string` | Conditional | — | Gene symbol (e.g., `BRCA2`). Used by `genetreeByMemberSymbol`, `homologyBySymbol`. |
| `region` | `string` | Conditional | — | Genomic region (e.g., `X:1000000..1000100:1`). Used by `alignmentByRegion`. |
| `aligned` | `boolean` | ❌ No | — | Return aligned sequences (`true`) or unaligned (`false`). |
| `cigarLine` | `boolean` | ❌ No | — | Return aligned sequence encoded in CIGAR format. |
| `clustersetId` | `string` | ❌ No | — | Name of the gene-tree resource (e.g., `"default"`). |
| `compara` | `string` | ❌ No | — | Name of the compara database to use (e.g., `vertebrates`). |
| `nhFormat` | `enum` | ❌ No | — | New Hampshire tree format (`full`, `display_label_composite`, `simple`, `species`, `species_short_name`, `ncbi_taxon`, `ncbi_name`, `njtree`, `phylip`). |
| `pruneSpecies` | `string` | ❌ No | — | Species name/alias for pruning gene trees. |
| `pruneTaxon` | `number` | ❌ No | — | Prune the gene tree by NCBI taxon ID. |
| `sequenceType` | `enum` | ❌ No | — | Sequence type to return (`none`, `cdna`, `protein`). |
| `compact` | `boolean` | ❌ No | — | Concatenate low-coverage species sequences (`EPO_LOW_COVERAGE`). |
| `displaySpeciesSet` | `string` | ❌ No | — | Subset of species in alignment to display. |
| `mask` | `enum` | ❌ No | — | Repeat masking (`hard` or `soft`) for `alignmentByRegion`. |
| `method` | `enum` | ❌ No | — | Alignment method (`EPO`, `EPO_LOW_COVERAGE`, `PECAN`, `LASTZ_NET`, `BLASTZ_NET`, `TRANSLATED_BLAT_NET`, `CACTUS_HAL`). |
| `speciesSet` | `string` | ❌ No | — | Species set for alignment. |
| `speciesSetGroup` | `string` | ❌ No | — | Species set group name for multiple alignments (e.g., `mammals`). |
| `format` | `enum` | ❌ No | — | Homology response layout (`full` or `condensed`). |
| `targetSpecies` | `string` | ❌ No | — | Filter homology by target species (e.g., `mus_musculus`). |
| `targetTaxon` | `number` | ❌ No | — | Filter homology by target NCBI taxon ID (e.g., `10090`). |
| `homologyType` | `enum` | ❌ No | — | Homology type (`orthologues`, `paralogues`, `projections`, `all`). |
| `dbType` | `string` | ❌ No | — | Database type other than `core`. |
| `externalDb` | `string` | ❌ No | — | Filter by external database. |
| `objectType` | `string` | ❌ No | — | Filter by feature type. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`homologyBySymbol`)

```json
{
  "operation": "homologyBySymbol",
  "species": "homo_sapiens",
  "symbol": "BRCA2",
  "homologyType": "orthologues",
  "targetSpecies": "mus_musculus",
  "format": "condensed"
}
```

### Example Output (`homologyBySymbol`)

```json
{
  "data": [
    {
      "id": "ENSG00000139618",
      "homologies": [
        {
          "type": "ortholog_one2one",
          "target": {
            "id": "ENSMUSG00000041147",
            "species": "mus_musculus"
          }
        }
      ]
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
title: Query Ensembl Compara homology and gene trees
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Compara** runs the selected comparative genomics query.
3. **Log** outputs the gene tree, alignment, or homology records.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `400 Bad Request` on `genetreeByMemberId` | Missing `species` or invalid `id` | Provide both `species` (e.g., `homo_sapiens`) and a valid Ensembl gene/protein ID. |
| Empty `alignments` array | `speciesSetGroup` or `method` not available for that species | Check supported compara methods and species sets with **Ensembl Information** (`infoComparaMethods` / `infoComparaSpeciesSets`). |
| Large payload / timeout | `full` format with `sequenceType = cdna` or `protein` | Use `format: "condensed"` and `sequenceType: "none"`, or filter with `targetSpecies`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Information](/docs/ensembl-info) – Discover available `compara` methods and species sets
- [Ensembl Lookup](/docs/ensembl-lookup) – Resolve gene symbols to Ensembl Stable IDs
- [Ensembl Sequence](/docs/ensembl-sequence) – Fetch sequences for orthologous genes
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Compara node |

<!-- /SECTION: changelog -->
