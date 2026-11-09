# Feature Research

**Domain:** Native T3 Code environment for a Cloudflare workerd agent  
**Researched:** 2026-11-09  
**Confidence:** MEDIUM — findings checked against official T3 Code docs/source at commit `c6ca6056309904f89b90b6055d797973be0a0939` and current project files; the full environment RPC contract is broad and must be pinned and live-tested during implementation.

## Feature Landscape

### Current Boundary

This repository is currently a local-only, stateless HTTP Worker: `/agent/run` invokes the code/check/execute loop, `/agent/shell` runs commands over a per-request VFS, and the LLM seam is `LLM_PROVIDER=mock|openai`. The latter chooses an internal text-completion backend; it is not a T3 environment protocol, project/workspace store, T3 provider instance, or T3 agent adapter. See `src/index.ts`, `src/shell/shell.ts`, `src/agent/provider.ts`, and `docs/launch-agent.md`.

T3 Code’s native environment is the owner of projects, workspace/filesystem access, provider runtimes, and state. Clients discover an environment from its public descriptor, authenticate to it, and use authenticated HTTP plus WebSocket RPC. The public descriptor includes a stable `environmentId`, label, platform, server version, protocol version, and capability object. T3’s current source declares orchestration protocol version 2. A random `/healthz` isolate `instanceId` is not a substitute for this persistent environment identity. [1–4]

