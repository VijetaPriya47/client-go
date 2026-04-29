# Example: `examples/workqueue` (detailed walkthrough)

This doc explains the runnable sample in [`../../examples/workqueue`](../../examples/workqueue). The goal is to show the canonical **client-go controller pattern**:

**Informer (LIST/WATCH + cache)** → **enqueue key** → **workqueue workers** → **read latest from cache** → **retry with backoff**.

**Hinglish:** Controller ka main idea ye hai: handler side par sirf “key” queue mein daal do; reconcile side par actual kaam karo. Watch stream ko slow mat karo.

---

## 1. What the example does (at a glance)

The sample watches **Pods** in `default` namespace and logs:

`Sync/Add/Update for Pod <name>` or `Pod <key> does not exist anymore`.

It also demonstrates a **rate-limited retry loop** with a max requeue count.

```mermaid
flowchart TD
  Start[main] --> Config[BuildConfigFromFlags]
  Config --> Clientset[kubernetes.NewForConfig]
  Clientset --> LW[NewListWatchFromClient]
  LW --> Inf[NewIndexerInformer]
  Inf -->|handlers| Enqueue["queue.Add(key)"]
  Enqueue --> Q[(RateLimitingQueue)]
  Inf --> RunInf[informer.RunWithContext]
  RunInf --> SyncGate[WaitForCacheSync]
  SyncGate --> Workers[start worker loop]
  Workers --> Get["queue.Get()"]
  Get --> Sync[syncToStdout: indexer.GetByKey]
  Sync --> Err[handleErr]
  Err --> Done["queue.Done(key)"]
  Err -->|success| Forget["queue.Forget(key)"]
  Err -->|retry| AddRL["queue.AddRateLimited(key)"]
```

---

## 2. Run it

The upstream README is minimal and correct:

- [`../../examples/workqueue/README.md`](../../examples/workqueue/README.md)

Typical run (out of cluster):

```bash
go run *.go -kubeconfig=/path/to/kubeconfig
```

---

## 3. Step-by-step reading of `main.go`

Source: [`../../examples/workqueue/main.go`](../../examples/workqueue/main.go)

### 3.1 Build a `rest.Config`

The example uses `clientcmd.BuildConfigFromFlags(master, kubeconfig)`.

**Hinglish:** Ye step “API server ka address + credentials” assemble karta hai. Local dev mein kubeconfig; cluster ke andar usually `InClusterConfig`.

### 3.2 Create a typed clientset

`kubernetes.NewForConfig(config)` returns a typed clientset. The example later uses its RESTClient for Pods.

### 3.3 Create a `ListWatch` for Pods

```go
podListWatcher := cache.NewListWatchFromClient(
    clientset.CoreV1().RESTClient(),
    "pods",
    v1.NamespaceDefault,
    fields.Everything(),
)
```

This is the **ListerWatcher** that the informer machinery consumes.

### 3.4 Create a typed rate-limiting queue

```go
queue := workqueue.NewTypedRateLimitingQueue(
    workqueue.DefaultTypedControllerRateLimiter[string](),
)
```

This queue supports:

- `Get` / `Done`
- retries with `AddRateLimited`
- success reset with `Forget`

More detail: **[`../util/workqueue.md`](../util/workqueue.md)**.

### 3.5 Bind informer events to queue keys

The key rule is: handler does **key extraction + enqueue** only.

```go
indexer, informer := cache.NewIndexerInformer(
  podListWatcher,
  &v1.Pod{},
  0,
  cache.ResourceEventHandlerFuncs{
    AddFunc: func(obj interface{}) {
      key, err := cache.MetaNamespaceKeyFunc(obj)
      if err == nil { queue.Add(key) }
    },
    UpdateFunc: func(old interface{}, new interface{}) {
      key, err := cache.MetaNamespaceKeyFunc(new)
      if err == nil { queue.Add(key) }
    },
    DeleteFunc: func(obj interface{}) {
      key, err := cache.DeletionHandlingMetaNamespaceKeyFunc(obj)
      if err == nil { queue.Add(key) }
    },
  },
  cache.Indexers{},
)
```

