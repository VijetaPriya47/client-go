# `rest` (REST client + `rest.Config`)

This page covers the `k8s.io/client-go/rest` layer: how client-go builds and executes HTTP requests against the apiserver.

**English:** `rest` is the foundation under typed/dynamic clients. It defines `rest.Config`, builds the transport, and provides a chainable request builder.

**Hinglish:** Typed/dynamic sab kuch last mein HTTP hi hai. `rest` wahi plumbing hai—auth, TLS, QPS/Burst throttling, retries, timeouts, aur request builder.

---

## 1. `rest.Config`: the knobs that matter

`rest.Config` lives in [`../../rest/config.go`](../../rest/config.go). Key knobs:

- **`Host`**: apiserver base URL
- **`TLSClientConfig`**: CA/cert/key, server name, insecure mode
- **`BearerToken` / `BearerTokenFile`**: auth
- **`ExecProvider` / `AuthProvider`**: external credential flows
- **`UserAgent`**
- **`QPS` / `Burst` / `RateLimiter`**: client-side throttling
- **`Timeout`**: per-request cap
- **`Transport` / `WrapTransport`**: custom RoundTripper injection

```mermaid
flowchart TD
  Cfg[rest.Config] --> T[transport (TLS + auth wrappers)]
  Cfg --> RL[RateLimiter\n(QPS/Burst or explicit)]
  Cfg --> Ser[NegotiatedSerializer]
  T --> RC[RESTClient]
  RL --> RC
  Ser --> RC
```

### 1.1 Throttling: QPS/Burst vs explicit RateLimiter

From the comments in [`../../rest/config.go`](../../rest/config.go):

- `QPS == 0` uses defaults (`DefaultQPS` = 5)
- `Burst == 0` uses defaults (`DefaultBurst` = 10)
- setting `RateLimiter` overrides QPS/Burst

**Hinglish:** Controller spam avoid karne ke liye QPS/Burst tune karo. High-scale controllers mein defaults often too low or too high depending on cluster load.

---

## 2. Request builder anatomy

The request builder is implemented in [`../../rest/request.go`](../../rest/request.go). A request is assembled as structured fields:

- verb (`Get`, `Post`, `Put`, `Delete`, …)
- namespace/resource/name/subresource
- query params and headers
- body
- timeout, retries, backoff, rate limiter

Conceptually:

```mermaid
flowchart LR
  B[Request builder\n(Verb/Resource/Name/...)] --> URL[Resolved URL path + query]
  B --> H[Headers\n(Accept/Content-Type/Auth...)]
  B --> Body[Body (object or bytes)]
  URL --> Do[Do(ctx)]
  H --> Do
  Body --> Do
  Do --> Into[Into(obj) / DoRaw / Stream]
```

**Hinglish:** Builder style ka benefit: you assemble intent first, then execute at the end—error handling centralized.

---

## 3. Common REST shapes you’ll see in higher-level clients

Even if you never call `rest` directly, typed/dynamic clients generate requests like:

- **Namespaced resource**: `/api/v1/namespaces/{ns}/pods/{name}`
- **Cluster-scoped**: `/apis/rbac.authorization.k8s.io/v1/clusterroles/{name}`
- **Subresource**: `/.../pods/{name}/status` or `/.../pods/{name}/log`
- **Watch**: same as list + `watch=1` and resourceVersion parameters

```mermaid
flowchart TD
  Base["/api or /apis"] --> GV["/v1 or /{group}/{version}"]
  GV --> NS["/namespaces/{ns} (optional)"]
  NS --> Res["/{resource}"]
  Res --> Name["/{name} (optional)"]
  Name --> Sub["/{subresource} (optional)"]
```

---

## 4. Timeouts, retries, and backoff (how to think about them)

From [`../../rest/request.go`](../../rest/request.go), requests carry:

- a **rate limiter** (client-side)
- a **backoff manager**
- a **maxRetries** concept (implementation detail)

Practical rules:

- **Idempotency matters**: retries on non-idempotent writes can create duplicates if not guarded.
- For controllers, prefer reconcile-style idempotent writes (PATCH/SSA) and treat retries as normal.

**Hinglish:** Retries “free” nahi hote. Write calls ko idempotent rakho, warna duplicate side effects risk.

---

## 5. Content negotiation (JSON / protobuf / CBOR)

`rest.Config` includes `ContentType` and `AcceptContentTypes`. Many typed clients prefer protobuf for performance when possible; dynamic client defaults to JSON (see `dynamic.ConfigFor` in [`../../dynamic/simple.go`](../../dynamic/simple.go)).

**Hinglish:** Wire format choice performance impact karta hai (CPU + bandwidth), but correctness/compatibility first.

---

## 6. When you’d use `rest` directly

- You need an endpoint not covered by typed/dynamic clients.
- You’re building generic tooling with custom resource paths.
- You need fine-grained control over headers, retries, or streaming.

If you’re building controllers, prefer:

- typed clients: [`../kubernetes/README.md`](../kubernetes/README.md)
- dynamic clients: [`../dynamic/README.md`](../dynamic/README.md)
- informers/workqueues: [`../tools/cache.md`](../tools/cache.md), [`../util/workqueue.md`](../util/workqueue.md)

---

## 7. References

- `rest.Config`: [`../../rest/config.go`](../../rest/config.go)
- Request builder: [`../../rest/request.go`](../../rest/request.go)
- Transport building (next): [`../transport/README.md`](../transport/README.md)
