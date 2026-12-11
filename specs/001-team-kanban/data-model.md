# Data Model: Team Project and Kanban Collaboration

All IDs are UUIDs, timestamps are UTC, and each service controls its own database.
Client input is validated at each receiving boundary. Lengths count Unicode scalar
values after trimming leading and trailing whitespace; blank values are rejected.
PostgreSQL constraints and application validation must agree. Displayed text is
encoded as text.

## Projects service

### PredefinedUser

| Field | Constraints |
|-------|-------------|
| `PredefinedUser.id` | Required UUID; immutable unique identity. |
| `PredefinedUser.displayName` | Required, unique, trimmed, 1–100 characters. |
| `PredefinedUser.role` | Required enum: `ProductManager` or `Engineer`. |

Seed exactly one product manager and four engineers; the roster is fixed in this
phase. Display name length is a technical safeguard for seeded data, not a new
user-editable field.

### Project

| Field | Constraints |
|-------|-------------|
| `Project.id` | Required UUID; immutable unique identity. |
| `Project.name` | Required, trimmed, 1–100 characters; duplicate names allowed. |
| `Project.createdAt` | Required UTC timestamp assigned by the service. |

Each project has the same four fixed column labels; columns are not editable entities.
Three sample projects and five predefined users are inserted only when the
installation's transactional initialization marker is absent. Sample IDs are stable;
the marker and seeds commit together. A failed initialization rolls back; a restart
never changes existing seed or user-created rows.

## Tasks service

### Task

| Field | Constraints |
|-------|-------------|
| `Task.id` | Required UUID; immutable unique identity. |
| `Task.projectId` | Required UUID of a project verified via projects service; immutable. |
| `Task.title` | Required, trimmed, 1–200 characters. |
| `Task.status` | Required enum: `ToDo`, `InProgress`, `InReview`, `Done`; initial value `ToDo`. |
| `Task.assigneeId` | Nullable UUID; when present, references a predefined user verified via projects service. |
| `Task.version` | Required positive integer; starts at 1 and increases on every task change, including comment creation. |
| `Task.createdAt` | Required UTC timestamp assigned by the service. |

Any status can transition to any other status. Status and assignment changes are
conditional on the current version and preserve all other fields and comments.
Duplicate titles are allowed; assignment is optional. Projects and roster members
cannot be deleted in this phase, so validation against the owning service remains
valid after creation. If that service is unavailable, reject the dependent mutation
without committing; do not assume the reference is valid.

### Comment

| Field | Constraints |
|-------|-------------|
| `Comment.id` | Required UUID; immutable unique identity. |
| `Comment.taskId` | Required UUID; references an existing task owned by this service. |
| `Comment.authorId` | Required UUID of a predefined user verified via projects service; self-declared attribution, not authenticated identity. |
| `Comment.body` | Required, trimmed, 1–2,000 characters. |
| `Comment.createdAt` | Required UTC timestamp assigned by the service. |
| `Comment.sequence` | Required positive integer, unique per task; assigned atomically in creation order. |

A task has zero or more comments; order comments by `sequence` so equal timestamps
cannot reorder them. Comment creation and the increment of `Task.version` occur in
one transaction; an outdated task version rejects the comment without inserting it.
Comment modification and deletion are outside scope.

## Change delivery

### OutboxEvent

Projects and tasks services each own outbox records in their own database.

| Field | Constraints |
|-------|-------------|
| `OutboxEvent.id` | Required UUID; unique stable event ID. |
| `OutboxEvent.projectId` | Required UUID of affected project. |
| `OutboxEvent.kind` | Required enum: `ProjectCreated`, `TaskCreated`, `TaskChanged`, `CommentCreated`. |
| `OutboxEvent.occurredAt` | Required UTC timestamp of the committed change. |
| `OutboxEvent.deliveredAt` | Nullable UTC timestamp; set only after notification service acknowledges. |

Write the mutation and outbox record atomically. Producers retry until acknowledged;
the receiver deduplicates by event ID. No comment text or selected identity is sent
in a change signal.

### ChangeNotification

Notifications service owns its database and accepts only authorized producers.

| Field | Constraints |
|-------|-------------|
| `ChangeNotification.eventId` | Required UUID; unique deduplication key. |
| `ChangeNotification.projectId` | Required UUID identifying the affected project. |
| `ChangeNotification.kind` | Required enum matching `OutboxEvent.kind`. |
| `ChangeNotification.occurredAt` | Required UTC timestamp supplied by the producer. |
| `ChangeNotification.cursor` | Required positive integer, unique and commit-ordered within the feed. |

The service serializes cursor allocation with a transactional counter lock held
through commit, preventing later cursors becoming visible before earlier commits.
Events may arrive out of source order and more than once; clients use them only to
invalidate and re-read authoritative state. Retain signals for at least 24 hours;
expired cursors return an explicit reset response, causing a full refresh. A global
feed includes project creation so the project list also refreshes.

The service also keeps an event-ID and canonical payload deduplication ledger for
the lifetime of this installation, independently of feed retention. Feed cleanup
must not erase that ledger: a delayed producer retry after feed expiry must return
its original cursor without inserting a second signal. A conflicting reuse of the
ID is rejected. Back up the ledger with the notifications database; growing storage
is an explicit tradeoff for this small first phase.
