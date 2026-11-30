# TaskFlow Design Review (Stage 3)

**Sources:** docs/requirements.md, docs/architecture.md (TAS-1)
**Verdict:** Approved with recommendations. No blockers; no requirement conflicts.
**Status:** Complete. F1-F3 and F6 incorporated into docs/architecture.md; remaining findings accepted as recommendations.

## Scope
Consistency, completeness, security, usability and requirement traceability of the architecture. No application files were changed and no scope was added.

## Findings
| ID | Sev | Finding | Minimal fix | Disposition |
|---|---|---|---|---|
| F1 | Medium | A rejected edit Save that calls `render()` (which uses `replaceChildren()`) wipes the typed text. | Validation failure does not call `render()`; it only sets the error text and keeps focus on the input. | Incorporated in architecture.md |
| F2 | Medium | Focus is lost after every re-render (toggle, edit, save, cancel, delete). | Restore focus by id after render: Edit button after Save/Cancel, checkbox after toggle, add input after Delete. | Incorporated in architecture.md |
| F3 | Medium | Per-row controls and the add input lack specified accessible names. | `aria-label` per row (e.g. "Edit: <text>") via `setAttribute`; `<label>` for the add input. | Incorporated in architecture.md |
| F4 | Low | Edit error element has no live-region role. | `role="alert"` on the edit error element. | Accepted recommendation |
| F5 | Low | Empty add gives no feedback (as approved in Decision 1). | None. | Accepted (known trade-off) |
| F6 | Low | Edit on another row silently discards the first unsaved edit; rule unstated. | Document: Edit on another row moves `editingId` to the new row and discards the unsaved edit. | Documented in architecture.md |
| F7 | Low | `localStorage` access itself can throw. | Wrap the whole storage access (including `getItem`/`setItem`) in try/catch. | Accepted recommendation |
| F8 | Low | Loaded entries are not length-checked (cosmetic; XSS-safe via `textContent`). | None. | Accepted |
| F9 | Low | Corrupt/invalid entries are dropped and overwritten on next save (consistent with Decision 9). | None; documented. | Accepted |
| F10 | Low | Dark-theme contrast unspecified. | Text and dimmed text >= 4.5:1 against `--surface`; completed uses strikethrough plus dimming, not color alone. | Accepted recommendation |
| F11 | Low | Mobile touch details. | Input font-size >= 16px (avoids iOS zoom); buttons optionally 44px. | Accepted recommendation |
| F12 | Low | Error-clearing timing and empty-state visibility ambiguous. | Clear error on next `input` event and any successful action; `render()` sets `empty-state.hidden` for both cases. | Accepted recommendation |

## Security
- XSS covered: user text only via `textContent` / `input.value`; no `innerHTML`; no inline handlers.
- `aria-label` text must also be set via `setAttribute`, never `innerHTML`.
- IDs generated locally; no CDNs or network calls.

## Traceability: PASS
- All 11 FRs, 6 NFRs and 10 decisions map to architecture components.
- No architecture element lacks a requirement; no contradictions found (D3, D6, D9 match architecture behaviours).

## Notes
- Accepted recommendations (F4, F5, F7-F12) are carried to Stage 4 Implementation Planning as implementation guidance; they add no scope.
- TAS-1 was not re-fetched; docs/requirements.md was the source of truth.
