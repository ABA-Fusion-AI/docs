---
node_id: "nvidia-bionemo-alphafold2-predict"
title: "BioNeMo: AlphaFold2 Predict"
description: "High-accuracy protein structure prediction from an amino acid sequence using NVIDIA BioNeMo AlphaFold2, with built-in MSA generation."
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
  - alphafold2
  - protein-structure
  - protein-folding
  - msa
  - bioinformatics
related_nodes:
  - nvidia-bionemo-alphafold2-multimer
  - nvidia-bionemo-openfold2-predict
  - nvidia-bionemo-openfold3-predict
  - nvidia-bionemo-esmfold-predict
  - nvidia-bionemo-msa-search
  - log
---

<!-- SECTION: header -->

# BioNeMo: AlphaFold2 Predict

> **Category:** Healthcare & Life Sciences | **Subcategory:** BioNeMo | **Type:** Action Node

Predict the 3D structure of a single protein chain from its amino acid sequence with DeepMind's AlphaFold2, hosted on NVIDIA BioNeMo. The service builds the multiple sequence alignment (MSA) for you. A prediction usually takes **1 to 10 minutes**, depending on the sequence length.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->

## Overview

The **BioNeMo: AlphaFold2 Predict** node sends a protein sequence to the NVIDIA AlphaFold2 endpoint:

```text
POST https://health.api.nvidia.com/v1/protein-structure/alphafold2/predict-structure-from-sequence
```

AlphaFold2 searches sequence databases to build an MSA, runs up to five AlphaFold2 models, and returns the predicted structures. Long jobs run asynchronously: when NVIDIA replies `202 Accepted`, the node polls the NVIDIA job status endpoint until the result is ready or the timeout is reached. The result is then sent to the `success` output.

### Key Features

- **High-accuracy folding:** AlphaFold2 structure prediction for a single protein chain (monomer)
- **Built-in MSA generation:** Choose the databases, the search algorithm (`jackhmmer` or `mmseqs2`), the E-value, the bit score and the number of iterations
- **Model selection:** Run any combination of the five AlphaFold2 models (`1` to `5`)
- **Optional relaxation:** Refine predicted structures with Amber relaxation
- **Template control:** Skip the structural template search for faster or template-free runs
- **Automatic polling:** Handles long-running NVIDIA jobs (`202` responses) without extra nodes
- **Clear errors:** Authentication, validation (`422`), rate-limit (`429`), timeout and network errors are sent to the `error` output with a readable message

### Use Cases

- Predict the structure of a newly discovered or designed protein
- Generate structures for docking, visualization or structural analysis
- Compare predictions across the five AlphaFold2 models
- Validate designs from protein-design nodes (e.g. ProteinMPNN) by refolding them
- Add structure prediction to automated bioinformatics pipelines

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
| `timeout` | `number` | ❌ No | `600` | Maximum time in seconds (30–3600). Applies to the initial request and again to polling |

### Prediction Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `sequence` | `string` | ✅ Yes | — | Protein sequence in one-letter amino acid code (e.g. `MKTAYIAK...`). Must not be empty |
| `databases` | `string[]` | ❌ No | `["uniref90"]` | Databases searched to build the MSA |
| `algorithm` | `enum` | ❌ No | `jackhmmer` | MSA search algorithm: `jackhmmer` (more sensitive) or `mmseqs2` (faster) |
| `e_value` | `number` | ❌ No | `0.0001` | E-value threshold for including sequences in the MSA. Lower is stricter |
| `bit_score` | `number \| null` | ❌ No | `null` | Minimum bit score (≥ 0) for MSA hits. Only sent when set to a number |
| `msa_iterations` | `integer` | ❌ No | `1` | Number of MSA search iterations (1–10) |
| `relax_prediction` | `boolean` | ❌ No | `false` | Run Amber relaxation on the predicted structures. Improves geometry but takes longer |
| `skip_template_search` | `boolean` | ❌ No | `false` | Skip the structural template search. Only sent when `true` |
| `selected_models` | `integer[]` | ❌ No | `[1, 2, 3, 4, 5]` | AlphaFold2 models to run, each between `1` and `5` |

