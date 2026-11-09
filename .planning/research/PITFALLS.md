# Pitfalls Research

**Domain:** T3 Code remote Environment protocol hosted by a stateless Cloudflare workerd Worker  
**Milestone:** v12 — T3 Environment integration  
**Researched:** 2026-11-09  
**Confidence:** LOW — the confidence-classification seam returned LOW for webfetch even when checking first-party material. The observations below are grounded in the linked T3 Code `main` contracts/server/client sources and Cloudflare documentation as fetched on this date, but they are a moving upstream snapshot, not an end-to-end validation against a released T3 app. Pin the exact T3 Code build/commit used for implementation and repeat the compatibility checks against it.

> **Scope and feasibility boundary:** `.planning/STATE.md` identifies v12 as the active planning milestone and has no phases defined yet. The “Phase to address” entries below are proposed roadmap owners, not existing phase numbers. The current service is a stateless Worker with no Node compatibility, host filesystem, durable state, or environment-server behavior; its QuickJS WASM sandbox is for guest execution, not a T3 environment runtime. These are architectural constraints, not details to paper over with optimistic capability flags.

## Critical Pitfalls

### Pitfall 1: Treating T3’s Environment interface as a generic HTTP/MCP endpoint

**What goes wrong:** A Worker returns a health response or an MCP tool endpoint and is called a T3 Environment, but T3 Code cannot discover, authorize, or use it as an environment. T3’s current contracts define a descriptor at `/.well-known/t3/environment`, auth and pairing HTTP endpoints, protocol-versioned orchestration routes, and additional project, access, and other environment APIs. An MCP endpoint alone does not satisfy those contracts.

**Why it happens:** “Remote environment” sounds like a URL to call. The actual contract is split among versioned schemas, endpoints, authentication, and advertised capabilities; checking one successful HTTP response hides missing handshakes and follow-on operations.

**How to avoid:** At the start of the integration phase, pin a T3 Code release/commit and make a contract inventory from its contracts package and matching server/client implementation. Implement one vertical path with the actual client: discovery → descriptor decode → auth/pair → authenticated request → live operation. Use the official schemas/fixtures where practical. Do not claim compatibility because a locally authored client accepts the Worker’s own JSON.

**Warning signs:** Only `/healthz` works; a hand-written curl test succeeds but T3 does not list the environment; the implementation has no `/.well-known/t3/environment` descriptor or auth flow; project setup or websocket-ticket requests fail after pairing.

**Phase to address:** **Proposed Phase 1 — Protocol compatibility and T3-client smoke test.** This is the first gate, before provider UI or project feature work.

---

### Pitfall 2: Confusing release versions with protocol versions or silently drifting from upstream

**What goes wrong:** The integration compares a T3 app semver/build string to a protocol number, assumes the protocol is permanently version 1, omits protocol metadata, or accepts request shapes that were never negotiated. T3 Code’s public contract source fetched for this research declares `ORCHESTRATION_PROTOCOL_VERSION = 2`, the text value `2`, and `x-t3-orchestration-protocol: 2` for protocol-2 operations. The descriptor also has a server version and an orchestration-protocol version; these are different fields and describe different compatibility dimensions.

**Why it happens:** Protocol versioning and app release versioning are easy to conflate. The repository’s `main` changes frequently, and an implementation copied from an older issue or stale build can still compile while having incompatible request/response semantics.

**How to avoid:** Treat the linked `main` snapshot as research only. Record the supported T3 build and source commit in the phase plan, extract the protocol version and required headers from that exact revision, and add contract tests for descriptor parsing, header requirements, and unknown/optional fields. Return a clear incompatibility error for unsupported required protocol versions; do not silently relabel a newer contract as v2. Keep any capability negotiation separate from the protocol version.

**Warning signs:** `serverVersion` is hard-coded as an arbitrary label; header values are duplicated as strings across handlers; a protocol update breaks pairing or snapshots without a compile/test failure; tests use only the repository’s current branch.

**Phase to address:** **Proposed Phase 1 — Protocol compatibility and T3-client smoke test.** Re-run the check in any later phase that changes contracts.

---

### Pitfall 3: Advertising capabilities the Worker cannot actually fulfill

**What goes wrong:** The environment descriptor advertises a capability to make T3 show an operation, while the implementation returns placeholders, silently drops mutations, or fails on the first invocation. T3’s descriptor includes many individually optional capabilities, and the contract comments describe compatibility behavior where older servers may ignore, omit, or drop data. Treating the descriptor as decorative creates misleading UI and potentially destructive behavior.

**Why it happens:** Copying the desktop/server capability list looks like the fastest way to appear complete. Teams also mistake protocol compatibility for feature completeness, or interpret an optional field as safe to set true without implementing its contract.

