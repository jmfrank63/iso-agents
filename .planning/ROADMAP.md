# Roadmap: iso-agents

## Milestones

- ✅ **v1 — Core agent loop** — Phases 1–4 (completed; details retained in project history)
- ✅ **v2 — tsc-rs and agent shell** — Phase 5 (completed)
- ✅ **v11 — Workerd hardening** — Phases 1–10 completed; phase artifacts archived in [milestones/v11-phases/](milestones/v11-phases/)
- 🚧 **v12 — T3 Environment integration** — Phases 11–14 (in progress)

## Overview

v12 makes the existing stateless workerd agent available as an actual native T3 Environment: discoverable by a pinned T3 Code client, authenticated over its supported HTTP and WebSocket protocol, able to run one real T3 project/thread/task flow, and configurable with multiple supported provider instances through the T3-facing path. The milestone ends only when two independently identified workerd-backed environments are connected concurrently in the actual T3 app, each runs a task, provider configuration is exercised, and evidence is captured from that app. T3 research is explicitly **LOW confidence and unverified against a live client**; therefore all adapter implementation is gated on first pinning and validating the exact runnable T3 client build and its protocol behavior. A contract fixture or local mock can support development but cannot clear the compatibility gate or count as acceptance.

**Constraints:** Keep execution in local `wrangler dev` / real workerd, retain the QuickJS-WASM guest boundary and no-host-`eval` invariant, and require no paid Cloudflare services. Do not substitute MCP, the existing REST routes, a locally invented protocol client, or a fake HTML dashboard for the native T3 application. Do not advertise filesystem, shell, Git, worktree, persistence, or lifecycle features that are not implemented. T3 Connect/public deployment and Cloudflare Durable Objects/KV are outside this local milestone.

**Granularity:** coarse — 4 phases. **Requirements:** all 8 v12 requirements map once below; plans are TBD until phase planning.

## Phases

- [ ] **Phase 11: T3 Client Compatibility Gate & Discovery** - Pin and verify the actual target client/protocol before T3 adapter implementation; deliver real descriptor discovery and stable identity.
- [ ] **Phase 12: Pairing, Auth & Truthful Native Transport** - Establish authenticated T3 HTTP/WebSocket sessions and expose only safe, implemented capabilities.
- [ ] **Phase 13: T3 Task Flow & Provider Instances** - Run the supported workerd task flow and add/configure multiple providers through the actual T3-facing path.
- [ ] **Phase 14: Dual-Environment T3 Acceptance** - Connect two distinct workerd environments concurrently in T3 and capture real end-to-end evidence.

## Phase Details

### Phase 11: T3 Client Compatibility Gate & Discovery
**Goal**: Prove compatibility with the exact runnable T3 Code client before protocol implementation begins, then make a workerd-backed Environment discoverable with a stable identity and truthful versioned descriptor.
**Depends on**: Phase 10 (v11 complete; artifacts archived)
**Requirements**: T3ENV-01
**Success Criteria** (what must be TRUE):
  1. Before any T3 adapter implementation begins, the runnable T3 Code app/build and source revision are pinned, the exact Environment/orchestration protocol version is recorded, and its actual descriptor, startup, and required transport behavior are verified from that build. Research's T3 Code v0.1.7 / protocol 2 is only a candidate until this check succeeds.
  2. The actual T3 client independently discovers and accepts each configured workerd-backed Environment through the supported versioned descriptor; each descriptor carries its own stable environment ID and label, the pinned protocol version, and only truthful capabilities. A curl check or locally written mock client alone does not pass.
  3. Repeated discovery and a local Worker restart preserve each configured Environment identity, and the two configured IDs remain distinct; isolate-generated diagnostic IDs are not presented as Environment IDs.
  4. If the actual app/build or its compatibility cannot be verified, this phase is marked **Blocked**, Phase 11 implementation stops at the gate, and Phases 12–14 do not start; no protocol mock is treated as a pass.
**Plans**: TBD
**Research flag**: yes — exact T3 app/build and client-to-environment compatibility remain unverified.
**External prerequisites / blocker**: A runnable actual T3 Code client/build that can connect directly to local workerd is required. If it is unavailable, record the missing build/access and block implementation rather than inferring compatibility from mutable upstream sources or local fixtures.
**Current status**: Blocked (2026-11-09). The pinned v0.1.7 ARM64 release was verified, but this host cannot launch the actual Electron client securely: it has no display/Xvfb, unprivileged user namespaces are disabled, and the extracted sandbox helper is not root-owned/setuid. No T3 compatibility or discovery claim is made. See [Phase 11 context](phases/11-t3-client-compatibility-gate-discovery/11-CONTEXT.md).

