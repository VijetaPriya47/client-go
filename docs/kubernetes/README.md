# `kubernetes` (typed clientset)

This page covers the typed clientset in `k8s.io/client-go/kubernetes`.

**English:** The typed clientset gives compile-time, versioned APIs like `CoreV1().Pods(...)`, `AppsV1().Deployments(...)`, etc.

**Hinglish:** Agar tum “known Kubernetes APIs” (Pods/Deployments/Services…) use kar rahe ho, typed clientset best hai: method names + types compile-time pe hi guard kar dete hain—runtime surprises kam.

---

## 1. Mental model

The typed clientset is a **factory** for group-version clients (CoreV1, AppsV1, …). Each group-version client exposes resource interfaces with strongly typed methods (`Create`, `Get`, `List`, `Watch`, `Patch`, `Apply`, …).

```mermaid
flowchart TD
  Cfg[rest.Config] --> CS[kubernetes.Clientset]
  CS --> Core[CoreV1()]
  CS --> Apps[AppsV1()]
  Core --> Pods["Pods(namespace)"]
  Apps --> Deps["Deployments(namespace)"]
  Pods --> Call1["Get/List/Create/..."]
  Deps --> Call2["Create/Update/Delete/..."]
```

Internally, this clientset is generated (`client-gen`). The root glue lives in [`../../kubernetes/clientset.go`](../../kubernetes/clientset.go).

---

## 2. The API shape: group/version → resource → methods

You can see the method surface for a resource in its typed client. Example: Pods (`CoreV1().Pods(ns)`):

- Interface definition: [`../../kubernetes/typed/core/v1/pod.go`](../../kubernetes/typed/core/v1/pod.go)

It includes methods like:

- `Get`, `List`, `Watch`
- `Create`, `Update`, `Delete`
- `Patch`
- `Apply` / `ApplyStatus` (Server-Side Apply)
- Subresources when relevant (e.g. `UpdateStatus`, `UpdateEphemeralContainers`)

**Hinglish:** Typed clients “kubectl ke verbs” ko Go methods mein map kar dete hain—plus SSA builders and subresources.

---

## 3. Minimal usage pattern (from examples)

The canonical out-of-cluster flow (build config → build clientset → choose resource client) is demonstrated in [`../../examples/create-update-delete-deployment/main.go`](../../examples/create-update-delete-deployment/main.go):

```go
config, err := clientcmd.BuildConfigFromFlags("", *kubeconfig)
if err != nil { panic(err) }

clientset, err := kubernetes.NewForConfig(config)
if err != nil { panic(err) }

deploymentsClient := clientset.AppsV1().Deployments(apiv1.NamespaceDefault)
```

Then you can call `Create`, `Get`, `Update`, `List`, `Delete` on `deploymentsClient`.

---

## 4. Concurrency control: Update vs conflicts

The deployment example contains an important controller-grade pattern: **retry on conflict**.

**Why it happens:** Kubernetes uses optimistic concurrency with `resourceVersion`. If two writers update the same object, one may get a conflict; you should re-`Get` and retry.

The example uses `retry.RetryOnConflict(...)` with exponential backoff:

```go
retryErr := retry.RetryOnConflict(retry.DefaultRetry, func() error {
    result, getErr := deploymentsClient.Get(ctx, "demo-deployment", metav1.GetOptions{})
    if getErr != nil { return getErr }
    result.Spec.Replicas = ptr.To[int32](1)
    _, updateErr := deploymentsClient.Update(ctx, result, metav1.UpdateOptions{})
    return updateErr
})
```

**Hinglish:** “Update karte waqt conflict aaye” means someone else modified it. Proper approach: latest version leke dubara apply karo.

---

## 5. How requests are actually built (REST underneath)

Typed clients ultimately build REST requests using the `rest` request builder (verb/resource/name/subresource/params/body). You can see the request builder in [`../../rest/request.go`](../../rest/request.go).

Example from the typed Pod client shows the pattern:

- `Namespace(...)`
- `Resource("pods")`
- `Name(podName)`
- `SubResource("...")`
- `Do(ctx).Into(result)`

This is visible in [`../../kubernetes/typed/core/v1/pod.go`](../../kubernetes/typed/core/v1/pod.go) for subresource update calls.

---

## 6. When NOT to use the typed clientset

Use `dynamic` when:

- You are working with CRDs **without** generated typed clients/informers.
- You are writing tooling that must work across many clusters with different APIs without recompiling.

Start here: [`../dynamic/README.md`](../dynamic/README.md) (Phase 3).

---

## 7. References

- Package marker: [`../../kubernetes/doc.go`](../../kubernetes/doc.go)
- Generated clientset glue: [`../../kubernetes/clientset.go`](../../kubernetes/clientset.go)
- Typed resource example: [`../../kubernetes/typed/core/v1/pod.go`](../../kubernetes/typed/core/v1/pod.go)
- Runnable typed CRUD example: [`../../examples/create-update-delete-deployment`](../../examples/create-update-delete-deployment)