**How to avoid:** Start from an explicit allowlist of operations implemented end-to-end. Omit unsupported optional capability keys (or set them false where the contract requires a boolean); never copy the upstream server’s broad descriptor. Tie each advertised flag to a contract test that exercises the operation against the Worker. For fields whose absence means “older server” behavior, test that the T3 client degrades safely rather than relying on undocumented fallback semantics.

**Warning signs:** Descriptor values are all `true`; no tests map capability names to server handlers; T3 presents filesystem, terminal, source-control, provider-management, or lifecycle UI for handlers that do not exist; unknown capability fields are swallowed without compatibility tests.

**Phase to address:** **Proposed Phase 1 — Protocol compatibility and T3-client smoke test** for the initial allowlist; **Proposed Phase 3 — Provider integration** for provider capability claims; **Proposed Phase 4 — Project/filesystem feasibility** before exposing project capabilities.

---

### Pitfall 4: Using isolate-local randomness as stable environment identity

**What goes wrong:** `environmentId` is generated when the module loads or per request. A restart, deployment, hot reload, or routing to a different isolate creates a new identity. Conversely, two logical environments may share an ID and become indistinguishable in T3. Identity churn can orphan pairings and saved connections; identity collision can route operations to the wrong instance.

**Why it happens:** The current Worker already uses an isolate `instanceId` for diagnostics, and a random UUID appears to solve uniqueness. It does not provide durable identity across isolate replacement or a stable identity across requests.

**How to avoid:** Separate diagnostic isolate-instance identity from T3 environment identity. For a constrained local demonstration, provision a distinct, explicit stable ID per Worker deployment/configuration and reject missing or duplicate IDs at startup. For durable deployments, persist identity and pairing/session state in a store with explicit consistency semantics. Do not infer identity from hostnames, request headers, or the current isolate. Add tests proving each of two Worker instances remains distinct through concurrent requests and process restart.

**Warning signs:** Descriptor IDs change between calls; IDs derive from a module-scope UUID; two local Workers use the same Wrangler vars; T3 creates duplicate entries after reload; a restart requires pairing again without an intentional reset.

**Phase to address:** **Proposed Phase 1 — Protocol compatibility and T3-client smoke test**, before pairing. The two-instance acceptance gate belongs here, not as a final screenshot-only task.

---

### Pitfall 5: Implementing pairing as a static bearer token or a non-atomic in-memory map

**What goes wrong:** The Worker accepts an indefinitely reusable URL token, does not scope or expire the grant, allows the same one-time code to be redeemed twice, or loses sessions/revocations unpredictably. T3’s current contract includes pairing credentials, expiry and scope data, a token-exchange flow, session methods, revocation operations, optional DPoP-bound access tokens, and websocket tickets. The official server implementation consumes one-time grants and persists pairing-link state. A token string that merely gets past a local guard is not equivalent to this security and lifecycle contract.

**Why it happens:** A simple token makes the first smoke test easy, while the project’s current service has no durable state. Concurrency and replay behavior are invisible in a single-request happy-path demo.

**How to avoid:** Implement only the bootstrap/session methods actually needed by the supported T3 client, and explicitly document unsupported auth policies. Use cryptographically strong, expiring, single-use credentials; scope each grant minimally; make redemption atomic; validate DPoP proofs and replay protections if claiming DPoP support; support revocation if the descriptor/client flow exposes it. Never place the reusable bearer value in a URL, logs, or returned diagnostics. If state is memory-only, label pairing as a local, restart-volatile demo and test the replay/restart consequences; do not represent it as durable remote auth.

**Warning signs:** Pairing token has no expiry or one-time consume; all sessions share a hard-coded token; credential is accepted on unprotected routes; scope checks are absent; worker restart silently clears grants but the environment still claims old sessions; the same credential authorizes two clients unexpectedly.

**Phase to address:** **Proposed Phase 2 — Pairing, scoped auth, and session lifecycle.** It depends on Phase 1’s stable identity and exact client contract.

---

### Pitfall 6: Assuming Workers globals or a WebSocket make orchestration state durable

**What goes wrong:** A live T3 connection appears to work while one isolate serves it, but reconnect, runtime update, eviction, deployment, or a request routed to another isolate loses threads, pairing state, provider configuration, or job progress. Cloudflare documents that isolates are not necessarily long-lived, global state is not a reliable store, and WebSockets can be disconnected during runtime updates or earlier after crashes/shutdowns. WebSocket support is a transport capability, not a durable session database or process supervisor.

