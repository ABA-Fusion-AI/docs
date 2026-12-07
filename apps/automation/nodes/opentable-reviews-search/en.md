---
node_id: "opentable-reviews-search"
title: "OpenTable Reviews Search"
description: "Extract restaurant reviews, rating breakdowns, and venue metadata (address, cuisine, price range, hours) from OpenTable by restaurant name/location or URL."
category: "data-and-analytics"
subcategory: "web-scraping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-07"
author: "Fusion Team"
tags:
  - opentable
  - reviews
  - ratings
  - restaurants
  - scraping
related_nodes:
  - function
  - if
  - log
---

<!-- SECTION: overview -->
# OpenTable Reviews Search

> **Category:** Data & Analytics&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Retrieve **customer reviews**, **overall & category ratings** (Food, Service, Ambience, Value, Noise), and **restaurant profile information** (address, website, cuisine, price range, opening hours, dining style) from **OpenTable** without an API key.

### Use Cases

- **Customer Sentiment & Review Monitoring:** Collect recent diner comments, ratings, and timestamps (`searchMode: "reviews"`)
- **Competitor & Location Benchmarking:** Pull `overall` score, `totalReviews`, and category `breakdown` (`searchMode: "ratings"`)
- **Venue Enrichment:** Extract structured address, neighborhood, cuisine, price range, hours, and executive chef (`searchMode: "infos"`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

> **Authentication:** No API key or credentials are required.

### How to Identify a Restaurant

Provide **either** `restaurantUrl` **or** `restaurantName` (ideally paired with `location`):

1. **Name + Location *(Recommended)*:** Set `restaurantName` (e.g., `Balthazar`) and `location` (e.g., `New York`). This resolves the exact branch cleanly and returns `restaurantId` in the output.
2. **Profile ID URL *(Direct)*:** Set `restaurantUrl` to `https://www.opentable.com/restaurant/profile/7868` (or with `/reviews`). Because the numeric ID is in the URL, the node skips search and loads the profile directly.
3. **Slug URL:** `https://www.opentable.com/r/<slug>` (or `/r/<slug>/reviews`). Note: if a restaurant name exists in multiple cities and `/r/<slug>` is ambiguous without a location, OpenTable search may not match it — prefer **Name + Location** or the **Profile ID URL** in that case.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `restaurantUrl` | `string` | Conditional | — | HTTPS OpenTable URL (`/r/<slug>` or `/restaurant/profile/<id>`, optional `/reviews` suffix). Required if `restaurantName` is empty. |
| `restaurantName` | `string` | Conditional | — | Restaurant name to search (e.g., `Balthazar`). Required if `restaurantUrl` is empty. |
| `location` | `string` | ❌ No | — | City, neighborhood, or region (e.g., `New York`) to disambiguate multi-branch restaurants. |
| `num` | `number` | ❌ No | `10` | Maximum number of reviews to return (`1` to `100`, integer). Applies when `searchMode = "reviews"`. |
| `searchMode` | `enum` | ❌ No | `reviews` | Data to retrieve: `reviews`, `ratings`, or `infos`. |

> **Dynamic Upstream Input:** Every parameter supports `[[...]]` expressions. If left blank in node settings, the node also reads `restaurantUrl`, `restaurantName` (or `name` / `query`), `location`, `num`, and `searchMode` from the upstream `input` object (or a plain string as `restaurantName`).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs_outputs -->
## Inputs & Outputs

### 1. Reviews Mode (`searchMode: "reviews"`)

**Configuration:**

```json
{
  "restaurantName": "Balthazar",
  "location": "New York",
  "num": 5,
  "searchMode": "reviews"
}
```

**Output:**

```json
{
  "success": true,
  "searchMode": "reviews",
  "requestedRestaurant": {
    "url": null,
    "name": "Balthazar",
    "location": "New York"
  },
  "restaurantId": 7868,
  "restaurantUrl": "https://www.opentable.com/r/balthazar/reviews",
  "restaurantName": "Balthazar",
  "reviews": [
    {
      "rating": "5",
      "date": "2020-03-15T18:00:00-04:00",
      "author": "KarinaO",
      "comment": "A classic, a favorite, outstanding as always."
    }
  ],
  "total": 5,
  "returnedCount": 5,
  "totalAvailableReviews": 7092,
  "hasMore": true,
  "message": "Returned 5 reviews for Balthazar."
}
```

### 2. Ratings Mode (`searchMode: "ratings"`)

**Configuration:**

```json
{
  "restaurantUrl": "https://www.opentable.com/restaurant/profile/7868",
  "searchMode": "ratings"
}
```

**Output:**

```json
{
  "success": true,
  "searchMode": "ratings",
  "requestedRestaurant": {
    "url": "https://www.opentable.com/restaurant/profile/7868",
    "name": null,
    "location": null
  },
  "restaurantId": "7868",
  "restaurantUrl": "https://www.opentable.com/restaurant/profile/7868",
  "restaurantName": "Balthazar",
  "overall": 4.6,
  "totalReviews": 7092,
  "breakdown": {
    "food": 4.5,
    "service": 4.5,
    "ambience": 4.5,
    "value": 3.8,
    "noise": 3
  },
  "message": "Ratings retrieved for Balthazar."
}
```

### 3. Infos Mode (`searchMode: "infos"`)

**Configuration:**

```json
{
  "restaurantName": "Balthazar",
  "location": "New York",
  "searchMode": "infos"
}
```

**Output:**

```json
{
  "success": true,
  "searchMode": "infos",
  "requestedRestaurant": {
    "url": null,
    "name": "Balthazar",
    "location": "New York"
  },
  "restaurantId": 7868,
  "restaurantUrl": "https://www.opentable.com/r/balthazar",
  "name": "Balthazar",
  "address": "80 Spring Street, New York, NY 10012",
  "phone": "",
  "website": "http://www.balthazarny.com/",
  "cuisine": "French",
  "priceRange": "$31 to $50",
  "hours": "Breakfast: Monday - Friday: 7:30am - 11:30am ...",
  "neighborhood": "SoHo",
  "additionalInfo": {
    "diningStyle": "Casual Dining",
    "dressCode": "Casual Dress",
    "executiveChef": "Livio Velardo",
    "crossStreet": "Crosby",
    "paymentOptions": "AMEX, Mastercard, Visa"
  },
  "message": "Restaurant information retrieved for Balthazar."
}
```

<!-- /SECTION: inputs_outputs -->

---

<!-- SECTION: workflow_integration -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search OpenTable restaurant reviews, ratings, or info
```

1. **Manual Trigger** starts the workflow (or replace with a webhook/schedule trigger passing `restaurantName` and `location`).
2. **OpenTable Reviews Search** resolves the restaurant and extracts `reviews`, `ratings`, or `infos` based on `searchMode`.
3. Connect downstream nodes such as **Function** or **Log** to process or store the returned JSON.

<!-- /SECTION: workflow_integration -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `OpenTable could not find the exact restaurant URL` | Ambiguous `/r/<slug>` URL without location (e.g., multi-city restaurant) or incorrect slug | Use `restaurantName` + `location` (e.g., `Balthazar` + `New York`) or use the direct `/restaurant/profile/<id>` URL. |
| `Validation Error: num must be an integer between 1 and 100` | `num` is `< 1`, `> 100`, or non-integer | Set `num` to an integer between `1` and `100`. |
| `returnedCount` is smaller than `num` while `hasMore` is `true` | OpenTable embeds a limited batch of initial reviews in the server-rendered profile page | `returnedCount` reflects the reviews available in the fetched profile payload; `totalAvailableReviews` reports the full review count. |
| `Either 'restaurantUrl' or 'restaurantName' is required` | Both `restaurantUrl` and `restaurantName` are empty | Provide either a valid OpenTable URL or a restaurant name. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) – Filter, score, or summarize extracted reviews with JavaScript
- [If](/docs/if) – Branch workflows based on `overall` rating or `returnedCount`
- [Log](/docs/log) – Inspect reviews, ratings, and venue info in the console

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| `1.0.0` | 2026-12-07 | Initial documentation and example workflow for OpenTable Reviews Search |

<!-- /SECTION: changelog -->
