# REST and Change-Event Contracts, v1

These are planned contracts, not implemented endpoints. JSON properties use
camelCase; identifiers are UUID strings and timestamps are ISO 8601 UTC. Base paths
are `/api/v1` on their owning service. Services expose only their own data and must
validate every request. See [data-model.md](../data-model.md) for canonical fields
and limits.

## Trust and common responses

An identity-aware gateway authenticates the approved group before reaching the web
app or participant APIs. The web app forwards short-lived signed delegated credentials
for the authenticated external subject; each API validates signature, issuer, audience,
expiry and group authorization. Internal callers also present an authorized service
identity over mutual TLS. Direct untrusted access is blocked; never trust a selected
predefined user or untrusted forwarded headers as authentication. Outbox publication
uses the producing service's identity and its dedicated publish scope, not a fabricated
participant credential. Both browser-originated API calls and web-to-service calls
require an appropriate credential; the network boundary alone is not authorization.
Protect browser mutation requests against cross-site request forgery where cookies
are involved and restrict cross-origin access to approved origins.

The deployment must provide audience-specific delegated tokens for the web app to
call each participant API, through the gateway or a trusted token-exchange mechanism;
an access token for one service must not be forwarded as a token for another audience.
Service-to-service reference lookups require an explicitly authorized workload
identity and route scope; event publishers may only publish their own event kinds.
Fail closed if a token, trust configuration, or workload identity is unavailable.

Successful reads return `200`, resource creations `201` with a `Location` header,
and successful mutations `200`, except idempotent notification publication as
specified below. Errors use a JSON object with `code`, `message`, and
optional `fields`; invalid input is `400`, absent or invalid credentials `401`,
insufficient authorization `403`, absent resource `404`, stale task version `412`,
missing conditional header `428`, and unavailable dependency `503`. Errors do not
include secrets, raw credentials, stack traces, or sensitive database details.
Unknown project/user references are rejected with `400`; missing path resources
return `404`. Empty collections return `200` with empty arrays.

## Projects service

| Method and path | Request | Successful response |
|-----------------|---------|---------------------|
| `GET /api/v1/users` | None | `{ "items": [ { "id", "displayName", "role" } ] }`; exactly five users. |
| `GET /api/v1/projects` | None | `{ "items": [ { "id", "name", "createdAt" } ] }`. |
| `GET /api/v1/projects/{projectId}` | None | `{ "id", "name", "createdAt" }`. |
| `POST /api/v1/projects` | `{ "name", "selectedUserId" }`; both required, selected user must exist. | Created project object; the selected ID is attribution context only and grants no privileges. |

`name` is trimmed and validated against `Project.name`. Creation and its outbox
record commit atomically.

## Tasks service

Task responses use `{ "id", "projectId", "title", "status", "assigneeId",
"version", "createdAt" }`; nullable `assigneeId` is explicitly `null` when
unassigned. `status` uses the exact values in `Task.status`. A task representation
also includes an `ETag` header containing its version as a quoted opaque value.
Task list items include `version` so callers can form the same quoted `ETag` for
conditional operations. A task detail response includes `comments`, ordered by
`Comment.sequence`; each comment contains `id`, `taskId`, `authorId`, `body`,
`createdAt`, and `sequence`.

| Method and path | Request | Successful response |
|-----------------|---------|---------------------|
| `GET /api/v1/projects/{projectId}/tasks` | None | `{ "items": [ task ] }` for that project. Unknown project returns `404`. |
| `POST /api/v1/projects/{projectId}/tasks` | `{ "title" }` | Created task, initialized to `ToDo`, unassigned, version 1. |
| `GET /api/v1/tasks/{taskId}` | None | Task detail and `ETag`. |
| `PUT /api/v1/tasks/{taskId}/status` | `{ "status" }`; `If-Match` required. | Updated task and `ETag`. |
| `PUT /api/v1/tasks/{taskId}/assignee` | `{ "assigneeId": UUID or null }`; property and `If-Match` required. | Updated task and `ETag`. |
| `POST /api/v1/tasks/{taskId}/comments` | `{ "authorId", "body" }`; `If-Match` required. | Created comment, `Location`, and updated task `ETag`. |

Every successful task mutation, including comment creation, increments `Task.version`
and writes its outbox record in the same transaction. A mismatch fails atomically
with `412` and no write; UI reports the conflict and reloads. A missing `If-Match`
returns `428`; only one strong task version ETag is accepted, and wildcard or weak
validators are rejected with `400`. Assignment and comment authors must resolve via the projects service;
a failed lookup due to service unavailability returns `503` without a write.
Comment author is self-selected and unverified, not the external authenticated
subject. All approved participants may operate on all tasks.

## Notifications service

This service exposes technical invalidation signals, not end-user alerts. Project and
task services publish through an internal-only endpoint; approved participants and
the web application can consume the read feed. All routes require the applicable
authenticated and authorized identity described above.

| Method and path | Request | Successful response |
|-----------------|---------|---------------------|
| `POST /api/v1/notifications` | Producer only: `{ "eventId", "projectId", "kind", "occurredAt" }`. | `200` with `{ "eventId", "cursor" }` on insert or an identical retry. |
| `GET /api/v1/notifications?after={cursor}&limit={n}` | Global feed, optional `projectId`; `limit` 1–100, default 100. | `{ "items": [ { "eventId", "projectId", "kind", "occurredAt", "cursor" } ], "nextCursor", "hasMore" }` in cursor order. |
| `GET /api/v1/notifications/head` | None. | `{ "cursor" }`; `0` for an empty feed. |

Publication validates producer identity, schema, enum and UUIDs. A reused event ID
with differing payload returns `409` and is not acknowledged as delivered; alert
operators and retry only after correction. Each newly inserted event gets a
commit-ordered cursor as defined in the data model. Deduplication survives feed
retention, so an identical retry returns the original cursor even after the signal
is removed. For filtered reads, `nextCursor`
is the last scanned global cursor, including skipped records, so clients can advance
without losing future matches. Retention is at least 24 hours; a cursor older than the
retained watermark returns `410` with `code` `cursor_expired`.

On startup or reset, the consumer reads the feed head **before** fetching the
authoritative project and task snapshots, then consumes events after that head; this
closes the snapshot/subscription race. It drains `hasMore` pages and polls at least
once per second while connected. On `410`, reconnect, or feed failure, it marks live
updates unavailable and reloads authoritative snapshots; once the feed is available,
it repeats the head-before-snapshot procedure. UI changes are pushed via the existing
Blazor circuit. Retried, duplicate, or delayed events only trigger refreshes. The
five-second target assumes healthy services and connectivity.

## UI interaction contract

The board shows all four columns in the required order, including empty columns.
Each card shows title and assignee or an unassigned indicator. Both drag-and-drop
and an accessible destination control call the same conditional status operation.
An unsuccessful move leaves or reloads the last saved state and displays an error.
Comments show selected author, time, and text; a missing selected identity prompts
selection and does not submit. Text is escaped, never rendered as trusted markup.
