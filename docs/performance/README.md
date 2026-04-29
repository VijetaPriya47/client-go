# Performance & scale (controllers + clients)

This page is a cross-cutting guide for scaling `client-go` based controllers and tools.

**English:** Performance issues usually come from (a) too many API requests, (b) expensive object processing, (c) unbounded retries/hot loops, or (d) poorly tuned concurrency/backoff.

**Hinglish:** Most “controller slow hai” problems boil down to: apiserver ko zyada hit kar rahe ho, informer handler heavy hai, workqueue backlog grow ho rahi hai, ya rate limiting/backoff wrong tune hai.

---

## 1. The golden architecture for scale

You want this separation:

- **Informer**: LIST/WATCH once, maintain cache (`tools/cache`)
- **Handlers**: compute key, enqueue (fast)
- **Workers**: reconcile (slow), retries, API writes

```mermaid
flowchart TD
  API[APIServer] --> Inf[Informer cache\n(Reflector/DeltaFIFO/Indexer)]
  Inf --> H[Handlers\n(very fast)]
  H --> Q[(workqueue)]
  Q --> W[Workers\n(reconcile + retries)]
  W --> API
```

---

## 2. Client-side throttling: `rest.Config` QPS/Burst

`rest.Config` exposes:

- `QPS`, `Burst`, and `RateLimiter` (see [`../../rest/config.go`](../../rest/config.go))

Important notes from the config comments:

- `QPS == 0` → defaults (`DefaultQPS = 5`)
- `Burst == 0` → defaults (`DefaultBurst = 10`)
- `RateLimiter` overrides QPS/Burst
- setting `QPS < 0` disables client-side rate limiting (dangerous unless you know why)

```mermaid
flowchart LR
  Calls[Your client calls] --> RL{RateLimiter?}
  RL -->|explicit| Token[custom RateLimiter]
  RL -->|none| QB[QPS/Burst token bucket]
  Token --> HTTP[HTTP requests]
  QB --> HTTP
```

**Hinglish:** Defaults are conservative. But don’t “just bump QPS to 1000”—apiserver latency and APF behavior still apply.

---

## 3. Informer resync: understand what it costs

Resync is **local**: it replays “update” notifications from the local cache to handlers. It does **not** necessarily call the apiserver.

SharedInformer docs in [`../../tools/cache/shared_informer.go`](../../tools/cache/shared_informer.go) explain this clearly:

- resync is “deliver an update notification for every object in the cache”
- actual resync intervals can be longer due to load/scheduling

```mermaid
flowchart TD
  Tick[Resync tick] --> Replay[Replay local objects]
  Replay --> Handler[Handler code]
  Handler --> Q[(workqueue)]
```

**Hinglish:** Resync = CPU cost in *your* process. If you have 500k objects and resync is short, you’re basically running a periodic full scan.

---

## 4. TransformFunc: the memory/perf lever (very sensitive)

`DeltaFIFO` supports a `TransformFunc` (see [`../../tools/cache/delta_fifo.go`](../../tools/cache/delta_fifo.go)).

Key semantics from the code comments:

- purpose: strip fields you don’t care about to reduce memory
- called **while inserting** into notification queue → *extremely performance sensitive*
- should be **idempotent**
- safe to mutate in place (v1.27+), but be careful about unexpected sharing

```mermaid
flowchart LR
  Obj[Object from LIST/WATCH] --> TF[TransformFunc]
  TF --> Reduced[Reduced object]
  Reduced --> FIFO[DeltaFIFO/Indexer]
```

**Hinglish:** TransformFunc is like “hot path sanitizer”. Slow transform = slower watch ingestion = more lag.

---

## 5. Workqueue tuning: rate limiting, depth, and metrics

### 5.1 Avoid hot loops with delaying/rate-limiting queues

Use:

- `NewTypedDelayingQueue` / `AddAfter`
- `NewTypedRateLimitingQueue` / `AddRateLimited` / `Forget`

See deep dive: [`../util/workqueue.md`](../util/workqueue.md).

### 5.2 Observe queue health via metrics

`util/workqueue` supports pluggable metrics providers (`MetricsProvider`) (see [`../../util/workqueue/metrics.go`](../../util/workqueue/metrics.go)).

Metrics you typically care about:

- **depth** (queue length)
- **adds** (ingress rate)
- **latency** (time in queue)
- **workDuration** (processing time)
- unfinished work / longest running processor

```mermaid
flowchart TD
  Adds[queue.Add] --> Depth[depth gauge]
  Get[queue.Get] --> Lat[latency histogram]
  Done[queue.Done] --> Dur[workDuration histogram]
```

**Hinglish:** If depth is growing and latency is rising, you’re under-provisioned or reconciling too slowly. Add workers, optimize reconcile, or reduce event churn.

---

## 6. Watch bookmarks and relists (controller lag control)

In large clusters, watch streams can drop; reflectors relist and resume. Bookmarks help restart from a newer resourceVersion.

If you see frequent relists, you’ll often observe:

- higher API load
- more `Replaced`/`ReplacedAll` events in DeltaFIFO
- increased controller lag

```mermaid
flowchart LR
  LIST[LIST (snapshot)] --> WATCH[WATCH stream]
  WATCH -->|error| Relist[re-LIST + resume]
  WATCH -->|BOOKMARK| RV[resourceVersion hint]
```

---

## 7. Practical checklist (fast wins)

- **Handlers**: only enqueue keys; no API calls.
- **Workers**: use idempotent reconcile; retry via rate-limiting queue.
- **Cache sync**: don’t start workers before `WaitForCacheSync`.
- **QPS/Burst**: tune per controller; avoid disabling rate limiting unless necessary.
- **Resync**: keep resync conservative; prefer event-driven reconciles.
- **TransformFunc**: only if you’re memory bound; keep it tiny and idempotent.
- **Metrics**: watch queue depth/latency/work duration.

---

## 8. References

- REST config throttling: [`../../rest/config.go`](../../rest/config.go)
- SharedInformer resync contract: [`../../tools/cache/shared_informer.go`](../../tools/cache/shared_informer.go)
- TransformFunc comments: [`../../tools/cache/delta_fifo.go`](../../tools/cache/delta_fifo.go)
- Workqueue metrics: [`../../util/workqueue/metrics.go`](../../util/workqueue/metrics.go)
