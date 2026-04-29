# OpenAPI (schema-driven clients and tooling)

This page explains how client-go interacts with OpenAPI:

- OpenAPI v2 (`/openapi/v2`) via the **discovery client**
- OpenAPI v3 (`/openapi/v3`) via `client-go/openapi` and `client-go/openapi3`

**English:** OpenAPI is used for schema-aware tooling (validation, generators, generic clients, apply helpers).

**Hinglish:** Discovery tells you “resource exists”, OpenAPI tells you “resource ka shape kya hai”.

---

## 1. OpenAPI v2 via discovery (`/openapi/v2`)

The discovery client exposes `OpenAPISchema()` (see [`../../discovery/discovery_client.go`](../../discovery/discovery_client.go)):

- fetches `/openapi/v2`
- requests protobuf mime type
- unmarshals into `openapiv2.Document`

```mermaid
sequenceDiagram
  participant D as DiscoveryClient
  participant API as APIServer
  D->>API: GET /openapi/v2 (Accept: protobuf)
  API-->>D: OpenAPI v2 document
  D-->>D: proto.Unmarshal -> Document
```

---

## 2. OpenAPI v3 discovery map (`/openapi/v3`)

client-go’s `openapi.Client` (`client-go/openapi/client.go`) fetches `/openapi/v3` and parses the “discovery map” of GroupVersions to schema URLs with cache-busting hashes.

See [`../../openapi/client.go`](../../openapi/client.go):

- `Paths()` returns a map of API paths (like `apis/apps/v1`) to GroupVersion objects
- it normalizes server-relative URLs and preserves client-side prefixes

```mermaid
flowchart TD
  Root["GET /openapi/v3\n(OpenAPIV3Discovery map)"] --> Paths["paths: map[apiPath] -> schema URL"]
  Paths --> GVDoc["GET schema URL\n(e.g. /openapi/v3/apis/apps/v1?hash=...)"]
```

The discovery client wires this into `OpenAPIV3()` (see [`../../discovery/discovery_client.go`](../../discovery/discovery_client.go)):

```go
func (d *DiscoveryClient) OpenAPIV3() openapi.Client {
    return openapi.NewClient(d.restClient)
}
```

---

## 3. OpenAPI v3 “Root” helper (`openapi3.Root`)

`client-go/openapi3` provides a `Root` interface that builds on the v3 discovery map:

- `GroupVersions()` enumerates all supported groupversions
- `GVSpec(gv)` fetches and unmarshals the GroupVersion schema into `spec3.OpenAPI`
- `GVSpecAsMap(gv)` returns unstructured JSON map

See [`../../openapi3/root.go`](../../openapi3/root.go).

```mermaid
flowchart LR
  Disc[openapi.Client Paths()] --> Root[openapi3.NewRoot]
  Root --> GVs[GroupVersions()]
  Root --> Spec[GVSpec(gv)]
  Root --> Map[GVSpecAsMap(gv)]
```

---

## 4. How this is used in practice

Common schema-driven use cases:

- **Generic tooling**: print tables, validate manifests, discover fields
- **Dynamic controllers**: better error messages and partial validation
- **Apply/extract helpers**: schema helps with strategic behaviors (SSA still server-side authoritative)

**Hinglish:** OpenAPI is awesome for tooling, but controllers should still treat the apiserver as the source of truth.

---

## 5. Caching considerations

- v3 schema URLs include a `hash` param; servers can update it when schemas change.
- For large clusters, fetching all groupversion schemas can be expensive—cache intelligently.

---

## 6. References

- Discovery OpenAPI v2/v3: [`../../discovery/discovery_client.go`](../../discovery/discovery_client.go)
- OpenAPI v3 discovery client: [`../../openapi/client.go`](../../openapi/client.go)
- OpenAPI v3 root helper: [`../../openapi3/root.go`](../../openapi3/root.go)
