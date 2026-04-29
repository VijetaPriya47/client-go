# `transport` (RoundTripper chain: TLS + auth + wrappers)

This page covers `k8s.io/client-go/transport`, which builds the HTTP transport stack used by `rest` (and therefore typed/dynamic clients).

**English:** transport turns config (TLS, bearer tokens, impersonation, exec plugins, etc.) into an `http.RoundTripper` chain.

**Hinglish:** Actual “request pe token lagana”, “TLS handshake”, “impersonation headers”, “gzip on/off” — yeh sab `RoundTripper` stack handle karta hai.

---

## 1. Two configs you’ll see: `rest.Config` vs `transport.Config`

- `rest.Config` (see [`../../rest/config.go`](../../rest/config.go)) is the public “client config” used everywhere.
- `transport.Config` (see [`../../transport/config.go`](../../transport/config.go)) is the transport-specific subset.

They both include concepts like `Transport` and `WrapTransport`.

---

## 2. `transport.New`: build the base transport then wrap it

The entry point in [`../../transport/transport.go`](../../transport/transport.go):

- If you set `config.Transport` and also set TLS options (`CA`, client certs, `Insecure`), that is rejected.\n
  Hinglish: custom transport + TLS knobs together is ambiguous/unsafe.
- Otherwise, it builds (or reuses) a TLS-capable transport and then calls `HTTPWrappersForConfig`.

```mermaid
flowchart TD
  Cfg[transport.Config] --> Check{custom Transport\n+ TLS options?}
  Check -->|invalid| Err[error]
  Check -->|ok| BaseRT[base RoundTripper\n(custom or TLS cached)]
  BaseRT --> Wrap[HTTPWrappersForConfig]
  Wrap --> FinalRT[final RoundTripper chain]
```

---

## 3. TLSConfigFor: what TLS does client-go enforce?

`TLSConfigFor` in [`../../transport/transport.go`](../../transport/transport.go) builds a `tls.Config` (or returns nil if no TLS is required).

Important properties:

- Enforces `MinVersion: TLS1.2`
- Disallows `CA` + `Insecure` at the same time
- Supports **static** client certs (cert/key bytes) or **dynamic** loading from files
- Supports optional `GetClientCertificate` callback (certificate rotation / external providers)

```mermaid
flowchart LR
  Inputs["CAData/CAFile\nCertData/CertFile\nKeyData/KeyFile\nInsecure/ServerName"] --> TLS[TLSConfigFor]
  TLS --> TlsCfg["*tls.Config\n(min TLS1.2)"]
  TlsCfg --> Handshake[TLS handshake]
```

**Hinglish:** TLS part mostly “set once” hota hai, but rotation use-cases ke liye file reload / callback hooks exist.

---

## 4. `WrapTransport`: the safe way to inject custom behavior

In [`../../transport/config.go`](../../transport/config.go), `Config.Wrap(fn)` composes a wrapper function onto `WrapTransport`.

This is the recommended extension mechanism when you want to:

- add custom headers
- add tracing/metrics
- implement special retry logic at HTTP layer (careful!)
- log requests/responses (careful with secrets)

```mermaid
flowchart TD
  Base[base RoundTripper] --> W1[Wrapper 1]
  W1 --> W2[Wrapper 2]
  W2 --> WN[Wrapper N]
  WN --> Do[HTTP Do(req)]
```

**Hinglish:** `WrapTransport` = “middleware chain”. Most customizations should be wrappers, not replacing the whole Transport.

---

## 5. Auth and impersonation (conceptual)

`transport.Config` includes:

- basic auth (`Username`/`Password`)
- bearer token (`BearerToken`/`BearerTokenFile`)
- impersonation (`Impersonate`)

These features are typically implemented as wrapper round-trippers that mutate request headers.

```mermaid
flowchart LR
  Req[http.Request] --> AuthRT[Auth wrapper\n(Authorization)]
  AuthRT --> ImpRT[Impersonation wrapper\n(Impersonate-* headers)]
  ImpRT --> Base[Base transport\n(TLS + HTTP)]
```

---

## 6. References

- Transport config: [`../../transport/config.go`](../../transport/config.go)
- Transport builder + TLSConfigFor: [`../../transport/transport.go`](../../transport/transport.go)
- REST config (calls into transport): [`../../rest/config.go`](../../rest/config.go)
- Next: REST deep dive: [`../rest/README.md`](../rest/README.md)
