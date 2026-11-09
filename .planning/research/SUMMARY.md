# Project Research Summary

**Project:** iso-agents  
**Domain:** Native T3 Code Environment adapter for a stateless Cloudflare workerd agent  
**Researched:** 2026-11-09  
**Confidence:** LOW

## Executive Summary

iso-agents currently runs a bounded code-generation, in-isolate type-check, and QuickJS-WASM execution loop behind stateless HTTP routes in workerd. It is not a T3 Environment server. Native T3 integration means a client can discover and identify an Environment, pair/authenticate with it, use its HTTP and WebSocket orchestration contract, operate on projects, configure supported providers, and rely on truthful capability declarations. MCP is a separate tool protocol for outside agents; an MCP endpoint or the existing `/agent/run` route cannot substitute for this Environment contract.

The recommended architecture is a small host-side T3 protocol sidecar in front of the existing Worker: the sidecar owns stable identity, protocol/auth/RPC translation, and narrowly scoped provider configuration; the Worker remains the no-Node execution engine and is called through an authenticated local bridge. This is the best-supported boundary for the current request-scoped Worker and no-durable-state constraints, but must be confirmed against a pinned, actual T3 client before committing to broad implementation. Do not silently adopt Durable Objects or claim persistence: they conflict with the current project scope. In particular, two local workers or protocol mocks do **not** prove two environments connect to T3; that requires an actual compatible T3 app/runtime, successful pairing, and end-to-end use.

The main risks are implementing only a health/MCP/REST façade, unstable or shared environment IDs, incomplete pairing/session and WebSocket behavior, implying persistent projects over a per-request VFS, and conflating the Worker’s internal `LLM_PROVIDER=mock|openai` setting with a T3 provider integration. Gate the work on a real client compatibility spike, implement only a narrow tested vertical slice, and advertise no capability that lacks a working operation. A T3 “add provider” flow additionally needs a registered T3 client-side driver/extension (or a deliberately narrower, accurately named configuration surface), not just Worker settings.

## Key Findings

### Recommended Stack

Use the existing TypeScript `6.0.3`, Wrangler `4.149.0`, and workerd runtime, with Worker Fetch/WebSocket APIs and the existing QuickJS-WASM sandbox. Pin the T3 contract/build under test (research observed T3 Code `v0.1.7` and orchestration protocol 2); keep a small local conformance boundary rather than importing the private, Effect-based `@t3tools/contracts` package. Preserve `no_nodejs_compat`, no host `eval`/`new Function`, the existing `LlmProvider` seam, and mock as the no-key default.

**Core technologies:**
- **T3 Environment protocol v2:** discovery, identity, auth, projects, capabilities, and orchestration; implement the actual HTTP + WebSocket contract rather than MCP or existing Worker routes.
- **Existing Cloudflare Worker/workerd:** bounded agent execution and sandbox; keeps the core runtime in its tested environment.
- **Host-side protocol sidecar:** candidate compatibility layer for stateful identity/auth and T3 RPC, outside the Worker runtime.
- **Existing `LlmProvider` interface:** internal model-call seam only; T3 provider registration/configuration is a separate integration.

**Critical scope conflict:** STACK.md considers Durable Objects for durable state, but PROJECT.md explicitly excludes Durable Objects/KV/persistence and production deployment for this milestone. Do not add these by implication. A sidecar can hold state for a local demonstration; any persistence beyond that needs a requirements decision. Keep T3 v2 as a candidate pin until tested against the exact target T3 app/build.

### Expected Features

**Must have (native-environment table stakes):**
- Real descriptor-based discovery with stable, independently configured environment IDs.
- Direct pairing and scoped authorization, plus authenticated HTTP and WebSocket RPC.
- An actual T3-supported project/thread/task path mapped to the existing agent loop, with honest file semantics.
- Truthful capability flags and useful incompatibility/auth/task errors.
- Two distinct environments verified concurrently in the actual T3 client, if this remains the milestone acceptance criterion.
- A precisely defined supported provider add/configuration path.

**Should have (differentiators):**
- Preserve the workerd type-check/QuickJS execution loop and its resource/sandbox limits.
- Separate per-instance state and secret handling, with a reproducible local two-environment harness.
- Clear connection, interruption, mock-provider, and real-provider status.

**Defer (v2+ or separate decision):**
- Git/worktrees, host filesystem, shell/terminal, package installation, PRs, browser, voice, relay/T3 Connect, and production deployment.
- Durable projects, sessions, provider settings, and workspace state unless storage is explicitly brought into scope.
- Broad provider catalogs or arbitrary provider URLs. A real T3 provider requires T3-side driver/UI registration; internal OpenAI-compatible configuration is not equivalent.

### Architecture Approach

