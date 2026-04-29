# `listers` (read-only cache access)

This page covers `k8s.io/client-go/listers`: generated, typed read APIs over informer caches.

**English:** Listers let you read from the informer **Indexer** (local cache) with type safety and consistent semantics.

**Hinglish:** Controller ka golden rule: “read from cache, write via client”. Lister is the “read from cache” part—fast and safe (if you treat returned objects as read-only).

---

## 1. What a lister is (and what it isn’t)

- A lister reads from a `cache.Indexer` (in-memory store maintained by an informer).
- It is **not** a live apiserver read (no network call).
- Objects returned are documented as **read-only**.

Example from Pod lister (see [`../../listers/core/v1/pod.go`](../../listers/core/v1/pod.go)):

- `PodLister` and `PodNamespaceLister` explicitly say: “All objects returned here must be treated as read-only.”

```mermaid
flowchart TD
  Inf[SharedIndexInformer] --> IDX[cache.Indexer]
  IDX --> L[Typed lister\n(e.g. PodLister)]
  L --> Ctrl[Controller reconcile]
  Ctrl -->|writes| API[APIServer]
```

---

## 2. How generated listers are constructed

Generated code typically has a constructor like:

```go
func NewPodLister(indexer cache.Indexer) PodLister {
    return &podLister{listers.New[*corev1.Pod](indexer, corev1.Resource("pod"))}
}
```

This pattern appears in [`../../listers/core/v1/pod.go`](../../listers/core/v1/pod.go). The lister wraps a generic resource indexer but returns typed objects.

---

## 3. Listing semantics: label selectors, namespace index, and performance

The low-level listing helpers are in [`../../tools/cache/listers.go`](../../tools/cache/listers.go):

- `ListAll(store, selector, appendFn)` iterates `store.List()` and matches labels.
- `ListAllByNamespace(indexer, namespace, selector, appendFn)` tries to use the **namespace index** (`cache.NamespaceIndex`) for speed. If the index lookup errors, it falls back to scanning.

Namespace indexing is defined in [`../../tools/cache/index.go`](../../tools/cache/index.go):

- `NamespaceIndex` constant: `"namespace"`
- `MetaNamespaceIndexFunc` returns the namespace string for an object

```mermaid
flowchart LR
  ListCall[List(selector)] --> Sel{selector empty?}
  Sel -->|yes| Fast[append all without label compute]
  Sel -->|no| Labels[meta.Accessor + label match]

  NSList[ListByNamespace(ns, selector)] --> TryIdx{NamespaceIndex present?}
  TryIdx -->|yes| ByIndex[indexer.Index(namespace, ns)]
  TryIdx -->|no| Scan[scan indexer.List()]
```

**Hinglish:** Large clusters mein selectors + indexes matter a lot. NamespaceIndex ek big win hai; extra custom indexes bhi add kiye ja sakte hain.

---

## 4. `Get` semantics: key is `namespace/name`

For generic listers, `Get` usually maps to `indexer.GetByKey(key)`:

- cluster-wide objects use `name` as key
- namespaced objects use `namespace/name`

This is visible in `genericNamespaceLister.Get` in [`../../tools/cache/listers.go`](../../tools/cache/listers.go).

---

## 5. Common controller pattern with listers

The canonical reconcile flow:

1. Event handler enqueues key (`namespace/name`)
2. Worker processes key
3. Worker reads from lister
4. Worker writes via typed/dynamic client (and retries via workqueue)

```mermaid
flowchart TD
  H[Informer handler] -->|enqueue key| Q[(workqueue)]
  Q --> W[worker]
  W -->|lister.Get| L[Lister]
  L --> IDX[Indexer cache]
  W -->|client writes| API[APIServer]
```

---

## 6. Gotchas (Hinglish)

- **Don’t mutate returned objects**: you’re holding a pointer from the shared cache.\n
  Hinglish: “cache ki object ko modify karoge toh other goroutines ko weird behavior mil sakta hai.”
- **Staleness is expected**: caches are eventually consistent.\n
  Hinglish: “cache is not the source of truth, but it’s the right read path for controllers.”
- **Cache sync matters**: start workers only after `WaitForCacheSync`.\n
  Hinglish: “warna lister empty snapshot dega.”

---

## 7. References

- Package marker: [`../../listers/doc.go`](../../listers/doc.go)
- Pod lister example: [`../../listers/core/v1/pod.go`](../../listers/core/v1/pod.go)
- Listing helpers: [`../../tools/cache/listers.go`](../../tools/cache/listers.go)
- Indexing primitives: [`../../tools/cache/index.go`](../../tools/cache/index.go)
- Informers: [`../informers/README.md`](../informers/README.md)
