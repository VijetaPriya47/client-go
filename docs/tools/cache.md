# `tools/cache` (deep dive)

**Related:** [Architecture](architecture.md), [Glossary](glossary.md)  
**Next:** [Workqueue deep dive](util/workqueue.md), [Typed controller skeleton](quickstarts/controller-skeleton.md)

This page explains the **client-go informer cache stack** in `k8s.io/client-go/tools/cache`: **Reflector**, **DeltaFIFO**, **Store/Indexer**, and **SharedInformer**.

**English:** `tools/cache` is the controller foundation: it turns expensive “poll the API” into a local cache kept fresh by LIST/WATCH.

**Hinglish:** API server pe har reconcile mein LIST/GET maaroge toh load badhega. Informer cache ka point yeh hai: “ek baar watch chalao, local memory mein state rakho, reconcile lister se karo”.

If you want the high-level architecture picture first, see **[Architecture](../architecture.md)** and contributor-oriented [`../../ARCHITECTURE.md`](../../ARCHITECTURE.md).

---

## 1. Core promise: eventually-consistent local cache

`SharedInformer` docs (see [`../../tools/cache/shared_informer.go`](../../tools/cache/shared_informer.go)) define a strong conceptual contract:

- Cache starts empty and is populated during `Run()`.
- Cache is **eventually consistent** with the apiserver’s authoritative state (barring persistent failures).
- Notifications to a given handler are **sequential**; ordering is guaranteed per object key (but not across keys).
- Handlers must be **fast**; heavy work belongs in `util/workqueue` (the docs explicitly mention this).

```mermaid
flowchart LR
  API[APIServer] -->|LIST| R[Reflector]
  API -->|WATCH| R
  R --> F[DeltaFIFO]
  F --> S[Store/Indexer]
  S --> H[Handlers]
  H -->|enqueue keys| Q[(workqueue)]
  Q --> W[Workers reconcile\n(read via Lister/Indexer)]
  W -->|writes| API
```

---

## 2. The moving parts (what each component does)

### 2.1 ListerWatcher: “how to list + watch”

At the bottom, the informer needs a `ListerWatcher` (LIST + WATCH). Higher-level helpers build this for you, e.g. the example uses `cache.NewListWatchFromClient(...)` in [`../../examples/workqueue/main.go`](../../examples/workqueue/main.go).

### 2.2 Reflector: LIST once, then WATCH forever (with relist recovery)

A **Reflector** performs:

1. LIST to get a consistent snapshot (resourceVersion)
2. WATCH starting from that resourceVersion
3. On errors (timeout, RV too old, network), it backs off and repeats

**Hinglish:** Reflector ka job hai “server se updates stream karo” and “failure hua toh smart relist karo”; controller logic ko watch complexity se bachata hai.

### 2.3 DeltaFIFO: accumulate deltas per key, keep FIFO keys unique

`DeltaFIFO` is a producer-consumer queue where:

- The producer is typically the **Reflector**.
- The consumer is the internal controller loop that updates the Store/Indexer and then triggers handler notifications.

Key ideas from [`../../tools/cache/delta_fifo.go`](../../tools/cache/delta_fifo.go):

- For a given key, the queue stores a **slice of deltas** (Added/Updated/Deleted/Sync/Replaced/…).
- The FIFO key list contains **no duplicates**: a key is queued iff it exists in the accumulator map.
- `Pop()` returns **Deltas** (not a single object) so the consumer sees “everything that happened since last pop.”

```mermaid
flowchart TD
  subgraph fifo [DeltaFIFO internals]
    KQ["queue: []key (unique)"]
    ACC["items: map[key]Deltas"]
  end
  R[Reflector] -->|Add/Update/Delete| ACC
  ACC -->|if first delta for key| KQ
  Consumer[Controller process loop] -->|Pop()| KQ
  KQ -->|key| ACC
  ACC -->|Deltas| Consumer
```

### 2.4 Store / Indexer: local snapshot + indexes

- A `Store` is the simplest cache interface (add/update/delete/list/get by key).
- An `Indexer` extends a Store with indexes so controllers can query by secondary keys.

### 2.5 SharedInformer / SharedIndexInformer: multiplex handlers over one watch

One watch stream is expensive. A shared informer allows multiple handlers (and multiple controllers) to attach to one underlying reflector + cache.

