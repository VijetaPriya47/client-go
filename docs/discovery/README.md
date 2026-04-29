# `discovery` (API discovery) + `restmapper` (mapping)

This page covers:

- `k8s.io/client-go/discovery`: discovering server-supported API groups, versions, and resources.
- `k8s.io/client-go/restmapper`: converting that discovery into a **RESTMapper** (Kind ↔ Resource, preferred versions, etc.).

**English:** Discovery answers “what exists on this cluster?” and mapping answers “how do I address it?”

**Hinglish:** Cluster pe APIs change hote rehte hain (CRDs add/remove, API versions shift). Discovery + RESTMapper milke “runtime pe correct endpoint” choose karne mein help karte hain.

---

## 1. What you get from discovery

The discovery package’s purpose is succinct in [`../../discovery/doc.go`](../../discovery/doc.go): it provides ways to discover server-supported API groups, versions, and resources.

The central interface is `DiscoveryInterface` (see [`../../discovery/discovery_client.go`](../../discovery/discovery_client.go)), which includes:

- `ServerGroups()` → API groups + versions + preferred version
- `ServerResourcesForGroupVersion("group/version")` → resource list for one GV
- `ServerGroupsAndResources()` / preferred variants → bulk discovery
- `ServerVersion()` → version info
- `OpenAPISchema()` / `OpenAPIV3()` → schema endpoints

```mermaid
flowchart TD
  D[DiscoveryInterface] --> G[ServerGroups]
  D --> R[ServerResourcesForGroupVersion]
  D --> GR[ServerGroupsAndResources]
  D --> V[ServerVersion]
  D --> OA2[OpenAPISchema]
  D --> OA3[OpenAPIV3]
```

---

## 2. Aggregated discovery vs legacy discovery (why Accept headers matter)

Modern clusters can serve **aggregated discovery** (apidiscovery.k8s.io) which can return groups and (sometimes) resources more efficiently.

In [`../../discovery/discovery_client.go`](../../discovery/discovery_client.go), you can see accept constants like:

- `AcceptV1` (legacy)
- `AcceptV2Beta1`, `AcceptV2` (aggregated)

**Hinglish:** Legacy discovery (`/api`, `/apis`) still exists, but aggregated discovery can reduce round-trips. Client picks best format it can.

---

## 3. Cached discovery: don’t re-download the world every time

Discovery can be expensive (many groups/versions/resources + OpenAPI). The repo provides cached discovery wrappers that implement `CachedDiscoveryInterface`.

### 3.1 Disk cache (`discovery/cached/disk`)

See [`../../discovery/cached/disk/cached_discovery.go`](../../discovery/cached/disk/cached_discovery.go):

- caches `servergroups.json`
- caches `serverresources.json` under per-groupVersion directories
- uses **TTL** and file mtime to decide freshness
- supports `Invalidate()` and a `Fresh()` signal

```mermaid
flowchart LR
  Call[ServerGroups or ServerResourcesForGroupVersion] --> TryCache{cache hit\nand not expired?}
  TryCache -->|yes| ReturnCached[return cached JSON decode]
  TryCache -->|no| Live[delegate discovery call]
  Live --> Write[write cache file]
  Write --> ReturnLive[return live result]
```

**Invalidate behavior (important):** after `Invalidate()`, the disk cache ignores files not created by the current process (see the `invalidated` / `ourFiles` logic). Hinglish: “force fresh fetch”, especially when CRDs are added/removed.

### 3.2 Memory cache (`discovery/cached/memory`)

There is also an in-memory cache (`discovery/cached/memory/memcache.go`) for situations where you don’t want disk I/O.

---

## 4. RESTMapper: Kind ↔ Resource at runtime

When you’re doing generic tooling (kubectl-like) you often start with a Kind (or user input like “deploy”) and need:

- the **preferred** GroupVersionKind
- the matching **GroupVersionResource**
- whether the resource is namespaced

That conversion is handled via `meta.RESTMapper` (from apimachinery), and client-go’s `restmapper` package builds one using discovery results.

### 4.1 Build group resources from discovery

[`../../restmapper/discovery.go`](../../restmapper/discovery.go) provides:

- `GetAPIGroupResources(cl discovery.DiscoveryInterface)` which calls `ServerGroupsAndResources()`
- `NewDiscoveryRESTMapper(...)` which constructs mappers per discovered group/version/resources

```mermaid
flowchart TD
  DC[DiscoveryInterface] --> AGR[GetAPIGroupResources]
  AGR --> GR["[]APIGroupResources\n(group + VersionedResources)"]
  GR --> M[NewDiscoveryRESTMapper]
  M --> RM[meta.RESTMapper]
```

### 4.2 Preferred versions and priority rules

`NewDiscoveryRESTMapper` sets priorities:

- core `/v1` first
- group preferred versions first
- non-preferred versions later

**Hinglish:** Same Kind multiple versions mein ho sakta hai; mapper “best default” pick karta hai—but aap explicitly choose kar sakte ho when needed.

### 4.3 Deferred + cached RESTMapper

`DeferredDiscoveryRESTMapper` lazily initializes the mapper on first use and can be reset:

- `NewDeferredDiscoveryRESTMapper(cl discovery.CachedDiscoveryInterface)`
- `Reset()` invalidates cache and rebuilds next time

This is in [`../../restmapper/discovery.go`](../../restmapper/discovery.go).

```mermaid
sequenceDiagram
  participant User
  participant DRM as DeferredDiscoveryRESTMapper
  participant CD as CachedDiscoveryInterface
  participant RM as RESTMapper(delegate)
  User->>DRM: RESTMapping(Kind)
  DRM->>CD: discovery (if delegate nil)
  CD-->>DRM: groups+resources (cached or live)
  DRM-->>User: mapping result
  User->>DRM: Reset()
  DRM->>CD: Invalidate()
```

---

## 5. Practical guidance (Hinglish-heavy)

- **If CRDs are installed/uninstalled** while your process is running: call `Invalidate()` on cached discovery and `Reset()` on deferred RESTMapper.\n
  Hinglish: “warna mapper purana data use karke ‘resource not found’ de sakta hai.”
- **Don’t call discovery on hot paths** (like per-reconcile): cache it.\n
  Hinglish: discovery ko “startup time” pe karo, not every loop.
- **Be resilient to partial errors:** bulk discovery can return partial lists with errors; handle non-nil slices + non-nil error carefully.

---

## 6. References

- Discovery package marker: [`../../discovery/doc.go`](../../discovery/doc.go)
- Discovery interfaces + accept formats: [`../../discovery/discovery_client.go`](../../discovery/discovery_client.go)
- Disk cached discovery: [`../../discovery/cached/disk/cached_discovery.go`](../../discovery/cached/disk/cached_discovery.go)
- RESTMapper builders: [`../../restmapper/discovery.go`](../../restmapper/discovery.go)
