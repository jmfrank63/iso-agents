---
gsd_state_version: "1.0"
milestone: v12
milestone_name: T3 Environment integration
current_phase_name: T3 Client Compatibility Gate & Discovery
status: planning
last_updated: "2026-11-09T08:03:00Z"
last_activity: 2026-11-09
last_activity_desc: v12 roadmap created; actual-client compatibility gate is next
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
**Current focus:** Phase 11 — T3 Client Compatibility Gate & Discovery.
**Milestone:** v12 — T3 Environment integration.

## Current Position

Phase: 11 of 14 (T3 Client Compatibility Gate & Discovery)
Plan: —
Status: Ready to plan; actual T3 client compatibility is a hard prerequisite to implementation.
Last activity: 2026-11-09 — v12 roadmap and requirement traceability created.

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

- Phase 11 requires access to a runnable actual T3 Code client/build for the exact compatibility gate. If unavailable, block adapter implementation and Phases 12–14; a local mock is not a substitute.
- Verifying configured OpenAI-compatible provider execution requires a valid user-supplied provider credential. If absent, mark that requirement blocked/unverified rather than passed.

## Deferred Items

| Category | Item | Status | Deferred At | Milestone |
|----------|------|--------|-------------|-----------|
| *(none)* | | | | |

## Session Continuity

Last session: 2026-11-09
Stopped at: Roadmap and v12 traceability are ready; Phase 11 is the next planning step, subject to actual T3 client access.
Resume file: None
