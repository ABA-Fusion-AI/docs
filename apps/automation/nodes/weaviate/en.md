---
node_id: "weaviate"
title: "Weaviate Vector DB"
description: "Manage classes, add and delete objects, and run vector or GraphQL searches in Weaviate (self-hosted or Weaviate Cloud)."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-01"
author: "Fusion Team"
tags:
  - weaviate
  - vector-database
  - embeddings
  - semantic-search
  - rag
related_nodes:
  - qdrant
  - milvus
  - chroma-db
  - pinecone-vector-store
---

<!-- SECTION: overview -->
# Weaviate Vector DB

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with a **Weaviate** vector database (self-hosted or **Weaviate Cloud**) from a workflow, through its REST and GraphQL APIs. The node offers **6 operations**:

| Operation | Description |
|-----------|-------------|
| `create_class` | Create a class (collection) with its properties and, optionally, its vectorizer. |
| `delete_class` | Delete a class and all its objects. |
| `add_object` | Add an object to a class. Weaviate creates its vector with the class vectorizer. |
| `delete_object` | Delete an object by UUID. |
| `query_get` | Get objects of a class, with an optional semantic search (`nearText`). |
| `query_raw` | Run any GraphQL query (`Get`, `Aggregate`, `Explore`…). |

### Use Cases

- **RAG:** Store document chunks in Weaviate, then retrieve the closest ones to answer a question with an LLM.
- **Semantic search:** Find products, articles or tickets by meaning, not only by keywords.
- **Indexing pipelines:** Add an object each time a document, a message or a record is created in another system.
- **Clean-up:** Delete old objects or test classes from a workflow.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `weaviateUrl` | `string` | Yes | Weaviate URL. Default: `http://localhost:8080`. If the scheme is missing, the node adds `https://` (or `http://` for `localhost`), so the Weaviate Cloud endpoint can be pasted as shown in the console (e.g. `abc123.c0.europe-west3.gcp.weaviate.cloud`). |
| `apiKey` | `string` | No | Weaviate API key, if authentication is enabled (always on Weaviate Cloud). |
| `openaiApiKey` | `string` | No | OpenAI API key, sent as `X-OpenAI-Api-Key`, for classes that use OpenAI modules (`text2vec-openai`, `generative-openai`). |

When `apiKey` is set, the node sends:

| Header | Value |
|--------|-------|
| `Authorization` | `Bearer <apiKey>` |
| `X-Weaviate-Api-Key` | `<apiKey>` |
| `X-Weaviate-Cluster-Url` | the Weaviate URL |

The last two are required by **Weaviate Embeddings** (`text2vec-weaviate`, the default vectorizer of Weaviate Cloud). Without them, `add_object` and `nearText` searches fail with a 500 error.

