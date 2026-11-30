# TaskFlow Implementation Plan (Stage 4)

**Source:** docs/requirements.md, docs/architecture.md, docs/design-review.md (TAS-1)
**Status:** Complete; awaiting approval for Stage 5
**Scope:** Fill the three existing empty files only: `index.html`, `css/style.css`, `js/script.js`. No new features.
**Order:** T1 -> T2 -> T3 -> T4 -> T5 -> T6 -> T7 -> T8 -> T9

## Tasks

### T1. index.html shell (NFR-1..4; F3)
- Viewport meta; link `css/style.css`; `js/script.js` with `defer`.
- Form: `<label>` + text input (NO `maxlength`) + Add button + `<p id="task-error" role="alert">`.
- Filter bar: three buttons with `data-filter` (all, active, completed).
- Empty `<ul id="task-list">`; `<p id="empty-state">`.
- No inline handlers; no external resources.
- **Accept:** loads with no console errors; every id used by JS exists; no `maxlength`.

### T2. CSS dark theme (NFR-4, 5, 6; F10, F11)
- `:root` variables: --bg, --surface, --text, --muted, --accent, --danger, --border.
- Centered container (max-width 600px, width 100%); flex rows with wrap; `overflow-wrap: anywhere` on `.task-text`.
- Inputs font-size >= 16px; buttons min-height 40px; `:focus-visible` outline; `.active` filter style; `.completed` strikethrough + dimming.
- One `@media (min-width: 600px)` breakpoint; contrast >= 4.5:1.
- **Accept:** dark page; contrast spot-checked; no horizontal scroll at 320px; no fonts/CDNs.

### T3. JS skeleton, state, storage (FR-10, 11; D5, D8, D9; F7, F8, F9)
- Constants: KEY `taskflow.tasks`, MAX 200. State: `tasks`, `currentFilter='all'`, `editingId=null`. `generateId()`.
- `loadTasks()`: whole storage access in try/catch; accept arrays only; keep entries with string id, string text, boolean completed; `[]` on error; no length check on loaded entries.
- `saveTasks()`: try/catch, silent failure.
- **Accept:** corrupt JSON / non-array / bad entries -> empty list or dropped entries, no crash; blocked storage no crash; invalid entries overwritten on next save.

### T4. validateText (FR-1, 3; D1, D6)
- Trim; empty -> `{ok:false, error:''}`; >200 -> error "Task must be 200 characters or fewer."; never truncate.
- **Accept:** 200 passes; 201 rejected; whitespace-only rejected.

### T5. render() (FR-2, 7-9; D4, D7, D10; F2, F3, F4, F10, F12)
- Filter a copy of `tasks`; `replaceChildren()`; rows via `createElement` + `textContent` only.
- Normal row: checkbox, `.task-text` span (+`.completed`), Edit, Delete. Edit row (`id === editingId`): prefilled focused input, Save, Cancel, error element with `role="alert"`.
- `setAttribute('aria-label', ...)` on every control: "Mark complete/active: <text>", "Edit: <text>", "Delete: <text>", "Save edit: <text>", "Cancel edit: <text>", "Edit task: <text>".
- Filter buttons: `active` class + `aria-pressed`. `empty-state.hidden` and text: "No tasks yet" / "No active tasks" / "No completed tasks".
- `restoreFocus` helper keyed on task id.
- **Accept:** oldest first; `<b>x</b>` shown literally; correct empty message per filter; duplicates render as separate rows.

### T6. Handlers (FR-1, 3-9; D1-D3; F1, F2, F4, F6, F12)
- Form `submit` (preventDefault) -> `addTask`. Delegated `click` on list (edit/delete/save/cancel via `data-action` + `li.dataset.id`); delegated `change` (toggle); delegated `keydown` (Enter save, Escape cancel); delegated `click` on filter bar; `input` listeners clear the error (F12).
- Rejected add or edit-save does NOT call `render()`: set error text only, keep focus and typed value (F1).
- Valid add: clear input and error, focus input, save, render. Delete immediate, save, render.
- Edit on another row moves `editingId` and discards the unsaved edit (F6). Filter change, toggle, delete reset `editingId`.
- Focus after render: Edit button after Save/Cancel; row checkbox after toggle; add input after Delete (F2).
- Filters never mutate `tasks`.
- **Accept:** FR-1..FR-9 flows work; rejected edit keeps old text and stays in edit mode; no `innerHTML`.

