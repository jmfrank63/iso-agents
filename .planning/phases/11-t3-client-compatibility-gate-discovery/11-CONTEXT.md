# Phase 11: T3 Client Compatibility Gate & Discovery - Context

**Gathered:** 2026-11-09
**Status:** Blocked pending a runnable actual T3 Code client

<domain>
## Phase Boundary

Pin and verify the actual T3 Code client and its Environment protocol, then prove real descriptor discovery and stable identity for workerd-backed Environments. Do not implement an adapter or infer compatibility from fixtures unless the actual client gate passes.

</domain>

<decisions>
## Implementation Decisions

### Compatibility target
- Pin T3 Code v0.1.7, source tag commit `322f6544dfad0a3c8a0c8cbecf2c7f7874b14268`.
- The official ARM64 Debian release asset was downloaded and its SHA-256 verified as `94e0c9b3b5e9735f8570df6da1feb6f89dc9c0e1c842e8dfbd020e957345e0ca`.
- The exact client has not been run against the Worker; the release and source pin alone do not pass the compatibility gate.

### Safe execution boundary
- This host is Linux aarch64 without a display or Xvfb. Running the extracted Electron client as the unprivileged user fails because its Chromium sandbox cannot initialize: unprivileged user namespaces are disabled and the extracted SUID helper is not root-owned/setuid.
- Do not bypass the client sandbox with `--no-sandbox`, change system privileges, or claim client compatibility from static inspection.
- Keep Phases 12–14 blocked until the pinned actual T3 client can be run securely and can connect to workerd.

### the agent's Discretion
- Use only upstream protocol facts that are pinned to the release; any descriptor, authentication, and WebSocket details still require verification against the running client.

</decisions>

<code_context>
## Existing Code Insights

### Reusable Assets
- The Worker exposes `/agent/run`, `/agent/shell`, and `/typecheck`; `src/agent/provider.ts` has mock and OpenAI-compatible provider implementations.

### Established Patterns
- Worker code stays workerd-native, with generated guest code executed only in QuickJS-WASM and no host `eval`.
- Existing shell VFS and run store are request-scoped/in-memory and cannot be advertised as durable Environment state.

### Integration Points
- `src/index.ts` is the current Worker router. No T3 Environment descriptor, auth, or WebSocket RPC adapter exists.
- T3 protocol references and compatibility risks are documented in `.planning/research/`.

</code_context>

<specifics>
## Specific Ideas

The actual T3 application must discover and accept both configured Environments. A curl check, protocol fixture, MCP server, or substitute UI is not acceptance evidence.

</specifics>

<deferred>
## Deferred Ideas

Implementing the T3 adapter, pairing/auth, provider configuration, two concurrent instances, and the requested actual-client screenshot are deferred until the compatibility gate can be run on a host with a usable display and Chromium sandbox.

</deferred>
