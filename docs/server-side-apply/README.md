# Server-Side Apply (SSA) with client-go

This page explains how to use Server-Side Apply via `client-go`, focusing on:

- `applyconfigurations/*` types (builder API)
- typed clients’ `Apply(...)` methods
- field manager naming, conflicts, and safe controller patterns

**English:** SSA lets multiple actors safely co-manage the same object by tracking field ownership.

**Hinglish:** SSA ka core idea: “maine kaunse fields manage kiye hain” server track karta hai. Isse accidental overwrites kam hote hain, but field manager discipline zaroori hai.

Primary reference: package doc [`../../applyconfigurations/doc.go`](../../applyconfigurations/doc.go).

---

## 1. Why applyconfigurations exist (pointers matter)

`applyconfigurations/doc.go` shows the key pitfall:

- Go structs have required fields with zero values.
- For SSA, “field omitted” must be distinguishable from “field set to zero”.

**Result:** apply configuration types make most fields pointers and provide fluent `With<Field>` methods so you can express “set exactly these fields”.

```mermaid
flowchart LR
  TypedStruct["Normal Go struct\n(required fields, zero values)"] --> Problem["SSA ambiguity:\n'omitted' vs 'zero'"]
  Problem --> ApplyCfg["ApplyConfiguration types\n(pointer fields)"]
  ApplyCfg --> Patch[SSA patch payload]
```

---

## 2. The typed client API: `Apply(...)` + `ApplyOptions`

Typed clients expose `Apply` methods on resource interfaces (e.g. Pods, Deployments). Under the hood, this is a PATCH with apply semantics.

You pass:

- an apply configuration object from `applyconfigurations/<group>/<version>`
- `metav1.ApplyOptions` with:
  - `FieldManager` (required in practice)
  - optional `Force` (controllers commonly use this for the fields they own)

**Hinglish:** `FieldManager` is your “name tag”. Unique and stable rakho, warna ownership tracking messy ho jata hai.

---

## 3. Controller patterns recommended by client-go

`applyconfigurations/doc.go` describes two controller-friendly mechanisms.

### 3.1 Mechanism 1: recreate full desired state each reconcile

In each reconcile, build an apply config that includes **all fields you own**, then call `Apply` with `Force: true`.

```mermaid
flowchart TD
  Event[Key enqueued] --> Reconcile[Reconcile loop]
  Reconcile --> Build[Build apply config\n(all owned fields)]
  Build --> Apply["Apply(FieldManager, Force=true)"]
  Apply --> APIServer[APIServer tracks ownership]
```

**Pros:** simple mental model; consistent convergence.\n
**Cons:** you must be disciplined about including every owned field, every time.

### 3.2 Mechanism 2: extract → modify → apply (safer for complex legacy controllers)

If your controller historically updates different fields via different code paths, “build from scratch” SSA can risk accidentally omitting previously-applied fields (which can cause deletions).

Instead:

1. **Get** the live object (or from informer cache)
2. **Extract** an apply configuration from the object for a chosen field manager
3. **Modify** the extracted config
4. **Apply** it back

This pattern is shown in the doc with `ExtractDeployment(...)` and is supported across many applyconfigurations packages via generated `Extract*` functions (search results exist under `applyconfigurations/**`).

```mermaid
flowchart TD
  Get[Get object\n(or from cache)] --> Extract[Extract*(obj, fieldManager)]
  Extract --> Mutate[Modify apply config]
  Mutate --> Apply["Apply(FieldManager)"]
```

**Hinglish:** Extraction approach “remembers” previously-owned fields, so you don’t accidentally drop fields when you didn’t intend to touch them.

---

## 4. Ownership, conflicts, and Force

SSA ownership is per-field. Conflicts happen when:

- Actor A owns a field
- Actor B tries to set that field with a different value

```mermaid
sequenceDiagram
  participant A as ActorA(fieldManager=A)
  participant S as APIServer(ownership)
  participant B as ActorB(fieldManager=B)
  A->>S: Apply(field x = 1)
  Note over S: field x owned by A
  B->>S: Apply(field x = 2)
  S-->>B: Conflict (field x owned by A)
  B->>S: Apply(field x = 2, Force=true)
  Note over S: ownership moves to B
```

**Controller guidance from `applyconfigurations/doc.go`:** controllers should set `Force: true` for the fields they are responsible for, and choose a **unique FieldManager** per reconciliation loop context.

**Hinglish:** `Force` is powerful—use it only for “my owned fields”. Don’t turn it into “override everything always”.

---

## 5. FieldManager naming

Practical naming rules:

- **stable** across restarts (so ownership doesn’t churn)
- **unique** across distinct reconcilers (so they don’t fight each other)
- include a suffix when you truly have multiple independent apply call sites, e.g.:
  - `"my-controller/spec"`
  - `"my-controller/status"`

---

## 6. References

- SSA design + controller support patterns: [`../../applyconfigurations/doc.go`](../../applyconfigurations/doc.go)
- ApplyConfiguration registry helper: [`../../applyconfigurations/utils.go`](../../applyconfigurations/utils.go)
- Related architecture note: [`../architecture.md`](../architecture.md)