### Table Stakes (Users Expect These)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Native environment discovery and compatibility descriptor | T3 needs to identify a reachable environment and know which wire/protocol features it supports before showing it as connected. | HIGH | Implement `GET /.well-known/t3/environment` with a stable, configured identity, label, platform, server version, protocol version, and truthful capabilities. Advertise the protocol version actually implemented. T3 validates a route’s descriptor identity before sending credentials. A health endpoint alone is not discovery. [1–3] |
| Stable environment identity and two simultaneous instances | Saved T3 connections identify environments independently of URLs and process restarts; the milestone explicitly requires two distinguishable workerd-backed environments. | HIGH | Run two `wrangler dev` workers on different ports with distinct, stable IDs and labels. Identity must come from explicit per-instance configuration or durable storage; an isolate-generated UUID that changes after restart fails the saved-connection contract. Assert both are simultaneously connected and never share IDs, credentials, or workspace state. [2, 3] |
| Secure direct pairing, authorization, and revocation | A native environment connection must not be an unauthenticated public API. T3 pairing uses an approved one-time credential to issue scoped sessions; authenticated WebSocket access is distinct from authorization for each RPC. | HIGH | Provide the local direct-pairing path needed by the demo: fresh pairing material, explicit approval, scoped exchange, protected credential handling, expiry/revocation, and authenticated socket setup. Do not expose raw tokens in descriptors, logs, status, or reusable URLs. T3 Connect/relay is not required for local-only acceptance; do not imply that localhost pairing makes a worker remotely reachable. [4–6] |
| Authenticated WebSocket RPC and minimal orchestration lifecycle | T3’s clients use a live RPC session and state subscriptions, not only a one-shot REST endpoint. The socket becoming ready depends on initial configuration/state synchronization. | VERY HIGH | Build the narrowest real T3-supported vertical slice around the existing loop: create/select a project and thread, submit a task, receive lifecycle/transcript updates, and observe terminal success/failure. Map to the current agent loop; do not claim native support merely because HTTP can call `/agent/run`. Implement cancellation only if it can stop the actual in-flight work. The core RPC/session contract is not an optional feature flag. [3, 5, 7] |
| A project/workspace model with honest file semantics | T3 organizes threads and work around environment-owned projects and checkouts. A bare HTTP service with no project representation is not an environment users can meaningfully select. | HIGH | The smallest honest option is one explicitly virtual, bounded project backed by an environment-scoped workspace abstraction. The existing per-request VFS is not persistent across shell requests and has no filesystem/checkout semantics. Do not advertise a normal persistent checkout, Git, worktrees, shell, or package installs unless implemented. Worker isolate memory is restart-volatile; durable project data requires a separately chosen persistence mechanism or an explicit ephemeral-demo contract. [7–9] |
| A user-visible, supported provider add/configuration path | T3 users expect provider instances to be discoverable and configurable in T3, with settings and credentials associated with the environment that runs the provider. | VERY HIGH | First resolve the integration shape: implementing a T3 provider is usually a T3 Code code change (adapter/driver, settings schema, client/server registration, status/catalog, tests), then users add/configure an instance in Settings → Providers. This repo’s `LLM_PROVIDER=mock|openai` only picks the Worker’s internal completion backend and has no T3 instance, model catalog, session lifecycle, or setup UI. A key field or Wrangler variable alone is not evidence that T3 can add a provider. [10–12] |
| Truthful capability advertisement | T3 uses capability flags to hide optional controls and avoid sending unsupported operations. Claiming a capability that fails at runtime is a product bug. | MEDIUM (mandatory correctness gate) | Start with the smallest protocol-compatible descriptor. Omit optional capabilities or report `false` unless the corresponding operation works end-to-end. Environment flags include optional VCS/worktree, pull-request, attachment, scheduled-task, browser, peer-link, project-override, voice, and update features. Provider-adapter capabilities are a separate contract (streaming, fork/rollback, steering, approvals, subagents, etc.). Capability flags do not waive core discovery, auth, RPC, project representation, or orchestration requirements. [1, 10, 13] |
| Clear connection and request failure states | Users must distinguish unreachable, incompatible, unauthorized, disconnected, and failed-task states; silent fallback can connect to the wrong service or mislead the user. | MEDIUM | Preserve structured errors and stable environment identity through retries. Reject an incompatible descriptor instead of trying other URLs as if they were the same service. For local tests, show which port/instance is connected and prove the other remains live. [3, 5] |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Workerd-native code/check/execute loop exposed as a T3 thread | The unusual value is execution and type-checking inside workerd, not general-purpose remote shell access. | HIGH | Adapt the existing loop rather than replacing it with a Node/host executor. Preserve per-step timings, diagnostic feedback, sandbox limits, and zero host `eval`/`new Function`; surface these as useful thread events or final details. Avoid claiming T3’s native provider runtime unless an actual adapter/provider integration exists. [13] |
| Dual-environment local demo and regression harness | Proves real environment identity and multi-environment routing, rather than a single mock connection or screenshot-only state. | MEDIUM | Start two real workerd workers with distinct configured IDs/ports, pair each in T3, and exercise a task in each. Test reconnect, wrong-route identity rejection, and no cross-environment project/config leakage. Include the provider-add/config flow in the same verification scenario. [2, 3] |
| Capability-driven minimal surface | A small integration can still feel coherent if unsupported T3 controls are absent rather than half-working. | MEDIUM | Advertise only the supported virtual project and task path; leave optional capabilities absent/off. In particular, do not set `pullRequests`, `vcsBranchStatus`, `worktreesDirectory`, terminal/process features, or `serverBrowser` by inference from T3’s full server. [1, 10, 13] |
| Secret-safe configuration diagnostics | Makes the provider path useful without leaking keys or reporting a configured provider as ready when it is not. | MEDIUM | Validate required settings and report only provider identity/readiness, never raw values. Keep T3-side provider credentials on the owning environment boundary. For a local Worker, define how configuration survives restart and how a user edits it; Wrangler deployment secrets are not a per-user provider-instance database. [4, 10, 12] |

### Anti-Features (Commonly Requested, Often Problematic)

