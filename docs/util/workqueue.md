# `util/workqueue` (deep dive)

**Related:** [Architecture](architecture.md), [Glossary](glossary.md)  
**Next:** [Workqueue example walkthrough](examples/workqueue.md)

This page explains how **`k8s.io/client-go/util/workqueue`** behaves and how to use it correctly in the **Go controller pattern**.

**English:** `workqueue` gives you a concurrency-safe queue with **dedup**, **requeue semantics**, optional **delays**, and optional **rate limiting**.

**Hinglish:** Informer se aane wale events “bahut zyada” ho sakte hain. `workqueue` ek **buffer + retry boundary** hai: handler sirf key queue mein daalta hai, worker side par heavy reconcile hota hai—with sane retry/backoff.

If you want the full end-to-end pipeline (Reflector → Indexer → handlers → queue → workers), start at **[Architecture](../architecture.md)**.

---

## 1. Quick glossary (controller vocabulary)

- **Key**: Usually a stable `namespace/name` string (from `cache.MetaNamespaceKeyFunc`). Queue should contain **keys**, not whole objects.
- **Handler**: Informer callback (`AddFunc`/`UpdateFunc`/`DeleteFunc`) that enqueues keys.
- **Worker**: Goroutine that loops `Get()` → reconcile → `Done()` and uses `Forget()`/`AddRateLimited()` when rate limiting is enabled.

---

## 2. What problems does `workqueue` solve?

### 2.1 Dedup + “stingy” processing

The base queue tracks two sets internally—conceptually **dirty** and **processing**—so the same key:

- **won’t be processed concurrently** (stingy)
- can be **requeued while processing** (by calling `Add` again), which triggers another pass after `Done`
- duplicate adds before processing are **coalesced** (no hotloop from repeated events)

This behavior is described in [`../../util/workqueue/doc.go`](../../util/workqueue/doc.go) and implemented in [`../../util/workqueue/queue.go`](../../util/workqueue/queue.go).

### 2.2 Separation of concerns (watch path vs reconcile path)

**Hinglish:** Watch stream ko “block” mat karo. Handler lightweight rakho; worker slow ho sakta hai.

```mermaid
flowchart TB
  subgraph watchIngress [Watch/Informer ingress - keep fast]
    W[Watch event] --> H[Event handler]
    H -->|"queue.Add(key)"| Q[(workqueue)]
  end
  subgraph reconcile [Workers - can be slow/retry]
    Q --> G["Get()"]
    G --> R[Reconcile]
    R --> D["Done()"]
  end
```

---

## 3. The interfaces: base, delaying, rate limiting

The package composes features as a layered interface stack:

```mermaid
flowchart TD
  Base[TypedInterface] --> Delaying[TypedDelayingInterface]
  Delaying --> RateLimited[TypedRateLimitingInterface]
  note1["RateLimited adds: AddRateLimited/Forget/NumRequeues"]
  note2["Delaying adds: AddAfter"]
  RateLimited --- note1
  Delaying --- note2
```

### 3.1 Base queue: `TypedInterface[T]`

From [`../../util/workqueue/queue.go`](../../util/workqueue/queue.go), the base interface is:

```go
type TypedInterface[T comparable] interface {
    Add(item T)
    Len() int
    Get() (item T, shutdown bool)
    Done(item T)
    ShutDown()
    ShutDownWithDrain()
    ShuttingDown() bool
}
```

**Important contract:** Every successful `Get()` **must** be followed by `Done(item)` exactly once.

### 3.2 Delaying queue: `TypedDelayingInterface[T]`

From [`../../util/workqueue/delaying_queue.go`](../../util/workqueue/delaying_queue.go):

```go
type TypedDelayingInterface[T comparable] interface {
    TypedInterface[T]
    AddAfter(item T, duration time.Duration)
}
```

### 3.3 Rate limiting: `TypedRateLimitingInterface[T]`

From [`../../util/workqueue/rate_limiting_queue.go`](../../util/workqueue/rate_limiting_queue.go):

```go
type TypedRateLimitingInterface[T comparable] interface {
    TypedDelayingInterface[T]
    AddRateLimited(item T)
    Forget(item T)
    NumRequeues(item T) int
}
```

**Hinglish:** Rate limiting ka matlab “immediately requeue” nahi—`When(item)` jitna backoff suggest kare, utna delay se add karo.

---

## 4. Base queue internals: `dirty`, `processing`, and FIFO

### 4.1 Internal state model

The base typed queue stores:

- **`queue`**: the ordered list (default FIFO slice)
- **`dirty`**: keys needing processing
- **`processing`**: keys currently being handled by a worker

```mermaid
stateDiagram-v2
  [*] --> Clean
  Clean --> QueuedDirty: Add(key)
  QueuedDirty --> Processing: Get()
  Processing --> Clean: Done() and not dirty
  Processing --> QueuedDirty: Add(key) while processing then Done()
  note right of Processing
    Key is not processed concurrently
  end note
```

