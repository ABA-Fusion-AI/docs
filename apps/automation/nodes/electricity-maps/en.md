---
node_id: "electricity-maps"
title: "Electricity Maps"
description: "Get carbon intensity, power breakdown, electricity mix/flows, loads, prices, and zones from the Electricity Maps API v4."
category: "environment"
subcategory: "energy-grid"
version: "1.0.0"
language: "en"
last_updated: "2026-12-02"
author: "Fusion Team"
tags:
  - electricity-maps
  - carbon-intensity
  - sustainability
  - energy
  - grid
  - cloud-carbon
  - api
related_nodes:
  - function
  - if
  - http-request
  - log
---

<!-- SECTION: overview -->
# Electricity Maps

> **Category:** Environment&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Retrieve real-time, historical, and forecast electricity grid data from the **Electricity Maps API v4**, including carbon intensity, power breakdown, renewable percentage, electricity flows, grid load, day-ahead prices, and available grid zones.

### Use Cases

- **Carbon-Aware Cloud Scheduling:** Query carbon intensity for an AWS, Azure, or GCP region (e.g., `aws` / `eu-west-3`) before dispatching heavy batch or AI jobs
- **Sustainability Dashboards:** Monitor `carbon-intensity`, `renewable-energy`, and `power-breakdown` across countries or coordinates (`lat` / `lon`)
- **Smart Home Automation:** Use a free Home Assistant API key with `signal: "home-assistant"` to trigger energy-saving workflows when fossil fuel percentage is high
- **Historical & Forecast Analysis:** Fetch `past`, `past-range`, `history`, or `forecast` grid signals with `5_minutes`, `15_minutes`, or `hourly` granularity

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication & Location Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Conditional | — | Electricity Maps API token sent in the `auth-token` header. Required for all signals except `zones`. Supports expressions. |
| `signal` | `enum` | ❌ No | `carbon-intensity` | The Electricity Maps v4 signal to query (see **Supported Signals** below). |
| `temporality` | `enum` | ❌ No | `latest` | Time horizon for the query: `latest`, `past`, `forecast`, `history`, or `past-range`. Ignored for `zones` and `home-assistant`. |
| `zone` | `string` | Conditional | — | Grid zone key (e.g., `FR`, `DE`, `US-CAL-CISO`, `MA`). Required unless `lat` + `lon` or `dataCenterProvider` + `dataCenterRegion` are provided (not needed for `zones`). |
| `lat` | `string` | Conditional | — | Latitude in decimal degrees (`-90` to `90`, e.g., `48.8566`). Must be provided together with `lon`. |
| `lon` | `string` | Conditional | — | Longitude in decimal degrees (`-180` to `180`, e.g., `2.3522`). Must be provided together with `lat`. |
| `dataCenterProvider` | `string` | ❌ No | — | Cloud provider to automatically map to a grid zone: `aws`, `azure`, or `gcp`. |
| `dataCenterRegion` | `string` | Conditional | — | Cloud region (shown when `dataCenterProvider` is `aws`, `azure`, or `gcp`), e.g., `eu-west-3`, `francecentral`, or `europe-west9`. |

### Time & Granularity Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `datetime` | `string` | Conditional | — | ISO 8601 timestamp (e.g., `2026-11-26T12:00:00Z`). Required when `temporality` is `past`. |
| `start` | `string` | Conditional | — | Start ISO 8601 timestamp (e.g., `2026-11-26T00:00:00Z`). Required when `temporality` is `past-range`. |
| `end` | `string` | Conditional | — | End ISO 8601 timestamp (e.g., `2026-11-26T06:00:00Z`). Required when `temporality` is `past-range` and must be later than `start`. |
| `sourceType` | `string` | Conditional | — | Generation source required when `signal` is `electricity-source`: `nuclear`, `geothermal`, `biomass`, `coal`, `wind`, `solar`, `hydro`, `gas`, `oil`, `unknown`, `hydro-discharge`, `battery-discharge`. |
| `temporalGranularity` | `enum` | ❌ No | `hourly` | Data resolution: `5_minutes`, `15_minutes`, `hourly`, `daily`, `monthly`, `quarterly`, or `yearly`. |
| `emissionFactorType` | `enum` | ❌ No | — | Emission accounting method: `lifecycle` or `direct`. |
| `disableEstimations` | `boolean` | ❌ No | `false` | When `true`, excludes estimated data and returns measured values only. |

