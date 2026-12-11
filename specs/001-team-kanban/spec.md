# Feature Specification: Team Project and Kanban Collaboration

**Feature Branch**: Not created

**Created**: 2026-12-05

**Status**: Draft

**Input**: User description: "Develop Taskify, a team productivity platform where predefined users create projects, assign tasks, comment, and move tasks across Kanban columns (To Do, In Progress, In Review, Done). Five users (one product manager, four engineers), three sample projects, no login for this first phase."

## Clarifications

### Session 2026-12-06

- Existing first-phase assumptions made explicit, not new user-confirmed decisions:
  all authorized participants have the same task and comment capabilities; task
  assignments are optional and limited to one predefined user; all status transitions
  are allowed. A selected identity is required to attribute a new comment.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create and view projects (Priority: P1)

A team member selects one of the predefined identities, views the available projects,
and creates a project to organize the team's work.

**Why this priority**: Projects provide the shared context for all task collaboration.

**Independent Test**: Select a predefined identity, create a project, and find it in the
project list after reopening the application.

**Acceptance Scenarios**:

1. **Given** a fresh installation, **When** a team member views projects, **Then** three
   distinct sample projects are available.
2. **Given** a selected predefined identity, **When** the team member submits a valid
   project name, **Then** the new project appears in the project list and remains
   available after reopening the application.
3. **Given** an empty or invalid project name, **When** the team member submits it,
   **Then** the project is not created and an explanatory message is shown.

---

### User Story 2 - Create and assign tasks (Priority: P1)

A team member creates a task in a project and assigns it to a predefined team member
so the team can see who is responsible.

**Why this priority**: Assignable tasks are the central unit of work.

**Independent Test**: Open a sample project, create a task, assign an engineer, and
confirm that the task and assignee remain visible after reopening the project.

**Acceptance Scenarios**:

1. **Given** a project, **When** a team member creates a task with a valid title,
   **Then** the task appears in that project's To Do column.
2. **Given** a task, **When** a team member assigns one of the five predefined users,
   **Then** that user is displayed as the task's assignee.
3. **Given** a task with an assignee, **When** a team member selects a different
   predefined user or clears the assignee, **Then** the new assignment is displayed.
4. **Given** an invalid task title or a user outside the predefined roster, **When**
   the task or assignment is submitted, **Then** the change is rejected with a
   message and existing data remains unchanged.
5. **Given** an unassigned task, **When** any participant assigns a predefined user,
   including their selected identity, **Then** the board card shows that assignee.
6. **Given** an assigned task, **When** another participant clears the assignment,
   **Then** the card shows that the task is unassigned and no previous assignee remains.

---

### User Story 3 - Move tasks across the board (Priority: P1)

A team member views a project's board and moves a task between its workflow columns
to communicate progress.

**Why this priority**: A shared, current view of work is essential to the Kanban workflow.

**Independent Test**: Open a sample project, move a task to another column, and verify
its position after reopening the project.

**Acceptance Scenarios**:

1. **Given** a project, **When** its board is opened, **Then** To Do, In Progress,
   In Review, and Done are shown in that order, including empty columns.
2. **Given** a task in any column, **When** a team member moves it to any other
   listed column, **Then** it appears only in the destination column and remains
   there after reopening the project.
3. **Given** an invalid destination or an unsuccessful save, **When** a move is
   attempted, **Then** the user is told the move failed and the last saved state
   remains visible.
4. **Given** a task in Done, **When** any participant moves it to To Do, In Progress,
   or In Review, **Then** the task appears in the chosen column with its assignee
   and comments unchanged.

---

### User Story 4 - Discuss a task (Priority: P2)

A team member adds a comment to a task so discussion remains associated with the work.

**Why this priority**: Task-specific discussion supports collaboration once work exists.

**Independent Test**: Open a task in a sample project, select a predefined identity,
submit a comment, and read it after reopening the task.

**Acceptance Scenarios**:

1. **Given** a selected predefined identity and a task, **When** a team member submits
   a valid comment, **Then** the comment appears on that task with the selected
   author and creation time.
2. **Given** a task with multiple comments, **When** it is opened, **Then** its
   comments appear in creation order and do not appear on other tasks.
3. **Given** an empty or invalid comment, **When** it is submitted, **Then** it is
   rejected with an explanatory message and no comment is added.
4. **Given** a task in any column, **When** a participant who is not its assignee
   submits a valid comment with a selected identity, **Then** the comment is added.
5. **Given** no selected identity, **When** a participant attempts to submit a comment,
   **Then** no comment is added and the participant is prompted to select an identity.

### Edge Cases

- Names, task titles, and comments containing only whitespace are rejected; text at
  the specified maximum length is accepted and text beyond it is rejected.
- A selected identity is a self-declared attribution, not proof of identity; any
  participant can select any predefined user in this phase.
