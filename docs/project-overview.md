# Project overview

**Related:** [Architecture](architecture.md), [Glossary](glossary.md)  
**Next:** [Quickstart (typed controller skeleton)](quickstarts/controller-skeleton.md)

**English summary:** `k8s.io/client-go` is the official Go client library for the Kubernetes API. It gives you typed REST access, discovery, dynamic clients for CRDs, transport/auth, and **controller building blocks** (informers, listers, **workqueues**).

**Hinglish intuition:** Socho Kubernetes ek control plane hai jahan objects etcd/API server par live hain. Tumhara Go program un objects ko **read/write** karna chahta hai—CLI (`kubectl`) ke bina, code se. `client-go` wahi bridge hai: config → HTTP → API objects → optional cache + reconcile queue.

This page aligns with the canonical package map in the repository root [`doc.go`](../doc.go) and the user-facing sections in [`README.md`](../README.md).

---

## 1. Identity and scope

### What this repository is

- A **Go module** (`k8s.io/client-go`) that implements clients and helpers used by controllers, operators, CLIs, and tests.
- **Not** the API type definitions themselves: those live in `k8s.io/api` and generic machinery in `k8s.io/apimachinery`.
- **Code generation** for typed informers/listers/clients for *your* APIs often uses `k8s.io/code-generator`; the **generated** code is usually in your project or in staging, while **this** repo ships the shared runtime clients and `tools/cache`, `util/workqueue`, etc.

### Mental model: three layers

```mermaid
flowchart LR
  subgraph cluster [Cluster]
    API[APIServer]
  end
  subgraph clientgo [client-go]
    REST[rest / transport]
    HIGH[typed or dynamic API]
    CTRL[tools/cache + util/workqueue]
  end
  subgraph app [Your program]
    APP[Business logic]
  end
  API <-->|HTTPS| REST
  REST --> HIGH
  HIGH --> APP
  HIGH --> CTRL
  CTRL --> APP
```

- **Transport + REST:** TLS, auth headers, QPS/burst, retries—[`rest`](../rest), [`transport`](../transport).
- **High-level API:** Strongly typed [`kubernetes`](../kubernetes) clientset, or [`dynamic`](../dynamic) for arbitrary resources including CRDs—plus [`discovery`](../discovery) to learn what exists.
- **Controller pattern:** [`tools/cache`](../tools/cache) (reflector, indexer, informer) + [`util/workqueue`](../util/workqueue) decouple **watch traffic** from **reconcile work** (details in [Architecture](architecture.md)).

---

## 2. Versioning

For each Kubernetes release `v1.X.Y`, the Go module tag is typically **`v0.X.Y`** (see [`README.md`](../README.md)).

- **Your code ↔ client-go:** The `v0.x.y` tags signal that **Go APIs may change** across minor versions; pin a version in `go.mod` intentionally.
- **client-go ↔ cluster:** The Kubernetes API is **backward compatible** for clients in practice: older clients usually talk to newer apiservers; the reverse is not guaranteed. The compatibility matrix in [`README.md`](../README.md) summarizes alignment.

**Hinglish note:** Production mein **same minor** client-go aur cluster release pair prefer karo; drift par bhi kaam chal sakta hai, lekin generated types aur alpha APIs par extra care.

---

## 3. Major surfaces (Key Packages)

The following mirrors the **Key Packages** list in [`doc.go`](../doc.go), with a short “when to use” for each.

