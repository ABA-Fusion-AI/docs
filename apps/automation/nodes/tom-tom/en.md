---
node_id: "tom-tom"
title: "TomTom"
description: "Maps, routing, geocoding and traffic through the TomTom API: place search, geocoding, reverse geocoding, route calculation, map tiles and traffic flow."
category: "Maps & Geospatial"
subcategory: "maps-routing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-11"
author: "Fusion Team"
tags:
  - tomtom
  - maps
  - geocoding
  - routing
  - traffic
  - location
  - coordinates
  - gis
related_nodes:
  - mapbox
  - google-maps-search
  - open-street-map
  - graph-hopper-route
  - address-validator
  - geo-names
---

<!-- SECTION: header -->
# TomTom

> **Category:** Maps & Geospatial | **Type:** Action Node

Reach TomTom's location services from a workflow: find places, convert between addresses and coordinates, calculate a route, fetch a map tile image, or read live traffic for a point.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **TomTom** node calls the public TomTom APIs at `https://api.tomtom.com` and returns the response untouched, so the full detail of each service stays available. One node covers six operations; the `operation` parameter decides which service is called and which other fields apply.

All six need a TomTom API key, which the node sends as the `key` query parameter.

### Key Features

- **Six operations:** Place search, geocoding, reverse geocoding, routing, map tiles and traffic flow
- **Raw API responses:** Results are passed through exactly as TomTom returns them
- **Map tiles as images:** A tile comes back as a base64 data URI, ready to embed or save
- **Input resolution:** Coordinates, queries and even the API key can come from the previous node
- **Clear auth errors:** Authentication and rate-limit failures are reported separately from other errors

### Use Cases

- Turn a customer address into coordinates before storing it
- Label a GPS reading with a street address
- Calculate the driving route and travel time between two stops
- Embed a map image in a report or notification
- Check live traffic speed at a delivery point before dispatching

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Common Parameter

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | TomTom API key. Required for every operation |
| `operation` | `enum` | ❌ No | `search` | Which service to call (see below) |

### Operations

| Operation | What it does | TomTom endpoint |
|-----------|--------------|-----------------|
| `search` | Find places, addresses or points of interest by text | `/search/2/search/{query}.json` |
| `geocode` | Convert an address into coordinates | `/search/2/search/{address}.json` |
| `reverseGeocode` | Convert coordinates into an address | `/search/2/reverseGeocode/{lat},{lon}.json` |
| `calculateRoute` | Calculate a route between waypoints | `/routing/1/calculateRoute/{waypoints}.json` |
| `getMapTile` | Fetch a map tile image | `/map/1/tile/basic/main/{zoom}/{x}/{y}.png` |
| `getTrafficFlow` | Read traffic speed at a point | `/traffic/services/4/flowSegmentData/{style}/{zoom}/{point}.json` |

> `search` and `geocode` call the **same** TomTom endpoint. They differ only in which parameter supplies the text: `query` for `search`, `address` for `geocode`.

### Parameters by Operation

#### `search`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | `string` | ✅ Yes | — | What to look for, e.g. `restaurant Paris` or `Eiffel Tower` |
| `limit` | `number` | ❌ No | `10` | Maximum results, 1 to 100 |

#### `geocode`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `address` | `string` | ✅ Yes | — | Address to locate, e.g. `10 Downing Street, London` |
| `limit` | `number` | ❌ No | `10` | Maximum results, 1 to 100 |

#### `reverseGeocode`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `lat` | `number` | ✅ Yes | — | Latitude, e.g. `48.8584` |
| `lon` | `number` | ✅ Yes | — | Longitude, e.g. `2.2945` |
| `limit` | `number` | ❌ No | `10` | Maximum results, 1 to 100 |

#### `calculateRoute`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `waypoints` | `string` | ✅ Yes | — | Points separated by `:`, as `lat1,lon1:lat2,lon2` |
| `routeType` | `enum` | ❌ No | `fastest` | `fastest`, `shortest`, `eco` or `thrilling` |

#### `getMapTile`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `x` | `number` | ✅ Yes | — | Tile column |
| `y` | `number` | ✅ Yes | — | Tile row |
| `zoom` | `number` | ❌ No | `10` | Zoom level, 0 to 22 |