> For the full list of accepted values (for example the available `databases`), see the [NVIDIA AlphaFold2 API reference](https://docs.api.nvidia.com/nim/reference/deepmind-alphafold2-infer).

### Request Sent to NVIDIA

With the default values, the node sends:

```json
{
  "sequence": "MQIFVKTLTGKTITLEVEPSDTIENVKAKIQDKEGIPPDQQRLIFAGKQLEDGRTLSDYNIQKESTLHLVLRLRGG",
  "databases": ["uniref90"],
  "algorithm": "jackhmmer",
  "e_value": 0.0001,
  "msa_iterations": 1,
  "relax_prediction": false,
  "selected_models": [1, 2, 3, 4, 5]
}
```

`bit_score` is added only when it's a number, and `skip_template_search` only when it's `true`.

### API Key and Secrets

Store the NVIDIA API key in Fusion's secret management and reference it from the `apiKey` field. Don't put a real key in an exported workflow file. Use a placeholder such as `<NVIDIA_API_KEY>` instead.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->

## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** used: the sequence and all other options come from the node's parameters |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object \| array` | The AlphaFold2 response from NVIDIA, returned as-is |
| `error` | `Error` | Missing API key, validation, authentication, rate-limit, timeout, polling or network error |

### Response Format

- **JSON response:** returned exactly as NVIDIA sends it. For AlphaFold2 this typically contains the predicted structures in **PDB format**, one per selected model.
- **Non-JSON response** (e.g. a file): returned as an object:

```json
{
  "filename": "result.zip",
  "content_type": "application/zip",
  "size_bytes": 123456,
  "data_base64": "UEsDBBQAAAAI...",
  "headers": { "...": "..." }
}
```

> The exact response shape depends on the NVIDIA service version. Connect a **Log** node to inspect it before mapping fields downstream.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->

## Examples

### Example: Basic Prediction (Defaults)

Run all five models with a jackhmmer MSA on UniRef90.

```json
{
  "apiKey": "<NVIDIA_API_KEY>",
  "sequence": "MQIFVKTLTGKTITLEVEPSDTIENVKAKIQDKEGIPPDQQRLIFAGKQLEDGRTLSDYNIQKESTLHLVLRLRGG"
}
```

---

### Example: Fast Run with a Single Model

Use `mmseqs2`, one model and no template search to get a quicker result.

```json
{
  "apiKey": "<NVIDIA_API_KEY>",
  "sequence": "MQIFVKTLTGKTITLEVEPSDTIENVKAKIQDKEGIPPDQQRLIFAGKQLEDGRTLSDYNIQKESTLHLVLRLRGG",
  "algorithm": "mmseqs2",
  "selected_models": [1],
  "skip_template_search": true
}
```

---

### Example: High-Quality Run with Relaxation

A stricter, deeper MSA with relaxed structures. Increase `timeout` for long sequences.

```json
{
  "apiKey": "<NVIDIA_API_KEY>",
  "sequence": "MQIFVKTLTGKTITLEVEPSDTIENVKAKIQDKEGIPPDQQRLIFAGKQLEDGRTLSDYNIQKESTLHLVLRLRGG",
  "algorithm": "jackhmmer",
  "e_value": 0.00001,
  "bit_score": 50,
  "msa_iterations": 3,
  "relax_prediction": true,
  "selected_models": [1, 2, 3, 4, 5],
  "timeout": 1800
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->

## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Predict a protein structure with BioNeMo AlphaFold2
```

### Common Patterns

- **Basic prediction:** Manual Trigger → BioNeMo: AlphaFold2 Predict → Log
- **Design and refold:** BioNeMo: ProteinMPNN Design → Function (pick a sequence) → BioNeMo: AlphaFold2 Predict
- **Fast screening first:** BioNeMo: ESMFold Predict (quick check) → If (promising) → BioNeMo: AlphaFold2 Predict (high accuracy)
- **Error handling:** AlphaFold2 Predict `error` output → Notification (Slack / Email)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->

## Troubleshooting

### Common Issues

#### `NVIDIA API key is required`

**Cause:** `apiKey` is empty.

**Solution:** Set a valid NVIDIA API key, preferably from a secret. You can create one at [build.nvidia.com](https://build.nvidia.com).

#### `Request timeout after N seconds` / `Polling timeout after N seconds`

**Cause:** The prediction took longer than `timeout`. AlphaFold2 can take several minutes, especially with long sequences, `jackhmmer`, several MSA iterations, all five models or relaxation enabled.

**Solution:** Increase `timeout` (up to `3600`), or reduce the work: use `mmseqs2`, fewer `selected_models`, `msa_iterations: 1` or `relax_prediction: false`.

#### `Invalid request parameters (422)`

**Cause:** A parameter was rejected by NVIDIA, for example an invalid character in `sequence` or an unknown database name.

**Solution:** Check the error details in the message. Use only the 20 standard amino acid letters, with no FASTA header, spaces or line breaks, and check the database names in the API reference.

#### Validation error before the request

**Cause:** A parameter is outside the range allowed by the node: `selected_models` values outside 1–5, `msa_iterations` outside 1–10, a negative `bit_score`, `pollSeconds` outside 1–300 or `timeout` outside 30–3600.

**Solution:** Correct the value so it's within the allowed range.

#### `Received 202 response but no task ID found in headers`

**Cause:** NVIDIA accepted the job but didn't return a request ID to poll.

**Solution:** Retry. If it keeps happening, check `baseUrl` and the status of the NVIDIA service.

### Error Codes

| HTTP Code | Message | Solution |
|-----------|---------|----------|
| `401` | Authentication failed. Please verify your NVIDIA API key is correct | Check or regenerate the API key |
| `404` | Endpoint not found | Check `baseUrl` (default `https://health.api.nvidia.com/v1`) |
| `422` | Invalid request parameters (422) | Fix the parameters listed in the error details |
| `429` | Rate limit exceeded. Please wait before retrying | Wait, or reduce how often the workflow runs |
| — | NVIDIA API connection error | Check network access to `health.api.nvidia.com` and `api.nvcf.nvidia.com` |

All API errors start with `NVIDIA BioNeMo API error (Status: <code>)`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->

## Related

- [BioNeMo: AlphaFold2 Multimer](/docs/nvidia-bionemo-alphafold2-multimer) - Predict structures of protein complexes (several chains)
- [BioNeMo: OpenFold2 Predict](/docs/nvidia-bionemo-openfold2-predict) - Open-source AlphaFold2 reimplementation with MSA and template inputs
- [BioNeMo: OpenFold3 Predict](/docs/nvidia-bionemo-openfold3-predict) - Newer structure prediction model
- [BioNeMo: ESMFold Predict](/docs/nvidia-bionemo-esmfold-predict) - Fast, MSA-free structure prediction
- [BioNeMo: MSA Search](/docs/nvidia-bionemo-msa-search) - Build multiple sequence alignments separately

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-09 | Initial release |

<!-- /SECTION: changelog -->
