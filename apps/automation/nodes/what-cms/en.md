---
node_id: "what-cms"
title: "WhatCMS Lookup"
description: "Detects CMS platforms (WordPress, Joomla, Drupal, etc.) and underlying website technologies, including reported versions and confidence scores."
category: "Security & Networking"
subcategory: "Security Intelligence"
version: "1.0.0"
language: "en"
last_updated: "2026-11-26"
author: "Fusion Team"
tags:
  - "whatcms"
  - "cms"
  - "technology-detection"
  - "security"
  - "threat-intelligence"
  - "vulnerability-scanner"
  - "reconnaissance"
  - "wordpress"
related_nodes:
  - "built-with"
  - "shodan-lookup"
  - "vulnerability-scanner"
  - "virus-total"
  - "function"
  - "log"
---

<!-- SECTION: header -->

# WhatCMS Lookup

> **Category:** Security & Networking | **Subcategory:** Security Intelligence | **Type:** Action Node

Identifies Content Management Systems (CMS) such as WordPress, Joomla, Drupal, Shopify, and Magento, as well as web servers, programming languages, and associated technologies running on any target website.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->

## Overview

The **WhatCMS Lookup** node connects to the [WhatCMS.org](https://whatcms.org/) Technology Detection API to perform deep technological profiling and reconnaissance on any web domain or URL.

Content Management Systems power over 60% of websites worldwide. Knowing the precise CMS platform and software version running on an external target or internal web asset is a critical first step in cybersecurity reconnaissance, vulnerability management, competitor analysis, and digital forensics. Outdated CMS installations and unpatched plugins represent one of the primary attack vectors targeted by automated exploit kits.

### Key Features

- **Specialized CMS Detection:** Accurately detects over 1,000 distinct CMS platforms, eCommerce engines, website builders, and blog frameworks.
- **Version Fingerprinting:** Extracts reported software release version numbers (e.g., `WordPress 6.4.2`, `Drupal 10.1`, `Joomla 5.0`) when exposed by headers, scripts, or meta tags.
- **Broad Technology Discovery:** Profiles accompanying web components, including programming languages (PHP, Ruby, Python, Node.js), web servers (Nginx, Apache, Cloudflare), analytics tools, and JavaScript frameworks.
- **Dual Operating Modes:** Works with static URLs configured directly in the node parameters or dynamically accepts URLs from upstream triggers, webhooks, or JavaScript functions.
- **URL Normalization:** Automatically handles bare domain inputs (e.g., `blog.mozilla.org` is safely formatted as `https://blog.mozilla.org`), strips trailing slashes, and removes accidental whitespace.
- **Built-in Security Safeguards:** Rejects CRLF newline injections, blocks embedded credentials in URLs (`user:pass@host`), enforces a 20-second timeout, and automatically masks your API key (`[REDACTED]`) in all logs and error messages.

### How It Works

```mermaid
flowchart LR
    A["Target URL / Domain<br/>(Static or Upstream)"] --> B["WhatCMS Lookup Node"]
    B --> C["Validation & Sanitization<br/>(URL Format, Protocol, CRLF)"]
    C --> D["WhatCMS API<br/>(/API/Tech)"]
    D --> E["Normalized Payload<br/>(detected, cms, version, technologies)"]
    E --> F["Downstream Workflows<br/>(Vulnerability Scanner, Log, Alerts)"]
```

1. **Input Resolution:** The node checks the `url` parameter. If left blank, it automatically inspects the incoming data payload for fields named `url`, `domain`, `hostname`, `target`, `host`, or a raw string URL.
2. **Sanitization:** Validates that the input is a valid HTTP/HTTPS address, adds `https://` if the protocol was omitted, and ensures no invalid newline characters exist.
3. **API Request:** Calls the WhatCMS Technology endpoint with timeout protection (`20s`).
4. **Technology Filtering:** Parses the response, identifies technologies tagged with the `CMS` category, determines the primary CMS platform, and structures all detected components into a standardized JSON output.

### Common Use Cases

- **Automated Vulnerability Scanning:** Pipe detected CMS versions into the **Vulnerability Scanner** node to discover unpatched CVEs before attackers do.
- **Attack Surface Management:** Continuously audit company-owned domains to detect rogue, forgotten, or unauthorized CMS installations.
- **Competitor & Market Research:** Extract the software stack and eCommerce platforms used by target vendors.
- **Website Migration Audits:** Verify that modernizations, redesigns, or headless migrations have successfully replaced legacy platforms.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

To use this node, you need a WhatCMS API key:
1. Create a free account at [WhatCMS.org](https://whatcms.org/).
2. Navigate to your **Account Dashboard** to view your **API Key**.
3. Free accounts include a monthly quota of lookups, while paid plans provide higher request volumes and batch capabilities.

---

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiKey` | `string` | ✅ Yes | — | Your secret WhatCMS API key. Automatically masked in error logs. Supports expressions and Fusion secrets. |
| `url` | `string` | ❌ No | — | Target URL or bare domain to inspect (e.g., `blog.mozilla.org`, `https://wordpress.org`). If omitted, the node reads the target dynamically from the incoming upstream data. |

---

### Static vs. Dynamic URL Resolution

The node offers two flexible ways to provide the target website:

#### 1. Static Configuration
Enter the URL directly in the **Url** field:
```
blog.mozilla.org
```
The node normalizes it to `https://blog.mozilla.org` and audits the domain.

#### 2. Dynamic Input (Chaining Upstream Nodes)
Leave the **Url** field empty in the node parameters. Connect an upstream node (such as a **Function**, **Webhook**, **CSV Reader**, or **Database**) that emits any of the following structures:

- **String payload:**
  ```json
  "https://blog.mozilla.org"
  ```
- **Object with `url`:**
  ```json
  {
    "url": "https://blog.mozilla.org"
  }
  ```
- **Object with `domain` or `hostname`:**
  ```json
  {
    "domain": "blog.mozilla.org"
  }
  ```
- **Object with `target` or `host`:**
  ```json
  {
    "target": "blog.mozilla.org"
  }
  ```

The node automatically picks up the URL without requiring manual mapping expressions.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->

## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Incoming data from upstream nodes. If the `url` parameter is not set, the node searches this payload for target URLs or domain names. |

---

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | Emitted when WhatCMS successfully processes the domain, returning CMS status, version, and the full technology stack. |
| `error` | `object` | Emitted when validation fails, network timeout occurs, or the API reports an error. |

---

### Output Schemas

#### 1. Success Output (`detected: true`)

When a CMS platform is identified, the node populates `cms`, `version`, and `confidence`, alongside the list of all detected technologies:

```json
{
  "url": "https://blog.mozilla.org",
  "domain": "blog.mozilla.org",
  "detected": true,
  "cms": "WordPress",
  "version": "6.4.2",
  "confidence": 100,
  "message": "CMS detected",
  "technologyCount": 6,
  "technologies": [
    {
      "name": "WordPress",
      "version": "6.4.2",
      "categories": [
        "CMS",
        "Blogs"
      ],
      "confidence": 100
    },
    {
      "name": "PHP",
      "version": "8.1.27",
      "categories": [
        "Programming Languages"
      ],
      "confidence": 95
    },
    {
      "name": "Nginx",
      "version": null,
      "categories": [
        "Web Servers"
      ],
      "confidence": 90
    },
    {
      "name": "MySQL",
      "version": null,
      "categories": [
        "Databases"
      ],
      "confidence": 85
    }
  ],
  "raw": {
    "result": {
      "code": 200,
      "msg": "Success"
    },
    "results": [ ... ]
  }
}
```

#### 2. Success Output (`detected: false`)

If the target website does not use a recognizable CMS (for example, custom single-page applications or static HTML sites), `detected` is `false`, and `cms` is `null`:

```json
{
  "url": "https://example.com",
  "domain": "example.com",
  "detected": false,
  "cms": null,
  "version": null,
  "confidence": null,
  "message": "No CMS detected",
  "technologyCount": 2,
  "technologies": [
    {
      "name": "Nginx",
      "version": null,
      "categories": [
        "Web Servers"
      ],
      "confidence": 100
    }
  ],
  "raw": {
    "result": {
      "code": 201,
      "msg": "Nothing detected"
    },
    "results": []
  }
}
```

---

### Downstream Expressions Reference

Downstream nodes (such as **Filter**, **Switch**, **Log**, or **HTTP Request**) can easily access the output fields:

| Field Expression | Return Type | Description |
|---|---|---|
| `{{ $json.detected }}` | `boolean` | `true` if a CMS was detected; `false` otherwise. |
| `{{ $json.cms }}` | `string` \| `null` | Primary CMS name (e.g. `"WordPress"`, `"Shopify"`). |
| `{{ $json.version }}` | `string` \| `null` | Detected CMS version string (e.g. `"6.4.2"`). |
| `{{ $json.domain }}` | `string` | The extracted hostname of the target. |
| `{{ $json.technologyCount }}` | `number` | Total number of technologies identified on the page. |
| `{{ $json.technologies[0].name }}` | `string` | Name of the first detected technology. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->

## Examples

### Example 1: Direct Domain Technology Lookup

Inspect a specific public blog directly using static parameters.

**Node Configuration:**
```json
{
  "apiKey": "••••••••••••••••••••••••",
  "url": "blog.mozilla.org"
}
```

**Downstream Filter Condition:**
To route alerts only when WordPress is detected:
```javascript
{{ $json.cms === "WordPress" }}
```

---

### Example 2: Dynamic Website Stack Profiling

Extract domains from a database, file, or custom function and feed them dynamically into **WhatCMS Lookup**.

**Upstream Function Node Code:**
```javascript
// Provide domain dynamically from previous step
return {
  url: "https://cloud.fusion-ai.com/"
};
```

**WhatCMS Lookup Configuration:**
Leave the **Url** field blank. The node automatically receives the URL from the Function node.

---

### Example 3: Automated Security & CVE Audit Pipeline

Detect CMS versions and immediately check for known vulnerabilities:

1. **Manual Trigger:** Triggers the audit for a corporate domain list.
2. **WhatCMS Lookup:** Fingerprints the website and detects `WordPress 5.8`.
3. **Filter Node:** Checks if `{{ $json.detected === true && $json.version !== null }}`.
4. **Vulnerability Scanner:** Queries the National Vulnerability Database (NVD) for CVEs associated with the detected version.
5. **Slack / Email:** Sends an immediate security alert to the DevOps team if high-severity CVEs are discovered.

---

### Example Workflow

The following workflow demonstrates both static domain configuration and dynamic upstream data passing via a **Function** node.

```fusion-workflow
src: example.workflow.json
title: Detect Website CMS and Technologies
```

<!-- /SECTION: examples -->

---

<!-- SECTION: troubleshooting -->

## Troubleshooting

### Validation Errors

#### `Validation Error: 'apiKey' is required for WhatCMS lookup.`
- **Cause:** The `apiKey` parameter is empty or evaluates to an empty string.
- **Solution:** Enter your WhatCMS API key in the node parameters or reference a configured secret.

#### `Validation Error: 'url' is required for WhatCMS lookup.`
- **Cause:** The `url` parameter was left blank, and no valid URL or domain was found in the upstream data.
- **Solution:** Provide a static URL in the node parameters, or ensure the upstream node outputs an object with a `url`, `domain`, `hostname`, `target`, or `host` property.

#### `Validation Error: 'url' must be a valid HTTP or HTTPS URL.`
- **Cause:** The target string contains unsupported protocols (e.g. `ftp://`, `file://`) or invalid characters.
- **Solution:** Ensure the target is a valid web URL or plain domain name (e.g., `example.com` or `https://example.com`).

#### `Validation Error: 'url' contains invalid newline characters.`
- **Cause:** A trailing newline character (`\n` or `\r`) was accidentally pasted into the URL input.
- **Solution:** Trim any trailing enters or whitespace from your input string.

---

### API & Network Errors

#### `WhatCMS API error (401): Invalid API Key`
- **Cause:** The provided API key is invalid, disabled, or copied incorrectly.
- **Solution:** Verify your API key on your [WhatCMS Account Dashboard](https://whatcms.org/).

#### `WhatCMS API error: Monthly request limit exceeded`
- **Cause:** Your WhatCMS account has exhausted its monthly request quota.
- **Solution:** Wait for the monthly billing cycle reset or upgrade your subscription tier on WhatCMS.org.

#### `Node network error: Request timeout after 20 seconds`
- **Cause:** WhatCMS took longer than 20 seconds to crawl and analyze the target website. This typically happens with slow or unresponsive target servers.
- **Solution:** Verify that the target website is publicly accessible from the internet and responds quickly.

#### `WhatCMS API error: Code 202 (URL unavailable)`
- **Cause:** WhatCMS could not establish a connection to the target website (e.g., domain does not exist, DNS resolution failed, or connection timed out).
- **Solution:** Check that the target website is online and not protected by an aggressive IP block or bot challenge.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->

## Related Nodes

- [BuiltWith](/docs/built-with) – Profile complete infrastructure and third-party technology stacks.
- [Vulnerability Scanner](/docs/vulnerability-scanner) – Scan discovered technologies and version numbers for security CVEs.
- [Shodan IP Lookup](/docs/shodan-lookup) – Inspect open ports, host services, and internet-facing devices.
- [VirusTotal](/docs/virus-total) – Analyze domains, URLs, and IP addresses for malicious activity.
- [Function](/docs/function) – Prepare and format dynamic domain lists using custom JavaScript.
- [Log](/docs/log) – View and inspect detected technology payloads in real time.

<!-- /SECTION: related -->
