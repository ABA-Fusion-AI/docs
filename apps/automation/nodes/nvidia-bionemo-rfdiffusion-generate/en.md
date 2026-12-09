---
node_id: "nvidia-bionemo-rfdiffusion-generate"
title: "BioNeMo: RFdiffusion Generate"
description: "Design protein backbones and binders with RFdiffusion, using contigs to describe the regions to generate and an optional target PDB with hotspot residues."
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
  - rfdiffusion
  - protein-design
  - binder-design
  - diffusion
  - bioinformatics
related_nodes:
  - nvidia-bionemo-proteinmpnn-design
  - nvidia-bionemo-alphafold2-predict
  - nvidia-bionemo-openfold2-predict
  - nvidia-bionemo-esmfold-predict
  - log
---

<!-- SECTION: header -->

# BioNeMo: RFdiffusion Generate

> **Category:** Healthcare & Life Sciences | **Subcategory:** BioNeMo | **Type:** Action Node

Generate new protein backbone structures with RFdiffusion, hosted on NVIDIA BioNeMo. Describe what to build with a **contigs** string, and optionally supply a target protein (PDB) with **hotspot residues** to design a binder against it.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->

## Overview

The **BioNeMo: RFdiffusion Generate** node sends a design request to:

```text
POST https://health.api.nvidia.com/v1/biology/ipd/rfdiffusion/generate
```

RFdiffusion is a diffusion model that builds protein **backbones** (the chain of atoms, without side chains or a sequence). The usual next step is to design a sequence for that backbone with **ProteinMPNN**, then check it folds as intended with **AlphaFold2** or **ESMFold**.

Before sending the request, the node validates your PDB locally: it checks the coordinate records are well formed and that every residue referenced by your contigs and hotspots actually exists in the file. This catches a truncated or mismatched PDB before you spend an API call on it.

### Key Features

- **Contig-driven design:** One string describes which target regions to keep and which new segments to generate
- **Binder design:** Supply a target PDB and hotspot residues to design a binder against a specific surface
- **Flexible PDB input:** Accepts pasted PDB text, an uploaded file, raw bytes, base64 or a data URI, an NVIDIA asset ID, or a PDB coming from the previous node
- **Local validation:** Rejects a malformed or truncated PDB, and residue references that don't exist, before calling the API
- **Reproducible runs:** Set `random_seed` to get the same design again
- **Speed control:** Lower `diffusion_steps` for faster drafts, raise it for better quality
- **Automatic polling:** Handles long-running NVIDIA jobs without extra nodes

### Use Cases

- Design a binder against a therapeutic target protein
- Generate new protein scaffolds without a template (unconditional design)
- Build a scaffold around a functional motif you want to keep
- Produce several backbone candidates by varying the random seed
- Start a design pipeline that continues with ProteinMPNN and structure prediction

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->

## Configuration

### Connection Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | `""` | NVIDIA API key (`nvapi-...`). Get one at [build.nvidia.com](https://build.nvidia.com). Supports expressions |
| `baseUrl` | `string` | ❌ No | `https://health.api.nvidia.com/v1` | NVIDIA API base URL. Change it only for a self-hosted NIM. Supports expressions |
| `pollSeconds` | `integer` | ❌ No | `1` | Seconds NVIDIA waits before returning `202`, sent as the `NVCF-POLL-SECONDS` header (1–300). Also sets the interval between status checks, clamped to 1–10 seconds |
| `timeout` | `number` | ❌ No | `600` | Maximum time in seconds (30–3600) |

### Design Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `contigs` | `string` | ✅ Yes | — | Describes the regions to keep and to generate (see [Contigs](#contigs)). Must not be empty |
| `input_pdb` | `string` | ❌ No | — | The target structure as complete multiline PDB text. Fixed-width columns are preserved. Supports expressions |
| `input_pdb_file` | `file` | ❌ No | — | An uploaded `.pdb` file or a workflow file object. Supports expressions |
| `input_pdb_asset` | `string` | ❌ No | — | ID of a PDB already uploaded to NVIDIA as an asset |
| `hotspot_res` | `string[]` | ❌ No | — | Target residues the binder should contact, e.g. `["A44", "A48", "A68"]` |
| `diffusion_steps` | `integer` | ❌ No | NVIDIA default | Number of diffusion steps (1–200). Fewer is faster, more is usually better |
| `random_seed` | `integer` | ❌ No | random | Seed for a reproducible design |

### Where the PDB Comes From

The node looks for the structure in this order, and uses the **first** one it finds:

1. The `input_pdb` parameter (pasted text)
2. The `input_pdb_file` parameter (uploaded file or file object)
3. **The incoming data from the previous node**
4. The `input_pdb_asset` parameter (used only when none of the above provided a structure)

