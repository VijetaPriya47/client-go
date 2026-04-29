# Glossary

This glossary defines the most common terms used across this handbook (client-go, controllers, watches, queues).

**Style note (Hinglish):** Names/types stay in English; intuition is sometimes Hinglish.

---

## API / REST terms

- **APIServer**: The Kubernetes API server (the authoritative source of cluster state).
- **Resource**: A REST collection like `pods`, `deployments`, `leases`.
- **Kind**: A type name like `Pod`, `Deployment`, `Lease`.
- **GVK**: GroupVersionKind (e.g. `apps/v1, Kind=Deployment`).
- **GVR**: GroupVersionResource (e.g. `apps/v1, Resource=deployments`).
- **Subresource**: A secondary endpoint like `/status`, `/scale`, `/log` (e.g. `pods/status`).
- **resourceVersion**: A server-provided version used for watch continuity and optimistic concurrency.
- **LIST**: A request returning a snapshot list of objects.
- **WATCH**: A streaming request returning events over time.

---

## client-go building blocks

- **`rest.Config`**: In-memory client configuration (host, TLS, auth, QPS/Burst).
- **RoundTripper chain**: A stack of HTTP middleware wrapping a base transport (auth headers, impersonation, etc.).
- **Typed client / Clientset**: `kubernetes.Clientset` giving type-safe methods (Pods, Deployments…).
- **Dynamic client**: `dynamic.Interface` operating on `unstructured.Unstructured` keyed by GVR.
- **Discovery client**: `discovery.DiscoveryInterface` that answers “what APIs/resources exist?”
- **RESTMapper**: maps Kind↔Resource based on discovery; used by generic tooling.

---

## Informer / cache terms (`tools/cache`)

- **Store**: simplest in-memory cache interface (List/GetByKey/Add/Update/Delete).
- **Indexer**: a Store with indexes (namespace index, custom indexes).
- **Reflector**: LIST once, then WATCH, relisting on errors; feeds a queue.
- **DeltaFIFO**: producer-consumer queue that accumulates **deltas** per key and keeps FIFO keys unique.
- **(Shared) Informer**: maintains a local cache and delivers sequential notifications to handlers.
- **Resync**: replay local cache as update notifications (usually no apiserver call).
- **Relist**: re-LIST from the apiserver (often after watch errors / RV too old).
- **Tombstone**: delete events can be delivered as wrappers (hence deletion-aware key funcs).

---

## Controller / workqueue terms (`util/workqueue`)

- **Key**: stable identifier (usually `namespace/name`) enqueued for processing.
- **Workqueue**: decouples event detection (handlers) from processing (workers).
- **Worker**: goroutine that calls `Get()` → reconcile → `Done()`.
- **Rate limiting**: `AddRateLimited` schedules retries with backoff; `Forget` clears history.
- **Delaying queue**: `AddAfter` schedules work at a later time (avoids hot loops).
- **Dirty / processing**: internal sets preventing parallel processing of the same key while still allowing requeue.

---

## Leader election / HA

- **Leader election**: coordination so only one replica is active at a time (not fencing).
- **LeaseLock**: leader election lock implemented as a `Lease` object in `coordination.k8s.io`.
- **ReleaseOnCancel**: relinquish leadership on context cancel (requires your guarded work to stop first).

---

## SSA (Server-Side Apply)

- **FieldManager**: the “identity” used by SSA ownership tracking.
- **Ownership**: server tracks which manager owns which fields.
- **Conflict**: occurs when a different manager tries to change a field you own (unless forced).
- **Force**: can move ownership for conflicting fields (use only for fields you truly own).