**Why it happens:** Local `wrangler dev` often reuses one isolate and makes a module-level `Map` feel like a server. A successful upgrade response gets mistaken for a supported long-lived environment lifecycle.

**How to avoid:** Make every reconnect restore state from an explicit source; test disconnect/reconnect, isolate replacement, and simultaneous requests. Use durable storage and coordination (for example, an appropriate Cloudflare binding) if the product must preserve sessions, pairing grants, provider settings, project state, or background work. That would change the current no-durable-state constraint and must be an explicit milestone decision. Until then, scope the Worker to stateless/request-scoped operations and state that a live socket is best-effort.

**Warning signs:** Critical state exists only in module globals; reconnect starts a blank environment; accepted sockets outlive their associated data; tests pass only when requests hit one `wrangler dev` instance; runtime restarts have no recovery contract.

**Phase to address:** **Proposed Phase 2 — Pairing, scoped auth, and session lifecycle** for auth/session recovery; **Proposed Phase 4 — Project/filesystem feasibility** for persisted project state. Revisit as a gate before any hosted or multi-user claim.

---

### Pitfall 7: Treating T3 project paths as the current request-local VFS

**What goes wrong:** A T3 project’s `workspaceRoot` or absolute host path is accepted, but the Worker cannot open it; files written through the existing `/agent/shell` request VFS disappear after the request and are not the project filesystem T3 clients expect. T3’s public contracts describe project roots and file operations using workspace/host paths, while Cloudflare’s optional `node:fs` support is a virtual filesystem, not host disk: bundled files are read-only and `/tmp` is memory-only and request-scoped. This project also deliberately sets both `no_nodejs_compat` flags, so it cannot use even that Worker VFS today.

**Why it happens:** The word “filesystem” is used for both the app’s in-memory code map and an environment’s real project workspace. Enabling Node compatibility is mistaken for granting access to the machine’s disk.

**How to avoid:** Do not advertise filesystem or project-workspace capabilities using the current request VFS. Decide explicitly whether v12 is protocol-only (no usable project filesystem), whether a durable virtual project backend is in scope, or whether the project needs a separate runtime with real filesystem access. If using a remote backing store, design path normalization, per-project authorization, consistency, size bounds, and binary-file semantics first. Never pass arbitrary T3 host paths to the Worker as though they identify local disk.

**Warning signs:** `workspaceRoot` is a fake path; `readFile` returns contents only if a previous operation in the same request wrote them; paths leak between users; the descriptor claims repository identity or file support without a backing source; flipping `nodejs_compat` is proposed as the whole fix.

**Phase to address:** **Proposed Phase 4 — Project/filesystem feasibility and backing-store decision.** This is a scope gate: without a filesystem/persistence decision, omit project and filesystem capabilities and keep those features out of the acceptance claim.

---

### Pitfall 8: Confusing T3 provider setup with Cloudflare Worker secret configuration

**What goes wrong:** The T3 app appears to add a provider, but credentials are either not available to the Worker’s LLM provider seam or are copied into an ordinary JSON setting, logs, a pairing URL, or globally shared process configuration. T3’s settings contract allows secret-valued settings and references resolved by a secret provider; Cloudflare Worker secrets are deployment-level bindings configured outside request payloads. These are separate security/configuration systems. The current agent loop uses a mock by default and an opt-in OpenAI-compatible provider through environment configuration; it has no T3-native settings or secret store today.

**Why it happens:** Both systems call values “secrets,” leading developers to assume a Worker binding automatically implements T3’s editable provider settings or that T3’s provider UI automatically injects credentials into a stateless Worker.

**How to avoid:** Define the supported provider flow narrowly: (a) demo provider selection/configuration with the deterministic mock and no key; (b) per-deployment Worker secret for a real provider, configured out of band; or (c) a deliberately designed T3-to-Worker secret-reference boundary backed by secure storage. Do not claim option (c) unless reference resolution, encryption/redaction, tenant isolation, updates, and revocation actually work. Never accept or log raw credentials in normal provider JSON. Construct provider clients from request-scoped/current bindings, not stale module-global copies; Cloudflare warns that bindings may change while isolates are reused.

**Warning signs:** Provider settings are only labels; the UI writes an API key to a regular `vars` field; a T3 secret reference is forwarded unresolved; one Worker-wide key is used for all T3 users without explicit consent; changing a binding leaves an old client alive; successful mock config is reported as a successful real provider call.

**Phase to address:** **Proposed Phase 3 — T3-facing provider configuration and secrets.** Prove the mock path first; real provider execution is a separately gated test requiring valid provider credentials.

---

### Pitfall 9: Overpromising WebSocket, HTTP, or long-running execution compatibility