- An unknown user, project, task, or column is rejected without changing saved data.
- If two participants change the same task simultaneously, a conflicting change is
  rejected with a message prompting a refresh rather than silently overwriting the
  other change.
- A failed save does not present an unsaved project, assignment, move, or comment as
  saved; the user can retry after the failure is reported.
- Sample data is initialized only for a new installation; restarting must not
  duplicate samples or replace team-created data.
- Submitted text is displayed as text, not executed as active content.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST provide exactly five predefined selectable users: one
  product manager and four engineers, each with a distinct display name and role.
- **FR-002**: The system MUST allow participants to select and change the active
  predefined identity without an application login; comments MUST use the identity
  selected when submitted. The selection MUST NOT be represented as verified identity.
- **FR-003**: The system MUST provide three distinct sample projects on a new
  installation, and MUST NOT duplicate or reset them on subsequent restarts.
- **FR-004**: A participant MUST be able to list, open, and create projects. A project
  requires a name of 1–100 characters after trimming leading and trailing whitespace.
- **FR-005**: A participant MUST be able to create and view tasks within a project.
  A task requires a title of 1–200 characters after trimming leading and trailing
  whitespace and starts in To Do.
- **FR-006**: Any participant MUST be able to assign, reassign, or clear a task's
  single optional assignee, choosing only from the five predefined users, including
  their selected identity. The board card MUST display the assignee or indicate that
  the task is unassigned.
- **FR-007**: Each project MUST have exactly four board columns in this order: To Do,
  In Progress, In Review, Done. Each task MUST appear in exactly one column of its
  own project.
- **FR-008**: Any participant MUST be able to move a task from any column to any other
  column in its project, regardless of role or assignment, including moving it out of
  Done. A move MUST preserve its assignee and comments. An invalid destination MUST
  be rejected.
- **FR-009**: Any participant MUST be able to read and add task-specific comments
  regardless of role, assignment, or task column. Submitting a comment requires a
  selected predefined identity; without one, the system MUST prompt for a selection
  and MUST NOT add the comment. A comment requires 1–2,000 characters after trimming
  leading and trailing whitespace and records its selected author and creation time;
  comments are displayed in creation order.
- **FR-010**: The system MUST retain created projects, tasks, assignments, task
  positions, and comments across application restarts.
- **FR-011**: The system MUST validate all user-supplied values at the server and
  reject invalid values and references without modifying saved data. Invalid
  submissions MUST provide an explanatory message; displayed text MUST be treated
  as text rather than executable content.
- **FR-012**: The system MUST report unsuccessful saves and conflicting concurrent
  task changes without presenting them as successful or silently overwriting a
  conflicting saved change.
- **FR-013**: Access to this first phase MUST be restricted to an approved trusted
  group. Authentication and authorization MUST be enforced at the relevant access
  and service trust boundaries without requiring an application login. The selected
  predefined identity MUST NOT grant individual privileges or be treated as proof
  of a person's identity.

### Key Entities *(include if feature involves data)*

- **Predefined user**: A selectable identity with a distinct display name and role;
  may be a task assignee or attributed comment author.
- **Project**: A named collection of tasks with its own four-column board.
- **Task**: A titled item belonging to one project, in one board column, with zero
  or one predefined assignee and zero or more comments.
- **Comment**: Text attached to one task, with a selected author and creation time.
- **Board column**: One of the four fixed workflow states used to group project tasks.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: On a fresh installation, reviewers can select all five predefined
  users, distinguish the one product manager from the four engineers, and open all
  three sample projects.
- **SC-002**: At least 90% of participants in a five-person acceptance exercise
  create a project, create and assign a task, move it to In Review, and add a comment
  without assistance within 5 minutes.
- **SC-003**: In the acceptance exercise, 100% of successfully saved projects,
  tasks, assignments, moves, and comments remain visible after the application is
  reopened.
- **SC-004**: In a five-person acceptance exercise, at least 4 participants rate
  the board and task discussion as easy to understand on a yes/no question.
- **SC-005**: In acceptance checks, 100% of empty, over-limit, and invalid-reference
  submissions are rejected with an explanatory message and no unintended data change.

## Assumptions

- All five predefined users have the same capabilities in this phase; roles are
  descriptive, not permissions. Anyone with access can select any listed identity.
- This phase is for an approved trusted group and uses non-sensitive sample data.
  Access and service-boundary protections must be designed to meet the constitution;
  if they cannot do so without application login, an approved, time-bounded
  constitution exception is required before release. Self-selection alone is not
  authentication and must not be used for individual accountability.
- Project and task deletion, editing titles, comment editing or deletion, user
  management, notifications, custom columns, ordering within columns, and public
  access are outside this phase.
- All users can see all projects; tasks may be unassigned, and transitions between
  any two columns are allowed.
- The acceptance exercise uses the five intended participants and a fresh installation;
  no existing user directory or other pre-existing product system is required.
