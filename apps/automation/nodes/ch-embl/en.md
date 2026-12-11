---
node_id: "ch-embl"
title: "ChEMBL"
description: "List bioactive molecules from the EBI ChEMBL database, optionally filtered by molecular weight, with pagination."
category: "Healthcare & Life Sciences"
subcategory: "Chemistry"
version: "2.0.0"
language: "en"
last_updated: "2026-12-11"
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
  - uni-prot-kb
  - nvidia-bionemo-filter-molecules
  - function
  - manual-trigger
---

<!-- SECTION: header -->
# ChEMBL

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Subcategory:** Chemistry&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

List molecules from the EBI [ChEMBL](https://www.ebi.ac.uk/chembl/) database, optionally narrowed to a molecular weight range. Each record comes back flattened, with its physicochemical properties, structures, clinical phase and approval data.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **ChEMBL** node calls one public EBI endpoint:

```text
GET https://www.ebi.ac.uk/chembl/api/data/molecule
```

No API key or account is needed. The node asks for a page of molecules, optionally filtered by **full molecular weight**, then flattens each record into a flat object with around 55 fields, filling in sensible defaults so a missing value never breaks a downstream node.

### Key Features

- **No authentication:** The EBI ChEMBL API is public and open
- **Molecular weight filter:** Set a lower bound, an upper bound, or both
- **Pagination:** `limit` and `offset` walk through the database
- **Flattened records:** Properties nested under `molecule_properties` are also lifted to the top level
- **Safe defaults:** Missing fields come back as `null`, `false`, `0` or `-1` rather than undefined
- **Built-in limits:** `limit` is capped at 1000 and every request times out after 30 seconds

### What This Node Does Not Do

It's worth being clear about the scope, which is narrower than the ChEMBL API as a whole:

- **No search by name, synonym or keyword.** There is no `query` parameter — you cannot look up "aspirin" by name.
- **No lookup by ChEMBL ID.** There is no way to fetch a single known compound.
- **No search by biological target.** Targets, mechanisms and bioactivity records aren't covered.
- **No XML or SDF output.** JSON is always requested, whatever `format` says.

For any of those, use an **HTTP Request** node against the [ChEMBL REST API](https://www.ebi.ac.uk/chembl/api/data/docs) directly.

### Use Cases

- Pull a weight-bounded slice of ChEMBL for screening or analysis
- Collect fragment-sized compounds (roughly 150–300 Da) for a fragment library
- Page through molecules to build a local dataset
- Feed compounds into a filtering or property-analysis step

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `molecule_properties__mw__gt` | `number` | ❌ No | `0` | Lower bound on full molecular weight in Daltons. Applied only when greater than `0` |
| `molecule_properties__mw__lt` | `number` | ❌ No | `0` | Upper bound on full molecular weight in Daltons. Applied only when greater than `0` |
| `limit` | `number` | ❌ No | `10` | Molecules per page. Clamped to 1–1000 |
| `offset` | `number` | ❌ No | `0` | How many molecules to skip. Negative values become `0` |
| `format` | `string` | ❌ No | `json` | **Accepted but ignored** — see the note below |

### Molecular Weight Filtering

Both bounds are applied only when **greater than zero**, so the default of `0` means "no bound". A negative value is ignored in the same way.

The bounds are sent to ChEMBL as `molecule_properties__full_mwt__gt` and `molecule_properties__full_mwt__lt`, which filter on the **full molecular weight** (`full_mwt`), the parent plus any salt — not the freebase weight.

> The two bounds aren't checked against each other. Setting a lower bound above the upper bound is accepted and simply returns no molecules.

### Pagination

| Value | Behaviour |
|-------|-----------|
| `limit` below 1 | Raised to `1` |
| `limit` above 1000 | Lowered to `1000` |
| `limit` not a number | Falls back to `10` |
| Fractional `limit` or `offset` | Rounded down |
| `offset` below 0 | Raised to `0` |

### The `format` Parameter Has No Effect

`format` exists in the node's settings but is **never used**. The request always asks for `format=json`, and the response is always the flattened JSON described below. Setting it to `xml` or `sdf` changes nothing.

> Treat this field as inactive. To get XML or SDF from ChEMBL, call the API with an **HTTP Request** node.

### Timeout

Every request is given **30 seconds**. This is not configurable.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Optional. An object from the previous node can override the parameters below |

#### Values Taken from the Input

When the incoming data is an **object**, these keys override the node's own settings. Each row lists the accepted names in priority order:

| Parameter | Accepted keys |
|-----------|---------------|
| `molecule_properties__mw__gt` | `molecule_properties__mw__gt`, `mw__gt`, `mw_gt` |
| `molecule_properties__mw__lt` | `molecule_properties__mw__lt`, `mw__lt`, `mw_lt` |
| `limit` | `limit` |
| `offset` | `offset` |
| `format` | `format` (still ignored) |

Values are converted to numbers. A value that isn't a number falls back: the weight bounds reset to `0` (no filter), while `limit` and `offset` keep whatever the node was configured with.

> Only an **object** input is read. A plain string or number is ignored, and the node's own settings are used.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result object described below |
| `error` | `Error` | A network, timeout or API failure |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | Always `true` when the node succeeds |
| `molecules` | `array` | The molecules on this page |
| `page_meta` | `object` | ChEMBL's paging metadata, including the real `total_count` |
| `total_molecules` | `number` | How many molecules are **on this page** |

> `total_molecules` counts the records returned in this page, **not** the total number of matches. For the true total, read `page_meta.total_count`.

### Molecule Fields

Each entry in `molecules` is flattened, with properties lifted out of `molecule_properties` to the top level as well. Notable fields:

| Field | Type | Description |
|-------|------|-------------|
| `molecule_chembl_id` | `string` | The ChEMBL identifier, e.g. `CHEMBL25` |
| `pref_name` | `string` | Preferred name, `null` if unnamed |
| `molecule_type` | `string` | e.g. `Small molecule`, `Protein` |
| `structure` | `object` | Structures: SMILES, InChI, InChIKey, molfile |
| `molecule_properties` | `object` | The full original property block |
| `max_phase` | `number` | Highest clinical phase reached, `4` meaning approved |
| `first_approval` | `number` | Year of first approval |
| `therapeutic_flag` | `boolean` | Whether it's a therapeutic agent |
| `withdrawn_flag` | `boolean` | Whether it was withdrawn |
| `atc_classifications` | `array` | ATC codes |
| `full_mwt` | `number` | Full molecular weight |
| `alogp` | `number` | Calculated logP |
| `psa` | `number` | Polar surface area |
| `hba` / `hbd` | `number` | Hydrogen bond acceptors / donors |
| `num_ro5_violations` | `number` | Lipinski rule-of-five violations |
| `qed_weighted` | `number` | Drug-likeness score (QED) |
| `rotatable_bonds` | `number` | Rotatable bond count |
| `aromatic_rings` | `number` | Aromatic ring count |
| `cx_logp` / `cx_logd` | `number` | ChemAxon logP / logD |

Around 55 fields are mapped in all. Missing values are filled with defaults: `null` for text and numbers, `false` for the route-of-administration flags, `0` for `black_box_warning` and `natural_product`, and `-1` for `first_in_class`, `chirality`, `prodrug`, `inorganic_flag` and `availability_type`.

> A `-1` means "not recorded in ChEMBL", not a real value. Check for it before using those fields in a comparison.

### Sample Output

```json
{
  "success": true,
  "molecules": [
    {
      "molecule_chembl_id": "CHEMBL25",
      "pref_name": "ASPIRIN",
      "molecule_type": "Small molecule",
      "max_phase": 4,
      "first_approval": 1950,
      "therapeutic_flag": true,
      "withdrawn_flag": false,
      "full_mwt": 180.16,
      "alogp": 1.31,
      "psa": 63.6,
      "hba": 3,
      "hbd": 1,
      "num_ro5_violations": 0,
      "qed_weighted": 0.55,
      "molecule_properties": { "full_mwt": "180.16", "alogp": "1.31" },
      "structure": {
        "canonical_smiles": "CC(=O)Oc1ccccc1C(=O)O",
        "standard_inchi_key": "BSYNRYMUTXBXSQ-UHFFFAOYSA-N"
      }
    }
  ],
  "page_meta": {
    "limit": 10,
    "offset": 0,
    "total_count": 2496335
  },
  "total_molecules": 10
}
```

> Values above are illustrative. Note that ChEMBL returns several numeric properties as **strings** inside `molecule_properties`; convert them before doing arithmetic.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: First Page, Default Settings

With nothing configured, the node returns the first 10 molecules with no weight filter.

```json
{}
```

---

### Example: Fragment-Sized Compounds

Molecules between 150 and 300 Da.

```json
{
  "molecule_properties__mw__gt": 150,
  "molecule_properties__mw__lt": 300,
  "limit": 50
}
```

---

### Example: Lower Bound Only

Leave the upper bound at `0` to apply no maximum.

```json
{
  "molecule_properties__mw__gt": 500,
  "limit": 25
}
```

---

### Example: Page Through Results

The third page of 100.

```json
{
  "limit": 100,
  "offset": 200
}
```

---

### Example: Bounds from the Previous Node

Leave the node's own fields empty and send an object. The short key names work too.

**Input:**
```json
{ "mw_gt": 200, "mw_lt": 400, "limit": 20 }
```

---

### Example: Keep Only Approved Drugs

Add a **Function** node after this one:

```javascript
input.molecules
  .filter(m => m.max_phase === 4 && !m.withdrawn_flag)
  .map(m => ({ id: m.molecule_chembl_id, name: m.pref_name }))
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

A Manual Trigger runs the node with its default settings, and the result goes to a Log node.

```fusion-workflow
src: example.workflow.json
title: List molecules from ChEMBL
```

### Common Patterns

- **Fragment library:** Manual Trigger → ChEMBL (150–300 Da) → Function (keep the SMILES) → Database
- **Property screen:** ChEMBL → BioNeMo: Filter Molecules (Lipinski, PAINS) → Report
- **Paged collection:** Loop over offsets → ChEMBL → Database
- **Approved-drug list:** ChEMBL → Function (filter on `max_phase: 4`) → CSV / Email

> Page sizes above a few hundred make for large payloads. Keep `limit` moderate and page with `offset` instead.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Every failure is reported as `ChEMBL search failed: <reason>`.

### Common Issues

#### `ChEMBL API request timed out after 30000ms. The EBI service may be slow or temporarily unavailable.`

**Cause:** EBI didn't answer within 30 seconds. A large `limit` makes this more likely.

**Solution:** Lower `limit` and page with `offset`. Check the [EBI service status](https://www.ebi.ac.uk/) and retry. The timeout isn't configurable.

#### `Failed to connect to ChEMBL API: <reason>`

**Cause:** The request never reached EBI — DNS, firewall, proxy or TLS.

**Solution:** Check that the Fusion server can reach `www.ebi.ac.uk` over HTTPS.

#### `ChEMBL API error (<status>): <detail>`

**Cause:** EBI rejected the request. A `400` usually means a malformed filter value; a `503` means the service is temporarily down.

**Solution:** Read the detail in the message, which is truncated to 300 characters. Check your weight values are plain numbers.

#### `Invalid response received from ChEMBL API: expected a valid JSON object`

**Cause:** The response wasn't JSON — often an EBI maintenance page.

**Solution:** Retry later and check the EBI service status.

#### An empty `molecules` array

**Cause:** Either nothing matched the weight range, or `offset` is past the end of the result set. Note that a lower bound above the upper bound always matches nothing, and the node won't warn you.

**Solution:** Widen the range, check the bounds are the right way round, and compare `offset` against `page_meta.total_count`.

#### `total_molecules` looks far too small

**Cause:** It counts the molecules on the current page, not the total matches — so it never exceeds `limit`.

**Solution:** Use `page_meta.total_count` for the true number.

#### I can't search by name or ChEMBL ID

**Cause:** The node offers no keyword, identifier or target search — only weight filtering and pagination.

**Solution:** Use an **HTTP Request** node against the [ChEMBL REST API](https://www.ebi.ac.uk/chembl/api/data/docs), which supports those lookups.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `ChEMBL API request timed out after 30000ms` | Slow response | Lower `limit`, retry |
| `Failed to connect to ChEMBL API` | Network problem | Check connectivity to `www.ebi.ac.uk` |
| `Failed to read ChEMBL API response` | The response body was unreadable | Retry |
| `ChEMBL API error (<status>)` | EBI rejected the request | Read the detail |
| `Invalid response received from ChEMBL API` | Not a JSON object | Retry later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [ChEBI](/docs/ch-ebi) - Chemical entities of biological interest
- [BioNeMo: Filter Molecules](../nvidia-bionemo-filter-molecules/en.md) - Screen the returned molecules on Lipinski, PAINS and property ranges
- [Function](/docs/function) - Filter or reshape the molecule list
- [HTTP Request](/docs/http-request) - Reach ChEMBL endpoints this node doesn't cover
- [ChEMBL API documentation](https://www.ebi.ac.uk/chembl/api/data/docs) - Full endpoint reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 2.0.0 | 2026-12-11 | Rewritten to match the implementation: molecular weight filtering and pagination only. Removed the previously documented `operation`, `query`, `chemblId` and `target` parameters, and the `xml`/`sdf` formats, none of which exist in the node |
| 1.0.0 | 2026-12-01 | Initial documentation |

<!-- /SECTION: changelog -->