### Phase 12: Pairing, Auth & Truthful Native Transport
**Goal**: Let the pinned T3 client pair with the Environment and establish scoped authenticated HTTP and WebSocket RPC sessions without expanding the Worker execution or capability boundary.
**Depends on**: Phase 11
**Requirements**: T3ENV-02, T3ENV-05
**Success Criteria** (what must be TRUE):
  1. A user completes the pinned client's real pairing/session flow and can make an authorized HTTP request with the scope granted to that Environment; invalid, expired, or out-of-scope credentials are rejected.
  2. The same client completes its authenticated WebSocket RPC startup sequence and can exchange a supported request/response; an HTTP 101 response or a local protocol fixture alone is not evidence of RPC compatibility.
  3. Descriptors, ordinary responses/settings, transcripts, and logs contain no pairing credentials, session tokens, or provider secrets; unsupported filesystem, shell, Git, worktree, persistence, and lifecycle operations are absent or rejected.
  4. Guest code continues to execute only in the existing QuickJS-WASM boundary, with no host `eval`/`new Function` or host execution path introduced.
**Plans**: TBD
**Research flag**: yes — confirm the pinned client's pairing/session, WebSocket ticket, authorization, and reconnect behavior.
**External prerequisites / blocker**: Requires Phase 11's runnable pinned T3 client and successful compatibility gate. Keep the demo local; no paid Cloudflare account, production deployment, or T3 Connect relay is assumed.

### Phase 13: T3 Task Flow & Provider Instances
**Goal**: Give a T3 user one honest native project/thread/task path into the existing agent loop and a genuine T3-facing way to add, configure, select, and remove multiple supported provider instances.
**Depends on**: Phase 12
**Requirements**: T3ENV-03, PROV-01, PROV-02
**Success Criteria** (what must be TRUE):
  1. From the actual T3 client, a user can select the supported project/thread/task flow, submit a task, and see the Worker's real terminal status and transcript; the task is not a REST-only or mock-client demonstration.
  2. Through the actual T3-facing provider flow, a user can add, configure, select, and remove multiple explicitly supported provider instances, and the selected instance reaches the corresponding Environment's `LlmProvider` seam for that run.
  3. The deterministic mock remains the credential-free default. Configured OpenAI-compatible provider instances make a real bounded provider call when valid user credentials are available; missing credentials are reported as blocked/unverified, not represented by a mock success.
  4. Provider credentials remain secret across T3 settings, Environment responses, logs, and transcripts, and one Environment's provider selection/configuration cannot affect another Environment.
  5. The supported project/task path makes no claim that the request-scoped VFS is a durable project checkout and exposes no unsupported filesystem or host-shell capabilities.
**Plans**: TBD
**Research flag**: yes — T3 provider-driver/extension registration and secret/configuration handoff must be verified against the pinned client.
**UI hint**: yes
**External prerequisites / blocker**: Provider addition must use a supported actual T3-facing driver/extension and UI flow; if the pinned app requires a client-side driver or source integration, that work is in scope. A fake local dashboard or Worker-only environment-variable setting is not a substitute. A valid OpenAI-compatible API credential is required to verify real-provider execution; without it, PROV-02 remains unverified.

### Phase 14: Dual-Environment T3 Acceptance
**Goal**: Demonstrate the complete native integration with two separately configured workerd-backed Environments connected at the same time in the actual T3 client.
**Depends on**: Phase 13
**Requirements**: T3ENV-04, DEMO-01
**Success Criteria** (what must be TRUE):
  1. The actual T3 client shows two concurrently connected workerd-backed Environments with distinct stable IDs and labels; each routes to its own local Worker and keeps supported provider and any virtual/request-scoped project state isolated, without claiming durable workspace persistence.
  2. A user can run one task on each Environment through T3 and observe the correct Environment's real status/transcript and selected provider behavior, with no cross-instance state or provider leakage.
  3. A repeatable local end-to-end verification exercises both connections and the provider-configuration path using actual T3, local `wrangler dev` workerd, and no paid Cloudflare services; mock clients remain supplementary tests only.
  4. A screenshot captured from the actual T3 application's UI records the two connected Environments and the provider/task demonstration; a Worker-only page, hand-authored HTML, or fabricated UI screenshot does not count.
  5. The accepted run preserves the no-host-eval/QuickJS-WASM boundary and makes no production deployment or unsupported capability claim.
**Plans**: TBD
**Research flag**: yes — actual T3 UI access and dual-instance behavior are unverified and must be tested end to end.
**UI hint**: yes
**External prerequisites / blocker**: Requires an accessible runnable pinned T3 app, any supported T3 provider-driver integration from Phase 13, and (for the real OpenAI-compatible leg) a user-supplied valid API credential. Missing prerequisites mean the affected acceptance remains blocked/unverified; screenshots from mocks or a substitute UI cannot pass.

## Progress

**Execution Order:** Phase 11 compatibility gate → Phase 12 authenticated Environment → Phase 13 task/provider flow → Phase 14 actual dual-instance acceptance. A failed or unavailable Phase 11 gate blocks all later implementation.

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 11. T3 Client Compatibility Gate & Discovery | 0/TBD | Blocked | 2026-11-09 |
| 12. Pairing, Auth & Truthful Native Transport | 0/TBD | Not started | - |
| 13. T3 Task Flow & Provider Instances | 0/TBD | Not started | - |
| 14. Dual-Environment T3 Acceptance | 0/TBD | Not started | - |