### T7. Init (FR-11; D8)
- `tasks = loadTasks()`, filter All, `render()`. `saveTasks()` after add, edit, delete, toggle.
- **Accept:** tasks and status survive refresh; filter resets to All.

### T8. Self-check (NFR-1..3, 6)
- Grep for `innerHTML`, `maxlength`, truncation (`slice` on user text), frameworks, network calls, CDN links. One script, small functions.
- **Accept:** no violations; no console errors.

### T9. Stage 5 documentation
- Fill docs/implementation-report.md and docs/agent-reports/implementation-agent-report.md with changes and evidence.

## Traceability
| Item | Task(s) |
|---|---|
| FR-1 | T1, T4, T6 |
| FR-2 | T5 |
| FR-3 | T4, T5, T6 |
| FR-4 | T6 |
| FR-5, FR-6 | T5, T6 |
| FR-7, FR-8, FR-9 | T1, T5, T6 |
| FR-10 | T3, T7 |
| FR-11 | T3, T7 |
| NFR-1..3 | T1, T8 |
| NFR-4 | T1, T2 |
| NFR-5 | T2 |
| NFR-6 | T2, T8 |
| D1 | T4, T6 |
| D2 | T6 |
| D3 | T5, T6 |
| D4 | T5 |
| D5 | T3, T5 |
| D6 | T4 |
| D7 | T5 |
| D8 | T3, T7 |
| D9 | T3 |
| D10 | T5, T8 |
| F1 | T6 |
| F2 | T5, T6 |
| F3 | T1, T5 |
| F4 | T5 |
| F5 | T6 (empty add: no message) |
| F6 | T6 |
| F7, F8, F9 | T3 |
| F10 | T2, T5 |
| F11 | T2 |
| F12 | T5, T6 |

## Risks
- Focus restore after `replaceChildren` must key on task id.
- A rejected validation must not call `render()`, or typed text is lost.
- Edit-row error element needs its own `role="alert"`.
- Stale `editingId` after delete or filter change.

## Stage 7 Manual Test Checklist
Run at 1280px and 375px in Chrome DevTools.
- [ ] FR-1: add a task; it appears Active; input clears and refocuses; Enter and Add button both work.
- [ ] D1: empty and whitespace-only adds blocked; focus kept; no message.
- [ ] D6: 200 chars accepted; 201 rejected with message, text intact; message clears on typing.
- [ ] D5: duplicate texts both exist; edit/delete affects only the right one.
- [ ] FR-2, D4: oldest first; long text wraps; completed tasks stay in place.
- [ ] FR-3: Save, Enter, Cancel, Escape work; empty or over-length save keeps old text and edit mode with error; editing another row discards the first edit (F6); filter change, toggle or delete exits edit mode.
- [ ] FR-4, D2: delete immediate, no confirm; focus returns to add input.
- [ ] FR-5/6: toggle to completed (strikethrough, dimmed) and back; focus stays on checkbox.
- [ ] FR-7..9, D7: each filter shows correct tasks and empty text.
- [ ] D8: filter is All after refresh.
- [ ] FR-10/11: add, edit, delete, toggle each persist after refresh; check `localStorage['taskflow.tasks']`.
- [ ] D9, F7-F9: invalid JSON, non-array, partly invalid array -> no crash, bad entries dropped; blocked storage still works in memory.
- [ ] D10: `<img src=x onerror=alert(1)>` renders as literal text, including in the edit input.
- [ ] F3: aria-labels present on every control.
- [ ] F10/F11: contrast >= 4.5:1; inputs 16px.
- [ ] NFR-4/5: no horizontal scroll at 320px; dark theme.
- [ ] NFR-1..3: no external requests in Network tab; no console errors.
