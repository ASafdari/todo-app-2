# Status

<!-- Injected into every session (and after compaction) by the SessionStart hook.
     Keep it under ~40 lines. Claude updates it when phase, decisions or next step
     change. -->

- **Phase:** ui-design
- **State:** review round 2 (step 10) done: all 16 verdicts "changes
  required" (UX 26–32/40, no UX blockers except error's retry question).
  Builders are fixing for round 3, the last one. Branch
  `worktree-docs+ui-screens-todo-pilot`
- **Feature:** Todo pilot · spec `docs/spec.md` · design `docs/design.md` (not written)
- **Approvals:** Spec approved 2026-12-07 · UI gate 1 approved 2026-12-08 (direction A, Sticky desk; flows); gate 2 pending · Design pending · Test report pending
- **Slice PRs:** none
- **Next command:** `/ui-design`
- **Next step:** when builders report, run round 3 (`shots/r3`, fonts
  allowed) and stage one image per state (crop by id; 360/390/1440, dark,
  200% text). Then the step 11 audit and gate 2 (`shots/final`, `gate`,
  `review`). Behaviour and copy questions from round 2 are listed in
  `docs/ui/rounds.md` "For Ali at gate 2".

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

- Header identity (AC-004) and Settings entry: Ali answered 2026-12-08:
  keep initials; they link to Settings. AC-004 and flows J9/J11 amended.
  Resolved. Phase that should have caught it: ui-design gate 1 / flows.
- All-done list (AC-020): Ali answered 2026-12-08: show a message. Copy
  provisional ("All done. Nice."). Resolved apart from copy.

- Copy written during step 9 (empty states, Mark all done, Delete my data,
  timezone hint, 404, Settings stale "Current value", "Todo restored",
  "List renamed", "All done. Nice."): Ali approved as written 2026-12-08.
  Resolved. Phase that should have caught it: spec.

- Round 1 review (2026-12-08): 10 questions on behaviour the spec and flows
  didn't decide (danger confirms, Undo after complete, autofocus after add,
  R7 form re-render, sign-out retry, browser-zone button, edit focus,
  overview field at the bottom, limits shown up front, copy naming the
  item). Ali accepted all ten recommendations 2026-12-08; spec (R7, AC-005,
  AC-011/012, AC-022, AC-025, AC-029, AC-060, Actions, Changelog), flows and
  DESIGN.md updated. Resolved. Phase that should have caught it: spec (1–6,
  9) / ui-design flows (7, 8, 10).

## Blockers
- Fonts: resolved 2026-12-08. Ali allowed Google Fonts
  (fonts.googleapis.com, fonts.gstatic.com) for capture commands.

## Notes that must survive
- Branch: docs/ui-design-todo-pilot on main (spec PR #1 merged as 162fb32)
- Repo config was bootstrapped before any code existed. Re-run `/repo-setup`
  once the first slice builds, to add the commands, allow rules, Stop hook, CI
  and branch protection.
- `docs/ui/references/` media are gitignored (third-party Dribbble shots in a
  public repo). Only `sources.md` is committed. The files exist locally only.
