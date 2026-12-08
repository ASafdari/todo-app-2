# Status

<!-- Injected into every session (and after compaction) by the SessionStart hook.
     Keep it under ~40 lines. Claude updates it when phase, decisions or next step
     change. -->

- **Phase:** ui-design
- **State:** gate 1 done; next is tokens (step 8)
- **Feature:** Todo pilot · spec `docs/spec.md` · design `docs/design.md` (not written)
- **Approvals:** Spec approved 2026-12-07 · UI gate 1 approved 2026-12-08 (direction A, Sticky desk; flows); gate 2 pending · Design pending · Test report pending
- **Slice PRs:** none
- **Next command:** `/ui-design`
- **Next step:** `/ui-design` step 8: turn direction A's `:root` block into
  `docs/ui/tokens.json` (+ tokens.css, DESIGN.md), then components and screens.

## Open decisions
- App name "Todo" is a placeholder (TBD, owner: Ali; in brief.md).

## Late questions
- Undo after delete and the "Completed" group (gate 1, 2026-12-08). Ali
  answered: Undo restores the old position, lasts until the next action or
  page load (no timer, for WCAG 2.2.1 and no-JS), and is refused at the
  500-todo limit; done todos form a separate group and can be reordered.
  Spec change approved and committed 2026-12-08 (AC-026, new AC-029, AC-027,
  AC-040, Actions rows, retention). Resolved.
  Phase that should have caught it: spec.

## Notes that must survive
- Branch: docs/ui-design-todo-pilot on main (spec PR #1 merged as 162fb32)
- Repo config was bootstrapped before any code existed. Re-run `/repo-setup`
  once the first slice builds, to add the commands, allow rules, Stop hook, CI
  and branch protection.
- `docs/ui/references/` media are gitignored (third-party Dribbble shots in a
  public repo). Only `sources.md` is committed. The files exist locally only.