If none of them yields a structure, the node fails with:

```text
RFdiffusion requires input_pdb, an uploaded .pdb file, workflow PDB input, or input_pdb_asset.
```

> For **unconditional design** (no target), there is currently no way to run without a structure: a PDB or an asset ID is always required.

The node accepts the structure in many shapes: plain PDB text, a `Buffer` or byte array, a base64 string, a `data:` URI, or an object carrying the content under `input_pdb`, `pdb`, `content`, `text`, `body`, `data_base64`, `base64`, `contentBase64`, `file`, `data` or `document`. Nested objects are searched too.

### Contigs

The contigs string tells RFdiffusion what to build. Segments are separated by `/` or spaces.

| Segment | Meaning |
|---------|---------|
| `A1-76` | Keep residues 1 to 76 of chain A from the input PDB |
| `40-60` | Generate a new segment of 40 to 60 residues (RFdiffusion picks the length) |
| `0` | Chain break, separating the target from the designed chain |

**Example:** `A1-76/0 40-60` keeps chain A residues 1–76 as the target, then designs a new chain of 40 to 60 residues.

> Every `<chain><number>` reference in contigs must exist in the PDB. The node checks this before sending the request.

### Hotspot Residues

Hotspots tell RFdiffusion which part of the target surface the new binder should touch. Each entry is a chain letter followed by a residue number, e.g. `A44`. Anything else is rejected:

```text
Invalid hotspot residue "44"; expected a value such as A30.
```

Pick residues that sit in the binding site you're targeting. Three to six hotspots is a common choice.

### API Key and Secrets

Store the NVIDIA API key in Fusion's secret management and reference it from the `apiKey` field.

> ⚠️ **Never save a real API key inside a workflow file.** Exported workflow JSON is often committed to Git, where a key becomes readable by anyone with repository access. Use a secret reference, or the placeholder `<NVIDIA_API_KEY>` in shared examples.

### Request Sent to NVIDIA

The node sends only the fields that are set:

```json
{
  "contigs": "A1-76/0 40-60",
  "input_pdb": "ATOM      1  N   MET A   1      27.340  24.430   2.614...",
  "hotspot_res": ["A44", "A48", "A68"],
  "diffusion_steps": 15,
  "random_seed": 42
}
```

`hotspot_res` is omitted when empty, `diffusion_steps` when unset or `0`, and `random_seed` when unset.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->

## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string \| object \| Buffer` | Optional. Used as the PDB source when `input_pdb` and `input_pdb_file` are both empty. Can be PDB text, a file object, bytes or base64 |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The RFdiffusion response from NVIDIA, returned as-is. It contains the designed backbone in PDB format |
| `error` | `Error` | Invalid PDB, invalid hotspot, missing structure, missing API key, or an API, timeout or network error |

### Response Format

The JSON response is returned exactly as NVIDIA sends it, typically with the generated backbone as PDB text. A non-JSON response (such as a file) comes back as:

```json
{
  "filename": "result.pdb",
  "content_type": "chemical/x-pdb",
  "size_bytes": 45231,
  "data_base64": "QVRPTSAgICAgIDEg...",
  "headers": { "...": "..." }
}
```

> Connect a **Log** node the first time to see the exact shape before mapping fields downstream.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->

## Examples

### Example: Binder Design Against a Target

Keep chain A residues 1–76 as the target, design a new 40–60 residue binder, and steer it towards three hotspot residues.

```json
{
  "apiKey": "<NVIDIA_API_KEY>",
  "contigs": "A1-76/0 40-60",
  "input_pdb": "ATOM      1  N   MET A   1      27.340  24.430   2.614  1.00  9.67           N\n...",
  "hotspot_res": ["A44", "A48", "A68"],
  "diffusion_steps": 15
}
```

---

### Example: Reproducible Design

Add a seed so the same request always returns the same backbone.

```json
{
  "apiKey": "<NVIDIA_API_KEY>",
  "contigs": "A1-76/0 40-60",
  "input_pdb": "{{input.pdb}}",
  "hotspot_res": ["A44", "A48"],
  "diffusion_steps": 50,
  "random_seed": 42
}
```

---

### Example: PDB from the Previous Node

Leave `input_pdb` and `input_pdb_file` empty, and the node reads the structure from the incoming data. This works with a node that downloads a PDB file, since text, bytes and base64 are all accepted.

```json
{
  "apiKey": "<NVIDIA_API_KEY>",
  "contigs": "A1-76/0 40-60",
  "hotspot_res": ["A44"]
}
```

---

### Example: Using an NVIDIA Asset

When the PDB has already been uploaded to NVIDIA, reference it by ID instead of sending it each time.

