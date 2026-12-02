---
node_id: "cactus"
title: "Cactus NCI"
description: "Resolve chemical identifiers, molecular properties, 2D/3D structure files (SDF), and PNG structure images via the NCI Cactus Chemical Identifier Resolver."
category: "healthcare-and-life-sciences"
subcategory: "cheminformatics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-02"
author: "Fusion Team"
tags:
  - cactus
  - nci
  - cheminformatics
  - smiles
  - inchi
  - sdf
  - chemistry
related_nodes:
  - function
  - if
  - http-request
  - log
---

<!-- SECTION: overview -->
# Cactus NCI

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query the **NCI Cactus Chemical Identifier Resolver** (`https://cactus.nci.nih.gov/chemical/structure`) without an API key to convert between chemical identifiers (common names, SMILES, InChI, InChIKey, IUPAC, CAS), compute molecular properties and descriptor counts, download 3D SDF structure files, and render 2D PNG molecular images.

### Use Cases

- **Identifier Standardization:** Convert common drug names (`aspirin`), SMILES (`CC(=O)Oc1ccccc1C(O)=O`), or InChI strings into `stdinchikey`, `stdinchi`, `iupac_name`, or `cas` numbers
- **Physicochemical Profiling:** Retrieve `mw` (molecular weight), `formula`, `h_bond_donor_count`, `h_bond_acceptor_count`, `rule_of_5_violation_count`, `rotor_count`, and `ring_count`
- **Structure & Image Generation:** Export 3D `structure.sdf` files (`file?format=sdf`) or base64-encoded PNG depictions (`image`) for downstream cheminformatics pipelines

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `structure` | `string` | Conditional | — | Chemical identifier (e.g., `aspirin`, SMILES, InChI, InChIKey, or CAS number). Required unless supplied by upstream `input`. Supports expressions. |
| `method` | `enum` | ✅ Yes | `smiles` | Resolver method to execute (see **Supported Methods** below). |

### Supported Methods

| Group | Methods |
|-------|---------|
| **Identifiers** | `smiles`, `stdinchikey`, `stdinchi`, `ficts`, `ficus`, `uuuuu`, `hashisy`, `names`, `iupac_name`, `cas` |
| **Properties & Counts** | `mw`, `formula`, `h_bond_donor_count`, `h_bond_acceptor_count`, `h_bond_center_count`, `rule_of_5_violation_count`, `rotor_count`, `effective_rotor_count`, `ring_count`, `ringsys_count` |
| **Files & Images** | `file?format=sdf` (returns `structure.sdf`), `image` (returns base64 `structure.png`), `twirl` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string \| object` | Optional dynamic identifier when `structure` is left empty.<br>‑ **String:** Used directly as `structure`.<br>‑ **Object:** Reads the first non-empty key from `structure`, `name`, `smiles`, `inchi`, `inchikey`, `cas`, `id`, or `identifier`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Resolved chemical data (`data` string, plus `contentType`/`fileName` for `file?format=sdf`, and `encoding: "base64"`/`contentType: "image/png"`/`fileName: "structure.png"` for `image`) |
| `error` | `Error` | Emitted on invalid/empty `structure`, control characters, URL dot segments (`.`/`..`), or Cactus API errors (`404`/`500`) |

### Output Examples (`success`)

**Text / Property (`formula` or `smiles`):**
```json
{
  "data": "C9H8O4"
}
```

**Structure File (`file?format=sdf`):**
```json
{
  "data": "C8H10N4O2\nNCtclcactv...\nM  END\n$$$$\n",
  "contentType": "chemical/x-mdl-sdfile",
  "fileName": "structure.sdf"
}
```

**Image (`image`):**
```json
{
  "data": "iVBORw0KGgoAAAANSUhEUgAA...",
  "encoding": "base64",
  "contentType": "image/png",
  "fileName": "structure.png"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Resolve molecular formula from an InChI string via Cactus NCI
```

### How It Works

1. **Manual Trigger** starts the workflow.
2. **Cactus NCI** sends the slash-encoded InChI string (`InChI=1S/C9H8O4/...`) with `method: "formula"` to Cactus NCI.
3. **Log** prints `{ "data": "C9H8O4" }`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Cactus API error [500]: <h1>Page not found (404)</h1>`

**Cause:** Cactus NCI could not resolve the provided `structure` identifier (unknown name, typo in SMILES/InChI, or unsupported query).

**Solution:** Verify the chemical name, SMILES, InChI, or CAS number and retry.

#### `structure is required and must be a non-empty string chemical identifier`

**Cause:** Neither the `structure` parameter nor an upstream `input` string/object key (`structure`, `name`, `smiles`, `inchi`, `inchikey`, `cas`, `id`, `identifier`) was provided.

**Solution:** Enter a `structure` value or connect an upstream node supplying one of the supported keys.

### Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `structure is required...` | Missing `structure` parameter and upstream input | Provide a chemical name, SMILES, InChI, or CAS number |
| `structure must not contain URL dot segments` | Identifier contains `.` or `..` path segments | Remove invalid dot segments from `structure` |
| `Cactus API error [404/500]` | Unknown chemical identifier or temporary NCI server issue | Verify the identifier or retry |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) – Parse SDF files or extract fields from chemical records
- [If](/docs/if) – Filter molecules by `mw` or `rule_of_5_violation_count`
- [HTTP Request](/docs/http-request) – Query PubChem or ChEMBL alongside Cactus NCI
- [Log](/docs/log) – Inspect resolved SMILES, formulas, and SDF outputs

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-02 | Updated documentation covering all 23 Cactus NCI methods, InChI slash encoding, SDF/PNG outputs, and example workflow |

<!-- /SECTION: changelog -->
