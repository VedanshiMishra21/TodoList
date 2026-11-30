# TaskFlow Code Review (Stage 6)

**Scope:** index.html, css/style.css, js/script.js vs docs/requirements.md, docs/architecture.md, docs/design-review.md, docs/impl-plan.md
**Method:** static review and code tracing (no browser run); `node --check` passes; grep clean for `innerHTML`, `eval`, `http`.
**Verdict:** Approved. No blockers, no major defects, no required fixes.

## Findings (verified defects only)
| ID | Sev | Location | Issue | Fix | Status |
|---|---|---|---|---|---|
| CR-1 | Minor | js/script.js:144 | `querySelector('[data-id="' + id + '"]')` interpolates an id. Ids loaded from tampered storage are only string-checked, so an id with `"` or `\` would make the selector throw (needs hand-edited storage). Generated ids are alphanumeric. | Optional: loop over `list.children` or use `CSS.escape`. | Optional; not applied (orchestrator confirmed the line) |
| CR-2 | Minor | css/style.css:53-63 | Input border #323a45 is 1.61:1 on bg and 1.42:1 on surface (WCAG 1.4.11 asks 3:1). Specs cover text contrast only. | Optional: lighten border (e.g. ~#6b7480). | Optional |
| CR-3 | Nit | css/style.css:150-152 | `.edit-input` flex rule is dead: `input[type="text"]` has higher specificity (confirmed). No visible effect. | Delete or raise specificity. | Optional |
| CR-4 | Nit | css/style.css:154-158 | Empty `.edit-error` (flex-basis 100%) adds extra row gap under edit controls. | Optional: collapse gap while empty. | Optional |
| CR-5 | Nit | js/script.js:320 | Enter saves during IME composition (no `isComposing` check). Unconfirmed impact. | Optional. | Optional |
| CR-6 | Nit | index.html:30; js/script.js:193-198 | `#empty-state` is not a live region; add/delete/toggle results are not announced. No requirement asks for this. | Would add scope; leave unless approved. | Optional |

## Observations (not defects)
- Adding a task that the current filter hides (e.g. Completed filter) shows the empty-state text; the input stays focused. Matches the architecture.
- `text.length` counts UTF-16 units (an emoji counts as 2); spec says "200 characters".
- Placeholder colour is the browser default (about 3.55:1 assumed, unconfirmed).

## Edge cases traced (all pass)
Stale `editingId` resets (add, delete, toggle, filter, save, cancel; Edit on another row moves it); rejected validation does not re-render; focus restore (edit input, Edit button, checkbox with fallback to add input, add input after delete/add); filter and toggle never mutate source array incorrectly; duplicate texts handled by unique ids; 200 passes, 201 rejected without truncation; storage access fully in try/catch; XSS-safe (`textContent`, `value`, `setAttribute`).

## Contrast (computed from CSS variables)
text/surface 13.57; text/bg 15.31; muted/surface 6.74 (also completed text); muted/bg 7.60; accent-text/accent 7.75; danger/surface 7.21; danger/bg 8.13; focus outline/bg 7.64, /surface 6.77. All text pairs >= 4.5:1 (F10 met); completed tasks also use strikethrough.

## Coverage: no gaps
- FR-1..FR-11: js 204-218, 171-201, 220-248, 250-257, 259-268, 172-180/340-348, saveTasks calls, 351-353.
- NFR-1..6: no network/CDN/framework/innerHTML; viewport + responsive CSS; dark variables; single IIFE.
- D1..D10 and F1..F12: mapped to code (F8 intentionally absent: no length check on load).
- Scope creep: none; implementer extras are behaviour-neutral.

## Required fixes
None.

## Notes for Stage 7
Hand-test tampered storage (id with `"`, duplicate ids), placeholder contrast, empty-state under Completed filter after add.
