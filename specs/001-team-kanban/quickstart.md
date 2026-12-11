# Quickstart and Acceptance Validation

This is a guide for the **planned** implementation. The solution, projects, tests,
and gateway are not present yet; commands below become runnable after implementation
creates the named paths and configures the environment.

## Prerequisites

- .NET 10 SDK and compatible Aspire tooling; verify with `dotnet --list-sdks`.
- A running Docker-compatible container engine for the PostgreSQL resources.
- An identity-aware gateway and trusted identity issuer configured for an approved
  five-person group, TLS, per-service credentials and mutual TLS. No Taskify login
  screen is used. Secrets and certificates must come from an appropriate secret
  store, not source control. For local automated tests only, use a test issuer and
  isolated test certificates; never enable a bypass in a deployed environment.
- An implementation-created `Taskify.slnx` at the repository root and the project
  paths listed in [plan.md](plan.md).

## Start and verify

From the repository root, after configuring the above prerequisites:

```powershell
dotnet --list-sdks
docker version
dotnet restore .\Taskify.slnx
dotnet build .\Taskify.slnx --no-restore
dotnet test .\Taskify.slnx --no-build
dotnet run --project .\src\Taskify.AppHost\Taskify.AppHost.csproj
```

Configure the gateway route and identity issuer according to the eventual service
deployment documentation, then open its protected Taskify URL in two browser
sessions. Aspire alone does not provide the identity-aware gateway, its trust
configuration, or service credentials. Start only with those controls enabled;
verify an unauthenticated or unauthorized request is denied. AppHost must report all
three service health checks healthy and initialize each separate database.

## Acceptance scenarios

1. On a fresh installation, confirm five selectable identities (one product manager
   and four engineers) and three projects. Restart without clearing volumes; confirm
   no duplicate samples or lost work.
2. Select an identity, create a project, create a task, assign an engineer, and
   verify its card in To Do. Refresh and verify persistence.
3. Use drag-and-drop to move the task through In Progress, In Review and Done; use
   the keyboard-accessible control to move it back. Confirm assignment and comments
   survive, and empty columns remain visible.
4. With a different selected identity, comment on the task regardless of assignee or
   status; verify author and time. In a fresh session before selecting an identity,
   confirm submitting a comment prompts for one and creates nothing.
5. In five independent sessions, measure from each commit to the visible project,
   task, status, assignment and comment refresh in the other sessions; verify each
   within the five-second healthy-service target. Interrupt and restore feed
   connectivity; verify a full refresh catches up, including events sent during
   reconnection.
6. Submit blank, over-limit, unknown-reference and invalid-status values; confirm
   rejection, explanatory errors, and unchanged stored data. Confirm markup in text
   is displayed as text.
7. Submit simultaneous changes using the same task version. Confirm one succeeds,
   the stale change is rejected, and the losing session prompts for a refresh.
   Verify unauthenticated, unapproved and unauthorized service callers are denied.
8. Run the five-person exercise in SC-002–SC-005 and record completion times,
   ratings, validation outcomes and persistence results. Review the threat model,
   service contract tests, security checks and service documentation before release.

Refer to [REST contracts](contracts/rest-and-events.md) and
[data model](data-model.md) for expected request shapes, versioning and constraints.
