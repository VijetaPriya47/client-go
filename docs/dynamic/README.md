# `dynamic` (dynamic client)

This page covers `k8s.io/client-go/dynamic`: a client that operates on **arbitrary Kubernetes resources** using `unstructured.Unstructured`.

**English:** Use `dynamic` when you don’t have (or don’t want) generated typed clients for a resource (CRDs, plugin systems, multi-cluster tools).

**Hinglish:** Typed clientset mein compile-time safety milti hai, but coupling bhi hota hai. Dynamic client mein flexibility zyada—par validation/shape checks runtime pe shift ho jaate hain.

---

## 1. Mental model: everything is a GVR + `map[string]interface{}`

Dynamic calls are organized around a `schema.GroupVersionResource` (GVR):

- Group: e.g. `"apps"`
- Version: e.g. `"v1"`
- Resource: plural, e.g. `"deployments"`

Objects are represented as `*unstructured.Unstructured` with nested maps/slices that mirror the JSON payload.

```mermaid
flowchart TD
  Cfg[rest.Config] --> DC[dynamic.DynamicClient]
  DC -->|"Resource(GVR)"| NRC[NamespaceableResourceInterface]
  NRC -->|"Namespace(ns)"| RC[ResourceInterface]
  RC --> Ops["Create/Get/List/Watch/Update/Patch/Apply..."]
  Ops --> Obj["unstructured.Unstructured"]
```

The interface shape is defined in [`../../dynamic/interface.go`](../../dynamic/interface.go).

---

## 2. Creating a dynamic client

The dynamic client builds a REST client with dynamic-specific defaults (serializer, content-types). See `ConfigFor` and `NewForConfig` in [`../../dynamic/simple.go`](../../dynamic/simple.go).

Typical construction (shown in the example below):

```go
config, err := clientcmd.BuildConfigFromFlags("", *kubeconfig)
if err != nil { panic(err) }

client, err := dynamic.NewForConfig(config)
if err != nil { panic(err) }
```

---

## 3. Example: CRUD Deployments via `dynamic`

The repo includes a full dynamic CRUD example:

- [`../../examples/dynamic-create-update-delete-deployment`](../../examples/dynamic-create-update-delete-deployment)

Key points from [`../../examples/dynamic-create-update-delete-deployment/main.go`](../../examples/dynamic-create-update-delete-deployment/main.go):

### 3.1 Choose a GVR

```go
deploymentRes := schema.GroupVersionResource{Group: "apps", Version: "v1", Resource: "deployments"}
```

**Hinglish:** GVR choose karna means “main kaunsi REST endpoint talk kar raha hoon.” Wrong plural/version → runtime error.

### 3.2 Build an unstructured object

```go
deployment := &unstructured.Unstructured{
  Object: map[string]interface{}{
    "apiVersion": "apps/v1",
    "kind": "Deployment",
    "metadata": map[string]interface{}{"name": "demo-deployment"},
    "spec": map[string]interface{}{ /* ... */ },
  },
}
```

### 3.3 Call resource interface methods

```go
result, err := client.
  Resource(deploymentRes).
  Namespace(apiv1.NamespaceDefault).
  Create(ctx, deployment, metav1.CreateOptions{})
```

You’ll use the same interface for `Get/List/Update/Delete/Patch/Apply` (see `ResourceInterface` in [`../../dynamic/interface.go`](../../dynamic/interface.go)).

---

## 4. Runtime “shape” work: nested getters/setters

Typed clients let you write `dep.Spec.Replicas = ...`. Dynamic clients require working with nested maps/slices.

The example uses helpers like:

- `unstructured.SetNestedField(...)`
- `unstructured.NestedSlice(...)`
- `unstructured.NestedInt64(...)`

```mermaid
flowchart LR
  U[Unstructured.Object\nmap[string]interface{}] --> Get[unstructured.Nested* helpers]
  Get --> Validate["validate found/type"]
  Validate --> Set[unstructured.SetNestedField]
```

**Hinglish:** Dynamic = “JSON ke saath Go”. Har Nested call ke saath `found`/type check essential hai.

---

## 5. Controllers with dynamic resources (informers + listers)

Dynamic clients can still use informer-style caches, but the “typed informer factories” are replaced by dynamic equivalents:

- `dynamic/dynamicinformer`: `DynamicSharedInformerFactory` (see [`../../dynamic/dynamicinformer/interface.go`](../../dynamic/dynamicinformer/interface.go))
- `dynamic/dynamiclister`: listers over `unstructured.Unstructured` (see [`../../dynamic/dynamiclister/interface.go`](../../dynamic/dynamiclister/interface.go))

```mermaid
flowchart TD
  DC[dynamic client] --> DSIF[DynamicSharedInformerFactory]
  DSIF --> GI[informers.GenericInformer\n(for a GVR)]
  GI --> Inf[SharedIndexInformer]
  Inf --> Indexer[Indexer cache]
  Indexer --> L[dynamiclister.Lister]
  Inf --> H[Event handlers]
  H --> Q[(workqueue)]
  Q --> W[Workers reconcile\n(read from lister)]
```

**Hinglish:** Pattern same hai (informer + workqueue), bas object type `unstructured` ho jata hai.

---

## 6. When to prefer typed vs dynamic

### Prefer typed (`kubernetes` clientset) when

- You work with built-in APIs and want compile-time validation and ergonomic types.
- You want less runtime “map plumbing”.

Start here: [`../kubernetes/README.md`](../kubernetes/README.md)

### Prefer dynamic when

- You target CRDs without generated clients.
- You build “generic” tooling (kubectl-like behavior) and need to handle many resource kinds.
- You accept runtime validation and want decoupling from API type changes.

---

## 7. References

- Interfaces: [`../../dynamic/interface.go`](../../dynamic/interface.go)
- Client implementation: [`../../dynamic/simple.go`](../../dynamic/simple.go)
- Dynamic CRUD example: [`../../examples/dynamic-create-update-delete-deployment`](../../examples/dynamic-create-update-delete-deployment)
- Dynamic informer factory: [`../../dynamic/dynamicinformer/interface.go`](../../dynamic/dynamicinformer/interface.go)
- Dynamic lister: [`../../dynamic/dynamiclister/interface.go`](../../dynamic/dynamiclister/interface.go)
