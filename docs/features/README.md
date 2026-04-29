# Feature gates (`features`)

This page explains how client-go feature gates work and why they matter for behavior changes (serialization formats, TLS rotation, etc.).

**English:** Feature gates are a controlled way to toggle behavior without breaking compatibility.

**Hinglish:** Feature gate = “switch” that can change runtime behavior. Debugging ke time pe, always ask: “kya feature enabled hai?”

---

## 1. Where feature gates live

client-go exposes feature gates from `k8s.io/client-go/features`.

Entry points (see [`../../features/features.go`](../../features/features.go)):

- `features.FeatureGates()` → returns the active gates implementation
- `features.ReplaceFeatureGates(newGates)` → override default behavior (binaries often do this)

Default implementation is env-var driven and is initialized in `init()`.

---

## 2. Default configuration: environment variables `KUBE_FEATURE_*`

The env-var gate implementation is in [`../../features/envvar.go`](../../features/envvar.go):

- on first `Enabled(...)` call, it loads known features from environment variables
- env var key is: `KUBE_FEATURE_<FeatureName>`
- values must parse as boolean; invalid values are ignored and logged
- “locked” features cannot be changed away from default

```mermaid
flowchart TD
  Enabled[FeatureGates().Enabled(X)] --> Once{first call?}
  Once -->|yes| Load[read env vars\nKUBE_FEATURE_*]
  Once -->|no| Cache[use cached map]
  Load --> Cache
  Cache --> Answer[true/false]
```

**Hinglish:** Env vars are read once. Agar tum runtime pe env var change karoge, it won’t re-evaluate automatically.

---

## 3. ReplaceFeatureGates: controlling features from flags

`ReplaceFeatureGates` (see [`../../features/features.go`](../../features/features.go)) exists so binaries can:

1. register client-go features in their own registry
2. control toggles via CLI flags (not env vars)
3. replace client-go’s gates with that registry

The file warns if you replace after the default implementation has already read env vars (initialization order matters).

```mermaid
sequenceDiagram
  participant Bin as YourBinary
  participant CG as client-go features
  participant Reg as YourRegistry
  Bin->>CG: AddFeaturesToExistingFeatureGates(Reg)
  Bin->>Reg: parse flags (--feature-gates)
  Bin->>CG: ReplaceFeatureGates(Reg)
```

---

## 4. Examples of feature impact in this repo

### 4.1 CBOR content negotiation (dynamic + rest)

Dynamic client config toggles Accept/ContentType based on features (see [`../../dynamic/simple.go`](../../dynamic/simple.go)):

- `features.ClientsAllowCBOR`
- `features.ClientsPreferCBOR`

`rest/config.go` also references CBOR gating (see the `ClientsAllowCBOR` check).

```mermaid
flowchart LR
  Gate[ClientsAllowCBOR?] -->|no| JSON[application/json only]
  Gate -->|yes| Prefer{ClientsPreferCBOR?}
  Prefer -->|no| Accept[Accept: json;q=0.9, cbor;q=1]
  Prefer -->|yes| CBOR[ContentType: application/cbor]
```

### 4.2 TLS CA rotation and transport cache behavior

Transport code supports CA/cert reload semantics, and tests refer to gates like:

- `ClientsAllowCARotation`
- `ClientsAllowTLSCacheGC`

Search references appear under `transport/*` tests (see grep results).

**Hinglish:** Feature gates here can change subtle behavior around TLS caching/reloading—important in long-running controllers.

---

## 5. Practical guidance

- **Surface gates in diagnostics**: log enabled gates at startup for reproducibility.
- **Be cautious with “Prefer” flags**: choosing a different wire format can affect intermediaries and debug tooling.
- **Initialization order**: if you plan to `ReplaceFeatureGates`, do it early.

---

## 6. References

- Feature gate entry points: [`../../features/features.go`](../../features/features.go)
- Env var implementation: [`../../features/envvar.go`](../../features/envvar.go)
- Dynamic CBOR negotiation: [`../../dynamic/simple.go`](../../dynamic/simple.go)