Keep `/agent/run`, `/agent/shell`, `/typecheck`, the per-request VFS, and sandbox as Worker responsibilities. Put T3’s versioned HTTP/auth and WebSocket RPC surface behind a separate adapter boundary. The preferred research design is a host-side sidecar with per-instance identity/auth/provider state and an authenticated loopback bridge to the Worker. Its exact RPC mappings must come from the pinned T3 client, not be inferred from REST routes. A direct in-Worker adapter remains technically possible, but is a secondary option only after a live workerd WebSocket/state spike; the research does not establish that it is already compatible.

**Major components:**
1. **T3 client/runtime** — actual discovery, pairing, provider settings, and RPC consumer; required for acceptance.
2. **Environment sidecar** — stable descriptor identity, scoped auth/pairing, ticketed WebSocket RPC, capability gating, and per-instance configuration.
3. **Worker bridge** — authenticated, bounded local calls and translation of supported operations to Worker endpoints.
4. **Existing workerd Worker** — agent loop, type-checking, QuickJS-WASM guest execution, and supported internal model provider.
5. **T3 provider client driver/extension** — required if “add provider” means a selectable/configurable provider in T3’s UI; not supplied merely by a Worker setting.

### Critical Pitfalls

1. **Calling MCP or `/agent/run` native Environment support** — require actual T3 descriptor/auth/HTTP+WebSocket orchestration and verify against the target T3 app.
2. **Claiming two connections without a T3 target** — local mocks verify only a contract approximation; actual app/runtime pairing and task execution are required acceptance evidence.
3. **False identity, auth, or capability claims** — use stable per-instance IDs, scoped/expiring credentials, and advertise only tested capabilities.
4. **Treating request VFS as a persistent project** — do not claim filesystem/project persistence, host checkout, or shell features without a defined backing store and lifecycle.
5. **Mislabeling provider configuration or leaking secrets** — register a real T3-side driver for T3 provider semantics; keep keys out of descriptors, URLs, logs, transcripts, and ordinary settings.

## Implications for Roadmap

The current state has no phases defined; these are proposed phase groupings, not phase numbers. Treat actual-client compatibility and provider scope as early gates, not late polish.

### Phase 1: Target-client feasibility and protocol pin
**Rationale:** Existing tests cover the Worker, not T3. Resolve the biggest uncertainty before investing in a full adapter.  
**Delivers:** A recorded target T3 build/commit, protocol version, descriptor/auth/socket startup requirements, exact minimum RPC calls, and a working spike or explicit blocker.  
**Addresses:** Discovery, protocol compatibility, acceptance definition.  
**Avoids:** MCP/REST substitution, protocol drift, and a mock being misreported as T3 acceptance.  
**Research flag:** Yes — requires access to the actual T3 app/runtime and version-matched source/client behavior.

### Phase 2: Sidecar foundation, identity, pairing, and transport
**Rationale:** Stable identity and security precede project/task operations; the Worker’s isolate identity and stateless routes cannot provide them.  
**Delivers:** Separate local sidecar and Worker processes, unique stable configured environment IDs, descriptor, direct pairing/session authorization, scoped HTTP, and the target client’s authenticated WebSocket startup/probe.  
**Addresses:** Identity, auth/pairing, minimal RPC transport, truthful base capabilities.  
**Avoids:** Reusable static bearer tokens, volatile IDs, unauthenticated bridge access, and unsupported persistence claims.  
**Research flag:** Yes — pairing, ticket formats, scopes, startup RPC sequence, and workerd bridge authentication need pinned-client validation.

### Phase 3: Minimal project/thread/task vertical slice
**Rationale:** Native environment value requires a real supported operation, not just a successful handshake.  
**Delivers:** One T3-supported project/thread/task flow mapped to the bounded agent run, with explicit request-scoped/virtual workspace behavior and interruption/error handling. Add only the project semantics the pinned client requires.  
**Addresses:** Projects, orchestration, real workerd execution, capability gating.  
**Avoids:** Pretending the per-request VFS is a durable checkout or advertising terminal/filesystem operations that do not exist.  
**Research flag:** Yes — exact RPC semantics, project minimum, and whether a virtual project can meet the target client contract remain unverified.

### Phase 4: Provider add/configuration path
**Rationale:** Provider settings must be resolved as either true T3 provider integration or explicitly narrower Worker-internal LLM configuration.  
**Delivers:** One named, supported provider path mapped securely to the Worker seam; for native T3 provider semantics, a client-side driver/extension and matching registration/settings flow are required. Prove mock configuration without credentials; treat real-provider execution as separately credential-gated.  
**Addresses:** Provider selection/configuration and redaction.  
**Avoids:** Calling `LLM_PROVIDER=openai` a T3 provider, arbitrary-driver promises, and secret leakage.  
**Research flag:** Yes — confirm target T3 extension/customization route, cross-repository ownership, settings scopes, and secret resolution.

