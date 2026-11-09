---
gsd_state_version: "1.0"
milestone: v12
milestone_name: T3 Environment integration
current_phase_name: T3 Client Compatibility Gate & Discovery
status: blocked
last_updated: "2026-11-09T08:15:00Z"
last_activity: 2026-11-09
last_activity_desc: Phase 11 blocked because the pinned T3 client cannot run securely on this host
progress:
  total_phases: 4
  completed_phases: 0
  total_plans: 0
  completed_plans: 0
  percent: 0
---

# State: iso-agents

## Project Reference

See: [PROJECT.md](PROJECT.md) (updated 2026-11-09)

**Core value:** The full agent loop—generate → type-check in-isolate → execute in-sandbox → feed errors back → fix—runs end-to-end inside workerd with observable per-step timings.
**Current focus:** Phase 11 — T3 Client Compatibility Gate & Discovery (blocked).
**Milestone:** v12 — T3 Environment integration.

## Current Position

Phase: 11 of 14 (T3 Client Compatibility Gate & Discovery)
Plan: —
Status: Blocked before planning; actual T3 client compatibility is a hard prerequisite to implementation.
Last activity: 2026-11-09 — pinned T3 Code v0.1.7 release verified, but the client could not be launched securely on this host.

Progress: [░░░░░░░░░░] 0%

## Performance Metrics

No v12 plans completed yet. Previous phase artifacts (1–10) are archived at [milestones/v11-phases/](milestones/v11-phases/).

## Accumulated Context

### Decisions

- Research is LOW confidence and unverified against a live T3 client. T3 Code v0.1.7 / orchestration protocol 2 is a candidate pin only; the actual runnable target build and protocol must be verified before adapter implementation.
- Native T3 Environment support is required: MCP, REST-only routes, local protocol mocks, and substitute HTML screens cannot satisfy compatibility or acceptance.
- Keep execution in local workerd, the QuickJS-WASM boundary, and the no-host-`eval` invariant; no paid Cloudflare services, production deployment, or Durable Objects/KV are part of v12.
- Provider instances must be configurable through the actual T3-facing flow; keep mock as the no-key default and do not claim real-provider success without a credential-backed call.

### Pending Todos

None yet.

### Blockers/Concerns

- Phase 11 requires a securely runnable actual T3 Code client/build for the exact compatibility gate. The host is Linux aarch64 without a display/Xvfb; Chromium cannot initialize its sandbox because unprivileged user namespaces are disabled and the extracted SUID helper is not root-owned/setuid. Do not use `--no-sandbox` or alter system privileges. Adapter implementation and Phases 12–14 remain blocked; a local mock is not a substitute.
- Verifying configured OpenAI-compatible provider execution requires a valid user-supplied provider credential. If absent, mark that requirement blocked/unverified rather than passed.

### Needs Human

| Phase | State | Resume |
|-------|-------|--------|
| 11 | needs_human | Run pinned T3 Code v0.1.7 on a display-enabled host with its Chromium sandbox working, verify real discovery against workerd, then resume `/gsd-autonomous --from 11` |

## Deferred Items

| Category | Item | Status | Deferred At | Milestone |
|----------|------|--------|-------------|-----------|
| *(none)* | | | | |

## Session Continuity

Last session: 2026-11-09
Stopped at: Phase 11 compatibility gate; the pinned client release is available but cannot launch securely on this host.
Resume file: None