### 4.2 Why `Done` can cause a requeue

The key detail: if a key is re-added while in `processing`, it stays/returns in `dirty`, so `Done(key)` pushes it back to the underlying queue. This prevents missed updates while keeping a hard “no parallel same key” rule.

**Hinglish:** Same key pe do workers ek saath nahi chalne chahiye (race), but “event aya” signal miss bhi nahi hona chahiye (consistency). `dirty` + `processing` milke dono solve karte hain.

---

## 5. Delaying queue: schedule work for later (no hotloop)

### 5.1 What `AddAfter` does

`AddAfter(item, duration)` places the item into a time-ordered structure and only calls `Add(item)` when the delay expires. This is specifically to avoid “retry immediately” hot loops.

### 5.2 Implementation intuition (priority queue + waiting loop)

In [`../../util/workqueue/delaying_queue.go`](../../util/workqueue/delaying_queue.go), `waitForPriorityQueue` is a min-heap ordered by `readyAt`, and a goroutine (`waitingLoop`) drains items whose `readyAt` is due.

```mermaid
flowchart LR
  A[AddAfter(item, d)] --> H[(min-heap by readyAt)]
  H -->|"waitingLoop\n(time-based)"| B["Add(item) into base queue"]
  B --> Q[(Typed queue: dirty/processing)]
```

**Hinglish:** `AddAfter` basically “calendar pe note” lagata hai. Time aaya toh note actual queue mein daal deta hai.

---

## 6. Rate limiting queue: retry with backoff and remember to `Forget`

The rate-limiting queue is a thin wrapper: `AddRateLimited(item)` becomes `AddAfter(item, rateLimiter.When(item))`.

```mermaid
sequenceDiagram
  participant Worker
  participant RL as RateLimiter
  participant Q as RateLimitingQueue
  participant DQ as DelayingQueue
  Worker->>Q: AddRateLimited(key)
  Q->>RL: When(key)
  RL-->>Q: duration
  Q->>DQ: AddAfter(key, duration)
```

### 6.1 The critical rule: `Forget` on success (and on terminal failure)

The interface explicitly warns:

- `Forget(item)` only clears the **rate limiter’s history** for that item (it does **not** call `Done`).
- If you never `Forget`, you may track failures “forever” and keep applying old backoff logic even after a success.

**Canonical controller pattern** is visible in [`../../examples/workqueue/main.go`](../../examples/workqueue/main.go):

- success: `queue.Forget(key)`
- retry: `queue.AddRateLimited(key)`
- drop after N: `queue.Forget(key)` + report

```mermaid
flowchart TD
  Get["Get()"] --> Sync[Reconcile(key)]
  Sync -->|success| Forget["Forget(key)"]
  Forget --> Done["Done(key)"]
  Sync -->|error & retries left| AddRL["AddRateLimited(key)"]
  AddRL --> Done
  Sync -->|error & retries exhausted| Drop["Forget(key) + report"]
  Drop --> Done
```

**Hinglish:** `Done` queue ka lock kholta hai; `Forget` rate limiter ka “memory” reset karta hai. Dono alag cheezein hain.

---

## 7. Shutdown and draining

When your controller is stopping, call `ShutDown()` on the queue (the example does this via `defer queue.ShutDown()` in `Run`). After shutdown:

- `Add` becomes a no-op (new work ignored)
- `Get()` eventually returns `shutdown=true` so workers can exit

If you need “finish what’s queued then stop”, use drain semantics (`ShutDownWithDrain` / `ShutDown` depending on wrapper type) carefully—draining is about letting in-flight work finish without accepting new work.

---

## 8. Practical guidance (what to do / what to avoid)

### 8.1 Do

- **Enqueue keys, not objects**: reduce memory churn; always read the latest from cache/lister.
- **Call `Done` exactly once** per `Get`.
- If rate limiting: **`Forget` on success** and on “drop”.
- Keep handler code minimal: compute key, enqueue.

### 8.2 Avoid

- Doing API writes inside informer handlers (“watch path becomes slow”).
- Calling `Get` from multiple workers on a queue type that doesn’t guarantee single-key exclusivity *unless* you’re okay with per-key parallelism rules (base workqueue ensures per-item exclusivity; other queue-like structures in other packages may not).
- Using queue length as a correctness signal (`Len()` is informational only).

---

## 9. References in this repo

- Implementation: [`../../util/workqueue`](../../util/workqueue)
  - base queue: [`../../util/workqueue/queue.go`](../../util/workqueue/queue.go)
  - delaying: [`../../util/workqueue/delaying_queue.go`](../../util/workqueue/delaying_queue.go)
  - rate limiting: [`../../util/workqueue/rate_limiting_queue.go`](../../util/workqueue/rate_limiting_queue.go)
- End-to-end sample: [`../../examples/workqueue`](../../examples/workqueue)
- System-level view: **[Architecture](../architecture.md)** and [`../../ARCHITECTURE.md`](../../ARCHITECTURE.md)
