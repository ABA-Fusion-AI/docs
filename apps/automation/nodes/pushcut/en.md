---
node_id: "pushcut"
title: "Pushcut"
description: "Send Pushcut notifications, execute a Shortcut, and list devices or notifications."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-11-29"
author: "Fusion Team"
tags:
  - pushcut
  - notifications
  - ios
  - apple
  - shortcuts
  - mobile
  - automation
related_nodes:
  - log
  - filter
  - slack-action
---

<!-- SECTION: overview -->
# Pushcut

> **Category:** Peer-only Integrations&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

The Pushcut node calls the Pushcut v1 API to send a named notification, request execution of a Shortcut, or retrieve devices and notification definitions. It sends the API key in an `API-Key` header to `https://api.pushcut.io/v1`.

### Use Cases

- **System Alerts & Incidents:** Instantly notify on-call engineers on their iPhones when a server crashes or an API health check fails.
- **E-Commerce & Orders:** Send high-priority notifications with deep links directly to orders when a customer completes a purchase.
- **Remote iOS Automation:** Remotely execute Apple Shortcuts (e.g. toggle HomeKit lights, trigger backup routines, run local scripts) from a cloud workflow.
- **Device Management:** Retrieve the provider's device and notification responses for inspection.

The node does not read the incoming workflow payload directly. Set values in its parameters or use expressions to reference upstream data.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Basic Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|:--------:|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | Pushcut API key. The node trims whitespace and removes an optional leading `Bearer ` before sending the `API-Key` header. Empty keys and keys containing newlines are rejected. |
| `operation` | `enum` | ❌ No | `sendNotification` | Action to execute: `sendNotification`, `executeAction`, `getDevices`, or `getNotifications`. |

---

### Parameters by Operation

#### 1. `sendNotification`
Sends `POST /notifications/{notificationName}`. Only populated optional fields are included in the JSON request body.

| Parameter | Type | Required | Default | Description |
|-----------|------|:--------:|---------|-------------|
| `notificationName` | `string` | ✅ Yes | — | Name of an existing notification. Trimmed and URL encoded in the path; newlines are rejected. |
| `title` | `string` | ❌ No | — | Custom subject line overriding the default title. |
| `text` | `string` | ❌ No | — | Message content displayed in the notification body. |
| `target` | `string` | ❌ No | — | Device name or comma-separated list. Takes precedence over `devices`. |
| `devices` | `string` | ❌ No | — | Alternative to `target`. More than one comma-separated name becomes an array in the request body. |
| `priority` | `enum` | ❌ No | — | `low`, `normal`, or `high`; sent unchanged when set. |
| `sound` | `string` | ❌ No | — | `false`, `off`, `silent`, `mute`, and similar values become `vibrateOnly`; `true`, `on`, `yes`, and similar values become `system`. Other nonempty strings pass through. |
| `url` | `URL` | ❌ No | — | When set, the node sends `url`, `defaultAction: { url }`, and an `Open URL` action. |
| `input` | `string` | ❌ No | — | Sent as `input` in the notification POST body when nonempty. |

#### 2. `executeAction`
Sends `POST /execute?shortcut={actionName}` to request execution of a named Shortcut.

| Parameter | Type | Required | Default | Description |
|-----------|------|:--------:|---------|-------------|
| `actionName` | `string` | ✅ Yes | — | Shortcut name. Trimmed and URL encoded in the query parameter; newlines are rejected. |
| `actionInput` | `string` | ❌ No | — | Input argument passed to the Apple Shortcut (accessed via `Shortcut Input`). |

#### 3. `getDevices`
Fetches all registered Apple devices linked to the Pushcut account.
* Requires only `apiKey`. No additional parameters needed.

#### 4. `getNotifications`
Fetches all pre-configured notification definitions in the Pushcut app.
* Requires only `apiKey`. No additional parameters needed.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Connection from the previous node. The current handler does not read this payload; use parameter expressions to reference upstream values. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `unknown` | The return value depends on the selected operation and the provider response. |
| `error` | `Error` | Used for validation, network, HTTP, or provider-reported errors. |

---

### Return values by operation

| Operation | What the node returns |
|---|---|
| `sendNotification` | An object with `status: "success"`, an ISO `timestamp`, `deviceCount`, an optional `notificationId`, and all fields returned by Pushcut. Provider fields are spread last and can replace fields with the same names. |
| `executeAction` | The Pushcut response from `POST /execute`, without normalization. It does not confirm that the Shortcut finished running. |
| `getDevices` | The Pushcut response from `GET /devices`, without normalization. |
| `getNotifications` | The Pushcut response from `GET /notifications`, without normalization. |