**What goes wrong:** The implementation assumes a conventional Node server (`listen`, raw sockets, process signals), treats a websocket upgrade as a Node `ws` server, buffers arbitrarily large events, or assumes an agent run can continue after the client disconnects. Workerd uses the Fetch/Response model; Cloudflare provides `WebSocketPair` for accepted server connections, but message size is limited to 32 MiB and connections may be terminated on runtime updates/crashes. The current config excludes Node compatibility, and the QuickJS guest sandbox is synchronous CPU work inside a request, not an independent daemon.

**Why it happens:** T3’s desktop/server implementation runs as a long-lived host process. Translating its transport shape without translating its lifecycle, limits, and backpressure assumptions makes a Worker adapter look complete until real traffic arrives.

**How to avoid:** Implement the protocol with Worker-native `fetch`/`Response` and documented `WebSocketPair` APIs only. Define reconnect behavior, heartbeats, close handling, idempotent retries, event size limits, and bounded buffering. Keep agent runs request-bounded and return an explicit timeout/partial status on interruption; do not promise background continuation without durable job state and a suitable execution mechanism. Keep QuickJS entirely as the existing guest sandbox and preserve the no-host-eval boundary.

**Warning signs:** Node server packages or `node:net`/`child_process` imports are added; websocket state lives in a global without reconnect tests; large project or transcript payloads are buffered unbounded; client disconnect causes silent partial success; a synchronous run outlasts the request/resource budget.

**Phase to address:** **Proposed Phase 1 — Protocol compatibility and T3-client smoke test** for the minimum HTTP/WS transport; **Proposed Phase 5 — Lifecycle and resilience acceptance** for reconnect, failure, and resource-bound tests, if a separate phase is warranted.

---

### Pitfall 10: Calling a locally simulated connection an accepted T3 integration

**What goes wrong:** Two Wrangler ports return different descriptors, or a mock client connects twice, and the milestone is marked accepted even though no actual T3 Code app/runtime discovered or paired with either Worker. The stated v12 acceptance is two actual T3-connected isolate instances plus provider addition. Existing automated tests exercise the Worker under workerd, not the T3 application’s environment discovery, pairing UI, protocol client, provider screen, or credential flow.

**Why it happens:** Local protocol unit tests are repeatable and easy to screenshot. A simulated consumer can be made to agree with the implementer’s own assumptions, so it does not detect T3 client expectations or unsupported authentication.

**How to avoid:** Make a real T3 app/runtime compatibility test an explicit acceptance prerequisite. Record the T3 build/commit, connect two independently configured Worker instances at the same time, verify both are listed with distinct stable environment IDs, complete actual pairing/auth, and exercise the provider-add path from T3. Keep the local fake-client test as a fast contract test, not the acceptance test. If the T3 app/runtime cannot be installed or invoked in the phase environment, mark this criterion blocked/unverified rather than passed.

**Warning signs:** Screenshots show only the Worker dashboard or hand-authored HTML; tests use only `curl`; T3’s actual app never appears in the test plan; the two instances are served by one Worker ID with per-request labels; a successful health check is described as a pairing.

**Phase to address:** **Proposed Phase 1 — Protocol compatibility and T3-client smoke test** as an early feasibility gate, then **Proposed Phase 5 — Two-instance/provider acceptance** for the final evidence.

---

### Pitfall 11: Mistaking a mock provider path for usable provider addition

**What goes wrong:** A user can select “mock” in a test screen, but the supported-provider catalog, settings validation, provider selection, credentials boundary, and agent-loop invocation in T3 do not align. Or, the integration claims real model support when no provider credential is present and only the mock path was executed.

**Why it happens:** A provider selector can be implemented without connecting its configuration to the existing `AgentProvider` seam. Tests with the deterministic mock prove the loop, not the external provider setup or secret handling.

**How to avoid:** Wire one supported provider configuration through the real T3-facing flow into the existing provider interface and run one deterministic no-key test. Label the mock as mock. Add a separate opt-in real-provider smoke test that checks binding presence, performs one bounded request, redacts the key from errors/telemetry, and is skipped—not falsely passed—when no valid credential is supplied.

**Warning signs:** Provider appears in a list but cannot drive `/agent/run`; config is stored but ignored by the provider factory; missing key falls back silently to mock; no negative test asserts that key material is absent from response bodies and logs.

**Phase to address:** **Proposed Phase 3 — T3-facing provider configuration and secrets.**

---

### Pitfall 12: Treating local workerd success as a production resource guarantee