### Supported Signals

| Signal | Endpoint | Notes |
|--------|----------|-------|
| `carbon-intensity` | `/v4/carbon-intensity/{temporality}` | Carbon intensity in gCO₂eq/kWh (default) |
| `home-assistant` | `/v4/home-assistant` | Compatible with free Home Assistant API tokens |
| `power-breakdown` | `/v4/power-breakdown/{temporality}` | Power generation and consumption breakdown by source |
| `electricity-mix` | `/v4/electricity-mix/{temporality}` | Share of electricity production by source |
| `electricity-flows` | `/v4/electricity-flows/{temporality}` | Cross-border electricity imports and exports |
| `net-load` | `/v4/net-load/{temporality}` | Net grid load |
| `total-load` | `/v4/total-load/{temporality}` | Total grid load |
| `total-reported-load` | `/v4/total-reported-load/{temporality}` | Total reported grid load |
| `carbon-free-energy` | `/v4/carbon-free-energy/{temporality}` | Percentage of carbon-free electricity (alias: `carbon-free-percentage`) |
| `renewable-energy` | `/v4/renewable-energy/{temporality}` | Percentage of renewable electricity (alias: `renewable-percentage`) |
| `carbon-intensity-fossil-only` | `/v4/carbon-intensity-fossil-only/{temporality}` | Fossil-only carbon intensity (alias: `fossil-only-carbon-intensity`) |
| `price-day-ahead` | `/v4/price-day-ahead/{temporality}` | Day-ahead electricity market prices (alias: `price`) |
| `electricity-source` | `/v4/electricity-source/{sourceType}/{temporality}` | Data for a specific generation `sourceType` |
| `zones` | `/v4/zones` | Lists available grid zones and token access tiers |

### Built-in Cloud Region Mapping

When `zone`, `lat`, and `lon` are omitted, `dataCenterProvider` + `dataCenterRegion` are mapped automatically:

