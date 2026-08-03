# auto-mcp-registry — Functional Specification

Status: draft, derived from stakeholder Q&A on 2026-08-03. Sections marked
`Open decision` are recommendations, not settled — the author explicitly
delegated these and should push back on the PR if the recommendation is wrong.

## 1. Problem statement

Developers running Claude Code / Claude Desktop locally need to configure and
run multiple MCP servers by hand: writing launch commands, managing secrets,
starting/stopping processes, and adding each one individually to Claude's MCP
config. `auto-mcp-registry` is a local-machine registry + orchestrator that:

- catalogs MCP servers a developer wants available, via a git-managed config file,
- manages their runtime lifecycle (spawn, stop, health-check, auto-restart),
- fronts them behind a single aggregation point so Claude Code/Desktop only
  ever needs **one** MCP entry, no matter how many backend servers exist.

## 2. Users & environment

- **Primary user:** individual developer, running everything on their own
  machine. No shared/hosted mode, no multi-tenancy, no built-in auth layer.
- **Scale:** v1 targets under 10 registered servers per developer. Design for
  simplicity over throughput.

## 3. Core components (v1, full stack)

### 3.1 Registry (config file)

- A declarative manifest, checked into git (this repo or a per-team repo),
  edited via normal PR review — no runtime "register" API in v1.
- Each entry has a `type` discriminator (see 3.2) plus transport, secrets
  references, and health-check settings.

Example shape (illustrative, not final schema):

```yaml
servers:
  - name: github
    type: process              # process | container
    transport: stdio
    command: ["npx", "-y", "@modelcontextprotocol/server-github"]
    secrets:
      - name: GITHUB_TOKEN
        source: onepassword
        ref: "op://dev/github-mcp/token"
    restart:
      policy: backoff
      max_attempts: 5

  - name: internal-crm
    type: container
    runtime: podman
    transport: streamable-http
    image: registry.internal/sugarai/crm-mcp:latest
    port: 8090
    secrets:
      - name: CRM_API_KEY
        source: onepassword
        ref: "op://dev/crm-mcp/api-key"

  - name: hosted-search
    type: remote
    transport: streamable-http
    url: https://search-mcp.internal.sugarai.com
    secrets:
      - name: Authorization
        source: onepassword
        ref: "op://dev/search-mcp/bearer"
        inject_as: header
```

`type: remote` covers already-running backends the tool doesn't spawn, so the
three lifecycle answers ("containers", "local processes", "not sure yet") are
all represented as explicit, coexisting options rather than one chosen mode.

### 3.2 Lifecycle manager

- `process`: spawns the command as a local child process (stdio transport).
- `container`: runs it via **Podman** (confirmed preference).
- `remote`: no spawning — tracked for health only.
- **Failure policy:** auto-restart with exponential backoff, capped attempts,
  surfaced as unhealthy once exhausted (confirmed).

### 3.3 Secrets

- Backend: **1Password** (confirmed). Secrets are referenced by `op://` path
  in the manifest, never stored in the manifest itself.
- Injection differs by transport, since these are not interchangeable:
  - `process` / `container` (stdio or local HTTP): secret is resolved to an
    **environment variable** at spawn time.
  - `remote` (Streamable HTTP backend the aggregator calls into): secret is
    resolved to a **header** injected by the aggregator on each request.

### 3.4 Aggregator (the "proxy")

**Open decision (recommended: MCP aggregator, not an HTTP reverse proxy).**

Two confirmed constraints combine to rule out simple routing:

- Claude Code/Desktop must see traffic through **one endpoint** ("single
  endpoint, many servers").
- The tool must **not** write to Claude's own MCP config ("registry is
  separate" — no auto-editing `.claude.json` / `claude_desktop_config.json`).

Path-based routing (`/server-name/`) or port-per-server would each require
adding N entries to Claude's config — exactly what the second constraint
rules out. So the aggregator must itself **be** a single MCP server (one
Claude config entry, added manually once) that internally holds N MCP client
connections to the backends, and:

- on startup / backend registration, calls `tools/list` on each backend and
  re-exposes their tools under a namespaced name (e.g. `github__create_issue`)
  to avoid collisions,
- forwards `tools/call` for a namespaced tool to the correct backend client
  and returns its result,
- forwards capability negotiation and relevant notifications per backend.

A plain HTTP path-based reverse proxy is out of scope for v1 as the *primary*
mechanism, but may exist later as a secondary surface for non-Claude HTTP
consumers if a need arises — not required now.

### 3.5 CLI

Minimum verbs for v1:

- `amr status` — list registered servers, lifecycle state, health.
- `amr up` / `amr down [server]` — start/stop all or one.
- `amr restart <server>`
- `amr logs <server>` — tail process/container output.
- `amr validate` — lint the manifest (schema, unresolved secret refs, etc.)

## 4. Transports supported (backends)

- `stdio` (via bridging into the aggregator's MCP client connections)
- `streamable-http` (current MCP HTTP transport spec)

Legacy SSE transport is out of scope for v1 (not selected).

## 5. Language / implementation

**Open decision (recommended: TypeScript/Node).**

The aggregator is the crux: it must implement full MCP client *and* server
protocol semantics (capability negotiation, tool listing/caching, session
per backend, notifications) — not just byte-shuttling a proxy would need.
The official MCP SDK is most mature in TypeScript for both client and server
roles. Go would give a nicer single-binary CLI distribution story, but the
protocol-semantics gap on the aggregator side outweighs that for v1. Author
should confirm or override before implementation starts.

## 6. Explicit non-goals (v1)

- No shared/hosted registry, no multi-user auth.
- No auto-editing of Claude Code/Desktop config files.
- No plain HTTP path-based reverse proxy as the primary access mechanism.
- No SSE transport support.
- No secrets backends other than 1Password.

## 7. Open decisions summary

| Area | Recommendation | Needs confirmation |
|---|---|---|
| Aggregation model | MCP aggregator (not HTTP proxy) | Yes |
| Implementation language | TypeScript/Node | Yes |
