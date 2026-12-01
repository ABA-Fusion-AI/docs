---
node_id: "pharmacy-scraper"
title: "Pharmacy on duty Scraper"
description: "Get on-duty pharmacies (pharmacies de garde) in Moroccan cities from lematin.ma: list districts, then the pharmacies open in a district."
category: "Healthcare & Life Sciences"
subcategory: "General Healthcare"
version: "1.0.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - pharmacy
  - pharmacie-de-garde
  - on-duty
  - morocco
  - lematin
  - scraper
  - healthcare
related_nodes:
  - pharma-maroc
  - function
  - loop
  - http-request
  - log
  - manual-trigger
---

<!-- SECTION: header -->
# Pharmacy on duty Scraper

> **Category:** Healthcare & Life Sciences | **Subcategory:** General Healthcare | **Type:** Action Node

Find the on-duty pharmacies (*pharmacies de garde*) of a Moroccan city by reading the public pages of [lematin.ma](https://lematin.ma/pharmacie-garde/). No account or API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Le Matin publishes the pharmacies on duty for each city, split by **duty type** (day, night, 24h) and by **district**. The node reads those pages in two steps:

1. **`getDistricts`** – list the districts of a city for a duty type, each with its page URL.
2. **`getPharmacies`** – open one district page and return its pharmacies with name and address.

You usually chain the two: the first node gives the district URLs, the second reads one of them.

### Key Features

- **6 cities:** Casablanca, Rabat, Marrakech, Agadir, Oujda, Fès.
- **3 duty types:** day (`jour`), night (`nuit`) and 24h (`garde24`).
- **Clean output:** pharmacy name, address and link, ready to send in a message.
- **Safe by design:** only HTTPS pages on `lematin.ma` are fetched; any other host is refused.

### Use Cases

- **WhatsApp / Telegram bot:** answer "pharmacie de garde Maarif" with the pharmacies on duty tonight.
- **Daily notification:** every evening, send the night pharmacies of a district to a group or a website.
- **Local directory:** keep a list of on-duty pharmacies per district up to date.

> ℹ️ The data comes from Le Matin and changes **every day**. Names and counts in the examples below are those of the test day.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Operations

| Operation | What it does | Required parameters |
|-----------|--------------|---------------------|
| `getDistricts` (default) | Lists the districts of a city for a duty type | `ville`, `type` |
| `getPharmacies` | Lists the pharmacies of one district | `districtUrl` |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `getDistricts` | `getDistricts` or `getPharmacies`. |
| `ville` | `enum` | For `getDistricts` | — | `casablanca`, `rabat`, `marrakech`, `agadir`, `oujda`, `fes`. |
| `type` | `enum` | For `getDistricts` | — | `jour` (day), `nuit` (night), `garde24` (24h). |
| `districtUrl` | `string` | For `getPharmacies` | — | District page, e.g. `/pharmacie-garde/casablanca/jour/maarif`. Usually taken from a `getDistricts` result with an **Expression**. |
| `baseUrl` | `string` | ❌ No | `https://lematin.ma/pharmacie-garde/` | Le Matin page the URLs are built on. Leave the default. |
| `userAgent` | `string` | ❌ No | Chrome desktop User-Agent | Browser identity sent to Le Matin. Leave the default; **do not clear it** (see Troubleshooting). |

### `districtUrl` formats

All of these point to the same page:

| Format | Example |
|--------|---------|
| Path from `getDistricts` | `/pharmacie-garde/casablanca/jour/ain-chock` |
| Full URL | `https://lematin.ma/pharmacie-garde/casablanca/jour/ain-chock` |
| Short path (no `/pharmacie-garde/`) | `casablanca/jour/ain-chock` |

The path must have the form `/pharmacie-garde/<city>/<jour|nuit|garde24>/<district>`. A city page without district, a pharmacy page (`/pharmacie/...`) or a URL on another site is refused.

### Districts on the test day

| City | Type | Districts |
|------|------|-----------|
| `casablanca` | `jour` / `nuit` | 18 (Aïn Chock, Aïn Sebaâ, Al Azhar Panorama, Al Fida, Annasi, Belvédère, Ben Ejdia, Ben Msick, Bourgogne, Hay Hassani, Hay Mohammadi, Lissasfa, Maarif, Oulfa, Sidi Bernoussi, Sidi Maarouf, Sidi Moumen, Sidi Othmane) |
| `rabat` | `garde24` | 3 (Aakari Océan Oranger, Agdal, Hay Riad) |
| `fes` | `jour` | 3 (Agdal, Saïss, Zouagha) |
| `oujda` | `nuit` | 1 (Oujda) |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Description |
|-------|-------------|
| `input` | Starts the node. The incoming data is **not** read on its own: to use an upstream value, switch the parameter to **Expression**. |

To read the first district returned by a previous **Pharmacy on duty Scraper** node labelled `Get Districts`, set `districtUrl` to the Expression:

```
outputs.Get Districts.success.districts.0.url
```

### Outputs

| Output | Description |
|--------|-------------|
| `success` | The page was read. `count` can be `0` if Le Matin lists nothing for that page. |
| `error` | Missing or invalid parameter, page not found, or Le Matin unreachable/blocked. |

### Output Examples (`success`)

#### 1. `getDistricts` (`ville: "casablanca"`, `type: "jour"`)

```json
{
  "status": "success",
  "operation": "getDistricts",
  "ville": "casablanca",
  "type": "jour",
  "districts": [
    {
      "name": "Aïn Chock",
      "url": "/pharmacie-garde/casablanca/jour/ain-chock",
      "title": "Aïn Chock"
    },
    {
      "name": "Aïn Sebaâ",
      "url": "/pharmacie-garde/casablanca/jour/ain-sebaa",
      "title": "Aïn Sebaâ"
    }
  ],
  "count": 18,
  "data": [
    "… same items as districts …"
  ]
}
```

*(shortened: the real response lists all 18 districts in `districts` and again in `data`)*

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | Always `"success"`. |
| `operation` | `string` | `"getDistricts"`. |
| `ville`, `type` | `string` | The city and duty type you asked for. |
| `districts` | `array` | One item per district. |
| `districts[].name` | `string` | District name, with accents (`Belvédère`). |
| `districts[].url` | `string` | District page path, to pass to `getPharmacies` as `districtUrl`. |
| `districts[].title` | `string` | Same as `name` on the current site. |
| `count` | `number` | Number of districts. |
| `data` | `array` | Copy of `districts`, kept for compatibility. Use either one. |

#### 2. `getPharmacies` (`districtUrl: "/pharmacie-garde/casablanca/jour/ain-chock"`)

```json
{
  "status": "success",
  "operation": "getPharmacies",
  "districtUrl": "/pharmacie-garde/casablanca/jour/ain-chock",
  "pharmacies": [
    {
      "name": "Pharmacie AIN CHOCK",
      "url": "/pharmacie/casablanca/ain-chock/ain-chock",
      "title": "AIN CHOCK",
      "address": "ANGLE RUE TEMARA ET RUE ZAGORA (GRANDE MOSQUEE D'AIN CHOCK - PRES DES ADOULS)"
    },
    {
      "name": "Pharmacie HAFIDA",
      "url": "/pharmacie/casablanca/ain-chock/hafida",
      "title": "HAFIDA",
      "address": "HAY EL OSRA 2 RUE 33 N°19"
    },
    {
      "name": "Pharmacie MARJANE CALIFORNIE",
      "url": "/pharmacie/casablanca/ain-chock/marjane-californie",
      "title": "MARJANE CALIFORNIE",
      "address": "CENTRE COMMERCIAL MARJANE - ROUTE DE NOUASSEUR"
    }
  ],
  "count": 3,
  "data": [
    "… same items as pharmacies …"
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `districtUrl` | `string` | The district you asked for, as typed. |
| `pharmacies[].name` | `string` | Pharmacy name, always starting with `Pharmacie `. |
| `pharmacies[].title` | `string` | Name without the `Pharmacie ` prefix. |
| `pharmacies[].address` | `string` | Street address, in capitals as published. |
| `pharmacies[].url` | `string` | Path of the pharmacy page on Le Matin. Add `https://lematin.ma` in front to open it. |
| `count` | `number` | Number of pharmacies. |
| `data` | `array` | Copy of `pharmacies`. |

> Phone numbers and opening hours are **not** returned.

### Output Schema (`error`)

```json
{
  "name": "Error",
  "message": "Pharmacy scraping failed: This district page does not contain a pharmacy list"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

The example connects **Manual Trigger → Get Districts → Get Pharmacies → Log**. **Get Districts** lists the day-duty districts of Casablanca. **Get Pharmacies** reads the first one through the Expression `outputs.Get Districts.success.districts.0.url` and **Log** shows the pharmacies of Aïn Chock.

```fusion-workflow
src: example.workflow.json
title: List Casablanca districts, then the pharmacies on duty in the first one
```

### Common Patterns

#### Pattern 1: Pharmacies of every district
1. **Get Districts** with `ville: "casablanca"`, `type: "nuit"`.
2. **Loop** over `districts`.
3. Inside the loop, **Get Pharmacies** with `districtUrl` set to the current item's `url`.
4. Collect or send the results.

#### Pattern 2: One known district, every evening
1. A schedule trigger runs at 20:00.
2. **Pharmacy on duty Scraper** with `operation: "getPharmacies"` and a fixed `districtUrl` such as `/pharmacie-garde/casablanca/nuit/maarif`.
3. A **Function** node builds a message from `name` and `address`, then a messaging node sends it.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Pharmacy scraping failed: ville and type are required for getDistricts operation`
- **Cause:** `operation` is `getDistricts` but `ville` or `type` is empty.
- **Solution:** Pick both a city and a duty type.

#### `Pharmacy scraping failed: districtUrl is required for getPharmacies operation`
- **Cause:** `districtUrl` is empty. The node does not read the incoming data by itself.
- **Solution:** Fill `districtUrl`, or switch it to **Expression** and pick `districts.<n>.url` from a `getDistricts` node.

#### `Pharmacy scraping failed: This district page does not contain a pharmacy list`
- **Cause:** The district slug does not exist (for example `/pharmacie-garde/casablanca/jour/xyz`). Le Matin answers with an empty page.
- **Solution:** Run `getDistricts` and use one of the URLs it returns.

#### `Pharmacy scraping failed: districtUrl must point to a Le Matin district page (/pharmacie-garde/<city>/<duty>/<district>)`
- **Cause:** The path has no district, uses an unknown duty type (`matin`), or is a pharmacy page (`/pharmacie/...`).
- **Solution:** Use a district URL from `getDistricts`.

#### `Pharmacy scraping failed: … must use HTTPS on lematin.ma without credentials or custom ports`
- **Cause:** The URL uses `http://`, another website, a port or credentials.
- **Solution:** Use `https://lematin.ma/...` or a path starting with `/pharmacie-garde/`.

#### `Pharmacy scraping failed: Node network error: fetch failed`
- **Cause:** Usually `baseUrl` was changed to `https://www.lematin.ma/...`. Le Matin redirects `www` to `lematin.ma`, and the node does not follow redirects. It can also mean the site is unreachable.
- **Solution:** Use `https://lematin.ma/pharmacie-garde/` (no `www`), or reset `baseUrl` to its default. If that is already the case, retry later.

#### `Pharmacy scraping failed: Le Matin returned HTTP 403.`
- **Cause:** `userAgent` was cleared. An empty value is sent as-is and Le Matin blocks it.
- **Solution:** Reset `userAgent` to its default, or enter a normal browser User-Agent.

### Error Reference

| Error Message | Cause | Resolution |
|---------------|-------|------------|
| `ville and type are required for getDistricts operation` | Missing city or duty type | Fill `ville` and `type`. |
| `districtUrl is required for getPharmacies operation` | Empty `districtUrl` | Fill it or use an Expression. |
| `This district page does not contain a pharmacy list` | Unknown district | Use a URL from `getDistricts`. |
| `districtUrl must point to a Le Matin district page …` | Wrong path shape | `/pharmacie-garde/<city>/<duty>/<district>`. |
| `… must use HTTPS on lematin.ma …` | Other host, `http`, port or credentials | Use `https://lematin.ma`. |
| `baseUrl must point to https://lematin.ma/pharmacie-garde/` | `baseUrl` points to another page | Reset `baseUrl`. |
| `Node network error: fetch failed` | `www.lematin.ma` redirect, or site unreachable | Remove `www`; retry later. |
| `Le Matin returned HTTP 403.` | Empty `userAgent` | Reset `userAgent`. |
| `Le Matin page not found (HTTP 404). Check the URL.` | Page does not exist | Check the URL. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Pharma Maroc](/docs/pharma-maroc) – Look up medicines sold in Morocco
- [Loop](/docs/loop) – Read the pharmacies of every district
- [Function](/docs/function) – Format pharmacies into a message
- [HTTP Request](/docs/http-request) – Call other public health data sources
- [Log](/docs/log) – Inspect the results

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-01 | Initial documentation for `pharmacy-scraper`: `getDistricts` and `getPharmacies`, accepted URL formats, verified outputs and errors, example workflow. |

<!-- /SECTION: changelog -->
