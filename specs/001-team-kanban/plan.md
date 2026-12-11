# Implementation Plan: Team Project and Kanban Collaboration

**Branch**: `main` (active feature identifier `001-team-kanban`; setup reports
the feature identifier as `BRANCH`, but the checked-out Git branch is `main`)
| **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs\001-team-kanban\spec.md`, plus the
requested .NET Aspire, PostgreSQL, Blazor Server, drag-and-drop, real-time updates,
and projects, tasks, and notifications REST APIs.

## Summary

Build a trusted-team project and Kanban application using Aspire to orchestrate an
interactive Blazor Server frontend and separately owned projects, tasks, and
notifications services backed by PostgreSQL. REST APIs expose project and task
operations; a notifications API provides project-change signals for live board
refreshes, not user-facing alerts. Changes are persisted before events are emitted;
the frontend refreshes authoritative data after events or reconnects.

The spec excludes user-facing notifications. The requested notifications API is
therefore scoped to technical change signals required for real-time updates; inboxes,
email, push, alert preferences, and notification delivery to users remain out of
scope. This is a planning assumption, not a change to the specification.

## Technical Context

**Language/Version**: C# with .NET 10 LTS; pin an installed .NET 10 SDK using
`global.json` during implementation.

**Primary Dependencies**: Aspire AppHost and service defaults; ASP.NET Core Blazor
interactive server rendering, ASP.NET Core REST services, EF Core PostgreSQL provider,
and an authenticated reverse proxy / identity provider. Select mutually compatible
supported package versions during setup and pin them in the project manifests.

**Storage**: PostgreSQL; separate logical databases and service credentials per
projects, tasks, and notifications service. Each service alone owns its storage.

**Testing**: xUnit unit, API/contract and PostgreSQL integration tests; browser
end-to-end tests for keyboard and drag-and-drop flows and two-client live updates.

**Target Platform**: Server-hosted application, desktop browsers, local development
on Windows or other supported .NET host; PostgreSQL containers for local development.

**Project Type**: Distributed web application, server-rendered interactive frontend
and REST microservices.

**Performance Goals**: The five-person acceptance exercise and persistence outcomes
in SC-001–SC-005 are release targets. For live updates, target visible refresh within
5 seconds of a committed change under normal connectivity for all five users; measure
from commit to visible refresh in five independent client sessions. This is a planning
target, not a spec outcome.

**Constraints**: No application login; selected user is unverified attribution, never
authorization. Access requires an externally authenticated, authorized trusted group
and authenticated/authorized service calls. No user-facing notification features.
Provide a keyboard-accessible move control in addition to drag-and-drop. Do not
silently overwrite concurrent changes or present a failed save as successful.

**Scale/Scope**: Five predefined users, three seeded projects, four fixed columns;
all users can access all projects and perform the same task operations.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Design and required verification | Gate |
|-----------|----------------------------------|------|
| Security-first | External identity-aware gateway authenticates approved group; services independently validate delegated identity, audience, issuer and authorization; mutual TLS authenticates internal callers. Threat model, protect secrets and data, verify denial paths. | Pass by design; release contingent on real configured controls |
| Validated inputs | Enforce field and reference constraints server-side at every boundary; render user text as text; test invalid and over-limit values. | Pass by design |
| Service boundaries | Separate service-owned databases and credentials; only versioned documented APIs cross boundaries; durable outbox for committed changes. | Pass by design |
| Testable quality | Unit, REST contract, integration, concurrency, boundary-security and multi-client browser tests; failing checks block release. | Pass by design |
| Documentation | Document contracts, service ownership, config, security assumptions, startup and validation; update with behavior changes. | Pass by design |

**Post-design recheck**: The contracts and data model preserve ownership, reject
unvalidated input, and keep selected identities separate from access credentials. The
outbox and refresh-on-reconnect design avoid coupling a successful write to an
available notifications service. The access gateway, trusted group, issuer and
service credentials are mandatory deployment prerequisites, not optional protections;
if unavailable, the system is not releasable absent an approved time-bounded
constitution exception. No exception is presumed or approved by this plan.

## Project Structure

### Documentation (this feature)

```text
specs/001-team-kanban/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── rest-and-events.md
└── tasks.md             # generated later by /speckit-tasks
```

### Source Code (repository root)

```text
src/
├── Taskify.AppHost/                 # Aspire orchestration
├── Taskify.ServiceDefaults/         # shared telemetry/health configuration
├── Taskify.Web/                     # Blazor interactive server UI
├── Taskify.Projects/                # projects and predefined roster
├── Taskify.Tasks/                   # tasks, status, assignments and comments
└── Taskify.Notifications/           # internal change-event REST API
tests/
├── Taskify.UnitTests/
├── Taskify.ContractTests/
├── Taskify.IntegrationTests/
└── Taskify.BrowserTests/
```

**Structure Decision**: The repository has no application source yet. These are
proposed paths, not existing projects. Aspire orchestrates them; each service owns its
database, migrations, tests and documented contract. Project and roster validation
by the tasks service goes through the projects contract, not direct storage access.

## Complexity Tracking

No constitution exceptions or violations are proposed.