Where to get the key on Weaviate Cloud: open the cluster, then **API Keys**. Use an **Admin** key to create and delete classes and objects; a **Read-only** key is enough for the query operations.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operation` | `enum` | Yes | One of the 6 operations. Default: `query_get`. |
| `className` | `string` | All except `query_raw` | Class (collection) name. Letters, digits and `_`, starting with a letter. The first letter is capitalized automatically (`article` → `Article`), as Weaviate does. |
| `properties` | `string` | `add_object`; optional for `create_class` | JSON. See below. |
| `id` | `string` | `delete_object`; optional for `add_object` | Object UUID. For `add_object`, leave empty to let Weaviate create one. |
| `concepts` | `string` | No (`query_get`) | Search text for a semantic search (`nearText`). Separate several concepts with commas. Needs a class with a text vectorizer. |
| `fields` | `string` | No (`query_get`) | Fields to return, in GraphQL syntax. Default: `title content _additional { distance }`. |
| `limit` | `number` | No (`query_get`) | Maximum number of results. Default: `5`. |
| `graphqlQuery` | `string` | `query_raw` | Full GraphQL query. |

> Fields are shown only for the operations that use them.

### `properties`

**For `create_class`**, either a list of properties:

```json
[
  { "name": "title", "dataType": ["text"] },
  { "name": "content", "dataType": ["text"] }
]
```

or the full class configuration, for example to choose the vectorizer:

```json
{
  "vectorizer": "text2vec-weaviate",
  "properties": [
    { "name": "title", "dataType": ["text"] },
    { "name": "content", "dataType": ["text"] }
  ]
}
```

If no vectorizer is given and `openaiApiKey` is set, the node uses `text2vec-openai`. Otherwise the server default applies.

**For `add_object`**, a JSON object with the values of the object:

```json
{ "title": "Fusion Automation", "content": "Plateforme d'automatisation de workflows" }
```

### Operations

| Operation | Request | Returns |
|-----------|---------|---------|
| `create_class` | `POST /v1/schema` | The class definition |
| `delete_class` | `DELETE /v1/schema/{className}` | `{ success, operation, className }` |
| `add_object` | `POST /v1/objects` | The object, with its `id` and vectors |
| `delete_object` | `DELETE /v1/objects/{className}/{id}` | `{ success, operation, className, id }` |
| `query_get` | `POST /v1/graphql` (`Get { <Class>(nearText, limit) { <fields> } }`) | GraphQL `data` |
| `query_raw` | `POST /v1/graphql` | GraphQL `data` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values (e.g. a text chunk) in the parameters through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Weaviate response, or a `{ success: true, ... }` summary for the delete operations. |
| `error` | `Error` | Validation errors from the node, `Weaviate API Error (<status>): <message>`, or `Weaviate GraphQL Error: <message>`. |

### Output Examples

#### `add_object` (Weaviate Cloud, `text2vec-weaviate`)

```json
{
  "class": "Test",
  "creationTimeUnix": 1796140295680,
  "id": "6c93d65a-9eb8-41a0-9de6-da10777c7d84",
  "lastUpdateTimeUnix": 1796140295680,
  "properties": {
    "content": "Plateforme d'automatisation de workflows",
    "title": "Fusion Automation"
  },
  "vectors": {
    "text2vec_weaviate": [-0.01019221, "..."]
  }
}
```

The vector is cut here; the real output holds all its values.

#### `delete_object`

```json
{
  "success": true,
  "operation": "delete_object",
  "className": "Test",
  "id": "6c93d65a-9eb8-41a0-9de6-da10777c7d84"
}
```

#### `delete_class`

```json
{
  "success": true,
  "operation": "delete_class",
  "className": "Article"
}
```

#### `query_get`

The shape of the response (values change with your data):

```json
{
  "data": {
    "Get": {
      "Article": [
        {
          "title": "Fusion Automation",
          "content": "Plateforme d'automatisation de workflows",
          "_additional": { "distance": 0.18 }
        }
      ]
    }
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
title: Use Weaviate in a workflow
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Weaviate Vector DB Node:** Runs `add_object` on the class `Test`.
3. **Log Node:** Displays the new object.

Change the operation and its fields to try the other operations (see the examples below).

### Example Configurations

#### Create a class with Weaviate Embeddings

```json
{
  "weaviateUrl": "abc123.c0.europe-west3.gcp.weaviate.cloud",
  "apiKey": "{{ secrets.WEAVIATE_API_KEY }}",
  "operation": "create_class",
  "className": "Article",
  "properties": "{\"vectorizer\":\"text2vec-weaviate\",\"properties\":[{\"name\":\"title\",\"dataType\":[\"text\"]},{\"name\":\"content\",\"dataType\":[\"text\"]}]}"
}
```

#### Add an object

```json
{
  "weaviateUrl": "abc123.c0.europe-west3.gcp.weaviate.cloud",
  "apiKey": "{{ secrets.WEAVIATE_API_KEY }}",
  "operation": "add_object",
  "className": "Article",
  "properties": "{\"title\":\"{{ input.title }}\",\"content\":\"{{ input.content }}\"}"
}
```

#### Semantic search

```json
{
  "weaviateUrl": "abc123.c0.europe-west3.gcp.weaviate.cloud",
  "apiKey": "{{ secrets.WEAVIATE_API_KEY }}",
  "operation": "query_get",
  "className": "Article",
  "concepts": "workflow automation",
  "fields": "title content _additional { distance }",
  "limit": 3
}
```

#### Count objects (GraphQL)

```json
{
  "weaviateUrl": "abc123.c0.europe-west3.gcp.weaviate.cloud",
  "apiKey": "{{ secrets.WEAVIATE_API_KEY }}",
  "operation": "query_raw",
  "graphqlQuery": "{ Aggregate { Article { meta { count } } } }"
}
```

#### Delete an object

```json
{
  "weaviateUrl": "abc123.c0.europe-west3.gcp.weaviate.cloud",
  "apiKey": "{{ secrets.WEAVIATE_API_KEY }}",
  "operation": "delete_object",
  "className": "Article",
  "id": "6c93d65a-9eb8-41a0-9de6-da10777c7d84"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the Weaviate and OpenAI API keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Use a **Read-only** key for workflows that only search.
- `delete_class` deletes the class **and all its objects**, and cannot be undone. `delete_object` cannot be undone either.
- `query_raw` runs any GraphQL query: do not build it from untrusted input.
- Use `https` for any remote instance (the node adds it when the scheme is missing).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Weaviate API Error (500): ... no cluster URL found ...` on `add_object`
- **Cause:** The class uses `text2vec-weaviate`, which needs the `X-Weaviate-Cluster-Url` and `X-Weaviate-Api-Key` headers.
- **Solution:** Fill in `apiKey`. The node then sends both headers. (Versions before 1.1.0 did not send them.)

#### `Weaviate API Error (410)` on `query_get` or `query_raw`
- **Cause:** GraphQL is disabled on the cluster. This is the case on some free Weaviate Cloud clusters.
- **Solution:** Use a cluster where GraphQL is enabled (paid plan or self-hosted). `create_class`, `delete_class`, `add_object` and `delete_object` use the REST API and still work.

#### `Weaviate API Error (422)` on `create_class`
- **Cause:** The class already exists, a property is invalid, or the cluster reached its collection limit (free Weaviate Cloud clusters allow only 1 collection).
- **Solution:** Use another class name, check `dataType` values, or delete an unused class first.

#### `Weaviate API Error (401)` / `(403)`
- **Cause:** Missing or wrong API key, or a Read-only key used for a write operation.
- **Solution:** Check the key, and use an Admin key to create or delete.

#### `Weaviate GraphQL Error: ... nearText ...` on `query_get`
- **Cause:** `concepts` is set, but the class has no text vectorizer.
- **Solution:** Leave `concepts` empty to list objects, or create the class with a vectorizer (`text2vec-weaviate`, `text2vec-openai` with `openaiApiKey`…).

#### `Weaviate GraphQL Error: Cannot query field "..." on type "..."`
- **Cause:** `fields` names a property that the class does not have (the default is `title content _additional { distance }`).
- **Solution:** Put the real property names in `fields`. Use `_additional { distance }` only with `concepts`; otherwise use `_additional { id }`.

#### `Invalid className '...': use letters, digits and '_' only, starting with a letter.`
- **Cause:** The class name starts with a digit or contains other characters.
- **Solution:** Rename it, e.g. `Article_2026`.

#### `properties (JSON object) is required to add an object.`
- **Cause:** `properties` is empty, or is an array, on `add_object`.
- **Solution:** Give a JSON object, e.g. `{"title":"...","content":"..."}`.

#### `Invalid JSON in 'properties': ...`
- **Cause:** `properties` is not valid JSON.
- **Solution:** Use double quotes and check the brackets.

#### `className and id are required.` / `graphqlQuery is required.` / `className is required.`
- **Cause:** A required field is empty.
- **Solution:** Fill it in.

#### `The operation was aborted due to timeout`
- **Cause:** No answer within 30 seconds (unreachable URL, sleeping cluster).
- **Solution:** Check the URL and that the cluster is running. A local Weaviate must be exposed with a public URL to be reached from the cloud.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-01 | Sends `X-Weaviate-Api-Key` and `X-Weaviate-Cluster-Url` for Weaviate Embeddings (`text2vec-weaviate`). Adds `https://` when missing, accepts a properties array, capitalizes class names, readable errors. Full documentation |

<!-- /SECTION: changelog -->