**What goes wrong:** The environment protocol passes locally, but deployed requests hit CPU/memory limits, concurrent socket/state contention, or Worker restarts. Cloudflare documents plan-dependent CPU limits, a 128 MB isolate memory limit, and isolate eviction/replacement; local `wrangler dev` is useful for real workerd behavior but cannot validate Cloudflare account-specific deployment, public reachability, binding configuration, or production resource headroom. The existing TypeScript and QuickJS WASM workloads make this especially relevant.

**Why it happens:** Local tests share one machine and often omit the production account, network, CPU plan, and concurrent load conditions. A slow agent loop may be limited by CPU even when its asynchronous provider fetch is mostly waiting.

**How to avoid:** Keep the v12 gate local and honest if no Cloudflare account is available. Add bounded request sizes, iterations, deadlines, and concurrency; measure actual CPU/wall time and memory around the integration path. Test simultaneous T3 connections locally and provide a separate deployment checklist for CPU limits, secrets, TLS/reachability, and reconnect behavior. Do not claim production reliability from local tests.

**Warning signs:** Unlimited request body parsing; no configured run/iteration budget; synchronous QuickJS and repeated typechecks tested only on tiny fixtures; no resource telemetry; a production deployment claim despite absent account or credentials.

**Phase to address:** **Proposed Phase 5 — Two-instance/provider acceptance and resource-bound verification.** Production deployment remains outside the current project constraints.

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|---|---|---|---|
| Random ID per isolate boot | Easy unique descriptor in one request | T3 sees phantom environments on restart; identity cannot anchor pairings | Never for advertised T3 identity |
| Copy upstream server’s entire capability map | UI looks feature-rich | Unsupported operations fail and compatibility becomes dishonest | Never |
| In-memory pairing/session store | No binding or database setup | Replay/revocation/restart semantics are weak; no continuity across isolates | Only a clearly labeled local throwaway demonstration |
| Treat request VFS as project storage | Reuses existing agent-shell code | Files disappear after request and do not represent T3 workspace paths | Only for a test fixture scoped to that request |
| Put provider key in normal JSON settings or query string | Fast UI demo | Credential leakage through logs, traces, URLs, and responses | Never |
| Treat T3 `main` as a stable protocol spec | No need to pin a dependency | Source drift silently changes schemas and capability semantics | Acceptable only for initial research; not for compatibility claims |
| Make a mock client the only E2E test | Fast, deterministic CI | It cannot verify T3’s actual pairing, identity, or provider UI | Keep as a unit/contract test, never sole acceptance evidence |
| Enable Node compatibility to get a filesystem | Makes some packages import | Does not provide a host project filesystem; current deployment explicitly opts out | Only after a separate compatibility decision, and not as persistence |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|---|---|---|
| T3 environment discovery | Assume `/healthz` or an MCP endpoint is discovery | Serve and contract-test the descriptor at the well-known T3 environment path using the target client’s schema |
| Protocol compatibility | Confuse T3 app build version with orchestration protocol | Advertise both separately; use the protocol version/header expected by the pinned client |
| Capabilities | Copy a native server’s descriptor | Expose only tested, implemented capabilities; omit unsupported optional capabilities |
| Pairing and auth | Reusable static bearer token, no expiry/scope/replay controls | Implement the target T3 pairing exchange, expiration, scoped session, renewal and revocation semantics or clearly label a local-only subset |
| WebSockets | Assume Node `ws` or permanent connections | Use Worker-native `WebSocketPair`; support reconnects, size bounds and runtime termination |
| Project files | Map `workspaceRoot` to `/tmp` or the request VFS | Do not advertise filesystem/project operations without a deliberate, isolated backing store |
| Provider credentials | Assume T3 secret references equal Cloudflare bindings | Define the handoff explicitly; keep Worker bindings out of ordinary settings/logging and prove redaction |
| Two instances | Start one Worker twice but give both the same descriptor ID | Provision distinct stable environment IDs and verify concurrently through actual T3 |
| T3 Connect | Assume any reachable Worker URL is already a T3 Connect environment | Direct/pairing and T3 Connect are distinct access paths; T3 Connect requires its own account/tunnel setup |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|---|---|---|---|
| Running the full typecheck/QuickJS loop as one unbounded request | High CPU, timeouts, client disconnects, opaque Worker limit errors | Bound source/input bytes, iterations, sync execution deadline and output; measure CPU rather than wall time alone | On inputs or concurrency beyond the tested fixture; Cloudflare CPU allowance is plan/config dependent |
| Buffering full project trees, transcripts, or WS events | Memory spikes or abrupt isolate replacement | Paginate/snapshot, cap each message, stream where contract permits, and avoid pretending project files fit in one request | As payload approaches Worker/isolate budgets; a Worker WebSocket message over 32 MiB is closed |
| Keeping all sessions and T3 state in isolate globals | Works in one local session; state disappears on another isolate or restart | Durable shared backend or explicitly stateless operations | Any isolate eviction, runtime update, cross-isolate routing, or concurrent multi-instance run |
| Holding WebSockets as the sole lifecycle mechanism | Stale environment shown as connected; in-progress runs disappear on reconnect | Client reconnect and state restoration; keep durable task state outside the socket | Runtime deployment/update, crash, or loss of the client connection |

