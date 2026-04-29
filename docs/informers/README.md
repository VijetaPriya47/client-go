# `informers` (SharedInformerFactory + generated informers)

This page covers `k8s.io/client-go/informers`: the generated informer factories that create and share typed informers for Kubernetes APIs.

**English:** Informers give you a shared LIST/WATCH + local cache (`tools/cache`), plus type-friendly accessors for resources.

**Hinglish:** Informer ka point: “apiserver ko spam mat karo”. Ek shared watch chalao, local cache rakho, aur controllers ko same cache share karwao.

---

## 1. Mental model

`SharedInformerFactory` is a registry + lifecycle manager:

- you ask for informers (by typed accessor or `ForResource`)
- it lazily creates them once per type
- `Start()` runs them
- `WaitForCacheSync()` blocks until the started informers have performed an initial LIST

```mermaid
flowchart TD
  CS[kubernetes.Clientset] --> F[SharedInformerFactory]
  F --> I1[Pod informer]
  F --> I2[Deployment informer]
  F --> GI[GenericInformer\nForResource(GVR)]
  I1 --> S1[SharedIndexInformer]
  I2 --> S2[SharedIndexInformer]
  S1 --> Cache1[Indexer cache]
  S2 --> Cache2[Indexer cache]
  Cache1 --> H1[Handlers]
  Cache2 --> H2[Handlers]
```

The generated factory implementation is in [`../../informers/factory.go`](../../informers/factory.go).

---

## 2. Factory options you should know

In [`../../informers/factory.go`](../../informers/factory.go), the factory supports options such as:

- **`WithNamespace(namespace)`**: scope informers to a single namespace
- **`WithTweakListOptions(fn)`**: apply a global filter (labels/fields) for all informers
- **`WithCustomResyncConfig(map[obj]duration)`**: per-type resync periods
- **`WithTransform(transform cache.TransformFunc)`**: memory/perf transform hook (performance sensitive)
- **`WithInformerName(name)`**: metrics identity (GVRs registered under a name)

```mermaid
flowchart LR
  New[NewSharedInformerFactoryWithOptions] --> Opts[WithNamespace/WithTweakListOptions/...]
  Opts --> Factory[sharedInformerFactory]
  Factory --> NewInf[newFunc(client,resync)]
  NewInf --> Informer[SharedIndexInformer]
```

**Hinglish:** Options ka best use: “namespace scoped controller” + “label selector filter” + “transform for memory trimming”.

---

## 3. Starting and syncing

From [`../../informers/factory.go`](../../informers/factory.go):

- `StartWithContext` calls `informer.RunWithContext(ctx)` for each registered informer (once)
- `WaitForCacheSyncWithContext` waits using `HasSyncedChecker()` (no polling)

```mermaid
sequenceDiagram
  participant Main
  participant F as SharedInformerFactory
  participant Inf as SharedIndexInformer
  Main->>F: Start(ctx)
  F->>Inf: RunWithContext(ctx)
  Main->>F: WaitForCacheSync(ctx)
  Inf-->>Main: synced=true (after initial LIST)
```

**Hinglish:** Worker start karne se pehle cache sync wait karna “must” hai, warna lister empty snapshots se wrong decisions le sakta hai.

---

## 4. Generic informer access via GVR

If you have a `schema.GroupVersionResource` and want an informer without importing a specific typed package, use `ForResource`.

Implementation is generated in [`../../informers/generic.go`](../../informers/generic.go):

- returns a `GenericInformer` with:
  - `Informer() cache.SharedIndexInformer`
  - `Lister() cache.GenericLister`

```mermaid
flowchart LR
  GVR["schema.GroupVersionResource"] --> For[factory.ForResource(GVR)]
  For --> GI[GenericInformer]
  GI --> SI[SharedIndexInformer]
  GI --> GL[GenericLister]
```

**Hinglish:** Generic informer is handy for “semi-generic controllers” that still want cache + lister without going fully dynamic.

---

## 5. Relationship to `tools/cache` and workqueues

- Informers are built on [`../tools/cache.md`](../tools/cache.md) (Reflector/DeltaFIFO/Indexer).
- Controller reconcile should use [`../util/workqueue.md`](../util/workqueue.md) as the boundary between handler events and slow work.

```mermaid
flowchart TD
  SI[SharedIndexInformer] --> IDX[Indexer]
  IDX --> H[ResourceEventHandler]
  H --> Q[(workqueue)]
  Q --> W[workers reconcile\n(read via lister)]
```

---

## 6. References

- Package marker: [`../../informers/doc.go`](../../informers/doc.go)
- Factory implementation + options: [`../../informers/factory.go`](../../informers/factory.go)
- Generic informer: [`../../informers/generic.go`](../../informers/generic.go)
- Cache internals: [`../tools/cache.md`](../tools/cache.md)
