# Resilience & reliability (retries, backoff, idempotency)

This page focuses on “how to not melt down” when the API server is slow, flaky, or rate limiting you.

**English:** Reliability is a combination of idempotent reconciliation, bounded retries, and careful backoff/throttling.

**Hinglish:** Failures normal hain. Important yeh hai ki tum retry ko controlled rakho (no hotloop), aur writes idempotent ho.

---

## 1. Controller-level vs HTTP-level retries

There are two retry layers:

1. **Controller/workqueue retries**: requeue keys with rate limiting (`util/workqueue`).
2. **REST request retries**: retry the same HTTP call when the server asks you to (429/5xx with `Retry-After`), or when errors are deemed retryable.

```mermaid
flowchart TD
  Err[Failure] --> Layer{where to retry?}
  Layer -->|business logic failed| Q[(workqueue AddRateLimited)]
  Layer -->|HTTP response Retry-After| REST[rest WithRetry]
  Q --> Later[retry later]
  REST --> Attempt[retry same request]
```

**Hinglish:** Controller retry = “reconcile again later”. REST retry = “same request again because server said wait”.

---

## 2. REST retry behavior: `WithRetry` and `Retry-After`

client-go implements request retry logic in [`../../rest/with_retry.go`](../../rest/with_retry.go).

Key behaviors from the code:

- retries are bounded by `maxRetries`
- a retry happens when:
  - server returns **429** (TooManyRequests) or **5xx**, AND `Retry-After` is present, or
  - an error is marked retryable by `IsRetryableErrorFunc` (then an artificial Retry-After is used)
- before a retry:
  - it sleeps for `max(BackoffManager.CalculateBackoff, Retry-After)`
  - it applies client-side throttling (`tryThrottleWithInfo`)

```mermaid
sequenceDiagram
  participant C as rest.Request
  participant S as APIServer
  C->>S: HTTP attempt #1
  S-->>C: 429 + Retry-After: 2
  Note over C: sleep=max(backoff,2s)\nthen throttle
  C->>S: HTTP attempt #2
  S-->>C: success or error
```

**Hinglish:** Retry-After is the server telling you “bhai wait kar”. Client respects it (and also backoff).

---

## 3. Idempotency: the real foundation

Retries are only safe when your operation is idempotent.

Common controller-safe patterns:

- **Reconcile from desired state** (don’t assume previous attempt partially succeeded).
- Prefer **PATCH/SSA** for writes where appropriate.
- Use optimistic concurrency patterns for Update (RetryOnConflict) for typed CRUD (see example in `examples/create-update-delete-deployment`).

```mermaid
flowchart TD
  Key[work key] --> Read[Read latest state\n(from cache)]
  Read --> Decide[Compute desired changes]
  Decide --> Write[Idempotent write\n(PATCH/SSA)]
  Write -->|success| Done[Forget key]
  Write -->|fail| Retry[AddRateLimited]
```

---

## 4. Bound and observe retries

At controller layer:

- cap requeues (`NumRequeues(key) < N`)
- `Forget(key)` on success and on “drop”

At REST layer:

- keep `maxRetries` conservative
- prefer request timeouts (`rest.Config.Timeout`) so hung calls don’t block indefinitely

**Hinglish:** Unbounded retries = self-DDOS. Bounded retries + metrics = stable system.

---

## 5. Rate limiting and APF

Client-side QPS/Burst (`rest.Config`) and server-side APF (Priority and Fairness) interact:

- if QPS/Burst is too high, you’ll get 429s
- if QPS/Burst is too low, your controller lags

The best answer is “measure and tune”, using queue depth/latency and request metrics.

---

## 6. References

- REST retry logic: [`../../rest/with_retry.go`](../../rest/with_retry.go)
- REST config timeouts/throttling: [`../../rest/config.go`](../../rest/config.go)
- Workqueue retry patterns: [`../util/workqueue.md`](../util/workqueue.md)
- Controller pipeline context: [`../architecture.md`](../architecture.md)
