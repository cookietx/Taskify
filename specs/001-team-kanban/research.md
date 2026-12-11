# Phase 0 Research: Team Project and Kanban Collaboration

## Distributed application and storage

**Decision**: Use .NET 10 LTS, Aspire AppHost and service defaults to coordinate
the frontend and three ASP.NET Core services. Use EF Core with the PostgreSQL
provider and a separate PostgreSQL database and credentials for each service.
Pin compatible package and SDK versions when scaffolding, checking the then-current
Aspire support policy and .NET compatibility rather than assuming matching major
versions imply support. Configure service references and health checks explicitly.

**Rationale**: The requested stack supports local orchestration while separate service
ownership respects the constitution. Aspire is orchestration and service discovery,
not itself an authentication or production hosting policy.

**Alternatives considered**: A single application or shared database reduces initial
complexity but violates the required microservice ownership boundaries. Separate
PostgreSQL servers per service are unnecessary for this small first phase.

## Identity and trust

**Decision**: Put browser access behind an identity-aware gateway tied to an approved
group, with existing external authentication and no Taskify login screen. The gateway
passes a short-lived signed delegated credential with issuer, audience, subject and
group or equivalent claims; each service validates it and enforces approved-group
access. Authenticate service callers with mutual TLS and authorize their service
identity and intended route. Strip untrusted forwarded identity headers at the
gateway; block direct untrusted access to services. Protect transport with TLS.
Provide audience-specific delegated credentials through the gateway or a trusted
token exchange; use separately authorized workload identities for service-only
reference lookups and event publication.

**Rationale**: A selected predefined user is self-declared and cannot establish
identity or permissions. Gateway access, credential validation, and service caller
authentication provide explicit trust boundaries without making selection a login.
The deployment owner must provide a gateway and trusted issuer; this plan does not
assume an available provider or approve an exception.

**Alternatives considered**: Trusting an internal network or user-supplied headers
does not authenticate callers. Implementing a Taskify username/password login
conflicts with first-phase scope.

## Interactive board

**Decision**: Use Blazor interactive server rendering. Provide drag-and-drop between
columns and an equivalent keyboard-operable destination control. Render comments as
text, and load authoritative state after a successful operation.

**Rationale**: Drag-and-drop meets the requested interaction while a non-drag
alternative preserves keyboard usability; server-side validation remains authoritative.

**Alternatives considered**: Drag-only excludes keyboard users. Optimistic changes
without rollback would risk displaying failed writes as successful.

## Real-time change signals

**Decision**: Store each project/task mutation and its outbox record atomically.
The owning service retries publishing the outbox event to a separate notifications
service with a stable event ID; the notifications service deduplicates events and
exposes an authorized project-scoped REST change feed. The Blazor server polls this
feed and refreshes the authoritative project or task data; it updates connected
clients over their interactive circuits. Reconnects, expired cursors and feed failures
trigger a full refresh. Events are invalidations, not the source of truth.

**Rationale**: At-least-once delivery with deduplication decouples writes from the
notifications service. Refreshing on reconnection handles missed signals; no user
alert or inbox feature is introduced.

**Alternatives considered**: Emitting only in-memory events can lose committed
changes on crash. Distributed broker infrastructure is unnecessary at the stated
scale. Direct SignalR broadcast from each service complicates ownership and recovery.

## Concurrency and seeding

**Decision**: Task mutations use a monotonically increasing task version and
conditional requests. Reject stale versions with an explicit conflict and refresh.
Create the roster and sample projects once via a transactional, idempotent
initialization marker; never reseed existing installations.

**Rationale**: Conditional writes avoid lost updates, while an explicit seed marker
prevents restart-driven duplication or data replacement.

**Alternatives considered**: Last-write-wins silently loses changes. Re-inserting
seed rows on each startup risks duplicates or overwriting user work.

## References and implementation implications

- [Aspire PostgreSQL hosting integration](https://aspire.dev/integrations/databases/postgres/postgres-host/)
  describes database resources and injected connection references. Pin the PostgreSQL
  image and plan persistent volume layout rather than assuming it across major versions.
- [Blazor SignalR fundamentals](https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/signalr?view=aspnetcore-10.0)
  explains per-user circuits: cross-user changes require the separate change-feed
  consumer described above, not an assumption that circuits broadcast automatically.
  - [Aspire support policy](https://aspire.dev/support/) should be checked when
    selecting package versions; support for Aspire releases changes independently of
    the application's target framework.
  - [Identity in Aspire applications](https://learn.microsoft.com/en-us/entra/msidweb/frameworks/aspire)
    illustrates authenticated web-to-API calls; the deployment must supply an issuer
    and tokens for the correct API audiences, not rely on service discovery as auth.
- [Blazor Sortable example](https://devblogs.microsoft.com/dotnet/introducing-blazor-sortable/)
  illustrates JavaScript interoperability for drag-and-drop. Do not persist or expose
  ordering within a column, which the spec excludes.
- [ASP.NET Core proxy guidance](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/proxy-load-balancer)
  covers trusted proxy configuration; network restrictions and signed credentials
  remain necessary. Gateway-to-service identity propagation in this plan is an
  architecture choice, not a feature supplied automatically by Aspire.
- [EF Core optimistic concurrency](https://learn.microsoft.com/en-us/ef/core/saving/concurrency)
  supports conditional updates. Use an application-managed version so comments and
  task changes can participate in the same conflict policy; provider-specific `xmin`
  is an alternative but is an opaque transaction identifier, not a monotonic counter.
- [PostgreSQL LISTEN](https://www.postgresql.org/docs/current/sql-listen.html)
  describes the listener startup race. A bare transient notification is not a
  substitute for the durable outbox and cursor-based recovery in this design.
