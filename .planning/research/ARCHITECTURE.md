# Architecture Research

**Domain:** Native T3 Code Environment adapter for a request-scoped Cloudflare Worker
**Researched:** 2026-11-09
**Confidence:** MEDIUM

This recommendation uses the official `pingdotgg/t3code` source at commit
[`c6ca605`](https://github.com/pingdotgg/t3code/tree/c6ca6056309904f89b90b6055d797973be0a0939),
plus the current iso-agents source and Cloudflare's public WebSocket documentation. The
T3 contract is evolving; the exact client handshake and minimum RPC set must be verified
against the T3 Code version used for the demo. No proposed endpoint or integration has
been exercised against T3 in this research.

## Standard Architecture

### System Overview

Keep the Worker's agent loop as the execution engine. Put the native Environment protocol
at a separate host-side adapter boundary:

```text
┌──────────────────── T3 Code client ────────────────────────┐
│  Add/connect Environment · provider settings · RPC client   │
└───────────────┬───────────────────────────────┬─────────────┘
                │ HTTP discovery/auth           │ WebSocket RPC
                └───────────────┬───────────────┘
                                ▼
┌──────────── host-side T3 Environment sidecar ───────────────┐
│ descriptor + stable ID · scoped auth · /ws RPC adapter      │
│ provider config/secrets · optional persistent workspace     │
└──────────────────────────────┬─────────────────────────────┘
                               │ authenticated loopback HTTP
                               ▼
┌──────────── Cloudflare workerd Worker (unchanged boundary) ──┐
│ /agent/run · /agent/shell · /typecheck                      │
│ per-request VFS · Typechecker · QuickJS-WASM · LlmProvider   │
└──────────────────────────────────────────────────────────────┘
```

The sidecar is a **host process, not code running inside the Worker**. It owns protocol
compatibility, persistent Environment identity, sessions, provider configuration, and
any data that must outlive one HTTP request. The Worker remains no-Node workerd code and
owns only the bounded generate/check/execute work it already performs. This boundary
avoids broad changes to `src/index.ts` and prevents the T3 protocol from weakening the
existing guest-execution constraints.

### Native discovery, descriptor, and transport contract

T3 connects to an Environment's HTTP base URL, then derives a WebSocket base URL from the
same origin. The current official source defines these relevant operations:

| Purpose | Contract and implication |
|---|---|
| Discover identity | Public `GET /.well-known/t3/environment`; the client deliberately sends no credential for this probe. Return the `ExecutionEnvironmentDescriptor`: stable `environmentId`, non-empty `label`, `platform`, `serverVersion`, optional `orchestrationProtocolVersion`, and explicit `capabilities`. See [`descriptor.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/client-runtime/src/environment/descriptor.ts) and [`environment.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/environment.ts). |
| Discover/authenticate session | `GET /api/auth/session` returns `AuthSessionState`, including the server's `ServerAuthDescriptor` (`policy`, bootstrap/session methods, cookie name) and the caller's auth/scopes. These are separate from the public Environment descriptor. |
| Establish a session | The contract includes `POST /oauth/token` with a form-encoded token-exchange grant: a one-time Environment bootstrap credential is exchanged for a scoped bearer or DPoP access token. Browser-cookie sessions are another supported mode. Auth models/scopes are in [`auth.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/auth.ts); the trust-boundary discussion is in [`environment-auth.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/internals/environment-auth.md). |
| Authenticate HTTP | Bearer requests use `Authorization: Bearer …`; DPoP requests use a proof-bound authorization token plus a `dpop` proof header. Enforce scopes on the server, not just in the UI. Do not treat T3 Connect/relay credentials as Environment login credentials. |
| Authenticate WebSocket | Mint a short-lived, route-specific ticket over authenticated HTTP at `POST /api/auth/websocket-ticket/rpc`. Upgrade `GET /ws` with `orchestrationProtocol=2` and `wsTicket=…`; browser sessions may use their cookie. DPoP-bound tickets require a fresh proof on the upgrade (`dpop` query parameter/header), because a WebSocket client cannot set ordinary request headers. Do not put long-lived bearer tokens in a socket URL. The contract is in [`environmentHttp.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/environmentHttp.ts), and server enforcement is in [`ws.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/ws.ts). |
| Exchange RPC | `/ws` is not a JSON REST endpoint: T3 uses the `WsRpcGroup` Effect RPC protocol with JSON serialization. The official client creates its socket from the derived base URL and immediately starts the server-config subscription and probe. See [`rpc/session.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/client-runtime/src/rpc/session.ts) and [`rpc/protocol.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/client-runtime/src/rpc/protocol.ts). An incompatible orchestration protocol is rejected by the server with HTTP 426. |

These are official source contracts, not endpoints verified against this project. The
iso-agents router currently exposes `/agent/run`, `/agent/shell`, and `/typecheck`, not
the T3 descriptor/auth/RPC routes. Its success/error envelope and per-request shell
session are not interchangeable with T3's Environment API.

### Component Responsibilities

| Component | Responsibility | Typical implementation |
|---|---|---|
| T3 Environment sidecar | Serve the descriptor/auth HTTP surface and the versioned RPC WebSocket; validate input and scopes; translate supported T3 operations to Worker calls. | Small Node host process with an HTTP server and a maintained WebSocket server/upgrade library; use published T3 contracts as references, not copied server code. |
| Sidecar state store | Persist a stable Environment ID, instance label, auth/session state, selected providers, and (only if needed) workspace snapshots. | Separate directory/database per Environment; host-side filesystem/SQLite is permissible here, never imported into Worker source. |
| Worker bridge client | Call the matching local Worker and apply internal authentication/timeouts; map Worker response data back to T3 RPC results. | Fetch-based HTTP client. |
| Worker runtime | Keep type-checking, transpilation, and guest execution in workerd; construct the selected provider for the run. | Existing `src/agent`, `src/typecheck`, `src/sandbox`, `/agent/run`, and `/agent/shell` seams. |
| Provider integration | Convert a T3-facing provider selection/configuration into one supported Worker `LlmProvider` configuration without exposing credentials to the browser or transcript. | Sidecar provider registry plus an explicit Worker per-request provider-selection seam. |

### Integration Options

| Option | Benefits | Costs / risks | Assessment |
|---|---|---|---|
| Implement T3 HTTP/auth/RPC directly in `src/` | One runtime; Workers has a WebSocket server API, so no Node compatibility is inherently required for the transport. | Must implement and test the versioned RPC surface, auth/session state, stable identity, provider configuration, and any cross-request state within workerd's model. Current Worker has none of the T3 routes or persistence. | Technically plausible, but not the safest first integration. Revisit only after a live workerd WebSocket spike and a clear minimal contract set. |
| **Host-side protocol sidecar + existing Worker (recommended)** | Keeps Node/persistence/auth out of workerd, isolates T3 protocol churn, and delegates actual agent execution to existing Worker routes. Supports independent IDs/state for two local instances. | Two processes per Environment and a custom, contract-tested RPC adapter; provider UI still needs a T3-side driver/extension. | Best fit for v12's local demo and the existing runtime boundary. |
| Run/port the full upstream native server | Broad out-of-box T3 behavior. | Official server owns host-oriented environment, database, provider, and filesystem services; it is not a Worker library and would replace rather than adapt the current prototype. | Avoid for this milestone. Use public schemas/protocol references only; do not copy upstream implementation. |

## Recommended Project Structure

```text
src/                         # workerd-only runtime; no Node modules
├── agent/                   # loop and LlmProvider implementations
├── shell/                   # stateless, request-scoped VFS operations
└── index.ts                 # existing Worker HTTP routes
sidecar/
└── src/
    ├── environment/         # descriptor, auth, HTTP routes, RPC/WebSocket adapter
    ├── bridge/              # authenticated Worker HTTP client and response mapping
    ├── providers/           # T3 provider config -> supported LlmProvider config
    └── storage/             # durable IDs, auth/provider config, optional workspace snapshots
scripts/
└── test-t3-environment-live.mjs  # contract test against local T3 client + two instances
```

### Structure Rationale

- **`src/` stays workerd-only:** `wrangler.jsonc` explicitly disables both Node compatibility
  flags. Do not enable them to make a host-side adapter fit in the Worker.
- **`sidecar/` is a real process boundary:** it can use host persistence and a WebSocket
  implementation without pulling those APIs or dependencies into the Worker bundle.
- **`bridge/` is narrow:** only map operations confirmed by the current T3 contracts; do not
  expose the Worker HTTP API as if it were the native Environment protocol.
- **`storage/` is per instance:** the two demos must not share identity, provider secrets,
  auth sessions, or workspace state.

## Architectural Patterns

### Pattern 1: Sidecar as a protocol adapter, Worker as the execution engine

**What:** T3 speaks its Environment HTTP/auth and WebSocket RPC contract to the sidecar;
the sidecar makes authenticated HTTP calls to `/agent/run` or `/agent/shell`. The Worker
does not know about T3's RPC wire format.

**When to use:** The product needs to be discoverable as a native Environment while
retaining the existing workerd runtime and its `no_nodejs_compat` guardrail.

**Trade-offs:** Preserves the runtime boundary and enables host-side persistence, but adds
a second process and requires an explicit translation layer plus contract tests. WebSocket
transport itself is not a reason to require Node: Cloudflare's [WebSocket documentation](https://developers.cloudflare.com/workers/runtime-apis/websockets/)
describes `WebSocketPair` and a `101` response in Workers. That transport feasibility is
not yet validated in this project's local workerd harness. Prefer the sidecar for identity,
auth, and state separation; treat an in-Worker adapter as a later alternative if tests show
the sidecar is unnecessary.

### Pattern 2: Stable Environment identity outside the isolate

**What:** Give each sidecar its own persisted Environment ID and label. The descriptor
reports that ID on every probe. Do not use the Worker `/healthz` `instanceId` as the
Environment ID: it is generated per isolate boot and is diagnostic, not a durable
cross-restart identity. T3's native host persists its ID in its state directory; see
[`ServerEnvironment.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/environment/ServerEnvironment.ts).

**When to use:** Always; T3 uses Environment identity to distinguish and validate saved
connections.

**Trade-offs:** Sidecar persistence adds setup, but makes restarts stable and two concurrent
instances distinguishable. Use descriptor platform values that are truthful for the
execution backend; if Worker OS/architecture is not known, report the contract's
`unknown`/`other` values rather than the sidecar host's platform.

### Pattern 3: Capability-gated vertical slice

**What:** Return only capability flags that the adapter actually implements. Start with
discovery, auth, initial RPC config/probe, and one narrowly scoped agent action. Add project,
filesystem, terminal, or other capabilities only after implementing their contracts.

**When to use:** The Worker intentionally supports a small code-generation/typecheck/run
loop rather than a full host environment.

**Trade-offs:** T3 UI features remain unavailable until supported, but false capability
claims are avoided. T3's RPC group is much broader than this Worker; implementing or
advertising the entire upstream server surface is neither an MVP nor a safe assumption.

### Pattern 4: Provider configuration is an explicit adapter

**What:** Store provider instances in the sidecar, map each supported instance to a
per-request Worker `LlmProvider` configuration, and return redacted settings. The current
Worker supports a deterministic mock and an OpenAI-compatible provider selected from
environment bindings; it does not yet accept user-managed provider instances in
`/agent/run`.

T3's `ProviderInstanceConfig` has a driver, display name, config, and environment values;
provider mutations can travel through `server.updateSettings`. Provider mutations require
`providers:manage` (and settings edits require the relevant settings scope). However,
T3's stock add-provider dialog enumerates the client-side `providerClients.definitions`.
An arbitrary driver string in server config does **not** make a new provider selectable
in that UI. See [`providerInstance.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/providerInstance.ts),
[`rpc.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/rpc.ts),
[`RpcAuthorization.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/auth/RpcAuthorization.ts),
and [`AddProviderInstanceDialog.tsx`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/web/src/components/settings/AddProviderInstanceDialog.tsx).

**Recommendation:** For the requested T3-facing “add provider” path, add a small
first-party T3 client driver/extension for this Worker (initially mock plus
OpenAI-compatible endpoint/model/key fields), and implement its matching sidecar mutation
and Worker adapter. Store secrets as references/redacted values in sidecar state; resolve
them only for a run. Send any resolved config only over an authenticated local sidecar-to-
Worker request, keep it out of run transcripts/logs, and construct the provider per request.
Adding another provider later means adding and testing a real `LlmProvider` adapter; do not
silently treat every T3 provider driver as OpenAI-compatible.

## Data Flow

### Connection and request flow

```text
T3 client
  ├─ GET /.well-known/t3/environment ──> sidecar returns stable descriptor (public)
  ├─ GET /api/auth/session; exchange scoped bootstrap credential for session
  ├─ POST /api/auth/websocket-ticket/rpc ──> short-lived socket ticket
  └─ WS /ws?orchestrationProtocol=2&wsTicket=… ──> scoped T3 RPC
         │
         ├─ initial config/probe RPCs ──> sidecar validates version/capabilities
         ├─ supported agent operation ──> sidecar calls authenticated Worker
         │                                 POST /agent/run
         └─ selected provider ID ───────> sidecar resolves config for this run
                                           │
                                           └─ Worker builds LlmProvider, runs loop,
                                              type-checks and executes in QuickJS-WASM
```

The exact RPC operation and payload mapping for a chat/agent turn must be taken from the
T3 contract version under test, not invented from the Worker REST API. The official client
unconditionally opens a config subscription and probes the server when creating an RPC
session, so those startup interactions are an early compatibility gate.

### State Management

- Persist `environmentId`, label, auth material, and provider config in the sidecar's
  instance-specific storage. Do not derive identity from Worker isolate state.
- Keep each Worker request's VFS request-scoped. If a T3 feature needs files across
  separate calls, the sidecar must own that workspace state and seed each `/agent/shell`
  call with the current snapshot; do not imply the Worker's `Map` survives requests.
- Use a separate sidecar data directory and Worker endpoint/configuration for each
  instance. For a local two-instance demo, run two independent Worker dev processes and
  two sidecars, each with a different stable Environment ID, label, provider store, and
  pairing/session state. Verify both are simultaneously listed and route a request to the
  intended one.
- Keep the Worker endpoint private to the local sidecar and add a per-instance bridge
  credential before sending user-selected provider settings. The current Worker routes
  are not an authentication boundary. Never return credentials through descriptor,
  provider snapshots, errors, or run transcripts.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| Local prototype / two instances | Two sidecar processes and two local Worker processes; separate state directories and bridge credentials. No Durable Object is needed for this demonstration. |
| Multiple concurrent local sessions | Add explicit per-Environment state isolation, bounded queues/timeouts, and tests for overlapping RPC and `/agent/run` calls. Keep provider construction per run. |
| Remote or multi-user deployment | Revisit the local sidecar trust model, secret storage, durable session/revocation state, tenant isolation, Worker authorization, and Cloudflare persistence. This is outside the current local-only milestone; do not expose the demo bridge publicly as-is. |

### Scaling Priorities

1. **First bottleneck:** native protocol and state semantics, not raw Worker execution
   throughput. Prove the versioned RPC startup and the one desired workflow before
   broadening the protocol.
2. **Second bottleneck:** workspace/provider state lifetime. Add persistence only in the
   sidecar and preserve the Worker request/VFS bounds.

## Anti-Patterns

### Anti-Pattern 1: Treat the Worker's REST API as the T3 Environment protocol

**What people do:** Point T3 at `/agent/run` or return an improvised descriptor and assume
the existing JSON routes are sufficient.

**Why it's wrong:** T3 discovers `/.well-known/t3/environment`, expects a separate auth
contract, and opens an Effect RPC WebSocket at `/ws`.

**Do this instead:** Implement a sidecar adapter against the official versioned contracts
and verify it with the actual T3 client. Do not claim compatibility from a successful
`curl` to a Worker route.

### Anti-Pattern 2: Reuse isolate IDs or request VFS as durable Environment state

**What people do:** Use `/healthz.instanceId` as the T3 ID, or assume a `/agent/shell`
session persists after its response.

**Why it's wrong:** Isolate identity may change on restart; shell state is seeded and
discarded per request.

**Do this instead:** Persist identity and any cross-call workspace snapshots in separate
sidecar storage.

### Anti-Pattern 3: Enable Node compatibility or claim all T3 capabilities

**What people do:** Pull Node-oriented native server code into `src/`, or advertise
filesystem/terminal/provider capabilities that the Worker cannot safely implement.

**Why it's wrong:** It contradicts the Worker runtime constraints and the native server
contract's host-bound behaviors.

**Do this instead:** Keep host functions and persistence outside workerd; expose a tested,
minimal capability set.

### Anti-Pattern 4: Assume stock T3 “Add provider” means arbitrary API providers

**What people do:** Persist a new driver name and expect T3's provider settings UI to
render a form for it.

**Why it's wrong:** The current dialog obtains options from the T3 client's bundled
provider definition list; the Worker's `mock`/OpenAI-compatible LLM seam is not itself a
registered T3 provider driver.

**Do this instead:** Add a matching T3 client driver/extension (or explicitly use a
separate sidecar settings UI) and map only supported configuration shapes to Worker
adapters.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| T3 Code client | HTTP descriptor/auth plus `/ws` RPC to the sidecar | Protocol version 2 and its schemas are source-verified; this project has not yet been connected to it. |
| Local workerd Worker | Sidecar-to-Worker HTTP for `/agent/run`, `/agent/shell`, and optionally `/typecheck` | Add an internal bridge credential; current Worker endpoints are unauthenticated. |
| LLM APIs | Worker's `LlmProvider` uses outbound `fetch` | Begin with current mock and OpenAI-compatible adapters; add dynamic per-request provider configuration before claiming user-managed providers. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| T3 client ↔ sidecar | HTTP + Effect JSON RPC over WebSocket | Sidecar implements only the tested protocol subset and declares matching capabilities. |
| Sidecar ↔ Worker | Authenticated loopback HTTP/JSON | No Node imports, shared mutable VFS, or host filesystem access inside Worker. |
| Provider UI ↔ sidecar state | T3 provider settings mutation plus matching client driver | Needs a T3 client-side driver or extension; provider credentials must be redacted and scope-checked. |
| Sidecar ↔ workspace snapshot | Sidecar-owned persistence | Needed only if exposing cross-request project/file semantics; not supplied by the Worker's per-request VFS. |

## Recommended Build Order

1. **Protocol conformance spike:** Pin the T3 client/source version; record the actual
   descriptor, auth, socket URL/query, and startup RPC sequence using a local test server.
   Verify the official client rejects a wrong environment ID and a protocol mismatch.
2. **Two stable descriptors:** Build the sidecar route and persistent ID store. Return
   truthful labels/platform/version and only minimal capabilities. Start two sidecars with
   separate state and demonstrate distinct IDs through the T3 connection UI.
3. **Scoped local authentication:** Implement a supported local pairing/bootstrap path,
   session exchange, revocation/expiry behavior, and short-lived `rpc` WebSocket tickets.
   Test unauthorized HTTP, missing/expired ticket, and scope-denied RPC cases. Avoid
   `unsafe-no-auth` and do not log credentials.
4. **RPC startup plus one vertical action:** Implement the exact config-subscription and
   probe methods required by the pinned client, then one agent operation mapped to
   `/agent/run`. Test RPC serialization, disconnects, deadlines, Worker errors, and both
   Environment IDs against the actual T3 client.
5. **Provider management:** Add the T3 client driver/extension for the supported
   OpenAI-compatible and mock configurations; persist provider-instance mutation in the
   sidecar, scope-check it, add the authenticated per-run Worker provider-selection path,
   and prove distinct instances can select distinct providers without leaking secrets.
6. **Optional workspace semantics:** Only if a T3 feature requires cross-call files, add
   sidecar snapshots and seed them into each bounded `/agent/shell` request. Do not expand
   Worker state to pretend it is a persistent filesystem.

## Sources

- T3 Code [`packages/contracts/src/environment.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/environment.ts), [`environmentHttp.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/environmentHttp.ts), [`auth.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/auth.ts) — official descriptors and HTTP/auth schemas. **MEDIUM:** official source at a pinned current commit; compatibility not tested here.
- T3 Code [`apps/server/src/ws.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/ws.ts), [`apps/server/src/auth/EnvironmentAuth.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/auth/EnvironmentAuth.ts), and [`docs/internals/environment-auth.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/internals/environment-auth.md) — server route, ticket, session, and security model. **MEDIUM:** official source; adapter still requires client verification.
- T3 Code [`packages/client-runtime/src/rpc/session.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/client-runtime/src/rpc/session.ts), [`packages/client-runtime/src/rpc/protocol.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/client-runtime/src/rpc/protocol.ts), and [`apps/server/src/environment/ServerEnvironment.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/environment/ServerEnvironment.ts) — client startup, RPC transport, and stable host-side identity. **MEDIUM.**
- T3 Code [`providerInstance.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/providerInstance.ts), [`rpc.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/rpc.ts), [`RpcAuthorization.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/auth/RpcAuthorization.ts), and [`AddProviderInstanceDialog.tsx`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/web/src/components/settings/AddProviderInstanceDialog.tsx) — provider configuration and UI driver registration boundary. **MEDIUM.**
- Cloudflare [Workers WebSockets](https://developers.cloudflare.com/workers/runtime-apis/websockets/) and [WebSocket server example](https://developers.cloudflare.com/workers/examples/websockets/) — `WebSocketPair`/upgrade transport. **LOW by provider classification;** treat in-Worker transport and local workerd behavior as a required live spike, not a proven integration.
- Local project [`src/index.ts`](../../src/index.ts), [`src/agent/provider.ts`](../../src/agent/provider.ts), [`src/shell/shell.ts`](../../src/shell/shell.ts), and [`wrangler.jsonc`](../../wrangler.jsonc) — current REST routes, provider seam, per-request VFS, and explicit Node-compatibility opt-out.

---
*Architecture research for: T3 Environment integration (milestone v12)*
*Researched: 2026-11-09*
