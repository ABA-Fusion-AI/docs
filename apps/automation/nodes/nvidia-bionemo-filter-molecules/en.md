---
node_id: "nvidia-bionemo-filter-molecules"
title: "BioNeMo: Filter Molecules"
description: "Filter molecules locally with RDKit: compute descriptors and apply property ranges, the Lipinski rule of five, a PAINS structural alert catalog and a BBB+ property heuristic."
category: "Healthcare & Life Sciences"
subcategory: "BioNeMo"
version: "1.0.0"
language: "en"
last_updated: "2026-12-09"
author: "Fusion Team"
tags:
  - healthcare
  - life-sciences
  - bionemo
  - nvidia
  - rdkit
  - cheminformatics
  - molecule-filtering
  - lipinski
  - pains
  - drug-discovery
related_nodes:
  - nvidia-bionemo-molmim-generate
  - nvidia-bionemo-genmol-generate
  - nvidia-bionemo-smiles-to-sdf
  - nvidia-bionemo-diffdock-dock
  - log
---

<!-- SECTION: header -->

# BioNeMo: Filter Molecules

> **Category:** Healthcare & Life Sciences | **Subcategory:** BioNeMo | **Type:** Action Node

Screen a list of SMILES molecules against drug-likeness criteria. The node computes RDKit descriptors for each molecule and marks it as passed or failed, listing exactly which filters it failed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->

## Overview

The **BioNeMo: Filter Molecules** node is typically placed after a generative node such as **MolMIM Generate** or **GenMol Generate** to keep only the molecules worth carrying forward.