| Anti-Feature | Why Requested | Why Problematic | Alternative |
|--------------|---------------|-----------------|-------------|
| MCP-only endpoint presented as native Environment support | MCP is a known way for outside agents to call T3 tools. | T3 documents MCP for outside agents; it does not replace environment discovery, pairing, environment RPC/WebSocket, projects, or T3’s provider/session UI. An `/mcp` route alone fails the stated native-environment acceptance. | Implement the actual environment protocol slice and use MCP only as a separate optional integration. [6] |
| Treat `LLM_PROVIDER=openai` as “add provider” in T3 | Both descriptions contain “provider” and OpenAI credentials. | The project seam calls a chat-completions API from inside its own agent loop. T3 “provider” means a coding-agent runtime/integration and its provider instances, sessions, capabilities, catalogs, and setup. Conflating them creates an untestable promise. | Specify one of two separate scopes: (a) a real T3 provider integration for this agent, or (b) a clearly labelled Worker-internal LLM configuration surface. Do not call (b) a T3 provider adapter. [10–13] |
| Claim full T3 environment or full provider compatibility | The official product supports many workspaces, tools, providers, settings, and workflows. | The native contracts and source are much broader than this stateless Worker; returning a descriptor while omitting required base RPC behavior only creates a false “connected” state. | Pin the T3 protocol version, implement/test one minimal vertical slice, and disable only genuinely optional capabilities. [1, 3, 7, 10] |
| Advertise filesystem, shell, Git, worktrees, or persistence over the current per-request VFS | These features make an environment look familiar in the UI. | The current VFS is request-scoped; the Worker does not own a normal host checkout or process shell. Data/state would vanish between requests or restarts, and a UI could imply unsafe or nonexistent host access. | Label a virtual workspace explicitly and implement its persistence/lifecycle before offering file-backed project features. Otherwise omit those optional capabilities and state the limitation. [8, 9, 13] |
| T3 Connect, public deployment, or arbitrary Internet pairing in the MVP | Enables phone/web access beyond localhost. | Out of scope for local-only acceptance and introduces tunnel, HTTPS, account, credential, and reachable-origin requirements. T3 Connect does not proxy an unreachable backend into reachability. | Use direct local pairing for a same-machine demo; add remote routes only as a separate, authenticated milestone. [4, 5, 14] |
| Generic “add any provider by entering a URL/key” UI | Looks like the shortest way to support provider setup. | T3 provider additions require a declared integration and behaviors; arbitrary chat endpoints do not implement T3 thread/session/model/runtime semantics. Worker environment variables are not necessarily mutable through T3 settings. | Add one supported, named provider/configuration flow with a precise contract, or leave arbitrary provider authoring out of scope. [10–12] |
| Simulate unsupported features with empty success responses | Keeps more UI controls visible and appears compatible. | Capability and RPC consumers can persist or act on those results; a false success is worse than a visible unsupported state. | Omit/disable optional capabilities and return typed unsupported errors where the protocol calls for them. |

### Provider Terminology: Required Scope Decision

In T3 Code product terminology, a **provider** is a supported coding-agent integration (for example Claude Code, Codex, Cursor, OpenCode, or an ACP agent) running in an environment. T3’s “add a provider” engineering guide calls for an adapter/driver, instance settings schema, client and server registration, status/model/catalog behavior, setup/auth handling as applicable, and replay coverage. Users then add/configure provider **instances/accounts** in T3’s Providers settings. It is not a generic form that turns any LLM URL into a T3 provider. [10–12]

By contrast, this repo’s `LlmProvider` is an internal `complete(messages)` abstraction. `mock` is the deterministic default; `openai` makes an OpenAI-compatible chat-completions request, selected through Worker environment variables. It does not expose a T3 provider instance, provider thread/session lifecycle, catalog, setup screen, or T3 RPC methods. [13]

Therefore acceptance must name the intended path:

1. **Native T3 provider addition (recommended if “add provider” means T3 product semantics):** implement/register a named provider integration in T3 Code (likely a cross-repository task) that invokes this workerd agent with a supported T3 thread/session contract; test adding/configuring its instance in T3. The current Worker alone cannot make a new provider appear in T3’s catalog.
2. **Worker-internal LLM configuration:** provide a T3-facing control/configuration path for the Worker’s existing `mock|openai` choice and secrets, and call it exactly that. This is not a T3 coding-agent provider integration and should not be counted as one unless the milestone explicitly narrows its meaning.

Either choice still needs a working native environment connection. Provider discovery/configuration does not replace environment discovery, authentication, projects, or WebSocket RPC.

### Feature Dependencies

```text
stable per-instance identity + descriptor (protocol v2)
    └── direct route validation / environment discovery
          └── one-time pairing + scoped auth + credential revocation
                └── authenticated HTTP + WebSocket RPC session
                      └── initial environment/project state
                            └── virtual project/workspace contract
                                  └── T3 thread/task lifecycle mapped to agent loop
                                        └── supported provider add/config path
                                              └── two-instance end-to-end proof

capability audit ──gates──> every optional UI affordance and RPC
```

### Dependency Notes

