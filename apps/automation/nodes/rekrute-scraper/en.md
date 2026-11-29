---
node_id: "rekrute-scraper"
title: "Rekrute Scraper"
description: "Scrapes job listings from Rekrute.com using fast HTML parsing."
category: "web-search"
subcategory: "Job Boards"
version: "1.0.0"
language: "en"
last_updated: "2026-11-28"
author: "Fusion Team"
tags:
  - rekrute
  - morocco
  - jobs
  - scraping
  - recruitment
  - web-search
  - emploi
related_nodes:
  - emploima
  - rekrute-job-parser
  - linkedin-job-scraper
  - http-request
  - function
  - log
---

<!-- SECTION: header -->
# Rekrute Scraper

> **Category:** Web Search & Information | **Type:** Action Node

Collect job-offer URLs and selected fields from public pages on [ReKrute.com](https://www.rekrute.com). The fields available in each result depend on the site's current HTML.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Rekrute Scraper** requests listing pages at `https://www.rekrute.com/offres.html`, extracts unique offer links, then requests each offer page. It returns an array of job objects. It does not accept a search term, city, or custom URL; `maxPages` and `concurrency` are its only configuration fields.

The result is best treated as a starting point for reviewing job links. HTML changes, blocked requests, or missing page elements can leave individual fields empty or set to placeholders. Check the fields you need before sending a record to a database, alert, or matching service.

### Key Features

- **Listing-page crawl:** Requests pages `1` through `maxPages` and removes duplicate offer URLs within a run.
- **Parallel detail requests:** Uses `concurrency` as the maximum batch size for offer-page requests.
- **Fixed output shape:** Each returned job has the ten fields listed below, although some values may be placeholders or empty.
- **No API key:** Reads public HTML without Rekrute credentials.

### Scraping Flow

```text
Manual / Scheduled Trigger
             ↓
Fetch Rekrute.com Listing Pages (1 to maxPages)
             ↓
Extract Job Offer Links from Listing Cards
             ↓
Fetch Detail Pages in Parallel (concurrency limit)
             ↓
Extract available fields from each offer page
(title, company, city, contract, education, experience, date, description, URL)
             ↓
Emit Structured Array Output (Log / Database / AI Matcher)
```

### Use Cases

- **Job-link monitoring:** Collect offer URLs for review or later processing.
- **Filtered alerts:** Check that required fields are populated before sending an alert.
- **Market analysis:** Analyze only fields that are present and verified; this node does not return salary, sector, remote-work policy, or technology-stack fields.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `maxPages` | `number` | No | `5` | Number of listing pages to request, starting at page 1. Use a positive integer. |
| `concurrency` | `number` | No | `5` | Maximum number of offer pages requested in one parallel batch. Use a positive integer. |

---

### Parameter Details

#### `maxPages`
Controls how many pages of job listings are traversed from ReKrute.com.
- **Type:** `number`
- **Default:** `5`
- **Recommended Values:**
  - `1` — Small test run.
  - `5` — Default crawl depth.
  - `20` — Larger crawl; may take longer or be blocked by the source site.

#### `concurrency`
Controls the number of simultaneous HTTP requests made when visiting individual job offer pages.
- **Type:** `number`
- **Default:** `5`
- **Recommended Values:**
  - `2`–`5` — Moderate request rate.

The current schema accepts numbers without an integer or positive-value constraint. Enter positive integers manually; `concurrency: 0` is not a supported setting.

---

### Tuning Recommendations

| Scenario | `maxPages` | `concurrency` | Guidance |
|:---------|:----------:|:-------------:|:---------|
| **Quick test** | `1` | `2` | Review the returned links and field completeness. |
| **Standard run** | `5` | `5` | Default settings; the result count depends on the site. |
| **Larger crawl** | `20` | `3` | Monitor runtime and source-site blocking. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Upstream workflow trigger or execution payload. Starts the scraping process. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | Job objects extracted from offer pages. Field values may be incomplete. |
| `error` | `Error` | Emitted when no jobs were extracted, including when all relevant requests fail. Individual failed pages are skipped. |

---

### Output Data Structure

The `success` output is an array of job objects. The code assigns the same ten keys to each object; the values depend on the HTML returned for each offer. The field reference below describes the keys and the fallback values used when an element cannot be found. It does not represent a guaranteed result for any particular run.

---

### Output Fields Reference

| Field | Type | Description |
|-------|------|-------------|
| `site` | `string` | Fixed value `"Rekrute"`. |
| `intitulé_poste` | `string` | Text from the offer page's `h1`; `"N/A"` when it is missing. |
| `entreprise` | `string` | Company inferred from page elements; may be `"Confidentiel"` or an inaccurate image label. |
| `ville` | `string` | City inferred from the title or location elements; `"Non spécifiée"` when absent. |
| `niveau_études` | `string` | Education level inferred by keyword matching across the page; verify before using. |
| `type_contrat` | `string` | Contract type inferred from tags or page text; may be `"Non spécifié"`. |
| `expérience` | `string` | Experience text inferred by pattern matching; may be `"Non spécifié"` or inaccurate. |
| `publication_date` | `string` | Date inferred from page text, formatted `DD/MM/YYYY`; may be `"Non spécifiée"`. |
| `description` | `string` | Text from selected description elements, truncated to 500 characters; empty string if not found. |
| `lien_offre` | `string` | URL extracted from a listing page. |

The node does **not** return `titre`, `region`, `secteur_activite`, `fonction`, `niveau_experience`, `niveau_etudes`, `teletravail`, or `date_publication`. Use the exact keys above in expressions.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Standard Daily Job Crawl

Crawl 5 pages with standard concurrency to collect recent listings.

**Parameter Configuration:**

```text
MaxPages: 5
Concurrency: 5
```

**Result:**
Returns the offers it can fetch and parse. The count and completeness depend on the current Rekrute pages; inspect `lien_offre`, `intitulé_poste`, `ville`, and `description` before using the data.

---

### Example 2: Quick Smoke Test Run

Scrape only the first page with low concurrency for rapid pipeline testing.

**Parameter Configuration:**

```text
MaxPages: 1
Concurrency: 2
```

**Result:**
Requests the first listing page and its offer pages. The number of returned records is not guaranteed.

---

### Example 3: Deep Market Intelligence Collection

Extract up to 20 pages of active job listings with moderate concurrency.

**Parameter Configuration:**

```text
MaxPages: 20
Concurrency: 3
```

**Result:**
Requests up to 20 listing pages. This can make many detail-page requests and may take longer or encounter blocked pages; it does not guarantee a minimum record count.

---

### Example 4: Review Queue for Incomplete Offers

Send offer links with incomplete details to a review queue. This works even when the scraper cannot extract a title or description.

**Workflow Pipeline:**

```text
Cron Trigger (Daily at 08:00 AM)
  → Rekrute Scraper (maxPages: 5, concurrency: 5)
  → For Each (iterate through offers)
  → Filter (intitulé_poste is "N/A" or description is empty)
  → Save lien_offre for manual review or a separate detail-enrichment step
```

---

### Example 5: Multi-Platform Job Aggregator

Combine listings from multiple Moroccan job boards into a centralized database.

**Workflow Pipeline:**

```text
Manual Trigger
  ├── Rekrute Scraper (maxPages: 3)
  └── Emploi.ma Scraper (maxPages: 3)
        ↓
  Merge / Combine
        ↓
  Function (Deduplicate by lien_offre; titles and company names may be missing)
        ↓
  PostgreSQL / MongoDB (Insert into "moroccan_jobs" collection)
        ↓
  Log (Output total saved listings)
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Fetch Rekrute offers and inspect the returned fields
```

The exported example connects **Manual Trigger → Rekrute Scraper → Log** with `maxPages: 5` and `concurrency: 5`. It demonstrates wiring and output inspection; it does not guarantee that every field is populated or that Rekrute will allow the requests.

### Common Workflow Patterns

- **Daily Market Monitor:** `Cron Trigger` → `Rekrute Scraper` → `Filter Array` (check `ville !== "Non spécifiée"` before filtering on a city) → `Google Sheets / Database Append`.
- **Link Review Queue:** `Cron Trigger` → `Rekrute Scraper` → `Function` (keep `lien_offre` and flag missing fields) → review destination.
- **Talent Pool Matching:** `Rekrute Scraper` → filter out missing titles/descriptions → `AI Transform / LLM` → `Postgres Update`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Rate Limiting or Temporary IP Block (HTTP 429 / 403)
- **Symptom:** Some pages are skipped. If no jobs are extracted, the node reports `No jobs found. This could be due to...`.
- **Cause:** The source site may block requests, or the connection may time out. The node logs individual HTTP failures and continues with other pages.
- **Solution:** Try `maxPages: 1` and `concurrency: 2`, then inspect the logs and the source site. A Delay node between workflow runs does not add delays inside this node's batches.

#### No Jobs Returned
- **Symptom:** The error output reports `No jobs found. This could be due to...`.
- **Cause:** Listing/detail pages were unavailable, blocked, or no offer links were found. The code throws when the final array is empty; it does not emit a successful empty array.
- **Solution:** Retry with `maxPages: 1`, check network access and the Rekrute page structure, and inspect the logs for skipped pages.

#### Missing or Misleading Job Fields
- **Symptom:** `intitulé_poste` is `"N/A"`, `ville` is `"Non spécifiée"`, `description` is empty, or inferred company/experience values look wrong.
- **Cause:** The current selectors and text-matching rules may not match the offer page. A returned URL only proves that a link was found; it does not prove that the detail fields are accurate.
- **Solution:** Inspect `lien_offre` and verify critical fields before saving or acting on a record. Do not substitute the URL slug for a verified title or city without checking it.

---

### Error Reference

| Error Message | Cause | Solution |
|---------------|-------|----------|
| `No jobs found. This could be due to...` | No jobs were extracted after all attempted pages | Check network access, source HTML, and skipped-page logs; try a smaller run. |
| Missing detail fields with successful output | Selectors did not find the expected content, or inference returned a fallback | Verify the offer URL and filter incomplete records downstream. |
| Invalid or zero `concurrency` | The current schema does not enforce a positive integer | Enter a positive integer manually; do not use `0`. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Emploi.ma Scraper](/docs/emploima) — Scrape job listings from Emploi.ma
- [LinkedIn Job Scraper](/docs/linkedin-job-scraper) — Extract job postings from LinkedIn
- [HTTP Request](/docs/http-request) — Perform custom REST/HTTP calls to job APIs
- [Function](/docs/function) — Filter, transform, and clean scraped job records

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-08-17 | Initial release supporting fast HTML parsing of Rekrute.com job listings with configurable pagination and concurrency control |

<!-- /SECTION: changelog -->