> Tiles are addressed by grid position, not by coordinates. At zoom `z` the grid is 2^z tiles wide. Convert latitude and longitude to `x`/`y` in a **Function** node first.

#### `getTrafficFlow`

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `point` | `string` | ✅ Yes | — | Position as `lat,lon`, e.g. `48.8584,2.2945` |
| `style` | `enum` | ❌ No | `absolute` | `absolute`, `relative` or `relative-delay` |
| `zoomTraffic` | `number` | ❌ No | `10` | Zoom level, 0 to 22. Affects which road segment is matched |

### Values from the Previous Node

When the incoming data is an **object**, the node fills in anything left empty:

| Parameter | Object keys it accepts |
|-----------|------------------------|
| `apiKey` | `apiKey`, `token`, `api_token` |
| `query` | `query`, `search`, `q` |
| `address` | `address`, `location` |
| `lat` | `lat`, `latitude` |
| `lon` | `lon`, `longitude`, `lng` |
| `waypoints` | `waypoints`, `route` |
| `point` | `point`, or `lat` + `lon` combined into `lat,lon` |

When the incoming data is a **string**, it fills `query` and `address` — but only for `search` and `geocode`.

> `x`, `y`, `zoom`, `limit`, `routeType` and `style` are never taken from the input. Set them on the node.

### API Key