```json
{
  "apiKey": "<NVIDIA_API_KEY>",
  "contigs": "A1-76/0 40-60",
  "input_pdb_asset": "a1b2c3d4-0000-0000-0000-abcdef123456"
}
```

> The asset is used only when no PDB text, file or workflow input was found.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->

## Workflow Integration

### Sample Workflow

The example workflow designs a 40–60 residue binder against a 76-residue target chain, with three hotspot residues and 15 diffusion steps, then logs the result.

```fusion-workflow
src: example.workflow.json
title: Design a protein binder with BioNeMo RFdiffusion
```

### Common Patterns

- **Full design pipeline:** RFdiffusion Generate → BioNeMo: ProteinMPNN Design → BioNeMo: AlphaFold2 Predict → Log
- **Backbone then sequence:** RFdiffusion Generate → ProteinMPNN Design (give the backbone a sequence)
- **Fetch and design:** HTTP Request (download a PDB from the RCSB) → RFdiffusion Generate
- **Several candidates:** Loop over seeds → RFdiffusion Generate → collect the designs
- **Error handling:** RFdiffusion Generate `error` output → Notification (Slack / Email)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->

## Troubleshooting

### Common Issues

#### `RFdiffusion requires input_pdb, an uploaded .pdb file, workflow PDB input, or input_pdb_asset.`

**Cause:** No structure was found in any of the four sources.

**Solution:** Paste the PDB into `input_pdb`, upload a file, connect a node that sends one, or set `input_pdb_asset`.

#### `Invalid PDB input: no ATOM or HETATM records were found.`

**Cause:** The content isn't a PDB file, or it only has header lines.

**Solution:** Supply a complete PDB with coordinate records. Lines must start with `ATOM  ` or `HETATM`.

#### `Invalid or truncated PDB input: a coordinate record ends before the XYZ columns.`

**Cause:** A coordinate line is shorter than 54 characters, usually because the file was trimmed, reformatted or had its whitespace collapsed.

**Solution:** Use the original file. PDB is a fixed-width format, so columns and trailing spaces matter. Avoid any step that trims lines.

#### `Invalid PDB input: a coordinate record does not follow the fixed-column PDB format.`

**Cause:** The residue number or the X/Y/Z coordinates aren't in the expected columns.

**Solution:** Check the file against the PDB specification. A file converted from another format may have shifted columns.

#### `Invalid PDB input: residue A44 referenced by hotspot A44 is not present.`

**Cause:** A residue named in `contigs` or `hotspot_res` doesn't exist in the PDB. The chain letter may be wrong, or the file may be truncated.

**Solution:** Open the PDB and check the chain identifiers and residue numbers. Note that the numbering in the file is what counts, and it doesn't always start at 1.

#### `Invalid hotspot residue "44"; expected a value such as A30.`

**Cause:** A hotspot is missing its chain letter, or has extra characters.

**Solution:** Write each hotspot as a chain letter followed by a residue number, e.g. `A44`.

#### `Invalid contigs segment A80-60: the residue range is reversed.`

**Cause:** A range has its end before its start.

**Solution:** Write ranges low to high, e.g. `A60-80`.

#### `Request timeout after N seconds`

**Cause:** The design took longer than `timeout`. More diffusion steps and longer designs take longer.

**Solution:** Increase `timeout` (up to `3600`), or lower `diffusion_steps`.

### Error Codes

| HTTP Code | Message | Solution |
|-----------|---------|----------|
| `401` | Authentication failed. Please verify your NVIDIA API key is correct | Check or regenerate the API key |
| `404` | Endpoint not found | Check `baseUrl` (default `https://health.api.nvidia.com/v1`) |
| `422` | Invalid request parameters (422) | Usually an invalid contigs string. Check the error details |
| `429` | Rate limit exceeded. Please wait before retrying | Wait, or reduce how often the workflow runs |
| — | NVIDIA API connection error | Check network access to `health.api.nvidia.com` and `api.nvcf.nvidia.com` |

All API errors start with `NVIDIA BioNeMo API error (Status: <code>)`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->

## Related

- [BioNeMo: ProteinMPNN Design](/docs/nvidia-bionemo-proteinmpnn-design) - Design a sequence for the generated backbone
- [BioNeMo: AlphaFold2 Predict](/docs/nvidia-bionemo-alphafold2-predict) - Check that the designed sequence folds as intended
- [BioNeMo: ESMFold Predict](/docs/nvidia-bionemo-esmfold-predict) - Faster fold check for design screening
- [NVIDIA RFdiffusion API reference](https://docs.api.nvidia.com/nim/reference/ipd-rfdiffusion-infer) - Full parameter documentation

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-09 | Initial release |

<!-- /SECTION: changelog -->
