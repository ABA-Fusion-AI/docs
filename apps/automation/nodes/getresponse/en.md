---
node_id: "getresponse"
title: "GetResponse"
description: "Manage contacts, marketing campaigns, newsletters, custom fields, and account information using the GetResponse API."
category: "Communication & Messaging"
subcategory: "Email"
version: "1.0.1"
language: "en"
last_updated: "2026-11-26"
author: "Fusion Team"
tags:
  - "getresponse"
  - "email-marketing"
  - "contacts"
  - "crm"
  - "campaigns"
  - "newsletters"
  - "lead-generation"
related_nodes:
  - "brevo-email-action"
  - "activecampaign"
  - "mailchimp-marketing"
  - "function"
  - "log"
---

<!-- SECTION: header -->

# GetResponse

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Connects workflows to the GetResponse email marketing and CRM platform to manage subscriber lists, automate contact onboarding, trigger campaigns, and track newsletters.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->

## Overview

The **GetResponse** node integrates Fusion workflows with [GetResponse](https://www.getresponse.com/), an enterprise email marketing, marketing automation, and CRM platform.

Through this node, you can synchronize contact lists between your database or CRM and GetResponse, automatically enroll leads into email drip sequences, retrieve campaign performance metrics, segment users with tags and custom fields, and track newsletter broadcasts.

### Key Capabilities

- **Contact Lifecycle Management:** Create, retrieve, update, and delete subscribers with rich attributes (name, email, tags, custom fields, scoring, and autoresponder cycle day).
- **Campaign & List Synchronization:** Fetch marketing campaigns (contact lists) to dynamically route subscribers into targeted communication funnels.
- **Newsletter Monitoring:** Inspect existing newsletter campaigns and broadcasts.
- **Custom Field Mapping:** Query custom field definitions and assign structured custom field values (`customFieldId` and array of string values) directly during contact creation or updates.
- **Flexible Data Ingestion:** Supports static parameters configured in the node or dynamic parameters supplied by upstream nodes (e.g. from Webhooks, Forms, or Databases).
- **Automated Pagination & Search:** Filter contacts by name or email, paginate results (`page`, `limit`), and order by custom sort criteria (`sortBy`, `sortOrder`).

### How It Works

```mermaid
flowchart LR
    A["Trigger / Webhook / Form<br/>(Lead Data)"] --> B["GetResponse Node"]
    B --> C["API Authentication<br/>(X-Auth-Token: api-key)"]
    C --> D{"Selected Operation"}
    D -->|"createContact"| E["Add Contact to Campaign"]
    D -->|"getContacts / getCampaigns"| F["Retrieve Subscriber Lists"]
    D -->|"getNewsletters"| G["Fetch Newsletter Broadcasts"]
    D -->|"deleteContact"| H["Remove Subscriber"]
    E & F & G & H --> I["Downstream Nodes<br/>(Log, Notification, Database)"]
```

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

To connect your workflow to GetResponse, you need an API key:
1. Log in to your [GetResponse Account](https://app.getresponse.com/).
2. In the top-left menu, navigate to **Tools** → **Integrations and API** → **API**.
3. Click **Generate API Key**, provide a label (e.g., `Fusion Automation`), and copy the generated token.
4. Paste the API key into the `apiKey` parameter or store it as a Fusion secret.

---

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiKey` | `string` | ✅ Yes | — | Your GetResponse API key. Automatically sent as `X-Auth-Token: api-key <token>`. |
| `operation` | `enum` | ✅ Yes | `getContacts` | Operation to execute (see operation reference below). |
| `campaignId` | `string` | Conditional | — | Target campaign (list) identifier. Required for `createContact`. |
| `contactId` | `string` | Conditional | — | Unique identifier of the contact. Required for `getContact`, `updateContact`, and `deleteContact`. |
| `email` | `string` | Conditional | — | Subscriber email address. Required for `createContact`. |
| `name` | `string` | ❌ No | — | Subscriber's full name. |
| `dayOfCycle` | `string` \| `number` | ❌ No | — | Day of the autoresponder cycle on which to place the contact (e.g., `0` for immediate autoresponder). |
| `scoring` | `number` | ❌ No | — | Lead score to assign to the contact. |
| `ipAddress` | `string` | ❌ No | — | IP address from which the contact opted in. |
| `customFieldValues` | `object` \| `array` | ❌ No | — | Custom field values. Can be passed as an array of `{ customFieldId, value: [...] }` or a key-value object. |
| `tags` | `array` \| `string` | ❌ No | — | Tags to attach to the contact. Can be an array of tag IDs or a comma-separated string. |
| `page` | `number` | ❌ No | `1` | Page number for paginated endpoints. |
| `limit` | `number` | ❌ No | `100` | Number of items to return per page (maximum `100`). |
| `queryEmail` | `string` | ❌ No | — | Filter contacts by email address. |
| `queryName` | `string` | ❌ No | — | Filter contacts by name. |
| `sortBy` | `string` | ❌ No | — | Field name to sort by (e.g. `createdOn`, `name`). |
| `sortOrder` | `enum` | ❌ No | `DESC` | Sort direction: `ASC` (Ascending) or `DESC` (Descending). |

---

### Operations Reference

| Operation | Required Fields | Optional Fields | Description |
|---|---|---|---|
| `getAccountInfo` | `apiKey` | — | Retrieves account details, company info, and subscription status. |
| `getCampaigns` | `apiKey` | `page`, `limit` | Lists all marketing campaigns (lists) created in your account. |
| `getContacts` | `apiKey` | `campaignId`, `queryEmail`, `queryName`, `page`, `limit`, `sortBy`, `sortOrder` | Lists contacts with filtering and pagination. |
| `getContact` | `apiKey`, `contactId` | — | Retrieves full profile details for a specific contact. |
| `createContact` | `apiKey`, `campaignId`, `email` | `name`, `dayOfCycle`, `scoring`, `ipAddress`, `tags`, `customFieldValues` | Adds a new subscriber to a specific campaign. |
| `updateContact` | `apiKey`, `contactId` | `name`, `campaignId`, `dayOfCycle`, `scoring`, `tags`, `customFieldValues` | Updates properties of an existing contact. |
| `deleteContact` | `apiKey`, `contactId` | — | Permanently removes a subscriber from GetResponse. |
| `getNewsletters` | `apiKey` | `page`, `limit` | Lists broadcast newsletters sent from your account. |
| `getCustomFields` | `apiKey` | `page`, `limit` | Lists all custom field definitions in your account. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->

## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Incoming data from upstream triggers. Any parameter (`operation`, `email`, `name`, `campaignId`, `contactId`) can be mapped dynamically from input data. |

---

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` \| `array` | Emitted when the API call succeeds, returning the response payload from GetResponse. |
| `error` | `object` | Emitted when validation fails, authentication is rejected, or the API returns an error. |

---

### Output Schemas

#### 1. `getAccountInfo` Output
```json
{
  "accountId": "V8mK1",
  "firstName": "John",
  "lastName": "Doe",
  "email": "admin@example.com",
  "phone": "+1234567890",
  "companyName": "Acme Corp",
  "state": "active",
  "timeZone": {
    "name": "UTC",
    "offset": "+00:00"
  }
}
```

#### 2. `getCampaigns` Output
```json
[
  {
    "campaignId": "7DCVz",
    "name": "Welcome Series",
    "description": "Onboarding emails for new signups",
    "createdOn": "2026-01-15T10:00:00+0000",
    "isDefault": "true"
  }
]
```

#### 3. `createContact` Output
```json
{
  "success": true,
  "statusCode": 202,
  "contactId": "xY89zQ"
}
```

#### 4. `getContacts` Output
```json
[
  {
    "contactId": "VmPvhZe",
    "name": "Test Fusion User",
    "email": "test.fusion@example.com",
    "createdOn": "2026-11-26T21:40:00+0000",
    "campaign": {
      "campaignId": "7DCVz",
      "name": "Welcome Series"
    },
    "scoring": null,
    "dayOfCycle": null
  }
]
```

#### 5. `deleteContact` Output
```json
{
  "success": true,
  "deleted": true,
  "contactId": "VmPvhZe",
  "statusCode": 204
}
```

#### 6. `getNewsletters` Output
```json
[
  {
    "newsletterId": "B83aK",
    "name": "November Product Update",
    "type": "broadcast",
    "status": "sent",
    "subject": "Exciting New Features in Version 2.0"
  }
]
```

---

### Downstream Expressions Reference

| Expression | Return Type | Description |
|---|---|---|
| `{{ $json.contactId }}` | `string` | Contact identifier returned after creating, fetching, or deleting a contact. |
| `{{ $json.campaignId }}` | `string` | Campaign identifier from `getCampaigns`. |
| `{{ $json[0].email }}` | `string` | Email address of the first contact in `getContacts`. |
| `{{ $json.companyName }}` | `string` | Company name from `getAccountInfo`. |
| `{{ $json.success }}` | `boolean` | `true` when contact deletion or creation is accepted. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->

## Examples

### Example 1: Check Account Status & API Key Validity
Verify your connection and retrieve account owner details:
```json
{
  "apiKey": "••••••••••••••••••••••••",
  "operation": "getAccountInfo"
}
```

---

### Example 2: List Marketing Campaigns to Find List IDs
Retrieve available campaign IDs before adding subscribers:
```json
{
  "apiKey": "••••••••••••••••••••••••",
  "operation": "getCampaigns"
}
```

---

### Example 3: Add a New Lead to a Campaign
Enroll a new contact into the onboarding list:
```json
{
  "apiKey": "••••••••••••••••••••••••",
  "operation": "createContact",
  "campaignId": "7DCVz",
  "name": "Test Fusion User",
  "email": "test.fusion@example.com"
}
```

---

### Example 4: Search Contacts by Email
Search for an existing contact before performing updates:
```json
{
  "apiKey": "••••••••••••••••••••••••",
  "operation": "getContacts",
  "queryEmail": "test.fusion@example.com"
}
```

---

### Example 5: Clean Up / Delete a Contact
Remove a user upon receiving an unsubscribe or deletion request:
```json
{
  "apiKey": "••••••••••••••••••••••••",
  "operation": "deleteContact",
  "contactId": "VmPvhZe"
}
```

---

### Example Workflow

The following workflow demonstrates the 6 core operations of the **GetResponse** node: checking account info, listing campaigns, creating a contact, querying contacts, deleting a contact, and listing newsletters.

```fusion-workflow
src: example.workflow.json
title: Manage Contacts, Campaigns, and Newsletters in GetResponse
```

<!-- /SECTION: examples -->

---

<!-- SECTION: troubleshooting -->

## Troubleshooting

### Authentication Errors

#### `GetResponse authentication failed (401 / 403): Invalid or unauthorized API key.`
- **Cause:** The provided API key is invalid, inactive, or was deleted in the GetResponse dashboard.
- **Solution:** Verify your API key under **Tools → Integrations and API → API** in GetResponse.

---

### Validation Errors

#### `email is required for createContact operation.`
- **Cause:** The `email` field was left blank when calling `createContact`.
- **Solution:** Provide a valid email address directly or map it dynamically from upstream trigger data.

#### `campaignId is required for createContact operation.`
- **Cause:** No campaign was specified for the new contact.
- **Solution:** Execute `getCampaigns` first to find your list ID (e.g. `7DCVz`), then supply it in `campaignId`.

#### `contactId is required for getContact / updateContact / deleteContact operation.`
- **Cause:** The operation requires an exact contact identifier, but none was provided.
- **Solution:** Use `getContacts` to locate the contact and copy their `contactId`.

---

### API & Rate Limit Errors

#### `GetResponse rate limit exceeded (429)`
- **Cause:** You exceeded GetResponse API call frequency limits.
- **Solution:** The node indicates the reset time. Implement delays between batch items or space out bulk operations.

#### `GetResponse resource not found (404)`
- **Cause:** The requested contact ID or campaign ID does not exist.
- **Solution:** Double-check that the ID was not already deleted or misspelled.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->

## Related Nodes

- [Brevo Email](/docs/brevo-email-action) – Manage campaigns and transactional emails with Brevo.
- [ActiveCampaign](/docs/activecampaign) – Automate customer experiences and CRM sequences.
- [Mailchimp Marketing](/docs/mailchimp-marketing) – Manage Mailchimp audiences and campaigns.
- [Function](/docs/function) – Clean, validate, and format contact fields using JavaScript.
- [Log](/docs/log) – Inspect API response payloads in real time.

<!-- /SECTION: related -->
