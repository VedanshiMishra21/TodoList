# TaskFlow Architecture

**Source:** docs/requirements.md (TAS-1, 11 FRs, 6 NFRs, 10 approved decisions)
**Status:** Approved; Design Review complete (F1-F3 and F6 incorporated; see docs/design-review.md)

## 1. File Structure (existing files only)
- `index.html`: static shell. Header, add form (text input with NO `maxlength` attribute, Add button, `<p id="task-error" role="alert">`), three filter buttons (All, Active, Completed) with `data-filter`, empty `<ul id="task-list">`, `<p id="empty-state">`. Viewport meta. Links `css/style.css`; loads `js/script.js` with `defer`.
- `css/style.css`: dark theme via CSS custom properties on `:root`, mobile-first, one `@media (min-width: 600px)` breakpoint.
- `js/script.js`: one plain script (no modules, no build). Sections: constants, state, storage, validation, render, handlers, init.

## 2. Data Model
- Task: `{ id: string, text: string, completed: boolean }`.
- `id` = `Date.now().toString(36) + Math.random().toString(36).slice(2, 7)` (unique; duplicate texts allowed).
- State: `tasks` (array, creation order), `currentFilter` (`"all"` default, memory only), `editingId` (string | null).

## 3. LocalStorage
- Key `taskflow.tasks`; value is a JSON array of tasks.
- `loadTasks()`: try parse; accept only an array; keep only entries with string `id`, string `text`, boolean `completed`; on any error return `[]`.
- `saveTasks()`: try `setItem`; on failure ignore silently (app continues in memory; no error UI).
- `saveTasks()` after every mutation (add, edit, delete, toggle); `loadTasks()` once at init. Filter is never stored.

## 4. Validation (200-character limit)
- `validateText(raw)` returns `{ ok, text, error }`: trim; empty -> not ok (no message, per Decision 1); length > 200 -> not ok with error "Task must be 200 characters or fewer."
- Input is NEVER silently truncated: no `maxlength` attribute and no `slice`. Over-length input is rejected and the user's text is left intact for correction.
- Add and Save-edit both use `validateText`. The error message is shown in `#task-error` (add) or next to the edit input (edit) and cleared on next valid input or action.

## 5. State and Render Flow (one-way)
Handler -> mutate `tasks` / `currentFilter` / `editingId` -> `saveTasks()` if data changed -> `render()`.
`render()`: compute visible tasks by `currentFilter`; `replaceChildren()` on `#task-list`; build rows with `createElement` + `textContent`; update filter buttons (`active` class, `aria-pressed`) and empty state.
- Normal row: checkbox (toggle), `<span class="task-text">`, Edit and Delete buttons.
- Row with `id === editingId`: text input (prefilled, focused), Save and Cancel buttons, error element.

## 6. Events
- Add form: `submit` with `preventDefault`.
- Task list: one delegated `click` and one delegated `change` listener, using `li.dataset.id` and `data-action` (edit, delete, save, cancel); delegated `keydown` for Enter (save) and Escape (cancel) in the edit input.
- Filter bar: one delegated `click` using `data-filter`.
- No inline event attributes.

## 7. Behaviours
- **Add (FR-1):** `validateText`; invalid -> keep input value and focus, show error only if over-length; valid -> push `{id, text, completed:false}`, clear input and error, focus, save, render.
- **Edit (FR-3):** Edit sets `editingId`; Save/Enter validates (empty or over-length rejected, old text kept, stays in edit mode); Cancel/Escape resets `editingId`. Changing filter, toggling or deleting also resets `editingId`. Edit on another row moves `editingId` to that row and discards the unsaved edit on the previous row (design review F6).
- **Validation failure (F1):** a rejected add or edit-save does NOT call `render()`. It only sets the error element's text and keeps focus and the typed value in the input, so the user's text is never lost.
- **Focus management (F2):** after `render()`, restore focus by task id: Edit button after Save/Cancel, the row's checkbox after toggle, the add input after Delete. Edit input is focused on entering edit mode.
- **Accessible names (F3):** the add input has a `<label>`. Per-row controls get `aria-label` set via `setAttribute` (never `innerHTML`): checkbox "Mark complete/active: <text>", "Edit: <text>", "Delete: <text>", "Save edit: <text>", "Cancel edit: <text>"; the edit input gets "Edit task: <text>".
- **Delete (FR-4):** remove by id immediately; save; render.
- **Toggle (FR-5/6):** flip `completed` by id; task stays in place; `.completed` class (strikethrough, dimmed).
- **Filters (FR-7..9):** view-only `Array.filter`; never mutates `tasks`.
- **Empty state:** "No tasks yet" (All), "No active tasks", "No completed tasks".
- **Safety:** user text only via `textContent` / `input.value`; never `innerHTML`.

## 8. Responsive Dark Theme
- Variables: `--bg`, `--surface`, `--text`, `--muted`, `--accent`, `--danger`, `--border`.
- Centered container `max-width: 600px; width: 100%`; flex rows with wrap; `overflow-wrap: anywhere` on `.task-text`; buttons >= 40px tall; `:focus-visible` outline. No frameworks, fonts or CDNs.

## 9. Traceability
| Item | Component |
|---|---|
| FR-1 | add form handler, `addTask()`, `validateText()` |
| FR-2 | `render()`, `<ul id="task-list">` |
| FR-3 | edit flow (`editingId`, `saveEdit`, `cancelEdit`) |
| FR-4 | `deleteTask()` |
| FR-5, FR-6 | `toggleTask()`, `.completed` style |
| FR-7, FR-8, FR-9 | `currentFilter`, filter bar handler, `render()` filter |
| FR-10 | `saveTasks()` after each mutation |
| FR-11 | `loadTasks()` at init |
| NFR-1..3 | no libraries, no network calls, one HTML/CSS/JS file each |
| NFR-4 | viewport meta, mobile-first CSS, breakpoint |
| NFR-5 | CSS-variable dark palette |
| NFR-6 | single script, small single-purpose functions |
| D1 | `validateText` trims/rejects empty; input stays focused |
| D2 | `deleteTask`, no confirm |
| D3 | inline edit flow |
| D4 | array order; `.completed` style |
| D5 | unique `id` |
| D6 | `validateText` rejects >200 with message; no truncation |
| D7 | empty-state element in `render()` |
| D8 | `currentFilter` in memory only |
| D9 | try/catch in load/save; empty-list fallback |
| D10 | `textContent` only |

## 10. Architect-level choices (no scope change)
Key name `taskflow.tasks`; id generator; defensive entry validation on load; 600px breakpoint; an inline validation message for over-length input (needed so rejection is not silent).

## 11. Design Review Resolutions
- Incorporated: F1, F2, F3 (section 7); F6 (Edit behaviour, section 7).
- Accepted recommendations (implementation guidance, no scope change): F4 edit error `role="alert"`; F5 no feedback on empty add (Decision 1); F7 wrap whole storage access in try/catch; F8 no length check on loaded entries; F9 invalid stored entries are dropped and overwritten on next save; F10 contrast >= 4.5:1 and completed uses strikethrough plus dimming; F11 input font-size >= 16px, buttons optionally 44px; F12 clear error on next `input` event and any successful action, `render()` sets `empty-state.hidden` for both cases.

## 12. Out of Scope
Anything beyond TAS-1 and CLAUDE.md (see docs/requirements.md).
