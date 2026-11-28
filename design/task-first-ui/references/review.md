# Review mode

## Process

1. **Reconstruct the job.** From the code, page, or screenshot, write the job brief (person, question, primary action, frequency). If you can't tell what the screen is for, that is the first finding.
2. **Walk the layers in order:** structure, system, surface, behavior, proof. Problems in earlier layers often cause what look like later-layer problems; report the root cause.
3. **Check the extremes** (320px, 200% zoom, long strings, empty data, many rows, slow network, both themes, keyboard only).
4. **Run the accessibility checklist** (accessibility.md) on the parts in scope.
5. **Rank and report.**

Review a focused area thoroughly rather than a whole app superficially. If the scope is large, ask which flow matters most or start with the primary one and say so.

## Severity

| Level | Meaning | Examples |
|---|---|---|
| **Blocker** | Some people can't complete the task, or data/money/trust is at risk | Keyboard trap, unlabeled form fields, destructive action with no confirmation or undo, contrast far below minimum on body text, error that discards input |
| **Major** | The task is noticeably harder, slower, or error-prone for many people | Primary action not obvious, missing loading/empty/error states, targets below 24px, layout breaks at 320px, inconsistent patterns across screens |
| **Minor** | Polish and consistency; the task still works | Off-scale spacing, inconsistent radius, weak hierarchy in secondary areas, vague microcopy |

Rank by impact on people, not by how easy the fix is. Note quick wins separately if useful.

## Finding format

One finding per issue:

```
[Major] Primary action is visually equal to secondary actions
Where: src/app/checkout/Summary.tsx:42 (the button group)
Why it matters: "Place order" and "Edit cart" share a style, so the main path takes extra scanning at the moment of purchase (layer 2: one primary action per screen).
Fix: Give "Place order" the action color and full width on mobile; make "Edit cart" a text button.
Ref: —
```

Use `Ref:` for a standard when one applies (e.g. `WCAG 2.5.8`, `WCAG 1.4.3`), otherwise `—`.

For code-level fixes, a compact table works well after the findings:

| Location | Current | Change to | Reason |
|---|---|---|---|
| `Button.css:12` | `transition: all .3s` | `transition: background-color 150ms, transform 150ms` | Name properties; `all` animates layout and costs frames |

## Close the review with

- A one-line overall verdict (ready to ship / ship after blockers / needs another pass).
- What's working well, briefly, so it's kept in later changes.
- Anything you couldn't check (no browser, no screen reader, no real data) stated plainly.
