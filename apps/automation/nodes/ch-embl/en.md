---
node_id: "ch-embl"
title: "ChEMBL"
description: "Search bioactive molecules and drug-like compounds from the ChEMBL database by name, ChEMBL ID, biological target, or molecular weight."
category: "Healthcare & Life Sciences"
subcategory: "Chemistry"
version: "1.0.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - chembl
  - chemistry
  - cheminformatics
  - drug-discovery
  - bioactivity
  - molecules
  - pharmacology
  - life-sciences
related_nodes:
  - ch-ebi
  - cactus
  - clinical-trials-search
  - bio-api
  - uni-prot-kb
  - manual-trigger
---

<!-- SECTION: header -->
# ChEMBL

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Subcategory:** Chemistry&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search bioactive molecules and drug-like compounds from the EBI ChEMBL database by molecule name, ChEMBL ID, biological target, or molecular weight range.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **ChEMBL** node connects Fusion workflows directly to the public [EBI ChEMBL REST API](https://www.ebi.ac.uk/chembl/api/data) (`https://www.ebi.ac.uk/chembl/api/data`) with no API key or authentication required.

It provides normalized molecular records including physicochemical properties (`alogp`, `full_mwt`, `psa`, `qed_weighted`, `num_ro5_violations`), chemical structures (`canonical_smiles`, `molfile`, `standard_inchi`, `standard_inchi_key`), synonyms, clinical phase, and cross-references, as well as raw `xml` and `sdf` exports for cheminformatics pipelines.

### Key Features

- **Three Core Operations:** Search molecules by keyword and/or molecular weight (`searchMolecules`), retrieve a single compound (`getById`), or find compounds acting on a biological target (`searchByTarget`).
- **Target Resolution & Bioactivity Fallback:** Accepts either a target ChEMBL ID (e.g., `CHEMBL203`) or a gene/protein name (e.g., `EGFR`, prioritizing human `SINGLE PROTEIN` targets). Queries curated drug mechanisms first and automatically falls back to bioactivity records if no mechanisms exist.
- **Physicochemical Weight Filtering:** Filter molecule results by minimum (`molecule_properties__mw__gt`) and maximum (`molecule_properties__mw__lt`) full molecular weight in Daltons.
- **Multiple Output Formats:** Return normalized structured JSON (`json`) or raw ChEMBL structure/record formats (`xml`, `sdf`).
- **Dynamic Payload Overrides:** Incoming workflow payloads can supply or override parameters such as `operation`, `query`, `chemblId`, `target`, molecular weight bounds, `limit`, `offset`, and `format`.
- **Zero Authentication Required:** Uses the public EBI ChEMBL REST endpoints directly with a 30-second request timeout.

### Use Cases

- **Lead & Candidate Compound Lookup:** Retrieve standardized SMILES, InChIKey, and Lipinski Rule of Five metrics from compound names or ChEMBL identifiers.
- **Fragment & Drug-Likeness Screening:** Query ChEMBL molecules within specific molecular weight ranges (e.g., 150–200 Da for fragments or > 250 Da for lead-like compounds).
- **Target-Centric Drug Discovery:** Identify approved drugs or bioactive ligands associated with a protein target such as `EGFR` (`CHEMBL203`).
- **Structure File Export:** Download MDL SDF (`sdf`) or ChEMBL XML (`xml`) records for downstream modeling or archival.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Operations

The `operation` parameter defaults to `searchMolecules`.

| Operation | Purpose | Relevant Parameters |
|-----------|---------|---------------------|
| `searchMolecules` | Search compounds by name/synonym/keyword and/or filter by molecular weight | `query`, `molecule_properties__mw__gt`, `molecule_properties__mw__lt`, `limit`, `offset`, `format` |
| `getById` | Retrieve detailed data for a single compound by its ChEMBL ID | `chemblId`, `format` |
| `searchByTarget` | Find molecules acting on a biological target (by target ChEMBL ID or name/gene symbol) | `target`, `molecule_properties__mw__gt`, `molecule_properties__mw__lt`, `limit`, `offset`, `format` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ❌ No | `searchMolecules` | Operation to execute: `searchMolecules`, `getById`, or `searchByTarget`. |
| `query` | `string` | ❌ No | — | Molecule name, synonym, or keyword (e.g., `aspirin`, `imatinib`). Used by `searchMolecules`. If omitted, molecules are listed and optionally filtered by molecular weight. |
| `chemblId` | `string` | Conditional | — | ChEMBL molecule identifier (e.g., `CHEMBL25`). Required when `operation` is `getById`. Case-insensitive; trimmed and uppercased automatically. |
| `target` | `string` | Conditional | — | Target ChEMBL ID (e.g., `CHEMBL203`) or target name/gene symbol (e.g., `EGFR`). Required when `operation` is `searchByTarget`. |
| `molecule_properties__mw__gt` | `number` | ❌ No | — | Minimum full molecular weight (`full_mwt` in Da, must be `>= 0`). Available for `searchMolecules` and `searchByTarget`. Values `<= 0` apply no lower bound. |
| `molecule_properties__mw__lt` | `number` | ❌ No | — | Maximum full molecular weight (`full_mwt` in Da, must be `> 0` and greater than `molecule_properties__mw__gt`). Available for `searchMolecules` and `searchByTarget`. |
| `limit` | `number` | ❌ No | `10` | Maximum number of molecules to return (integer from `1` to `100`). Available for `searchMolecules` and `searchByTarget`. |
| `offset` | `number` | ❌ No | `0` | Pagination offset (non-negative integer `>= 0`). Available for `searchMolecules` and `searchByTarget`. |
| `format` | `enum` | ❌ No | `json` | Response format: `json` (normalized objects), `xml` (raw ChEMBL XML), or `sdf` (MDL Structure-Data File). |

### Behavior Notes

- **Target Resolution (`searchByTarget`):** If `target` matches `CHEMBL\d+`, the node queries mechanisms directly for that ID. Otherwise, it queries `/target/search.json` and selects the first `SINGLE PROTEIN` target for `Homo sapiens` (falling back to any `SINGLE PROTEIN`, then the first candidate).
- **Target Molecular Weight Filtering:** In `searchByTarget`, the node first collects up to `limit` unique molecule IDs from mechanisms (or up to `Math.min(limit * 3, 100)` bioactivity records capped to `limit` if no mechanisms exist) and then filters those IDs by molecular weight. Increase `limit` if strict weight filters return an empty list.
- **Weight Range Validation:** Negative lower bounds, non-positive upper bounds, or ranges where `molecule_properties__mw__gt >= molecule_properties__mw__lt` raise a `Validation Error` before sending a network request.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object \| unknown` | Optional incoming workflow payload. Matching properties dynamically override configured node parameters. |

#### Dynamic Input Mapping

When an object is passed into `input`, the node checks the following fields (taking precedence over static configuration):

| Parameter | Incoming `input` Fields (in priority order) |
|-----------|---------------------------------------------|
| `operation` | `input.operation` |
| `format` | `input.format` |
| `query` | `input.query`, `input.name` |
| `chemblId` | `input.chemblId`, `input.molecule_chembl_id` |
| `target` | `input.target`, `input.target_chembl_id` |
| `molecule_properties__mw__gt` | `input.molecule_properties__mw__gt`, `input.full_mwt__gt`, `input.mw__gt`, `input.mw_gt` |
| `molecule_properties__mw__lt` | `input.molecule_properties__mw__lt`, `input.full_mwt__lt`, `input.mw__lt`, `input.mw_lt` |
| `limit` | `input.limit` |
| `offset` | `input.offset` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Emitted when the request succeeds. Structure depends on `operation` and `format`. |
| `error` | Runtime error | Emitted on parameter validation failure, network timeout, or non-2xx ChEMBL API responses. |

### Output Schemas (`success`)

#### 1. `searchMolecules` (`format: "json"`)

```json
{
  "success": true,
  "molecules": [
    {
      "molecule_chembl_id": "CHEMBL25",
      "pref_name": "ASPIRIN",
      "molecule_type": "Small molecule",
      "molecule_properties": {
        "alogp": "1.31",
        "aromatic_rings": 1,
        "full_molformula": "C9H8O4",
        "full_mwt": "180.16",
        "hba": 3,
        "hbd": 1,
        "heavy_atoms": 13,
        "mw_freebase": "180.16",
        "num_ro5_violations": 0,
        "psa": "63.60",
        "qed_weighted": "0.55",
        "ro3_pass": "N",
        "rtb": 2
      },
      "structure_type": "MOL",
      "structure": {
        "canonical_smiles": "CC(=O)Oc1ccccc1C(=O)O",
        "molfile": "...",
        "standard_inchi": "InChI=1S/C9H8O4/c1-6(10)13-8-5-3-2-4-7(8)9(11)12/h2-5H,1H3,(H,11,12)",
        "standard_inchi_key": "BSYNRYMUTXBXSQ-UHFFFAOYSA-N"
      },
      "synonyms": [],
      "cross_references": [],
      "first_approval": 1950,
      "max_phase": "4.0",
      "full_mwt": "180.16"
    }
  ],
  "page_meta": {
    "limit": 3,
    "next": "/chembl/api/data/molecule/search.json?limit=3&offset=3&q=aspirin",
    "offset": 0,
    "previous": null,
    "total_count": 100
  },
  "total_molecules": 3
}
```

#### 2. `getById` (`format: "json"`)

Returns a single normalized `molecule` object instead of `molecules`:

```json
{
  "success": true,
  "molecule": {
    "molecule_chembl_id": "CHEMBL25",
    "pref_name": "ASPIRIN",
    "molecule_type": "Small molecule",
    "molecule_properties": {
      "full_molformula": "C9H8O4",
      "full_mwt": "180.16",
      "alogp": "1.31",
      "num_ro5_violations": 0
    },
    "structure_type": "MOL",
    "structure": {
      "canonical_smiles": "CC(=O)Oc1ccccc1C(=O)O",
      "standard_inchi_key": "BSYNRYMUTXBXSQ-UHFFFAOYSA-N"
    }
  }
}
```

#### 3. `searchByTarget` (`format: "json"`)

Includes resolved `target` metadata alongside `molecules`, `page_meta`, and `total_molecules`:

```json
{
  "success": true,
  "target": {
    "target_chembl_id": "CHEMBL203",
    "pref_name": "Epidermal growth factor receptor",
    "organism": "Homo sapiens",
    "target_type": "SINGLE PROTEIN"
  },
  "molecules": [
    {
      "molecule_chembl_id": "CHEMBL1079742",
      "pref_name": "ERLOTINIB HYDROCHLORIDE",
      "molecule_type": "Small molecule",
      "full_mwt": "429.90"
    }
  ],
  "page_meta": {
    "limit": 3,
    "next": null,
    "offset": 0,
    "previous": null,
    "total_count": 3
  },
  "total_molecules": 3
}
```

> **Note:** When no matching target or compounds are found, the node returns `{ "success": true, "target": null, "molecules": [], "total_molecules": 0 }` (or `{ "target": { "target_chembl_id": "..." }, "molecules": [], "total_molecules": 0 }`) rather than throwing an error. Biologics such as antibodies return `"structure_type": "SEQ"` and `"structure": null`.

#### 4. Non-JSON Formats (`format: "xml"` or `"sdf"`)

```json
{
  "success": true,
  "format": "sdf",
  "content": "\n     RDKit          2D\n..."
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

The example workflow connects **Manual Trigger → ChEMBL → Log**. It queries molecules with a molecular weight between `150` and `200` Da (`limit: 3`) in `json` format and sends the results to **Log**.

```fusion-workflow
src: example.workflow.json
title: Search ChEMBL molecules by molecular weight
```

### Common Implementation Patterns

#### Pattern 1: Target-to-Drug Discovery Pipeline
1. Trigger a workflow with a gene symbol such as `EGFR` or target ID `CHEMBL203`.
2. Run **ChEMBL** with `operation: "searchByTarget"`, `target: "{{input.target}}"`, and `limit: 10`.
3. Iterate over `molecules` using a loop node or filter by `max_phase` and `num_ro5_violations`.

#### Pattern 2: Compound Structure & Property Enrichment
1. Supply compound identifiers (`CHEMBL25`, etc.) or names from upstream data.
2. Run **ChEMBL** with `operation: "getById"` or `operation: "searchMolecules"`.
3. Pass `molecule.structure.canonical_smiles` to downstream cheminformatics nodes such as **Cactus NCI** for additional descriptor resolution.

#### Pattern 3: SDF Structure Export
1. Set `operation: "getById"`, `chemblId: "CHEMBL25"`, and `format: "sdf"`.
2. Write or forward the returned `content` string as a `.sdf` molecule structure file.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Validation Error: 'chemblId' is required for 'getById'.`
- **Cause:** `operation` is set to `getById`, but `chemblId` was left empty and no `chemblId` or `molecule_chembl_id` field was supplied in `input`.
- **Solution:** Provide a valid ChEMBL ID such as `CHEMBL25`.

#### `Validation Error: Impossible molecular weight range (min X must be less than max Y).`
- **Cause:** `molecule_properties__mw__gt` is greater than or equal to `molecule_properties__mw__lt`.
- **Solution:** Ensure the minimum molecular weight (`mw__gt`) is strictly less than the maximum (`mw__lt`).

#### `ChEMBL search failed: ChEMBL API error (404)`
- **Cause:** The supplied `chemblId` (e.g., `CHEMBL999999999`) or target ID does not exist in ChEMBL.
- **Solution:** Verify the identifier spelling or search by compound/target name first using `searchMolecules` or `searchByTarget`.

#### `searchByTarget` returns an empty `molecules` array when using a molecular weight filter
- **Cause:** `searchByTarget` retrieves the first `limit` molecule IDs from ChEMBL mechanisms/activities and then applies the molecular weight filter to that subset.
- **Solution:** Increase `limit` (up to `100`) or remove the weight bounds to inspect all candidate ligands first.

### Error Reference

| Error Message | Cause | Resolution |
|---------------|-------|------------|
| `Validation Error: 'chemblId' is required for 'getById'.` | Missing `chemblId` for `getById` | Supply a valid ChEMBL molecule ID (e.g., `CHEMBL25`). |
| `Validation Error: 'target' is required for 'searchByTarget'.` | Missing `target` for `searchByTarget` | Supply a target ChEMBL ID or gene symbol (e.g., `EGFR`). |
| `Validation Error: 'limit' cannot exceed 100 to prevent oversized payloads` | `limit` > 100 | Set `limit` to an integer between `1` and `100`. |
| `Validation Error: Impossible molecular weight range` | `mw__gt >= mw__lt` | Set `molecule_properties__mw__gt` lower than `molecule_properties__mw__lt`. |
| `ChEMBL search failed: ChEMBL API error (404)` | Unknown ChEMBL molecule/resource ID | Confirm the ChEMBL ID exists in the ChEMBL database. |
| `ChEMBL search failed: ChEMBL API request timed out after 30000ms` | EBI ChEMBL API slow or unavailable | Retry the execution or reduce `limit`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [ChEBI](/docs/ch-ebi) – Query Chemical Entities of Biological Interest, ontologies, and structure calculations
- [Cactus NCI](/docs/cactus) – Convert chemical names, SMILES, InChI, CAS numbers, and molecular properties
- [Clinical Trials Search](/docs/clinical-trials-search) – Search ClinicalTrials.gov studies for drugs and conditions
- [BioAPI](/docs/bio-api) – Query biological databases and gene/protein identifiers
- [UniProtKB](/docs/uni-prot-kb) – Retrieve protein sequences and functional annotations

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-01 | Initial documentation for ChEMBL (`ch-embl`) covering `searchMolecules`, `getById`, `searchByTarget`, molecular weight filtering, `json`/`xml`/`sdf` formats, dynamic input overrides, and example workflow. |

<!-- /SECTION: changelog -->