**Hinglish:** “Same resource ko 5 controllers dekh rahe hain” toh 5 watches nahi—one shared informer, multiple handlers.

---

## 3. LIST/WATCH lifecycle and sync gates

### 3.1 Initial sync: why `HasSynced` matters

Informer caches are empty at start. Controllers usually gate workers on cache sync:

- start informer
- wait for `WaitForCacheSync` / `WaitForNamedCacheSync...`
- then start workers

```mermaid
sequenceDiagram
  participant Main
  participant Inf as Informer
  participant Store as Indexer/Store
  participant Q as Workqueue
  Main->>Inf: Run()
  Inf->>Store: initial LIST -> populate
  Main->>Inf: WaitForCacheSync
  Inf-->>Main: synced=true
  Main->>Q: start workers
```

### 3.2 Resync vs relist: don’t confuse them

- **Resync**: synthetic update notifications for all objects in the local cache. It does **not** necessarily talk to the apiserver.
  Hinglish: “same objects ko dubara process karna, just in case”.
- **Relist**: a new LIST to the apiserver, typically after watch errors or resourceVersion expiry.
  Hinglish: “server se fresh snapshot lo”.

DeltaFIFO uses `Sync` (synthetic) and `Replaced`/`ReplacedAll` (relist-related) delta types (see `DeltaType` list in [`../../tools/cache/delta_fifo.go`](../../tools/cache/delta_fifo.go)).

```mermaid
flowchart LR
  ResyncTick[Resync tick] -->|synthetic| SyncDelta[Sync/SyncAll delta]
  WatchError[Watch error] -->|relist| ReplaceDelta[Replaced/ReplacedAll delta]
```

---

## 4. Low-level controller loop: “Reflector pumps, consumer pops”

The internal controller (used by shared informers) is described in [`../../tools/cache/controller.go`](../../tools/cache/controller.go):

- It creates and runs a Reflector to pump into the Queue (**DeltaFIFO**).
- It repeatedly `Pop()`s from the queue and calls a Process function.

```mermaid
flowchart TD
  LW[ListerWatcher] --> R[Reflector]
  R --> Q[DeltaFIFO]
  Q -->|Pop Deltas| P[ProcessFunc]
  P -->|apply to| IDX[Indexer/Store]
  IDX -->|then notify| Handlers[ResourceEventHandlers]
```

**Important subtlety:** `DeltaFIFO` docs warn about calling `Pop()` in parallel: multiple consumers can observe “slightly different versions of the same object.” Shared informers typically keep pop-processing single-threaded; parallelism is moved to **workqueues** in user code.

---

## 5. Handler performance: why keys (not objects) are standard

Event handlers receive objects and are invoked on cache updates. The `SharedInformer` contract says: lengthy processing should be passed off through a `util/workqueue`.

**Practical rule:** handler does:

1. compute key (`MetaNamespaceKeyFunc` / `DeletionHandlingMetaNamespaceKeyFunc`)
2. enqueue key

Worker does:

1. `Get(key)` from queue
2. read latest object from indexer/lister
3. reconcile + retries + writes

---

## 6. Common gotchas (Hinglish explanations)

- **No global ordering across keys:** per-key order is maintained, but across keys there’s no total order.\n
  Hinglish: “PodA vs PodB updates ka strict order guarantee nahi.”
- **Delete tombstones:** deletes can be delivered as tombstones; key funcs differ for deletes.\n
  Hinglish: delete ka obj kabhi wrapper hota hai—use deletion-aware key func.
- **UID reuse scenario:** an object deleted and recreated with same namespace/name can look like an update unless you compare `ObjectMeta.UID`.\n
  Hinglish: “same name, naya object”—UID compare karo if it matters.

---

## 7. References in this repo

- Package purpose: [`../../tools/cache/doc.go`](../../tools/cache/doc.go)
- Informer contract + “handlers should be fast”: [`../../tools/cache/shared_informer.go`](../../tools/cache/shared_informer.go)
- DeltaFIFO model: [`../../tools/cache/delta_fifo.go`](../../tools/cache/delta_fifo.go)
- Low-level controller loop: [`../../tools/cache/controller.go`](../../tools/cache/controller.go)
- Example wiring: [`../../examples/workqueue`](../../examples/workqueue)
- Workqueue boundary: [`../util/workqueue.md`](../util/workqueue.md)
