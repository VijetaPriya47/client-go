# Example: `examples/fake-client` (fake client + real informers in tests)

This page explains [`../../examples/fake-client`](../../examples/fake-client), which demonstrates how to combine:

- a **fake typed clientset** (`kubernetes/fake`)
- with a **real SharedInformerFactory**

**English:** It’s a pragmatic pattern for unit tests, but it comes with sharp edges (especially around watches and resourceVersions).

**Hinglish:** Fake client ke saath informer “mostly works”, but perfect apiserver semantics expect mat karo. Example file explicitly calls this out.

---

## 1. Run it

Upstream README:

- [`../../examples/fake-client/README.md`](../../examples/fake-client/README.md)

Run:

```bash
go test -v k8s.io/client-go/examples/fake-client
```

---

## 2. What the test is proving

In [`../../examples/fake-client/main_test.go`](../../examples/fake-client/main_test.go), the test proves:

1. a fake client can host object state (`Tracker()`)
2. a real informer can LIST/WATCH against that fake client
3. injected objects (`Create`) can produce handler callbacks (`AddFunc`)

```mermaid
flowchart TD
  T[Test] --> FC[fake.NewSimpleClientset]
  FC --> TR[Tracker (ObjectTracker)]
  T --> F[SharedInformerFactory]
  F --> PI[Pod informer]
  PI --> H[AddFunc handler]
  T -->|Create Pod| FC
  FC -->|updates tracker| TR
  PI -->|watch event| H
  H --> Ch[pods channel]
```

---

## 3. The watch reactor: the key trick

The test sets up:

- a `watcherStarted` channel
- a **catch-all watch reactor** via `PrependWatchReactor("*", ...)`

That reactor:

1. extracts `ListOptions` from the watch action
2. calls `client.Tracker().Watch(gvr, ns, opts)`
3. closes `watcherStarted` once the watch is established

```mermaid
sequenceDiagram
  participant T as Test
  participant FC as FakeClientset
  participant R as WatchReactor
  participant TR as Tracker
  participant Inf as Informer
  T->>FC: PrependWatchReactor("*", R)
  T->>Inf: Start()
  Inf->>FC: WATCH request
  FC->>R: WatchActionImpl
  R->>TR: Watch(gvr, ns, opts)
  R-->>T: close(watcherStarted)
```

**Hinglish:** Ye reactor “plugs” the watch stream into the tracker so informer ko events mil sakein.

---

## 4. The big gotcha: resourceVersion + missed events

The example explicitly notes (paraphrased from the comments):

- Fake client doesn’t support resourceVersion properly.
- Writes after initial LIST and before watch establishment can be missed.
- Therefore, the test waits for `watcherStarted` before calling `Create`.

```mermaid
flowchart LR
  List[initial LIST] --> Gap[gap: before WATCH]
  Gap --> Create[Create object]:::bad
  Gap --> Miss[may be missed by informer]:::bad
  classDef bad stroke-dasharray: 5 5;
```

**Practical test rule:**

- Start informers
- Wait for cache sync
- Wait for watch reactor signal (if needed)
- Then inject objects

---

## 5. When to use this pattern vs integration tests

Use this pattern when:

- You want quick, deterministic unit tests
- You mostly care about “my handler gets called” / “my reconcile makes API calls”

Prefer integration tests when you need:

- realistic validation/defaulting
- SSA managed fields
- real watch semantics under resourceVersion

See also: [`../testing/README.md`](../testing/README.md).

---

## 6. References

- Example test: [`../../examples/fake-client/main_test.go`](../../examples/fake-client/main_test.go)
- Example README: [`../../examples/fake-client/README.md`](../../examples/fake-client/README.md)
- Fake client infra: [`../testing/README.md`](../testing/README.md)