- **A stable ID requires a stable source of truth:** current `instanceId` is an isolate-lifetime diagnostic. Configure two separate IDs for local instances and make each persist across restarts; URL/port and git repository identity are not the environment ID. [2–3, 13]
- **Pairing requires identity and a route first:** T3 checks the public descriptor to ensure the URL answers as the intended environment before sending its credential. Pairing tokens must not be issued to an unverified endpoint or exposed in discovery. [3–5]
- **Native task execution requires more than the existing HTTP route:** an authenticated T3 RPC session and project/thread model must exist before mapping messages and terminal status to `/agent/run`. If work is asynchronous or cancellable, the environment must preserve correlation and stop semantics instead of returning a fake completed response. [5, 7]
- **A T3 provider requires provider integration code:** T3’s provider docs make it an adapter/driver plus client/server registration and testing, not an environment capability toggle. A Worker setting is not sufficient. [10–12]
- **Capabilities are selective, not a bypass:** flags may hide optional areas such as VCS/worktrees, pull requests, attachments, peer links, browser, voice, or schedules. They do not turn an arbitrary REST service into a valid environment or eliminate baseline project/orchestration contracts. [1, 7]

### MVP Definition

#### Launch With (v1)

- [ ] **One real protocol-compatible T3 environment vertical slice** — descriptor/discovery, stable ID, direct pairing, scoped authentication, and authenticated WebSocket RPC; pin protocol version and verify with the actual T3 client. This is the definition of native integration, not an MCP route. [1–7]
- [ ] **Two simultaneously running local workerd instances** — distinct persisted/configured environment IDs, routes, and state; prove reconnect and wrong-route rejection. [2–5]
- [ ] **One intentionally bounded project/workspace** — state explicitly whether it is virtual and ephemeral or backed by selected persistence; do not expose unsupported host filesystem, Git, shell, or worktree features. [7–9, 13, 14]
- [ ] **One end-to-end thread/task operation mapped to the existing agent loop** — send a task, observe a real terminal result/transcript, and preserve sandbox/time limits. [5, 7, 13]
- [ ] **One named provider-add/configuration path that matches the agreed definition** — if native T3 provider semantics are required, implement/test the cross-repo provider registration and instance flow; if only `LLM_PROVIDER` configuration is in scope, label it internal LLM configuration, not T3 provider addition. [10–14]
- [ ] **Minimal truthful capability descriptor** — capability test asserts all unsupported optional features are false or absent and all advertised ones work. [1, 13]

#### Add After Validation (v1.x)

- [ ] Persist project files, run history, provider configuration, and pairing/revocation state across worker restarts — add only after selecting storage and defining the local-only story.
- [ ] Add further T3 project operations (search, file browse/write, project creation) when their virtual/persistent workspace mapping is stable.
- [ ] Add cancellation/progress streaming and richer thread history after the basic RPC mapping proves compatible.
- [ ] Add further supported providers or model/catalog controls only as actual provider integrations, not as arbitrary URL acceptance.

#### Future Consideration (v2+)

- [ ] Git branches, worktrees, shell/terminal, package installation, pull requests, browser, attachments, scheduled tasks, and peer environments — only with concrete runtime support and corresponding capability tests.
- [ ] T3 Connect, public remote pairing, or Cloudflare production deployment — requires separate reachability, HTTPS, auth, secrets, and operational work; none is implied by a local workerd demo.
- [ ] A generic third-party provider marketplace — requires adapter lifecycle, compatibility policy, secret isolation, and provider-level capability conformance beyond this milestone.

### Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Protocol-v2 discovery and stable per-environment identity | HIGH | HIGH | P1 |
| Direct pairing, scoped auth, and authenticated RPC/WebSocket | HIGH | HIGH | P1 |
| Two concurrently connected workerd environments | HIGH | MEDIUM | P1 |
| One project/workspace plus one agent task lifecycle | HIGH | HIGH | P1 |
| Precisely defined provider add/config path | HIGH | HIGH | P1 |
| Truthful optional capability advertisement | HIGH | MEDIUM | P1 |
| Durable workspace/settings across restarts | MEDIUM | HIGH | P2 |
| Git/worktrees, shell, PRs, browser, relay | LOW for acceptance | VERY HIGH | P3 |

**Priority key:** P1 = must have for this milestone; P2 = add after the native slice works; P3 = explicitly deferred.

### Competitor Feature Analysis

