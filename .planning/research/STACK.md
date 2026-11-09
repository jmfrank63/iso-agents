# Stack Research

**Domain:** Native T3 Code Environment adapter hosted by Cloudflare workerd
**Researched:** 2026-11-09
**Confidence:** LOW — official primary files and release metadata were inspected, but the fetch-provider confidence seam assigns LOW and no T3 client has yet been run against this Worker. Treat compatibility as unproven until an integration spike validates it.

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| T3 Code Environment contract | T3 Code `v0.1.7`; orchestration protocol `2` | Native client discovery, environment identity, auth, project/thread operations and transport | Latest official release observed on 2026-11-09. Both the release tag and current `main` declare protocol 2. Implement the actual environment contract, not a forwarder for `/agent/run` or an MCP-only endpoint. |
| Cloudflare Worker / workerd | Existing repo: Wrangler `4.149.0`, workerd `1.20261006.1` (allowScripts pin) | HTTP and WebSocket entry point | Reuse the current `src/index.ts` Module Worker and built-in Fetch/WebSocket APIs. `wrangler dev` runs locally in workerd without a Cloudflare account or remote bindings, preserving the local demo. |
| Durable Objects with SQLite-backed storage | Cloudflare runtime API; no npm runtime dependency | Environment identity, persistent state and connection coordination | Use one named object per logical environment to hold separate environment state and persist project/VFS data without Node filesystem APIs. Local Wrangler simulates the binding. Do not promise that each object maps to a physically dedicated V8 isolate. |
| TypeScript | Existing exact pin `6.0.3` | Worker and adapter implementation | Keep the pure-JS TypeScript line and existing in-memory compiler host. It respects current no-Node constraints; avoid changing the compiler foundation during integration. |
| Existing `LlmProvider` interface | In-repo API; no package | LLM provider extension seam | Add providers behind `src/agent/provider.ts` / `createLlmProvider`, retaining the mock as the keyless default and the existing Fetch-based OpenAI-compatible provider. |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `@cloudflare/workers-types` | Existing `5.20261010.1` | Worker, binding and WebSocket types | Continue using for Worker and Durable Object contracts. |
| `wrangler` | Existing `4.149.0` | Local workerd execution, binding simulation and tests | Continue with `npm run dev` / `wrangler dev`; local protocol integration must not need `--remote`, a Cloudflare account or remote bindings. |
| `@t3tools/contracts` | T3 source manifest: `0.1.7`, **private** | Upstream Effect-based schemas and HTTP API declarations | **Do not add.** It is private, its exports omit `environment` and `environmentHttp`, and importing it would couple this Worker to T3's monorepo and Effect. Use a small local boundary contract with versioned conformance fixtures and explicit capability declarations. |
| Provider SDKs | None recommended | Vendor-specific model calls | Continue using Web `fetch` unless a provider cannot fit `LlmProvider`. Avoid Node-only SDKs and host-side evaluation. |

## Explicit Choices

1. **Target protocol v2 and pin the conformance source.** Official v0.1.7 `contracts/environment.ts` defines protocol version `2`, header `x-t3-orchestration-protocol: 2`, query parameter `orchestrationProtocol`, and descriptor `/.well-known/t3/environment`. Pin tests to v0.1.7 and track upstream changes; advertise only capabilities actually implemented.
2. **Implement an Environment server, not an MCP substitute.** T3's remote architecture assigns providers, execution, files and durable state to the environment, reached over HTTP and WebSocket. MCP is a separate audience/transport; T3 auth documentation says MCP-issued sessions are restricted to `/mcp`. A standalone MCP server or current `/agent/run` route is not native Environment compatibility.
3. **Keep the integration workerd-native.** Use Worker `fetch`, `WebSocketPair`, `crypto`, `AbortSignal` and existing JSON/type helpers. Keep user code execution on the current QuickJS-WASM sandbox. No `node:*`, Node filesystem, `eval`, `new Function`, or `nodejs_compat`.
4. **Use two named environment actors for the acceptance demo.** Route two configured environment IDs to distinct Durable Object IDs; each owns its descriptor identity and state. Persist project/VFS data required by advertised T3 operations in object storage, not a module-global map or a stateless per-request VFS. `/agent/shell` can remain a separate stateless API.
5. **Keep local pairing separate from T3 Connect and Cloudflare accounts.** Direct environment pairing/session auth belongs to the environment. T3 Connect is an optional route/relay; cloud identity is a separate trust boundary. Run the demonstration against local workerd and direct local pairing. Do not imply T3 Connect or a Cloudflare account is required.
6. **Add model providers through the existing provider factory.** Give each provider explicit config, identity, timeout/error handling and tests; keep mock as the default. Do not model each LLM provider as an MCP server.

