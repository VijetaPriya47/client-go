# Example: `examples/leader-election` (HA leader election)

This page explains [`../../examples/leader-election`](../../examples/leader-election): how to use `tools/leaderelection` so only **one** replica is active at a time.

**English:** Leader election is a coordination mechanism, not a fencing system. It reduces “double writers” but does not provide perfect safety if your code continues after stepping down.

**Hinglish:** Leader election ka goal “single active writer” hai. Lekin agar tum cancel ke baad bhi background loop chalate rahe, toh do leaders ek saath write kar sakte hain. Example file isi warning ko highlight karta hai.

---

## 1. Run it

The upstream README is short and accurate:

- [`../../examples/leader-election/README.md`](../../examples/leader-election/README.md)

You run 2–3 processes with different `-id` values and kill the current leader to see a new one elected.

---

## 2. Core flow in `main.go`

Source: [`../../examples/leader-election/main.go`](../../examples/leader-election/main.go)

### 2.1 Build a config (in-cluster or kubeconfig)

`buildConfig(kubeconfig)` chooses between:

- out-of-cluster: `clientcmd.BuildConfigFromFlags("", kubeconfig)`
- in-cluster: `rest.InClusterConfig()`

```mermaid
flowchart TD
  Args[kubeconfig flag] --> Decide{empty?}
  Decide -->|no| Out[BuildConfigFromFlags]
  Decide -->|yes| In[InClusterConfig]
  Out --> Cfg[rest.Config]
  In --> Cfg
```

### 2.2 Build a Lease lock

The example uses a **Lease** lock (preferred):

```go
lock := &resourcelock.LeaseLock{
  LeaseMeta: metav1.ObjectMeta{Name: leaseLockName, Namespace: leaseLockNamespace},
  Client: client.CoordinationV1(),
  LockConfig: resourcelock.ResourceLockConfig{Identity: id},
}
```

Lease-based locks are less contentious to watch than older ConfigMap/Endpoints locks (those are removed/migrated).

Relevant interfaces: [`../../tools/leaderelection/resourcelock/interface.go`](../../tools/leaderelection/resourcelock/interface.go)

```mermaid
flowchart LR
  ID[Identity string] --> RLC[ResourceLockConfig]
  RLC --> Lock[LeaseLock]
  Lock --> API[CoordinationV1 API\nLease object]
```

### 2.3 Run the leader election loop

Leader election is started with:

```go
leaderelection.RunOrDie(ctx, leaderelection.LeaderElectionConfig{ ... })
```

The config includes:

- `LeaseDuration`
- `RenewDeadline`
- `RetryPeriod`
- `ReleaseOnCancel: true`
- callbacks: `OnStartedLeading`, `OnStoppedLeading`, `OnNewLeader`

Validation rules are enforced in [`../../tools/leaderelection/leaderelection.go`](../../tools/leaderelection/leaderelection.go), e.g. `LeaseDuration > RenewDeadline`, `RenewDeadline > RetryPeriod*JitterFactor`, callbacks must not be nil.

```mermaid
flowchart TD
  Start[RunOrDie] --> Validate[NewLeaderElector validates config]
  Validate --> Acquire[acquire lease]
  Acquire -->|success| Lead[OnStartedLeading(ctx)]
  Lead --> Renew[renew loop]
  Renew -->|lost/ctx done| Stop[OnStoppedLeading()]
  Acquire -->|fail| Stop
```

---

## 3. The most important warning: ReleaseOnCancel + background loops

The example includes a strong comment:

- if `ReleaseOnCancel: true`, you **must** ensure code guarded by the lease terminates **before** canceling; otherwise another process can become leader while your old work continues.

**Hinglish:** Leader election is not fencing. Cancel ke baad “write” continue mat karo—warna split-brain style behavior.

---

## 4. How this fits controllers

Typical HA controller topology:

- each replica runs informers + workqueue
- only the leader starts workers that write to the API (or only the leader runs the whole reconcile loop)

```mermaid
flowchart TD
  subgraph podA [Replica A]
    LEA[LeaderElector] -->|leader| WA[workers]
    LEA -->|follower| SA[standby]
  end
  subgraph podB [Replica B]
    LEB[LeaderElector] -->|leader| WB[workers]
    LEB -->|follower| SB[standby]
  end
  WA --> API[APIServer]
  WB --> API
```

**Hinglish:** Decide karo: followers should “do nothing” or do read-only work. Write path ideally single leader.

---

## 5. References

- Example: [`../../examples/leader-election/main.go`](../../examples/leader-election/main.go)
- Package docs + config validation: [`../../tools/leaderelection/leaderelection.go`](../../tools/leaderelection/leaderelection.go)
- Resource lock interface: [`../../tools/leaderelection/resourcelock/interface.go`](../../tools/leaderelection/resourcelock/interface.go)