| Package / area | Role | When to use |
| -------------- | ---- | ----------- |
| [`kubernetes`](../kubernetes) | Typed `Clientset` for built-in APIs (Pods, Deployments, …). | Normal controllers and CLIs that only use core/versioned APIs. |
| [`dynamic`](../dynamic) | Generic client; objects as `unstructured.Unstructured`. | CRDs without generated clients, polyglot controllers, admission-style glue. |
| [`discovery`](../discovery) | Discover API groups, versions, resources. | Before dynamic calls; building discovery caches for controllers. |
| [`tools/cache`](../tools/cache) | Reflector, DeltaFIFO, Indexer, Informers, Listers. | Any **watch + local cache** pattern; foundation of controllers. |
| [`tools/clientcmd`](../tools/clientcmd) | Load kubeconfig, contexts, auth exec. | **Out-of-cluster** dev tools and operators using kubeconfig. |
| [`rest`](../rest) | Low-level REST client, `rest.Config`. | Advanced verbs, custom REST paths, tuning QPS/Burst/timeout. |
| [`applyconfigurations`](../applyconfigurations) | Generated-style apply builders for SSA. | Declarative **Server-Side Apply** instead of get-modify-update. |
| [`util/workqueue`](../util/workqueue) | Fair, deduplicating queues + rate limiting. | **Always** between informer handlers and reconcile workers (see [Architecture](architecture.md)). |
| [`tools/leaderelection`](../tools/leaderelection) | HA leader election via Lease. | Multiple replicas; exactly one active reconciler. |

Related roots not duplicated above: [`informers`](../informers)/[`listers`](../listers) (often generated per type), [`plugin/pkg/client/auth`](../plugin/pkg/client/auth) (OIDC, GCP, Azure, … opt-in imports), [`testing`](../testing) for mocks.

---

## 4. Connection modes

[`doc.go`](../doc.go) describes two primary ways to obtain a `rest.Config`:

### In-cluster

Programs running **inside a Pod** typically use **`rest.InClusterConfig()`**: service account token, CA, and apiserver host are injected into the Pod. See example: [`examples/in-cluster-client-configuration`](../examples/in-cluster-client-configuration).

### Out-of-cluster

Local tools use **`clientcmd`** to load kubeconfig (default `~/.kube/config`). See [`examples/out-of-cluster-client-configuration`](../examples/out-of-cluster-client-configuration).

### Minimal pattern (out-of-cluster)

From the out-of-cluster example, the essential steps are: build config from flags/paths, then `kubernetes.NewForConfig`:

```go
config, err := clientcmd.BuildConfigFromFlags(master, kubeconfigPath)
if err != nil {
    // handle
}
clientset, err := kubernetes.NewForConfig(config)
if err != nil {
    // handle
}
```

Auth plugins are optional blank imports (see [`examples/README.md`](../examples/README.md) Auth plugins section).

### Tuning the client

[`doc.go`](../doc.go) highlights **`QPS`**, **`Burst`**, and **`Timeout`** on `rest.Config`: these control client-side pacing and request timeouts—important when many controllers share an apiserver or when using informers that LIST/WATCH heavily.

---

## 5. Documentation map (repo-shaped)

This handbook stays parallel to the clone layout so you can jump from **docs → code → examples** without guessing names.

| Topic | Official entry | This handbook |
| ----- | -------------- | ------------- |
| Install / versions | [`INSTALL.md`](../INSTALL.md), [`README.md`](../README.md) | [Project overview](project-overview.md) §2 |
| Contributor architecture | [`ARCHITECTURE.md`](../ARCHITECTURE.md) | [Architecture](architecture.md) |
| Runnable samples | [`examples/README.md`](../examples/README.md) | [docs/README](README.md) planned `examples/*` |
| Package blurbs | `doc.go` files under each package | Planned per-package pages under `docs/` |

**Workqueue-focused starting points:** [`examples/workqueue`](../examples/workqueue), package [`util/workqueue`](../util/workqueue), and [Architecture § Controller pipeline](architecture.md).

---

## 6. How this fits “the Go controller pattern”

Short story (expanded in [Architecture](architecture.md)):

1. **List/Watch** objects via a **Reflector** into a local **Indexer** (cache).
2. **Informer** callbacks fire on adds/updates/deletes—they should stay **lightweight** and only **`queue.Add(key)`** (namespace/name key), not heavy API calls.
3. **Workers** call **`queue.Get()`** → read latest object from **Lister/Indexer** → reconcile → **`Done`**, with **`AddRateLimited`/`Forget`** on failure/success.

**Hinglish:** Informer side par sirf “kuch badla” signal bhejo; asli kaam **workqueue + worker** par karo—taaki watch slow na ho aur retry/backoff sane rahe.