### Phase 5: Two-instance acceptance and resilience
**Rationale:** Only after the protocol, project operation, and provider path work independently can the stated milestone be credibly demonstrated.  
**Delivers:** Two separate local workerd-backed environments connected concurrently in the actual T3 app, each with a distinct stable ID; verify pairing, correct routing, provider configuration, reconnect/error behavior, and secret isolation.  
**Addresses:** Multi-environment acceptance, regression coverage, bounded resource behavior.  
**Avoids:** Screenshots or fake clients being treated as proof, cross-instance state leakage, and production guarantees based on `wrangler dev`.  
**Research flag:** Yes — actual T3 runtime and any real-provider credential are external prerequisites; absence means blocked/unverified, not passed.

### Phase Ordering Rationale

- Pin the actual client/protocol before selecting RPC methods or building a compatibility façade.
- Put identity/auth before project/task RPC; put a real task path before provider UI claims.
- Keep environment protocol, sidecar state, Worker execution, and T3 provider registration as separate boundaries.
- Do not add Durable Objects, Cloudflare production deployment, or persistent workspace features unless scope is deliberately changed; none is required for a local sidecar-backed demonstration.
- A sidecar is the recommended architecture from ARCHITECTURE.md, but its process model and local direct pairing must be confirmed against the real T3 target. The native Environment has HTTP and WebSocket behavior regardless of where its adapter runs.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1:** Actual T3 build availability, client handshake, required startup RPC, target protocol pin.
- **Phase 2:** Pairing/session lifecycle, WebSocket ticket and auth behavior, sidecar-to-Worker boundary.
- **Phase 3:** Required project/thread surface and honest virtual workspace semantics.
- **Phase 4:** Whether T3 accepts a custom provider driver/extension and how its secret/config flow reaches a local Worker.
- **Phase 5:** Actual T3 app/runtime availability, dual-instance connection demonstration, and credential-gated real-provider test.

Phases with standard patterns (skip research-phase only after Phase 1 pins the target):
- **Phase 2:** Worker/sidecar HTTP boundaries, scoped auth patterns, stable configured IDs.
- **Phase 5:** Local process orchestration and regression tests; not actual T3 compatibility itself.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | LOW | Existing Worker stack is well evidenced, but T3 compatibility is untested; research explicitly rates this LOW and package reuse is unsuitable. |
| Features | MEDIUM | Official T3 source/docs establish terminology and broad expectations; minimal viable RPC/project/provider scope is unresolved. |
| Architecture | MEDIUM | Sidecar boundary fits current constraints and source evidence, but no actual client or local workerd T3 WebSocket integration was exercised. |
| Pitfalls | LOW | Strongly grounded in official sources and project limits, but upstream source is moving and no end-to-end target validation occurred. |

**Overall confidence:** LOW — official-source inspection is useful for planning but does not demonstrate interoperability.

### Gaps to Address

- **Actual T3 target:** Obtain and pin a runnable T3 app/runtime build. Without it, native connection, pairing, provider settings, and two-instance acceptance cannot be verified.
- **Architecture disagreement:** STACK.md considers Durable Objects; project scope rules out durable storage. Prefer the sidecar for local state, and explicitly revisit if requirements demand Worker-only hosting or durable state.
- **Provider meaning:** Confirm whether milestone acceptance means a registered T3 coding-agent provider or only configuring the Worker’s internal LLM backend. Do not equate them.
- **Project semantics:** Confirm the minimum project/thread operations demanded by the chosen T3 client; current VFS is per-request and cannot substantiate persistent files.
- **External credentials/reachability:** Actual provider execution needs a valid provider API credential. T3 Connect or a publicly reachable deployment additionally needs its own account/tunnel/deployment setup; these are not prerequisites for a same-machine direct local demo.

## Sources

### Primary (HIGH confidence for source-level contract facts; not interoperability)
- T3 Code `v0.1.7` release — [Environment descriptor contract](https://github.com/pingdotgg/t3code/blob/v0.1.7/packages/contracts/src/environment.ts), [HTTP contract](https://github.com/pingdotgg/t3code/blob/v0.1.7/packages/contracts/src/environmentHttp.ts), and [auth contract](https://github.com/pingdotgg/t3code/blob/v0.1.7/packages/contracts/src/auth.ts) for protocol, routes, and auth schemas.
- T3 Code v0.1.7 client and server sources — RPC client/session, server auth/WebSocket, project/filesystem contracts, provider registration, and UI behavior.
- Cloudflare Workers, WebSockets, Durable Objects, local development, Node compatibility, and limits documentation — runtime constraints and local-vs-deployed distinctions.

### Secondary (MEDIUM confidence)
- Repository evidence: `package.json`, `wrangler.jsonc`, `src/index.ts`, `src/agent/provider.ts`, `src/shell/shell.ts`, `.planning/PROJECT.md`, and `.planning/STATE.md` — current runtime, internal provider seam, request-local VFS, and milestone constraints.

### Tertiary (LOW confidence / requires validation)
- Researcher interpretation of the minimum viable T3 RPC/project slice and suitability of the proposed host-side sidecar; no target T3 client has yet exercised this design.

---
*Research completed: 2026-11-09*  
*Ready for roadmap: yes, with target-client feasibility as the first gate*
