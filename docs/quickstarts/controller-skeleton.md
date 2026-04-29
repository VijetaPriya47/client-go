# Quickstart: typed controller skeleton (informer + lister + workqueue)

This is a “fill in the blanks” skeleton for the canonical client-go controller pattern using the **typed clientset** + **typed informers/listers**.

**English:** Informer gives cache + event notifications; workqueue gives retries + decoupling; workers reconcile from cache and write via client.

**Hinglish:** Handler sirf key queue mein daalo; worker side pe actual reconcile karo (idempotent) + retry/backoff.

---

## 1. Topology (big picture)

```mermaid
flowchart TD
  API[APIServer] --> Inf[SharedIndexInformer\n(cache/indexer)]
  Inf --> H[Event handlers\n(enqueue key)]
  H --> Q[(RateLimitingQueue)]
  Q --> W[Workers\nGet->reconcile->Done]
  W --> L[Lister (cache read)]
  W --> C[Clientset (writes)]
  L --> Inf
  C --> API
```

---

## 2. Key rules (non-negotiable)

- **Keys only** in queue (`namespace/name`), not whole objects.
- Always `defer queue.Done(key)` after `Get()`.
- On success, `Forget(key)` (clears rate limiter history).
- On transient failure, `AddRateLimited(key)`.
- Start workers only after `WaitForCacheSync`.

References:

- Workqueue pattern: [`../examples/workqueue.md`](../examples/workqueue.md), [`../util/workqueue.md`](../util/workqueue.md)
- Informer contract: [`../tools/cache.md`](../tools/cache.md)

---

## 3. Skeleton code (pseudocode-level)

This is intentionally “near code” but not copy-paste complete; adapt to your resource.

```go
type Controller struct {
  client kubernetes.Interface
  lister corev1listers.PodLister // example type
  synced cache.InformerSynced
  queue  workqueue.TypedRateLimitingInterface[string]
}

func NewController(client kubernetes.Interface, informer corev1informers.PodInformer) *Controller {
  q := workqueue.NewTypedRateLimitingQueue(workqueue.DefaultTypedControllerRateLimiter[string]())

  c := &Controller{
    client: client,
    lister: informer.Lister(),
    synced: informer.Informer().HasSynced,
    queue:  q,
  }

  informer.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
    AddFunc: func(obj interface{}) { enqueue(obj, q) },
    UpdateFunc: func(oldObj, newObj interface{}) { enqueue(newObj, q) },
    DeleteFunc: func(obj interface{}) { enqueueDeleted(obj, q) },
  })

  return c
}

func (c *Controller) Run(ctx context.Context, workers int) error {
  defer c.queue.ShutDown()

  if !cache.WaitForNamedCacheSyncWithContext(ctx, "mycontroller", c.synced) {
    return fmt.Errorf("cache sync failed")
  }

  for i := 0; i < workers; i++ {
    go wait.UntilWithContext(ctx, c.runWorker, time.Second)
  }
  <-ctx.Done()
  return nil
}

func (c *Controller) runWorker(ctx context.Context) {
  for c.processNextItem(ctx) {
  }
}

func (c *Controller) processNextItem(ctx context.Context) bool {
  key, quit := c.queue.Get()
  if quit {
    return false
  }
  defer c.queue.Done(key)

  err := c.reconcile(ctx, key)
  if err == nil {
    c.queue.Forget(key)
    return true
  }

  // decide whether to retry or drop
  c.queue.AddRateLimited(key)
  return true
}

func (c *Controller) reconcile(ctx context.Context, key string) error {
  ns, name, err := cache.SplitMetaNamespaceKey(key)
  if err != nil { return err }

  pod, err := c.lister.Pods(ns).Get(name)
  if apierrors.IsNotFound(err) {
    // object deleted; handle finalization if needed
    return nil
  }
  if err != nil { return err }

  // read from pod (cache object is read-only!), compute desired state
  // write via c.client (Patch/Update/SSA) with retries as needed
  return nil
}
```

---

## 4. Where to “plug in” package choices

- **Informer source**: typically `informers.NewSharedInformerFactory(client, resync)` from [`../informers/README.md`](../informers/README.md).
- **Lister type**: from generated `listers/*` (see [`../listers/README.md`](../listers/README.md)).
- **Write method**:
  - `Update` + `RetryOnConflict` (see typed CRUD example)
  - or SSA `Apply` (see [`../server-side-apply/README.md`](../server-side-apply/README.md))

---

## 5. Next

- If you need a generic controller over CRDs, see: [`dynamic-controller-skeleton.md`](dynamic-controller-skeleton.md)
- For the full pipeline internals: [`../architecture.md`](../architecture.md)
