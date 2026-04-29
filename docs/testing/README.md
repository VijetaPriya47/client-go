# `testing` (fake client + reactors)

This page covers `k8s.io/client-go/testing`: the “fake client” infrastructure used by generated `kubernetes/fake` clients and unit tests.

**English:** The fake client is a fast, in-process simulation of client-go interactions. It is **not** a full apiserver.

**Hinglish:** Fake client ka job: “tumne kaunsi API calls ki?” + “canned responses do” + “simple watch events”. But server-side validation/defaulting/SSA behavior expect mat karo.

The package doc in [`../../testing/doc.go`](../../testing/doc.go) is explicit about scope and limitations.

---

## 1. What the fake client is (and isn’t)

From [`../../testing/doc.go`](../../testing/doc.go):

- Good for unit tests verifying call structure and responses.
- Not a faithful apiserver model: defaulting, validation, SSA semantics, strategic merge patch, advanced selectors, etc. are not supported.

```mermaid
flowchart LR
  Code[Tested code] --> FC[Fake client]
  FC --> Actions[records Actions]
  FC --> Reactors[Reactor chains\n(reactions + watch reactions)]
  Reactors --> Tracker[ObjectTracker\n(optional state)]
  note1["Not a real apiserver:\nno full validation/defaulting/conversion"]
  FC --- note1
```

---

## 2. `Fake`: action recording + reactor chains

Core struct: `testing.Fake` in [`../../testing/fake.go`](../../testing/fake.go):

- records every `Action` (chronological list)
- runs a **ReactionChain** for normal requests
- runs a **WatchReactionChain** for watch requests

You can install custom behavior:

- `AddReactor(verb, resource, fn)` / `PrependReactor(...)`
- `AddWatchReactor(resource, fn)` / `PrependWatchReactor(...)`

```mermaid
sequenceDiagram
  participant Code
  participant Fake as testing.Fake
  participant R as ReactorChain
  Code->>Fake: client.CoreV1().Pods(ns).Get(...)
  Fake->>Fake: record Action
  Fake->>R: try reactors in order
  R-->>Fake: (handled?, obj, err)
  Fake-->>Code: obj/err
```

**Hinglish:** Reactor chain is like middleware: pehle match hua reactor wins. `Prepend*` use karke “catch-all” rules top pe rakho.

---

## 3. Actions: structured “what happened”

Actions are created via helper constructors in [`../../testing/actions.go`](../../testing/actions.go), e.g.:

- `NewGetAction(...)`, `NewListAction(...)`, `NewCreateAction(...)`
- `New*SubresourceAction(...)`

Fake clients record actions so your tests can assert:

- which verb/resource/namespace/name was used
- which options (ListOptions, GetOptions, etc.) were passed

---

## 4. ObjectTracker: stateful behavior + default reactors

`ObjectTracker` in [`../../testing/fixture.go`](../../testing/fixture.go) is a simple in-memory object store that supports:

- `Create/Update/Patch/Apply/Delete`
- `Get/List`
- `Watch`

`ObjectReaction(tracker)` (same file) returns a ReactorFunc that applies Actions to the tracker.

```mermaid
flowchart TD
  Fake[testing.Fake] -->|Action| Reactor[ObjectReaction(tracker)]
  Reactor --> Tracker[ObjectTracker]
  Tracker --> Obj[runtime.Object]
```

**Hinglish:** Tracker is “fake storage”. But it still won’t behave like apiserver for validation/defaulting.

---

## 5. Testing informers with fake clients (important gotcha)

The repo includes a focused example:

- [`../../examples/fake-client`](../../examples/fake-client)

In [`../../examples/fake-client/main_test.go`](../../examples/fake-client/main_test.go), the test:

- creates `fake.NewSimpleClientset()`
- prepends a watch reactor to expose a `watcherStarted` signal
- starts a real `SharedInformerFactory`
- waits for cache sync and watcher start **before injecting objects**

Why? The example explicitly notes:

- fake client doesn’t support resourceVersion properly
- writes between initial LIST and watch establishment can be missed

```mermaid
sequenceDiagram
  participant T as Test
  participant FC as fake.Clientset
  participant Inf as SharedInformer
  participant W as WatchReactor
  T->>FC: PrependWatchReactor("*", ...)
  T->>Inf: Start()
  Inf->>FC: LIST (initial)
  T->>T: WaitForCacheSync
  Inf->>FC: WATCH
  FC->>W: WatchAction -> tracker.Watch(...)
  W-->>T: close(watcherStarted)
  T->>FC: Create(Pod)
  Inf-->>T: Add handler receives Pod
```

**Hinglish:** Informer tests with fake clients are tricky—watch establishment timing matters. Complex informer/controller behavior is often better tested with integration tests.

---

## 6. When to use this vs integration tests

- Use fake client for unit tests where you control behavior via reactors and want fast feedback.
- Use a real apiserver (envtest/kind/integration) when you depend on:
  - server-side defaulting/validation
  - SSA field ownership
  - real watch semantics

---

## 7. References

- Package doc (scope/limitations): [`../../testing/doc.go`](../../testing/doc.go)
- Fake struct + reactor chains: [`../../testing/fake.go`](../../testing/fake.go)
- Action helpers: [`../../testing/actions.go`](../../testing/actions.go)
- ObjectTracker + ObjectReaction: [`../../testing/fixture.go`](../../testing/fixture.go)
- Example: fake client + real informers: [`../../examples/fake-client/main_test.go`](../../examples/fake-client/main_test.go)
