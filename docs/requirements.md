# TaskFlow Requirements

**Source:** Jira TAS-1 "Manage Todo Tasks" (Story, To Do, Medium, unassigned)
**Status:** Approved (Stage 1 complete; clarifications resolved)

## User Story
As a user, I want to add and manage my todo tasks so that I can keep track of my daily activities.

## Functional Requirements
| ID | AC | Requirement |
|---|---|---|
| FR-1 | AC1 | The user can add a new task. |
| FR-2 | AC2 | The user can view all tasks in a list. |
| FR-3 | AC3 | The user can edit an existing task. |
| FR-4 | AC3 | The user can delete an existing task. |
| FR-5 | AC4 | The user can mark a task as completed. |
| FR-6 | AC4 | The user can mark a completed task as active again. |
| FR-7 | AC5 | The user can filter by All. |
| FR-8 | AC5 | The user can filter by Active. |
| FR-9 | AC5 | The user can filter by Completed. |
| FR-10 | AC6 | Tasks are saved to LocalStorage on every change (add, edit, delete, status change). |
| FR-11 | AC6 | Saved tasks and their statuses are loaded and shown after a browser refresh. |

## Non-Functional Requirements (from CLAUDE.md)
- NFR-1: Frontend-only application.
- NFR-2: Only HTML5, CSS3, Vanilla JavaScript and browser LocalStorage.
- NFR-3: No frameworks (including React), backend, database, API, authentication or extra dependencies.
- NFR-4: Responsive interface.
- NFR-5: Dark-themed interface.
- NFR-6: Simple and maintainable code and design.

## Assumptions
- Single user, single browser.
- A task is text plus a completed/active status. No other fields.
- New tasks start as Active.
- The selected filter does not need to persist.

## Out of Scope
- Backend, database, APIs, authentication, multi-user features, frameworks and extra dependencies.
- Anything not in TAS-1 or CLAUDE.md, e.g. due dates, priorities, categories, search, drag-and-drop, undo, bulk actions, counters.

## Clarification Decisions (approved by user; all 10 former open questions resolved)
These refine the behaviour of FR-1..FR-11. They do not add features beyond TAS-1.

| # | Question | Decision | Refines |
|---|---|---|---|
| 1 | Empty/whitespace-only tasks | Blocked. Text is trimmed; input stays focused. No message required. | FR-1 |
| 2 | Delete confirmation | Delete immediately, no confirmation. | FR-4 |
| 3 | Edit interaction | Inline edit. Enter/Save confirms; Escape/Cancel discards. Saving empty is rejected and the old text is kept. | FR-3 |
| 4 | Ordering | Oldest first (creation order). Completed tasks stay in place; only styling changes. | FR-2, FR-5, FR-6 |
| 5 | Duplicate texts | Allowed. Each task has a unique ID so edit/delete target the correct task. | FR-1, FR-3, FR-4 |
| 6 | Maximum length | 200 characters, enforced by validation: longer input is rejected with a message and never silently truncated. Long text wraps in the list. | FR-1, FR-3 |
| 7 | Empty state | Short message, e.g. "No tasks yet" or "No active tasks" / "No completed tasks" for filters. | FR-2, FR-7..FR-9 |
| 8 | Default/persisted filter | Default is All on every load; filter is not persisted. | FR-7..FR-9 |
| 9 | LocalStorage unavailable/corrupt | Wrap load/save in try/catch; start with an empty list. No error UI. | FR-10, FR-11 |
| 10 | HTML in task text | Always rendered as plain text (`textContent`, never `innerHTML` with user input). | FR-2 |

## Open Questions
None.