## Protocol and Boundary Notes

Official `packages/contracts/src/environmentHttp.ts` groups HTTP operations into metadata, auth, MCP OAuth, orchestration, projects, pull requests, voice, connect and webhooks. Orchestration snapshot/history requests carry authorization and the protocol-version header. The official remote architecture specifies HTTP plus WebSocket. Thus native support needs authenticated discovery/pairing, client-required project/thread operations, and a compatible live transport; the current JSON envelope and shell op names are not wire-compatible by themselves.

Keep the first slice deliberately narrow: determine actual client calls from a target T3 client, implement only the needed endpoint/socket operations, set unsupported optional capability flags false/absent, and match upstream status/error shapes for supported operations. Do not return a fabricated descriptor or “connected” state in place of real auth, identity, or thread state. No exact socket path or wire framing is inferred here; validate it against the tagged T3 implementation before coding.

**Environment server versus MCP server:** an Environment is the T3 project/execution/state boundary. MCP is a tool protocol surface for an outside agent/client; the auth docs explicitly separate MCP clients from ordinary environment sessions. Implementing `/mcp` alone does not satisfy native Environment discovery or connection. Adding an LLM provider behind `LlmProvider` also does not require adding an MCP server.

## Installation

No new npm dependency is recommended for the native adapter.

```bash
# Existing local workerd demo and checks
npm run dev
npm run check
npm run test:live
```

Add a Durable Object binding and local migration/configuration only if the two-environment design requires persistence and coordination. Keep Wrangler's local simulation as the default; deployment is a separate decision and may require a Cloudflare account.

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Narrow local v2 adapter using Web APIs and local contract fixtures | Import `@t3tools/contracts` / Effect | Only if T3 publishes a supported environment-contract package with stable exports and workerd-compatible dependencies. Current source marks it private and does not export the environment modules. |
| Durable Object per logical environment with local storage simulation | Module-level in-memory environment state | For disposable tests only. Isolate restarts erase it; T3 documents environment identity as stable across restarts and assigns durable state to the environment. |
| T3 Environment HTTP + WebSocket compatibility | Expose only `/agent/run`, `/agent/shell`, or MCP | Appropriate for a custom harness/tool consumer, not native T3 Environment connection. |
| Current workerd Worker runtime | Run upstream T3 server unchanged | Use when running T3's intended host stack. Upstream root declares Node `26.12.1`, is a private monorepo and owns host-side server/filesystem/provider concerns; it is not a workerd Worker bundle. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `@t3tools/contracts` as a published dependency | Upstream `packages/contracts/package.json` is private, version `0.1.7`, Effect-backed and exports no `./environment` or `./environmentHttp` subpath. | A small local adapter/fixture layer pinned to the upstream protocol version, with source links and drift checks. |
| T3 Connect credentials as environment auth | Official auth docs place relay/cloud credentials in a separate trust boundary; they are not environment login. | Environment pairing, session validation and permission checks for supported routes. |
| Fabricated unauthenticated “connected” response | It does not satisfy identity, auth, project/thread or WebSocket contracts and overstates acceptance. | Return only real supported descriptors and operations; fail clearly for unsupported features. |
| Node compatibility, filesystem APIs, host `eval` or `new Function` | Conflicts with deliberate `no_nodejs_compat` / no-host-eval constraints and execution isolation. | Durable Object storage, Web APIs and QuickJS-WASM. |
| Broad T3 Connect, MCP OAuth, voice, PR, hooks and relay features in the first slice | These are separate contract groups and enlarge security scope without proving the requested local native connection. | Gate features off unless required and implemented; research separately when needed. |