Unlike the other BioNeMo nodes, it **runs locally and calls no API**. There is no `apiKey` or `baseUrl` to configure. It uses RDKit compiled to WebAssembly, which the host application must provide (see [Requirements](#requirements)).

For every molecule it parses the SMILES, computes 14 descriptors, then applies each filter you enabled. Every molecule appears in the output, whether it passed or not, together with its descriptors and the names of the filters it failed.

### Key Features

- **Local processing:** No network call, no API key, no per-request cost
- **14 RDKit descriptors:** Molecular weight, LogP, HBA, HBD, TPSA, heavy atoms, rotatable bonds, aromatic rings, atom counts (O, N, S, Cl, F) and formal charge
- **Custom property ranges:** Set a `[min, max]` range on any of 10 descriptors
- **Lipinski rule of five:** Optional drug-likeness check
- **PAINS alerts:** Optional screen against the 480 WEHI PAINS patterns shipped with RDKit
- **BBB+ heuristic:** Optional property screen aimed at blood-brain barrier penetration
- **Per-molecule reporting:** Each result lists its failed filters, so nothing is silently dropped
- **Error isolation:** An invalid SMILES is reported on its own row instead of failing the whole run

### Use Cases

- Keep only drug-like molecules from a generative chemistry run
- Flag molecules carrying known problematic substructures (PAINS)
- Pre-select candidates for docking to save compute
- Compute descriptors for a batch of molecules for reporting
- Screen a library for compounds with central nervous system potential

### Requirements

The host application must have **`@rdkit/rdkit@2026.3.6`** installed, including its `dist/RDKit_minimal.wasm` file. Without it, the node fails with an initialization error. There is no remote fallback.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->

## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `smiles_list` | `string[]` | ✅ Yes | — | Molecules to filter, as SMILES. At least one entry, and no empty or blank entries |
| `ligand_names` | `string[]` | ❌ No | `ligand_1`, `ligand_2`, … | Names for the molecules. If set, it must have **exactly the same length** as `smiles_list` |
| `mode` | `enum` | ❌ No | `standard` | `standard`, or `BBB+` to add the blood-brain barrier screen |
| `lipinski_rule` | `boolean` | ❌ No | `false` | Apply the Lipinski rule of five |
| `pains_filter` | `boolean` | ❌ No | `false` | Screen against the PAINS catalog |
| `logp_range` | `[number, number]` | ❌ No | — | Allowed LogP range |
| `hba_range` | `[number, number]` | ❌ No | — | Allowed hydrogen bond acceptor count |
| `hbd_range` | `[number, number]` | ❌ No | — | Allowed hydrogen bond donor count |
| `tpsa_range` | `[number, number]` | ❌ No | — | Allowed topological polar surface area (Å²) |
| `molecular_weight_range` | `[number, number]` | ❌ No | — | Allowed molecular weight (Da) |
| `nO_range` | `[number, number]` | ❌ No | — | Allowed number of oxygen atoms |
| `nN_range` | `[number, number]` | ❌ No | — | Allowed number of nitrogen atoms |
| `nS_range` | `[number, number]` | ❌ No | — | Allowed number of sulfur atoms |
| `nCl_range` | `[number, number]` | ❌ No | — | Allowed number of chlorine atoms |
| `nF_range` | `[number, number]` | ❌ No | — | Allowed number of fluorine atoms |

Every range is a two-number array `[min, max]`, with `min <= max`. Both bounds are **inclusive**. A range you leave unset is not applied.

> If no range is set and all three flags are off, every valid molecule passes. The node then just computes descriptors.

### Filters

#### Property Ranges

A molecule fails when a descriptor is below `min` or above `max`. The failure is reported under the parameter name, e.g. `logp_range`.

#### Lipinski Rule of Five (`lipinski_rule: true`)

Each breach is reported separately:

| Check | Fails when | Reported as |
|-------|-----------|-------------|
| Molecular weight | > 500 | `lipinski_molecular_weight` |
| LogP | > 5 | `lipinski_logp` |
| Hydrogen bond donors | > 5 | `lipinski_hbd` |
| Hydrogen bond acceptors | > 10 | `lipinski_hba` |

> The node fails a molecule on **any** breach. The original rule tolerates one.

#### BBB+ Mode (`mode: "BBB+"`)

Adds a property screen for blood-brain barrier penetration. Each limit is inclusive, and each breach is reported as `bbb_<descriptor>`:

| Descriptor | Allowed range |
|------------|---------------|
| `molecular_weight` | 0 – 450 |
| `logp` | 1 – 4 |
| `tpsa` | 0 – 90 |
| `hbd` | 0 – 3 |
| `hba` | 0 – 7 |
| `rotatable_bonds` | 0 – 8 |
| `formal_charge` | 0 (exactly) |

> This is a **property heuristic**, not a validated permeability model. Treat it as a first pass.

#### PAINS Filter (`pains_filter: true`)

Checks each molecule against the **480 WEHI PAINS patterns** from RDKit (Baell & Holloway, 2010). These flag substructures that frequently cause false positives in screening assays. Matching pattern names are listed in `pains_matches`, and the molecule fails with `pains_filter`.

### SMILES Format

- Use plain SMILES, e.g. `CC(=O)Oc1ccccc1C(=O)O`
- **No spaces inside the string**, so no trailing name, no CXSMILES annotation, no molblock or JSON
- Salts and multi-fragment SMILES are evaluated **as supplied**, with no neutralization or stripping. Descriptors cover the whole entry
- Wildcard atoms (`*`) are rejected: a concrete molecule is required

### Example Configuration

```json
{
  "smiles_list": [
    "CC(=O)Oc1ccccc1C(=O)O",
    "CC(C)Cc1ccc(cc1)C(C)C(=O)O",
    "CN1C=NC2=C1C(=O)N(C(=O)N2C)C",
    "CCCCCCCCCCCCCCCCCCCCCCCCCCCCCC"
  ],
  "ligand_names": ["aspirin", "ibuprofen", "caffeine", "triacontane"],
  "mode": "standard",
  "lipinski_rule": true,
  "pains_filter": true
}
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->

## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read: the molecules come from the `smiles_list` parameter |

> To filter molecules produced by an upstream node, map them into `smiles_list` with an expression or a **Function** node.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The filtering report (see below) |
| `error` | `Error` | Configuration error, or RDKit could not be initialized |

### Output Schema

| Field | Type | Description |
|-------|------|-------------|
| `source` | `string` | Always `"rdkit"` |
| `rdkit_version` | `string` | Version of the RDKit build used |
| `mode` | `string` | `standard` or `BBB+` |
| `bbb_criteria` | `object \| null` | The BBB+ thresholds applied, or `null` in standard mode |
| `pains_filter_applied` | `boolean` | Whether the PAINS screen ran |
| `total` | `number` | Number of molecules processed |
| `passed_count` | `number` | Molecules that passed every filter |
| `failed_count` | `number` | Molecules that failed at least one filter |
| `error_count` | `number` | Molecules that could not be processed |
| `results` | `array` | One entry per molecule, in input order |

#### `results[]` Entry

| Field | Type | Description |
|-------|------|-------------|
| `smiles` | `string` | The SMILES as supplied |
| `ligand_name` | `string` | The given name, or `ligand_<n>` |
| `passed` | `boolean` | `true` when `failed_filters` is empty |
| `failed_filters` | `string[]` | Names of the filters the molecule failed |
| `descriptors` | `object \| null` | The 14 computed descriptors, or `null` if parsing failed |
| `pains_matches` | `string[]` | Names of the matching PAINS patterns |
| `error` | `object` | Present only on failure: `{ code, message }`, where `code` is `invalid_smiles` or `processing_error` |

#### `descriptors`

`molecular_weight`, `logp`, `hba`, `hbd`, `tpsa`, `heavy_atoms`, `rotatable_bonds`, `aromatic_rings`, `nO`, `nN`, `nS`, `nCl`, `nF`, `formal_charge`.

Atom counts are taken from the parsed molecular graph, not from the SMILES text, so aromatic and bracketed atoms are counted correctly.

### Sample Output

```json
{
  "source": "rdkit",
  "rdkit_version": "2026.03.6",
  "mode": "standard",
  "bbb_criteria": null,
  "pains_filter_applied": true,
  "total": 2,
  "passed_count": 1,
  "failed_count": 1,
  "error_count": 0,
  "results": [
    {
      "smiles": "CC(=O)Oc1ccccc1C(=O)O",
      "ligand_name": "aspirin",
      "passed": true,
      "failed_filters": [],
      "descriptors": {
        "molecular_weight": 180.159,
        "logp": 1.3101,
        "hba": 3,
        "hbd": 1,
        "tpsa": 63.6,
        "heavy_atoms": 13,
        "rotatable_bonds": 2,
        "aromatic_rings": 1,
        "nO": 4,
        "nN": 0,
        "nS": 0,
        "nCl": 0,
        "nF": 0,
        "formal_charge": 0
      },
      "pains_matches": []
    },
    {
      "smiles": "CCCCCCCCCCCCCCCCCCCCCCCCCCCCCC",
      "ligand_name": "triacontane",
      "passed": false,
      "failed_filters": ["lipinski_logp"],
      "descriptors": { "...": "..." },
      "pains_matches": []
    }
  ]
}
```

> The descriptor values above are illustrative. Run the node once with a **Log** node to see the exact values from your RDKit build.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->

## Examples

### Example: Descriptors Only

No filter enabled, so every valid molecule passes and you get its descriptors.

```json
{
  "smiles_list": ["CC(=O)Oc1ccccc1C(=O)O", "CN1C=NC2=C1C(=O)N(C(=O)N2C)C"]
}
```

---

### Example: Drug-Likeness Screen

```json
{
  "smiles_list": ["CC(=O)Oc1ccccc1C(=O)O", "CC(C)Cc1ccc(cc1)C(C)C(=O)O"],
  "ligand_names": ["aspirin", "ibuprofen"],
  "lipinski_rule": true,
  "pains_filter": true
}
```

---

### Example: Custom Property Ranges

Keep only small, moderately lipophilic molecules with a limited polar surface.

```json
{
  "smiles_list": ["CC(=O)Oc1ccccc1C(=O)O"],
  "molecular_weight_range": [150, 400],
  "logp_range": [0, 3],
  "tpsa_range": [20, 90],
  "hbd_range": [0, 3]
}
```

---

### Example: CNS Candidate Screen

Combine the BBB+ heuristic with Lipinski and PAINS. A molecule must satisfy all of them.

```json
{
  "smiles_list": ["CN1C=NC2=C1C(=O)N(C(=O)N2C)C"],
  "ligand_names": ["caffeine"],
  "mode": "BBB+",
  "lipinski_rule": true,
  "pains_filter": true
}
```

---

### Example: Keep Only the Passing Molecules

Add a **Function** node after this one to extract the molecules that passed:

```javascript
input.results.filter(r => r.passed).map(r => r.smiles)
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->

## Workflow Integration

### Sample Workflow

The example workflow screens four known molecules (aspirin, ibuprofen, caffeine and triacontane) with Lipinski and PAINS, then logs the report.

```fusion-workflow
src: example.workflow.json
title: Filter molecules with RDKit descriptors, Lipinski and PAINS
```

### Common Patterns

- **Generate and screen:** BioNeMo: MolMIM Generate → Function (collect SMILES) → Filter Molecules → Log
- **Pre-docking triage:** Filter Molecules → Function (keep `passed`) → BioNeMo: DiffDock Dock
- **Prepare 3D files:** Filter Molecules → Function (keep `passed`) → BioNeMo: SMILES to SDF
- **Review report:** Filter Molecules → Function (build a summary) → Email / Slack

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->

## Troubleshooting

### Common Issues

#### `RDKit initialization failed. Install @rdkit/rdkit@2026.3.6 in the host application with its WASM asset.`

**Cause:** The RDKit package is missing from the host application, or its `RDKit_minimal.wasm` file isn't served.

**Solution:** Install `@rdkit/rdkit@2026.3.6` in the host application and make sure `dist/RDKit_minimal.wasm` ships with it. The node has no remote fallback.

#### `smiles_list must contain at least one non-empty SMILES string; blank entries are not allowed.`

**Cause:** `smiles_list` is empty, isn't an array, or contains an empty or whitespace-only entry.

**Solution:** Provide at least one SMILES and remove blank entries. When the list comes from an upstream node, filter out empty values first.

#### `ligand_names must be an array of strings with the same length as smiles_list.`

**Cause:** The two lists have different lengths.

**Solution:** Give exactly one name per molecule, or leave `ligand_names` empty to get the automatic `ligand_1`, `ligand_2`, … names.

#### `<name>_range must contain exactly two finite numbers [min, max] with min <= max.`

**Cause:** A range isn't a two-number array, holds a non-numeric value, or has `min` greater than `max`.

**Solution:** Write the range as `[min, max]`, e.g. `[150, 400]`.

#### A molecule is reported as `invalid_smiles`

**Cause:** The SMILES contains a space or an annotation, starts with `{`, uses wildcard atoms (`*`), or RDKit could not parse and sanitize it.

**Solution:** Pass a bare SMILES with no trailing name or annotation. A valid entry looks like `CC(=O)Oc1ccccc1C(=O)O`. Note that the molecule is reported on its own row and the rest of the batch still runs.

#### Everything passes unexpectedly

**Cause:** No filter is enabled. In `standard` mode with no range and both flags `false`, every valid molecule passes.

**Solution:** Enable `lipinski_rule`, `pains_filter`, `mode: "BBB+"`, or set at least one range.

### Error Codes

| Code | Where | Meaning |
|------|-------|---------|
| `invalid_smiles` | `results[].error.code` | The SMILES could not be parsed into a concrete molecule |
| `processing_error` | `results[].error.code` | Descriptor computation or PAINS matching failed for this molecule |

> Configuration errors and an RDKit initialization failure stop the whole run and go to the `error` output. A problem with a single molecule does not.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->

## Related

- [BioNeMo: MolMIM Generate](/docs/nvidia-bionemo-molmim-generate) - Generate property-optimized molecules to filter
- [BioNeMo: GenMol Generate](/docs/nvidia-bionemo-genmol-generate) - Fragment-based molecular generation
- [BioNeMo: SMILES to SDF](/docs/nvidia-bionemo-smiles-to-sdf) - Turn the molecules that passed into 3D structures
- [BioNeMo: DiffDock Dock](/docs/nvidia-bionemo-diffdock-dock) - Dock the selected ligands against a protein

### References

- Lipinski et al. (2001), *Advanced Drug Delivery Reviews* - Rule of five
- Baell & Holloway (2010), [doi:10.1021/jm901137j](https://doi.org/10.1021/jm901137j) - PAINS filters
- [RDKit documentation](https://www.rdkit.org/docs/)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-09 | Initial release |

<!-- /SECTION: changelog -->