Create a free key at the [TomTom Developer Portal](https://developer.tomtom.com/). Store it in Fusion's secret system and reference it:

```json
{
  "apiKey": "{{secrets.tomtomApiKey}}"
}
```

> ⚠️ Never save a real API key inside a workflow file. Exported workflow JSON is often committed to Git, where the key becomes readable by anyone with repository access. The key also travels in the URL query string, so it can appear in proxy and server logs.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string \| object` | Optional. Supplies values for parameters left empty, as described above |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The TomTom response, unchanged — or, for `getMapTile`, the image object below |
| `error` | `Error` | A missing parameter, or an authentication, rate-limit, API or network failure |

### Map Tile Output

`getMapTile` is the only operation that doesn't return TomTom's JSON. It returns:

| Field | Type | Description |
|-------|------|-------------|
| `contentType` | `string` | The image type, usually `image/png` |
| `data` | `string` | The image as a base64 data URI, ready to embed in HTML or save to a file |

```json
{
  "contentType": "image/png",
  "data": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUg..."
}
```

### Other Outputs

The five JSON operations return TomTom's response as-is. A search or geocode gives a `results` array with addresses, positions and scores; a route gives `routes` with summary distance and time plus the leg geometry; traffic flow gives `flowSegmentData` with current and free-flow speeds.

> Shapes differ per service and can change with the API version. Connect a **Log** node the first time to see the real response, and consult the [TomTom API documentation](https://developer.tomtom.com/documentation) for the field reference.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search for Places

```json
{
  "operation": "search",
  "apiKey": "{{secrets.tomtomApiKey}}",
  "query": "pizza Rome",
  "limit": 5
}
```

---

### Example: Geocode an Address

```json
{
  "operation": "geocode",
  "apiKey": "{{secrets.tomtomApiKey}}",
  "address": "10 Downing Street, London",
  "limit": 1
}
```

---

### Example: Reverse Geocode Coordinates

```json
{
  "operation": "reverseGeocode",
  "apiKey": "{{secrets.tomtomApiKey}}",
  "lat": 48.8584,
  "lon": 2.2945
}
```

---

### Example: Calculate a Route

From the Eiffel Tower to the Louvre, by the shortest path.

```json
{
  "operation": "calculateRoute",
  "apiKey": "{{secrets.tomtomApiKey}}",
  "waypoints": "48.8584,2.2945:48.8606,2.3376",
  "routeType": "shortest"
}
```

Add more stops by appending them with `:`.

---

### Example: Fetch a Map Tile

```json
{
  "operation": "getMapTile",
  "apiKey": "{{secrets.tomtomApiKey}}",
  "zoom": 12,
  "x": 2075,
  "y": 1409
}
```

---

### Example: Check Traffic at a Point

```json
{
  "operation": "getTrafficFlow",
  "apiKey": "{{secrets.tomtomApiKey}}",
  "point": "48.8584,2.2945",
  "style": "relative",
  "zoomTraffic": 10
}
```

---

### Example: Geocode a Value from the Previous Node

Leave `address` empty and send the address as a string, or as `{ "address": "..." }`.

```json
{
  "operation": "geocode",
  "apiKey": "{{secrets.tomtomApiKey}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Use TomTom in a workflow
```

### Common Patterns

- **Address to coordinates:** Webhook (a form) → TomTom (`geocode`) → Function (take the first result) → Database
- **Coordinates to address:** GPS / MQTT reading → TomTom (`reverseGeocode`) → Log
- **Delivery planning:** Database (stops) → Function (build the waypoints string) → TomTom (`calculateRoute`) → Email
- **Traffic check before dispatch:** Cron → TomTom (`getTrafficFlow`) → If (speed below a threshold) → Notification
- **Map in a report:** TomTom (`getMapTile`) → Function (embed the data URI) → HTML / PDF

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Every failure is reported as `TomTom <operation> failed: <reason>`, so the message names the operation.

### Common Issues

#### `apiKey is required for TomTom API operations`

**Cause:** No key was set on the node, and none arrived from the previous node.

**Solution:** Set `apiKey`, ideally from a secret.

#### `TomTom API Authentication failed (401): Invalid or missing API key`

**Cause:** The key is wrong, expired, or not entitled to this service. TomTom enables each API separately per key.

**Solution:** Check the key in the TomTom Developer Portal and confirm the product you're calling — Search, Routing, Maps or Traffic — is enabled for it. A `403` has the same causes.

#### `TomTom API Rate limit exceeded (429): Too many requests`

**Cause:** You've gone past the allowance for your plan. The free tier has a daily cap.

**Solution:** Lower the workflow's frequency, add a delay between runs, or upgrade the plan. The node does not retry.

#### `query is required` / `address is required` / `waypoints is required` / `point is required`

**Cause:** The parameter the chosen operation needs is empty, and the input didn't supply it.

**Solution:** Set the parameter, or check that the previous node sends one of the accepted keys from the table above.

#### `lat and lon are required for reverseGeocode operation`

**Cause:** One of the coordinates is empty.

**Solution:** Set both `lat` and `lon` as numbers. Note the trap below if either is exactly `0`.

#### A coordinate of exactly `0` is rejected

**Cause:** When an object arrives from the previous node, a `lat` or `lon` of `0` is treated as empty and replaced by the input value. If the input has none, the operation fails as though the coordinate were missing. This affects the equator and the Greenwich meridian.

**Solution:** Send the coordinates in the input object rather than setting them on the node, or use a small offset such as `0.000001` where that's acceptable. The same applies to `point` built from `lat` + `lon`.

#### `x and y are required for getMapTile operation`

**Cause:** The tile coordinates are empty.

**Solution:** Set both. They're grid positions, not latitude and longitude — convert first. Note that `0` is valid here.

#### A tile comes back blank or as the wrong area

**Cause:** `x` or `y` is outside the grid for the chosen zoom. At zoom `z` both must be below 2^z.

**Solution:** Check the zoom and recompute the tile numbers.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `apiKey is required...` | No key | Set `apiKey` |
| `TomTom API Authentication failed (401/403)` | Invalid key, or the service isn't enabled for it | Check the key and its entitlements |
| `TomTom API Rate limit exceeded (429)` | Quota exceeded | Slow down or upgrade |
| `TomTom API Error: <status> <text>` | Another HTTP error | A `400` usually means a malformed parameter |
| `Unknown operation: <name>` | An unrecognised operation | Use one of the six listed values |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Mapbox Geocoding](../mapbox/en.md) - Alternative geocoding provider
- [Google Maps Search](/docs/google-maps-search) - Place search through Google
- [OpenStreetMap](../open-street-map/en.md) - Free geocoding with no API key
- [GraphHopper Route](/docs/graph-hopper-route) - Alternative routing provider
- [Address Validator](/docs/address-validator) - Check an address before geocoding
- [TomTom API documentation](https://developer.tomtom.com/documentation) - Full response field reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-11 | Initial release |

<!-- /SECTION: changelog -->
