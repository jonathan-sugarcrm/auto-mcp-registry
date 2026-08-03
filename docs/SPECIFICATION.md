# auto-mcp-registry — Functional Specification

Status: draft, derived from stakeholder Q&A on 2026-08-03 and revised
2026-08-03 after further discussion. Sections marked `Open decision` are
recommendations, not settled — the author explicitly delegated these and
should push back on the PR if the recommendation is wrong.

## 1. Problem statement

Developers running Claude Code / Claude Desktop locally need to configure and
run multiple MCP servers by hand: writing launch commands, managing secrets,
starting/stopping processes, and adding each one individually to Claude's MCP
config. `auto-mcp-registry` is a local-machine registry + orchestrator that:

- catalogs MCP servers a developer wants available, via a git-managed config file,
- manages their runtime lifecycle (spawn, stop, health-check, auto-restart),
- fronts each backend through a reverse proxy that Claude Code/Desktop
  connects to per-server (one manually-added config entry per backend —
  never auto-edited by this tool),
- publishes a live, machine-readable catalog of every tool available across
  all registered backends.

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
  - `remote` (Streamable HTTP backend the proxy calls into): secret is
    resolved to a **header** injected by the proxy on each request.

### 3.4 Reverse proxy

**Decision: reverse proxy, not an MCP aggregator.** Each registered backend
stays a distinct MCP connection from Claude's point of view — Claude sees
per-server health and capabilities natively, and one backend going down
doesn't require synthesizing a partial-failure state for the others. The
cost is one Claude config entry per backend instead of one for the whole
registry; at v1 scale (under 10 servers) that's a small, one-time cost the
author confirmed is acceptable.

**Routing scheme (default: path-based, single port).** Each backend is
exposed at `http://localhost:<proxy-port>/servers/<name>`. This was left
open in the original Q&A; path-based is the default here because
port-per-server means the port a given server lives on can shift as
backends are added/removed, which is a moving target in Claude's config.
Port-per-server remains an option if path-based framing turns out to be a
problem for a given transport.

The proxy has two responsibilities that are easy to conflate — **data
plane** (forwarding actual tool calls) and **control plane** (introspecting
backends to build the tools catalog, §3.6). They have different protocol
requirements per transport:

- **`streamable-http` backends:** data plane is largely pass-through. The
  control plane opens a *second*, independent MCP client session per
  backend purely for introspection (`tools/list`, subscribing to
  `notifications/tools/list_changed`) — cheap, since HTTP allows multiple
  concurrent sessions.
- **`stdio` backends:** there is only one stdin/stdout pair per process, so
  a second control-plane connection isn't possible — the proxy cannot open
  an independent session without a second process. Instead, the proxy
  captures the tool list once at backend startup (during the `initialize`
  handshake it already performs to bridge stdio↔HTTP for Claude's own
  traffic) and updates it only if a `notifications/tools/list_changed`
  arrives on that same connection while forwarding Claude's traffic. This
  means stdio backends' catalog entries can lag a live backend-side tool
  change until Claude happens to reconnect or the change notification
  arrives — that's a stdio protocol limitation, not a proxy design gap.

This means the proxy is not purely a dumb byte-shuttle: for `stdio` it needs
enough JSON-RPC awareness to read the `initialize` response and watch for
one specific notification type, even though it never originates MCP server
or client semantics itself the way an aggregator would.

### 3.6 Tools catalog (published JSON)

Machine-readable document listing every tool available across all
registered, healthy-or-unhealthy backends — for other tooling to consume,
not primarily a human-facing doc.

- **Published:** served over HTTP by the proxy process, e.g.
  `GET /tools.json`. Reflects live state; requires the proxy to be running.
- **Refresh:** live — updated whenever a backend is added/removed, changes
  health state, or emits `notifications/tools/list_changed` (subject to the
  stdio limitation in §3.4).
- **Contract:**
  - `schemaVersion` field, so consumers can detect breaking shape changes.
  - A backend that is down does **not** have its tools removed from the
    document — a machine consumer must be able to tell "temporarily
    unhealthy" apart from "deregistered." Down backends keep their last-known
    tool list with `status: "unhealthy"` on the backend entry; deregistered
    backends (removed from the manifest) are dropped entirely on next
    refresh.

Illustrative shape:

```json
{
  "schemaVersion": 1,
  "generatedAt": "2026-08-03T12:00:00Z",
  "servers": [
    {
      "name": "github",
      "status": "healthy",
      "tools": [
        { "name": "create_issue", "description": "..." }
      ]
    },
    {
      "name": "internal-crm",
      "status": "unhealthy",
      "tools": [
        { "name": "lookup_account", "description": "..." }
      ]
    }
  ]
}
```

### 3.5 CLI

Minimum verbs for v1:

- `amr status` — list registered servers, lifecycle state, health.
- `amr up` / `amr down [server]` — start/stop all or one.
- `amr restart <server>`
- `amr logs <server>` — tail process/container output.
- `amr validate` — lint the manifest (schema, unresolved secret refs, etc.)

## 4. Transports supported (backends)

- `stdio` (bridged to HTTP by the proxy; see §3.4 for the control-plane
  caveat on this transport)
- `streamable-http` (current MCP HTTP transport spec, largely pass-through)

Legacy SSE transport is out of scope for v1 (not selected).

## 5. Language / implementation

**Open decision (recommended: TypeScript/Node).**

The reverse proxy still needs partial MCP client semantics — reading the
`initialize` handshake and watching for `notifications/tools/list_changed`
on `stdio` backends, and running independent introspection sessions against
`streamable-http` backends for §3.6 — even though it no longer needs to
implement the MCP *server* role Claude sees (Claude talks to each backend's
native protocol through the proxy, not to a synthesized one). The official
MCP SDK's client-side maturity is still strongest in TypeScript, which is
the basis for the recommendation; this is a lighter argument than the one
that motivated the original aggregator-era recommendation, so it's still
open for the author to override, e.g. in favor of Go for single-binary CLI
distribution if the proxy's MCP-client needs turn out to be thin enough in
practice.

## 6. Explicit non-goals (v1)

- No shared/hosted registry, no multi-user auth.
- No auto-editing of Claude Code/Desktop config files.
- No MCP aggregator that presents all backends as a single synthesized
  MCP server to Claude.
- No SSE transport support.
- No secrets backends other than 1Password.

## 7. Open decisions summary

| Area | Recommendation | Needs confirmation |
|---|---|---|
| Implementation language | TypeScript/Node | Yes |
| Port-per-server vs. path-based routing | Path-based (`/servers/<name>`) | No — default, revisit only if it proves unworkable |