## Security Mistakes

| Mistake | Risk | Prevention |
|---|---|---|
| Pairing credentials never expire or can be redeemed repeatedly | Unauthorized long-lived access and replay | Use expiring, single-use grants with scope checks and atomic consumption |
| Trusting environment IDs or caller-supplied scope claims | Cross-environment confusion or privilege escalation | Bind auth state to the server’s configured identity; derive scope only from verified server-side grant/session |
| Logging pairing token, DPoP proof, or provider secret | Credential compromise via traces, errors, or screenshots | Redact at ingestion and logging boundaries; assert secret absence in tests and captured logs |
| Accepting unbounded absolute paths as T3 project roots | Path confusion and cross-project data exposure if a backing store is later added | No filesystem capability today; if introduced, canonicalize, enforce root containment, and authorize per project |
| Sharing one Worker provider key among multiple T3 users without a product decision | Unintended cost attribution and tenant leakage | Make provider ownership explicit; use least privilege and per-tenant isolated secret storage if multi-user operation is intended |
| Assuming the QuickJS guest sandbox isolates the Environment server | Confused-deputy access: server endpoints can still expose capabilities to an authenticated caller | Keep guest code in QuickJS; separately authorize every server operation and never expose host credentials/functions to guest code |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---|---|---|
| Show all native T3 actions despite implementing only agent-run endpoints | User sees controls that fail or mislead | Capability-driven UI; explain unsupported operations plainly |
| Environment silently changes identity after restart | Duplicate environment entries and repeated setup | Stable configured identity; show instance restart separately from environment identity |
| Pairing failure shown as generic 500 | User cannot distinguish expired token, unsupported scope, or server error | Return protocol-shaped auth errors with safe, actionable messages and trace IDs |
| Provider listed as configured although key is missing or unavailable | User starts work expecting a real model but gets an error or silent mock | Show mock versus real provider explicitly; validate configuration before offering it |
| Disconnected WS looks like a working environment | User believes queued work is running when the request ended | Surface connection health and run state; distinguish best-effort socket from durable job |
| Project selected but files cannot persist | Agent edits vanish between requests | Do not show project/workspace support until persistence and file semantics exist |

## "Looks Done But Isn't" Checklist

- [ ] **Protocol discovery:** T3 Code’s actual client decodes `/.well-known/t3/environment`; do not count a Worker health check.
- [ ] **Version compatibility:** The exact supported T3 build/commit, descriptor version, and required protocol header are recorded and tested.
- [ ] **Capabilities:** Every advertised capability has an exercised handler; unsupported filesystem, terminal, source control, or provider operations are omitted.
- [ ] **Identity:** Two configured instances have distinct stable environment IDs across repeated requests and restart/reload.
- [ ] **Pairing:** Actual T3 pairing consumes an expiring grant once, enforces scope, yields a usable session, and handles revocation/restart behavior honestly.
- [ ] **HTTP and live transport:** Authenticated HTTP calls and the target T3 websocket flow work; reconnect after socket loss is tested.
- [ ] **Provider addition:** T3-facing provider selection reaches the existing provider seam; mock and real-key cases are reported separately.
- [ ] **Secret boundary:** API keys and pairing credentials do not appear in responses, logs, traces, URLs, or screenshots.
- [ ] **Project filesystem:** No project/file capability is claimed while project data exists only in a request-local VFS.
- [ ] **Sandbox boundary:** Guest execution remains QuickJS WASM; no host eval, host process execution, or accidental filesystem bridge is added.
- [ ] **Actual acceptance:** Two actual T3-connected Worker instances and the provider-add path are demonstrated from the T3 app/runtime, not only a mock client.
- [ ] **External prerequisites:** If T3 app/runtime, T3 auth/pairing credentials, or real provider credentials are absent, the affected acceptance item is explicitly marked blocked or unverified.

## Requirements That Need External Runtime or Credentials

These are not verifiable from the existing repository’s Worker-only tests:

