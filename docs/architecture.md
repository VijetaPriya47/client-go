# Architecture

**Related:** [Project overview](project-overview.md), [Glossary](glossary.md)  
**Next:** [`tools/cache` deep dive](tools/cache.md) → [`util/workqueue` deep dive](util/workqueue.md)

This document deepens the contributor-oriented summary in [`ARCHITECTURE.md`](../ARCHITECTURE.md) with emphasis on the **client-go controller pattern** and the role of **`util/workqueue`**: it is the **boundary** between high-churn **watch/list** traffic and your **reconcile** logic. Explanations mix **English** with **Hinglish** for intuition; **code and identifiers stay in English**.

---

## 1. Configuration vs runtime

**Separation of concerns:** Loading *how* to connect (kubeconfig, in-cluster service account, master URL) is **not** the same as *using* the client. The in-memory handle is **`rest.Config`**; factories are:

- **`tools/clientcmd`**: parse and merge kubeconfig, contexts, exec auth—see [`tools/clientcmd`](../tools/clientcmd).
- **`rest.InClusterConfig`**: pod-mounted credentials and cluster DNS for the apiserver.

**Runtime stack:** `rest.Config` drives construction of **HTTP transport** (often a **chain of `http.RoundTripper`**: auth, user agents, debugging). That is the single place where **Authorization** headers and TLS** attach; all higher clients share it. This matches the “REST Client” and “Client Configuration” sections in [`ARCHITECTURE.md`](../ARCHITECTURE.md).

**Hinglish:** Socho `rest.Config` *driving license* hai, `RoundTripper` *car ke filters* (pehle token lagao, phir request bhejo).

---

## 2. REST client behavior (summary)

The low-level **`rest.Client`** uses a **builder** for verbs and resources; response handling runs when you call **`.Into(&obj)`** (or similar). At a high level (see [`ARCHITECTURE.md`](../ARCHITECTURE.md) “Endpoint Interactions”):

- **List pagination:** `limit` + `continue` token; reflectors use this under the hood.
- **Watch:** streaming **events** (`ADDED`, `MODIFIED`, `DELETED`, `BOOKMARK`); reflectors use bookmarks to improve resync.
- **Content negotiation:** JSON or protobuf; optional **PartialObjectMetadata** or **Table** `Accept` parameters for metadata- or table-only views.
- **Errors:** non-2xx often become structured **Status** errors (`k8s.io/apimachinery/pkg/api/errors`).
- **Client QPS/Burst** in `rest.Config` align with **API Priority and Fairness** on the server; the default transport also handles **429** with **Retry-After** backoff.

For controller authors: you rarely call REST directly; **Informers** use **Reflector** + **ListerWatcher** to hide pagination and watch management.

---

## 3. Typed vs dynamic clients

| Model | Package | Objects | Discovery |
| ----- | ------- | ------- | --------- |
| **Typed** | [`kubernetes`](../kubernetes) | Strong types per GroupVersion (e.g. `CoreV1().Pods()`) | Compile-time |
| **Dynamic** | [`dynamic`](../dynamic) | `unstructured.Unstructured` for any resource | **Discovery** + **OpenAPI** (e.g. `/openapi/v3`) for structure |

**Hinglish:** Agar tum **CRD** use kar rahe ho aur generated client nahi banaya, **dynamic** + discovery typical path hai. Native types ke liye **Clientset** zyada safe/ergonomic.

---

## 4. Controller pipeline: Reflector → Informer → **Workqueue** → worker

**Why a workqueue at all?** The **Informer**’s `ResourceEventHandler` runs in the **informer’s** context. If you do slow I/O or flaky updates there, you **block** the path that processes **watch events** and can **back up** the system. The standard fix: handlers only compute a **stable key** (namespace/name) and call **`queue.Add(key)`**; **worker goroutines** pull from the queue and run **reconcile** (and retries) **off** the hot path.

