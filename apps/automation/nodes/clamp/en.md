---
node_id: "clamp"
title: "Clamp"
description: "Constrain a number to a minimum and maximum range, returning the nearest bound when the value falls outside it."
category: "data-transformation-etl"
subcategory: "data-shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-09"
author: "Fusion Team"
tags:
  - clamp
  - number
  - range
  - limit
  - validation
  - data-shaping
  - transformation
related_nodes:
  - default-fill
  - schema-validate
  - function
  - if
---

<!-- SECTION: header -->

# Clamp

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Keep a number inside a range. A value below `min` comes back as `min`, a value above `max` comes back as `max`, and anything in between is returned unchanged.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->

## Overview

The **Clamp** node takes one number and limits it to the bounds you set. It's the usual way to protect a downstream step from out-of-range values: a percentage that must stay between 0 and 100, a retry delay that mustn't exceed a ceiling, a sensor reading that should be capped before display.

Numeric strings are accepted and converted, so a value like `"42"` coming from an API or a form works without an extra conversion step.

### Key Features

- **Lower and upper bounds:** Set `min`, `max`, or just one of them
- **Numeric strings accepted:** `"42"` is converted to `42` automatically
- **Returns a plain number:** The output is the value itself, not an object
- **Strict on bad input:** A non-numeric value raises an error instead of passing through silently

### Use Cases

- Keep a percentage within 0–100 before writing it to a report
- Cap a retry delay or page size at a safe maximum
- Limit a sensor reading to the range its gauge can display
- Clamp a user-supplied quantity to what's actually in stock
- Floor a computed price at zero so it can never go negative

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->

## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `string \| number` | ❌ No | — | The value to clamp. If empty, the node uses its incoming data |
| `min` | `number` | ❌ No | — | Lower bound. A smaller value is raised to it. Leave empty for no lower bound |
| `max` | `number` | ❌ No | — | Upper bound. A larger value is lowered to it. Leave empty for no upper bound |

Both bounds are **inclusive**: a value exactly equal to `min` or `max` is returned unchanged.

> With neither `min` nor `max` set, the node returns the value untouched. It then acts only as a string-to-number conversion.

### How the Value Is Chosen

1. If the incoming data is an **array**, it is used — and the node then fails, because an array isn't a number. See [Troubleshooting](#an-array-from-the-previous-node-always-fails).
2. Otherwise, the `data` parameter is used when it isn't empty.
3. Otherwise, the incoming data is used.

An empty string in `data` counts as "not set", so the node falls back to the incoming data. A `data` of `0` is a real value and is used normally.

### Accepted Values

| Value | Result |
|-------|--------|
| `42` | Clamped as a number |
| `"42"` | Converted to `42`, then clamped |
| `" 7 "` | Surrounding spaces are ignored, giving `7` |
| `"1e3"` | Scientific notation is accepted, giving `1000` |
| `""` (from the input) | Converts to `0` — see [Troubleshooting](#an-empty-string-becomes-0) |
| `"abc"` | ❌ Error: `Cannot clamp non-numeric value` |
| `true`, `{}`, `[]` | ❌ Error: `Data must be a number for clamp operation` |

### Example

```json
{
  "data": 150,
  "min": 0,
  "max": 100
}
```

**Output:** `100`

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->

## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `number \| string` | The value to clamp, used when the `data` parameter is empty. It must be the number itself, not an object |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `number` | The clamped value |
| `error` | `Error` | Emitted when the value is missing or isn't numeric |

### Output Example

```json
100
```

The output is a bare number, so a later node reads it directly rather than through a field.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->

## Examples

### Example: Cap a Percentage

```json
{
  "data": 150,
  "min": 0,
  "max": 100
}
```

**Output:** `100`

---

### Example: Value Already Within Range

```json
{
  "data": 42,
  "min": 0,
  "max": 100
}
```

**Output:** `42` — returned unchanged.

---

### Example: Floor Only

Keep a value from going negative, with no upper limit.

```json
{
  "data": -25,
  "min": 0
}
```

**Output:** `0`

---

### Example: Ceiling Only

Cap a page size without setting a floor.

```json
{
  "data": 5000,
  "max": 100
}
```

**Output:** `100`

---

### Example: Clamp a Value from the Previous Node

Leave `data` empty so the node reads the incoming value.

**Input:** `"250"`

```json
{
  "min": 0,
  "max": 100
}
```

**Output:** `100` — the string is converted, then capped.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->

## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Clamp a value to a range
```

### Common Patterns

- **Safe percentage:** Function (compute a ratio) → Clamp (`0`–`100`) → Report / Dashboard
- **Bounded retry delay:** Function (double the delay) → Clamp (`max: 60000`) → Wait
- **Stock-limited order:** Webhook (quantity ordered) → Clamp (`0`–available stock) → Database
- **Display range:** MQTT / Modbus reading → Clamp (gauge range) → Display

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->

## Troubleshooting

### Common Issues

#### `Data is required for clamp operation`

**Cause:** The `data` parameter is empty and no value arrived from the previous node.

**Solution:** Set `data`, or connect a node that sends a number.

#### `Cannot clamp non-numeric value: abc`

**Cause:** The value is a string that doesn't convert to a number.

**Solution:** Pass a numeric value such as `42` or `"42"`. If it comes from a text field, strip units and symbols first (for example `"42 %"` or `"1,234"` won't convert). A **Function** node can clean it up before clamping.

#### `Data must be a number for clamp operation`

**Cause:** The value is a boolean, an object or an array.

**Solution:** Extract the number before this node. For an object like `{ "value": 42 }`, use a **Function** node or an expression to pass `42` itself.

#### An array from the previous node always fails

**Cause:** When the incoming data is an array, it takes priority over the `data` parameter — and an array can't be clamped, so the node fails even though `data` is set correctly.

**Solution:** Don't send an array into this node. Pick one element first with a **Function** node. To clamp several values, loop over them or use a Function node with `Math.min`/`Math.max`.

#### An empty string becomes `0`

**Cause:** An empty string arriving from the previous node converts to `0`, so a missing value silently becomes zero and is then clamped to `min` if one is set.

**Solution:** Check for empty values before this node, for example with **Default Fill** or an **If** node, so a blank doesn't read as a real zero.

#### `min` is greater than `max`

**Cause:** The bounds are inverted. The node doesn't reject this.

**Solution:** Be aware that `min` is applied first, so a value below `min` comes back as `min` even when that exceeds `max`. Check that `min` is the smaller of the two.

### Error Messages

| Message | Cause | Solution |
|---------|-------|----------|
| `Data is required for clamp operation` | No value to clamp | Set `data` or connect an upstream node |
| `Cannot clamp non-numeric value: <value>` | A string that isn't a number | Clean the value before clamping |
| `Data must be a number for clamp operation` | A boolean, object or array | Extract the number first |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->

## Related

- [Default Fill](../default-fill/en.md) - Replace null or undefined values before clamping
- [Schema Validate](../schema-validate/en.md) - Validate a whole payload rather than one number
- [Function](/docs/function) - Clamp several values at once, or clean up a value first

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-09 | Initial release |

<!-- /SECTION: changelog -->
