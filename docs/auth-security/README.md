# Auth & security (plugins, exec creds, transport safety)

This page consolidates authentication-related concepts in client-go:

- kubeconfig auth methods (`clientcmd` / `rest.Config`)
- auth plugins (blank imports)
- exec credential plugins
- transport-level safety constraints

**English:** Auth is configured through `rest.Config` (directly or via kubeconfig). Some auth providers are opt-in plugins.

**Hinglish:** Client-go ka auth “config-driven” hai. Agar kubeconfig mein plugin configured hai but tumne plugin import nahi kiya, you’ll get confusing auth failures.

---

## 1. Where auth lives in config

`rest.Config` includes:

- `BearerToken` / `BearerTokenFile`
- `AuthProvider` (legacy-style providers)
- `ExecProvider` (exec credential plugins)
- `TLSClientConfig` (client certs, CA, server name)

See [`../../rest/config.go`](../../rest/config.go).

```mermaid
flowchart TD
  Kubeconfig[clientcmd loads kubeconfig] --> RC[rest.Config]
  RC --> TLS[TLSClientConfig]
  RC --> Token[Bearer token]
  RC --> Exec[ExecProvider]
  RC --> AuthP[AuthProvider]
  RC --> Transport[transport.New\n(RoundTripper chain)]
```

---

## 2. Auth plugins: blank imports enable providers

The examples README points out that some auth plugins are not loaded by default.

client-go includes plugin packages under `plugin/pkg/client/auth/*`.

Convenience bundles:

- common plugins: [`../../plugin/pkg/client/auth/plugins.go`](../../plugin/pkg/client/auth/plugins.go) (currently imports OIDC)
- cloud providers: [`../../plugin/pkg/client/auth/plugins_providers.go`](../../plugin/pkg/client/auth/plugins_providers.go) (Azure, GCP)

```mermaid
flowchart LR
  Main[main package] --> Import["_ \"k8s.io/client-go/plugin/pkg/client/auth\""]
  Import --> Register[init() registers auth providers]
  Register --> clientcmd[clientcmd resolves auth]
```

**Hinglish:** Blank import is “registration”. Without it, kubeconfig auth-provider blocks may not work.

---

## 3. Exec credential plugins (the modern path)

Exec-based auth is configured in kubeconfig (`users[].user.exec`) and represented via `api.ExecConfig` (kubeconfig types are in [`../../tools/clientcmd/api/types.go`](../../tools/clientcmd/api/types.go)).

The exec plugin implementation is under:

- [`../../plugin/pkg/client/auth/exec/exec.go`](../../plugin/pkg/client/auth/exec/exec.go)

Notable design points visible in that file:

- it uses an env var `KUBERNETES_EXEC_INFO` to pass request context to the plugin
- it caches authenticators keyed by config hash (`globalCache`)
- it accepts multiple clientauthentication API versions

```mermaid
sequenceDiagram
  participant CG as client-go
  participant P as ExecPlugin(binary)
  CG->>P: exec (KUBERNETES_EXEC_INFO)
  P-->>CG: credentials (token/cert)
  CG->>API: request with Authorization/TLS creds
```

**Hinglish:** Exec plugins are flexible but also a security boundary—treat plugin binaries like sensitive dependencies.

---

## 4. Transport safety: custom Transport vs TLS options

Transport builder enforces some safety rules (see [`../../transport/transport.go`](../../transport/transport.go)):

- if you set a custom `Transport`, you can’t also set TLS options (`CA`, client certs, `Insecure`), because it becomes ambiguous which layer owns TLS.

```mermaid
flowchart TD
  CustomT[config.Transport != nil] --> TLSOpts{TLS options set?}
  TLSOpts -->|yes| Err[error]
  TLSOpts -->|no| OK[wrap custom transport]
```

**Hinglish:** If you need custom behavior, prefer `WrapTransport` middleware instead of replacing the whole transport.

---

## 5. Practical security checklist

- **Don’t log configs**: `rest.Config.String()` and `.GoString()` are sanitized, but avoid logging tokens/certs anyway.
- **Prefer exec plugins** over legacy auth providers when applicable.
- **Avoid `InsecureSkipTLSVerify`** except for local dev.
- **Pin and audit exec plugin binaries**.

---

## 6. References

- REST config auth fields: [`../../rest/config.go`](../../rest/config.go)
- Transport builder constraints: [`../../transport/transport.go`](../../transport/transport.go)
- Auth plugin bundles: [`../../plugin/pkg/client/auth/plugins.go`](../../plugin/pkg/client/auth/plugins.go), [`../../plugin/pkg/client/auth/plugins_providers.go`](../../plugin/pkg/client/auth/plugins_providers.go)
- Exec auth implementation: [`../../plugin/pkg/client/auth/exec/exec.go`](../../plugin/pkg/client/auth/exec/exec.go)