- **AWS (`aws`):** `eu-west-1` (`IE`), `eu-west-2` (`GB`), `eu-west-3` (`FR`), `eu-central-1` (`DE`), `eu-central-2` (`CH`), `eu-north-1` (`SE-SE3`), `eu-south-1` (`IT-NO`), `eu-south-2` (`ES`), `us-east-1` (`US-MIDA-PJM`), `us-east-2` (`US-MIDA-PJM`), `us-west-1` (`US-CAL-CISO`), `us-west-2` (`US-NW-PACW`), `ca-central-1` (`CA-QC`), `ap-northeast-1` (`JP-TK`), `ap-southeast-1` (`SG`), `ap-southeast-2` (`AU-NSW`), `sa-east-1` (`BR-CS`)
- **Azure (`azure`):** `francecentral` (`FR`), `francesouth` (`FR`), `westeurope` (`NL`), `northeurope` (`IE`), `germanywestcentral` (`DE`), `uksouth` (`GB`), `ukwest` (`GB`), `swedencentral` (`SE-SE2`), `switzerlandnorth` (`CH`), `italynorth` (`IT-NO`), `spaincentral` (`ES`), `eastus` (`US-MIDA-PJM`), `eastus2` (`US-MIDA-PJM`), `westus` (`US-CAL-CISO`), `westus2` (`US-NW-GCPD`), `centralus` (`US-MIDW-MISO`), `canadacentral` (`CA-ON`), `canadaeast` (`CA-QC`), `japaneast` (`JP-TK`), `australiaeast` (`AU-NSW`)
- **GCP (`gcp`):** `europe-west1` (`BE`), `europe-west2` (`GB`), `europe-west3` (`DE`), `europe-west4` (`NL`), `europe-west6` (`CH`), `europe-west8` (`IT-NO`), `europe-west9` (`FR`), `europe-north1` (`FI`), `europe-southwest1` (`ES`), `us-east1` (`US-CAR-SCEG`), `us-east4` (`US-MIDA-PJM`), `us-central1` (`US-MIDW-MISO`), `us-west1` (`US-NW-PACW`), `us-west2` (`US-CAL-CISO`), `northamerica-northeast1` (`CA-QC`), `northamerica-northeast2` (`CA-ON`), `asia-northeast1` (`JP-TK`), `australia-southeast1` (`AU-NSW`)

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string \| object` | Optional dynamic payload. A plain string is treated as `zone`. An object can override any configuration field (`apiKey`/`token`/`auth_token`, `signal`, `temporality`, `zone`/`country`, `lat`/`latitude`, `lon`/`lng`/`longitude`, `dataCenterProvider`, `dataCenterRegion`, `datetime`, `start`, `end`, `sourceType`, `temporalGranularity`, `emissionFactorType`, `disableEstimations`). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Structured response containing `success`, `signal`, optional `temporality`, raw API `data`, and resolved `query` metadata |
| `error` | `Error` | Emitted on validation errors, authentication failures, rate limits, or API errors |

### Output Schema (`success`)

```json
{
  "success": true,
  "signal": "home-assistant",
  "data": {
    "_disclaimer": "This data is the exclusive property of Electricity Maps and/or related parties.",
    "status": "ok",
    "countryCode": "FR",
    "data": {
      "datetime": "2026-12-02T06:00:00.000Z",
      "carbonIntensity": 60,
      "fossilFuelPercentage": 9.88
    },
    "units": {
      "carbonIntensity": "gCO2eq/kWh"
    }
  },
  "query": {
    "zone": "FR",
    "dataCenterProvider": "aws",
    "dataCenterRegion": "eu-west-3",
    "temporalGranularity": "5_minutes",
    "emissionFactorType": "lifecycle"
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check carbon intensity for an AWS cloud region
```

### How It Works

1. **Manual Trigger** starts the workflow.
2. **Electricity Maps** resolves `dataCenterProvider: "aws"` and `dataCenterRegion: "eu-west-3"` to grid zone `FR` and queries the `home-assistant` signal.
3. **Log** outputs the returned `carbonIntensity` (`60 gCO2eq/kWh`) and `fossilFuelPercentage` (`9.88%`) so downstream nodes (such as an **If** node) can decide whether to run or defer a workload.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Authentication/Permission error (401): You do not have access to this specific endpoint for this specific zone`

**Cause:** Your API token does not include permission for the requested v4 signal or grid zone. Free Electricity Maps tokens created for Home Assistant only have access to `home-assistant/latest` on selected zones.

**Solution:** Set `signal` to `home-assistant` (or run `signal: "zones"` to inspect which zones and endpoints your token can access).

#### `Validation Error: A location target is required`

**Cause:** Neither `zone`, `lat` + `lon`, nor `dataCenterProvider` + `dataCenterRegion` was provided for a signal that requires a location.

**Solution:** Provide a `zone` (e.g., `FR`), a valid `lat`/`lon` pair, or a supported `dataCenterProvider` + `dataCenterRegion`.

#### `Validation Error: Both 'lat' and 'lon' must be provided together`

**Cause:** Only one coordinate was supplied, or a coordinate is outside valid bounds (`lat`: `-90` to `90`, `lon`: `-180` to `180`).

**Solution:** Enter both `lat` and `lon` as valid decimal numbers.

### Error Codes

| Error | Cause | Solution |
|-------|-------|----------|
| `Authentication/Permission error (401/403)` | Missing, expired, or lower-tier API token | Verify `apiKey` or switch `signal` to `home-assistant` for free tokens |
| `Electricity Maps request error (400/404)` | Invalid parameters or unknown zone/coordinates | Check `zone`, `lat`/`lon`, or `datetime` format |
| `Rate limit exceeded (429)` | Too many API requests | Add a delay or cache responses |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) – Transform carbon intensity responses or compute workload carbon budgets
- [If](/docs/if) – Branch workflows based on `carbonIntensity` thresholds
- [HTTP Request](/docs/http-request) – Make custom REST calls to other Electricity Maps endpoints
- [Log](/docs/log) – Inspect Electricity Maps query results during workflow testing

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-02 | Initial documentation covering v4 signals, `lat`/`lon` coordinates, `home-assistant` & `zones` support, and cloud region mapping |

<!-- /SECTION: changelog -->