**Why deletion key func differs:** deletes can arrive as tombstones. Hinglish: delete event ka obj sometimes wrapper hota hai; deletion-aware key func use karo.

### 3.6 Start the informer, wait for cache sync, then start workers

Inside `Controller.Run(...)`:

- it starts the informer\n
- waits for `cache.WaitForNamedCacheSyncWithContext(...)`\n
- then starts worker goroutines

```mermaid
sequenceDiagram
  participant C as Controller.Run
  participant Inf as informer
  participant Cache as indexer/store
  participant W as worker goroutines
  C->>Inf: RunWithContext
  Inf->>Cache: LIST -> populate
  C->>Inf: WaitForCacheSync
  Inf-->>C: synced
  C->>W: start N workers (Until loop)
```

**Hinglish:** Cache sync ke bina worker start karoge toh lister/indexer empty milega; first reconcile wave wrong ho sakta hai.

---

## 4. Worker loop and retry policy

### 4.1 The “must-do” `Get`/`Done` contract

The worker calls `Get()`, and always defers `Done(key)`:

```go
key, quit := c.queue.Get()
if quit { return false }
defer c.queue.Done(key)
```

This ensures keys are not stuck in “processing” forever.

### 4.2 Business logic reads from the cache (not from the event)

`syncToStdout(key)` uses:

```go
obj, exists, err := c.indexer.GetByKey(key)
```

The object you observe may be **newer** than the event that queued the key. This is intentional: reconciliation should act on **latest known state**.

### 4.3 `handleErr`: success resets, error backs off

The policy is:

- On success: `Forget(key)` (clear backoff history)
- On error, < 5 retries: `AddRateLimited(key)`
- On error, >= 5 retries: `Forget(key)` and drop (plus report)

```mermaid
flowchart TD
  Sync[reconcile(key)] -->|err=nil| Success[Forget(key)]
  Success --> End[Done(key)]
  Sync -->|err!=nil & retries<5| Retry[AddRateLimited(key)]
  Retry --> End
  Sync -->|err!=nil & retries>=5| Drop[Forget(key) + HandleError]
  Drop --> End
```

**Hinglish:** `Done` queue ka “in-flight lock” release karta hai; `Forget` rate limiter ka memory clear karta hai. Dono alag cheezein.

### 4.4 Retry timeline intuition (backoff)

Exact timing depends on the rate limiter implementation, but conceptually:

```mermaid
sequenceDiagram
  participant W as Worker
  participant Q as RateLimitingQueue
  W->>Q: Get(key)
  W->>W: reconcile fails
  W->>Q: AddRateLimited(key)
  Note over Q: key scheduled for later\n(backoff increases with NumRequeues)
  W->>Q: Done(key)
  Note over Q: later...
  W->>Q: Get(key) again
```

---

## 5. Common mistakes this example helps you avoid

- **Heavy handler work:** doing API writes in handler blocks the informer.\n
  Hinglish: handler ko “fast lane” rakho.
- **Forgetting `Done`:** key can get stuck and never retried.\n
  Hinglish: `defer Done(key)` mandatory habit.
- **Not calling `Forget` on success:** backoff history can keep delaying future correct reconciles.\n
  Hinglish: success ke baad “purana gussa” (rate limiter memory) clear karo.

---

## 6. Where to go next

- Deep queue semantics (dirty/processing, delaying, rate limiting): **[`../util/workqueue.md`](../util/workqueue.md)**\n
- Informer + cache internals: **[`../tools/cache.md`](../tools/cache.md)**\n
- System-level story: **[Architecture](../architecture.md)**\n
- Original example source: [`../../examples/workqueue/main.go`](../../examples/workqueue/main.go)