| Feature | T3 Code native environment | Current iso-agents | Recommended approach |
|---------|----------------------------|-------------------|----------------------|
| Environment identity/discovery | Public protocol descriptor and stable ID | `/healthz` reports worker/isolate identity; no T3 descriptor | Add T3 descriptor and stable configured IDs; keep isolate ID diagnostic-only. |
| Authentication | Pairing grants, scoped sessions, HTTP and WebSocket tickets | No auth; local-only | Implement direct local pairing and scoped session/RPC security; do not expose unauthenticated outside local test. |
| Projects/workspaces | Environment-owned projects and workspace/filesystem operations | Per-request in-memory VFS | Choose a virtual or persistent workspace contract; do not imply a host checkout. |
| Orchestration | RPC commands, subscriptions, thread/session lifecycle | Stateless REST calls to run/shell | Implement a real T3 RPC vertical slice that maps to the loop, or report incompatible. |
| Providers | Registered agent integrations and configurable instances/accounts | Internal `mock|openai` completion seam | Treat native provider implementation and internal LLM configuration as separate features. |
| Optional features | Advertised through capability flags | No T3 capabilities | Advertise only implemented optional operations; flags do not cover missing core protocol behavior. |

## Sources

**Official T3 Code source snapshot:** [`pingdotgg/t3code` commit `c6ca6056309904f89b90b6055d797973be0a0939`](https://github.com/pingdotgg/t3code/commit/c6ca6056309904f89b90b6055d797973be0a0939), read 2026-11-09.

1. [`packages/contracts/src/environment.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/environment.ts) — protocol version, descriptor schema, optional environment capability fields.
2. [`apps/server/src/environment/ServerEnvironment.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/environment/ServerEnvironment.ts) — environment ID persistence and server capability advertisement.
3. [`packages/client-runtime/src/connection/driver.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/client-runtime/src/connection/driver.ts), [`packages/contracts/src/environmentHttp.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/environmentHttp.ts) — route identity validation, descriptor and auth HTTP endpoint contracts.
4. [`docs/user/remote-access.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/user/remote-access.md) — pairing, direct routes, T3 Connect, and reachability expectations.
5. [`docs/internals/environment-auth.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/internals/environment-auth.md), [`apps/server/src/auth/EnvironmentAuth.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/auth/EnvironmentAuth.ts), [`apps/server/src/auth/PairingGrantStore.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/apps/server/src/auth/PairingGrantStore.ts) — pairing grants, scopes, sessions, ticketed WebSocket authentication.
6. [`docs/user/outside-agents.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/user/outside-agents.md) — MCP explicitly serves outside agents; not the native environment transport.
7. [`docs/internals/remote.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/internals/remote.md), [`docs/internals/connection-runtime.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/internals/connection-runtime.md), [`packages/contracts/src/rpc.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/rpc.ts) — HTTP/WebSocket environment connection, initial synchronization, RPC contract and state ownership.
8. [`packages/contracts/src/project.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/project.ts), [`packages/contracts/src/filesystem.ts`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/packages/contracts/src/filesystem.ts), [`docs/user/project-settings.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/user/project-settings.md) — project/workspace contract and environment/project settings ownership.
9. Cloudflare official docs: [WebSockets](https://developers.cloudflare.com/workers/runtime-apis/websockets/) — WebSocket support and recommendation of Durable Objects for multi-connection coordination; [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) — request CPU and isolate memory constraints.
10. [`docs/internals/adding-a-provider.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/internals/adding-a-provider.md) — provider integration engineering contract and client/server registration.
11. [`docs/internals/providers.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/internals/providers.md), [`docs/orchestration-v2/provider-capability-system.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/orchestration-v2/provider-capability-system.md) — provider instance ownership and truthful runtime capability model.
12. [`docs/user/providers-claude.md`](https://github.com/pingdotgg/t3code/blob/c6ca6056309904f89b90b6055d797973be0a0939/docs/user/providers-claude.md) — example user-facing provider instance/account configuration.
13. Project source: `src/index.ts`, `src/shell/shell.ts`, `src/agent/provider.ts`, `docs/launch-agent.md` — current Worker identity, stateless VFS, HTTP entry points, and `LLM_PROVIDER=mock|openai`.
14. Project context: `.planning/PROJECT.md` and `.planning/REQUIREMENTS.md` — local-only workerd constraint, no account/API token requirement, and validated agent loop.

**Confidence notes:** HIGH for protocol/provider terminology stated directly in official T3 schemas/docs/source; MEDIUM for the exact smallest viable end-to-end protocol subset because the public source defines a much larger RPC surface and no complete “minimal third-party Environment” guide was found; MEDIUM for this project’s proposed virtual-workspace boundary pending a workerd prototype and live T3 client verification. Do not treat absent documentation as proof that a feature is impossible.

---
*Feature research for: native T3 Code Environment integration for iso-agents*  
*Researched: 2026-11-09*
