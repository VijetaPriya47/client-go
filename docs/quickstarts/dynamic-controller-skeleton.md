# Quickstart: dynamic controller skeleton (GVR + unstructured + workqueue)

This skeleton shows the same controller pattern as the typed version, but for **dynamic resources** (CRDs or “unknown at compile time” objects).

**English:** Replace typed lister/client calls with GVR-based dynamic clients and dynamic informers/listers.

**Hinglish:** Pattern same hai; bas object type `unstructured.Unstructured` ho jata hai and you do runtime field access.

---

## 1. Topology

```mermaid
flowchart TD
  API[APIServer] --> DInf[Dynamic informer\n(cache/indexer)]
  DInf --> H[Handlers\n(enqueue key)]
  H --> Q[(RateLimitingQueue)]
  Q --> W[Workers]
  W --> DL[dynamic lister\n(unstructured)]
  W --> DC[dynamic client\n(Resource(GVR))]
  DC --> API
```

---

## 2. Choose your “resource identity”

Dynamic controllers should clearly define:

- `schema.GroupVersionResource` (GVR)
- namespaced vs cluster-scoped
- key shape (usually `namespace/name` for namespaced resources)

```mermaid
flowchart LR
  Input["GVR + (optional) namespace"] --> Key["key = namespace/name\n(or name)"]
```

---

## 3. Skeleton code (pseudocode-level)

This outlines the typical pieces; you’ll adapt it to your GVR and desired reconciliation logic.

```go
type Controller struct {
  gvr   schema.GroupVersionResource
  client dynamic.Interface

  informer cache.SharedIndexInformer
  lister dynamiclister.Lister // unstructured lister
  synced cache.InformerSynced

  queue workqueue.TypedRateLimitingInterface[string]
}

func NewController(client dynamic.Interface, factory dynamicinformer.DynamicSharedInformerFactory, gvr schema.GroupVersionResource) *Controller {
  q := workqueue.NewTypedRateLimitingQueue(workqueue.DefaultTypedControllerRateLimiter[string]())

  gi := factory.ForResource(gvr) // returns informers.GenericInformer
  inf := gi.Informer()

  // dynamic lister: use the informer indexer (unstructured)
  // (exact construction depends on which helper you choose; dynamiclister provides typed interfaces over unstructured)

  c := &Controller{
    gvr: gvr,
    client: client,
    informer: inf,
    synced: inf.HasSynced,
    queue: q,
  }

  inf.AddEventHandler(cache.ResourceEventHandlerFuncs{
    AddFunc: func(obj interface{}) { enqueue(obj, q) },
    UpdateFunc: func(oldObj, newObj interface{}) { enqueue(newObj, q) },
    DeleteFunc: func(obj interface{}) { enqueueDeleted(obj, q) },
  })

  return c
}

func (c *Controller) Run(ctx context.Context, workers int) error {
  defer c.queue.ShutDown()

  if !cache.WaitForNamedCacheSyncWithContext(ctx, "dynamic-controller", c.synced) {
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
  if quit { return false }
  defer c.queue.Done(key)

  err := c.reconcile(ctx, key)
  if err == nil {
    c.queue.Forget(key)
    return true
  }
  c.queue.AddRateLimited(key)
  return true
}

func (c *Controller) reconcile(ctx context.Context, key string) error {
  ns, name, err := cache.SplitMetaNamespaceKey(key)
  if err != nil { return err }

  // Read latest state from cache (indexer) or via lister.
  // Then write using dynamic client:
  // c.client.Resource(c.gvr).Namespace(ns).Patch/Update/Apply(...)
  return nil
}
```

---

## 4. Field access and safety

When working with `unstructured.Unstructured`, use helpers:

- `unstructured.Nested*` to read
- `unstructured.SetNestedField` to write

Always check `found` and types.

```mermaid
flowchart LR
  Obj["unstructured.Object\nmap[string]interface{}"] --> Read["Nested* (found,type)"]
  Read --> Decide[Compute desired]
  Decide --> Write["SetNestedField / Patch / Apply"]
```

---

## 5. Next

- Dynamic client details: [`../dynamic/README.md`](../dynamic/README.md)
- Discovery + RESTMapper (when user input is Kind-based): [`../discovery/README.md`](../discovery/README.md)
- Workqueue deep dive: [`../util/workqueue.md`](../util/workqueue.md)
