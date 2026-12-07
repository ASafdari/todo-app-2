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
- Undo after deleting a todo (2026-12-08, gate 1 review). AC-026 and the
  Actions table say delete is immediate with "no undo". At gate 1, Ali chose an
  always-visible delete icon on each row with an Undo button in the flash.
  Undecided: how long Undo is offered (until the next page load? N seconds?),
  whether the todo returns to its old position and version, and whether undo
  counts toward the 500-todo limit. Owner: Ali. Needs an AC-026 change and an
  Actions-table edit in `docs/spec.md`. Phase that should have caught it: spec.
- Where shown done todos go (2026-12-08, gate 1 review). AC-027 says
  "shows them in their manual positions", which can mean mixed in with the
  open todos or a separate group in their manual order. Ali chose a separate
  "Completed" group holding only done todos. Also undecided: whether done
  todos can be reordered (the mockup drops their move handle; AC-040 covers
  "visible items"). Owner: Ali. Needs AC-027 (and possibly AC-040) reworded.
  Phase that should have caught it: spec.

## Notes that must survive
- Branch: docs/ui-design-todo-pilot on main (spec PR #1 merged as 162fb32)
- Repo config was bootstrapped before any code existed. Re-run `/repo-setup`
  once the first slice builds, to add the commands, allow rules, Stop hook, CI
  and branch protection.
- `docs/ui/references/` media are gitignored (third-party Dribbble shots in a
  public repo). Only `sources.md` is committed. The files exist locally only.