**Hinglish:** Event handler = “**register karo** ki is key par kaam pending hai”; **worker** = “**asli sync** yahan karo, retry/backoff bhi yahan.”

The following diagram is the same structural flow as in [`ARCHITECTURE.md`](../ARCHITECTURE.md) (Informer mechanism + user code), with labels kept implementation-friendly:

```mermaid
flowchart TD
  subgraph k8s [Kubernetes API]
    API_Server[APIServer]
  end
  subgraph informer [client-go: Informer path]
    Reflector[Reflector]
    DeltaFIFO[DeltaFIFO]
    Indexer[Indexer cache]
    EventHandlers[ResourceEventHandlers]
  end
  subgraph user [User code]
    WorkQueue[workqueue]
    Controller[Workers + reconcile]
  end
  API_Server -->|LIST and WATCH| Reflector
  Reflector --> DeltaFIFO
  DeltaFIFO --> Indexer
  Indexer --> EventHandlers
  EventHandlers -->|Add key only| WorkQueue
  WorkQueue --> Controller
  Controller -->|GetByKey / Lister| Indexer
```

### Example: bind ListWatch, Informer, and rate-limited queue

From [`examples/workqueue/main.go`](../examples/workqueue/main.go): build a **ListWatch** for Pods, create a **typed rate-limiting workqueue**, and use **`NewIndexerInformer`** so every add/update/delete enqueues the object key (not the full reconcile).

```go
podListWatcher := cache.NewListWatchFromClient(
    clientset.CoreV1().RESTClient(), "pods", v1.NamespaceDefault, fields.Everything())

queue := workqueue.NewTypedRateLimitingQueue(
    workqueue.DefaultTypedControllerRateLimiter[string]())

indexer, informer := cache.NewIndexerInformer(podListWatcher, &v1.Pod{}, 0,
    cache.ResourceEventHandlerFuncs{
        AddFunc: func(obj interface{}) {
            key, err := cache.MetaNamespaceKeyFunc(obj)
            if err == nil {
                queue.Add(key)
            }
        },
        UpdateFunc: func(old interface{}, new interface{}) {
            key, err := cache.MetaNamespaceKeyFunc(new)
            if err == nil {
                queue.Add(key)
            }
        },
        DeleteFunc: func(obj interface{}) {
            key, err := cache.DeletionHandlingMetaNamespaceKeyFunc(obj)
            if err == nil {
                queue.Add(key)
            }
        },
    }, cache.Indexers{})
```

**Important comment in the same file:** when you process an item, the **Pod** in the indexer may be **newer** than the event that enqueued the key—**reconcilers should read from the store** (`GetByKey`) not assume the triggering object version is the one you act on.

### Worker loop: `Get` → `sync` → `handleErr` → `Done` / `Forget` / `AddRateLimited`

The example controller’s `processNextItem` and `handleErr` show the **contract** with a **rate-limiting** queue: on success **`Forget`**, on transient error **`AddRateLimited`**, and always **`Done`** in `defer` after `Get`.

```go
func (c *Controller) processNextItem() bool {
    key, quit := c.queue.Get()
    if quit {
        return false
    }
    defer c.queue.Done(key)

    err := c.syncToStdout(key)
    c.handleErr(err, key)
    return true
}
```

```go
func (c *Controller) handleErr(err error, key string) {
    if err == nil {
        c.queue.Forget(key)
        return
    }
    if c.queue.NumRequeues(key) < 5 {
        c.queue.AddRateLimited(key)
        return
    }
    c.queue.Forget(key)
    runtime.HandleError(err)
}
```

**Hinglish:** `Forget` = “is key ka purana error history hata do taaki success ke baad delay na ho”; `AddRateLimited` = “thoda ruk ke dubara try karo” (exponential / rate limiter specific).

---

## 5. `util/workqueue` semantics (internal model)

