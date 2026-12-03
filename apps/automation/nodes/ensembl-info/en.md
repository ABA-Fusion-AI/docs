---
node_id: "ensembl-info"
title: "Ensembl Information"
description: "Retrieve Ensembl server status, species catalog, genome assemblies, biotypes, compara methods, and variation database metadata."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - metadata
  - assembly
  - species
related_nodes:
  - ensembl-lookup
  - ensembl-compara
  - ensembl-variation
  - log
---

<!-- SECTION: overview -->
# Ensembl Information

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query **Ensembl Info** REST endpoints without an API key to check server health (`infoPing`), Ensembl release versions (`infoData`, `infoSoftware`), available species (`infoSpecies`), genome assembly coordinates (`infoAssembly`, `infoAssemblyRegion`), biotypes (`infoBiotypes`), external databases (`infoExternalDbs`), compara methods (`infoComparaMethods`), and variation populations (`infoVariationPopulations`).

### Use Cases

- **Health & Version Checks:** Verify Ensembl REST API availability (`infoPing`) and current release number (`infoData`) before running batch jobs
- **Assembly & Chromosome Lookup:** Fetch chromosome lengths and karyotype bands for a species (`infoAssembly`, `infoAssemblyRegion`)
- **Parameter Discovery:** Discover valid `species`, `externalDb`, `compara` methods, and `populationName` values for other Ensembl nodes

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Uses the public Ensembl REST API.

### Operations

| Operation | Description | Key Parameters |
|-----------|-------------|----------------|
| `infoPing` | Check if the Ensembl REST server is alive | — |
| `infoRest` | Get current Ensembl REST API version | — |
| `infoSoftware` | Get current Ensembl software release version | — |
| `infoData` | Get current Ensembl data release versions | — |
| `infoSpecies` | List all available species and assemblies | `division`, `hideStrainInfo`, `strainCollection` |
| `infoAssembly` | List top-level sequence regions for a species | `species`, `bands` |
| `infoAssemblyRegion` | Get details for a specific chromosome/region | `species`, `regionName`, `bands` |
| `infoAnalysis` | List analyses for a species | `species` |
| `infoBiotypes` | List valid gene/transcript biotypes for a species | `species` |
| `infoExternalDbs` | List external databases linked to a species | `species`, `feature`, `filter` |
| `infoComparas` | List available compara databases | — |
| `infoComparaMethods` | List compara alignment/tree methods | `classParam` |
| `infoComparaSpeciesSets` | List species sets for a compara method | `methodParam` |
| `infoVariation` | List variation sources for a species | `species`, `filter` |
| `infoVariationPopulations` | List variation populations for a species | `species`, `filter` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `infoPing` | Metadata operation to run (15 operations supported). |
| `species` | `string` | Conditional | — | Species name/alias (e.g., `homo_sapiens`). Required for species-scoped operations (`infoAnalysis`, `infoAssembly`, `infoAssemblyRegion`, `infoBiotypes`, `infoExternalDbs`, `infoVariation`, `infoVariationPopulations`). |
| `regionName` | `string` | Conditional | — | Top-level sequence region name (e.g., `X`, `17`) for `infoAssemblyRegion`. |
| `bands` | `boolean` | ❌ No | — | Include karyotype band data (`infoAssembly`, `infoAssemblyRegion`). |
| `classParam` | `string` | ❌ No | — | Method class filter for `infoComparaMethods`. |
| `methodParam` | `string` | ❌ No | — | Compara method filter for `infoComparaSpeciesSets`. |
| `division` | `string` | ❌ No | — | Ensembl division filter (e.g., `EnsemblVertebrates`) for `infoSpecies`. |
| `hideStrainInfo` | `boolean` | ❌ No | — | Show/hide strain info in `infoSpecies`. |
| `strainCollection` | `string` | ❌ No | — | Filter by strain collection in `infoSpecies`. |
| `feature` | `string` | ❌ No | — | Filter external DBs by feature type (`infoExternalDbs`). |
| `filter` | `string` | ❌ No | — | Restrict search to a source or SQL-LIKE pattern (`infoExternalDbs`, `infoVariation`, `infoVariationPopulations`). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`infoAssemblyRegion`)

```json
{
  "operation": "infoAssemblyRegion",
  "species": "homo_sapiens",
  "regionName": "X",
  "bands": false
}
```

### Example Output (`infoAssemblyRegion`)

```json
{
  "coordinate_system": "chromosome",
  "length": 156040895,
  "is_chromosome": 1,
  "is_circular": 0
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Query Ensembl server and assembly metadata
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Information** queries `/info/*` metadata endpoints.
3. **Log** prints the server status, species list, or assembly details.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `species not found` | Incorrect species formatting | Use lowercase underscore format (e.g., `homo_sapiens`, `mus_musculus`) or run `infoSpecies` first. |
| Large response on `infoSpecies` | Unfiltered full species catalog | Pass `division` (e.g., `EnsemblVertebrates`) or `hideStrainInfo: true` to reduce payload size. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Compara](/docs/ensembl-compara) – Use compara methods and species sets in comparative queries
- [Ensembl Lookup](/docs/ensembl-lookup) – Look up genes and transcripts for a discovered species
- [Ensembl Variation](/docs/ensembl-variation) – Query variation data using discovered populations
- [Log](/docs/log) – Inspect workflow output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Information node |

<!-- /SECTION: changelog -->
