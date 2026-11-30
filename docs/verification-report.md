# TaskFlow Verification Report (Stage 7)

**Scope:** TAS-1 acceptance criteria and behaviours, per docs/impl-plan.md Stage 7 checklist
**Method:** Automated end-to-end run in a real Chrome browser (headless, Chrome DevTools Protocol). Real mouse clicks, real keyboard events (Enter, Escape, Backspace) and text insertion; `localStorage` read and set directly; page reloads for persistence.
**Application code:** not modified (index.html 1221 B, css/style.css 2610 B, js/script.js 9264 B, same as Stage 5). Optional code-review fixes not applied.
**Result:** 27 of 27 checks passed; 0 failures. One optional code-review finding (CR-1) was reproduced.

## Acceptance criteria
| AC | Criterion | Tests | Result |
|---|---|---|---|
| AC1 | Add a new task | V01, V02, V03 | Pass |
| AC2 | View all tasks | V01, V05, V12 | Pass |
| AC3 | Edit and delete tasks | V04, V06-V10 | Pass |
| AC4 | Mark completed / active | V11 | Pass |
| AC5 | Filter All / Active / Completed | V12, V13 | Pass |
| AC6 | Persist in LocalStorage across refresh | V14, V15, V16 | Pass |

## Test cases and results
| ID | Requirement | Test | Result | Evidence |
|---|---|---|---|---|
| V01 | AC1, FR-1 | Add via Enter and via Add button; starts Active; input clears and refocuses | Pass | 2 rows in order; input empty; focus on `task-input` |
| V02 | D1, F5 | Empty and whitespace-only adds blocked; focus kept; no message | Pass | 0 rows; error text empty; nothing written to storage; `"  padded  "` stored as `padded` |
| V03 | D6 | 200 chars accepted; 201 rejected with message; no truncation | Pass | 200-char text stored in full; 201 rejected with "Task must be 200 characters or fewer."; input still holds 201 chars; message clears on next keystroke |
| V04 | D5 | Duplicate texts; actions hit only the targeted row | Pass | unique ids; deleting row 1 leaves row 2's id; toggle and edit affect one row |
| V05 | FR-2, D4 | Oldest first; completed tasks stay in place | Pass | order `one,two,three`; only row 1 completed |
| V06 | FR-3 | Edit saves via Enter and Save button; focus returns to Edit button | Pass | edit input prefilled and focused; saved and persisted; focus on same row's Edit button |
| V07 | FR-3 | Cancel via Escape and Cancel button discards | Pass | text unchanged; left edit mode |
| V08 | D3, F1, F4, F12 | Empty and 201-char edit saves rejected | Pass | stays in edit mode; old text stored; typed 201 chars preserved; edit error `role="alert"`; clears on input; 200 accepted |
| V09 | F6, D3 | Edit on another row moves edit; filter/toggle/delete exit edit | Pass | only one edit row; A's unsaved edit discarded |
| V10 | FR-4, D2 | Delete immediate; no dialog; focus to add input | Pass | 0 dialogs; row gone; persisted |
| V11 | FR-5, FR-6 | Toggle to completed and back | Pass | `line-through` and colour change; focus stays on checkbox; persisted |
| V12 | FR-7..9, D7 | Filters and empty-state messages | Pass | correct lists; "No tasks yet", "No active tasks", "No completed tasks"; `aria-pressed` updates |
| V13 | D8 | Filter resets to All after refresh | Pass | All pressed; all tasks visible |
| V14 | FR-10, FR-11 | Add, edit, toggle, delete each persist after reload | Pass | UI equals `localStorage['taskflow.tasks']` after each reload; shape `{id,text,completed}` |
| V15 | D9, F7-F9 | Invalid JSON, non-array, partly invalid array | Pass | no crash; only valid entries shown; bad entries overwritten on next save |
| V16 | D9, F7 | `localStorage` get/set throwing | Pass | app loads and works in memory; no console errors |
| V17 | D10 | `<img onerror>`, `<script>`, `<b>` in task text | Pass | rendered literally in list, aria-label and edit input; no injected elements; `window.__xss` never set, also after reload from storage |
| V18 | F3, F4 | Accessible names and live regions | Pass | every button/input named; edit-row and row aria-labels as designed; add input has label "New task"; error `role="alert"` |
| V19 | F10, F11, NFR-5 | Contrast, input size, button height, dark theme | Pass | see below |
| V20 | NFR-4, NFR-5 | Layout at 1280, 375 and 320 px | Pass | no horizontal scroll; long unbroken 200-char text wraps; no control outside viewport |
| V21 | NFR-1..3 | External requests, scripts, console | Pass | only `index.html`, `css/style.css`, `js/script.js` requested; one local script and one local stylesheet |

**Contrast (V19, measured from computed styles):** body 15.31, task text 13.57, completed text 6.74, label 7.60, error 8.13, Add button 7.75, active filter 7.75, inactive filter 13.57, Delete 7.21, input 13.57, empty state 7.60. All at or above 4.5:1. Input font 16px; smallest button height 40px; body background rgb(18, 20, 23).

## Extra observations (code-review follow-ups)
| ID | Observation | Result |
|---|---|---|
| X01 | Add while Completed filter is active shows "No completed tasks"; input keeps focus; task saved | As designed |
| X02 | Toggling under Active filter removes the row; focus falls back to the add input | As designed |
| X03 | **CR-1 reproduced:** storage with an id containing `"` renders on load, but toggling throws `SyntaxError: ... '[data-id="a"b"]' is not a valid selector` | Optional defect confirmed; needs hand-edited storage; not fixed |
| X04 | Duplicate ids in storage: clicking the 2nd checkbox toggles the 1st | Tampered storage only; not fixed |

## Failures
None among the 27 checks. The only exception thrown during the run was the expected one in X03.

## Not verified (limits)
- Only Chromium (Chrome, headless) was used; not Firefox, Safari or Edge.
- No real phone or touch device; 375 px and 320 px were emulated. iOS input-zoom behaviour was not observable (the 16px font size was verified).
- No screen reader was used; accessibility was checked through aria-labels, roles, labels and focus position, not announcements.
- Input border contrast (CR-2), placeholder contrast, IME Enter behaviour (CR-5) and live announcement of the empty state (CR-6) were not tested.
- Full Tab-order traversal was not exercised; focus placement after actions was.
- Task text length is counted in UTF-16 units; emoji handling was not tested.

## Evidence
- Evidence was produced by a throwaway test harness (Chrome DevTools Protocol, no dependencies) that is not part of this repository. It was kept outside the repository, together with its raw results (JSON) and six screenshots: `layout-1280.png`, `layout-375.png`, `layout-320.png`, `xss-literal.png`, `filter-empty-state.png`, `edit-error-state.png`.
- Note: `edit-error-state.png` was captured after the successful 200-char save; the edit error state itself is asserted in V08.
- The harness and screenshots are not versioned here; they can be added to the repository on request.

## Verdict
All TAS-1 acceptance criteria and the approved decisions behave as specified in Chrome. No required fixes. Optional code-review items CR-1..CR-6 are deferred (not applied; CR-1 and CR-2 explicitly deferred by the user).