The package comment in [`util/workqueue/doc.go`](../util/workqueue/doc.go) states the user-visible behavior: **fair** FIFO (by default), **stingy** (same item not processed twice **concurrently**; duplicate adds coalesce), **re-enqueue while processing** allowed, and **shutdown** signaling.

The **`Typed`** queue holds three conceptual sets (from [`util/workqueue/queue.go`](../util/workqueue/queue.go)):

```go
type Typed[t comparable] struct {
    // queue: order of work; elements should be in dirty and not in processing
    queue Queue[t]

    // dirty: all items that need to be processed
    dirty sets.Set[t]

    // processing: items currently being processed; may still be in dirty
    // if re-added while in flight
    processing sets.Set[t]
    // ...
}
```

- **`Add`:** if shutdown, no-op. If item already **dirty** and not **processing**, may **`Touch`** the underlying queue (priority). Otherwise mark **dirty** and **Push** if not already **processing**.
- **`Get`:** **Pop** from `queue`, move item to **processing**, remove from **dirty** (but it can be re-**Add**ed while you work).
- **`Done`:** remove from **processing**; if still **dirty`, **Push** again for another pass.

This is the **stingy** property: multiple rapid `Add("ns/foo")` before processing still tend to result in **one** logical pass unless you finish and it was marked dirty again.

### Diagram: workqueue item lifecycle

```mermaid
stateDiagram-v2
  [*] --> NotInQueue: start
  NotInQueue --> DirtyQueued: Add
  DirtyQueued --> Processing: Get
  Processing --> DoneClean: Done and not dirty
  Processing --> QueuedAgain: Add while processing then Done
  QueuedAgain --> Processing: Get again
  DoneClean --> [*]
  note right of Processing
    Worker must call Done after Get
  end note
```

### Diagram: informer path vs worker path (parallelism)

```mermaid
flowchart TB
  subgraph watchPath [Watch event path - keep light]
    W[Watch events]
    H[Add or Update or Delete handler]
    Q[queue.Add key]
  end
  subgraph workers [Worker pool - heavy work]
    G[queue.Get]
    R[Reconcile - API writes, reads from Lister]
    D[queue.Done]
  end
  W --> H --> Q
  G --> R --> D
  Q -.->|async| G
```

**Hinglish:** Upar wala path **lambey** nahi hona chahiye; neeche wala path **CPU/IO** le sakta hai—aur **parallel** workers same queue se `Get` kar sakte hain, alag keys par.

---

## 6. Rate limiting and delaying (conceptual)

The example uses **`NewTypedRateLimitingQueue`** with **`DefaultTypedControllerRateLimiter`**: failed syncs are reinserted with **backoff** so you do not hot-loop on a broken object. There are also **delaying** queue variants in the same package for **scheduled** reprocessing; full API surface is best read in **godoc** for [`util/workqueue`](../util/workqueue).

Rule of thumb: **business logic** returns `error`; **queue** decides **retry vs drop** via `AddRateLimited` / `Forget` (as in the example).

---

## 7. High availability and Server-Side Apply (orthogonal)

- **Leader election** ([`tools/leaderelection`](../tools/leaderelection)): multiple controller replicas; only the **leader** should mutate shared state (see [`examples/leader-election`](../examples/leader-election)). This is **orthogonal** to workqueues: each pod might still use the same pattern internally.
- **Server-Side Apply** ([`applyconfigurations`](../applyconfigurations)): field-manager-friendly merges; different from “get, modify, update” races. See [`ARCHITECTURE.md`](../ARCHITECTURE.md) “Server-Side Apply”.

---

## 8. Further reading in this repo

- [`ARCHITECTURE.md`](../ARCHITECTURE.md) — single source for contributor-oriented deep detail (OpenAPI, code generation, SSA, compatibility).
- [`doc.go`](../doc.go) — high-level map of key packages.
- [`examples/workqueue`](../examples/workqueue) — runnable end-to-end **informer + rate-limited queue** sample.
- [Project overview](project-overview.md) — versioning, connection modes, doc map.
