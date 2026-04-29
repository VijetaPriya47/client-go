# Technical documentation (handbook)

This directory complements the repository’s root **[README.md](../README.md)**, **[INSTALL.md](../INSTALL.md)**, **[ARCHITECTURE.md](../ARCHITECTURE.md)** (contributor-oriented), and **[examples/README.md](../examples/README.md)**. It walks through **project overview**, **architecture**, and—over time—package-shaped pages that mirror the repo layout.

## Phase 1 (this tree)

| Document | Description |
| -------- | ----------- |
| [Project overview](project-overview.md) | What `k8s.io/client-go` is, versioning, major packages, connection modes, doc map (English + Hinglish). |
| [Architecture](architecture.md) | REST/config, typed vs dynamic clients, informer → workqueue → reconcile pipeline, workqueue semantics, diagrams. |

## Package / example stubs (expand over time)

Short pages link back to godoc, [`ARCHITECTURE.md`](../ARCHITECTURE.md), and Phase 1 chapters.

| Handbook path | Repo area |
| ------------- | --------- |
| [examples/README.md](examples/README.md) | [examples/README.md](../examples/README.md) index + deep links |
| [examples/workqueue.md](examples/workqueue.md) | [examples/workqueue](../examples/workqueue) narrative |
| [tools/cache.md](tools/cache.md) | [tools/cache](../tools/cache) — informers (stub) |
| [util/workqueue.md](util/workqueue.md) | [util/workqueue](../util/workqueue) — queues (stub) |

## Phase 3 (sub-packages)

These pages mirror the repo’s major top-level packages.

| Handbook path | Repo area |
| ------------- | --------- |
| [kubernetes/README.md](kubernetes/README.md) | [kubernetes](../kubernetes) — typed clientset |
| [dynamic/README.md](dynamic/README.md) | [dynamic](../dynamic) — dynamic client, unstructured |
| [discovery/README.md](discovery/README.md) | [discovery](../discovery) + [restmapper](../restmapper) — server discovery and mapping |

## Phase 4 (REST, transport, informers/listers, testing, examples)

| Handbook path | Repo area |
| ------------- | --------- |
| [rest/README.md](rest/README.md) | [rest](../rest) — REST client + `rest.Config` |
| [transport/README.md](transport/README.md) | [transport](../transport) — RoundTripper chain (TLS/auth/wrappers) |
| [informers/README.md](informers/README.md) | [informers](../informers) — SharedInformerFactory + generated informers |
| [listers/README.md](listers/README.md) | [listers](../listers) — generated cache listers |
| [testing/README.md](testing/README.md) | [testing](../testing) — fake client infra + reactors |
| [examples/leader-election.md](examples/leader-election.md) | [examples/leader-election](../examples/leader-election) walkthrough |
| [examples/fake-client.md](examples/fake-client.md) | [examples/fake-client](../examples/fake-client) walkthrough |

## Phase 5 (advanced patterns)

| Handbook path | Focus |
| ------------- | ----- |
| [performance/README.md](performance/README.md) | Performance & scale (informers/workqueues, QPS/Burst, TransformFunc, bookmarks) |
| [server-side-apply/README.md](server-side-apply/README.md) | SSA patterns (`applyconfigurations`, Extract/Apply, conflicts) |
| [features/README.md](features/README.md) | Feature gates and behavior toggles (env vars, ReplaceFeatureGates) |
| [openapi/README.md](openapi/README.md) | OpenAPI v2/v3 and schema-driven tooling |
| [resilience/README.md](resilience/README.md) | Retries, backoff, Retry-After, idempotency |
| [auth-security/README.md](auth-security/README.md) | Auth plugins, exec creds, and transport safety |

## Phase 6 (discoverability + recipes)

| Handbook path | Focus |
| ------------- | ----- |
| [glossary.md](glossary.md) | Shared terminology (API/watch/informer/workqueue/SSA) |
| [quickstarts/controller-skeleton.md](quickstarts/controller-skeleton.md) | Typed controller skeleton recipe |
| [quickstarts/dynamic-controller-skeleton.md](quickstarts/dynamic-controller-skeleton.md) | Dynamic controller skeleton recipe |

## Documentation UI (optional)

If you want a nicer reading experience (nav + search + dark mode + Mermaid rendering), run the local site UI described in **[ui.md](ui.md)**.

## Repository layout quick reference

```
client-go/
├── README.md, INSTALL.md, ARCHITECTURE.md, CHANGELOG.md
├── doc.go                    # package overview (Key Packages)
├── kubernetes/               # typed Clientset
├── discovery/, dynamic/, rest/, transport/
├── tools/cache/, tools/clientcmd/, tools/leaderelection/, …
├── util/workqueue/
├── informers/, listers/, applyconfigurations/
├── examples/                 # runnable patterns (workqueue, leader-election, …)
└── docs/                     # this handbook
```

For upstream contribution rules, see the banner in **[README.md](../README.md)** and **[CONTRIBUTING.md](../CONTRIBUTING.md)**.