For `sendNotification`, `notificationId` comes from the provider's `notificationId` or `id` when available and may be absent. `deviceCount` counts device names requested in `target` or `devices`; it defaults to `1` when neither is set. It is **not** a delivery confirmation.

A minimal illustrative `sendNotification` response, when Pushcut returns an empty success body:

```json
{
  "status": "success",
  "timestamp": "2026-11-29T19:53:04.683Z",
  "deviceCount": 1,
  "success": true
}
```

The other operations return the provider payload as-is, so inspect a real success result in a Log node before mapping fields downstream. A successful non-JSON response remains text; an empty successful response becomes `{ "success": true }`.

### Errors

Validation failures, network failures, non-2xx HTTP responses, and responses containing a string `error` field follow the `error` output. HTTP/API errors use `API error [status]: details`; network errors use `Node network error: details`. The configured API key is redacted if it appears in these details.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Pushcut devices and inspect the response
```

### Step-by-Step Walkthrough

```
[ Manual Trigger ] ──▶ [ Pushcut Action ] ──▶ [ Log Result ]
```

1. **Manual Trigger:** Starts the example.
2. **Pushcut:** Set `apiKey` to your own key and choose `getDevices`. This sends a read-only `GET /devices` request.
3. **Log:** Displays the provider response so you can inspect its actual fields.

The example workflow was adapted from your builder export. It sets `operation: getDevices` and leaves `apiKey` blank; add your own key before running it. It contains no real credentials or variables. After the read-only test works, select `getNotifications`, or configure `sendNotification` with an existing `notificationName`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Validation Error: 'notificationName' is required for sendNotification.`
* **Cause:** The `sendNotification` operation was triggered without specifying `notificationName`.
* **Solution:** Enter the exact name of a notification defined in your Pushcut iOS app (e.g. `My First Notification`).

#### `Validation Error: 'actionName' is required for executeAction.`
* **Cause:** The `executeAction` operation was triggered without providing the shortcut name.
* **Solution:** Provide the exact name of the Apple Shortcut in the `actionName` field.

#### `API error [401]`
* **Cause:** The API Key is incorrect, expired, or deleted in Pushcut.
* **Solution:** Open the Pushcut app on iOS, go to **Account > INTEGRATIONS**, generate a new API Key, and update your node configuration.

#### `API error [404]`
* **Cause:** The provider could not find the requested notification or Shortcut, or the selected operation uses the wrong name.
* **Solution:** Check the exact name in Pushcut and the operation selected in the node.

#### Notification does not arrive on iOS
* **Cause:** Pushcut notification permissions are disabled, or Do Not Disturb / Focus Mode is active.
* **Solution:** 
  1. Go to iOS **Settings > Notifications > Pushcut** and verify **Allow Notifications** is enabled.
  2. Disable **Do Not Disturb** or whitelist Pushcut in Focus Mode.
  3. In Pushcut app, tap **Test Notification** once to ensure the device token is registered with Apple APNs.

#### `Node network error`
* **Cause:** The runtime could not reach the Pushcut API.
* **Solution:** Check network access from the workflow runtime to `api.pushcut.io`.

---

### Error Reference

| Error Message | Cause | Resolution |
|---------------|-------|------------|
| `Validation Error: 'apiKey' is required for Pushcut operations.` | Empty API key | Supply a nonempty key |
| `Validation Error: 'apiKey' contains invalid newline characters.` | Line break in API key | Remove line breaks |
| `Validation Error: 'notificationName' is required for sendNotification.` | Missing notification name | Supply `notificationName` |
| `Validation Error: 'actionName' is required for executeAction.` | Missing Shortcut name | Supply `actionName` |
| `API error [status]: details` | Non-2xx response or provider `error` field | Inspect status and details; verify key and requested name |
| `Node network error: details` | Request failed before a response | Check connectivity to `api.pushcut.io` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: security -->
## Security

- Keep the API key in a configured secret or protected expression when available. Do not put it in a workflow export or screenshot.
- The node URL encodes notification and Shortcut names, and redacts the configured key from HTTP and network error details.
- The example workflow has a blank API key and a safe `getDevices` operation; it contains no real credentials or variables.

<!-- /SECTION: security -->

---

<!-- SECTION: related -->
## Related

- [Slack Action](/docs/slack-action) – Send automated notifications to Slack channels
- [Discord Bot Send](/docs/discord-bot-send) – Send alert messages to Discord channels

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-11-29 | Documentation aligned with the current Pushcut handler and exported example graph. |

<!-- /SECTION: changelog -->
