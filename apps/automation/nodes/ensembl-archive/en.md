---
node_id: "ensembl-archive"
title: "Ensembl Archive"
description: "Query the Ensembl Archive REST API to track version history, retirement status, and replacement IDs for Ensembl Stable IDs."
category: "healthcare-and-life-sciences"
subcategory: "genomics"
version: "1.0.0"
language: "en"
last_updated: "2026-12-03"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - archive
  - stable-id
  - bioinformatics
related_nodes:
  - ensembl-lookup
  - ensembl-sequence
  - function
  - log
---

<!-- SECTION: overview -->
# Ensembl Archive

> **Category:** Healthcare & Life Sciences&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query the **Ensembl Archive** REST endpoints (`https://rest.ensembl.org/archive/id`) without an API key to inspect the release history, current validity, version number, and possible successor IDs of Ensembl Stable IDs (genes, transcripts, proteins, or exons).

### Use Cases

- **ID Version Auditing:** Verify whether an Ensembl Stable ID from an older paper or dataset is still current or has been retired/replaced
- **Batch ID Validation:** Check up to multiple Ensembl Stable IDs at once using `archiveByIds` before running downstream lookup or sequence queries
- **Reproducibility Tracking:** Record the exact release and `is_current` status of genomic identifiers in bioinformatics pipelines

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required. Ensembl's public REST API is free to use (respect Ensembl's rate limit of ~15 requests/second).

### Operations

| Operation | Description | Required Fields |
|-----------|-------------|-----------------|
| `archiveById` | Look up archive history for a single Ensembl Stable ID | `archiveId` |
| `archiveByIds` | Batch look up archive history for multiple Ensembl Stable IDs | `archiveIds` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `archiveById` | Archive operation to perform (`archiveById` or `archiveByIds`). |
| `archiveId` | `string` | When `operation = archiveById` | — | Single Ensembl Stable ID (e.g., `ENSG00000157764`). Supports `[[...]]` expressions. |
| `archiveIds` | `string` | When `operation = archiveByIds` | — | JSON array or comma-separated list of Ensembl Stable IDs (e.g., `["ENSG00000157764", "ENSG00000248378"]` or `ENSG00000157764, ENSG00000248378`). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### Example Configuration (`archiveById`)

```json
{
  "operation": "archiveById",
  "archiveId": "ENSG00000157764"
}
```

### Example Output (`archiveById`)

```json
{
  "id": "ENSG00000157764",
  "latest": "ENSG00000157764.14",
  "release": "113",
  "version": 14,
  "type": "Gene",
  "is_current": "1",
  "possible_replacement": []
}
```

### Example Configuration (`archiveByIds`)

```json
{
  "operation": "archiveByIds",
  "archiveIds": "[\"ENSG00000157764\", \"ENSG00000248378\"]"
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check Ensembl Stable ID archive history
```

1. **Manual Trigger** starts the workflow.
2. **Ensembl Archive** queries `/archive/id/:id` (or POST `/archive/id`) for the configured Stable ID(s).
3. **Log** outputs the returned archive metadata (`latest`, `version`, `is_current`, `possible_replacement`).

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `ID not found` / `400 Bad Request` | Malformed or non-existent Ensembl Stable ID | Verify the ID format (e.g., `ENSG00000157764`, `ENST00000288602`) without extra spaces. |
| `archiveIds` parse error | Invalid JSON or formatting | Pass either a valid JSON array `["ENSG00000157764", "ENSG00000248378"]` or a comma-separated string `ENSG00000157764, ENSG00000248378`. |
| `429 Too Many Requests` | Ensembl REST rate limit exceeded | Add a Delay/Throttle node between calls or batch IDs using `archiveByIds`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Ensembl Lookup](/docs/ensembl-lookup) – Resolve current gene, transcript, and translation objects by Stable ID or symbol
- [Ensembl Sequence](/docs/ensembl-sequence) – Fetch DNA, cDNA, CDS, or protein sequences for valid Ensembl IDs
- [Function](/docs/function) – Transform or filter archive results with custom JavaScript
- [Log](/docs/log) – Inspect workflow output in the execution console

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-03 | Initial documentation for Ensembl Archive node |

<!-- /SECTION: changelog -->