## Version Compatibility

| Package / contract | Compatible With | Notes |
|--------------------|-----------------|-------|
| T3 Code `v0.1.7` | Environment orchestration protocol `2` | Release dated 2026-11-04. Current upstream `main` observed 2026-11-09 at `c6ca6056309904f89b90b6055d797973be0a0939` also declares v2; this does not prove all `main` endpoints are in the release. |
| `wrangler@4.149.0` (repo pin) | `workerd@1.20261006.1` (repo allowScripts pin) | Existing local Worker runtime. Recheck compatibility when adding Durable Object bindings/migrations. |
| `typescript@6.0.3` (repo pin) | Current pure-JS in-workerd typechecker | Keep exact pin and no-Node mode; T3's upstream Node engine is not a Worker dependency. |
| `@t3tools/contracts@0.1.7` | Not a supported direct dependency | Private; Effect dependency is catalog-managed upstream; environment modules are not public package exports. |

## Risks and Validation Gates

- **Protocol breadth and drift:** protocol v2 has many optional capability flags and route groups. Validate actual client behavior against a pinned release; advertise only implemented capabilities and revisit the contract on upstream changes.
- **Auth is not optional:** the current Worker has no T3 environment pairing/session auth. Add scoped credentials, expiry/revocation and authorization before exposing project, thread or execution operations. Do not reuse arbitrary API keys as bearer tokens.
- **Durable state differs from the current VFS:** `src/shell/shell.ts` creates a fresh `Map` per request. T3's environment model expects files and state to belong to a durable environment. Test restart behavior and ensure two logical IDs cannot see each other's storage.
- **WebSocket lifecycle and T3 wire details:** Cloudflare supports Worker WebSockets, but that does not implement T3 RPC framing, auth tickets, reconnection or event ordering. Validate these against tagged T3 server/client source.
- **Provider secrets/configuration:** current providers are selected by Worker env vars, not per-environment persisted settings. Provider additions must define secret handling and isolation; never expose keys in descriptors or client responses.
- **Local versus deployed guarantees:** `wrangler dev` simulates bindings locally without requiring an account; deployed Durable Objects and external reachability are a separate path. Test local simulation separately from deployment.

## Sources

- [T3 Code v0.1.7 release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.7) — latest official release observed 2026-11-09; published 2026-11-04.
- [T3 v0.1.7 `packages/contracts/src/environment.ts`](https://github.com/pingdotgg/t3code/blob/v0.1.7/packages/contracts/src/environment.ts) — protocol version/header, descriptor and capabilities.
- [T3 v0.1.7 `packages/contracts/src/environmentHttp.ts`](https://github.com/pingdotgg/t3code/blob/v0.1.7/packages/contracts/src/environmentHttp.ts) — HTTP endpoint groups, version header and error schemas.
- [T3 v0.1.7 `packages/contracts/package.json`](https://github.com/pingdotgg/t3code/blob/v0.1.7/packages/contracts/package.json) — private package/version/dependencies/exports.
- [T3 remote architecture](https://github.com/pingdotgg/t3code/blob/main/docs/internals/remote.md) — environment ownership, HTTP/WebSocket, identity and routes.
- [T3 environment authentication](https://github.com/pingdotgg/t3code/blob/main/docs/internals/environment-auth.md) — pairing/session boundary and separate MCP audience.
- [T3 remote access](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md) — direct pairing and optional T3 Connect.
- [Cloudflare Workers local development](https://developers.cloudflare.com/workers/local-development/) — Wrangler/workerd local execution and simulated bindings.
- [Cloudflare Workers WebSockets](https://developers.cloudflare.com/workers/runtime-apis/websockets/) — Worker WebSocketPair primitives.
- [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/) — named stateful objects, durable storage and WebSocket use.
- Repository evidence: `package.json`, `wrangler.jsonc`, `src/index.ts`, `src/shell/shell.ts`, `src/agent/provider.ts`.

---
*Stack research for: native T3 Code Environment integration in iso-agents*
*Researched: 2026-11-09*