1. **Actual T3 connection and two-environment UI evidence:** Requires a runnable T3 Code app/runtime build that can add/pair remote environments. Without it, a protocol fixture or locally authored client is only a contract approximation.
2. **Real pairing/auth behavior:** Requires the target T3 client to issue/use its pairing and session flow. T3 Connect specifically also requires its account/tunnel infrastructure and credentials; it is not equivalent to making a local Worker URL reachable.
3. **Real LLM provider execution:** Requires a valid provider API credential configured through the intended secure path. The default mock can verify selection and the agent loop, not external provider authentication or a billable completion.
4. **Durable identities, pairing, provider settings, and projects:** Cannot be delivered across isolate replacement under the current no-durable-state constraint. A configured ID can distinguish two local instances for a demo, but it does not provide persistent pairing/session or project storage.
5. **Real host project filesystem:** Cannot be supplied by the existing Worker configuration. The Worker has no host filesystem and explicitly disables Node compatibility; even Cloudflare’s optional Node filesystem is a memory VFS with request-scoped temporary files, not host disk.
6. **Production/T3 Connect reachability:** Requires deployment/account configuration and actual external reachability. Local `wrangler dev` proves workerd behavior, not a production Cloudflare deployment or T3 Connect tunnel.

If these dependencies are unavailable, preserve the acceptance distinction: **protocol-shaped local smoke test = partial verification; two instances paired in actual T3 with provider addition = not verified.**

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---|---|---|
| Protocol version or schema drift | MEDIUM | Pin the T3 release/commit; diff its contract files; update descriptor/routes/fixtures together; rerun the actual client smoke test |
| Duplicate/changing environment IDs | MEDIUM | Stop presenting the stale IDs; provision distinct stable config IDs; remove duplicate entries in T3; re-pair only after verifying identity |
| Over-advertised capability | LOW–MEDIUM | Remove the capability from descriptor immediately; hide the corresponding T3 action; add a capability-to-handler contract test |
| Pairing/session replay or data loss | HIGH | Revoke affected credentials if possible; disable pairing until atomic expiry/scope/session handling is implemented; invalidate any ephemeral-only acceptance claim |
| Project files vanish or cross request boundaries | HIGH | Disable project/filesystem capability; preserve only explicitly request-scoped shell behavior; decide on a persistent isolated backing store before re-enabling |
| Provider key leaked or incorrectly stored | HIGH | Rotate the exposed key; remove it from logs/traces/screenshots and history; move to a secret binding or designed secret reference; add redaction tests |
| WebSocket disconnect interrupts work | MEDIUM | Return explicit interrupted status; make clients reconnect and re-read state; avoid automatic duplicate execution without idempotency |
| Mock-only provider accepted as real | LOW–MEDIUM | Correct the verification record; add a real credential-backed smoke run when available; keep missing credentials as “not run,” not success |
| Fake T3 client mistaken for acceptance | MEDIUM | Re-run with pinned actual T3 app/runtime; record build and screenshots; mark prior result as contract test only |

## Pitfall-to-Phase Mapping

The roadmap currently has zero defined phases, so these names are proposed owners for planning:

| Pitfall | Prevention Phase | Verification |
|---|---|---|
| Generic endpoint mistaken for T3 Environment (1) | Phase 1 — Protocol compatibility and T3-client smoke test | Actual T3 client discovers, decodes, authenticates to, and calls the Worker |
| Protocol/release drift (2) | Phase 1 — Protocol compatibility and T3-client smoke test | Pinned T3 build/commit, descriptor/header schema tests, explicit mismatch response |
| False capability claims (3) | Phase 1 — Protocol compatibility and T3-client smoke test; Phase 3/4 for their domains | Each advertised capability maps to a passing real handler test |
| Unstable or shared environment identity (4) | Phase 1 — Protocol compatibility and T3-client smoke test | Two instances remain distinct through concurrent requests and reload |
| Insecure or volatile pairing state (5) | Phase 2 — Pairing, scoped auth, and session lifecycle | Expiry, scope, replay, DPoP (if claimed), revocation, restart and reconnect tests |
| Worker globals/socket treated as durable (6) | Phase 2 — Pairing, scoped auth, and session lifecycle; Phase 4 for projects | Reconnect/isolate-replacement tests; explicit durable-storage decision |
| Request VFS mistaken for T3 project disk (7) | Phase 4 — Project/filesystem feasibility and backing-store decision | No unsupported filesystem flags; if storage added, cross-request/project isolation and persistence tests |
| Provider configuration/secret mismatch (8) | Phase 3 — T3-facing provider configuration and secrets | T3-selected mock reaches provider seam; real credential path is redacted and tested only when key exists |
| HTTP/WS/resource assumptions (9, 12) | Phase 1 for transport; Phase 5 — Two-instance/provider acceptance and resilience | Worker-native transport, reconnect/size/budget tests under concurrent workerd requests |
| Simulated test accepted as actual integration (10) | Phase 1 early gate and Phase 5 final acceptance | Evidence from pinned actual T3 app/runtime shows two connected IDs and provider addition |
| Mock provider mistaken for real provider (11) | Phase 3 — T3-facing provider configuration and secrets | Separate no-key mock test and credential-gated real-provider test |

## Sources

First-party sources below were fetched/read on 2026-11-09. T3 GitHub `main` is mutable; confirm every contract against the exact T3 build chosen for implementation. The classifier assigned LOW to webfetch findings, so source links identify what was inspected but do not substitute for the missing actual-app interoperability test.

### T3 Code official repository and documentation

- [Environment protocol, version, descriptor, capability schema](https://github.com/pingdotgg/t3code/blob/main/packages/contracts/src/environment.ts) — protocol version 2 and descriptor/capability shapes; **LOW classifier confidence; upstream-main snapshot**.
- [Environment HTTP API contracts](https://github.com/pingdotgg/t3code/blob/main/packages/contracts/src/environmentHttp.ts) — well-known descriptor, auth/session/pairing, websocket ticket, orchestration snapshots, and project routes; **LOW classifier confidence; upstream-main snapshot**.
- [Auth and pairing schemas](https://github.com/pingdotgg/t3code/blob/main/packages/contracts/src/auth.ts) — scopes, bootstrap/session methods, access tokens, pairing and revocation shapes; **LOW classifier confidence; upstream-main snapshot**.
- [Environment identity and descriptor construction](https://github.com/pingdotgg/t3code/blob/main/apps/server/src/environment/ServerEnvironment.ts) — stable ID is loaded/persisted; capability descriptor construction; **LOW classifier confidence; upstream-main snapshot**.
- [Pairing grant store](https://github.com/pingdotgg/t3code/blob/main/apps/server/src/auth/PairingGrantStore.ts) — grant expiry/consumption and persistence integration; **LOW classifier confidence; upstream-main snapshot**.
- [Remote client auth behavior](https://github.com/pingdotgg/t3code/blob/main/packages/client-runtime/src/state/environmentHttpAuth.ts) — bearer/DPoP request headers and access-token renewal behavior; **LOW classifier confidence; upstream-main snapshot**.
- [T3 project contracts](https://github.com/pingdotgg/t3code/blob/main/packages/contracts/src/project.ts) and [filesystem contracts](https://github.com/pingdotgg/t3code/blob/main/packages/contracts/src/filesystem.ts) — workspace paths and file/list/search schemas; **LOW classifier confidence; upstream-main snapshot**.
- [T3 secret-valued settings contract](https://github.com/pingdotgg/t3code/blob/main/packages/contracts/src/settingsSecretValue.ts) and [secret reference schema](https://github.com/pingdotgg/t3code/blob/main/packages/contracts/src/secretReference.ts) — secret literals/references and resolution expectations; **LOW classifier confidence; upstream-main snapshot**.
- [T3 remote access guide](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md) — pairing, direct routes, T3 Connect, and hosted-app requirements; **LOW classifier confidence; documentation snapshot**.
- [T3 Connect troubleshooting](https://github.com/pingdotgg/t3code/blob/main/docs/user/t3-connect-troubleshooting.md) — account/tunnel/network prerequisites and credential errors; **LOW classifier confidence; documentation snapshot**.

### Cloudflare official documentation

- [Workers WebSockets](https://developers.cloudflare.com/workers/runtime-apis/websockets/) — `WebSocketPair`, accepted server sockets, message limit and connection lifetime/reconnect guidance; official source, classifier LOW.
- [Workers Node.js compatibility](https://developers.cloudflare.com/workers/runtime-apis/nodejs/) — compatibility flags and partial/stub Node APIs; official source, classifier LOW.
- [Workers `node:fs` virtual filesystem](https://developers.cloudflare.com/workers/runtime-apis/nodejs/fs/) — memory-backed `/bundle` and request-scoped `/tmp`, not host disk; official source, classifier LOW.
- [How Workers works](https://developers.cloudflare.com/workers/reference/how-workers-works/) — isolate eviction, distributed request routing, and guidance against relying on mutable globals; official source, classifier LOW.
- [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) — per-plan CPU and memory constraints, request duration and runtime updates; official source, classifier LOW.
- [Workers secrets](https://developers.cloudflare.com/workers/configuration/secrets/) — deployment-bound secret values and local/deployed configuration; official source, classifier LOW.
- [Worker bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) — bindings as explicit capabilities and warning about stale module-global clients after binding changes; official source, classifier LOW.

---
*Pitfalls research for: iso-agents milestone v12 — T3 Environment integration*  
*Researched: 2026-11-09*
